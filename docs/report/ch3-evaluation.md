# Ch.3 — System evaluation, theory and practice (sections 3.4.2–3.4.3)

> **Written by Tiến (#82).** Describes `v1.0.2` (27/11/2026). The test
> results this section relies on are in §3.4.1 (Minh).

## 3.4.2 System Evaluation

### Advantages and strengths

- **The server checks the rules on every request.** FEFO, the expiry ban,
  non-negative stock, the prescription checks and the two-person stock take
  are checked in the service layer, so an old screen or a direct API call gets
  the same refusal (TC-53 checks all 81 routes for the three roles).
- **Stock stays correct when two people act at once.** In twenty forced races
  each, we never got negative stock or more than was prescribed (TC-26,
  TC-54, TC-62).
- **We can explain every stock number.** The quantity of a batch always equals
  the sum of its movements, checked after every end-to-end test (NFR-08), and
  a backup and restore gives the same balance checksum (TC-30).
- **It is fast enough.** With 1,000 medicines, 5,000 batches and 10,000
  movements, a stock search takes 22 ms, a month's report 71 ms and a sale
  258 ms, against limits of 1 s, 3 s and 2 s (TC-29).

### Limitations and weaknesses

- **Functional gaps:** no pack-unit conversion (BR06), CSV export only, and
  stock decisions are not in the audit view (§3.3.3). Price-change audit
  entries are tested automatically (UC13-10) but not yet by hand.
- **One site, run locally,** with manual backups only.
- **Informal domain check:** one pharmacist reviewed our decisions, DEC-09 and
  DEC-10 were never confirmed, and TC-32 with outside users was not run.
- **Simulated data** only. No defects are open at `v1.0.2`.

## 3.4.3 Comparison Between Theory and Practice

### Application of academic knowledge in practical work

We followed the textbook layers (presentation, business logic, data access)
closely, and it helped us: scheduled prices (UC13) needed no change in
the sales code, because the price rule lives in one place, `PriceBook`. The
ACID properties from our database course became real too: if one line of a
goods receipt fails, nothing is saved (TC-25). Numbered requirements and test
cases written before the code gave us a clear meaning of "done": a feature
only counted as done after another member passed its test cases.

### Differences between theoretical models and real-world implementation

A transaction alone was not enough. Under Read Committed, PostgreSQL's
default, two transactions can both read the same last 5 units, so we had to
add row locks in a fixed order and prove them with forced races; just sending
two requests "at the same time" did not make them overlap. Some rules came
from a person, not a book: after the pharmacist's review, returns go to
quarantine, "pending destruction" is not "destroyed", and the expiry day
itself is refused. Dates were harder than in the examples, because every rule
depends on the business date in Vietnam time (#255). Finally, our biggest
problem was not technical: the weeks with no commits (weeks 2–4 for two of us,
and week 9 for everyone) cost more than any bug, and reviewing each other's
pull requests every week was what helped.
