# Unimplemented and incomplete functions

This section lists what our system does **not** do, and why. The status of
every requirement is in the traceability matrix
(`docs/requirements/traceability-matrix.md`): 47 of the 48 functional
requirements are built and FR-42 was cut. The gaps below are grouped by
cause: something no requirement asked for, *Could* items we cut, and limits
of what we built.

## The audit view does not show stock decisions

The audit log records sign-ins and failed sign-ins, sign-outs, every user and
role change, password resets, price changes and approved stock takes, with the
user and the time (FR-41). The price-change entries were added in `v1.0.1` and
are covered by the automated test UC13-10, but nobody has checked them by hand
yet. Write-offs, quarantine assessments and destructions are kept in the stock
ledger with their user, but they do not appear in the audit view, so there is
no single list of every manager decision. FR-41 does not ask for them; we list
it here because a manager would probably expect to find them there.

## Pack-unit conversion (FR-42, *Could*)

Quantities are entered, stored and shown in the base unit only. You cannot
sell a medicine by the box with a conversion factor, and a quantity that is
not a whole number of base units is refused everywhere (BR06). This was the
first item we cut in the Proposal's MoSCoW plan, because the pharmacy in our
scenario sells by the tablet or the bottle, and the conversion would have
changed every screen.

## The reports export to CSV, not to Excel or PDF (FR-43, *Could*)

The expiry and stock-movement reports export a CSV file that Excel can open,
with the same columns and rows as the screen. The Proposal mentioned an
`.xlsx` workbook or a PDF for FR-43. We built CSV instead because it needs no
extra library, and the requirement is only *Could*.

## Cancelling a prescription that was never dispensed

A prescription that is RECEIVED or VERIFIED stays in the list until it is
dispensed or expires; there is no button that cancels it. No requirement says
who may cancel one or what happens to the record, so we did not want to make
up the rule ourselves. A pharmacist who enters a prescription by mistake just
leaves it to expire (BR10).

## Out of scope from the Proposal

Purchase orders, supplier payments and barcode scanning were outside the scope
of Proposal §1.3 from the start and are not built. Medicines are received
against a supplier document number and searched by code, name or category.

## Known defects

None are open at `v1.0.2`. The last one, #299 (the *Alerts* tab's empty
text talked about low stock whatever the filter was), was fixed after the
final code review.
