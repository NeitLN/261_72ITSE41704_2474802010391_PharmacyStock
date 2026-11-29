# Appendix B — Declaration of AI-tool use

> Source: `docs/ai-use-log.md` (rows each member wrote for themselves), the
> pull requests and issues named below, and CONTRIBUTING, *Use of AI tools*.

## B.1 Tools

*Table — AI tools used in the project.*

| Tool | Provider | Used by | Used for |
|---|---|---|---|
| Claude Code | Anthropic | Tiến, Duy Anh | Drafting code, tests and documents; code review; review drafts; scripted browser runs and screenshots; the report build script |
| Claude API (Fable model), called from a script | Anthropic | Tiến | The screen review before `v1.0.2`: four reviewers and a lead reading 44 screenshots |
| Codex | OpenAI | Tiến | A second, read-only review of large changes before they were merged |
| opencode | open source | Duy Anh | Small tasks from written task cards; scripted UI runs |

## B.2 How the output was checked

The same rules applied to every member and every tool:

- Nothing was merged on an AI tool's word. Each change went through a pull
  request with CI green (backend unit and e2e on PostgreSQL, frontend tests,
  lint and build).
- The member who submitted the work read the diff and ran it: the suites
  locally, and the screen in the browser.
- Each business rule has a named test (`UC03-19`, `BR01-01`, `RACE-01`…),
  and the manual test cases were run by a member other than the author, with
  the commit and the actual result written in the run log (Appendix E).
- Every member must be able to explain any code submitted under their name.

## B.3 Use by member

### Võ Việt Tiến (A, team leader)

I used Claude Code throughout, for my modules (catalogue and pricing,
suppliers and goods receipts, the stock ledger; UC01–UC04, UC13), the CI
workflows, the project dashboard, the report build script
(`build_report.py`) and the report text. In week 10 it was also used for a
code review of the whole repository, whose findings became `v1.0.1`
(#312–#314); for the fixes from the screen review in `v1.0.2` (#316); for
captions and figures of this report (#323); and for drafting my reviews of
my teammates' pull requests, which I read and posted from my account. The
screen review itself was a script calling the Claude API: four reviewers
(visual design, task flows, accessibility, wording) and a lead read the
screenshots. Codex gave a second, read-only review of large changes. The
signature in Figure C.3 was rendered from a handwriting font by a script, at
my request; my skills paragraph in §4.2 is my own text with language edits.

I verified the output by reading every diff, running the suites (131 unit
and 673 e2e tests at `v1.0.2`), clicking through every screen for the three
roles, and asking my teammates to re-run the manual cases. Output was
corrected or rejected when it did not hold up, for example:

- a test for reversing a goods receipt first set batch quantities directly in
  the database; it was rewritten to use a real sale, so it exercises the
  rule rather than bypasses it;
- a test that listed the day's sales failed now and then because two sales
  had the same timestamp; the query was given a second sort key
  (receipt number);
- of the screen review's proposals, I kept the confirmation on removing a
  cart line and the prescriber filter control, and rejected the lead's
  concern about a seven-hour time-zone shift, which the code did not have.

### Bùi Duy Anh (B)

From Duy Anh's own rows in `docs/ai-use-log.md` (weeks 5–7): Claude Code for
architecture planning, the core rules and tests of UC05–UC08
(`FefoAllocator`, `ExpiryPolicy`, `PrescriptionValidator`), specifications and
sequence diagrams, and drafts of the reviews he posted; opencode for small
tasks from task cards (customers and prescribers API, screens for UC05 and
UC06, the Returns screen) and for scripted UI runs. He verified the work by
running the unit and e2e suites, trying each flow in the browser, and checking
the run screenshots. Corrections he recorded include the Verify button that
spun for ever (fixed in #108), the reason length added to match the UC08
spec, sequence diagram 3 redrawn to the lock order as built, and run
screenshots rejected and taken again.

### Võ Hoàng Minh (C)

*Minh's rows, to be written by Minh: the tools he used, the work they touched, how he verified it and what he corrected.*

## B.4 Share of AI-assisted work

Estimated per member from the log and the pull requests, not measured by a
tool. For A's work, most of the code, tests and report text started as a
draft from an AI assistant that was then read, run and corrected; the design
decisions (the ledger, the lock order, the business rules agreed with the
pharmacist) and the acceptance of each change were mine. Duy Anh's rows show
the same pattern for B: an assistant drafted, he checked and corrected.
