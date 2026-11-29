# Ch.3 — Architecture and data

> **Written by Tiến (W08-A3 #66, W09-A1).** The ERD and class diagram are
> generated from the code (#71). Describes `v1.0.2` (27/11/2026).

## 3.1 Architecture

The system has three parts: a React client in the browser, a NestJS server
and a PostgreSQL 18 database (Figure 3.1). The client never talks to the
database directly; every read and write goes through the server's JSON API
under `/api` with a signed token (NFR-05).

```mermaid
flowchart LR
    subgraph Browser["Browser"]
        UI["React client<br/>Ant Design · React Router"]
    end
    subgraph Server["NestJS server (Node.js)"]
        C["Controllers<br/>routes · DTO validation"]
        S["Services<br/>assertPermission · business rules · transactions"]
        D["Data access<br/>TypeORM entities · StockLedger"]
        C --> S --> D
    end
    DB[("PostgreSQL 18")]
    UI -- "JSON over HTTP /api<br/>signed token" --> C
    D -- "SQL, row locks" --> DB
```

*Figure 3.1 — Client, server and database, with the three server layers.*

Inside the server, each group of use cases is a NestJS module (18 modules,
for example `catalogue`, `receiving`, `dispensing`, `sales`, `stocktake`,
`reports`), and every module has the same three layers (Table 3.L). Rules that
do not need the database are plain classes with their own unit tests:
`FefoAllocator`, `PrescriptionValidator`, `ExpiryPolicy` and `ReportGenerator`.
Services throw our own domain errors (`ValidationFailed`, `PermissionDenied`,
`NotFound`, `Conflict`, `BusinessRuleViolation`), and one filter turns them
into the same JSON shape with the field name, so the client can show each
message under its field (NFR-04).

*Table 3.L — The three layers of every server module.*

| Layer | What it does | What it never does |
|---|---|---|
| Controller (`*.controller.ts`) | Maps a route and its validated DTO to one service call | Holds a rule or touches the database |
| Service (`*.service.ts`) | Checks the permission first (`assertPermission`), applies the business rules, runs the transaction | Changes a stock quantity directly |
| Data access (entities, `StockLedger`) | Reads and writes rows; `StockLedger` is the only code that changes stock and refuses a change that would make it negative (BR03) | Checks permissions or a use case's own rules |

## 3.4 Data flow of one command

Figure 3.9 shows the data flow of the main stock commands: who sends data in,
which process handles it and which data stores it reads and writes. Every
command that changes stock writes through the ledger into `batches` and
`stock_movements`.

```mermaid
flowchart LR
    MGR(["Manager"]) -- "receipt lines" --> P1["1 Record goods receipt"]
    PH(["Pharmacist"]) -- "verified prescription, quantities" --> P2["2 Dispense"]
    CA(["Cashier"]) -- "sale lines, request ID" --> P3["3 Sell over the counter"]
    CA -- "receipt number, lines to return" --> P4["4 Return into quarantine"]
    P1 & P2 & P3 & P4 --> L["5 StockLedger: lock, check, post"]
    L <--> DB1[("batches")]
    L --> DB2[("stock_movements")]
    DB3[("medicine_prices")] -- "price on the sale date" --> P3
    P2 <--> DB4[("prescriptions")]
    P3 --> DB5[("sales, processed_requests")]
    P3 -- "receipt" --> CA
    P2 -- "hand-over record" --> PH
```

*Figure 3.9 — Data flow of the stock commands.*

Figure 3.10 follows one of them, an over-the-counter sale. The client sends
the lines with a request ID; the service checks `sale.create`; the ledger
locks the medicines in id order and then their batches in FEFO order;
`FefoAllocator` splits each quantity across batches; the service reads the
prices in force on the sale date, writes the sale, its lines and one `SALE`
movement per batch, and stores the result under the request ID, so a repeated
request returns the same receipt (FR-23). On a database with 10,000 movements
this takes 66 ms on the server and 258 ms from *Pay* to the receipt on screen
(TC-29).

{{diagram:sequence-diagrams.md@2a. Over-the-counter sale|Figure 3.10 — Sequence of an over-the-counter sale (UC07)}}

## 3.2 Data

The schema has 29 entities (`src/backend/src/entities/`) in six groups
(Table 3.1).

*Table 3.1 — Entity groups.*

| Group | Entities |
|---|---|
| Catalogue | `Medicine`, `MedicineCategory`, `UnitOfMeasure`, `MedicinePrice` |
| Purchasing | `Supplier`, `GoodsReceipt`, `GoodsReceiptLine` |
| Prescriptions and dispensing | `Customer`, `Prescriber`, `Prescription`, `PrescriptionItem`, `DispenseLine` |
| Sales and returns | `Sale`, `SaleLine`, `SaleReturn`, `ReturnLine` |
| Stock control | `Batch`, `StockMovement`, `StockTake`, `StockTakeLine`, `StockTakeMedicine`, `StockTakeCounter`, `StockAlert`, `DestructionRecord` |
| Access, audit, infrastructure | `User`, `Role`, `Permission`, `AuditLog`, `ProcessedRequest` |

We generate the ERD from the entities with `npm run diagrams` (#71) and draw
it per subsystem so that each part stays readable: Figure 3.2 shows the
catalogue, Figure 3.3 purchasing, Figure 3.4 stock and control, Figure 3.5
prescriptions and dispensing, Figure 3.6 sales and returns, and Figure 3.7
access and infrastructure. The full column list is in
`docs/design/data-dictionary.md`.

{{diagram:erd.md@Catalogue|Figure 3.2 — ERD: catalogue}}

{{diagram:erd.md@Purchasing|Figure 3.3 — ERD: purchasing}}

{{diagram:erd.md@Stock and control|Figure 3.4 — ERD: stock and control}}

{{diagram:erd.md@Prescriptions and dispensing|Figure 3.5 — ERD: prescriptions and dispensing}}

{{diagram:erd.md@Sales and returns|Figure 3.6 — ERD: sales and returns}}

{{diagram:erd.md@Access and infrastructure|Figure 3.7 — ERD: access and infrastructure}}

Figure 3.8 is the class diagram of the services and domain classes around the
ledger (`docs/diagrams/class-diagram.md`).

{{diagram:class-diagram.md@Stock: the ledger and the rules it applies|Figure 3.8 — Class diagram: the stock ledger and the rules it applies}}

Five decisions shaped our data model:

1. **Stock is kept on `Batch`, never on `Medicine`,** because expiry belongs to
   a delivery. A batch has three quantities: sellable, quarantine and pending
   destruction.
2. **`StockMovement` is append-only.** A database trigger refuses every
   `UPDATE` and `DELETE`; a correction is a new opposite movement (BR05).
3. **Expiry is calculated, not stored,** from the business date in Vietnam
   time (DEC-01), so it is never out of date after midnight.
4. **What was prescribed and what was handed over are different rows**
   (`PrescriptionItem`, `DispenseLine`), which makes partial dispensing and
   BR07 possible.
5. **Prices are copied onto each line** and kept as a dated history (BR09).
   Money is `numeric(12,2)` and is never handled as a floating-point number.

The schema is built only by migrations (`synchronize` is off). There are
eight: the initial schema with its constraints and triggers, and seven short
changes, each merged with the feature that needed it (Appendix F).

## 3.3 The stock ledger

Every stock change goes through one class, `StockLedger`
(`src/backend/src/stock/stock-ledger.ts`). In one transaction it locks the
rows, changes the batch quantities and writes one movement per change, and the
document (receipt, dispense lines, sale, return) is saved in the same
transaction, so they commit or roll back together (FR-09, NFR-07). The ledger
always locks in the same order, first every medicine in ascending id and then
the batches, so two commands cannot end up waiting for each other.

### Code excerpt 3.1 — the ledger checks the lock order in code

`src/backend/src/stock/stock-ledger.ts`, `lockMedicines` (query shortened)

```ts
const ids = [...new Set(medicineIds.map((id) => id.toLowerCase()))]
  .filter((id) => !this.lockedMedicines.has(id))
  .sort();
if (ids.length === 0) return;
if (this.lockedBatches.size > 0) {
  throw new Error('Lock order: lock every medicine before any batch.');
}
if (this.highestMedicineId !== null && ids[0] < this.highestMedicineId) {
  throw new Error(
    'Lock order: medicines must be locked in ascending id; lock them all in one call.',
  );
}
// SELECT … FROM medicines WHERE id IN (…) ORDER BY id FOR NO KEY UPDATE
```

We did not want to rely only on a note in a design document, because it is
easy to forget in a new feature. So the ledger throws an error when code locks
in the wrong order, and the mistake shows up straight away in the tests, not
as a deadlock months later. Because a sale and a dispensing both lock the
medicine first, the second one waits, sees the new quantity and is refused
(BR03). Below the code there are extra checks: `CHECK` constraints refuse a
negative quantity, a trigger refuses edits to movements, a unique index allows
each movement to be reversed only once, and in the tests a global `afterEach`
compares every batch with the sum of its movements (NFR-08).
