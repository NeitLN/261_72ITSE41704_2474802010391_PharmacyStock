# Ch.3 — Interface design and navigation

> **Written by Tiến (W08-A3 #66, W09-A1)**, from
> [`ui-design.md`](../design/ui-design.md) and [`brand.md`](../design/brand.md).
> The use-case and sequence diagrams of this section are Duy Anh's part
> (W08-B3, W09-B1). Describes `v1.0.2` (27/11/2026).

## 3.x.1 Who uses which screen

LotOrder is a desktop web application for the counter and back-office PCs of
one pharmacy. Every screen has a top bar with the logo, the signed-in user,
their role and *Sign out*; a left menu with one entry per group of use cases;
and a page with one tab per use case. A menu entry only appears when the user
has a permission for that screen (Table I.1), but this is only a convenience:
the server checks every action again (FR-39). Each role starts on the screen
it uses most: the manager on *Overview*, the pharmacist on *Prescriptions &
dispensing* and the cashier on *Sales & returns*. The *Overview* page starts
with a *Next to handle* list, most urgent first, and each line links to the
tab that handles it (#292). An address the role may not open shows *403 No
access*, and an unknown address shows *404 Page not found* (#157).

*Table I.1 — Menu entries, tabs and roles.*

| Menu entry | Tabs | Manager | Pharmacist | Cashier |
|---|---|---|---|---|
| Overview | - | all | - | all |
| Catalogue & batches | Medicines · Stock | all | look up | look up |
| Suppliers & receipts | Suppliers · Goods receipts | all | - | - |
| Prescriptions & dispensing | Prescriptions · Dispense · Customers · Prescribers | all | all | - |
| Sales & returns | Over-the-counter sale · Bill a dispensing · Returns | all | - | all |
| Stock control & reports | Stock take · Alerts · Expiry · Quarantine · Pending destruction · Stock movement | all | count only | - |
| Users & roles | Users · Roles · Audit log | all (UC15, Should) | - | - |

Figure 3.I1 shows the over-the-counter sale tab as a cashier sees it, with the
cashier's short menu on the left.

![The over-the-counter sale tab](figures/I01-cashier-sale.png)

*Figure 3.I1 — The over-the-counter sale tab, with the menu of a cashier.*

## 3.x.2 Designing a screen before coding it

From week 7 we only started coding a feature after its *design gate* was
merged (`ui-design.md` §7): the specification, the API contract with its
error codes, a sequence diagram of each command that writes, a scenario table
with one automated test per row, wireframes of the key states, and a row in
the screen inventory. The wireframes are simple HTML pages that we reviewed in
pull requests like code. A feature is drawn in five states: normal, empty, a
field error, a rule refusal, and the result. Figure 3.I2 is the returns
screen, drawn in week 7 before any code was written. All seventeen
wireframes, including the as-built ones drawn after the code, are in
`docs/diagrams/wireframes/`.

![Wireframe of the returns screen](../diagrams/wireframes/sales-returns.png)

*Figure 3.I2 — Wireframe of the returns screen (UC08) in its five states,
drawn before the code (week 7).*

## 3.x.3 What every screen does the same way

The rules in `ui-design.md` §4–§5 apply to every screen. An empty list says
why it is empty. An invalid value is reported under its own field and what the
user typed is kept. A refusal says what was refused and that nothing was
saved, and a retry after a network error sends the same request ID, so nothing
happens twice. Numbers are never changed silently (#125, #244). Every coloured
tag also has text, quantities are shown with their unit (`8 tablet`), money as
`1.500 ₫`, dates as `YYYY-MM-DD` and times in Vietnam time. Confirm buttons
say what they do (*Hand over*, *Confirm payment*), and animation is turned off
when the system asks for reduced motion.

In week 8 we walked through every screen and found five small (S4) gaps
against these rules: dates in three formats (#254), "today" taken from the
browser clock (#255), a duplicated network message (#256), a silent return to
sign-in after the session expired (#257), and library warnings (#258). All
five were fixed and re-tested by someone other than the author (Table 4.D).

After `v1.0.1` we reviewed the screens once more, using 44 screenshots of
every screen for the three roles at three screen widths. The main changes in
`v1.0.2` were: one date field everywhere that shows `YYYY-MM-DD` (the
browser's own date input had shown `mm/dd/yyyy`); a red *Expired* tag instead
of a green *Active* for an expired batch; a goods receipt read back before it
is saved, and reversible while none of its stock has left; tables that scroll
sideways on a narrow screen; the unit, stock and first expiry shown at the
counter before payment, with the cash received and the change; each role
starting on its daily screen; and the reason for a cancelled cart or
hand-over kept in the audit log (TC-59).

## 3.x.4 Identity

We named the software **LotOrder**: lots, or batches, kept in the order they
must leave the shelf. The logo is three batch bars on a shelf, with the top
bar, the batch that FEFO issues next, sticking out. It uses only teal, because
green, amber, red, blue and purple already mean stock states in the app. The
sign-in page with the logo is in Figure 3.C5.
