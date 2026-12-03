# Data Model — Phase 5 Payments, Commission & Payouts

One migration, `<ts>_payments`. All money is BIGINT whole TZS. Times are `timestamptz(3)`. Ids are UUID. Raw-SQL
CHECKs, partial unique indexes and append-only triggers go in the migration (research R9, R10).

## Changed enums

```
PaymentMethod   += MOBILE_MONEY, CARD
SubOrderStatus  += AWAITING_PAYMENT
```

## New enums

```
PaymentStatus     AWAITING_PAYMENT | PAID | EXPIRED | CANCELLED
AttemptMethod     MOBILE_MONEY | CARD
AttemptStatus     PENDING | SUCCEEDED | FAILED
LedgerEntryType   SALE_CREDIT | COMMISSION_DEBIT | PAYOUT_DEBIT | PAYOUT_REVERSAL | DEBT_SETTLEMENT
PayoutStatus      REQUESTED | PROCESSING | PAID | FAILED
FlagKind          LATE_PAYMENT | DUPLICATE_PAYMENT | AMOUNT_MISMATCH | REFUND_DUE
                  | PAYOUT_STUCK | PAYOUTS_PAUSED | PAYOUT_UNSUPPORTED
FlagStatus        OPEN | SETTLED
CommissionScope   GLOBAL | VENDOR
```

## Changed tables

**sub_orders**
| Column | Type | Notes |
|---|---|---|
| status | SubOrderStatus | default stays PENDING; checkout sets AWAITING_PAYMENT for online orders |
| commission_bps | INT NOT NULL | 0–5000 (CHECK); snapshot at checkout; backfilled 0 |
| pending_since | timestamptz NULL | set when the sub-order becomes PENDING; backfilled `created_at`; CHECK `status = 'AWAITING_PAYMENT' OR pending_since IS NOT NULL OR status = 'CANCELLED'` |
| cash_collected_at | | CHECK relaxed to `cash_collected_at IS NULL OR status = 'DELIVERED'` |

Index `(status, pending_since)` replaces the use of `(status, created_at)` for the 48-hour expiry.

**orders**: no new columns. `payment_method` now takes three values. Online orders have exactly one `payments` row.

## New tables

**payments** (module `payments`): one per online order
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| order_id | uuid UNIQUE → orders RESTRICT | |
| amount | BIGINT | = order total (CHECK > 0) |
| status | PaymentStatus | AWAITING_PAYMENT at creation |
| deadline_at | timestamptz | placement + 30 min |
| paid_at | timestamptz NULL | CHECK `(status = 'PAID') = (paid_at IS NOT NULL)` |
| created_at / updated_at | | |

Index `(status, deadline_at)` for expiry.

**payment_attempts**
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | also Selcom `order_id` and `transid` (R6) |
| payment_id | uuid → payments RESTRICT | |
| method | AttemptMethod | |
| phone_masked | text NULL | mobile money only (CHECK method/phone consistency) |
| phone_hash | text NULL | SHA-256 of E.164 number |
| status | AttemptStatus | |
| provider_ref | text NULL | Selcom `transid`/`reference` on outcome |
| payment_url | text NULL | card only |
| received_amount | BIGINT NULL | set on SUCCEEDED from confirmed status |
| failure_reason | text NULL | ≤ 500 |
| started_at / finished_at | timestamptz | CHECK `(status = 'PENDING') = (finished_at IS NULL)` |

Indexes `(payment_id, started_at)`, `(status, started_at)`. At most 5 per payment, and at most one PENDING attempt
started within the last 3 minutes. Both rules are enforced under the payment row lock.

**provider_notices**: an append-only record of webhook bodies
| id uuid PK | attempt_id uuid NULL → payment_attempts | body jsonb | received_at | outcome text (APPLIED / NO_CHANGE / UNKNOWN_ORDER / NOT_CONFIRMED) |

**flagged_items**
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| kind | FlagKind | |
| status | FlagStatus | OPEN at creation |
| amount | BIGINT NULL | refund amount for money kinds |
| payment_attempt_id / sub_order_id / payout_id / vendor_id | uuid NULL | at least one set (CHECK) |
| note | text | system text |
| settled_by_id | uuid NULL → users | |
| settled_at | timestamptz NULL | |
| settlement_ref | text NULL | 1–100 characters; CHECK `(status = 'SETTLED') = (settled_at IS NOT NULL)` |
| created_at | | |

Partial unique indexes prevent duplicate open flags: `(sub_order_id) WHERE kind = 'REFUND_DUE'`,
`(payment_attempt_id) WHERE kind IN (LATE, DUPLICATE, MISMATCH)`, and `(payout_id) WHERE kind = 'PAYOUT_STUCK'`.
Money kinds (refunds) can be settled by an admin. `PAYOUT_*` flags settle automatically when the payout resolves, the
account changes, or an admin retries.

**commission_settings** (module `payouts`): a single row
| id INT PK CHECK (id = 1) | global_bps INT 0–5000 | updated_at |

**vendor_commission_overrides**
| vendor_id uuid PK → vendors CASCADE | bps INT 0–5000 | updated_at |

**commission_rate_changes**: append-only
| id | scope CommissionScope | vendor_id uuid NULL (CHECK set iff VENDOR) | old_bps INT NULL | new_bps INT NULL (NULL = override removed) | changed_by_id → users | created_at |

**ledger_accounts**: one per vendor, the per-shop lock (R9)
| vendor_id uuid PK → vendors RESTRICT | resumed_at timestamptz NULL | created_at |

**ledger_entries**: append-only (UPDATE and DELETE are rejected by a trigger)
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| vendor_id | uuid → ledger_accounts RESTRICT | |
| type | LedgerEntryType | |
| amount | BIGINT | signed; CHECK sign by type: SALE_CREDIT, PAYOUT_REVERSAL and DEBT_SETTLEMENT > 0; COMMISSION_DEBIT and PAYOUT_DEBIT < 0 |
| sub_order_id | uuid NULL → sub_orders RESTRICT | required for SALE_CREDIT and COMMISSION_DEBIT |
| payout_id | uuid NULL → payouts RESTRICT | required for PAYOUT_* |
| settlement_ref | text NULL | required for DEBT_SETTLEMENT |
| created_by_id | uuid NULL → users | the admin, for DEBT_SETTLEMENT |
| available_at | timestamptz | |
| created_at | timestamptz | |

Unique `(sub_order_id, type)` WHERE sub_order_id IS NOT NULL, and `(payout_id, type)` WHERE payout_id IS NOT NULL
(each fact is posted exactly once). Index `(vendor_id, created_at DESC)`, `(vendor_id, available_at)`.

**payouts**
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | also Selcom `transid` |
| vendor_id | uuid → ledger_accounts RESTRICT | |
| amount | BIGINT | ≥ 10,000 for automatic payouts, > 0 for admin retries (CHECK > 0) |
| status | PayoutStatus | |
| method | PayoutMethod | copy |
| provider | MobileMoneyProvider NULL | copy |
| mobile_number / bank_name / account_number / account_name | text | copies |
| provider_ref | text NULL | |
| failure_reason | text NULL | |
| requested_at / sent_at / finished_at | timestamptz | |

Partial unique `(vendor_id) WHERE status IN ('REQUESTED','PROCESSING')`. Index `(status, sent_at)`,
`(vendor_id, requested_at DESC)`.

**payout_runs**
| run_date DATE PK | started_at | finished_at NULL | paid_count INT | failed_count INT |

## State transitions

Sub-orders (additions to Phase 4):

| Actor | Action | From | To | Stock | Other effects |
|---|---|---|---|---|---|
| MARKETPLACE | pay | AWAITING_PAYMENT | PENDING | – | `pending_since = now` |
| MARKETPLACE | expirePayment | AWAITING_PAYMENT | CANCELLED | returns | reason "Payment was not received in time" |
| CUSTOMER | cancelUnpaid (whole order) | AWAITING_PAYMENT | CANCELLED | returns | payment → CANCELLED |
| VENDOR | deliver | DISPATCHED | DELIVERED | – | ledger entries (FR-016); `cash_collected_at` only for COD |
| any | reject / cancel / expire on a PAID online order | PENDING/CONFIRMED/DISPATCHED | REJECTED/CANCELLED | as Phase 4 | `REFUND_DUE` flag for subtotal |

Payment: `AWAITING_PAYMENT → PAID` (confirmed success for the full amount), `→ EXPIRED` (deadline), and `→ CANCELLED`
(customer). The final states never change.

Attempt: `PENDING → SUCCEEDED | FAILED`. The first final outcome wins.

Payout: `REQUESTED → PROCESSING → PAID | FAILED`, plus `REQUESTED → FAILED` when it was never sent (R10). FAILED writes a
`PAYOUT_REVERSAL` in the same transaction.

## Derived values

- Effective rate = vendor override bps, else the global bps.
- Commission = `(subtotal × bps + 5000) / 10000`. 0 means no entry is written.
- Balance figures: see R9 (`onHold`, `available`, `owed`). `onHold + available − owed = Σ amount`.
- Paused = the last 3 payouts after `max(account.updatedAt, resumed_at)` are all FAILED.
