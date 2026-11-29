# Ch.3 — Functions of B: prescriptions, dispensing, sales and returns

> **Written by Duy Anh (W08-B3, #69; W09-B1, #76).** Describes `main` at
> `368ae91` (23/11/2026); screenshots on a freshly seeded database (26/11).
> Shortened for the final report by the editor; the facts are unchanged.

This part covers the five use cases that move medicine from the shelf to the
customer and back: taking in a prescription (UC05), dispensing it (UC06),
selling or billing (UC07), taking back a return (UC08), and the patients and
prescribers these documents refer to (UC14). Two decisions shape all of them.
First, only a hand-over or a paid sale moves stock (DEC-05): a prescription, a
preview or a cart reserves nothing, so an abandoned draft leaves the shelf as
it was (FR-45, TC-59). Second, every command that moves stock is one
transaction with a request ID (FR-23), so a double click or a lost response
never moves stock twice.

## Table B.1 — The five use cases at a glance

| Use case | Actor | Input | Output | Stock effect | Rules |
|---|---|---|---|---|---|
| UC05 Take in a prescription | Pharmacist | Patient, prescriber, reference, issue date; per item medicine, strength, quantity, dose, route, days of use | Prescription RECEIVED with `validUntil` = issue date + 5 days; VERIFIED after review | None | BR04, BR10 |
| UC06 Dispense a prescription | Pharmacist | Prescription, quantity per item, request ID; a note when handing over less than outstanding | One dispensing, one line per batch used; status PARTIALLY or FULLY_DISPENSED | `DISPENSE` movement per batch line | BR01–BR04, BR07, BR10 |
| UC07 Record a sale | Cashier | OTC lines and/or one unbilled dispensing; request ID | Receipt `RC-yyyymmdd-nnnn` with prices on the sale date and total | `SALE` movement per batch for OTC lines; none for billed lines | BR01–BR04, BR09 |
| UC08 Process a return | Cashier | Receipt number, quantity per sale line, reason; request ID | Return slip `RT-yyyymmdd-nnnn`, lines *Pending assessment*, refund at the price paid | `RETURN` movement into quarantine of the original batch | BR05, BR11 |
| UC14 Customers and prescribers | Pharmacist, Manager | Customer: name, phone, date of birth, address. Prescriber: licence number, name, clinic | Customer code `KHnnnn`; prescriber with a unique licence number | None | - |

## UC05 — Take in a prescription

The pharmacist records the prescription: patient, prescriber, reference, issue
date and one line per medicine. A patient or prescriber who is not on file can
be created from the same form (FR-15). Each error is shown under its own field,
also for item lines (`items.1.quantityPrescribed`). The system sets
`validUntil` to the issue date plus five days (FR-14) and saves the
prescription as RECEIVED. Before anything can be dispensed, the pharmacist
records the review and the prescription becomes VERIFIED (FR-44). Editing a
verified prescription sends it back to RECEIVED, and after the first
hand-over it cannot be edited (BR07). All checks live in one class,
`PrescriptionValidator`, so verification and dispensing apply the same rules.
Figure B.1 shows the form refusing an item line without a dose.

![Figure B.1 — The prescription form refusing an item line](figures/B01-prescription-dose-required.png)

*Figure B.1 — The prescription form refusing an item line: AMOX500 saved
without a dose, "Dose is required." under the field and nothing saved (TC-47).*

**Tests.** TC-47 and TC-58 pass; 13 e2e tests in `prescriptions.e2e-spec.ts`
and the `BR04-*`, `BR10-*` unit tests.

## UC06 — Dispense against a prescription

For a verified prescription the pharmacist sees, per item, the quantity
prescribed, dispensed and still outstanding. *Preview* proposes the batches in
FEFO order and warns when a batch expires soon or before the end of the
treatment (FR-16); it changes nothing. *Hand over* sends the quantities with a
new request ID. The service checks everything again, because the screen may be
old: the prescription is still valid (BR04, BR10), no item goes above the
prescribed quantity (BR07), and there is enough stock (BR03). A shortage
refuses the hand-over and says how many can be issued (FR-18); handing over
less is only allowed with a note (DEC-02). Then, in one transaction, the
service writes one dispense line and one `DISPENSE` movement per batch and
updates the status to PARTIALLY_DISPENSED or FULLY_DISPENSED (FR-22).

### Code excerpt B.1 — choosing the batches (FEFO)

`src/backend/src/issuing/fefo-allocator.ts`, `allocate` (shortened)

```ts
const eligible = request.batches
  .filter((b) => FefoAllocator.isEligible(b, request.businessDate))
  .sort(compareFefo);
const available = eligible.reduce((sum, b) => sum + b.qtySellable, 0);
if (available < request.quantity) {
  return { ok: false, lines: [], available };
}

const lines: AllocatedLine<B>[] = [];
let remaining = request.quantity;
for (const batch of eligible) {
  if (remaining === 0) break;
  const quantity = Math.min(remaining, batch.qtySellable);
  lines.push({ batch, quantity, warning: ExpiryPolicy.warningFor(/* … */) });
  remaining -= quantity;
}
return { ok: true, lines, available };
```

A batch is eligible when it is ACTIVE, has sellable stock and expires after the
business date (BR02, DEC-01). `compareFefo` sorts by expiry date, then receipt
time, batch number and id (DEC-07), so the result is always the same. The
allocator is all-or-nothing: if the batches cannot cover the request it
returns no lines and the available quantity, which becomes the error message.
It is a plain class, so we unit-test it directly (`BR01-*`, `BR02-*`).

### Code excerpt B.2 — a repeated hand-over returns the first result

`src/backend/src/dispensing/dispensing.service.ts`

```ts
const prescription = await this.lockPrescription(manager, dto.prescriptionId);

// FR-23. Checked after the prescription lock, so a repeat of the same
// request waits for the first one and then finds its stored result.
const done = await manager.findOneBy(ProcessedRequest, {
  requestId: dto.requestId,
});
if (done) {
  if (done.commandType !== COMMAND || done.payloadHash !== payloadHash) {
    throw new Conflict(
      'REQUEST_ID_REUSED',
      'This request ID was already used for a different request.',
      'requestId',
    );
  }
  return done.result as DispenseResultView;
}
```

The check runs after the prescription row is locked, so two copies of the same
request cannot both pass: the second waits and then finds the stored result.
The result is saved in the same transaction as the movements, and a request ID
reused with different content is refused. Figure B.2 shows the preview and the
recorded hand-over.

![Figure B.2 — The dispense tab, preview](figures/B02-dispense-preview.png)

![Figure B.2 — The dispense tab, hand-over recorded](figures/B03-dispense-recorded.png)

*Figure B.2 — The dispense tab: the FEFO preview for RX-20261126-0101, then
the hand-over recorded, 10 of AMOX527102 and nothing outstanding (TC-04).*

When two users reach for the last units at once, the medicine row lock makes
them take turns, and the second one is refused instead of driving stock
negative. This is tested 20 rounds at a time in `races.e2e-spec.ts`
(RACE-01…05).

**Tests.** TC-04 to TC-14, TC-26, TC-27, TC-37, TC-38, TC-54, TC-57, TC-59,
TC-60 and TC-62 pass; 14 e2e tests in `dispensing.e2e-spec.ts`, plus the
`BR01-*`, `BR02-*`, `BR03-*` and `BR07-*` unit tests.

## UC07 — Record a sale

The cashier sells over-the-counter medicines, takes payment for a dispensing
that was already handed over, or both on one receipt. Over-the-counter lines
are taken from the batches that expire first, as in UC06, with one `SALE`
movement per batch. A prescription-only or controlled medicine is refused on
its line (BR04, DEC-09), so the counter cannot bypass UC05 and UC06. Billing a
dispensing posts no movement, because the stock already left at the hand-over
(DEC-05, FR-26), and a dispensing can only be billed once (`ALREADY_BILLED`).
Every line stores the price in force on the sale date (BR09). Money is stored
as `numeric(12,2)` and calculated in whole *xu* (`money.ts`), never as a
floating-point number. Figure B.3 shows a receipt for a billed dispensing.

![Figure B.3 — A receipt for a billed dispensing](figures/B04-billed-receipt.png)

*Figure B.3 — The receipt for a billed dispensing: the price on the sale date,
and "Handed over earlier, no stock movement" (TC-15).*

**Tests.** TC-15, TC-35, TC-36, TC-52, TC-55 and TC-59 pass; 23 e2e tests in
`sales.e2e-spec.ts` and `sales-billing.e2e-spec.ts`; `BR09-01…06` (#228).

## UC08 — Process a return

The cashier finds the sale by its receipt number and sees, per line, how much
was sold, returned and can still be returned. A line that returns too much is
refused (`RETURN_EXCEEDS_SOLD`). In one transaction the ledger's
`receiveReturn` adds each quantity to the **quarantine** of the batch it was
sold from, so sellable stock does not change (BR11, FR-28). The lines are
saved as *Pending assessment* at the price paid, which is the refund. The
original sale is never edited (BR05). The goods stay in quarantine until a
manager releases or rejects them (UC11), so a returned box cannot be sold
again by mistake (TC-63). Figure B.4 shows a return slip.

![Figure B.4 — The return slip](figures/B05-return-slip.png)

*Figure B.4 — The return slip RT-20261126-0001: one LORA10 back from receipt
RC-20261119-0001, refunded at the price paid and Pending assessment (TC-16).*

**Tests.** TC-16, TC-17, TC-18 and TC-50 pass; 14 e2e tests in
`returns.e2e-spec.ts` and the ledger tests for `receiveReturn`.

## UC14 — Customers and prescribers

A customer gets a code `KHnnnn` that never changes. A prescriber's licence
number is unique regardless of letter case and spaces (#205, TC-49). A
prescriber who may no longer prescribe is deactivated, not deleted, so old
prescriptions still show who wrote them. We built the API (list, search,
create, edit, deactivate, activate), the quick-create from the prescription
form, and the two list screens `CustomersPanel` and `PrescribersPanel` (#247).
The phone search ignores spaces and dashes (#279), and a customer's
prescription history opens from the same screen (#291).

**Tests.** TC-49 passes (run 64); run 79 covers the screens (search, add,
edit, deactivate, validation); `parties.e2e-spec.ts` holds the API tests.

## What is not built, and why

- **Cancelling a RECEIVED prescription** that will never be dispensed: no
  requirement defines who may do it (UC05, open question).
- **Pack-unit entry** (BR06, *Could*): quantities are entered in base units
  only; a fractional quantity is refused at every entry point.
