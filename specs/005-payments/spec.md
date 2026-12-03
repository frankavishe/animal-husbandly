# Feature Specification: Payments, Commission & Payouts

**Feature Branch**: `005-payments`

**Created**: 2026-12-03

**Status**: Draft

**Input**: User description: "Phase 5 — Payments, commission, ledger & payouts for the Animal Husbandry Marketplace (Tanzania, TZS, integer amounts). Aggregator Selcom (mobile money M-Pesa, Mixx by Yas, Airtel Money, HaloPesa, plus card) behind a provider interface with a fake provider for tests; commission is one global percentage set by ADMIN plus an optional per-shop override; vendor payouts are disbursed automatically through Selcom to the vendor's saved payout account; COD orders also accrue commission the vendor owes the platform; online payments expire and can be retried. (US1, P1) Pay online at checkout. (US2, P1) Payment expiry and retry; late payments are flagged, never lost. (US3, P1) Commission and an append-only ledger written on delivery. (US4, P1) Vendor balance and automatic payouts. (US5, P2) Admin sets rates, oversees payments, ledger and payouts, and handles flagged items. Out of scope: automated refunds, delivery fees, reviews, notifications, coupons, partial payments, multi-currency."

## Clarifications

### Session 2026-12-03

- Q: Which payment aggregator? → A: Selcom, for mobile money (M-Pesa, Mixx by Yas, Airtel Money, HaloPesa) and card. A simulated provider stands in for tests.
- Q: How is commission set? → A: One global percentage set by an administrator, with an optional per-shop override.
- Q: How are vendors paid? → A: Automatically, by disbursement through the aggregator to the shop's saved payout account.
- Q: Do cash-on-delivery orders earn commission? → A: Yes; the vendor keeps the cash and owes the commission to the platform.
- Q: What happens to unpaid online orders? → A: They expire after a time limit and their stock returns; until then the customer may retry payment.
- Q: Are refunds of online payments automated in this phase? → A: No. Money that must go back to a customer is recorded as refund due and settled by an administrator outside the system.
- Q: How long are earnings from a delivered online sale held before payout? → A: 72 hours.
- Q: How often are payouts made and above what amount? → A: Once a day, to shops with at least 10,000 TZS available.
- Q: How is cash-sale commission settled when online earnings do not cover it? → A: The vendor pays the platform outside the system and an administrator records the payment as a settlement entry with a reference.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Pay online at checkout (Priority: P1)

A buyer who does not want to hand over cash chooses to pay online when placing the order: with mobile money,
by approving a prompt on their phone, or by card on a secure payment page. Shops only see the order once it is
paid.

**Why this priority**: Online payment is the main reason for this phase; live-animal sales are large amounts that
buyers and sellers prefer not to settle in cash.

**Independent Test**: Check out a two-shop cart choosing mobile money, confirm the order awaits payment and no
vendor sees it; deliver a valid success notice from the provider and confirm the order is paid and both shops
see PENDING sub-orders; send the same notice again and confirm nothing changes.

**Acceptance Scenarios**:

1. **Given** a valid cart, **When** the customer checks out choosing cash on delivery, **Then** the order is
   placed exactly as before this phase.
2. **Given** a valid cart, **When** the customer checks out choosing mobile money with a valid +255 number,
   **Then** the order is created with every sub-order AWAITING_PAYMENT, stock is taken, the cart is emptied, a
   payment request for the order total is sent to that number, and the customer is told to approve it on their
   phone.
3. **Given** a valid cart, **When** the customer checks out choosing card, **Then** the order is created as in
   scenario 2 and the customer receives a link to a secure payment page for the order total.
4. **Given** an order awaiting payment, **When** the provider sends a genuine notice that the payment
   succeeded for the full amount, **Then** the payment is PAID, every sub-order becomes PENDING, each status
   change is recorded as made by the marketplace, and the shops can now see and act on them.
5. **Given** a notice whose authenticity check fails, **When** it arrives, **Then** it is rejected and nothing
   changes.
6. **Given** an already processed notice, **When** the same notice arrives again, including at the same
   moment, **Then** it is acknowledged and nothing changes a second time.
7. **Given** an attempt, **When** the provider reports that it failed, was declined or was cancelled by the
   customer, **Then** the attempt is
   marked FAILED with the provider's reason, the order keeps awaiting payment, and the customer can retry.
8. **Given** an order awaiting payment, **When** a vendor lists or opens their sub-orders, **Then** it is not
   shown; **When** the vendor tries to change it, **Then** it is reported as not found.
9. **Given** an own order, **When** the customer opens it, **Then** they see the payment method, payment status
   and every attempt with its outcome, but never full card details.

---

### User Story 2 - Retry or let an unpaid order expire (Priority: P1)

A buyer whose phone prompt timed out, or who had too little balance, tries again on the same order. An order
that is never paid does not hold the shop's stock for ever.

**Why this priority**: Without expiry, unpaid orders would block stock; without retry, every failed prompt would
force the buyer to rebuild the cart.

**Independent Test**: Fail one attempt, retry and succeed; separately let an order pass its time limit and
confirm it is cancelled with stock returned once; then deliver a late success notice and confirm it is recorded
and flagged.

**Acceptance Scenarios**:

1. **Given** an order awaiting payment whose last attempt failed, **When** the customer retries with the same
   or another method or number, **Then** a new attempt is started for the same order and total.
2. **Given** an attempt still waiting for an outcome, **When** the customer retries within 3 minutes of it
   starting, **Then** it is refused as a payment already in progress; **After** 3 minutes a retry is allowed.
3. **Given** an order that has had 5 attempts, **When** the customer retries again, **Then** it is refused naming
   the limit.
4. **Given** an order still awaiting payment 30 minutes after it was placed, **When** the time limit passes,
   **Then** every sub-order becomes CANCELLED by the marketplace with a reason saying payment was not received,
   its stock returns exactly once, and the order is EXPIRED for payment.
5. **Given** an order awaiting payment, **When** the customer cancels it, **Then** every sub-order becomes
   CANCELLED, stock returns exactly once, and further attempts are refused.
6. **Given** an expired or cancelled unpaid order, **When** a genuine success notice for one of its attempts
   arrives, **Then** the money is recorded as received, the order is not revived, and the payment is flagged for
   an administrator as a late payment with the full amount refund due.
7. **Given** an order already paid, **When** a success notice for a second attempt arrives, **Then** it is
   recorded and flagged as a duplicate payment with that amount refund due; the order is unchanged.
8. **Given** a success notice whose amount or currency differs from the order total, **When** it arrives,
   **Then** the order is not marked paid and the payment is flagged for an administrator.
9. **Given** an attempt with no outcome, **When** the order approaches its time limit, **Then** the
   marketplace asks the provider for the attempt's outcome and applies it before deciding to expire the order.

---

### User Story 3 - Earn commission on every delivered sale (Priority: P1)

When a shop delivers an order, the marketplace takes its commission and the shop's earnings are recorded in a
permanent ledger: online sales credit the shop, cash sales record the commission the shop owes.

**Why this priority**: Commission is the platform's income and the ledger is what vendor payouts are based on;
both must be exact from the first sale.

**Independent Test**: With a global rate of 5% and one shop overridden to 3%, deliver one online and one cash
sub-order per shop and confirm the ledger entries and rounding; change the rates and confirm already placed
orders keep their rate.

**Acceptance Scenarios**:

1. **Given** a global rate of 5% and no override, **When** a customer checks out, **Then** each sub-order records
   the rate 5% that will apply to it.
2. **Given** a shop with a 3% override, **When** a customer checks out, **Then** that shop's sub-order records
   3%; other shops' sub-orders record the global rate.
3. **Given** a paid online sub-order with subtotal 150,000 TZS at 5%, **When** the vendor marks it DELIVERED,
   **Then** in the same step the ledger gains a sale credit of 150,000 and a commission debit of 7,500, and the
   shop's balance grows by 142,500.
4. **Given** a cash-on-delivery sub-order with subtotal 150,000 TZS at 5%, **When** it is DELIVERED, **Then** in
   the same step the ledger gains only a commission debit of 7,500, owed by the shop.
5. **Given** a subtotal of 10,010 TZS at 2.5%, **When** it is DELIVERED, **Then** the commission is 250 TZS
   (250.25 rounded to the nearest shilling, halves rounded up).
6. **Given** a sub-order placed at 5%, **When** the global rate or the shop's override changes before delivery,
   **Then** the sub-order is still charged 5%.
7. **Given** a sub-order that is REJECTED or CANCELLED, **Then** no ledger entry is ever written for it.
8. **Given** any ledger entry, **When** anyone tries to change or remove it, **Then** it is impossible; corrections
   are new entries.

---

### User Story 4 - See my balance and get paid automatically (Priority: P1)

A vendor sees what they have earned, what is still on hold, what they owe from cash sales, and every payout.
Money they have earned arrives on their mobile-money number or bank account without them having to ask.

**Why this priority**: Vendors will not accept online payments unless they are paid out reliably and can check
every shilling.

**Independent Test**: Deliver online sub-orders until the shop's available balance passes the payout minimum, run
the payout, confirm the payout succeeds and the balance drops; make the next disbursement fail and confirm the
money returns to the balance.

**Acceptance Scenarios**:

1. **Given** a shop with ledger entries, **When** its vendor views the balance, **Then** they see the amount on
   hold, the available amount, and any amount owed, which add up to the sum of their ledger entries.
2. **Given** a shop, **When** its vendor lists ledger entries, **Then** they see only their own, paginated, newest
   first, each with type, amount, related order number, and when it becomes available.
3. **Given** a credit, **When** it is younger than the hold period, **Then** it counts as on hold; **After** the
   hold period it counts as available. Commission debits count immediately.
4. **Given** a shop whose available balance has reached the payout minimum and a saved payout account, **When**
   the next payout run happens, **Then** one payout of the full available balance is created, the balance is
   debited by that amount, and the money is sent to the payout account as it was at that moment.
5. **Given** a payout being processed, **When** the provider reports success (in its reply or when the
   marketplace checks the payout's status), **Then** the payout becomes PAID with the provider's reference; a
   repeated report changes nothing.
6. **Given** a payout being processed, **When** the provider reports failure, **Then** the payout becomes FAILED
   with the reason and a compensating entry returns the amount to the balance in the same step.
7. **Given** a shop whose last 3 payouts failed, **When** the next run happens, **Then** no payout is attempted and
   the shop is flagged for an administrator until its payout account is changed or an administrator retries.
8. **Given** a shop without a payout account, or SUSPENDED, or whose owner is deactivated, **When** a payout run
   happens, **Then** no payout is made and the balance is kept.
9. **Given** a shop whose ledger sum is negative, **Then** the vendor sees the amount owed and no payout is made.
10. **Given** another shop's balance, ledger or payouts, **When** a vendor asks for them, **Then** they are not
    shown.

---

### User Story 5 - Admin manages money (Priority: P2)

An administrator sets the commission rates, looks up any payment, ledger or payout, and deals with what needs a
person: late and duplicate payments, refunds due, stuck or failing payouts, and cash commission owed by shops.

**Why this priority**: Money flows without it, but problems need someone to resolve them and the business needs
to tune its rates.

**Independent Test**: As admin, change the global rate and one shop's override and confirm the history; open the
flagged items queue, mark a refund as settled with a reference, retry a failed payout, and confirm customers and
vendors cannot use any of it.

**Acceptance Scenarios**:

1. **Given** an admin, **When** they set the global rate to a value from 0% to 50% with at most two decimal
   places, **Then** it applies to checkouts from then on and the change is recorded with the old and new value,
   who and when; values outside that range are refused.
2. **Given** an admin, **When** they set or remove a shop's override, **Then** it applies to that shop's
   checkouts from then on and the change is recorded the same way.
3. **Given** many payments, **When** an admin lists them, **Then** results are paginated, newest first, and
   filterable by status, method, order number and date range.
4. **Given** flagged items (late payment, duplicate payment, amount mismatch, refund due, payout stuck or
   repeatedly failing), **When** an admin opens the queue, **Then** every open item is listed with its reason
   and amount.
5. **Given** a refund-due item, **When** an admin marks it settled with a reference of up to 100 characters,
   **Then** it leaves the queue with who, when and the reference recorded; marking it settled twice is refused.
6. **Given** a FAILED payout or a shop with paused payouts, **When** an admin retries, **Then** a new payout is
   started at once for the current available balance, if it is above zero.
7. **Given** a shop, **When** an admin views it, **Then** they see its balance, ledger and payouts as the vendor
   does, plus who changed its commission rate.
8. **Given** a date range, **When** an admin asks for totals, **Then** they see commission earned from online and
   cash sales, money received, money paid out, and refunds due and settled in that range.
9. **Given** a shop owing 20,000 TZS from cash sales, **When** an admin records a settlement of 20,000 with a
   reference, **Then** the shop's ledger gains a settlement credit and it owes nothing; **When** they record more
   than is owed, or without a reference, **Then** it is refused.
10. **Given** a customer or vendor, **When** they use any money administration operation, **Then** access is
    denied.

---

### Edge Cases

- A success notice arrives at the same moment as the expiry → exactly one wins: either the order is paid and not
  cancelled, or it is cancelled and the payment is flagged as late; stock returns at most once.
- A success notice arrives while the customer cancels the unpaid order → same rule as above.
- The provider is unreachable when starting an attempt → the order is still created and awaits payment, the
  attempt is FAILED with a clear reason, and the customer can retry.
- A notice refers to an unknown attempt → it is rejected and logged; nothing changes.
- Notices for one attempt arrive out of order (success then failure) → the first final outcome stands; the later
  one is recorded and ignored.
- A paid online sub-order is rejected, cancelled or expires before the vendor answers → its subtotal becomes
  refund due to the customer; other sub-orders are unaffected.
- A paid order with all sub-orders cancelled → the whole amount is refund due, one item per sub-order.
- Checkout repeated with the same submission key → the original order and its payment are returned; no new
  attempt is started unless the customer explicitly retries.
- The open-order limit of 10 counts orders awaiting payment.
- The vendor's 48-hour response time limit starts when a sub-order becomes PENDING, which for online orders is
  when payment succeeds.
- The payout account changes while a payout is processing → that payout goes to the account it was made for;
  later payouts use the new account.
- The provider's reply to a payout is "in progress" or unclear → the marketplace asks the provider for the outcome; a payout still unresolved
  after 24 hours is flagged for an administrator and its amount stays debited until resolved.
- Two payout runs overlap → a shop never has more than one payout processing.
- The commission on a tiny subtotal rounds to 0 → no commission entry is written; a sale credit is still written
  for online orders.
- A shop is suspended with money on hold → the money stays and is paid out once the shop is approved again.
- A rate change is made while checkouts are in progress → each sub-order records either the old or the new rate,
  never a mix within one sub-order.

## Requirements *(mandatory)*

### Functional Requirements

**Paying**

- **FR-001**: At checkout the customer MUST choose cash on delivery, mobile money (with a +255 mobile number) or
  card. Cash on delivery MUST behave as in Phase 4, apart from FR-021 and FR-022.
- **FR-002**: An online checkout MUST create the order, take stock and empty the cart exactly as a cash checkout,
  but with every sub-order AWAITING_PAYMENT, and MUST start a first payment attempt for the order total.
- **FR-003**: A mobile-money attempt MUST send a payment prompt to the given number; a card attempt MUST give the
  customer a link to the provider's secure payment page. The marketplace MUST NOT receive or store card numbers.
- **FR-004**: The marketplace MUST accept payment and payout notices from the provider only after verifying they
  are genuine; others MUST be rejected without effect.
- **FR-005**: Each notice MUST take effect at most once, however often or simultaneously it arrives. The first
  final outcome of an attempt MUST stand.
- **FR-006**: A genuine success for the full order total on an order awaiting payment MUST, in one step, mark the
  payment PAID and move every AWAITING_PAYMENT sub-order to PENDING, recorded as made by the marketplace.
- **FR-007**: Sub-orders AWAITING_PAYMENT MUST NOT be visible to or changeable by vendors.
- **FR-008**: Customers MUST see, for their own orders, the payment method, payment status and every attempt with
  its method, masked number, time and outcome.

**Retry and expiry**

- **FR-009**: While an order awaits payment, the customer MUST be able to start a new attempt with any online
  method, unless an attempt started less than 3 minutes ago is still without outcome, or 5 attempts have been made.
- **FR-010**: An order still awaiting payment 30 minutes after placement MUST be expired within a further 5
  minutes (or within 5 minutes of service returning after an outage): every sub-order becomes CANCELLED by the
  marketplace with a standard reason and its stock returns exactly once. Before expiring, attempts without an
  outcome MUST be checked with the provider.
- **FR-011**: The customer MUST be able to cancel a whole order awaiting payment, with the same effect on
  sub-orders and stock as expiry.
- **FR-012**: Money received for an order that is expired, cancelled or already paid, or whose amount differs
  from the order total, MUST be recorded as received and flagged for an administrator with the refund due; it
  MUST NOT revive or change the order.

**Commission and ledger**

- **FR-013**: Admins MUST be able to set one global commission rate and, per shop, an optional override, each
  from 0% to 50% with at most two decimal places. Every change MUST be recorded with old value, new value, admin
  and time, and MUST NOT be edited or removed.
- **FR-014**: Each sub-order MUST record, at checkout, the rate that applies to it (shop override, else global).
  Later rate changes MUST NOT affect it.
- **FR-015**: Commission MUST be the sub-order subtotal times its rate, rounded to the nearest whole TZS, halves
  rounded up.
- **FR-016**: When a sub-order becomes DELIVERED, in the same step: for an online sub-order the shop's ledger MUST
  gain a sale credit of the subtotal and a commission debit; for a cash sub-order, a commission debit only. A
  commission of 0 writes no commission entry.
- **FR-017**: Each delivered sub-order MUST produce its entries exactly once. REJECTED and CANCELLED sub-orders
  MUST produce none.
- **FR-018**: Ledger entries MUST be whole TZS, MUST NOT be edited or removed, and MUST each name the shop, type,
  amount, related sub-order or payout, and time. Corrections MUST be new compensating entries.

**Balances and payouts**

- **FR-019**: A shop's balance MUST equal the sum of its ledger entries and MUST be shown as on hold, available
  and owed. A sale credit MUST be on hold for 72 hours after delivery; debits MUST count at once.
- **FR-020**: Payouts MUST be made automatically once a day to every shop whose available balance is at least
  10,000 TZS and that has a payout account, is APPROVED, has an active owner, has no payout in progress and whose
  payouts are not paused. A payout MUST be for the full available balance and MUST debit it in the same step it
  is created. A run missed during an outage MUST happen within 1 hour of service returning.
- **FR-021**: Commission owed on cash sales MUST be deducted from the shop's online earnings. Admins MUST be able
  to record a settlement the vendor paid outside the system (amount 1 TZS up to the amount owed, reference 1–100
  characters), which credits the shop's balance at once and is shown to the vendor.
- **FR-022**: A payout MUST copy the payout account details at creation, move REQUESTED → PROCESSING → PAID or
  FAILED, record the provider reference and any failure reason, and on failure return the amount with a
  compensating entry in the same step.
- **FR-023**: After 3 consecutive failed payouts, automatic payouts for that shop MUST pause until its payout
  account changes or an administrator retries. Payouts without an outcome after 24 hours MUST be flagged.
- **FR-024**: A shop MUST NOT have more than one payout REQUESTED or PROCESSING at a time.
- **FR-025**: Vendors MUST be able to view only their own balance, ledger entries (paginated, newest first,
  filterable by type and date) and payouts (paginated, newest first).

**Administration**

- **FR-026**: Admins MUST be able to list and view all payments and attempts (filterable by status, method,
  order number and date range), all payouts (filterable by status, shop and date range), and any shop's balance
  and ledger.
- **FR-027**: Admins MUST have a queue of open flagged items: late payments, duplicate payments, amount mismatches,
  refunds due from paid sub-orders that were rejected, cancelled or expired, and stuck or paused payouts.
- **FR-028**: Admins MUST be able to mark a refund-due item settled with a reference (1–100 characters), once,
  recording who and when.
- **FR-029**: Admins MUST be able to retry a failed payout or resume a paused shop, starting a payout at once.
- **FR-030**: Admins MUST be able to see totals for a date range: commission from online and from cash sales,
  money received, money paid out, cash-commission settlements recorded, and refunds due and settled.

**Integrity**

- **FR-031**: Every change of money, stock or payment status MUST happen in one step with the records that cause
  it; a failure MUST leave nothing half done.
- **FR-032**: Payments, attempts, ledger entries, payouts, rate changes and flagged-item resolutions MUST NOT be
  deleted, and their history MUST NOT be edited.
- **FR-033**: For every order, the money recorded as received for it MUST equal its total plus any flagged
  surplus; for every shop, the balance MUST equal credits minus debits.
- **FR-034**: Responses MUST NOT expose provider credentials, full card or account numbers to anyone, or one
  user's payment details to another; payout account numbers MUST be masked for everyone except the owning
  vendor.
- **FR-035**: All new operations MUST follow the platform's existing conventions: versioned API, request
  validation rejecting unknown fields, one error shape, interactive documentation, paginated lists and
  role-based access.

### Key Entities

- **Payment**: The money due for one online order: method, amount, status (AWAITING_PAYMENT, PAID, EXPIRED,
  CANCELLED), paid time.
- **Payment Attempt**: One request to the provider for a payment: method, masked number, provider reference,
  status (PENDING, SUCCEEDED, FAILED), failure reason, start and end time.
- **Provider Notice**: A record of every notice received from the provider, used to apply each one only once.
- **Commission Rate**: The global rate and per-shop overrides, each with an append-only change history.
- **Ledger Entry**: A permanent money movement on a shop's balance: SALE_CREDIT, COMMISSION_DEBIT, PAYOUT_DEBIT,
  PAYOUT_REVERSAL, DEBT_SETTLEMENT, amount, related sub-order or payout,
  available-from time.
- **Payout**: One disbursement to a shop: amount, copied account details, status (REQUESTED, PROCESSING, PAID,
  FAILED), provider reference, failure reason.
- **Flagged Item**: Something needing an administrator: kind, amount, related payment, sub-order or payout,
  status (OPEN, SETTLED), settlement reference.
- **Order, Sub-order** (existing): gain payment method choice, AWAITING_PAYMENT status, the applied commission
  rate and, for sub-orders, the time they became PENDING.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A customer with a saved address can go from cart to a paid mobile-money order in under 3 minutes,
  not counting the time spent approving the prompt on their phone.
- **SC-002**: 100% of repeated or simultaneous provider notices take effect exactly once, and 100% of forged
  notices are rejected (verified by automated tests).
- **SC-003**: 100% of unpaid orders past their time limit are cancelled with stock returned exactly once, and 0
  payments received for them are lost: each is either applied or flagged (verified by automated tests, including
  races between payment, expiry and cancellation).
- **SC-004**: For 100% of delivered sub-orders, the ledger holds exactly the entries FR-016 requires, with
  commission matching FR-015 for every rounding case tested.
- **SC-005**: At any moment, each shop's shown balance equals the sum of its ledger entries, and the sum of all
  payouts PAID never exceeds the sum of credits made available (verified by automated tests).
- **SC-006**: 100% of failed payouts return their full amount to the shop's balance exactly once.
- **SC-007**: 0 responses expose another user's payments, another shop's balance, ledger or payouts, or data
  excluded by FR-034 (verified by automated tests).
- **SC-008**: 95% of checkouts, payment starts, balance views and ledger pages complete in under 1 second with
  100 concurrent users, not counting the provider's own response time.
- **SC-009**: 100% of new operations appear in the interactive documentation.

## Assumptions

- Selcom is the only provider in this phase. A simulated provider with the same behaviour is used in automated
  tests and local development; no test ever calls the real provider.
- Selcom can pay out to both mobile-money and bank payout accounts; this is confirmed during planning, and if bank
  payouts are not possible, bank-account shops are flagged for an administrator instead of being paid.
- Provider fees on incoming payments and on payouts are borne by the platform; the vendor receives the full
  payout amount and the customer pays exactly the order total.
- The initial global commission rate is 5% until an administrator changes it.
- The 72-hour hold, daily payout run, 10,000 TZS payout minimum, 30-minute payment time limit, 3-minute retry wait, 5-attempt limit, 24-hour payout alert and 3-failure pause
  are fixed in this phase and the same for everyone.
- A payment covers one whole order; partial and split payments are not supported.
- Refunds are not paid by the system: an administrator pays them back outside the system and records the
  reference.
- Customers do not confirm receipt; the vendor's DELIVERED mark triggers the ledger, as in Phase 4.
- Out of scope: automated refunds, chargebacks, delivery fees, reviews, notifications (SMS, email), coupons,
  partial payments, multi-currency, invoices and tax reports.
- Depends on accounts and addresses (Phase 1), shops and payout accounts (Phase 2), listings (Phase 3), and cart
  and orders (Phase 4).
