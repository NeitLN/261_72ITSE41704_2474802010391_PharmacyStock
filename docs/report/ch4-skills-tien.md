# Ch.4 Skills gained — Võ Việt Tiến (A)

> Paragraph for *Knowledge and Skills Gained* in Ch.4, in my own words. The
> report build places it in §4.2.

My main responsibilities were the medicine catalogue, pricing, suppliers,
goods receipts, and the shared StockLedger. Since all three members relied on
the stock ledger, I learned how important it was to agree on a common design
early and keep it consistent throughout development.

One of the most valuable technical lessons was maintaining data integrity.
For example, when a goods receipt was recorded incorrectly, the solution was
to create reverse movements instead of editing or deleting the original
records. I also learned how database transactions and a consistent locking
order help prevent concurrency problems.

As the team leader, I learned how to divide tasks, plan weekly work using
GitHub Issues and Projects, review pull requests, and check CI results before
merging. Not everything went according to the original plan, especially
during the early weeks. This taught me to follow the team's progress more
closely and give clear feedback when something needed to be corrected.

I also realized that passing automated tests does not mean the application is
completely correct. When we walked through every screen, we found forms that
took "today" from the browser clock instead of the server's business date,
and the final screen review found a date field showing `mm/dd/yyyy` while the
rest of the app used `YYYY-MM-DD`. These issues helped me understand the
importance of manual testing from the user's perspective.

When I used AI tools, I learned to review suggestions against the existing
code and business requirements before accepting them. The habit I want to
keep for future projects is writing clear business rules, breaking work into
smaller tasks, and providing test evidence before considering a feature
complete.
