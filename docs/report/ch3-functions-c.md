# Ch.3 Functions of C (W08-C3, #72)

> Written by Minh (29/10/2026), UC15 added on 02/11 (#236), screenshots on the
> seeded data of `v1.0`. Shortened for the final report by the editor; the
> facts are unchanged.

Member C built the stock-control and access part of the system: the stock
take (UC09), stock-level alerts (UC10), expiry, batch status and write-off
(UC11), the stock movement report (UC12), sign-in (UC16), and, as a Should use
case in week 8, users and roles (UC15). Every function below changes stock
only through the `StockLedger`, so each change leaves a movement behind it
(BR05).

## 3.x.1 Conduct a stock take (UC09)

The manager opens a stock take for chosen medicines, and the system makes one
line per batch with sellable stock. The book quantity is hidden while
counting (a *blind count*), so it cannot influence the counter. The counter
enters what is on the shelf and a reason for any difference. When a count is
entered or changed, the book quantity of that moment is stored (decision 15),
so a sale between opening and counting is not mistaken for a loss; changing
only the reason keeps it. After submission, a manager who neither counted nor
submitted approves the take, and only then does the system post one
`ADJUSTMENT` movement per line with a difference (FR-29 to FR-32, BR08).

*Table — Inputs and outputs of a stock take (UC09).*

| Input | Output |
|---|---|
| Medicines to count; per line the counted quantity and, if it differs, a reason | Stock take `ST-YYYYMMDD-NNNN` with its lines; on approval the adjustments and the new sellable quantities |

The server refuses a difference without a reason (TC-20) and an approver who
counted any line or submitted, including a counter whose count was later
overwritten (BR08, TC-51, #215). A medicine with all batches at 0 can still be
counted by adding a batch (#184). A medicine can only be in one open stock
take (`MEDICINE_IN_OPEN_STOCK_TAKE`), because two takes would post the same
difference twice. Figure 3.C1 shows the count sheet and the approval view.

![The count sheet during counting](figures/C01-count-sheet-blind.png)

![The approval view](figures/C02-stock-take-approval.png)

*Figure 3.C1 — The count sheet during counting (blind: no book quantity), and
the approval view with book quantity, count, difference and its value (TC-19).*

## 3.x.2 Review stock-level alerts (UC10)

Alerts are not calculated by a nightly job. They are checked inside the same
transaction as every stock change, just before it commits, so an alert never
disagrees with the stock. A medicine at or below its reorder level gets one
*Low stock* alert, and at 0 it becomes *Out of stock*. There is at most one
open alert per medicine (decision 16), and it closes itself when stock
recovers. Expired, held and quarantined units do not count as sellable, so
they cannot hide a shortage (DEC-08, TC-63). The manager can acknowledge an
alert, which records who and when (FR-33, FR-34). Figure 3.C2 shows an
out-of-stock alert.

*Table — Inputs and outputs of the stock-level alerts (UC10).*

| Input | Output |
|---|---|
| Any stock change; the medicine's reorder level and monitoring switch | Alerts list, out-of-stock first; acknowledgement with user and time |

![The Alerts tab, out of stock](figures/C03-alerts-out-of-stock.png)

*Figure 3.C2 — The Alerts tab after the last units of HYDRO-CR were sold:
Out of stock at sellable 0, reorder level 10 (TC-21).*

## 3.x.3 Expiry, batch status, quarantine and write-off (UC11)

Expiry is calculated from the business date, not stored (DEC-01), so a batch
becomes expired at midnight without any job. The *Expiry* tab lists batches
that are expired or expire within the alert window, expired first. An expired
batch can be written off: its units move from sellable to *pending
destruction* with a reason (`WRITE_OFF`). The manager can also put a batch on
hold or mark it recalled, and FEFO then skips it (TC-60). Returned goods wait
on the *Quarantine* tab until the manager releases them to sellable stock or
rejects them (`RELEASE`, `REJECT`); rejected and written-off stock is finally
destroyed with a record of the date, method and witness (`DESTROY`, FR-46,
FR-47, TC-61). Figure 3.C3 shows the Expiry tab and a write-off.

*Table — Inputs and outputs of expiry, batch status and write-off (UC11).*

| Input | Output |
|---|---|
| Batch, new status, write-off, assessment or destruction, and a reason | The batch's new status or a `WRITE_OFF`, `RELEASE`, `REJECT` or `DESTROY` movement; expiry alerts |

![The Expiry tab and the write-off dialog](figures/C04-write-off-dialog.png)

*Figure 3.C3 — The Expiry tab, expired batches first, and the write-off dialog:
the whole sellable quantity moves to pending destruction (TC-22, TC-56).*

## 3.x.4 Produce a stock movement report (UC12)

For each medicine and period the report shows the opening balance, every kind
of movement (received, dispensed, sold, returned, released, rejected, written
off, destroyed, adjusted), the closing balance and the cost of net issued
(FR-37, DEC-06). Days are counted in Vietnam time, so a sale at 23:30 belongs
to that day. Each row checks that opening plus movements equals closing, and
opening a row lists the movements behind it. We checked the figures by hand
against a two-month seeded history (TC-23). Figure 3.C4 shows the report for
October.

*Table — Inputs and outputs of the stock movement report (UC12).*

| Input | Output |
|---|---|
| From and to dates (at most 366 days, not in the future), optional category | Table per medicine, totals, producer and time; drill-down of movements |

![The stock movement report](figures/C05-movement-october.png)

*Figure 3.C4 — The stock movement report for October 2026 on the seeded data.*

The three reports (low stock, expiry, stock movement) share one abstract
class, `ReportGenerator`. Its `generate` method fixes the order of the steps,
and each report only supplies its rows and totals (Template Method pattern):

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

Because the permission check, validation and producer stamp are in the base
class, a new report cannot forget them, and one route
(`GET /api/reports/:kind`) serves all three.

## 3.x.5 Sign in and sign out (UC16)

Passwords are stored as bcrypt hashes, and signing in returns a token valid
for 8 hours (FR-38, NFR-05). On every request the server reads the user's role
and permissions again, so a locked account or a changed role takes effect at
once. A wrong password and an unknown username get the same message (TC-42).
The menu only shows the screens the role may open, and typing another
address shows *No access* (TC-43, TC-65). Signing out, a password reset or
locking the account ends every session of that user, because each token
carries a token version. After 10 wrong sign-ins for one username within 15
minutes, further attempts are refused for a while. TC-53 tries all three roles
on every route behind sign-in (81 at `v1.0.2`, checked in CI). Figure 3.C5
shows the sign-in page and the cashier's menu.

*Table — Inputs and outputs of sign-in and sign-out (UC16).*

| Input | Output |
|---|---|
| Username and password | Token, expiry and the user's permissions; the role's menu |

![The sign-in page](figures/I03-sign-in.png)

![The cashier's menu](figures/C06-cashier-menu.png)

*Figure 3.C5 — The sign-in page, and the cashier's menu after signing in
(TC-42, TC-43).*

## 3.x.6 Users and roles (UC15) — Should

The *Users & roles* screen has three tabs (FR-40, FR-41; #105, #236). On
*Users* the manager adds an account with a temporary password, changes its
name or role, locks or unlocks it, or sets a new password; usernames are
unique regardless of letter case. *Roles* is a grid of permissions per role,
which applies to every user of that role on their next request. The *Audit
log* lists sign-ins, failed sign-ins, sign-outs, user and role changes, price
changes and approved stock takes, with who and when; each entry is written in
the same transaction as the change. One rule protects the system itself: any
change that would leave no active user with `user.manage` is refused
(`LAST_USER_MANAGER`), even when two managers try it at the same moment
(UC15-11). Figure 3.C6 shows the Roles tab and this refusal.

*Table — Inputs and outputs of users and roles (UC15).*

| Input | Output |
|---|---|
| Username, full name, role, temporary password; a role's permissions; an audit period | The account, its role and state; the role's permissions; audit entries |

![The Roles tab](figures/C07-roles.png)

![The refusal when the last user manager would lock their account](figures/C08-last-manager-refused.png)

*Figure 3.C6 — The Roles tab, and the refusal when the last user manager would
lose `user.manage` by locking their own account.*

**Tests.** UC15-01…14 pass. The price-change entries (`price.changed`, since
`v1.0.1`) are covered by UC13-10 but have not been checked by hand yet.

## What was not built

- **Stock decisions in the audit view.** Write-offs, quarantine assessments
  and destructions are in the stock ledger with their user, but not in the
  audit log. FR-41 does not ask for them.
- **Part of FR-43, the export format.** The reports export to CSV, not to an
  Excel workbook or a PDF.
