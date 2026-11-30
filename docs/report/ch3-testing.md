# Ch.3 Testing (W08-C3, #72)

> Written by Minh (30/10/2026), brought up to `v1.0.2` (27/11/2026). Sources:
> [`test-cases.md`](../../tests/manual/test-cases.md),
> [`runs.md`](../../tests/manual/runs.md), [`tests/README.md`](../../tests/README.md).

## 3.y.1 How the system was tested

We used two kinds of tests. **Automated tests** run on every pull request in
GitHub Actions against PostgreSQL 18, and a pull request cannot be merged
while one fails. Unit tests cover the rules that need no database (FEFO,
prescription validity, movement signs, the error format); end-to-end tests
start the real application on a test database and call the API as each role.
Every Must business rule has tests named after it (`BR01-…`), and every use
case has tests named `UCxx-…`. At `v1.0.2` there are 131 backend unit tests,
673 end-to-end tests in 26 files (12 skipped) and 45 web-client tests, all
passing. Two kinds go further: the **race tests** (`races.e2e-spec.ts`), where
a sale and a dispensing, or two dispensings, compete for the last units twenty
times each and every round must end with one success, one refusal and no
negative stock (TC-26, TC-54, TC-62); and the **ledger check**, which after
every end-to-end test compares each batch's quantities with the sum of its
movements (BR05).

**Manual test cases** check what a user sees. The 63 cases from the Proposal
grew to 65 (TC-64, TC-65). Each case has an author and a different runner, so
nobody signs off their own feature (TC-27 is the one exception, below). Each
run is one line in `runs.md` with the date, runner, commit, what we saw and
the verdict, plus screenshots in `tests/manual/evidence/`. We ran the cases on
a freshly seeded database, mostly with Playwright scripts that click through
the web client, and checked the database directly where the result is about
stock.

## 3.y.2 Results

*Table T.1 — Manual test cases by result on 30/11/2026.*

| Result | Cases |
|---|---|
| Pass | 63 |
| Fail | 0 |
| Not run yet | 2 |
| **Total** | **65** |

The two cases not run are TC-32 (two outside users) and TC-34 (the submission
check, done after the upload). We could not organise the outside users before
the content lock, so we report TC-32 as not run instead of replacing it with a
run inside the team. TC-33 passed on 28/11: Minh cloned `main` on his
own Windows PC, started the database in Docker and followed the run guide; the
application was running with the seed data in about 5–10 minutes, and signing
in with all three roles, a goods receipt, a dispensing and a sale all worked
(run 129). Minh wrote this case and the run guide himself, so it is also a
run by the author. One outside person tried the TC-32 task sheet on 04/11 as a
rehearsal, but no times were kept, so it does not count as a result.

61 of the 63 passing cases passed in a run by a member who did not build the
feature; TC-33 (above) and **TC-27** (sending the same dispensing twice with one request ID) were
only run by their authors. TC-27 was run by Duy Anh (run 107). Its planned runner, Tiến, was busy
with the final regression, and the case can only be run through the API,
because no screen can send the same request ID twice on purpose. We accepted
this self-test because the result is checked from the database (one dispense
line, one `DISPENSE` movement, batch 372 → 370), the API transcript is kept,
and the same scenario is the automated test UC06-09 that runs on every pull
request. In total we recorded 129 runs: 126 passed and 3 failed, and every
failure led to a defect that we fixed and re-ran (Table T.2). The full case
table and run log are in Appendix E.

## 3.y.3 Defects found and fixed

*Table T.2 — Defects found by testing and review.*

| Defect | Found by | Severity | Fix | Re-test |
|---|---|---|---|---|
| #125 Receipt form turned an invalid quantity (0, −1, 2.5) into a valid one | TC-02, runs 4–5 | S3 | #126 | Run 14, Pass |
| #183 Price field turned 10.5 into 105 | Exploratory testing (#77) | S3 | #197, #249 | Run 76, Pass |
| #185 Some field errors showed the validator's default text | Exploratory testing (#77) | S4 | #197 | API re-test 31/10, Pass |
| #184 A medicine with all batches at 0 could not be counted | Exploratory testing (#77) | S3 | #212 | Run 72 (TC-19), Pass |
| #201 A licence differing only in letter case was accepted | TC-49, run 55 | S3 | #205 | Run 64, Pass |
| #209 Batch history showed return lines by id, not slip number | TC-18, run 60 | S4 | #220 | Run 73 (TC-48), Pass |
| #215 A manager whose count was overwritten could approve it | Code review | S3 | #226 | Runs 69–70, Pass |
| #244 A price of five digits or more, typed key by key, was saved much smaller | Re-test of #183 | S2 | #249 | Run 75, Pass |
| #263 The audit log's role-change row did not name the user | TC-44, run 74 | S4 | #272 | Automated (UC15-03) |
| #279 Customer search by phone matched only with the same spaces | UC14 acceptance, run 79 | S4 | #284 | Run 128, Pass |

We found no S1 defect. The only S2, #244, was caused by our own fix for #183,
and we only found it by re-testing #183 by hand. We also changed our process
twice: after `main` stopped building on 24/10 (two pull requests passed CI but
were never tested together), a branch must now be up to date with `main`
before merging; and CI now runs on every pull request, also stacked ones
(#193).

## 3.y.4 Regression pack R

Before every tag we re-run sixteen manual cases on a freshly seeded database
(Table T.3): receipts, the dispensing rules, sales and returns, stock control,
access, and one end-to-end flow (TC-31). For `v1.0` they ran on 24/11 and
26/11 with the runners rotated: Minh ran A's cases and TC-31, and Tiến ran B's
and C's, taking over Duy Anh's share so the tag would not wait (Tiến wrote none
of that code). All sixteen passed and the ledger check found no difference.

*Table T.3 — Pack R and its result on each tag (run numbers in
`tests/manual/runs.md`).*

| Area | Case | `v0.2` (27–29/10) | `v1.0` (24–26/11) |
|---|---|---|---|
| Goods receipts | TC-01 | Pass (67) | Pass (108) |
| Goods receipts | TC-03 | Pass (68) | Pass (109) |
| Dispensing | TC-04 | Pass (39) | Pass (111) |
| Dispensing | TC-06 | Pass (40) | Pass (112) |
| Dispensing | TC-07 | Pass (41) | Pass (113) |
| Dispensing | TC-09 | Pass (42) | Pass (114) |
| Dispensing | TC-12 | Pass (43) | Pass (115) |
| Sales and returns | TC-15 | Pass (44) | Pass (116) |
| Sales and returns | TC-16 | Pass (47) | Pass (117) |
| Sales and returns | TC-35 | Pass (46) | Pass (118) |
| Sales and returns | TC-50 | Pass (48) | Pass (119) |
| Stock control | TC-19 | Pass (49) | Pass (120) |
| Stock control | TC-21 | Pass (50) | Pass (121) |
| Access | TC-28 | Pass (51) | Pass (122) |
| Access | TC-43 | Pass (52) | Pass (123) |
| End to end | TC-31 | Pass (53) | Pass (110) |

After `v1.0`, a code review of the whole application found four faults no test
had caught (a stock-take reason that reset the book quantity, a decimal
quantity that crashed the cart, a price typed as `15.000` saved as 15 ₫, and a
token still valid after sign-out). Each fix came with a test, and they were
tagged `v1.0.1`. The screen review then led to `v1.0.2` (§3.2.4), again with
tests for the new commands. Both releases are covered by the automated tests,
but we did not re-run the manual cases on them before the content lock.

## 3.y.5 What testing could not show

No pharmacy staff have used the system, and TC-32 with outside users was not
run. TC-33 shows that the system runs on a second computer, but only one. TC-29 measures speed on one machine, not many users at once (apart from
the races). Long end-to-end runs on one Windows machine sometimes crashed
inside Node.js ("Worker exited unexpectedly"); CI on Linux never did, so we
record the CI result (`tests/README.md`).
