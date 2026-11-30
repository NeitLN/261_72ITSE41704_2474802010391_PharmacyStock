# Chapter 4 — Conclusion

> **W10-A2 (#83), written by Tiến.** Describes `v1.0.2` (27/11/2026).
> §4.2 is written by each member in their own words.

## 4.1 Summary

### Summary of completed work

In the Proposal we promised 13 Must use cases, and three Should use cases that
we would only start if the Must core was finished by week 7. We built all 16,
with the eight Must and two Should business rules checked in the service
layer and covered by named tests. Table 4.1 compares what we proposed with
what we finished; the strengths and weaknesses of the system itself are in
§3.4.2.

*Table 4.1 — Proposed against completed*

| Part of the Proposal | Proposed | Completed |
|---|---|---|
| Must use cases | 13 (UC01–UC12, UC16) | 13, each from screen to database, surviving a restart |
| Should use cases | UC13, UC14, UC15 after the week 7 gate | All three, after the gate passed |
| Should extras | Quarantine assessment and destruction (FR-46, FR-47); backup and restore | Built; TC-61 and TC-30 pass |
| Could | BR06 unit conversion; report export | BR06 not built; report export built as CSV, plus printed receipts, return slips and hand-over records |
| Requirements | 48 FR, 13 NFR, all traced | 48 FR, 13 NFR, traced FR → UC → code → test → status |
| Releases | `v0.1` week 5, `v0.2` week 7, `v1.0` week 9 | `v0.1` one week late (20/10), `v0.2` on time (31/10), `v1.0` on 26/11, then `v1.0.1` and `v1.0.2` (26–27/11) |
| Tests | 63 test cases, ≥ 45 run by someone other than the author | 65 test cases, 63 passed (61 of them by a member other than the author); 131 unit, 673 end-to-end (12 skipped) and 45 web-client tests in CI |
| Quality targets | NFR-01, 02, 13 on a reference machine | Met easily: 22 ms, 71 ms and 258 ms against 1 s, 3 s and 2 s (TC-29) |

### Achievements and outcomes

The stock rules hold when people work at the same time: every change goes
through `StockLedger` in one transaction, and twenty rounds of two users
racing for the last units never gave negative stock (TC-26, TC-54, TC-62).
Every stock movement points to its document, so the manager can check any
number. Permissions are checked on the server, and the automated role × route
matrix covers all 81 routes (TC-53). And we worked as a team in a way the
repository can show: a protected `main`, a review and green CI for every pull
request, manual tests run by someone other than the author, and weekly
reports.

### Limitations

What we did not build, or only built in part: stock decisions (write-off,
quarantine assessment, destruction) are not in the audit view; sign-in
throttling only works in one server process, which is enough for one pharmacy
on one machine; there is no unit-of-measure conversion (BR06); and report
export is CSV only. Every defect we found was fixed (Table T.2). The S4
defects of the last weeks were re-tested by someone other than the author,
except #299, which was fixed in `v1.0.1` and not yet re-tested by hand
(Table 4.D).

*Table 4.D — The S4 defects of weeks 7–10 and their state.*

| Issue | Defect | Fix |
|---|---|---|
| #209 | Batch history showed an internal id instead of the slip number | #220; re-tested in run 73 |
| #254 | Dates and times were shown in three formats | #262; re-tested in run 124 |
| #255 | Some forms took "today" from the browser clock | #266; re-tested in run 125 |
| #256 | "Cannot reach the server" was shown twice | #266; re-tested in run 126 |
| #257 | An expired session returned to sign-in without saying why | #266, #288; re-tested in run 123 |
| #258 | Ant Design 6 deprecation warnings in the console | #262; re-tested in run 127 |
| #279 | Customer search by phone needed the same spaces | #284; re-tested in run 128 |
| #299 | The Alerts tab's empty text talked about low stock whatever the filter | Fixed in `v1.0.1`; not re-tested by hand |

Our process had limits too. In weeks 2–4 only Tiến committed, so week 5 had
two weeks of work in it; from week 5 the review rotation fixed this. Nobody
committed in week 9, so `v1.0` came after the planned freeze. The domain check
was informal (one pharmacist, a relative of the team leader, and DEC-09 and
DEC-10 never confirmed), TC-32 with outside users was not run, and the data is
simulated.

### Future work

1. Make the user change their password after the manager resets it.
2. Show every manager decision on stock in the audit view.
3. Pack-unit conversion at receipt and dispensing (BR06).
4. Barcode scanning of batch labels.
5. Reorder suggestions from the movement history, then purchase orders.
6. More than one storage location, and a hosted version with scheduled
   backups.

## 4.2 Knowledge and Skills Gained

Each of us wrote our own paragraph about the technical skills, professional
skills and practical experience we gained.
