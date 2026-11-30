# Chapter 1 — Introduction

> **W09-A1 (#73), written by Tiến.** Updated from Chapter 1 of Proposal v1.1
> (11/10/2026) to what was built, on `v1.0.2` (27/11/2026).
> Citations use the Proposal's numbering (list at the end); the editor merges
> them into the report's reference list. Table numbers are set when the
> chapters are joined.

## 1.1 Background and Rationale

### Reasons for selecting the topic

All of us have bought medicine at small private pharmacies, and more than once
we were sold a box that had already expired. We only noticed at home, when we
read the label. We have also watched pharmacists look a medicine up in a
printed list or walk along the shelves to find it. Small pharmacies like these
usually keep stock per medicine in a notebook or a simple spreadsheet, not per
batch, so nobody knows which box expires first. The catalogue entry for our
topic describes the same problem: expired stock is found only when a customer
is already at the counter, and batches are tracked by hand [3].

The people affected are:

- **The pharmacy manager**, who does not know which batches will expire soon,
  finds expired goods too late and has to throw them away, and whose paper
  stock figures do not match the shelves.
- **The pharmacist**, who has to find the right box and check its expiry and
  the prescription by hand, often while customers wait, and has no record of
  which batch was given out if something goes wrong.
- **The cashier**, who writes sales and returns on paper. A wrong number is
  crossed out, so the history is lost.
- **The customer**, who in the end may go home with an expired medicine.

We chose this topic for three reasons. First, it is a real problem we have
seen ourselves, and it is about safety: Vietnamese retail pharmacies must keep
records and check the quality and expiry of their medicines under the Good
Pharmacy Practices circular [1], the Law on Pharmacy has special rules for
controlled medicines [6], and the WHO storage guide says the batch that expires
first should leave first (FEFO) [2]. Second, it has many business rules, not
only CRUD screens: FEFO batch selection, no expired batches, no negative stock,
a valid prescription for controlled medicines, and a stock ledger that is only
corrected by a new opposite entry [3], [4]. Third, the topic is rated
*Substantial* for two to three students [3], which fits a team of three.

### Importance and practical significance of the topic

With our system a pharmacy can (1) stop selling expired medicine, because the
system refuses to issue it; (2) waste less, because older batches go out
first; (3) explain every stock number from its movements; and (4) answer "who
gave out what, from which batch, and when". This is a student project that
runs on simulated data. It gives no medical advice, does not check drug
interactions and is not certified against any regulation.

## 1.2 Objectives of the Project

### General objectives

In ten weeks we wanted to analyse, design, build and test a web application
for one pharmacy. It tracks every medicine by batch, from the moment it is
received until it is dispensed, sold or returned. The system, not the staff's
memory, should stop expired stock from going out, and every change in stock
should show who made it and from which document.

### Specific objectives

Table 1.1 repeats the objectives and measures from our Proposal and adds what
we actually achieved. The evidence is in the repository: requirements in
`docs/requirements/`, test runs in `tests/manual/runs.md` and weekly reports in
`docs/progress/`.

*Table 1.1 — Specific objectives, measures and results*

| ID | Objective | Measure of success (Proposal) | Result |
|---|---|---|---|
| SO1 | Specify the system as numbered, testable requirements | 48 FR and 13 measurable NFR; every Must FR traced to a use case and a test case; decisions reviewed by a practising pharmacist | Met. 48 FR and 13 NFR in `functional-requirements.md`, each traced in `traceability-matrix.md`; DEC-01–10 reviewed in week 4; the follow-up on DEC-09 and DEC-10 was prepared but not held |
| SO2 | Implement the Must use cases end to end | 13/13 Must use cases from UI to database, surviving a restart | Met, and more: all 13 Must and all 3 Should use cases (UC13–UC15) are built |
| SO3 | Enforce the business rules in the business layer | BR01–05, BR07, BR10, BR11 in domain/service classes, each with ≥ 3 automated tests | Met. Each rule has `BRxx-*` tests (`docs/design/business-rule-scenarios.md`); BR08 and BR09 (Should) too |
| SO4 | Separate three roles | 0 forbidden calls succeed in the role × endpoint test (TC-53) | Met. TC-53 passed on 77 routes × 3 roles (run 91); the same automated check now covers all 81 routes of `v1.0.2` in CI |
| SO5 | Test the system and document the results | Every Must-rule test case incl. TC-26, TC-54, TC-62, plus ≥ 45 of 63 test cases run by a member other than the author | Met. We ended with 65 test cases (TC-64 and TC-65 were added). 61 of them passed in a run by a member who did not write the feature, and TC-27 and TC-33 were run by their authors (see Ch.3 *Testing*); TC-32 and TC-34 are not run yet |
| SO6 | Meet the quality targets | NFR-01–03 measured on the reference machine and with two outside users | NFR-01, 02 and 13 met easily (TC-29, run 83: 22 ms, 71 ms and 258 ms against 1 s, 3 s and 2 s). NFR-03 is **not verified**: TC-32 with two outside users was not run. One outside person tried the task sheet on 04/11, but no times were kept |
| SO7 | Deliver a system others can run | 50–200 realistic seed records; a fresh clone runs from the README in ≤ 30 min | Seed data: 60 medicines, 10 suppliers, 12 patients, 7 prescribers, 120 batches from 24 receipts and two months of sales. Run guide in `docs/run-guide.md`; Minh ran TC-33 on his own Windows PC with Docker: a fresh clone was running with the seed data in about 5–10 minutes, with no problem (run 129) |
| SO8 | Work as a team with visible evidence | Weeks 4–9: every member merges a reviewed PR for their own slice and reviews another member's PR each week | Partly met. In weeks 2–4 only Tiến committed, and in week 4 nobody did. In weeks 5–8 all three merged reviewed pull requests for their own parts. Week 9 had no commits from anyone; work started again in week 10 (Appendix C) |

## 1.3 Scope of the Study

### Research scope

We studied the part of a retail pharmacy's work that is about stock and
dispensing: batches and expiry dates, goods receipts, prescriptions and
dispensing, over-the-counter sales and returns, stock takes, alerts and stock
reports. We read the regulations [1], [6], [17] and the WHO guide [2] only to
understand the domain. We did not study pharmacology or clinical decisions.

### System/application scope

In the Proposal we sorted the scope with MoSCoW, so that we knew what to cut
first if time ran out. Table 1.2 shows what happened to each part.

*Table 1.2 — Scope proposed and scope built*

| Priority | Proposed | Built |
|---|---|---|
| Must (13 use cases) | UC01–UC12 and UC16: catalogue with price and classification, suppliers, goods receipts, stock lookup and batch history, prescriptions with pharmacist verification, dispensing, sales, returns into quarantine, stock take, low-stock and expiry alerts with write-off, stock movement report, sign in/out; BR01–05, BR07, BR10, BR11; three roles | All built |
| Should (3 use cases and extras) | UC13 price history, UC14 customers and prescribers, UC15 users and roles; quarantine assessment and destruction records (FR-46, FR-47); BR08, BR09; backup and restore | All built, after the Must-core gate in week 7 |
| Could | Unit-of-measure conversion (BR06, FR-42); export of reports to Excel or PDF (FR-43) | BR06 not built (we cut it first, as planned). FR-43 built as CSV export of the expiry and stock movement reports, plus printing of receipts, return slips and hand-over records |
| Added | — | An overview page for each role, and the LotOrder visual identity |

*Table 1.3 — Size against the expectation for three students [3]*

| Dimension | Expected | Proposed | Built |
|---|---|---|---|
| Use cases end to end | 13–16 | 16 | 16 |
| Meaningful domain classes | 16–22 | 25 | 29 entity classes in `src/backend/src/entities/` |
| Roles with distinct permissions | 3+ | 3 | 3 (Manager, Pharmacist, Cashier), 14 permissions checked in the service layer |
| Non-trivial business rules | 6+ | 11 | 10 (BR06 not built) |
| Documented test cases | 20+ | 63 | 65, plus 131 unit, 673 end-to-end (12 skipped) and 45 web-client automated tests (on `v1.0.2`) |

The out-of-scope list from the Proposal did not change: one branch only; no
link to national systems, e-prescriptions, insurance or e-invoices; no online
payment, barcode scanning or automatic reordering; no clinical checks; no
mobile app or public deployment; simulated data only.

### Organizational and time scope

The project ran for ten weeks, from Monday 14/09/2026 (week 1) to Sunday
22/11/2026 (week 10), with about 12 hours per member per week; the final
fixes and releases were finished by 27/11. Dr. Nguyen Tri Hai supervised us
online. There is one pharmacy, prices are in VND, and every date rule uses
Vietnam time (Asia/Ho_Chi_Minh).

## 1.4 Research Methodologies

### Data collection

Most requirements came from documents: the catalogue entry for topic 12 [3],
the course guidelines and materials [4], [5], the Law on Pharmacy [6], the GPP
circular [1], the prescription circular [17] and the WHO storage guide [2].
From these we wrote the business rules, requirements and use cases [7]–[9].

### Observation and practical investigation

We observed small pharmacies informally, as customers. In week 4 a practising
pharmacist went through our ten business decisions with us in a recorded
conversation (`docs/requirements/pharmacist-review-week4.md`). The follow-up on
DEC-09 and DEC-10 did not happen, so those two are still our own decisions.
The pharmacist is a relative of the team leader and was our only reviewer, so
this is an informal check.

### Data analysis

We turned the domain into an entity model and an ERD generated from the code,
wrote a decision table for each open business question
(`docs/requirements/business-decisions.md`), and traced every requirement to
its use case, code and test.

### Comparative and statistical methods

We compared desktop with web, and several frameworks, before choosing the
stack (Ch.2). Performance was measured as the median of 10 runs on a large
test database (TC-29), and backup and restore by comparing balance checksums
(TC-30).

### Interviews and surveys

The pharmacist review was a structured conversation with one question per
business decision. We did not run a survey.

### Development method

We built one use case at a time, wrote the tests for each business rule first,
and merged every change through a pull request reviewed by another member,
with CI required on `main`. We planned `v0.1` in week 5, `v0.2` in week 7 and
`v1.0` in week 9; in practice `v0.1` was one week late (20/10), `v0.2` on time
(31/10), and `v1.0` came on 26/11 after the final regression, followed by
`v1.0.1` and `v1.0.2` (26–27/11). Work packages are GitHub Issues under weekly
milestones, and our meetings and weekly reports are in `docs/journal.md` and
`docs/progress/`.

## 1.5 Structure of the Report

The report follows the course template [4]. Chapter 2 gives the theoretical
background (the layered architecture, the persistence technology, FEFO), the
current manual process and the requirement analysis. Chapter 3 is the main
part: the system design (use cases, data flow, ERD, interface design), every
implemented function with its inputs, outputs and screenshots, the functions
we did not build and why, and the testing process and results. Chapter 4
compares what we finished with what we proposed, and gives the limitations,
future work and what each member learned. The references and appendices come
last: the proposal feedback (Appendix A), the AI-use declaration (Appendix B),
the contribution table (Appendix C), where to find our week 7 rubric
self-check (Appendix D), the
manual test cases and run log (Appendix E), and the libraries and licences
(Appendix F).

## References (this chapter)

Numbering follows the Proposal; the editor merges it into the report's list.

[1] Ministry of Health of Vietnam, "Circular No. 02/2018/TT-BYT on Good
Pharmacy Practices," Hanoi, Vietnam, Jan. 22, 2018.

[2] World Health Organization, "Annex 9: Guide to good storage practices for
pharmaceuticals," in *WHO Expert Committee on Specifications for
Pharmaceutical Preparations: Thirty-seventh Report*, WHO Technical Report
Series, no. 908. Geneva, Switzerland: WHO, 2003.

[3] N. T. Hai, "Application Programming Project: Suggested Project Titles,"
Faculty of Information Technology, Van Lang University, Ho Chi Minh City,
Vietnam, 2026.

[4] N. T. Hai, "Application Programming Project: Course Guidelines for
Students," Faculty of Information Technology, Van Lang University, Ho Chi Minh
City, Vietnam, 2026.

[5] N. T. Hai, "Application Programming Project: Self-study Materials Pack,"
Faculty of Information Technology, Van Lang University, Ho Chi Minh City,
Vietnam, 2026.

[6] National Assembly of Vietnam, "Law on Pharmacy No. 105/2016/QH13," Hanoi,
Vietnam, Apr. 6, 2016 (amended in 2024).

[7] I. Sommerville, *Software Engineering*, 10th ed. Boston, MA, USA: Pearson,
2016.

[8] K. Wiegers and J. Beatty, *Software Requirements*, 3rd ed. Redmond, WA,
USA: Microsoft Press, 2013.

[9] A. Cockburn, *Writing Effective Use Cases*. Boston, MA, USA:
Addison-Wesley, 2001.

[17] Ministry of Health of Vietnam, "Circular No. 26/2025/TT-BYT on
prescriptions and the prescribing of chemical and biological medicines in
outpatient treatment," Hanoi, Vietnam, Jun. 30, 2025.
