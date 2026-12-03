---
description: "Task list for Phase 5 — Payments, Commission & Payouts"
---

# Tasks: Payments, Commission & Payouts

**Input**: Design documents from `/specs/005-payments/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/api.md, quickstart.md

**Tests**: Required by Constitution VI. Every service gets unit tests and every endpoint group gets e2e tests. Money,
stock and status rules are tested under simultaneous requests. All tests use `PAYMENT_PROVIDER=fake`; no test calls
Selcom.

Format: `[ID] [P?] [Story] Description`. `[P]` means the task can run in parallel (different file, no dependency on an
incomplete task).

## Phase 1: Setup

No new dependencies.

- [ ] T001 Add the payment and payout keys to `src/config/env.validation.ts` and `AppConfig`, exactly as in contracts
  §Configuration:
  - Selcom keys are required only when `PAYMENT_PROVIDER=selcom`
  - `fake` is refused when `NODE_ENV=production`
  - `SELCOM_WEBHOOK_TOKEN` must be ≥ 32 characters
  - Add cases to `src/config/env.validation.spec.ts`
  - Document the keys in `.env.example`; set `.env.test` to `PAYMENT_PROVIDER=fake`, both intervals `0`, and a test webhook token
- [ ] T002 [P] Export `VendorsService` methods needed by payouts (shop status, owner active, payout account incl.
  `updatedAt`) from `src/vendors/vendors.module.ts` if not already exported (no behaviour change)

## Phase 2: Foundational (blocks all stories)

- [ ] T003 Update `prisma/schema.prisma` per `data-model.md`:
  - Extend `PaymentMethod` (MOBILE_MONEY, CARD) and `SubOrderStatus` (AWAITING_PAYMENT)
  - Add the new enums
  - Add `SubOrder.commissionBps` and `SubOrder.pendingSince`
  - Add models `Payment`, `PaymentAttempt`, `ProviderNotice`, `FlaggedItem`, `CommissionSettings`,
    `VendorCommissionOverride`, `CommissionRateChange`, `LedgerAccount`, `LedgerEntry`, `Payout`, `PayoutRun`
  - Use snake_case maps, Restrict foreign keys (Cascade only for overrides) and the indexes listed in the data model
- [ ] T004 Create migration `prisma/migrations/<ts>_payments/migration.sql` with `--create-only`, then append the raw
  SQL below. Apply it to the dev and test databases and regenerate the client.
  - Backfill: `pending_since = created_at`, `commission_bps = 0`
  - Replace `sub_orders_cash_collected` with `cash_collected_at IS NULL OR status = 'DELIVERED'`; add `sub_orders_pending_since`
  - CHECKs: rate ranges, payment paid_at, attempt finished_at and phone fields, ledger sign by type and required references, flag settlement fields, payout amount > 0
  - Partial uniques: ledger `(sub_order_id, type)` and `(payout_id, type)`; open payout per vendor; flag uniques
  - Trigger `ledger_entries_append_only`, which raises on UPDATE and DELETE (same for `commission_rate_changes`)
- [ ] T005 [P] Update `prisma/seed.ts` to upsert `commission_settings (id 1, global_bps 500)`, then run the seed on the dev
  database
- [ ] T006 Update the pure `src/orders/order-status.ts` and its spec:
  - AWAITING_PAYMENT in `OPEN_STATUSES`
  - MARKETPLACE `pay` / `expirePayment` and CUSTOMER `cancelUnpaid` in `TRANSITIONS`
  - `returnsStock` also covers moves from AWAITING_PAYMENT
  - Add `PAYMENT_EXPIRY_REASON`
  - Spec: the new rows × every status, and overall status with AWAITING_PAYMENT
- [ ] T007 Refactor `src/orders/sub-order-transitions.service.ts` into `applyInTx(tx, req)` plus `apply` (which wraps it in
  a transaction), with no behaviour change. `pay` sets `pendingSince`. DELIVERED sets `cashCollectedAt` only for
  CASH_ON_DELIVERY orders. Update the spec.
- [ ] T008 Create `src/payments/provider/payment-provider.ts`:
  - The `PaymentProvider` interface and normalised result types (R2)
  - A `PAYMENT_PROVIDER` injection token
- [ ] T009 [P] Create `src/payments/provider/fake.provider.ts` and its spec:
  - Outcomes depend on the number's last digits (quickstart §1); card attempts stay PENDING
  - `markCompleted(attemptId)` is called by the notice path in tests; `script()` overrides outcomes
  - Payouts follow the same last-digit rule
- [ ] T010 Create `src/payments/payments.module.ts` and `src/payouts/payouts.module.ts`:
  - Choose the provider by config
  - Export the services named in plan.md
  - Register both modules in `src/app.module.ts`
- [ ] T011 [P] Extend `test/utils.ts`:
  - Reset the new tables before the order tables
  - `placeOnlineOrder(method, phone)` and `notify(attemptId)` (posts to the notify route with the test token)
  - `backdate(table, id, column, ms)`
  - `fakeProvider(app)` accessor

**Checkpoint**: The migration is applied, all existing unit and e2e suites are still green, and COD checkout is unchanged.

## Phase 3: User Story 1 — Pay online at checkout (P1) 🎯 MVP

**Goal**: Mobile-money and card checkout. A confirmed success releases the sub-orders to vendors.

**Independent test**: Spec US1.

- [ ] T012 [P] [US1] Create `src/payments/provider/selcom-signing.ts` and its spec:
  - Signing string, HMAC-SHA256 Base64 digest, the header set and the EAT ISO timestamp (R4)
  - Test against the documentation example and nested `billing.*` keys
- [ ] T013 [US1] Create `src/payments/provider/selcom.provider.ts` and its spec (with `fetch` mocked):
  - Mobile money: `create-order-minimal` then `wallet-payment`
  - Card: `create-order` with billing details from the order address copy and the user's email
  - `order-status` mapping (R5), cancel order, and Base64 webhook, redirect and cancel URLs from `PUBLIC_BASE_URL`
  - Result-code normalisation, and logging without bodies or credentials
  - Network error or timeout (10 s) → FAILED `Payment provider unavailable, please retry`
- [ ] T014 [US1] Create `src/payments/payments.service.ts` and its spec:
  - `createForOrder(tx, orderId, amount, deadlineAt)`
  - `startAttempt(paymentId, method, phone?)`: insert the attempt under the payment lock, then call the provider after commit and store `paymentUrl`/outcome
  - `cancelPendingAtProvider(attemptId)`
  - Phone masking and hashing (R12)
- [ ] T015 [US1] Create `src/payments/payment-outcome.service.ts` and its spec:
  - `registerOrderHooks`, and `confirmAndApply(attemptId)`, which calls `paymentStatus` and then `apply`
  - `apply` locks the attempt; if it is not PENDING, nothing changes
  - FAILED → store the reason
  - SUCCEEDED → lock the payment; when it is AWAITING_PAYMENT and the amount matches → PAID plus the `onPaid` hook, otherwise a flag (R8, implemented in US2 — T024)
- [ ] T016 [US1] Create `src/payments/payment-notices.controller.ts`:
  - `POST /payments/selcom/notify/:token`: constant-time token check (404 when wrong), store a `provider_notices` row
  - Resolve the attempt from `order_id`, call `confirmAndApply`, and record the notice outcome
  - Always reply 200 `{result:"SUCCESS"}`; skip the throttler; Swagger entry
- [ ] T017 [US1] Create `src/orders/order-payments.service.ts` and its spec:
  - `onPaid(tx, orderId)` applies `pay` with `applyInTx` to every AWAITING_PAYMENT sub-order
  - Register the hooks in `OrdersModule.onModuleInit`
- [ ] T018 [US1] Extend `src/orders/checkout.service.ts`, its DTO and its spec:
  - Optional `payment {method, phone}` (phone +255 E.164, required only for MOBILE_MONEY)
  - Snapshot `commissionBps` per sub-order through `CommissionService.effectiveBps(tx, vendorIds)` (a stub returning the global rate until T029)
  - Online orders: sub-orders AWAITING_PAYMENT with `pendingSince` null, and `createForOrder` in the same transaction
  - After commit, start the first attempt; a replayed submission does not start one
  - COD orders: `pendingSince = now`
- [ ] T019 [US1] Update `src/orders/vendor-orders.service.ts`: list, detail and actions all filter
  `pendingSince: { not: null }`. Update `src/orders/order-expiry.service.ts` to use `pendingSince`. Update both specs.
- [ ] T020 [P] [US1] Create `src/payments/payment.mapper.ts` and its spec:
  - The Payment and Attempt shapes; `paymentUrl` only while the attempt is PENDING; numbers masked
  - Add the `payment` block to the customer and admin mappers in `src/orders/order.mapper.ts`, and `commissionBps` to the vendor and admin mappers
- [ ] T021 [US1] E2E tests in `test/payments.e2e-spec.ts` (US1):
  - COD unchanged
  - Mobile money: AWAITING_PAYMENT, hidden from the vendor (list, detail, actions → 404) → notice → PAID and PENDING, now visible to the vendor
  - Replayed and simultaneous notices → one effect
  - Wrong token → 404; unconfirmed notice → no change
  - Card returns `paymentUrl`
  - Provider unavailable → 201 with a FAILED attempt
  - A replayed submission starts no new attempt
  - Phone validation → 400

**Checkpoint**: The MVP online payment flow works end to end on the fake provider.

## Phase 4: User Story 2 — Retry or expire (P1)

**Goal**: Retries, expiry with stock returned, cancelling an unpaid order, and late, duplicate and mismatched money flagged.

**Independent test**: Spec US2.

- [ ] T022 [US2] Extend `payments.service.ts`, its spec and `src/orders/orders.controller.ts`:
  - `POST /orders/:id/payment-attempts`: 409 when the order is not awaiting payment, an attempt started < 3 min ago is still PENDING, or 5 attempts have been made
  - The previous PENDING attempt's Selcom order is cancelled (best effort)
- [ ] T023 [US2] Add `onUnpaidEnd(tx, orderId, reason)` to `order-payments.service.ts`: `expirePayment` or
  `cancelUnpaid` on every AWAITING_PAYMENT sub-order. Add `POST /orders/:id/cancel`, which locks the payment, sets it to
  CANCELLED and runs the hook in one transaction (409 when the order is not awaiting payment).
- [ ] T024 [US2] Create `src/payments/flags.service.ts` and its spec:
  - `raise(tx, kind, refs, amount, note)`; a duplicate open flag does nothing (partial unique)
  - Complete the T015 branches: LATE_PAYMENT, DUPLICATE_PAYMENT, AMOUNT_MISMATCH
- [ ] T025 [US2] Create `src/payments/payment-jobs.service.ts` and its spec, following the `OrderExpiryService` pattern:
  - Checker: every PENDING attempt older than 60 s → `confirmAndApply`
  - Expiry: payments past their deadline → final status check of their PENDING attempts; if still AWAITING_PAYMENT → EXPIRED plus `onUnpaidEnd`, in one transaction under the payment lock
- [ ] T026 [US2] E2E tests in `test/payments.e2e-spec.ts` (US2):
  - Retry after a failure; 3-minute rule (backdate); 5-attempt limit
  - Expiry returns stock once, makes the payment EXPIRED and hides the order from the vendor
  - Customer cancel of an unpaid order
  - A late success → order unchanged plus LATE_PAYMENT; a second success → DUPLICATE_PAYMENT; wrong amount → AMOUNT_MISMATCH
  - Open-order limit counts unpaid orders
- [ ] T027 [US2] E2E races in `test/payment-races.e2e-spec.ts`:
  - Notice against an expiry run, and notice against a customer cancel → exactly one outcome, stock returned at most once, the loser flagged where applicable
  - Two notices for two attempts at once → one PAID plus one DUPLICATE flag
  - No 5xx

## Phase 5: User Story 3 — Commission and ledger (P1)

**Goal**: Rate snapshots and exact ledger entries on delivery.

**Independent test**: Spec US3.

- [ ] T028 [P] [US3] Create pure `src/payouts/commission-math.ts` and its spec:
  - `commissionOf(subtotal: bigint, bps)` rounds half up
  - `percentToBps` / `bpsToPercent`, which reject more than 2 decimals and values outside 0–50
  - Cases: 10,010 at 2.5% → 250; .5 rounds up; .49 rounds down; tiny subtotal → 0
- [ ] T029 [US3] Create `src/payouts/commission.service.ts` and its spec:
  - `effectiveBps(tx, vendorIds)` reads in one query
  - `setGlobal` / `setOverride` / `removeOverride` with an appended `commission_rate_changes` row in the same transaction
  - Listing of changes
  - Replace the T018 stub
- [ ] T030 [US3] Create `src/payouts/ledger.service.ts` and its spec:
  - `lockAccount(tx, vendorId)` (upsert plus `FOR UPDATE`)
  - `postDelivery(tx, {vendorId, subOrderId, subtotal, bps, online, deliveredAt})`: online → SALE_CREDIT available at +72 h, plus COMMISSION_DEBIT unless it is 0; COD → COMMISSION_DEBIT only
  - `balance(vendorId, now)` via bound raw SUMs (R9); `list(vendorId, filters)`
- [ ] T031 [US3] In `applyInTx`:
  - On `deliver`, call `LedgerService.postDelivery` with the order's payment method
  - On reject/cancel/expire of a sub-order whose order payment is PAID, call `FlagsService.raise(REFUND_DUE, subtotal)`
  - Update the transitions spec
- [ ] T032 [US3] E2E tests in `test/ledger.e2e-spec.ts`:
  - Snapshots: global vs override, and a rate change after checkout does not apply
  - Online and COD entries with the exact amounts of spec US3
  - Rounding cases; commission 0 writes no entry
  - Rejected or cancelled → no entries; REFUND_DUE for paid orders
  - Raw UPDATE or DELETE of an entry fails (trigger); a duplicate delivery posting fails (unique)

## Phase 6: User Story 4 — Balance and automatic payouts (P1)

**Goal**: Vendors see their money, and payouts run daily and recover from failures.

**Independent test**: Spec US4.

- [ ] T033 [P] [US4] Create `src/payouts/bank-codes.ts` (bank name → Qwiksend `recipientFiCode`, normalised matching). Add
  Selcom payout calls to `selcom.provider.ts` and its spec: Wallet Cashin with utility codes per network, Qwiksend, and
  both query endpoints (R1, R10).
- [ ] T034 [US4] Create `src/payouts/payouts.service.ts` and its spec:
  - `eligibility(vendorId)`: payout account, APPROVED, owner active, not paused, no open payout, available ≥ minimum (minimum 1 for an admin retry)
  - `create(vendorId, {minimum})` under the account lock: payout REQUESTED with copied account details plus PAYOUT_DEBIT
  - `send(payoutId)` → PROCESSING, then applies the reply
  - `resolve(payoutId, outcome)`: PAID, or FAILED plus PAYOUT_REVERSAL in one transaction; idempotent
  - Unknown bank → PAYOUT_UNSUPPORTED flag
  - Pausing after 3 failures raises a PAYOUTS_PAUSED flag
- [ ] T035 [US4] Create `src/payouts/payout-jobs.service.ts` and its spec:
  - Daily run: today's EAT date past `PAYOUT_RUN_HOUR` and a `payout_runs` insert with `ON CONFLICT DO NOTHING` → loop over shops with a ledger account (in batches)
  - Checker: PROCESSING payouts older than 3 min → status query; older than 24 h → PAYOUT_STUCK once; REQUESTED payouts older than 10 min → query, FAILED plus reversal when the provider does not know them
  - Closing PAYOUT_* flags when the payout resolves
- [ ] T036 [US4] Create `src/payouts/vendor-money.controller.ts` and `src/payouts/payout.mapper.ts` with its spec:
  - `GET /vendors/me/balance`, `/vendors/me/ledger`, `/vendors/me/payouts`, with DTOs and pagination
  - Destinations masked (the owning vendor sees their own full number in the payout account endpoint of Phase 2, not here)
- [ ] T037 [US4] E2E tests in `test/payouts.e2e-spec.ts`:
  - Balance figures with hold and debt netting (backdate `available_at`)
  - The run pays only eligible shops, at most once per day (two concurrent runs)
  - Success; failure plus reversal restores the balance; 3 failures → paused plus flag; changing the account resumes
  - PROCESSING → stuck flag after 24 h
  - The copied account is unaffected by later edits
  - The vendor sees only their own data

## Phase 7: User Story 5 — Admin manages money (P2)

**Goal**: Rates, oversight, settlements, refunds and totals.

**Independent test**: Spec US5.

- [ ] T038 [US5] Extend `ledger.service.ts` with `settleDebt(adminId, vendorId, amount, reference)` under the account lock:
  409 when the amount is above `owed`; writes a DEBT_SETTLEMENT entry. Extend `flags.service.ts` with list and `settle`:
  money kinds only; 409 when already settled. Add a `summary(from, to)` finance totals query (bound raw SQL). Specs for each.
- [ ] T039 [US5] Create `src/admin/admin-money.controller.ts` with the 14 admin routes of contracts/api.md, DTOs and
  Swagger. Import the modules in `src/admin/admin.module.ts`. An admin payout retry sets `resumed_at` and calls
  `create(minimum 1)` + `send`.
- [ ] T040 [US5] E2E tests in `test/admin-money.e2e-spec.ts`:
  - Rate validation (51, 2.555, −1 → 400) and history
  - Override set and remove
  - Payments and payouts filters
  - Settlement (exact, above owed → 409, missing reference → 400)
  - Flags queue: settle, then settle again → 409; a PAYOUT_* flag → 409
  - Retry and resume
  - Summary totals match the scenario
  - CUSTOMER and VENDOR → 403

## Phase 8: Polish & quality gate

- [ ] T041 [P] Update the README: a Payments & Payouts section (methods, fake provider, the webhook URL to register with
  Selcom, payout schedule, env keys, live check) and update the Swagger description in `src/app.setup.ts`
- [ ] T042 Check SC-008 with a throwaway script outside the repository, as in Phase 4's T039: 10,000 orders and 2,000
  ledger entries per shop, 100 concurrent users; checkout (MOBILE_MONEY, fake), attempt start, balance and ledger
  pages p95 < 1 s. Record the results in `specs/005-payments/quickstart.md`.
- [ ] T043 Run `npm run lint`, `npm run build`, `npm test` and `npm run test:e2e`, then the manual scenarios in
  `quickstart.md` §3. Report the actual results and tick this list.

## Dependencies

- Phase 2 blocks every story. US1 → US2 (it needs attempts and outcomes). US3 needs only Phase 2 and T018; it can run
  alongside US2. US4 needs US3 (the ledger). US5 needs US3 and US4.
- Within a story: pure/provider tasks marked [P] first, then services, then controllers, then e2e.

## Implementation strategy

1. Phase 1–2, then US1 (MVP: online payment works), US2 (safety: no stuck stock, no lost money).
2. US3 + US4 together deliver vendor earnings and payouts; US5 adds administration.
3. Commit after each phase, and run the full gate (T043) before owner sign-off. The live Selcom check (quickstart §6)
   is done by the owner with real credentials after merge.
