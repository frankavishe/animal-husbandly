# API Contract — Phase 5 Payments, Commission & Payouts (`/api/v1`)

Auth, error shape, pagination envelope and money-as-JSON-integers are as in Phases 1–4. The authoritative contract is
`/docs`. Phase 4 endpoints not listed here are unchanged, except the shape additions below.

## Shapes

```
Attempt   = { id, method: "MOBILE_MONEY"|"CARD", phone: string|null (masked), status: "PENDING"|"SUCCEEDED"|"FAILED",
              failureReason: string|null, paymentUrl: string|null (card, while PENDING), startedAt, finishedAt|null }
Payment   = { status: "AWAITING_PAYMENT"|"PAID"|"EXPIRED"|"CANCELLED", amount, deadlineAt, paidAt|null,
              attempts: Attempt[] (newest first) }
CustomerOrder += { payment: Payment|null }            // null for CASH_ON_DELIVERY
SubOrder      += { status may be "AWAITING_PAYMENT" }  // customer and admin views only
AdminOrder    += { payment: Payment|null, subOrders[].commissionBps }
VendorOrder   += { commissionBps }

Balance      = { onHold, available, owed, total }     // total = onHold + available − owed
LedgerEntry  = { id, type, amount (signed), orderNumber|null, subOrderId|null, payoutId|null,
                 settlementRef|null, availableAt, createdAt }
Payout       = { id, amount, status, method, destination (masked: "M-PESA +2557•••••123" / "CRDB ••••6789"),
                 providerRef|null, failureReason|null, requestedAt, finishedAt|null }
Flag         = { id, kind, status, amount|null, note, orderNumber|null, vendor:{id, shopName}|null,
                 paymentAttemptId|null, payoutId|null, createdAt, settledAt|null, settledBy:{id, fullName}|null,
                 settlementRef|null }
RateChange   = { scope: "GLOBAL"|"VENDOR", vendor:{id, shopName}|null, oldPercent|null, newPercent|null,
                 changedBy:{id, fullName}, createdAt }
```

Rates are sent and returned as `percent` numbers with at most two decimal places (e.g. `2.5`). They are stored as basis
points.

## Customer (roles CUSTOMER, VENDOR)

| Method | Path | Body | Success | Errors |
|---|---|---|---|---|
| POST | /orders | Phase 4 body + `payment: { method: "CASH_ON_DELIVERY"\|"MOBILE_MONEY"\|"CARD", phone? }` (`phone` +255 E.164, required iff MOBILE_MONEY) | 201 CustomerOrder; online → `payment.attempts[0]` started (replay returns the order, no new attempt) | Phase 4 errors; 400 phone missing/invalid |
| POST | /orders/:id/payment-attempts | `{ method: "MOBILE_MONEY"\|"CARD", phone? }` | 201 CustomerOrder | 404; 409 not awaiting payment / attempt in progress (< 3 min) / 5 attempts used |
| POST | /orders/:id/cancel | `{ reason? }` (≤ 500) | 200 CustomerOrder (all sub-orders CANCELLED, payment CANCELLED) | 404; 409 not awaiting payment |

`payment` is optional and defaults to cash on delivery, so Phase 4 clients keep working. Provider unreachable when an
attempt starts → still 201, with the attempt FAILED and `failureReason: "Payment provider unavailable, please retry"`.

## Provider notice (public, no auth)

| Method | Path | Body | Success | Errors |
|---|---|---|---|---|
| POST | /payments/selcom/notify/:token | Selcom webhook JSON (any shape; stored) | 200 `{ "result": "SUCCESS" }` (also for unknown or unconfirmed orders) | 404 wrong token |

Hidden from `/docs` except as a documented "provider callback". It is excluded from the global throttler limit for this path.

## Vendor (role VENDOR, any shop status)

| Method | Path | Query | Success | Errors |
|---|---|---|---|---|
| GET | /vendors/me/balance | – | 200 Balance | 404 no shop |
| GET | /vendors/me/ledger | `page, limit, type?, from?, to?` | 200 Paginated<LedgerEntry>, newest first | 400 from after to; 404 |
| GET | /vendors/me/payouts | `page, limit, status?` | 200 Paginated<Payout>, newest first | 404 |

Vendor order lists and details no longer include sub-orders that never left AWAITING_PAYMENT (404 for those ids).

## Admin (ADMIN only; others 403)

| Method | Path | Body / Query | Success | Errors |
|---|---|---|---|---|
| GET | /admin/commission | – | 200 `{ globalPercent, overrides: [{vendor, percent}] }` | |
| PUT | /admin/commission | `{ percent }` (0–50, ≤ 2 decimals) | 200 same | 400 |
| PUT | /admin/vendors/:id/commission | `{ percent }` | 200 `{ vendor, percent }` | 400, 404 |
| DELETE | /admin/vendors/:id/commission | – | 204 | 404 shop or no override |
| GET | /admin/commission/changes | `page, limit, vendorId?` | 200 Paginated<RateChange> | |
| GET | /admin/payments | `page, limit, status?, method?, orderNumber?, from?, to?` | 200 Paginated<Payment + {orderId, orderNumber, customer}> | 400 |
| GET | /admin/payouts | `page, limit, status?, vendorId?, from?, to?` | 200 Paginated<Payout + {vendor}> | 400 |
| GET | /admin/vendors/:id/balance | – | 200 Balance + `{ paused: boolean }` | 404 |
| GET | /admin/vendors/:id/ledger | as vendor | 200 Paginated<LedgerEntry> | 400, 404 |
| POST | /admin/vendors/:id/payouts | – | 201 Payout (retry / resume now) | 404; 409 payout in progress / nothing available / no payout account / shop not APPROVED |
| POST | /admin/vendors/:id/settlements | `{ amount (int ≥ 1), reference (1–100) }` | 201 LedgerEntry | 400; 404; 409 amount above owed |
| GET | /admin/flags | `page, limit, status? (default OPEN), kind?` | 200 Paginated<Flag>, oldest first | |
| POST | /admin/flags/:id/settle | `{ reference (1–100) }` | 200 Flag | 400; 404; 409 already settled / kind not settleable by hand |
| GET | /admin/finance/summary | `from, to` (required, ISO dates, inclusive, ≤ 366 days) | 200 `{ commissionOnline, commissionCash, received, paidOut, settlementsRecorded, refundsDue, refundsSettled }` | 400 |

## Configuration (validated at startup)

| Key | Rule |
|---|---|
| PAYMENT_PROVIDER | `selcom` \| `fake` (default `fake` outside production; `fake` refused in production) |
| SELCOM_BASE_URL, SELCOM_API_KEY, SELCOM_API_SECRET, SELCOM_VENDOR, SELCOM_FLOAT_PIN | required when `selcom` |
| SELCOM_WEBHOOK_TOKEN | ≥ 32 characters, required when `selcom` |
| SELCOM_PAYOUT_SENDER_NAME, SELCOM_PAYOUT_SENDER_ACCOUNT | required when `selcom` |
| PUBLIC_BASE_URL | absolute https URL in production (for webhook, redirect and cancel URLs) |
| PAYMENT_JOB_INTERVAL_MS | 0–300000, default 60000, 0 = off |
| PAYOUT_JOB_INTERVAL_MS | 0–3600000, default 300000, 0 = off |
| PAYOUT_RUN_HOUR | 0–23 East Africa Time, default 9 |

2 customer (plus the extended checkout) + 1 provider + 3 vendor + 14 admin = 20 new endpoints.
