# Chapter 9 — Enterprise Data Basics and Data Modeling

*Enterprise Architecture: From Zero to Expert · Part 3 — Pillar 2 (D): Data Architecture*  
**Bhawani Shanker**

> **Where we are:** Step 9 of 34 · Pillar 2 of 4 (D in B-D-A-T: Data) · Previously: How Teams Shape Software (Ch 8) · Now: Enterprise Data Basics and Data Modeling · Next: Master Data Management and One Source of Truth (Ch 10)  
> **One-sentence big idea:** Agree on what your core business facts mean—and keep fast checkout databases separate from slow reporting queries—before you pick or build any software.

---

## Why Data Comes Right After Business

In Part 2, you mapped what your business does (capabilities), how it delivers value (value streams), and how teams work together. Most companies jump straight from business goals to buying apps. That is a classic trap.

Apps come and go every five to ten years. Your core business facts—customers, orders, invoices, and products—last for decades. If two teams disagree on what counts as an "active customer" or an "order," buying new software only lets them argue faster.

Think of it like opening a restaurant. Before you buy ovens or hire cooks (Applications), you agree on the menu and exact recipes (Data). That is why **D (Data)** sits right after **B (Business)** and right before **A (Application)** in **B-D-A-T**.

---

## The Three Zoom Levels of Data Modeling

A **data model** is simply a clear map of what facts a business tracks and how those facts connect. You would never hand a plumber's pipe diagram to a homeowner who just wants to see where the kitchen goes. Data modeling works the same way, using three zoom levels:

| Zoom level | Audience | House analogy | What it shows |
|---|---|---|---|
| **Conceptual** | Business leaders | Napkin sketch of rooms | Big boxes and links ("Customer places Order") |
| **Logical** | Architects & analysts | Floor plan with measurements | Fields, keys, and rules (`order_total >= 0`) |
| **Physical** | DBAs & engineers | Blueprint with pipes & wires | Exact tables, types (`BIGINT`), and indexes |

```mermaid
flowchart LR
    C["Conceptual Model (Whiteboard: Customer -> Order -> Product)"] --> L["Logical Model (Fields & Rules: customer_id, order_total >= 0)"]
    L --> P["Physical Model (Real DB: BIGINT, DECIMAL, B-Tree Index)"]
```

- **Conceptual model:** Drawn on a whiteboard in 20 minutes. No database jargon. Everyone agrees on the nouns (Customer, Order, Payment) and how they relate (one Customer can place many Orders).
- **Logical model:** Adds the exact fields (`email`, `order_date`, `currency`) and business rules ("an order cannot exist without a customer"). Still independent of PostgreSQL, Oracle, or DynamoDB.
- **Physical model:** Turns the logical plan into real database tables, column sizes, partitions, and indexes tuned for speed.

Never skip the conceptual step. Fixing a misunderstanding on a whiteboard costs ten minutes; fixing it after a database goes live costs six months.

---

## The Four Everyday Types of Business Data

Not all data behaves the same way. Treating every table alike leads to messy permissions, slow queries, and broken reports. Almost every enterprise fact fits into four simple buckets:

1. **Transactional data** — the daily receipts of the business. Orders, payments, shipments, support tickets, and clicks. It grows fast and records *what happened and when*.
2. **Master data** — the core nouns of the company. Customers, products, suppliers, and employees. It changes slowly, is shared everywhere, and must stay accurate (we dive deep into this in Chapter 10).
3. **Reference data** — shared lookup codes that keep values consistent. Country codes (`IN`, `US`), currencies (`INR`, `USD`), tax brackets, and order statuses (`PAID`, `SHIPPED`).
4. **Reporting (analytical) data** — rolled-up summaries built for decisions. Monthly revenue by region, 30-day churn rate, or warehouse stock forecasts.

---

## Cash Register vs. Accountant: OLTP vs. OLAP

Two official terms show up in every architecture meeting: **`OLTP`** and **`OLAP`**. Both are easy once you picture a busy supermarket.

- **`OLTP` (Online Transaction Processing)** is the **cash register**. It handles thousands of tiny, fast reads and writes every second: scan one barcode, charge one card, update one inventory count. Each action touches just a few rows and must finish in milliseconds.
- **`OLAP` (Online Analytical Processing)** is the **monthly accountant** sitting in the back office. It reads millions of rows at once to answer big questions: "Which product category grew fastest across Europe over the last three winters?"

```mermaid
flowchart LR
    App["Checkout App (Fast Writes)"] --> OLTP["OLTP Cash Register (Row Store, Low Latency)"]
    OLTP -->|"Copy / Stream (CDC)"| OLAP["OLAP Monthly Accountant (Column Store, Heavy Scans)"]
    BI["Executive Dashboard (Big Queries)"] --> OLAP
```

**Why putting both on one database breaks checkout:** Suppose an analyst runs a giant three-year sales report directly on the checkout database at noon on Black Friday. That scan grabs locks, fills memory, and saturates disk I/O. Suddenly, customers waiting at the cash register time out and abandon their carts.

The rule is simple: **keep the cash register and the accountant in separate rooms.** Copy changes from `OLTP` to `OLAP` using read replicas or streaming pipelines so reporting never slows down live customers.

---

## One-Big-Model vs. Team-Owned Models

Once companies see the value of modeling, many try to build one giant **Canonical Data Model**—a single, company-wide definition of every field in every table.

Think of it like forcing the bakery, the pharmacy, and the auto shop in a mall to share one giant spreadsheet for "Item." Every time the pharmacy wants to add `prescription_required`, the bakery and auto shop have to attend a committee meeting. Delivery grinds to a halt.

The modern alternative is **Team-Owned Models** (often called *Bounded-Context Models* in Domain-Driven Design). Each domain owns its internal model—Shipping cares about package weight and box size, while Billing cares about tax codes and invoice totals.

```mermaid
flowchart TD
    subgraph M1["One-Big-Model (Bottleneck)"]
        G["Giant Shared Customer & Product Table"]
        S1["Sales"] --> G
        B1["Billing"] --> G
        W1["Shipping"] --> G
    end
    subgraph M2["Team-Owned Models (Pragmatic Middle)"]
        ID["Tiny Shared IDs & Events (customer_id, sku)"]
        S2["Sales Model (Leads & Discounts)"] --- ID
        B2["Billing Model (Invoices & Tax)"] --- ID
        W2["Shipping Model (Weight & Routes)"] --- ID
    end
```

The sweet spot is a **thin shared core**: standardize tiny shared identifiers (`customer_id`, `sku`, `currency_code`) and shared events at the borders, while letting each team evolve its own internal fields freely.

---

## Three Everyday Modeling Mistakes to Avoid

Even experienced teams stumble over the same three traps when modeling enterprise data:

1. **Modeling screens instead of business facts.** If you name tables after today's mobile UI tabs (`home_page_cards`), your database breaks every time designers refresh the app. Model timeless nouns (`Customer`, `Order`, `Shipment`) instead.
2. **Using floating-point math for money.** Storing `$19.99` as a `FLOAT` causes rounding bugs like `19.9899999` across millions of invoices. Always store money as exact integer cents (`BIGINT`) or fixed-precision `DECIMAL`.
3. **Treating one table as both cash register and archive.** Leaving ten years of cold orders inside the hot checkout table bloats indexes and slows every payment. Archive old rows to `OLAP` on a clear schedule.

| Decision question | Choose this | Avoid this |
|---|---|---|
| Fast customer checkout writes | `OLTP` row-store database | Running heavy BI scans on it |
| Multi-year executive trends | `OLAP` column-store database | Querying live production tables |
| Sharing data across 8 teams | Thin shared IDs + team-owned models | One giant committee-owned schema |

---

## Easy way to remember this

- **Zoom levels = C-L-P:** **C**hat on a whiteboard (Conceptual), **L**ist fields and rules (Logical), **P**ick tables and indexes (Physical).
- **Four data types = T-M-R-R:** **T**ransactions (receipts), **M**aster (nouns), **R**eference (codes), **R**eporting (summaries).
- **Workload split:** **Never let the monthly accountant stand in line at the cash register.** Separate `OLTP` from `OLAP`.
- **Sharing rule:** Share **IDs and contracts** at the borders, not giant internal schemas.

---

## Hands-On Labs

### Lab A — Simulating Cash Register (OLTP) vs. Accountant (OLAP) Contention

This simulation compares running heavy reporting scans directly on the live checkout database versus isolating them on a separate analytical database.

```python
# Lab A: Show why heavy OLAP reports break live OLTP checkout
from dataclasses import dataclass


@dataclass
class SimResult:
    mode: str
    completed_checkouts: int
    timed_out_checkouts: int
    max_checkout_ms: int


def simulate_database(isolate_olap: bool) -> SimResult:
    """Simulate 20 checkout requests arriving while 2 giant reports run."""
    checkout_base_ms = 20          # Fast cash-register write
    report_lock_penalty_ms = 450   # Heavy table-scan slowdown if shared
    timeout_limit_ms = 200         # Shoppers give up after 200 ms

    completed = 0
    timed_out = 0
    max_latency = 0

    # Reports run during checkout slots 5..14
    report_active_slots = set(range(5, 15))

    for slot in range(1, 21):
        # If OLAP shares the OLTP box, active reports block checkouts
        penalty = 0 if isolate_olap else (
            report_lock_penalty_ms if slot in report_active_slots else 0
        )
        latency = checkout_base_ms + penalty
        max_latency = max(max_latency, latency)

        if latency <= timeout_limit_ms:
            completed += 1
        else:
            timed_out += 1

    label = "Separated (OLTP + OLAP)" if isolate_olap else "Shared Single DB"
    return SimResult(label, completed, timed_out, max_latency)


if __name__ == "__main__":
    shared = simulate_database(isolate_olap=False)
    separated = simulate_database(isolate_olap=True)

    for r in (shared, separated):
        print(
            f"{r.mode:24s} | ok={r.completed_checkouts:2d} "
            f"| timeouts={r.timed_out_checkouts:2d} | max={r.max_checkout_ms:3d}ms"
        )

    # Shared DB loses half the checkouts during reporting; separated loses zero
    assert shared.timed_out_checkouts == 10
    assert shared.max_checkout_ms == 470
    assert separated.timed_out_checkouts == 0
    assert separated.completed_checkouts == 20
    print("Lab A: PASS")
```

**What just happened:** When the giant report shared the checkout database, latency jumped from 20 ms to 470 ms and 10 of 20 shoppers timed out. Moving analytics to a separate `OLAP` database kept every checkout at 20 ms with zero timeouts.

**Three quick practice ideas:**
1. Add a `read_replica_lag_ms` field to see the freshness trade-off of separated analytics.
2. Introduce a query timeout guardrail that kills any report running longer than 100 ms on `OLTP`.
3. Add a burst of 50 checkouts during a flash sale and measure revenue lost per timeout.

---

### Lab B — Checking Conceptual, Logical, and Physical Model Alignment

This validator checks that every business concept maps cleanly down to logical fields and physical database columns, and flags teams that leak private internal columns across domain borders.

```python
# Lab B: Verify C -> L -> P model alignment and team boundary discipline
CONCEPTUAL_ENTITIES = {"Customer", "Order", "Product"}

LOGICAL_MODEL = {
    "Customer": {"keys": ["customer_id"], "fields": ["customer_id", "email", "tier"]},
    "Order": {"keys": ["order_id"], "fields": ["order_id", "customer_id", "total_cents"]},
    "Product": {"keys": ["sku"], "fields": ["sku", "name", "price_cents"]},
}

PHYSICAL_TABLES = {
    "Customer": {"columns": {"customer_id": "UUID", "email": "VARCHAR", "tier": "VARCHAR"}, "indexes": ["customer_id"]},
    "Order": {"columns": {"order_id": "UUID", "customer_id": "UUID", "total_cents": "BIGINT"}, "indexes": ["order_id", "customer_id"]},
    "Product": {"columns": {"sku": "VARCHAR", "name": "VARCHAR", "price_cents": "BIGINT"}, "indexes": ["sku"]},
}

# Only thin shared IDs should cross team boundaries
ALLOWED_SHARED_KEYS = {"customer_id", "order_id", "sku"}


def audit_models(team_exports: dict[str, list[str]]) -> list[str]:
    issues: list[str] = []

    # 1. Every conceptual entity must exist in logical and physical layers
    for entity in sorted(CONCEPTUAL_ENTITIES):
        if entity not in LOGICAL_MODEL:
            issues.append(f"Missing logical model for {entity}")
            continue
        if entity not in PHYSICAL_TABLES:
            issues.append(f"Missing physical table for {entity}")
            continue

        # 2. Every logical field must exist physically, and every key must be indexed
        phys_cols = PHYSICAL_TABLES[entity]["columns"]
        phys_idx = set(PHYSICAL_TABLES[entity]["indexes"])
        for field in LOGICAL_MODEL[entity]["fields"]:
            if field not in phys_cols:
                issues.append(f"{entity}: logical field '{field}' missing in physical table")
        for key in LOGICAL_MODEL[entity]["keys"]:
            if key not in phys_idx:
                issues.append(f"{entity}: key '{key}' is not indexed physically")

    # 3. Teams should share thin IDs, not internal columns like private discount scores
    for team, exported_fields in sorted(team_exports.items()):
        leaked = [f for f in exported_fields if f not in ALLOWED_SHARED_KEYS]
        if leaked:
            issues.append(f"Team '{team}' leaks internal fields: {leaked}")

    return issues


if __name__ == "__main__":
    clean_exports = {"Sales": ["customer_id"], "Billing": ["customer_id", "order_id"]}
    messy_exports = {"Sales": ["customer_id", "internal_lead_score"]}

    clean_issues = audit_models(clean_exports)
    messy_issues = audit_models(messy_exports)

    print("Clean model issues:", clean_issues)
    print("Messy export issues:", messy_issues)

    assert clean_issues == []
    assert len(messy_issues) == 1
    assert "internal_lead_score" in messy_issues[0]
    print("Lab B: PASS")
```

**What just happened:** The auditor confirmed all three conceptual entities mapped cleanly to logical fields and indexed physical columns, then caught the Sales team trying to leak an internal field (`internal_lead_score`) into another team's contract.

**Three quick practice ideas:**
1. Remove the `customer_id` index from `PHYSICAL_TABLES["Order"]` and verify the auditor flags slow joins.
2. Add a data-type rule forbidding `FLOAT` for money columns (`*_cents` must be `BIGINT` or `DECIMAL`).
3. Classify each entity as `Master`, `Transactional`, or `Reference` and enforce retention defaults per type.

---

## Plain-English Review & Interview Q&A

**Q1. Why should Data Architecture happen before Application Architecture?**  
Because applications are replaceable tools, while business data lives for decades. Agreeing on what a "customer" or "sale" means first prevents you from buying or building incompatible apps.

**Q2. How would you explain Conceptual, Logical, and Physical models to a CEO?**  
Conceptual is the napkin sketch of rooms, Logical is the floor plan with measurements, and Physical is the contractor's wiring and plumbing blueprint. Business leaders only need to sign off on the first one.

**Q3. Why can't we save money by running BI dashboards directly on our production checkout database?**  
Checkout (`OLTP`) needs fast, tiny millisecond writes. Dashboards (`OLAP`) scan millions of rows at once, locking memory and disk so real shoppers experience timeouts.

**Q4. What is the difference between Master data and Reference data?**  
Master data describes your unique business nouns (like Customer #4821, Priya Nair). Reference data is the shared code list used to categorize them (like Country `IN` or Currency `INR`).

**Q5. When does a single company-wide Canonical Data Model fail?**  
When the business grows beyond a few teams. Coordinating every column change across ten departments turns the model into a permanent bottleneck; team-owned models linked by thin shared IDs scale much better.

---

## 30-second chapter cheat sheet

- **Business → Data → Apps:** Define core business facts before picking software.
- **Three zoom levels:** Conceptual (whiteboard), Logical (fields & rules), Physical (tables & indexes).
- **Four data buckets:** Transactional (receipts), Master (nouns), Reference (codes), Reporting (summaries).
- **Separate workloads:** Keep the `OLTP` cash register isolated from the `OLAP` monthly accountant.
- **Pragmatic sharing:** Standardize small shared IDs and contracts at team borders; let teams own internal models.

---

**Next chapter — Master Data Management and One Source of Truth.**  
Now that you know how to model data cleanly and separate live work from reporting, let's solve the #1 enterprise headache: why Sales, Billing, and Shipping each have a different record for the exact same customer—and how to build one trusted truth.

---

## References

1. DAMA International, *DAMA-DMBOK: Data Management Body of Knowledge* (2nd ed., Technics Publications, 2017).
2. Martin Kleppmann, *Designing Data-Intensive Applications* (O'Reilly Media, 2017), Chapters 2–3.
3. Joe Reis and Matt Housley, *Fundamentals of Data Engineering* (O'Reilly Media, 2022).
4. Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software* (Addison-Wesley, 2003).
5. Ralph Kimball and Margy Ross, *The Data Warehouse Toolkit* (3rd ed., Wiley, 2013).
