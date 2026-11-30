# Ch.3 — Functions of A: catalogue, prices, suppliers, goods receipts and stock lookup

> **W09-A1 (#73), written by Tiến.** Describes `v1.0.2` (27/11/2026).
> Screenshots were taken on `main` at `9063509` (22/11/2026) with a database
> migrated and seeded from scratch, signed in as `manager`.

My part covers the five use cases that bring medicine into the pharmacy and
let everyone see what is on the shelf: the catalogue (UC01), prices over time
(UC13), suppliers (UC02), goods receipts (UC03) and stock lookup (UC04). UC13
is a Should item that I built after we passed the week 7 gate. The goods
receipt is the only command here that changes stock, and it does so only
through `StockLedger` (§3.2.3).

## Table A.1 — The five use cases at a glance

| Use case | Actor | Input | Output | Stock effect | Rules / FR |
|---|---|---|---|---|---|
| UC01 Manage the medicine catalogue | Manager | Code, name, active ingredient, strength, category, base unit, classification with source and date, price, reorder level, low-stock switch, expiry-alert days | Medicine, active or inactive; its current price | None | FR-01–03, BR10 |
| UC13 Manage medicine prices | Manager | Medicine, price (whole VND), first day it applies | Price history: past, in force, scheduled; a scheduled price can be cancelled | None; a sale copies the price in force | FR-04, BR09 |
| UC02 Manage suppliers | Manager | Name, phone (both required), contact, e-mail, address | Supplier, active or inactive | None | FR-05 |
| UC03 Record a goods receipt | Manager | Supplier, document number, receipt date; per line medicine, batch, expiry, quantity, unit cost | Receipt with lines and total; each line's batch created or topped up | One `RECEIPT` movement per line, in one transaction | FR-06–09, BR05 |
| UC04 Look up stock | Any signed-in user | Code, name or ingredient, category, stock state | Per medicine and per batch: quantities by state, expiry, days left; every movement of a batch | None | FR-10, FR-11 |

## UC01 — Manage the medicine catalogue

The *Medicines* tab lists the medicines with code, name, category,
classification, price, reorder level and status, and searches by code, name or
active ingredient (Figure A.1). *Add medicine* opens one form for the whole
record. The code must be unique (FR-01). The classification starts as
*Prescription*, because a medicine wrongly marked OTC could be sold without a
prescription (BR10), and the form asks where the classification comes from.
The price must be a positive whole number of VND (FR-03, #183, #244). Every
error is shown under its field and the dialog stays open (Figure A.2).
*Deactivate* never deletes: an inactive medicine cannot be received, dispensed
or sold, but its history stays visible (FR-02). The services check this
themselves, so an old screen cannot get around it.

![Figure A.1 — The medicine catalogue with the seeded data](figures/A01-catalogue-list.png)

*Figure A.1 — The medicine catalogue (manager, seeded data).*

![Figure A.2 — Add medicine refused: category, base unit and price missing](figures/A02-add-medicine-errors.png)

*Figure A.2 — Add medicine saved without a category, base unit or price: each
field says what is missing and nothing is saved.*

**Implementation and tests.** `MedicinesController` → `MedicinesService`
(`src/backend/src/catalogue/`), screen `CataloguePage.tsx`; 14 e2e tests in
`medicines.e2e-spec.ts`; TC-45 and TC-46 pass.

## UC13 — Manage medicine prices

We kept prices as a dated history from the first week (`medicine_prices`).
*Prices* on a medicine opens a drawer with every price, its first day, its
state (*Past*, *In force*, *Scheduled*) and who set it (Figure A.3). The
manager can schedule a price from a future date, and cancel it before it
starts; a price already in force cannot be cancelled, because sales may have
used it. A sale copies the price in force **on the sale date** onto the sale
line (BR09), so a price change never changes a past receipt, and a return
refunds what was paid.

![Figure A.3 — A price scheduled from 01/12 next to the price in force](figures/A03b-price-scheduled.png)

*Figure A.3 — ACC200: 2.500 ₫ scheduled from 2026-12-01; 2.200 ₫ stays in
force until then.*

### Code excerpt A.1 — the price in force on a date

```ts
// src/backend/src/catalogue/price-book.ts, PriceBook.pricesOn
const rows: { medicine_id: string; unitPrice: string }[] =
  await manager.query(
    `SELECT DISTINCT ON (medicine_id) medicine_id, "unitPrice"
       FROM medicine_prices
      WHERE medicine_id = ANY($1) AND "effectiveFrom" <= $2
      ORDER BY medicine_id, "effectiveFrom" DESC`,
    [medicineIds, date],
  );
return new Map(rows.map((r) => [r.medicine_id, r.unitPrice]));
```

The rule "the price in force is the latest one that started on or before the
date" is one query, and everything that needs a price calls it. That is why
scheduled prices needed no change in the sales code: a scheduled price is
just a row whose date has not come yet.

**Implementation and tests.** `PricesService`, `PriceBook`; screen
`PricesDrawer.tsx` (#259); 10 e2e tests in `prices.e2e-spec.ts` and
`BR09-01…06`; TC-40 and TC-41 pass.

## UC02 — Manage suppliers

The *Suppliers* tab lists suppliers with name, phone, contact, address and
status. Name and phone are required (FR-05, Figure A.4), and a supplier is
deactivated rather than deleted, so its past receipts still point to it. UC02
was the first slice of the project (#95) and set the pattern the other modules
copied (`docs/design/how-to-add-a-module.md`).

![Figure A.4 — A supplier saved without name or phone](figures/A08-supplier-required.png)

*Figure A.4 — Add supplier, saved empty: name and phone are required.*

**Implementation and tests.** `SuppliersService` (`src/backend/src/suppliers/`);
12 e2e tests (UC02-01…12); TC-46 passes.

## UC03 — Record a goods receipt

When a delivery arrives, the manager records the supplier, the invoice number,
the receipt date and one line per batch: medicine, batch number, expiry date,
quantity and unit cost. Totals are shown while typing, and a cost typed as
`15.000` means fifteen thousand, like every amount on screen. If the label
only shows a month and year, the form says to enter the last day of that
month. The service refuses, field by field (FR-07, FR-08): a quantity that is
not a positive whole number, a negative cost, an expiry on or before the
receipt date (Figure A.5), an inactive medicine or supplier, an invoice number
already recorded for that supplier, and an existing batch number with a
different expiry date.

![Figure A.5 — A receipt line refused because it expires before it was received](figures/A11-receipt-expiry-refused.png)

*Figure A.5 — Expiry 01/11/2026 on a receipt dated 22/11/2026: "Expiry date
must be after the receipt date."; nothing is saved.*

Because a saved receipt is never edited, *Review and save* first reads every
line back with the total. Then the receipt, its lines, any new batch and one
`RECEIPT` movement per line are written **in one transaction** (FR-06, FR-09):
if one line fails, nothing is saved (Figure A.6). The medicines are locked
before the batches, in the same order as in dispensing and sales, so a
receipt cannot deadlock with them. A receipt entered by mistake can be undone
with *Reverse goods receipt* and a reason: every `RECEIPT` movement gets its
exact opposite (BR05). This is refused once any of the stock has been sold,
dispensed or moved, and the audit log records who reversed it and why.

![Figure A.6 — The saved receipt](figures/A12-receipt-saved.png)

*Figure A.6 — Receipt HD-RPT-01 saved: batch ACC2611X, 40 units, now sellable.*

**Implementation and tests.** `GoodsReceiptsService.create` and `.reverse`
(`src/backend/src/receiving/`), screen `GoodsReceiptsPanel.tsx`; 19 e2e tests
(UC03-01…19). TC-01, TC-03 and TC-25 pass; TC-02 failed in runs 4–5 (#125)
and passed after the fix.

## UC04 — Look up stock and batch history

Every role can look up stock, so anyone at the counter can answer "how many
can we sell, and from which batch?". The *Stock* tab shows each medicine's
sellable quantity and next expiry (Figure A.7). Sellable leaves out every unit
that may not be issued: expired, on hold, recalled, in quarantine or pending
destruction (FR-10). *Batches* shows one medicine's batches with their expiry
and quantities (Figure A.8), and *History* shows every movement of a batch
with type, quantity, balance, user, time and source document such as
`RC-…` or `RT-…` (Figure A.9, FR-11). The history comes straight from the
ledger, so the balance after the last row always equals the quantity on the
batch (TC-48).

![Figure A.7 — The stock list](figures/A04-stock-list.png)

*Figure A.7 — Stock: sellable quantity and next expiry per medicine.*

![Figure A.8 — Batches of one medicine](figures/A05-batches.png)

*Figure A.8 — ACC200: two active batches, 435 sellable.*

![Figure A.9 — History of one batch](figures/A06-batch-history.png)

*Figure A.9 — Batch ACC2029031: received 63, sold 2, returned 2 into
quarantine, released back to sellable, sold 4.*

**Implementation and tests.** `StockLookupService` (`src/backend/src/lookup/`),
screen `StockPanel.tsx`; 15 e2e tests (UC04-01…15); TC-24 and TC-48 pass.

## What was not built in this part

- **Pack-unit conversion (FR-42, BR06, Could).** Quantities are entered in the
  base unit. It was the first item cut in the Proposal's MoSCoW plan.
- **Purchase orders, supplier payments and barcode scanning** were out of scope
  from the Proposal (§1.3) and stay out.
