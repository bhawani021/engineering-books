# Chapter 27 — Fixing Legacy Systems and Technical Debt

*Enterprise Architecture: From Zero to Expert · Part 7 — Running Enterprise Architecture in the Real World*  
**Bhawani Shanker**

> **Where we are:** Step 27 of 34 · Part 7 (Running EA in the Real World) · Previously: Money, TCO, and Cloud FinOps (Ch 26) · Now: Fixing Legacy Systems and Technical Debt · Next: Enterprise AI Architecture and Executive Leadership (Ch 28)  
> **One-sentence big idea:** Never blow up a working legacy system in one risky "big bang" — track **Technical Debt** like a credit card balance, pick the right **7 R** strategy for each app, replace old pieces slice by slice with the **Strangler Fig Pattern**, and **actually turn the old system off**.

---

## Technical Debt: The Credit Card Analogy

Ward Cunningham invented the phrase **Technical Debt** to help business leaders understand software shortcuts. Think of it like swiping a **credit card**.

Sometimes using a credit card is completely smart! If you need to ship a major feature two weeks early to win a giant customer, taking a deliberate shortcut gets you cash today. That shortcut is the **principal** you borrowed.

The catch is **interest**. Every single month you leave that shortcut unfixed, your team pays hidden "interest" in slower feature delivery, fragile tests, manual workarounds, and midnight outages. If you keep swiping the card and never pay down the balance, eventually 80% of your engineering payroll goes just to paying interest — and new features grind to a halt.

### Keep a Simple Technical Debt Ledger

Engineers often complain *"Our code is messy!"* and executives ignore them because "messy" has no dollar sign attached.

Great Enterprise Architects translate debt into a **Technical Debt Ledger** — a simple table that shows every major debt item, its **monthly interest cost** (lost developer hours or outage costs), the **payoff cost** to fix it, and how many months until the fix pays for itself. Suddenly, paying down high-interest debt looks like a smart business investment instead of "engineers wanting shiny new toys."

| Debt item | Monthly "interest" (drag + bugs) | One-time fix cost | Payback time | Action |
|---|---|---|---|---|
| Unindexed billing table | \$12,000/mo in timeouts & support | \$18,000 | **1.5 months** | Pay off immediately! |
| Manual Friday deploy scripts | \$18,000/mo in engineer babysitting | \$54,000 | **3.0 months** | Schedule next sprint |
| Hard-coded ERP sync retries | \$15,000/mo in broken orders | \$60,000 | **4.0 months** | Fund this quarter |
| Cosmetic UI library upgrade | \$2,000/mo minor inconvenience | \$80,000 | **40.0 months** | Wait — low priority |

A simple rule of thumb many top engineering teams follow: dedicate **15–20% of every sprint** to paying down the highest-interest items at the top of your Debt Ledger so the balance never snowballs out of control.

---

## The 7 Rs of Moving Old Apps (Made Super Easy)

When a company owns 200 aging applications, you do **not** rewrite all 200 from scratch. That would take 20 years and bankrupt the company! Instead, architects sort every old app into one of the famous **7 Rs** (popularized by Gartner and AWS). Think of moving an old house full of furniture:

| The R | Plain-English meaning | Moving-house analogy | Best when... |
|---|---|---|---|
| **1. Retain** | Leave it alone for now | Leave Grandma's heavy piano where it is | It works fine, rarely changes, or sits under an active contract |
| **2. Retire** | Turn it off and delete it! | Donate junk to the thrift store | Nobody uses it or another app already does the job (often 10–20% of apps!) |
| **3. Rehost** | "Lift and shift" to cloud VMs as-is | Put your exact sofa on a moving truck | Your data-center lease expires soon and you need speed first |
| **4. Replatform** | Move and swap a few easy parts for managed cloud tools | Keep the sofa, buy a modern smart fridge | Switching to managed Postgres/containers gives quick wins without a rewrite |
| **5. Repurchase** | Drop custom code and buy a SaaS tool | Stop sewing your own clothes; buy from a store | Generic work like HR, payroll, CRM, or helpdesk |
| **6. Refactor** | Clean up internal code & extract modules gradually | Remodel the kitchen while living in the house | Important app with heavy tech debt that changes often |
| **7. Rearchitect** | Redesign from the ground up for cloud-native scale | Build a brand-new modern house next door | Core competitive engine that the old design physically cannot scale |

```mermaid
flowchart TD
    App["Legacy Application"] --> Q1{"Still Needed?"}
    Q1 -- "No" --> Retire["Retire<br/>(Turn It Off!)"]
    Q1 -- "Yes" --> Q2{"Unique to Our<br/>Competitive Edge?"}
    Q2 -- "No (Generic)" --> Repurch["Repurchase (Buy SaaS)<br/>or Retain If Stable"]
    Q2 -- "Yes (Core)" --> Q3{"Urgent Data-Center<br/>Deadline?"}
    Q3 -- "Yes (Fast Move)" --> Lift["Rehost or Replatform"]
    Q3 -- "No (Long-Term Growth)" --> Mod["Refactor or Rearchitect<br/>(Slice by Slice)"]
```

In a real 100-app company portfolio, the mix usually looks surprisingly balanced: roughly **15 apps get Retired** (instant savings!), **20 get Retained** as-is, **20 get Repurchased** as SaaS, **30 get Rehosted or Replatformed** quickly, and only **15 true crown-jewel apps** earn the expensive **Refactor or Rearchitect** investment. Spending your engineering budget only where it creates real business advantage is pure Enterprise Architecture!

---

## The Strangler Fig Pattern: Remodel a Busy Bridge One Lane at a Time

Why do "Big Bang" rewrites — spending two years building a brand-new system in secret and switching over on one scary weekend — fail so often? Because the real world never freezes for two years. By launch day, requirements have changed, hidden edge cases explode, and you have no safe way to roll back.

Instead, smart architects use Martin Fowler's **Strangler Fig Pattern** (named after tropical fig vines that grow gently around an old tree until they can stand on their own).

Think of it like **remodeling a busy city bridge without closing traffic**. You never blow up the old bridge while cars are driving on it! You put a **traffic director (API Gateway / Router)** at the entrance. First, you open one new modern lane for *Invoicing* and route only invoicing traffic there. Next quarter, you open a new lane for *Inventory*, then *Pricing*, then *Checkout*. Each month, the old bridge carries less traffic until it sits completely empty — and you calmly dismantle it.

Follow three simple rules so every Strangler slice stays safe:
- **Start with a clear, high-value seam:** Pick a painful slice that changes often (like *Pricing* or *Invoicing*), not the scariest tangled core first.
- **Run shadow traffic before cutover:** Send a silent copy of live requests to the new service and compare answers with the old system until parity hits 99.99%.
- **Keep instant rollback ready:** One router config change sends traffic right back to the old lane in seconds if anything looks off.

```mermaid
flowchart LR
    Users["Customers & Apps"] --> Router["Routing Facade / API Gateway<br/>(Traffic Director)"]
    Router -- "Migrated Routes<br/>(/invoices, /pricing)" --> NewSvc["New Cloud Microservices<br/>(Modern Stack)"]
    Router -- "Remaining Old Routes<br/>(/legacy-orders)" --> OldMono["20-Year Legacy Monolith<br/>(Shrinking Every Quarter)"]
```

---

## Decoupling Old ERPs With Read Copies

Almost every large enterprise has one terrifying giant at the center: a 15-to-30-year-old **ERP** (like SAP or Oracle) or mainframe that handles accounting, warehouse stock, and payroll.

If you let 40 shiny new mobile apps and websites query that old ERP directly every second, two disasters happen: the ERP slows to a crawl, and your vendor charges outrageous per-query license fees!

The classic EA rescue move is **Decoupling with Read Copies** (using **Change Data Capture — CDC**, covered in Part 4):
1. Stream changes *out* of the old ERP into a fast, modern cloud **Read Store** (a lightweight copy of product stock, order status, or customer balance).
2. Let all new mobile apps, web dashboards, and AI tools read from the fast cloud copy — **zero extra load** on the fragile ERP!
3. Only send clean, validated **write commands** back to the ERP when a real transaction (like a paid invoice) finishes.

```mermaid
flowchart LR
    ERP["Fragile Legacy ERP / Mainframe<br/>(System of Record)"] -- "CDC Stream<br/>(One-Way Sync)" --> ReadDB["Modern Cloud Read Copy<br/>(Fast, Cheap, Scalable)"]
    Mobile["Mobile App"] -- "Fast Reads" --> ReadDB
    Web["Web Storefront"] -- "Fast Reads" --> ReadDB
    AI["Analytics & AI"] -- "Fast Reads" --> ReadDB
    Web -. "Validated Writes Only" .-> ERP
```

---

## Actually Turning Off the Old System (Avoid the Dual-Run Trap!)

Here is the dirtiest secret in enterprise IT: **millions of dollars are wasted every year on "90% finished" migrations.**

A team moves 9 out of 10 features off the old system, celebrates with pizza, and moves on to a new shiny project. That tiny 10th feature (used by 12 accountants twice a year) stays on the old server.

What happens? The company falls into the **Dual-Run Trap** — paying full cloud bills for the *new* system **and** full licenses, hardware, security patches, and specialist salaries for the *old* system at the exact same time! Your costs literally **double** instead of dropping.

**Golden Rule of Modernization:** A migration project is **not done** when the new app launches. It is only done on **Decommission Day** — the day the old database is archived, the old servers are powered off, and the old vendor contract is canceled. Budget for decommissioning from Day 1!

A safe **4-Step Decommission Day Checklist** keeps teams calm when pulling the plug:
1. **Prove Zero Traffic:** Watch router logs for 30 days to confirm zero live users or hidden nightly cron jobs still call the old app.
2. **Scream Test (Soft Shutoff):** Put the old app into read-only or paused mode for 7 days first so if a forgotten spreadsheet macro breaks, you can unpause in five minutes.
3. **Cold Archive for Audits:** Export required historical records (tax, legal, compliance) into cheap, encrypted cold storage before deleting live databases.
4. **Cancel & Celebrate:** Power off the servers, terminate the vendor license, and celebrate the real monthly savings with the team!

---

## Easy way to remember this

Use **"C-7-S-O"** — **Credit Card, 7 Rs, Strangler, Off Switch**:

- **C — Credit Card (Debt Ledger):** Technical debt charges monthly interest in lost speed and bugs; list it in dollars so leaders fund payback.
- **7 — The 7 Rs:** Retire junk, Retain stable apps, Repurchase generic SaaS, Rehost/Replatform for speed, Refactor/Rearchitect only your crown jewels.
- **S — Strangler Fig & Read Copies:** Replace busy legacy apps one lane at a time behind a router, and protect fragile ERPs with CDC read copies.
- **O — Off Switch (Decommission!):** Never stop at 90% done — budget to unplug the old system so you avoid the Dual-Run Trap.

---

## Hands-On Python Labs

Both labs use Python 3's standard library only. Run them to rank Technical Debt items by real financial payback and simulate a Strangler Fig migration to see how the Dual-Run Trap eats your savings until Decommission Day.

### Lab A — Technical Debt Credit-Card Ledger & Payoff Ranker

This script models four legacy tech-debt items with their monthly "interest" (wasted engineer hours + outage cost) and one-time fix cost, then ranks which debt to pay off first — just like paying off the highest-interest credit card first!

```python
"""Lab 27A: Technical Debt Ledger — Monthly Interest & Payoff Priority Ranker."""
from dataclasses import dataclass


@dataclass(frozen=True)
class DebtItem:
    debt_id: str
    title: str
    monthly_interest_usd: float  # Lost dev time + bug/outage drag every month
    fix_cost_usd: float  # One-time cost to eliminate the debt


def rank_debt_payoff(items: list[DebtItem]) -> list[dict]:
    scored = []
    for item in items:
        annual_interest = item.monthly_interest_usd * 12
        payback_months = round(item.fix_cost_usd / item.monthly_interest_usd, 1)
        # Effective annual "interest rate" = yearly drag divided by fix cost
        interest_rate_pct = round(100.0 * annual_interest / item.fix_cost_usd, 1)
        scored.append({
            "id": item.debt_id,
            "title": item.title,
            "payback_months": payback_months,
            "interest_rate_pct": interest_rate_pct,
            "annual_savings_usd": annual_interest,
        })
    # Pay off fastest-payback (highest effective interest rate) debt first!
    return sorted(scored, key=lambda x: x["payback_months"])


def main() -> None:
    ledger = [
        DebtItem("TD-01", "Manual Friday deploy scripts", monthly_interest_usd=18_000, fix_cost_usd=54_000),
        DebtItem("TD-02", "Unindexed legacy billing table", monthly_interest_usd=12_000, fix_cost_usd=18_000),
        DebtItem("TD-03", "Cosmetic UI framework upgrade", monthly_interest_usd=2_000, fix_cost_usd=80_000),
        DebtItem("TD-04", "Hard-coded ERP sync retries", monthly_interest_usd=15_000, fix_cost_usd=60_000),
    ]

    ranked = rank_debt_payoff(ledger)
    print("Technical Debt Payoff Order (Highest-Interest 'Credit Card' First):")
    for pos, row in enumerate(ranked, start=1):
        print(
            f"  #{pos} {row['id']} | {row['title']:32s} | "
            f"Payback: {row['payback_months']:4.1f} mos | "
            f"Effective APR: {row['interest_rate_pct']:5.1f}%"
        )

    assert [r["id"] for r in ranked] == ["TD-02", "TD-01", "TD-04", "TD-03"]
    assert ranked[0]["payback_months"] == 1.5
    assert ranked[0]["interest_rate_pct"] == 800.0
    assert ranked[-1]["payback_months"] == 40.0
    print("Lab 27A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Putting dollar signs on tech debt makes priorities crystal clear. Fixing the unindexed billing table (`TD-02`) pays for itself in just **1.5 months** (an insane `800%` annual return!), while a cosmetic rewrite (`TD-03`) takes `40 months` and belongs at the bottom of the queue.

### Lab B — Strangler Fig Router & Dual-Run Cost Trap Simulator

This script simulates migrating 4 business slices off a legacy monolith behind a Strangler Router, and compares total 12-month spend if you **actually turn off** the old monolith in Month 5 vs. falling into the **90%-done Dual-Run Trap**.

```python
"""Lab 27B: Strangler Fig Traffic Router & Dual-Run Trap Cost Simulator."""


def route_request(path: str, migrated_prefixes: set[str]) -> str:
    for prefix in migrated_prefixes:
        if path.startswith(prefix):
            return "NEW_CLOUD_SERVICE"
    return "LEGACY_MONOLITH"


def simulate_12_month_cost(
    legacy_monthly_usd: float,
    new_monthly_usd: float,
    decommission_month: int | None,
) -> float:
    """If decommission_month is None, the old system stays on forever (Dual-Run Trap!)."""
    total = 0.0
    for month in range(1, 13):
        # New cloud platform runs all 12 months
        total += new_monthly_usd
        # Old monolith bills you EVERY month until it is truly turned off!
        if decommission_month is None or month < decommission_month:
            total += legacy_monthly_usd
    return total


def main() -> None:
    # Step 1: Strangler Router shifts one lane at a time safely
    migrated = {"/invoices", "/pricing"}
    r1 = route_request("/invoices/9001", migrated)
    r2 = route_request("/legacy-orders/42", migrated)
    print(f"Mid-migration routing -> /invoices/9001: {r1} | /legacy-orders/42: {r2}")

    # Step 2: Finish migrating all routes, then compare Turning Off vs. Stopping at 90%
    migrated.update({"/legacy-orders", "/reports"})
    r3 = route_request("/legacy-orders/42", migrated)
    print(f"All routes migrated   -> /legacy-orders/42: {r3}")

    clean_shutdown_cost = simulate_12_month_cost(
        legacy_monthly_usd=50_000, new_monthly_usd=35_000, decommission_month=5
    )
    dual_run_trap_cost = simulate_12_month_cost(
        legacy_monthly_usd=50_000, new_monthly_usd=35_000, decommission_month=None
    )
    wasted = dual_run_trap_cost - clean_shutdown_cost

    print(f"12-Month Spend (Old System Off in Month 5) : ${clean_shutdown_cost:,.0f}")
    print(f"12-Month Spend (Stuck at 90% Dual-Run Trap): ${dual_run_trap_cost:,.0f}")
    print(f"Extra money burned by not turning it off   : ${wasted:,.0f}")

    assert r1 == "NEW_CLOUD_SERVICE"
    assert r2 == "LEGACY_MONOLITH"
    assert r3 == "NEW_CLOUD_SERVICE"
    assert clean_shutdown_cost == 620_000.0
    assert dual_run_trap_cost == 1_020_000.0
    assert wasted == 400_000.0
    print("Lab 27B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** The Strangler Router shifts traffic cleanly one prefix at a time with zero downtime. But the financial check delivers the real punchline: leaving the old monolith turned on for just one forgotten report burns **\$400,000** in wasted Dual-Run costs in a single year!

**3 Quick Practice Ideas:**
1. In Lab A, add a `risk_multiplier` (e.g., `2x` priority) for debt items that expose customer security or compliance risk.
2. In Lab B, add a `shadow_mode` option where `/pricing` runs on *both* the legacy and new service to compare answers before cutting over live customers.
3. Pick one old system at your company and classify it into one of the **7 Rs** — write two sentences explaining why.

---

## Review & Interview Q&A

**Q1: Is all Technical Debt bad?**  
**A:** No! Just like a credit card or business loan, **deliberate** short-term debt can help you hit a vital launch date or test a market fast. Technical debt only becomes dangerous when it is invisible, unplanned, or never paid back — letting monthly interest cripple your team.

**Q2: How do you convince a non-technical executive to fund Technical Debt paydown?**  
**A:** Stop saying "the code is ugly." Use a **Technical Debt Ledger** that shows the monthly interest in real dollars (lost developer weeks, slow feature time-to-market, and outage costs) alongside a fast payback period.

**Q3: What is the fastest way to save money during a legacy portfolio migration?**  
**A:** **Retire**! In almost every large enterprise, 10–20% of old applications are barely used or duplicate another tool. Turning them off costs far less than moving them to the cloud.

**Q4: Why is the Strangler Fig Pattern safer than a Big Bang rewrite?**  
**A:** Because you replace one small slice of traffic at a time behind a router. Customers get value in months instead of waiting years, every slice can be rolled back instantly if something breaks, and business rules are verified continuously against real traffic.

**Q5: What is the "Dual-Run Trap" and how do architects prevent it?**  
**A:** The Dual-Run Trap happens when a migration stalls at 85–95% complete, forcing the company to pay for both the old legacy system and the new cloud system forever. Prevent it by putting a funded **Decommission Day** in the project charter and tying leadership bonuses/completion sign-off to powering off the old server.

---

## 30-second chapter cheat sheet

- **Treat Technical Debt like a credit card:** Track its monthly interest (drag + outages) in a **Debt Ledger** and pay off the fastest-payback debt first.
- **Sort legacy apps with the 7 Rs:** **Retire** unused apps, **Retain** stable ones, **Repurchase** generic SaaS, **Rehost/Replatform** for quick moves, and **Refactor/Rearchitect** only core differentiators.
- **Never do a Big Bang rewrite:** Use the **Strangler Fig Pattern** to replace a busy system one lane at a time behind a traffic router.
- **Protect fragile ERPs with CDC Read Copies** so new digital apps read fast cloud copies without choking the old core.
- **Always finish with Decommission Day** — if you never unplug the old system, you pay double forever.

**Next chapter — Enterprise AI Architecture and Executive Leadership.**

---

## References

- Martin Fowler, *Strangler Fig Application* — https://martinfowler.com/bliki/StranglerFigApplication.html
- Sam Newman, *Monolith to Microservices* (O'Reilly, 2019 — Strangler Fig, CDC & Safe Decommissioning)
- Ward Cunningham, *The WyCash Portfolio Management System* (Original Technical Debt Metaphor, 1992)
- AWS Prescriptive Guidance: *The 7 Rs of Cloud Migration* — https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-retiring-applications/
- Philippe Kruchten, Robert Nord & Ipek Ozkaya, *Managing Technical Debt* (Addison-Wesley, 2019)
