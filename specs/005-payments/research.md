# Research — Phase 5 Payments, Commission & Payouts

The owner answered all open points on 2026-12-03 (see the spec's Clarifications), so the spec has no
`NEEDS CLARIFICATION` left. The decisions below settle the technical choices the spec leaves to planning. Selcom
facts come from the official reference at https://developers.selcommobile.com/ (read 2026-12-03).

## R1. What Selcom offers, and what it does not

| Need | Selcom API | Notes |
|---|---|---|
| Mobile-money collection | `POST /v1/checkout/create-order-minimal`, then `POST /v1/checkout/wallet-payment` `{transid, order_id, msisdn}` | Push prompt (USSD) to the phone. The reply `111 PENDING` does **not** mean the wallet was debited. |
| Card collection | `POST /v1/checkout/create-order` (with `billing.*`); the reply's `data[0].payment_gateway_url` is the hosted page | The minimal order "cannot be used for card payments"; card orders without billing info are rejected. |
| Outcome | Webhook to the URL we give (Base64) in the order; `GET /v1/checkout/order-status?order_id=` | The webhook is sent **only on success**. The `payment_status` values are COMPLETED, CANCELLED, USERCANCELLED, REJECTED, PENDING and INPROGRESS. |
| Cancel | `DELETE /v1/checkout/cancel-order?order_id=` | Not possible once the order is completed or expired. |
| Payout, mobile money | `POST /v1/walletcashin/process` `{transid, utilitycode, utilityref, amount, vendor, pin, msisdn}`; `GET /v1/walletcashin/query?transid=` | Codes: M-Pesa `VMCASHIN`, Mixx by Yas `TPCASHIN`, Airtel `AMCASHIN`, HaloPesa `HPCASHIN`. |
| Payout, bank | `POST /v1/qwiksend/process` `{transid, recipientFiCode, recipientAccount, recipientName, senderAccount, senderName, amount, vendor, pin, msisdn, purpose}`; `GET /v1/qwiksend/query?transid=` | No callback is documented. |
| Result codes | `000` SUCCESS; `111`, `927` INPROGRESS; `999` AMBIGUOUS; any other code is FAIL | Selcom's advice is to query again after 3 minutes and leave anything still unclear to manual reconciliation. |
| Test mode | **None.** "Currently the Selcom API has no test mode." | Keys are issued by Selcom support. |

**Consequences**: (a) Webhooks are not signed (R3). (b) Failures are only ever learned by asking for the status (R5).
(c) Payouts are confirmed by the reply or a status query, never a callback (R10). (d) Automated tests can use only the fake
provider (R2). The live integration is checked by hand with small real amounts (quickstart §6).

## R2. A provider seam with two implementations

- **Decision**: a `PaymentProvider` interface in `src/payments/provider/` with these methods: `startMobileMoney`,
  `startCard`, `paymentStatus`, `cancelPayment`, `sendPayout` and `payoutStatus`. They return normalised results:
  `{ outcome: 'SUCCEEDED'|'FAILED'|'PENDING', providerRef?, amount?, reason?, paymentUrl? }`. `SelcomProvider` uses Node's
  global `fetch` and `node:crypto`. `FakeProvider` keeps attempts in memory, and tests set its outcomes through
  `FakeProvider.script(...)`. `PAYMENT_PROVIDER=selcom|fake` chooses between them. Startup refuses `fake` when
  `NODE_ENV=production`.
- **Rationale**: Principle VII allows the seam now that a phase needs it. A fake is the only option because Selcom has no
  sandbox. Normalising outcomes keeps Selcom codes out of the domain code.
- **Alternatives**: An unofficial npm Selcom client (unmaintained, and its documentation URLs return 404). Mocking `fetch`
  in e2e tests (fragile; it would test Selcom's wire format rather than our flows). The wire format gets its own unit
  tests (R4).

## R3. Making unsigned webhooks safe (Principle V)

- **Decision**: Three layers. (1) The webhook URL carries a secret path token, `POST /api/v1/payments/selcom/notify/:token`
  (`SELCOM_WEBHOOK_TOKEN`, ≥ 32 characters, compared in constant time; a wrong token gets 404 and nothing is stored).
  (2) The body is only a hint. The handler stores it in `provider_notices`, takes the `order_id`, and **confirms the outcome
  with an authenticated `order-status` call** (signed with our secret) before anything changes. (3) The amount and
  currency in the confirmed status must match the attempt.
- **Rationale**: Selcom documents no signature for checkout webhooks. A forged or replayed body can at most trigger a status
  query, which returns the truth. The token stops anonymous flooding. This meets the constitution's intent ("verify the
  provider signature") as closely as Selcom allows. The literal reading is impossible, and the Constitution Check records this.
- **Alternatives**: IP allow-listing (Selcom publishes no ranges, and it breaks behind proxies). Trusting the body (forgeable).

## R4. Request signing

- **Decision**: Headers `Authorization: SELCOM base64(apiKey)`, `Digest-Method: HS256`, `Timestamp` as ISO 8601 with offset
  (`2026-12-03T09:30:46+03:00`), and `Signed-Fields` with the body keys in a fixed order. `Digest` is
  `base64(HMAC-SHA256(secret, "timestamp=<ts>&k1=v1&k2=v2…"))`, built from the same ordered keys. For GET requests the query
  parameters are signed. Nested `billing.*` keys are signed with their dotted names. Pure functions in `selcom-signing.ts`
  get unit tests against the example in Selcom's documentation.
- **Risk**: the documentation is inconsistent about the timestamp format and has typos in some field names. The first live
  call (quickstart §6) confirms the format, and only this file would change.

## R5. Finding out outcomes

- **Decision**: An attempt is PENDING until it reaches its first final outcome. Outcomes arrive three ways, and all of them
  go through one `PaymentOutcomeService.apply(attemptId, confirmedStatus)`: (a) a webhook followed by a status query;
  (b) a checker that queries every PENDING attempt older than 60 s, every minute; (c) a final query just before an order
  expires. COMPLETED → SUCCEEDED. CANCELLED, USERCANCELLED or REJECTED → FAILED. PENDING or INPROGRESS → no change.
- **Idempotency**: `apply` locks the attempt row (`FOR UPDATE`) and changes nothing unless the attempt is still PENDING. It
  locks the payment row before touching the order. The `provider_notices` row is a record of the notice, not the
  deduplication mechanism. A unique `attempts.provider_order_id` maps each notice to exactly one attempt.

## R6. One Selcom order per attempt

- **Decision**: Each attempt creates its own Selcom order with `order_id = attempt.id` and `transid = attempt.id`.
  `expiry` is the whole number of minutes left before the marketplace order's 30-minute deadline, and at least 1. When a
  retry starts, the previous PENDING attempt's Selcom order is cancelled. A failed cancel is ignored, because a late
  success is caught by R8 anyway.
- **Rationale**: Selcom orders expire and cannot be reused once cancelled. Separate ids make late or duplicate successes
  impossible to misattribute.

## R7. Order and sub-order lifecycle changes

- **Decision**:
  - `PaymentMethod` gains `MOBILE_MONEY` and `CARD`. `SubOrderStatus` gains `AWAITING_PAYMENT`.
  - `TRANSITIONS.MARKETPLACE` gains `pay` (AWAITING_PAYMENT → PENDING) and `expirePayment` (AWAITING_PAYMENT → CANCELLED).
    `TRANSITIONS.CUSTOMER` gains `cancelUnpaid` (AWAITING_PAYMENT → CANCELLED).
  - `returnsStock` also returns stock for moves from AWAITING_PAYMENT.
  - `OPEN_STATUSES` includes AWAITING_PAYMENT, so such orders count toward the 10-open-order limit.
  - `SubOrderTransitionsService` gains `applyInTx(tx, req)`. `apply` wraps it, so a whole order's sub-orders change in one
    transaction (FR-006, FR-010, FR-011).
  - A new column `sub_orders.pending_since` is set when the sub-order becomes PENDING: at checkout for COD, at payment for
    online orders. The 48-hour expiry and vendor visibility use it. Vendors see only sub-orders with
    `pending_since IS NOT NULL`, so an unpaid order that expired never reaches them.
  - `cash_collected_at` is set on delivery for COD only. Its CHECK is relaxed to `cash_collected_at IS NULL OR status = 'DELIVERED'`.
- **Migration backfill**: existing sub-orders get `pending_since = created_at` and `commission_bps = 0` (no rate existed
  when they were placed; FR-014).

## R8. Late, duplicate and mismatched money

- **Decision**: When a confirmed success arrives and the payment is not AWAITING_PAYMENT, or the amount differs, the
  attempt still becomes SUCCEEDED and money received is recorded. A `flagged_items` row is added: `LATE_PAYMENT` if the order
  expired or was cancelled, `DUPLICATE_PAYMENT` if it was already PAID, `AMOUNT_MISMATCH` if the amount differs. The order
  is never changed. Payment and expiry both lock the `payments` row first, so the R5 race (payment against expiry or
  cancel) has exactly one winner.
- **Refund due**: `applyInTx` adds a `REFUND_DUE` flag for the sub-order's subtotal, in the same transaction, whenever a
  sub-order of a PAID online order moves to REJECTED or CANCELLED. This happens in `orders`, which calls the exported
  `FlagsService.raise(tx, …)`.

## R9. Commission, ledger and balances

- **Rates**: stored as integer basis points from 0 to 5,000 (0.01% steps, at most 50%). `commission_settings` is one row
  holding the global rate; the seed sets it to 500 (5%). Per-shop overrides live in `vendor_commission_overrides`. Every
  change appends to `commission_rate_changes` with old and new bps, scope (global or vendor), admin and time.
- **Snapshot**: checkout reads the effective rate for each shop inside its transaction and stores it in
  `sub_orders.commission_bps`. A single read per sub-order means a sub-order can never have a mixed rate.
- **Rounding**: `commission = (subtotal × bps + 5000) / 10000` in bigint, which is round half up. Example:
  10,010 × 250 = 2,502,500, plus 5,000, divided by 10,000 gives 250. Unit tests cover .5, .49 and 0.
- **Ledger**: `ledger_entries (vendor_id, type, amount BIGINT signed, sub_order_id?, payout_id?, settlement_ref?,
  available_at, created_at)`. Database triggers reject UPDATE and DELETE (append-only, Principle III). A partial unique
  index allows exactly one `SALE_CREDIT` and one `COMMISSION_DEBIT` per sub-order, as a backstop for FR-017.
- **Availability**: `SALE_CREDIT.available_at = delivered + 72 h`. Every other entry is available at once.
  `available_raw = Σ amount WHERE available_at ≤ now`. `onHold = Σ amount WHERE available_at > now`.
  `available = max(available_raw, 0)` and `owed = max(-available_raw, 0)`. So COD debt is netted against online earnings
  (FR-021), and the three figures always add up to the ledger sum (FR-019, SC-005).
- **Serialising money per shop**: `ledger_accounts` (one row per vendor, created on first use with an upsert, owned by
  `payouts`) is locked `FOR UPDATE` by every ledger write, payout creation and settlement. This is the same pattern as
  Phase 4's cart lock.
- **Alternatives**: a stored running balance (a second source of truth to keep in step). Double-entry with platform
  accounts (more tables than this phase's reports need; platform totals are sums over entry types).

## R10. Automatic payouts

- **Daily run**: `payout_runs (run_date DATE PRIMARY KEY, started_at, finished_at)`. A timer
  (`PAYOUT_JOB_INTERVAL_MS`, default 300,000) checks whether today's date in East Africa Time is past `PAYOUT_RUN_HOUR`
  (default 9) and has no row yet. It inserts the row with `ON CONFLICT DO NOTHING`, and only the instance that inserted it
  runs. A run missed during an outage therefore happens at the first tick after the service returns, within 1 hour
  (FR-020).
- **Per shop**: in one transaction, lock the ledger account, check eligibility (FR-020: account present, shop APPROVED,
  owner active, not paused, available ≥ 10,000, no open payout), then insert a `payouts` row REQUESTED with a copy of the
  account details plus a `PAYOUT_DEBIT` entry. A partial unique index on `payouts(vendor_id) WHERE status IN
  ('REQUESTED','PROCESSING')` backs up FR-024. After commit the payout is sent with `transid = payout.id` and set to
  PROCESSING. SUCCESS → PAID. FAIL → FAILED plus a `PAYOUT_REVERSAL` entry in one transaction. INPROGRESS or AMBIGUOUS →
  stays PROCESSING.
- **Checker** (same timer): PROCESSING payouts older than 3 minutes are queried. Any still unresolved after 24 hours raise a
  `PAYOUT_STUCK` flag once and stay PROCESSING. That keeps the money debited, as the spec requires. REQUESTED payouts older
  than 10 minutes (a crash before sending) are queried first. Selcom does not know the transid → FAILED plus reversal; we
  never resend the same transid. Selcom knows it → its status is adopted.
- **Pause**: a shop is paused when its last 3 payouts all FAILED after `max(payout account updatedAt,
  ledger_accounts.resumed_at)`. An admin retry sets `resumed_at` and starts a payout at once, if the available balance
  is above 0.
- **Bank payouts**: `recipientFiCode` comes from a fixed map of Tanzanian bank names to Qwiksend codes in
  `payouts/bank-codes.ts`. A `bankName` not in the map raises a `PAYOUT_UNSUPPORTED` flag, and no payout is made (spec
  assumption). Senders: `SELCOM_PAYOUT_SENDER_NAME` and `SELCOM_PAYOUT_SENDER_ACCOUNT`.

## R11. Background jobs

- **Decision**: In-process timers, the same pattern as `OrderExpiryService` (run at startup, then on an interval, never
  overlapping, `unref`, stopped on shutdown). `PaymentJobsService` (`PAYMENT_JOB_INTERVAL_MS`, default 60,000) runs the
  attempt checker first, then expires orders due for payment expiry. `PayoutJobsService` (`PAYOUT_JOB_INTERVAL_MS`) runs
  the daily payout run and the payout checker. Row locks make several instances safe. An interval of 0 turns a job off,
  which e2e tests use; they call `run()` directly.
- **Timings**: payment expiry within 5 minutes of the deadline requires an interval of at most 300,000; config validation
  caps it there.

## R12. Data protection (FR-034)

- Card data never reaches us (hosted page). An attempt stores the masked number (`+2557•••••123`) and a hash of the full
  number (to compare retries), never the plain number. Payout account copies are stored in full, because the money has to
  go somewhere. Mappers show them masked to everyone except the owning vendor. Provider credentials are environment
  values only (validated at startup) and never logged. The fetch wrapper logs method, path and result code, never bodies.

## R13. Endpoint placement and module graph

- `payments` (new): provider seam, payments, attempts, notices, flags. Exports `PaymentsService`, `PaymentOutcomeService`
  and `FlagsService`. Imports nothing from other domain modules.
- `payouts` (new): commission rates, ledger, payouts, jobs. Exports `CommissionService` and `LedgerService`. Imports
  `payments` (provider, flags) and `vendors` (`VendorsService` for status and payout account).
- `orders` (existing): checkout chooses the method and creates the payment through `PaymentsService.createForOrder(tx)`.
  Transitions call `LedgerService.postDelivery(tx)` and `FlagsService.raise(tx)`. It reacts to payment outcomes through a
  hook. In `onModuleInit`, `orders` calls `PaymentOutcomeService.registerOrderHooks({ onPaid(tx, orderId),
  onUnpaidEnd(tx, orderId, reason) })`. Those hooks move the sub-orders inside the outcome's transaction.
  `PaymentOutcomeService` throws if an outcome arrives before the hooks are registered.
  - **Rationale**: this keeps the graph acyclic (`orders → payouts → payments`, `orders → payments`) without
    `forwardRef`. The webhook route lives in `payments`. The customer routes (start an attempt, cancel an unpaid order)
    stay under `/orders` in `orders`.
- `admin`: hosts the admin controllers for money (Phase 2–4 pattern).
