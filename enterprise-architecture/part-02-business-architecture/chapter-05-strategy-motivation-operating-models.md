# Chapter 5 — Business Strategy, Goals, and Operating Models

*Enterprise Architecture: From Zero to Expert · Part 2 — Pillar 1 (B): Business Architecture*  
**Bhawani Shanker**

> **Where we are:** Step 5 of 34 · Pillar 1 of 4 (B in B-D-A-T: Business) · Previously: Core EA concepts, principles, and stakeholders (Ch 4) · Now: Turning business strategy and operating models into clear tech direction · Next: Business Capability Modeling (Ch 6)  
> **One-sentence big idea:** Before you pick a single server, cloud, or app, you must know what the business wants to win and how tightly its teams want to work together.

---

## Why Business Architecture always comes first

In Enterprise Architecture, we work across four core pillars known as **B-D-A-T**: **B**usiness, **D**ata, **A**pplication, and **T**echnology. Notice which letter stands in front. **Business** always comes first.

Why? Because technology is never the finish line. A fast, spotless cloud system that solves the wrong business problem is just an expensive hobby. Business Architecture translates what executives want into plain rules that data, app, and cloud teams can build toward.

Think of it like opening a restaurant group. Before you buy ovens, sign leases, or hire kitchen staff, you have to answer two basic questions. First, what kind of dining experience are we promising? Second, are we running five totally different restaurants (sushi, pizza, tacos) or one burger franchise where every store works the exact same way?

You would never order kitchen equipment before answering those questions. Enterprise Architecture works the same way.

---

## Turning vague CEO wishes into measurable goals

Executives often speak in big, inspiring headlines: *"Become the most customer-friendly bank"* or *"Grow online sales fast."* Those slogans rally people, but an architect cannot design a system from a slogan alone.

To bridge that gap, Enterprise Architects use a simple blueprint called the **Business Motivation Model (BMM)**. Ignore the stiff-sounding name. In plain English, **BMM** is just a four-box checklist that turns a big wish into clear marching orders.

Think of it like planning a road trip. You need a destination (**Ends**), a route and car (**Means**), a weather and traffic check (**Forces**), and safety limits like speed laws (**Rules**).

| BMM Box | Plain-English Meaning | Example at an Online Retailer |
|---|---|---|
| **Ends** | Where we want to arrive (Vision, Goals, and numbered Objectives) | Cut checkout drop-off from 35% to 18% within 12 months. |
| **Means** | How we plan to get there (Mission, Strategies, and Tactics) | Launch one-click mobile checkout and local payment wallets. |
| **Forces** | Outside or inside pressures pushing on us (competitors, laws, costs) | A rival just launched 2-hour delivery; card fees rose 15%. |
| **Rules** | Hard guardrails we will not cross (Policies and Business Rules) | Never store raw card numbers; every refund over $500 needs approval. |

Notice how much clearer that becomes. *"Grow online sales"* is fuzzy. *"Cut checkout drop-off from 35% to 18% using one-click mobile checkout without storing raw card numbers"* is crystal clear. Every architect and engineer now knows what success looks like.

```mermaid
flowchart LR
    W["Vague Wish: Grow Online Sales"] --> E["Ends: Cut Drop-Off 35% to 18%"]
    F["Forces: Rival Speed & High Card Fees"] --> E
    E --> M["Means: One-Click Checkout & Local Wallets"]
    R["Rules: Never Store Raw Card Data"] --> M
    M --> T["Tech Plan: Payment Gateway & Mobile API"]
```

---

## The 4 ways companies operate (Operating Models)

Once you know the goals, you need to know the company's **Operating Model**. In plain English, an **Operating Model** is the company's chosen rulebook for how much its different branches or business units share processes and share data.

MIT researchers Jeanne Ross, Peter Weill, and David Robertson studied hundreds of companies and found that almost every firm fits into one of **four Operating Models**. You only need to ask two simple yes-or-no questions:

1. **Process Standardization:** Do all branches do their work the exact same step-by-step way?
2. **Process Integration:** Do all branches share the same live data (like one shared customer profile)?

Think of these two questions like running a chain of coffee shops. Standardization asks: *"Does every shop brew coffee with the exact same recipe?"* Integration asks: *"If a customer buys a gift card in Boston, can they spend it in Seattle?"*

| Operating Model | Same Process? (Standardization) | Shared Live Data? (Integration) | Everyday Analogy | Real-World Examples |
|---|---|---|---|---|
| **Diversification** | Low | Low | Separate stores under one owner | Berkshire Hathaway, independent holding groups |
| **Coordination** | Low | High | Different shops sharing one loyalty card | Multi-product banks (checking, mortgage, cards) |
| **Replication** | High | Low | Same franchise playbook everywhere | McDonald's franchises, Marriott hotels |
| **Unification** | High | High | One single connected machine | Delta Air Lines, UPS, single-ERP global retailers |

```mermaid
flowchart TD
    Q1{"Share Live Data Across Units?"}
    Q1 -->|No| Q2{"Use Same Step-by-Step Process?"}
    Q1 -->|Yes| Q3{"Use Same Step-by-Step Process?"}
    Q2 -->|No| D["Diversification (Separate Stores · Shared IT Basics Only)"]
    Q2 -->|Yes| R["Replication (Same Franchise Playbook · Local Data)"]
    Q3 -->|No| C["Coordination (Shared Customer Data · Custom Local Processes)"]
    Q3 -->|Yes| U["Unification (One Global Process · One Shared Database)"]
```

### Why guessing the wrong Operating Model costs millions

Every Operating Model calls for a completely different technology foundation:

- **Diversification** needs almost no shared business apps—just common email, security, and financial roll-ups. If you force one giant ERP onto a Diversification company, business units will rebel and waste years customizing it.
- **Coordination** needs a shared customer database and clean APIs so units can cross-sell, while each unit keeps its own specialized apps.
- **Replication** needs one clean, copy-and-paste software template that every new branch or franchise can spin up in days, without needing a single giant real-time database across branches.
- **Unification** needs one central core platform (like one global ERP and one shared data layer) where every order, shipment, and invoice flows through the same track.

Pick the wrong Operating Model and your architecture will fight the company every single day.

### Mini-story: When a giant ERP backfired

Consider a retail group that bought four totally different brands: a luxury watch store, a pet-food chain, a budget clothing outlet, and a sporting-goods site. The brands shared zero customers and zero suppliers—a textbook **Diversification** company.

A new CIO announced a 3-year plan to move all four brands onto one single **Unification** ERP system. Within a year, costs tripled because watch repairs and pet-food subscriptions needed completely different rules. Once leadership stopped, kept each brand on its own simple apps, and shared only cybersecurity and finance roll-ups, every brand grew faster at half the IT cost.

---

## Linking company KPIs to tech budgets

In many companies, tech budgets go to whichever vice president speaks the loudest. Good Business Architecture stops that politics by tying every tech dollar to a **KPI** (Key Performance Indicator—just a plain scorecard number that proves whether a goal is moving).

Here is the simple chain every project proposal should pass before getting funded:

```mermaid
flowchart LR
    G["Company Goal (Grow Repeat Buyers)"] --> K["KPI (Repeat Order Rate +8%)"]
    K --> I["Business Initiative (Unified Loyalty Wallet)"]
    I --> B["Tech Budget ($400k API & Profile Work)"]
```

Ask three blunt questions about every proposed IT project:

1. Which **End** (company goal) does this project support?
2. Which **KPI** will move, and by how much, if we build it?
3. Does it match our **Operating Model**, or is it pulling us in the wrong direction?

| Company Goal (End) | Measurable KPI | Matching Tech Investment |
|---|---|---|
| Grow repeat buyers | Repeat order rate +8% | Unified customer profile and loyalty API |
| Cut checkout drop-off | Mobile conversion +12% | One-click checkout and local wallets |
| Reduce fraud losses | Chargeback rate below 0.3% | Real-time automated fraud scoring |
| Open franchises faster | Store launch time from 60 to 14 days | Copy-and-paste POS and cloud template |

If a project cannot answer those three questions in one paragraph, pause it. Your budget is better spent where the numbers prove real business impact.

### 3 common beginner mistakes to avoid

- **Treating "Unification" as the gold medal:** Many newcomers assume every mature company should unify everything. In reality, forcing Unification on independent brands slows everyone down.
- **Accepting vague slogans as requirements:** Never start designing from *"Become more digital."* Always push politely for an **End** with a real number and deadline.
- **Writing 80-page BMM binders:** Executives will never read a giant document. Keep your **Ends, Means, Forces, and Rules** on a single clean one-page table.

---

## Easy way to remember this

Use two short mnemonics whenever you sit in a strategy meeting:

- **E-M-F-R** for BMM: **E**nds (where to go), **M**eans (how to get there), **F**orces (headwinds), **R**ules (guardrails).
- **D-C-R-U** for the 4 Operating Models:
  - **D**iversification = **D**ifferent stores under one roof
  - **C**oordination = **C**ommon customer data, local freedom
  - **R**eplication = **R**epeat the exact franchise playbook
  - **U**nification = **U**nited single machine

---

## Hands-on Python labs

Both labs use only the Python 3 standard library. Run them in your terminal to test Operating Model fit and KPI-driven budget choices.

### Lab A — Operating Model Classifier & Tech-Fit Checker

This script scores a company's standardization and integration levels, picks its Operating Model, and warns when a proposed tech plan fights that model.

```python
# Lab A: Classify a company's Operating Model and check tech proposal fit

def classify_operating_model(standardization: str, integration: str) -> str:
    """Return one of Jeanne Ross's 4 Operating Models from 'low'/'high' answers."""
    table = {
        ("low", "low"): "Diversification",
        ("low", "high"): "Coordination",
        ("high", "low"): "Replication",
        ("high", "high"): "Unification",
    }
    return table[(standardization.lower(), integration.lower())]


def check_tech_fit(model: str, proposal: str) -> tuple[bool, str]:
    """Check whether a proposed architecture fits the company's Operating Model."""
    good_matches = {
        "Diversification": {"shared_email_security", "local_unit_apps"},
        "Coordination": {"shared_customer_hub", "cross_sell_apis"},
        "Replication": {"franchise_box_template", "standardized_pos"},
        "Unification": {"single_global_erp", "central_supply_chain"},
    }
    if proposal in good_matches[model]:
        return True, f"GOOD FIT: '{proposal}' supports {model}."
    return False, f"MISMATCH: '{proposal}' fights {model} and risks wasted spend."


def main() -> None:
    companies = [
        ("Apex Holding Group", "low", "low", "single_global_erp"),
        ("Metro Multi-Bank", "low", "high", "shared_customer_hub"),
        ("Sunny Burger Co", "high", "low", "franchise_box_template"),
        ("Swift Parcel Global", "high", "high", "single_global_erp"),
    ]

    results = {}
    for name, std, integ, proposal in companies:
        model = classify_operating_model(std, integ)
        fits, message = check_tech_fit(model, proposal)
        results[name] = (model, fits)
        print(f"{name:22s} -> {model:15s} | {message}")

    # Deterministic checks to verify every classification and warning
    assert results["Apex Holding Group"] == ("Diversification", False)
    assert results["Metro Multi-Bank"] == ("Coordination", True)
    assert results["Sunny Burger Co"] == ("Replication", True)
    assert results["Swift Parcel Global"] == ("Unification", True)
    print("Lab A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Even a "great" idea like a single global ERP is a mismatch for a Diversification company. Checking Operating Model fit early stops huge political and financial mistakes before code is written.

### Lab B — Strategy-to-Budget KPI Allocator

This script ranks candidate tech projects by **KPI impact per dollar spent**, automatically rejects projects with no linked company goal, and funds the highest-value items within a fixed budget.

```python
# Lab B: Tie tech budgets directly to measurable business KPIs

def allocate_budget(projects: list[dict], budget_k: int) -> tuple[list[str], list[str], int]:
    """Fund projects with clear KPI links in order of impact-per-dollar."""
    valid = []
    rejected = []

    for proj in projects:
        # Rule: never fund a project with no measurable KPI link
        if not proj["kpi"] or proj["kpi_points"] <= 0:
            rejected.append(proj["name"])
            continue
        score = proj["kpi_points"] / proj["cost_k"]
        valid.append((score, proj))

    # Highest KPI impact per $1k goes first (tie-break by name for determinism)
    valid.sort(key=lambda item: (-item[0], item[1]["name"]))

    funded = []
    spent_k = 0
    for score, proj in valid:
        if spent_k + proj["cost_k"] <= budget_k:
            funded.append(proj["name"])
            spent_k += proj["cost_k"]
            print(f"FUNDED   | {proj['name']:24s} | ${proj['cost_k']:3d}k | "
                  f"KPI: {proj['kpi']:20s} | Value/$1k: {score:.2f}")
        else:
            rejected.append(proj["name"])
            print(f"DEFERRED | {proj['name']:24s} | ${proj['cost_k']:3d}k | Over remaining budget")

    for name in rejected:
        if name not in [p["name"] for _, p in valid]:
            print(f"REJECTED | {name:24s} | No measurable business KPI link")

    return funded, rejected, spent_k


def main() -> None:
    proposals = [
        {"name": "One-Click Checkout", "cost_k": 200, "kpi": "Checkout Conversion", "kpi_points": 80},
        {"name": "CEO Pet Dashboard", "cost_k": 150, "kpi": "", "kpi_points": 0},
        {"name": "Unified Customer Hub", "cost_k": 300, "kpi": "Repeat Order Rate", "kpi_points": 90},
        {"name": "Automated Fraud Check", "cost_k": 100, "kpi": "Chargeback Loss", "kpi_points": 35},
        {"name": "Fancy Lobby Kiosk", "cost_k": 250, "kpi": "Store Footfall", "kpi_points": 25},
    ]

    funded, rejected, spent_k = allocate_budget(proposals, budget_k=600)
    print(f"Total spent: ${spent_k}k / $600k")

    assert funded == ["One-Click Checkout", "Automated Fraud Check", "Unified Customer Hub"]
    assert "CEO Pet Dashboard" in rejected
    assert "Fancy Lobby Kiosk" in rejected
    assert spent_k == 600
    print("Lab B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** When every project must show a real KPI and compete on impact per dollar, vanity projects drop out automatically and budgets flow to real business wins.

### Try it yourself (3 quick practice ideas)

1. In Lab A, add a company that is shifting from **Replication** to **Unification** and print the migration steps it needs (for example, adding a shared customer hub).
2. In Lab B, add an `operating_model_fit: bool` flag so any project that fails the Operating Model check is rejected even if its KPI score looks high.
3. Pick a company you know well (your employer, a local bank, or a coffee chain) and write down its 4 BMM boxes (Ends, Means, Forces, Rules) on one index card.

---

## Review and interview Q&As

**Q1: Why does Business Architecture come first in B-D-A-T?**  
Because technology only has value when it moves a business goal. Starting with Data, Apps, or Cloud before understanding strategy leads to expensive systems that solve the wrong problems.

**Q2: How would you explain the Business Motivation Model (BMM) to a non-technical manager?**  
It is a simple four-part checklist: **Ends** (what measurable result we want), **Means** (the actions we will take), **Forces** (market or legal pressures), and **Rules** (policies we cannot break).

**Q3: What is the difference between Replication and Unification?**  
In **Replication** (like a franchise), every location runs the same playbook, but each keeps its own local customer and order data. In **Unification** (like an airline or parcel carrier), every location runs the same playbook *and* shares one live central pool of data.

**Q4: Is Unification always the "most mature" or best Operating Model?**  
No! This is a classic trick question. None of the four models is "better" than the others. A holding company buying unrelated businesses should stay in **Diversification**—forcing Unification on it would destroy speed and waste money.

**Q5: How do you stop IT budgets from being hijacked by pet projects?**  
Require every proposal to name one company **End**, one measurable **KPI** it will move, and confirm fit with the chosen **Operating Model** before approving spend.

---

## 30-second chapter cheat sheet

- **Business comes first:** In **B-D-A-T**, Business Architecture sets the target so Data, Apps, and Tech don't build in the dark.
- **Turn wishes into specs with E-M-F-R:** Translate vague slogans into **Ends**, **Means**, **Forces**, and **Rules**.
- **Pick your Operating Model (D-C-R-U):** Match how much your units standardize processes and share live data (**Diversification, Coordination, Replication, Unification**).
- **No model is "best":** The right Operating Model is the one that fits how the company actually makes money.
- **Fund KPIs, not opinions:** Every tech dollar should connect cleanly to a measurable business number.

**Next chapter — Business Capability Modeling.** Now that you know *why* the company exists and *how* tightly its units work together, Chapter 6 shows you how to map **what** the company can actually do—using a clean, color-coded blueprint that outlives every reorg.

---

## Authoritative references

1. Jeanne W. Ross, Peter Weill, and David C. Robertson, *Enterprise Architecture as Strategy: Creating a Foundation for Business Execution* (Harvard Business Review Press, 2006).
2. Object Management Group (OMG), *Business Motivation Model (BMM) Specification, Version 1.3* (2015).
3. Business Architecture Guild, *A Guide to the Business Architecture Body of Knowledge (BIZBOK Guide)*.
4. The Open Group, *The TOGAF Standard — Business Architecture Series Guides*.
5. Robert S. Kaplan and David P. Norton, *The Strategy-Focused Organization* (Harvard Business School Press, 2001).
