# Implementation Plan: Payments, Commission & Payouts

**Branch**: `005-payments` | **Date**: 2026-12-03 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/005-payments/spec.md`

## Summary

Add online payment through Selcom (mobile-money push and card hosted page) alongside cash on delivery. Online orders
take stock at checkout and wait in AWAITING_PAYMENT, hidden from vendors, until a success is confirmed with Selcom. They
expire after 30 minutes with stock returned exactly once. Customers can retry up to 5 attempts. Late, duplicate and
mismatched money, and refunds due on paid orders that are cancelled, are flagged for an admin. Each sub-order snapshots
a commission rate (global, or shop override in basis points). On delivery, an append-only ledger records the sale credit
(held for 72 h) and the commission debit; COD sub-orders record the commission debit only. A daily run pays each eligible
shop's available balance (≥ 10,000 TZS) through Selcom Wallet Cashin or Qwiksend. Failures reverse the debit, and 3
failures in a row pause the shop. Admins set rates, record settlements of cash commission, settle refunds and see totals.

## Technical Context

**Language/Version**: TypeScript (strict) on Node.js 24 LTS

**Primary Dependencies**: Existing stack (NestJS 11, Prisma 6, class-validator, @nestjs/swagger). Selcom is called with
Node's global `fetch` and `node:crypto`. No new npm dependencies.

**Storage**: PostgreSQL 16. 10 new tables, 9 new enums, 2 enum extensions and 3 new sub-order columns. CHECKs, partial
unique indexes and append-only triggers are in raw SQL in the migration.

**Testing**: Jest unit tests: signing, commission rounding, balance figures, transition table, outcome application, payout
state machine, eligibility and pause, mappers and masking. Supertest e2e against `db_test` with
`PAYMENT_PROVIDER=fake`, covering notice replay and races between payment, expiry and cancel, ledger sums, and payout
failure and reversal.

**Target Platform**: Linux/Windows server, container-friendly

**Project Type**: web-service (backend only)

**Performance Goals**: p95 < 1 s for checkout, attempt start, balance and ledger pages at 100 concurrent users (SC-008),
excluding provider latency. Balance is computed as `SUM` over `(vendor_id, available_at)`.

**Constraints**: 30-minute payment deadline, expired within 5 minutes after it; a 3-minute retry wait; 5 attempts;
72-hour hold; daily payouts ≥ 10,000 TZS; 24-hour payout alert; pause after 3 failures; rates 0–50% in 0.01% steps.
Selcom has no sandbox and does not sign webhooks (research R1, R3).

**Scale/Scope**: 20 new endpoints plus the extended checkout, 10 tables, 1 migration, 12 env keys, 2 background job services.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Modular NestJS | PASS | New `payments` and `payouts` modules, both named in the constitution. The graph is acyclic: `orders → payouts → payments`, `orders → payments`, `payouts → vendors`. Order effects of a payment go through hooks that `orders` registers (R13). Raw SQL is justified below. |
| II. Domain Integrity | PASS | The catalogue is unchanged. |
| III. Money Safety | PASS | All amounts are BIGINT whole TZS and rates are integer basis points. Commission uses bigint half-up arithmetic. Each money or stock change runs in one transaction, serialised by payment and ledger-account row locks. Ledger entries, attempts, notices, rate changes and payouts are append-only (triggers on the ledger); every correction is a new entry (reversal, settlement). |
| IV. API Contract First | PASS | `/api/v1`, Swagger on every route (including the callback), whitelisting DTOs, the same error shape, paginated lists. |
| V. Security by Default | PASS (see note) | Every route declares roles. Credentials come from validated env values and are never logged. Card data never reaches the marketplace. Numbers are masked. **Webhook "signature"**: Selcom does not sign checkout webhooks. Each notice is authenticated by a secret URL token, and its content is confirmed with a signed status query before any effect. Processing is idempotent per attempt (R3, R5). |
| VI. Test Discipline | PASS | Unit tests for every service, and e2e tests for customer payments, the callback, vendor money, admin money, races and DB constraints. |
| VII. Phased Delivery | PASS | The provider seam is introduced now because this phase needs it. There is no refund automation, notification, or scheduler or queue library. |

Post-design re-check: PASS. The only deviations are listed in Complexity Tracking.

## Project Structure

### Documentation (this feature)

```text
specs/005-payments/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/api.md
├── checklists/requirements.md
└── tasks.md            # /speckit-tasks
```

### Source Code (repository root)

```text
prisma/
├── schema.prisma                       # + enums, payments … payout_runs; SubOrder columns
├── migrations/<ts>_payments/           # CHECKs, partial uniques, ledger trigger, backfill
└── seed.ts                             # commission_settings global_bps = 500
src/
├── config/env.validation.ts            # + payment/payout keys (contracts §Configuration)
├── payments/
│   ├── payments.module.ts              # exports PaymentsService, PaymentOutcomeService, FlagsService, PAYMENT_PROVIDER
│   ├── provider/
│   │   ├── payment-provider.ts         # interface + normalised result types
│   │   ├── selcom.provider.ts (+ .spec)
│   │   ├── selcom-signing.ts (+ .spec)
│   │   └── fake.provider.ts (+ .spec)
│   ├── payments.service.ts (+ .spec)   # createForOrder(tx), startAttempt, cancelUnpaid, views
│   ├── payment-outcome.service.ts (+ .spec)  # apply confirmed outcome; flags; order hooks
│   ├── payment-jobs.service.ts (+ .spec)     # attempt checker + payment expiry
│   ├── flags.service.ts (+ .spec)
│   ├── payment-notices.controller.ts   # POST /payments/selcom/notify/:token
│   ├── payment.mapper.ts (+ .spec)     # masking
│   └── dto/
├── payouts/
│   ├── payouts.module.ts               # exports CommissionService, LedgerService
│   ├── commission.service.ts (+ .spec) # rates, history, effective rate, commissionOf()
│   ├── ledger.service.ts (+ .spec)     # lockAccount, postDelivery(tx), settle, balance, list
│   ├── payouts.service.ts (+ .spec)    # eligibility, create, send, resolve, pause
│   ├── payout-jobs.service.ts (+ .spec)
│   ├── bank-codes.ts
│   ├── vendor-money.controller.ts      # /vendors/me/balance|ledger|payouts
│   ├── payout.mapper.ts (+ .spec)
│   └── dto/
├── orders/
│   ├── order-status.ts                 # + AWAITING_PAYMENT, pay/expirePayment/cancelUnpaid, returnsStock
│   ├── sub-order-transitions.service.ts# + applyInTx; ledger on deliver; REFUND_DUE flag
│   ├── checkout.service.ts             # payment choice, commission snapshot, createForOrder
│   ├── order-payments.service.ts (+ .spec)   # hooks onPaid/onUnpaidEnd; registered on init
│   ├── order-expiry.service.ts         # uses pending_since
│   ├── vendor-orders.service.ts        # hide never-paid sub-orders
│   ├── orders.controller.ts            # + payment-attempts, cancel
│   └── order.mapper.ts / dto           # payment block, commissionBps
├── admin/
│   ├── admin-money.controller.ts       # commission, payments, payouts, balances, settlements, flags, summary
│   └── admin.module.ts                 # imports PaymentsModule, PayoutsModule
└── app.module.ts                       # + PaymentsModule, PayoutsModule
test/
├── utils.ts                            # reset new tables; fake-provider helpers; backdating helpers
├── payments.e2e-spec.ts                # checkout online, attempts, retry, cancel, expiry, notices
├── payment-races.e2e-spec.ts           # notice×expiry, notice×cancel, notice×notice
├── ledger.e2e-spec.ts                  # delivery entries, rounding, holds, balances, triggers
├── payouts.e2e-spec.ts                 # run, failure/reversal, pause, stuck, eligibility
├── admin-money.e2e-spec.ts
└── vendor-orders.e2e-spec.ts           # + unpaid hidden
.env.example, .env.test, README.md      # keys; Payments & Payouts section
```

**Structure Decision**: Same single NestJS project. `payments` owns the provider and the money coming in. `payouts` owns
rates, the ledger and the money going out. `orders` stays the only place sub-order statuses change. Vendor routes stay
under `/vendors/me/`, and admin routes live in `admin`.

## Requirement Coverage

| Requirements | Where |
|---|---|
| FR-001–003 | `checkout.service.ts`, `payments.service.ts`, providers; R2, R6 |
| FR-004–006 | `payment-notices.controller.ts`, `payment-outcome.service.ts`; R3, R5 |
| FR-007 | `vendor-orders.service.ts` (`pending_since`); R7 |
| FR-008 | `payment.mapper.ts`, `order.mapper.ts` |
| FR-009–011 | `payments.service.ts`, `payment-jobs.service.ts`, `order-payments.service.ts`; R5–R7 |
| FR-012 | `payment-outcome.service.ts`, `flags.service.ts`; R8 |
| FR-013–015 | `commission.service.ts`; R9 |
| FR-016–018 | `ledger.service.ts` from `applyInTx`; DB uniques and trigger; R9 |
| FR-019, FR-021 | `ledger.service.ts` balance and settle; R9 |
| FR-020, FR-022–024 | `payouts.service.ts`, `payout-jobs.service.ts`; R10 |
| FR-025 | `vendor-money.controller.ts` |
| FR-026–030 | `admin-money.controller.ts`, services above |
| FR-031–033 | transactions, row locks, constraints; ledger/payment e2e sums |
| FR-034 | mappers, logging wrapper; R12 |
| FR-035 | all controllers and DTOs |

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| Webhook authenticated by URL token + status re-query, not a signature | Constitution V; Selcom documents no checkout webhook signature (R3) | Trusting the body is forgeable; IP allow-listing has no published ranges |
| `$queryRaw` row locks (payments, attempts, ledger_accounts), bound parameters | FR-005, FR-010–012, FR-024, FR-033 under concurrency | Prisma has no `FOR UPDATE`; SERIALIZABLE needs retries everywhere |
| Raw SQL `SUM` for balances and finance totals with bound parameters | FR-019, FR-030 performance | Prisma `aggregate` cannot sum conditionally by `available_at` in one query |
| Raw SQL CHECKs, partial unique indexes and an append-only trigger in the migration | Principle III; FR-017, FR-018, FR-024 | Prisma schema cannot express them |
| In-process timers for the payment checker, expiry and daily payout | FR-010, FR-020, FR-023 | A scheduler/queue library adds infrastructure for three small jobs; `payout_runs` makes the daily run once-only across instances |
| `fake` payment provider in the codebase | Selcom has no test mode (R1); VI requires e2e coverage | Calling live Selcom in tests moves real money |
