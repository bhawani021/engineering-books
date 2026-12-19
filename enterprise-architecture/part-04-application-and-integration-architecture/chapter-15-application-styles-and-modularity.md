# Chapter 15 — Choosing Application Styles: Monoliths to Microservices

*Enterprise Architecture: From Zero to Expert · Part 4 — Pillar 3 (A): Application and Integration Architecture*  
**Bhawani Shanker**

> **Where we are:** Step 15 of 34 · Pillar 3 of 4 (A in B-D-A-T: Application) · Previously: Splitting the Business into Clean Domains · Now: Choosing Application Styles: Monoliths to Microservices · Next: Connecting Applications Cleanly (Enterprise Integration)  
> **One-sentence big idea:** Clean walls inside one deployable app (a Modular Monolith) beat premature Microservices almost every time—only split into separate networked services when team size, scale, or release speed truly demands it.

---

## The biggest architecture trap in modern software

You have cleanly split your business into Bounded Contexts (Chapter 14). Now someone in the meeting room raises a hand and says: *"Awesome! Let's make every single context its own Microservice!"*

Slow down. That reflex has burned more engineering budgets than almost any other decision in the last decade. **A Bounded Context is a logical boundary, not an automatic ticket to spin up 40 separate servers.**

Think of it like running a restaurant. When you have 6 cooks serving 80 tables a night, putting the salad station, grill, and pastry station in **one well-organized kitchen** (a Modular Monolith) is fast, cheap, and easy to coordinate. Opening 12 separate tiny food trucks across town connected by delivery bikes (Microservices) before you even have the staff to run them will make every burger arrive cold and late.

---

## The 5 main ways to structure software

In plain English, almost every application in an enterprise falls into one of five architectural styles:

| Style | Plain-English description | Best when... | Main watch-out |
|---|---|---|---|
| **1. Big-Ball-of-Mud Monolith** | One app where every file grabs any table or function directly—zero internal walls | Almost never on purpose (usually happens by accident over years) | Changing one line breaks three unrelated features |
| **2. Modular Monolith** | One deployable app, **strict internal walls** between domain modules (each talks only through public interfaces) | Most startups, new products, and teams under ~40–60 engineers | Needs discipline (and CI checks) so modules don't sneak across walls |
| **3. Microservices** | Independent apps, each with its **own database, codebase, and deploy pipeline** | Large orgs (multiple teams colliding), wildly different scale needs, strict isolation | Network latency, distributed tracing, deployment & on-call overhead |
| **4. Serverless / Event Functions** | Tiny cloud functions that wake up on an event (e.g., "resize uploaded photo") and sleep at zero cost | Bursty, spiky, glue-like background tasks (webhooks, PDFs, alerts) | Cold starts, vendor quirks, hard to trace if you chain 20 functions |
| **5. Off-the-Shelf ERP / SaaS** | Rented or bought vendor software configured with settings, not custom code | Generic subdomains (payroll, accounting, HR, CRM, helpdesk) | Heavy custom coding traps you on old versions forever |

```mermaid
flowchart LR
    subgraph MM["Modular Monolith (One Deployable App)"]
        direction TB
        M1["Orders Module"]
        M2["Inventory Module"]
        M3["Shipping Module"]
        M1 -->|"In-memory interface"| M2
        M1 -->|"In-memory interface"| M3
        DB1[("Single DB\n(Separate Schemas)")]
    end

    subgraph MS["Microservices (Independent Deployables)"]
        direction TB
        S1["Orders Service"] --> D1[("Orders DB")]
        S2["Inventory Service"] --> D2[("Inventory DB")]
        S3["Shipping Service"] --> D3[("Shipping DB")]
        S1 -->|"Network API / Event"| S2
        S1 -->|"Network API / Event"| S3
    end

    MM -.->|"Extract ONLY when a module\nhits real scale or team limits"| MS
```

Notice the superpower of the **Modular Monolith**: because you already drew clean internal walls around `Orders`, `Inventory`, and `Shipping`, you get blazing-fast local debugging, simple deployments, and one easy database backup today—*and* if `Inventory` ever grows 20× bigger next year, you can lift it out into its own Microservice cleanly because its boundaries are already sharp!

---

## Warning: Beware the Distributed Monolith!

The single worst architecture in the enterprise world is not a monolith. It is a **Distributed Monolith**.

In plain English, a **Distributed Monolith** is a system split across many separate servers (paying all the complexity cost of Microservices) that are still secretly tangled together so they cannot deploy or run independently (keeping all the pain of a bad monolith).

```mermaid
flowchart LR
    A["Order Service"] -->|"Sync call (must stay up)"| B["Pricing Service"]
    B -->|"Sync call (must stay up)"| C["Promo Service"]
    C -->|"Sync call (must stay up)"| A
    A --> SDB[("Shared Giant Database\n(All 3 read/write same tables!)")]
    B --> SDB
    C --> SDB
```

**Five red flags that you accidentally built a Distributed Monolith:**
1. **Lockstep releases:** To deploy `Order Service v2.4`, you must simultaneously deploy `Pricing` and `Promo` at midnight.
2. **Shared database tables:** Three different "microservices" directly read and write the exact same SQL tables.
3. **Chatty call chains:** One user click triggers 9 synchronous hops (`A -> B -> C -> D...`), so if any single service hiccups, the whole request dies.
4. **Circular dependencies:** `Order` calls `Promo`, and `Promo` calls `Order` right back.
5. **One small feature touches 6 repos:** Adding one coupon field requires pull requests across six repositories owned by four teams.

If you spot three or more of these signs, pause! Either fix the data ownership and cut the sync chains, or merge the overly-tiny services back together into a clean Modular Monolith.

---

## A simple checklist for choosing the right style

Do not choose an application style based on conference hype. Walk through these five everyday questions:

```mermaid
flowchart TD
    Q1{"Is this a Generic commodity\nlike Payroll or Helpdesk?"}
    Q1 -->|"Yes"| A1["Use Off-the-Shelf SaaS / ERP"]
    Q1 -->|"No"| Q2{"Is it a short, spiky event task\n(e.g., resize image, send PDF)?"}
    Q2 -->|"Yes"| A2["Use Serverless / Event Functions"]
    Q2 -->|"No"| Q3{"Do you have 4+ independent teams\nor 10x different scaling needs?"}
    Q3 -->|"No"| A3["Start with a Modular Monolith\n(Clean internal walls, one deploy)"]
    Q3 -->|"Yes"| Q4{"Do you already have strong CI/CD,\nobservability, and clear DB ownership?"}
    Q4 -->|"Yes"| A4["Extract targeted Microservices\n(Only where needed!)"]
    Q4 -->|"No"| A5["Build platform readiness first;\nkeep Modular Monolith until ready"]
```

Notice that **hybrid portfolios are totally normal**. BrightCart Retail might run a SaaS tool for Payroll, a **Modular Monolith** for core Back-Office Operations, two high-scale **Microservices** for Storefront Search and Checkout, and **Serverless Functions** for receipt PDF generation. You pick the right style *per domain*, not one style for the whole company.

### Real-world graduation path: how BrightCart grows safely

Most successful tech companies do not jump straight to 100 Microservices on Day 1. They evolve in three calm stages:

1. **Year 1 (Launch):** Build one clean **Modular Monolith** (`Orders`, `Inventory`, `Shipping`, `Loyalty`) with strict internal folders and separate database schemas. Ship features every day with a 12-person team.
2. **Year 2 (Peak Traffic):** Black Friday hits, and `Storefront Search` needs 30× more servers than `Loyalty`. Because `Search` already lives behind a clean internal interface, the team extracts *just* `Search` into its own Microservice in three weeks.
3. **Year 3 (Team Growth):** As engineering grows past 80 people, `Checkout` and `Fulfillment` graduate into their own services—while low-traffic back-office tools stay happily inside the Modular Monolith forever!

That is evolutionary architecture in action: **earn your complexity only when growth pays for it.**

---

## Hands-on Labs (Python 3, stdlib only)

### Lab A — Modular Monolith Boundary Enforcer (Fitness Check)

One reason Modular Monoliths decay into a Big Ball of Mud is when a tired engineer imports a private internal module directly instead of using its public API. This 45-line CI check catches boundary violations automatically before bad code ever merges.

```python
# lab_15a_module_boundary_check.py — Catch illegal cross-module imports in CI
from dataclasses import dataclass


@dataclass(frozen=True)
class ImportEdge:
    source_file: str   # e.g., "orders/checkout.py"
    target_path: str   # e.g., "inventory/internal/stock_repo.py"


def find_boundary_violations(edges: list[ImportEdge]) -> list[str]:
    """Allow imports within the same module, or another module's public api/ only."""
    violations = []
    for edge in edges:
        src_module = edge.source_file.split("/")[0]
        target_parts = edge.target_path.split("/")
        dst_module = target_parts[0]

        # Same module can access its own internal files freely
        if src_module == dst_module:
            continue

        # Cross-module imports MUST go through "<module>/api/..."
        is_public_api = len(target_parts) >= 2 and target_parts[1] == "api"
        if not is_public_api:
            violations.append(
                f"ILLEGAL: {edge.source_file} -> {edge.target_path} "
                f"(must import from '{dst_module}/api/')"
            )
    return violations


if __name__ == "__main__":
    sample_imports = [
        ImportEdge("orders/checkout.py", "orders/internal/cart_math.py"),      # OK: same module
        ImportEdge("orders/checkout.py", "inventory/api/stock_service.py"),    # OK: public API
        ImportEdge("orders/checkout.py", "inventory/internal/stock_repo.py"),  # BAD: bypassed fence!
        ImportEdge("shipping/labels.py", "orders/internal/db_tables.py"),      # BAD: bypassed fence!
    ]

    issues = find_boundary_violations(sample_imports)
    print(f"Checked {len(sample_imports)} imports; found {len(issues)} violations:")
    for msg in issues:
        print(" ", msg)

    assert len(issues) == 2
    assert "inventory/internal/stock_repo.py" in issues[0]
    assert "orders/internal/db_tables.py" in issues[1]
    print("PASS")
```

**What this lab proves:** A Modular Monolith only stays modular if walls are enforced automatically. A tiny CI rule like this keeps your internal boundaries crisp for years without needing separate microservices.

### Lab B — Distributed Monolith Detector & Style Recommender

Run this diagnostic against a map of services to detect Distributed Monolith red flags (shared databases, lockstep deploys, and circular call loops) and verify an architectural style recommendation.

```python
# lab_15b_style_and_smell_detector.py — Detect Distributed Monoliths & pick app style
from dataclasses import dataclass


@dataclass(frozen=True)
class ServiceNode:
    name: str
    database: str
    sync_calls: tuple[str, ...]
    deploys_in_lockstep_with: tuple[str, ...]


def detect_distributed_monolith_smells(services: list[ServiceNode]) -> dict:
    db_owners: dict[str, list[str]] = {}
    graph: dict[str, tuple[str, ...]] = {}
    lockstep_pairs: list[tuple[str, str]] = []

    for svc in services:
        db_owners.setdefault(svc.database, []).append(svc.name)
        graph[svc.name] = svc.sync_calls
        for partner in svc.deploys_in_lockstep_with:
            pair = tuple(sorted((svc.name, partner)))
            if pair not in lockstep_pairs:
                lockstep_pairs.append(pair)

    shared_dbs = {db: owners for db, owners in db_owners.items() if len(owners) > 1}

    # Detect simple 2-step or multi-step cycles in synchronous calls
    cycles: list[str] = []
    for start in graph:
        stack = [(start, [start])]
        while stack:
            node, path = stack.pop()
            for nxt in graph.get(node, ()):
                if nxt == start and len(path) > 1:
                    cycles.append(" -> ".join(path + [start]))
                elif nxt not in path:
                    stack.append((nxt, path + [nxt]))

    risk_score = len(shared_dbs) + len(lockstep_pairs) + (1 if cycles else 0)
    return {
        "shared_dbs": shared_dbs,
        "lockstep_pairs": lockstep_pairs,
        "has_sync_cycle": bool(cycles),
        "is_distributed_monolith": risk_score >= 2,
    }


def recommend_style(is_commodity: bool, is_spiky_task: bool, team_count: int, platform_ready: bool) -> str:
    if is_commodity:
        return "OFF_THE_SHELF_SAAS"
    if is_spiky_task:
        return "SERVERLESS_FUNCTIONS"
    if team_count >= 4 and platform_ready:
        return "TARGETED_MICROSERVICES"
    return "MODULAR_MONOLITH"


if __name__ == "__main__":
    tangled_fleet = [
        ServiceNode("orders", "shared_core_db", ("pricing",), ("pricing",)),
        ServiceNode("pricing", "shared_core_db", ("promo",), ("orders",)),
        ServiceNode("promo", "promo_db", ("orders",), ()),
    ]

    smells = detect_distributed_monolith_smells(tangled_fleet)
    print("Smell report:", smells)
    assert smells["shared_dbs"] == {"shared_core_db": ["orders", "pricing"]}
    assert smells["lockstep_pairs"] == [("orders", "pricing")]
    assert smells["has_sync_cycle"] is True
    assert smells["is_distributed_monolith"] is True

    assert recommend_style(True, False, 5, True) == "OFF_THE_SHELF_SAAS"
    assert recommend_style(False, True, 2, True) == "SERVERLESS_FUNCTIONS"
    assert recommend_style(False, False, 2, True) == "MODULAR_MONOLITH"
    assert recommend_style(False, False, 6, False) == "MODULAR_MONOLITH"
    assert recommend_style(False, False, 6, True) == "TARGETED_MICROSERVICES"
    print("Style recommendations verified!")
    print("PASS")
```

**What this lab proves:** You can measure modularity objectively instead of arguing by opinion—shared databases, lockstep releases, and circular call loops are hard proof of a Distributed Monolith.

**Three quick practice ideas:**
1. Extend Lab A to allow a `shared_kernel/` folder (for tiny value objects like `Money`) while still blocking direct access to other modules' `internal/` files.
2. Add a `max_sync_chain_depth` check to Lab B that flags any call path longer than 3 synchronous hops.
3. Map out one system you know well and test whether it passes all 5 Distributed Monolith checks.

---

## Easy way to remember this

Remember the **"Kitchen Rule"**:
- **Start in one tidy kitchen (Modular Monolith)** with strict stations and automated boundary checks.
- **Rent the bakery (SaaS)** for standard bread everyone eats (payroll, email, CRM).
- **Use a pop-up toaster (Serverless)** for short, spiky event jobs.
- **Open separate restaurants (Microservices)** *only* when the kitchen is truly overcrowded—and never split into tiny food trucks that still share one fridge (**Distributed Monolith**)!

---

## Review and interview Q&A

**1. What is the difference between a Big-Ball-of-Mud Monolith and a Modular Monolith?**  
Both deploy as a single executable, but a Big Ball of Mud has tangled code where everything touches everything. A Modular Monolith enforces clean internal domain walls (separate modules, public interfaces, separate database schemas) so teams work safely without network overhead.

**2. Why is starting a brand-new product with 15 Microservices usually a mistake?**  
Early on, you do not even know the exact domain boundaries yet. Moving code across folders in a Modular Monolith takes ten minutes; refactoring APIs and databases across 15 networked services takes months—plus you pay heavy DevOps and debugging costs from day one.

**3. What defines a Distributed Monolith?**  
Services deployed separately over a network that still cannot change, test, or scale independently—usually because they share database tables, call each other in long synchronous chains, or require coordinated lockstep deployments.

**4. When do Microservices genuinely pay off?**  
When multiple independent teams collide in the same codebase, when one domain needs dramatically different scaling or uptime (like Checkout during Black Friday vs. Back-Office Reports), or when strict regulatory isolation is required.

**5. Where do Serverless / Event Functions fit best in an enterprise?**  
For bursty, short-lived, event-triggered work like generating PDFs, resizing images, forwarding webhooks, or running nightly cleanup jobs—where paying for an idle 24/7 server makes no sense.

---

## 30-second chapter cheat sheet

- **Pick from 5 clear styles:** Big Ball of Mud (avoid), **Modular Monolith** (best default start), **Microservices** (use selectively at real scale), **Serverless** (bursty event tasks), and **SaaS/ERP** (commodity work).
- **Modular Monolith first** gives you clean boundaries *and* fast shipping; extract a Microservice only when a specific module outgrows the monolith.
- **Avoid the Distributed Monolith**—never share databases across services, never deploy services in lockstep, and avoid deep circular sync call chains.
- **Mix styles across the enterprise:** Every domain gets the simplest style that fits its team size, scale, and uniqueness.

**Next chapter — Connecting Applications Cleanly (Enterprise Integration).**

---

## References

1. Sam Newman, *Building Microservices* (2nd ed.) and *Monolith to Microservices*, O'Reilly Media.
2. Neal Ford, Mark Richards, Pramod Sadalage, and Zhamak Dehghani, *Software Architecture: The Hard Parts*, O'Reilly Media.
3. Martin Fowler, *MonolithFirst* bliki article, martinfowler.com.
4. Simon Brown, *Modular Monoliths* talks and essays (codingthearchitecture.com).
5. Gregor Hohpe, *Cloud Strategy* and *The Software Architect Elevator*, O'Reilly Media.
