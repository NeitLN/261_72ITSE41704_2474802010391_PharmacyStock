# Ch.2 — Background

> **W08-A3 (#66) and W09-A1, written by Tiến.** Describes `v1.0.2`
> (27/11/2026). Nothing is cited here that we have not read.

This chapter explains the two things our system is built on: how a small
pharmacy handles stock and prescriptions, which gives us the rules, and the
technical choices that keep those rules true when several people use the
system at the same time.

## 2.1 How a pharmacy handles stock and prescriptions

### Stock is managed by batch and expiry date

A pharmacy does not just hold "Paracetamol 500 mg". It holds several
deliveries of it, and each one has its own batch number and expiry date. The
Joint FIP/WHO guidelines on good pharmacy practice ask pharmacists to make sure
that "regular monitoring of the medicines inventory is conducted", including
"periodic inspection for expiration dates and removal of outdated stock" [1].
The Vietnamese inspection checklist for retail outlets checks, on receipt,
"Hạn dùng của thuốc" (the medicine's expiry date) and that medicines are still
in the manufacturer's packaging (Circular 02/2018/TT-BYT, Annex II-2b, item
8.1; our translation) [2].

The pharmacist who reviewed our business decisions in week 4 told us the same
thing from practice: managing medicines "theo từng lô và hạn sử dụng" (by batch
and expiry date) is what lets a pharmacy control its stock, and a batch that
expires during the customer's course of treatment should be pointed out at the
counter (pharmacist review, DEC-01, 2026) [3]. That is why our system keeps
every quantity on the batch, not on the medicine (§3.2.3), and why it already
refuses a batch that expires today (DEC-01).

### First expiry, first out

When there are several batches of the same medicine, the one that expires
first should go out first, so that stock does not go out of date on the shelf.
This is called *first expiry, first out* (FEFO). It is different from *first
in, first out* (FIFO) when a later delivery expires sooner than an earlier one.
The WHO good storage and distribution practices define FEFO as "a distribution
procedure that ensures that the stock with the earliest expiry date is
distributed and/or used before an identical stock item with a later expiry
date is distributed and/or used" [8, §3], and ask for stock to be rotated in
that way [8, §12.30]. In our system FEFO is business rule BR01, and the class
`FefoAllocator` applies it to both dispensing and over-the-counter sales.
Refusing a batch that expires today (DEC-01) is our own rule; it is not part
of the WHO definition.

### Prescriptions, dispensing and returns

A prescription has to be checked before anything is handed over. The
pharmacist who reviewed our decisions listed what to check: the patient's
details, the medicine name, strength, dose and route, the issue date and the
prescriber, and also warned that a prescription being in the system "chưa có
nghĩa là có thể cấp thuốc ngay" (does not mean it can be dispensed at once)
[3]. So our system keeps *received* and *verified* prescriptions apart
(FR-44). When there is not enough stock, the pharmacist and the patient decide
whether a partial hand-over is acceptable, and the amount still owed must be
written down [3]. That is why we store the prescribed and the dispensed
quantities separately.

Returned medicines cannot simply go back on the shelf, because "mình không
biết khách đã bảo quản như thế nào" (we do not know how the customer stored
them) [3]. The FIP/WHO guidelines also ask for recalled products to be
"immediately stored separately … and prevented from being available for
further dispensing" [1], and the Vietnamese checklist asks for recalled or
non-permitted medicines to be returned or destroyed, with records kept (items
9.2, 9.4) [2]. In our system a return goes into *quarantine* (BR11), and it can
only leave through a recorded assessment or destruction.

## 2.2 Technical background

### A layered server with NestJS

We wrote the server in TypeScript with NestJS. In NestJS, "a module is a class
annotated with the `@Module()` decorator", and modules "are the recommended way
to organize your components" [4]. Each group of use cases is one module with
three layers:

- the **controller** receives the HTTP request and passes it to the service;
- the **service** checks the user's permission and contains all the business
  rules;
- the **entities** and the **stock ledger** read and write the database.

No rule is written in a controller or in the user interface (NFR-11). Rules
that do not need the database, like FEFO or prescription validity, are plain
classes (`FefoAllocator`, `PrescriptionValidator`, `ExpiryPolicy`), so we can
unit-test them with fixed dates.

### Data access with TypeORM and migrations

TypeORM maps our entity classes to database tables. We never let it create the
schema from the entities when the server starts: TypeORM's own documentation
calls `synchronize: true` "unsafe … on production once you get data in your
database", and describes a migration as "a single file with SQL queries to
update a database schema" [5]. So every schema change is a migration file in
Git, applied with `npm run migration:run`. At `v1.0.2` there are eight
(§3.2.3).

### Concurrency with row locks in PostgreSQL

Two staff may sell the last units of a medicine at the same moment, and the
stock must never go below zero. We use PostgreSQL row locks for this.
`SELECT … FOR UPDATE` "causes the rows retrieved … to be locked as though for
update", which "prevents them from being locked, modified or deleted by other
transactions until the current transaction ends" [6]. Every command that moves
stock first locks the medicine rows it touches, in ascending id order, and
only then the batches. Because two commands on the same medicine meet at the
medicine row first, the second one simply waits for the first. If PostgreSQL
still reports a deadlock, the ledger rolls the transaction back and tries once
more (§3.2.3).

### The user interface

The client is a React single-page application. It talks to the server through
a JSON API and sends a signed token with each request. React builds the
interface from components, "a piece of the UI (user interface) that has its
own logic and appearance" [9]. Vite gives us the development server and the
production build [7], and the Ant Design library gives us ready-made React
tables, forms and dialogs [10].

## References (this chapter)

Numbered for this chapter; the chapters' lists are merged into one numbering
when the report is built.

[1] World Health Organization and International Pharmaceutical Federation,
"Joint FIP/WHO guidelines on good pharmacy practice: standards for quality of
pharmacy services," WHO Technical Report Series, No. 961, Annex 8, 2011.

[2] Bộ Y tế, "Thông tư 02/2018/TT-BYT … Phụ lục II-2b: Danh mục kiểm tra thực
hành tốt cơ sở bán lẻ thuốc đối với quầy thuốc," consolidated with Circulars
12/2020/TT-BYT and 11/2025/TT-BYT.

[3] Pharmacist review of the team's business decisions, informal recorded
conversation, week 4, 2026; summary checked against the recording,
`docs/requirements/pharmacist-review-week4.md`.

[4] NestJS, "Modules." [Online]. Available:
https://docs.nestjs.com/modules (read 02/11/2026).

[5] TypeORM, "Why migrations." [Online]. Available:
https://github.com/typeorm/typeorm/blob/master/docs/docs/migrations/01-why.md
(read 02/11/2026).

[6] PostgreSQL Global Development Group, "PostgreSQL 18
Documentation, §13.3.2 Row-Level Locks." [Online]. Available:
https://www.postgresql.org/docs/current/explicit-locking.html (read
02/11/2026).

[7] Vite, "Getting Started." [Online]. Available:
https://vite.dev/guide/ (read 03/11/2026).

[8] World Health Organization, "Good storage and distribution practices
for medical products," WHO Technical Report Series, No. 1025, Annex 7, 2020.
[Online]. Available: https://www.who.int/publications/m/item/trs-1025-annex-7
(copy read: https://www.gmp-compliance.org/files/guidemgr/TRS1025_Annex7.pdf,
03/11/2026).

[9] React, "Quick Start." [Online]. Available: https://react.dev/learn
(read 03/11/2026).

[10] Ant Design, "Ant Design of React." [Online]. Available:
https://ant.design/docs/react/introduce/ (read 03/11/2026).
