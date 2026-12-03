# Quickstart — Phase 5 Payments, Commission & Payouts

How to prove the phase works. Shapes and routes are in [contracts/api.md](./contracts/api.md), and rules in
[data-model.md](./data-model.md).

## 1. Setup

```
docker compose up -d db db_test minio minio-init
npx prisma migrate dev            # applies <ts>_payments
npm run prisma:seed               # also sets the global commission to 5%
npm run start:dev                 # PAYMENT_PROVIDER=fake in .env for local runs
```

The fake provider decides attempt and payout outcomes from the last digits of the number:
`…000` succeeds, `…001` fails, `…002` stays pending, and anything else stays pending until a notice is posted.
A success notice is simulated with
`POST /api/v1/payments/selcom/notify/<SELCOM_WEBHOOK_TOKEN>` with body `{ "order_id": "<attemptId>" }`. The fake
`paymentStatus` then reports COMPLETED for that attempt.

## 2. Automated gate

```
npm run lint && npm run build && npm test && npm run test:e2e
```

## 3. Manual scenarios (fake provider)

1. **COD unchanged**: check out without `payment` → order placed, sub-orders PENDING, as in Phase 4.
2. **Mobile money success**: check out with `{method:"MOBILE_MONEY", phone:"+255700000000"}` → sub-orders
   AWAITING_PAYMENT, and the vendor's list does not show them. Post the notice → payment PAID, sub-orders PENDING, and
   the vendor now sees them. Post it again → nothing changes.
3. **Forged notice**: post to a wrong token → 404. Post the right token for an attempt the fake reports PENDING → 200
   and no change.
4. **Retry**: check out with `…001` → attempt FAILED. Retry at once with `…000` → PAID. Use `…002`, retry within
   3 minutes → 409. Six attempts → 409 on the sixth.
5. **Expiry**: check out with `…002`, set `payments.deadline_at` to the past, call the payment job → sub-orders CANCELLED,
   stock returned once, payment EXPIRED. Then post a success notice → order unchanged and an open `LATE_PAYMENT` flag.
6. **Card**: check out with `{method:"CARD"}` → `paymentUrl` returned. The notice makes it PAID.
7. **Commission**: set global 5% and one shop to 2.5%. Deliver an online sub-order of 150,000 at 5% → ledger +150,000 /
   −7,500, with the credit available 72 h after delivery. Deliver a COD sub-order of 10,010 at 2.5% → −250 only.
8. **Balance and payout**: backdate credits past 72 h until available ≥ 10,000. Delete today's `payout_runs` row and run
   the payout job → payout PAID, balance falls. Use a payout number ending `…001` → FAILED, reversal entry, balance
   restored. After three failures → shop paused and flagged. Admin retry → new payout.
9. **Debt settlement**: a shop with only COD deliveries shows `owed`. An admin records a settlement equal to the amount
   owed → `owed` becomes 0. A settlement above the amount owed → 409.
10. **Refund due**: a paid order whose vendor rejects → `REFUND_DUE` flag for the subtotal. The admin settles it with a
    reference. Settling it again → 409.
11. **Admin summary**: `GET /admin/finance/summary` for today matches the scenarios above.
12. **Access**: a customer or vendor calling `/admin/*` money routes → 403. A vendor reading another shop's ledger is not
    possible (there are only `/me` routes).

## 4. Performance (SC-008)

Use the Phase 4 throwaway-database approach (scratchpad scripts) with 10,000 orders and 2,000 ledger entries per
shop, at 100 concurrent users: checkout with MOBILE_MONEY on the fake provider, balance, ledger page and
attempt start. Target p95 < 1 s.

## 5. Recording results

Add "Validation results (date)" here, with gate counts, scenario outcomes and the p95 table, as in Phase 4.

## 6. Live Selcom check (owner, after merge, with real credentials)

Selcom has no test mode. With `PAYMENT_PROVIDER=selcom` and the owner's keys on a reachable `PUBLIC_BASE_URL`:
one 1,000 TZS M-Pesa payment, one 1,000 TZS card payment, and one 1,000 TZS payout to the owner's own number. Check
that the signing (R4) is accepted, the webhook arrives and is confirmed, and the payout is reported PAID. If the
signing is rejected, only `selcom-signing.ts` changes.
