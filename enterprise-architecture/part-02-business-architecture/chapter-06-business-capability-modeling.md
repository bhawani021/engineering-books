# Chapter 6 — Business Capability Modeling

*Enterprise Architecture: From Zero to Expert · Part 2 — Pillar 1 (B): Business Architecture*  
**Bhawani Shanker**

> **Where we are:** Step 6 of 34 · Pillar 1 of 4 (B in B-D-A-T: Business) · Previously: Business strategy, goals, and the 4 operating models (Ch 5) · Now: Mapping WHAT the business can do and where to invest first · Next: Value Streams, Processes, and Customer Journeys (Ch 7)  
> **One-sentence big idea:** A Business Capability Map lists *what* your company can do—not *who* does it or *which app* runs it—giving leaders a steady map that outlives every reorg.

---

## What is a Business Capability? (In one plain sentence)

A **Business Capability** is simply **WHAT** a company can do to run and grow—such as *Order Management*, *Customer Billing*, or *Payroll*.

Notice what it is **not**. It is not **WHO** does the work (the org chart) and it is not **HOW** the work gets done (the step-by-step process or software app).

Think of it like a car. A car has basic abilities: *Steer*, *Brake*, *Accelerate*, and *Store Energy*. Whether the car is a 1995 gasoline sedan or a 2025 electric SUV, those four abilities stay exactly the same. Only the parts under the hood change.

Companies work the same way. Vice presidents come and go. Departments split and merge every 18 months. Software gets replaced every few years. Yet *what* the company fundamentally needs to do stays steady for a decade.

| Lens | Question Answered | How Often It Changes | Retail Example |
|---|---|---|---|
| **Business Capability** | **WHAT** can we do? | Rarely (5–10+ years) | *Inventory Management* |
| **Org Chart** | **WHO** owns it today? | Often (every 1–2 years) | *VP of Supply Chain Ops* |
| **Process** | **HOW** do we do it step-by-step? | Regularly (quarterly/yearly) | *Scan barcode → update bin → reorder* |
| **Application** | **WHICH** tool helps us do it? | Periodically (every 3–7 years) | *SAP Warehouse / Shopify Stock* |

That stability is why Enterprise Architects love Business Capability Maps. When you anchor your plans to capabilities instead of org charts, your architecture stays useful even after the next leadership shuffle.

---

## Building a clean 3-level map (L0 → L1 → L2)

A good capability map fits on **one page** (or one wall poster) so a CEO and an engineer can point to the exact same box and mean the exact same thing. We build it in three simple zoom levels:

- **Level 0 (L0 — The 3 Big Buckets):** Groups the whole company into three broad zones: *Direction & Strategy* (steering the ship), *Core / Customer-Facing* (making and selling your product), and *Supporting* (HR, Finance, Legal, IT).
- **Level 1 (L1 — 10 to 20 Major Groups):** The big headline abilities inside each bucket, such as *Merchandising*, *Order Fulfillment*, or *Customer Care*.
- **Level 2 (L2 — 40 to 100 Building Blocks):** The practical working level where budgets and software live, such as *Pricing & Promotions*, *Warehouse Picking*, or *Returns & Refunds*.

```mermaid
flowchart TD
    L0["L0: Core Customer Operations"] --> L1A["L1: Sales & Ordering"]
    L0 --> L1B["L1: Fulfillment & Delivery"]
    L0 --> L1C["L1: Customer Care"]
    L1A --> L2A1["L2: Product Catalog"]
    L1A --> L2A2["L2: Pricing & Promotions"]
    L1A --> L2A3["L2: Checkout & Payment"]
    L1B --> L2B1["L2: Inventory Tracking"]
    L1B --> L2B2["L2: Warehouse Picking"]
    L1C --> L2C1["L2: Returns & Refunds"]
```

### Four simple rules that keep your map clean

1. **Use plain noun names:** Write *Invoice Management* or *Fraud Detection*, never verbs like *Send Invoices* (verbs belong to processes, which we cover in Chapter 7).
2. **Zero overlap, zero gaps:** Each ability appears **once and only once**. If *Customer Billing* shows up under Sales *and* under Finance, merge it into one single box.
3. **Keep org charts out:** Never name a box *EMEA Sales Team* or *Jane's Operations Group*. Teams move; capabilities stay.
4. **Stop at Level 2 (mostly):** Don't build a 900-box Level 4 monster that nobody reads. Only zoom into Level 3 for the two or three boxes you are actively redesigning this year.

---

## Coloring the map as a Heatmap

A black-and-white capability map is neat, but a **Capability Heatmap** is where executives lean forward in their chairs. In plain English, a **Heatmap** simply colors each L2 box **Red**, **Yellow**, or **Green** to show where to spend money first.

You score every box on just two simple 1-to-5 questions:

1. **Business Importance (1–5):** How much does this capability help us beat competitors or protect revenue?
2. **Current Health / Maturity (1–5):** How smoothly does it run today (1 = broken spreadsheets and constant errors; 5 = fast, automated, rock-solid)?

Then apply the traffic-light rule:

- **Red (Fix NOW):** High importance (4–5) + Low health (1–2). This is your #1 investment priority.
- **Yellow (Improve steadily):** Moderate gap—either high importance with average health (3), or medium importance with low health.
- **Green (Maintain, don't gold-plate):** Already healthy (4–5), or low importance where "good enough" is smart.

```mermaid
flowchart LR
    subgraph HEATMAP["L2 Capability Investment Heatmap"]
        A["Checkout & Payment (Imp: 5 · Health: 2 -> RED)"]
        B["Inventory Tracking (Imp: 5 · Health: 2 -> RED)"]
        C["Pricing & Promotions (Imp: 4 · Health: 3 -> YELLOW)"]
        D["Returns & Refunds (Imp: 3 · Health: 4 -> GREEN)"]
        E["Payroll Processing (Imp: 2 · Health: 4 -> GREEN)"]
    end
    style A fill:#ffcccc,stroke:#cc0000,color:#000000
    style B fill:#ffcccc,stroke:#cc0000,color:#000000
    style C fill:#fff3cd,stroke:#cc9900,color:#000000
    style D fill:#d4edda,stroke:#1e7e34,color:#000000
    style E fill:#d4edda,stroke:#1e7e34,color:#000000
```

Notice the quiet superpower of the Green boxes. If *Payroll Processing* is low-differentiation and already works fine, stop spending engineering talent customizing it! Buy standard SaaS and put your best builders on the **Red** boxes that actually win customers.

---

## Spotting duplicate software in 10 seconds

Once your L2 boxes are drawn, lay your current software apps on top of them. Almost every mid-size or large company gets an instant shock: **multiple expensive apps are doing the exact same capability.**

Maybe the US team bought one billing app, Europe bought another, and a newly acquired startup brought a third. Nobody noticed because each sat under a different VP's budget. On a capability map, all three apps land inside the exact same *Customer Billing* box.

```mermaid
flowchart TD
    CAP["L2 Capability: Customer Billing"]
    APP1["Legacy Billing Pro ($420k/yr)"] --> CAP
    APP2["EuroInvoice Suite ($310k/yr)"] --> CAP
    APP3["StartupPay Cloud ($180k/yr)"] --> CAP
    CAP --> SAVE["Action: Consolidate to 1 App -> Save ~$490k/yr"]
```

That single visual turns a messy political turf war into a calm, obvious business fact. Leaders can immediately see what to keep, what to retire, and how much money consolidation frees up for the Red boxes.

---

## Building your first Capability Map in one afternoon

You do not need six months of consulting workshops to build a useful map. Follow four simple steps to get a strong version 1 in a single afternoon:

1. **Start with a standard template:** Borrow a free starter list for your industry (retail, banking, healthcare, SaaS) so you never stare at a blank page.
2. **Sit with 3 business leaders for 90 minutes:** Rename boxes into your company's plain everyday words and cross out anything you don't actually do.
3. **Run the N-O-S check:** Fix any verb names, remove department names, and merge overlapping boxes until every ability appears once.
4. **Pick your top 5 Red boxes:** Ask leaders, *"If we could only fix five boxes this year to beat competitors, which five would they be?"* Color those Red and stop debating the minor boxes.

### 3 common beginner mistakes to avoid

- **Copying the org chart:** If your boxes say *Marketing Dept* and *IT Dept*, you drew an org chart, not a capability map.
- **Coloring half the map Red:** When everything is Red, nothing is a priority. Limit **Red** to the top 10%–15% of boxes that truly move company KPIs.
- **Going too deep too soon:** Stop at Level 2 across the enterprise. Nobody makes better budget decisions by staring at 600 tiny Level 4 boxes.

---

## Easy way to remember this

Remember **N-O-S** when naming capabilities, and the **Traffic-Light Rule** when funding them:

- **N**oun names (*Order Tracking*, not *Track Orders*)
- **O**rg-chart free (never name a box after a department or VP)
- **S**table for years (*what* we do outlives *who* does it and *which* app runs it)
- **Traffic-Light Rule:** **Red = Crucial + Weak** (spend here first). **Green = Healthy or Commodity** (keep cheap and simple).

---

## Hands-on Python labs

Both labs run with standard Python 3 only—no extra packages needed.

### Lab A — Capability Map Validator & Heatmap Generator

This script checks a list of L2 capabilities for bad verb-style names or duplicates, assigns **RED / YELLOW / GREEN** heatmap colors, and ranks where to spend budget first.

```python
# Lab A: Validate capability names and build a Red/Yellow/Green heatmap

VERB_STARTERS = ("run", "manage", "process", "send", "track", "build", "create")


def validate_capabilities(caps: list[dict]) -> list[str]:
    """Catch duplicate names and verb-style process names."""
    issues = []
    seen = set()
    for cap in caps:
        name = cap["name"].strip()
        key = name.lower()
        if key in seen:
            issues.append(f"Duplicate capability: '{name}'")
        seen.add(key)

        first_word = key.split()[0]
        if first_word in VERB_STARTERS:
            issues.append(f"Use a noun name instead of verb: '{name}'")
    return issues


def heatmap_color(importance: int, health: int) -> str:
    """Apply the Traffic-Light Rule (1=low, 5=high)."""
    if importance >= 4 and health <= 2:
        return "RED"
    if (importance >= 4 and health == 3) or (importance == 3 and health <= 2):
        return "YELLOW"
    return "GREEN"


def main() -> None:
    # Step 1: Verify the validator catches bad names and duplicates
    bad_sample = [
        {"name": "Process Refunds", "importance": 3, "health": 2},
        {"name": "Customer Billing", "importance": 5, "health": 2},
        {"name": "Customer Billing", "importance": 5, "health": 2},
    ]
    found_issues = validate_capabilities(bad_sample)
    assert len(found_issues) == 2

    # Step 2: Score a clean retail capability map
    capabilities = [
        {"name": "Checkout & Payment", "importance": 5, "health": 2},
        {"name": "Inventory Tracking", "importance": 5, "health": 1},
        {"name": "Pricing & Promotions", "importance": 4, "health": 3},
        {"name": "Returns & Refunds", "importance": 3, "health": 4},
        {"name": "Payroll Processing", "importance": 2, "health": 4},
    ]
    assert validate_capabilities(capabilities) == []

    ranked = []
    for cap in capabilities:
        color = heatmap_color(cap["importance"], cap["health"])
        # Higher priority score = higher importance and bigger gap from 5
        priority = cap["importance"] * (5 - cap["health"])
        ranked.append((priority, color, cap["name"]))

    ranked.sort(key=lambda item: (-item[0], item[2]))
    for priority, color, name in ranked:
        print(f"{color:6s} | Priority {priority:2d} | {name}")

    assert ranked[0] == (20, "RED", "Inventory Tracking")
    assert ranked[1] == (15, "RED", "Checkout & Payment")
    assert ranked[2][1] == "YELLOW"
    assert ranked[-1][1] == "GREEN"
    print("Lab A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** A few lines of simple logic keep capability maps clean (no verb names, no duplicates) and turn subjective debates into a ranked, color-coded investment list.

### Lab B — Duplicate Software Detector

This script maps enterprise applications onto L2 capabilities, spots every capability with overlapping software, and estimates how much money the company saves by keeping only the most cost-effective app.

```python
# Lab B: Expose duplicate software mapped to the same Business Capability

from collections import defaultdict


def find_overlaps(app_links: list[dict]) -> tuple[dict[str, list[dict]], int]:
    """Group apps by capability and estimate savings from consolidating duplicates."""
    by_capability = defaultdict(list)
    for app in app_links:
        by_capability[app["capability"]].append(app)

    overlaps = {}
    total_savings_k = 0

    for cap, apps in sorted(by_capability.items()):
        if len(apps) > 1:
            overlaps[cap] = apps
            # Keep the lowest-cost app as the simple baseline target
            costs = sorted(a["annual_cost_k"] for a in apps)
            savings_k = sum(costs[1:])
            total_savings_k += savings_k
            names = ", ".join(a["app"] for a in apps)
            print(f"OVERLAP | {cap:22s} | {len(apps)} apps ({names}) | Est. save: ${savings_k}k/yr")
        else:
            print(f"CLEAN   | {cap:22s} | 1 app ({apps[0]['app']})")

    return overlaps, total_savings_k


def main() -> None:
    portfolio = [
        {"app": "Legacy Billing Pro", "capability": "Customer Billing", "annual_cost_k": 420},
        {"app": "EuroInvoice Suite", "capability": "Customer Billing", "annual_cost_k": 310},
        {"app": "StartupPay Cloud", "capability": "Customer Billing", "annual_cost_k": 180},
        {"app": "Global CRM Hub", "capability": "Customer Care", "annual_cost_k": 250},
        {"app": "Regional Helpdesk", "capability": "Customer Care", "annual_cost_k": 120},
        {"app": "Workday HR", "capability": "Payroll Processing", "annual_cost_k": 190},
    ]

    overlaps, total_savings_k = find_overlaps(portfolio)
    print(f"Total potential annual license savings: ${total_savings_k}k/yr")

    assert set(overlaps.keys()) == {"Customer Billing", "Customer Care"}
    # Billing saves 420 + 310 = 730; Customer Care saves 250 -> total 980
    assert total_savings_k == 980
    print("Lab B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Mapping apps to capabilities exposes hidden redundancy fast—showing CFOs and CIOs exact dollar savings they can reinvest in Red capabilities.

### Try it yourself (3 quick practice ideas)

1. In Lab A, add a check that rejects org-chart words like `"Department"`, `"Team"`, or `"VP"` inside capability names.
2. In Lab B, add a `health_score` to each app so consolidation keeps the *healthiest* app instead of just the cheapest one.
3. Sketch an L0 → L1 → L2 capability map (10 boxes total) for a neighborhood coffee shop or hospital clinic, then color two boxes Red.

---

## Review and interview Q&As

**Q1: How is a Business Capability different from a department on an org chart?**  
A capability describes **what** the company can do (*Customer Billing*) and stays stable for years. A department describes **who** reports to whom today (*North America Billing Ops*) and changes with every reorg.

**Q2: Why shouldn't capability names start with action verbs like "Process" or "Manage"?**  
Verbs describe *how* work is performed step-by-step—that belongs in a Business Process. Capabilities are building blocks of ability, so crisp noun names (*Order Fulfillment*, *Fraud Detection*) keep the map clean and non-overlapping.

**Q3: How deep should a Business Capability Map go?**  
Stop at **Level 2** for the whole enterprise (usually 40–100 boxes total). Only expand to Level 3 for the handful of Red boxes where a team is actively designing a new solution.

**Q4: What does a Red box on a Capability Heatmap actually mean?**  
It does **not** just mean "bad software." It means **High Business Importance + Low Current Health**. A broken low-importance box is annoying, not Red—you put big money on Red boxes first.

**Q5: How do capability maps help reduce IT costs?**  
When you map every application onto the capability it supports, duplicate tools pop out immediately—like three regions paying for three different billing apps that all do the same job.

---

## 30-second chapter cheat sheet

- **WHAT, not WHO or HOW:** A Business Capability is what the business can do; it outlives reorgs, processes, and apps.
- **Keep it 3 levels deep:** Organize the whole company cleanly into **L0** (3 buckets) → **L1** (groups) → **L2** (working blocks).
- **Follow N-O-S:** Use **N**oun names, stay **O**rg-chart free, and keep boxes **S**table with zero overlap.
- **Color it into a Heatmap:** **Red** (crucial & weak) gets budget first; **Green** stays lean and standard.
- **Expose duplicate apps:** Laying software on top of capabilities instantly reveals overlapping tools you can retire.

**Next chapter — Value Streams, Processes, and Customer Journeys.** A capability map shows all the ingredients neatly lined up on the shelf. In Chapter 7, we turn on the stove and watch how those capabilities link together end-to-end to deliver real value to customers.

---

## Authoritative references

1. Business Architecture Guild, *A Guide to the Business Architecture Body of Knowledge (BIZBOK Guide) — Section 2.2: Capability Mapping*.
2. The Open Group, *The TOGAF Series Guide: Business Capabilities, Version 2* (2022).
3. William M. Ulrich and Neal McWhorter, *Business Architecture: The Art and Practice of Business Transformation* (Meghan-Kiffer Press, 2010).
4. The Open Group, *ArchiMate 3.2 Specification — Strategy Layer (Capability Element)*.
5. Gartner, *How to Build a Business Capability Model That Drives Strategic Investment* (Research Note).
