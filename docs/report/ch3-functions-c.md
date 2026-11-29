# Ch.3 Functions of C — draft (W08-C3, #72)

> Draft by Minh, 29/10/2026, on `main` after the week 7 merges. Final in
> week 9 on `v1.0`: screenshots retaken on the seeded data, figure and table
> numbers fixed by the editor, UC15 filled in on 02/11 (#236). Sources:
> [`use-cases/`](../requirements/use-cases/), [`runs.md`](../../tests/manual/runs.md),
> [`access-control.md`](../design/access-control.md).

Member C built the stock-control and access part of the system: the stock
take (UC09), stock-level alerts (UC10), expiry, batch status and write-off
(UC11), the stock movement report (UC12), and sign-in (UC16). UC15, user and
role administration, is a Should use case built in week 8 (Section 3.x.6).
Every function below changes stock only through the `StockLedger`, so each
change leaves one movement behind it and the book quantity can always be
traced (BR05).

## 3.x.1 Conduct a stock take (UC09)

**Purpose.** Compare the stock on the shelf with the book and correct the
book, with a second person checking every correction (FR-29 to FR-32, BR08).

**How it works.** The manager opens a stock take for chosen medicines. The
system makes one line per batch with sellable stock and hides the book
quantity while counting (a *blind count*), so the number on screen cannot
steer the counter. The counter enters what is on the shelf and a reason for
any difference. When a count is entered or changed, the system records the
book quantity at that moment (decision 15), so a sale made between opening
and counting is not mistaken for a loss. Sending the same count again with
only a new reason keeps that book quantity, so a later sale cannot hide a
real shortage. After submission, a manager who did not count or
submit approves it. Only then does the system post one `ADJUSTMENT` movement
per line with a difference, in one transaction.

*Table — Inputs and outputs of a stock take (UC09).*

| Input | Output |
|---|---|
| Medicines to count; per line the counted quantity and, if it differs, a reason | Stock take `ST-YYYYMMDD-NNNN` with its lines; on approval the adjustments and the new sellable quantities |

**Rules enforced on the server.** A difference without a reason cannot be
submitted (TC-20). The approver must be someone who neither counted any line
nor submitted (BR08, TC-20, TC-51); since #215 this includes a counter whose
count was later overwritten. A medicine whose batches the book holds at 0
can still be counted by adding its batch (A3, #184). A medicine can be in
only one open stock take at a time; opening a second is refused with the
reference of the open one (`MEDICINE_IN_OPEN_STOCK_TAKE`), because two takes
counting the same batches would each post the same difference. A unique
index on stock take and batch stops the same batch being added twice.

![The count sheet during counting](figures/C01-count-sheet-blind.png)

![The approval view](figures/C02-stock-take-approval.png)

*Figure 3.x — The count sheet during counting (blind: no book quantity), and
the approval view with book quantity, count, difference and its value.
Evidence of the same screens: `TC-19-2-blind-count-grid`,
`TC-19-5-approve-book10-count8-minus2`.*

## 3.x.2 Review stock-level alerts (UC10)

**Purpose.** Warn the manager before a medicine runs out (FR-33, FR-34).

**How it works.** Alerts are not computed by a nightly job. They are
evaluated inside the same transaction as every stock change, just before it
commits, so an alert can never disagree with the stock it describes. A
medicine whose sellable quantity falls to its reorder level or below gets
one *Low stock* alert; at 0 it becomes *Out of stock*. There is never more
than one unresolved alert per medicine (decision 16), and an alert resolves
itself when stock recovers. Expired, held and quarantined units do not count
as sellable, so they cannot hide a shortage (DEC-08, TC-63). The manager
acknowledges an alert; acknowledging records who and when, but the alert
stays open until the stock recovers.

*Table — Inputs and outputs of the stock-level alerts (UC10).*

| Input | Output |
|---|---|
| Any stock change; the medicine's reorder level and monitoring switch | Alerts list, out-of-stock first; acknowledgement with user and time |

![The Alerts tab, out of stock](figures/C03-alerts-out-of-stock.png)

*Figure 3.x — The Alerts tab after the last units of HYDRO-CR were sold:
an Out of stock alert at sellable 0, reorder level 10. Evidence:
`TC-21-5-alerts-final-out-of-stock`.*

## 3.x.3 Expiry, batch status and write-off (UC11)

**Purpose.** Keep expired or doubtful stock out of sale and account for it
(FR-35, FR-36, FR-48).

**How it works.** Expiry is computed from the business date, not stored as a
status (DEC-01), so a batch becomes expired at midnight without any job
running. The *Expiry* tab lists the batches with stock that are expired or
expire within the alert window, expired first. Expired batches can be
written off: the units move from sellable to *pending destruction* with a
reason, through the ledger (`WRITE_OFF`). The manager can also put a batch on
hold or mark it recalled; FEFO then skips it when dispensing or selling
(TC-60). Per batch, the alert evaluator raises *Expiring soon* and *Expired*
alerts alongside the stock-level ones.

*Table — Inputs and outputs of expiry, batch status and write-off (UC11).*

| Input | Output |
|---|---|
| Batch, new status or write-off, and a reason | The batch's new status or a `WRITE_OFF` movement; expiry alerts |

![The Expiry tab and the write-off dialog](figures/C04-write-off-dialog.png)

*Figure 3.x — The Expiry tab, expired batches first, and the write-off dialog
for one of them: the whole sellable quantity moves to pending destruction.
Evidence: `TC-22-1-expiry-list-TC22X`, `TC-56-1-write-off-confirm-E-0`.*

## 3.x.4 Produce a stock movement report (UC12)

**Purpose.** Show, for a period, what came in, what went out and what is
left, per medicine, with the cost of what was issued (FR-37, DEC-06).

**How it works.** For each medicine the report shows the opening balance,
received, dispensed, sold, returned, released, rejected, written off,
destroyed, adjusted and the closing balance split by stock state, plus the
cost of net issued. Days are counted in the pharmacy's time zone
(Asia/Ho_Chi_Minh), so a sale at 23:30 belongs to that day. Each row checks
that opening plus movements equals closing; a mismatch is shown and logged
instead of being hidden. Opening a row lists the movements behind it with
their source documents. The figures were checked by hand against a
two-month seeded history (TC-23, with a spreadsheet in the evidence).

*Table — Inputs and outputs of the stock movement report (UC12).*

| Input | Output |
|---|---|
| From and to dates (at most 366 days, not in the future), optional category | Table per medicine, totals, producer and time; drill-down of movements |

![The stock movement report](figures/C05-movement-october.png)

*Figure 3.x — The stock movement report for October 2026 on the seeded data.
Evidence of the hand-checked run (September): `TC-23-1-report-september`,
`TC-23-hand-calculation` (spreadsheet).*

**Design decision: one report class, three reports.** The three reports
(low stock, expiry, stock movement) share one abstract class,
`ReportGenerator`, following the plan's decision D14. Its `generate` method
fixes the order of the steps; each report only supplies its own rows and
totals:

```ts
async generate(actor: Actor, raw: Record<string, unknown>) {
  assertPermission(actor, this.permission);
  const query = await this.parse(raw);
  this.check(query);
  const rows = await this.rows(this.dataSource.manager, query);
  return {
    kind: this.kind,
    query,
    producedAt: this.clock.now(),
    producedBy: { id: actor.id, fullName: actor.fullName },
    rows,
    totals: this.totals(rows),
  };
}
```

Because the permission check, validation and the producer stamp live in the
base class, a new report cannot forget them, and one route
(`GET /api/reports/:kind`) and one screen serve all three. This is the
Template Method pattern.

## 3.x.5 Sign in and sign out (UC16)

**Purpose.** Let only known staff use the system, each with their role's
permissions (FR-38, FR-39, NFR-05, and the locked-account check of FR-40).

**How it works.** Passwords are stored as bcrypt hashes (cost 10). Signing
in returns a token valid for 8 hours. On every request the server reads the
user again with their role and permissions, so a locked account or a changed
role takes effect on the next request, not when the token expires. A wrong
password and an unknown username get the same message (TC-42). The menu
shows only the screens the role may open, and a screen typed into the
address bar by a role without access shows *No access* (TC-43, TC-65).
Each role starts on its daily screen: the manager on *Overview*, the cashier
on *Sales & returns* and the pharmacist on *Prescriptions & dispensing*.
Signing out, a password reset or locking the account ends every session of
that user at once, because each token carries the user's token version and
these actions raise it. After 10 wrong sign-ins for one username within 15
minutes, further attempts are refused for a while ("Too many wrong sign-ins
for this account. Wait 15 minutes, or ask the manager."), which slows down
password guessing. The web client reads the permissions again
whenever its tab comes back into focus, so a role changed by the manager
updates the menu without signing in again (#288). Every service method
checks its permission first; TC-53 tries all three roles on every one of the
routes behind sign-in (77 at run 91, 81 since `v1.0.2`, all checked in CI)
and checks that only the permitted calls succeed.

*Table — Inputs and outputs of sign-in and sign-out (UC16).*

| Input | Output |
|---|---|
| Username and password | Token, expiry and the user's permissions; the role's menu |

![The sign-in page](figures/I03-sign-in.png)

![The cashier's menu](figures/C06-cashier-menu.png)

*Figure 3.x — The sign-in page, and the cashier's menu after signing in
(Overview, Catalogue & batches, Sales & returns). Evidence:
`TC-42-1-wrong-password`, `TC-43-final-cashier-menu-2026-11-26`.*

## 3.x.6 Users and roles (UC15) — Should

**Purpose.** Give each member of staff their own account with the right role,
take access away when someone leaves, and see afterwards who did what (FR-40,
FR-41). Built in week 8 after the Must-core gate passed (#105, #236).

**How it works.** The *Users & roles* screen has three tabs.
- **Users:** the manager adds an account with a temporary password, changes
  its name or role, locks or unlocks it, or sets a new password. Usernames are
  unique without regard to letter case, enforced by a unique index on
  `LOWER(username)` as well as by the service. Passwords are stored as bcrypt
  hashes (NFR-05).
- **Roles:** a grid of permissions by role. A change applies to every user of
  that role on their next request, because the server reads the user's role and
  permissions on every request (UC16).
- **Audit log:** sign-ins, failed sign-ins (the username tried, never the
  password), sign-outs, user and role changes, and approved stock takes, with
  who and when, filtered by period and action. Each entry is written in the
  same transaction as the change it records, so a change that fails leaves no
  entry.

One rule guards the system itself: any change that would leave no active user
with `user.manage` is refused (`LAST_USER_MANAGER`). That covers locking
yourself, demoting yourself, and removing the permission from a role. The
rows of every user manager are locked first, so two managers locking each
other at the same moment cannot both succeed (UC15-11).

*Table — Inputs and outputs of users and roles (UC15).*

| Input | Output |
|---|---|
| Username, full name, role, temporary password; a role's permissions; an audit period | The account, its role and state; the role's permissions; audit entries |

![The Roles tab](figures/C07-roles.png)

![The refusal when the last user manager would lock their account](figures/C08-last-manager-refused.png)

*Figure 3.x — The Roles tab, and the refusal when the last user manager would
lose `user.manage` by locking their own account.*

**Scope.** The week 8 plan left out the password reset and the audit of
sign-ins and stock takes. Both were built, because the design gate (#234)
specified them and their tests pass (UC15-01…14). Since `v1.0.1` every price
change is audited too (`price.changed`: today's price edited, a price
scheduled or cancelled; UC13-10), so FR-41 is complete.

## What was not built

- **Stock decisions in the audit view.** Write-offs, quarantine assessments
  and destructions are recorded in the stock ledger with the user who made
  them, but not in the audit log, so the audit view does not show every
  manager decision in one place. FR-41 does not ask for them.
- **Part of FR-43, the export format.** The expiry and stock movement reports
  export to CSV, which opens in Excel, but not to an Excel workbook or a PDF.
- **Defect #299 (S4)**, the *Alerts* tab's empty text that spoke of low
  stock whatever the filter, was fixed in `v1.0.1`.
