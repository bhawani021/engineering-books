# Chapter 13 — Managing the Application Portfolio

*Enterprise Architecture: From Zero to Expert · Part 4 — Pillar 3 (A): Application and Integration Architecture*  
**Bhawani Shanker**

> **Where we are:** Step 13 of 34 · Pillar 3 of 4 (A in B-D-A-T: Application) · Previously: Data Governance, Privacy, and Sovereignty (Part 3: Data) · Now: Managing the Application Portfolio · Next: Splitting the Business into Clean Domains  
> **One-sentence big idea:** Before you build a single new app, take a full inventory of the software you already own, sort it by how fast it should change, and use the T-I-M-E grid to decide what to fund, move, tolerate, or retire.

---

## Why companies lose track of their own software

Walk into almost any mid-sized or large company and ask a simple question: *"How many software applications are we paying for right now?"* The IT leader usually guesses around 150. When finance pulls the credit-card and invoice records, the real number is often 600 or more.

How does that happen? Teams buy quick web tools on corporate cards without telling IT (**shadow IT**). Old mergers leave behind three payroll tools, four email tools, and two customer databases. Nobody turns off old software because everyone is afraid of breaking something.

That mess is what **Application Portfolio Management (APM)** fixes. In plain English, APM is simply keeping an honest, living catalog of every piece of software your company runs so you can spend money on what grows the business and stop paying for dead weight.

Think of it like cleaning out your kitchen pantry and monthly subscriptions at home. If you never open the cabinets, you keep buying jars of cinnamon you already own while paying for three streaming services nobody watches. Once you list everything on one page, the waste jumps right off the table.

---

## Step 1: Build a simple Application Inventory

Many teams fail at APM because they build a 90-column spreadsheet nobody updates. Start small instead. An effective **Application Inventory** only needs eight plain facts per app:

| Field | Plain-English question it answers | Example (BrightCart Retail) |
|---|---|---|
| **App Name & ID** | What do people call it? | `APP-014 · OrderHub` |
| **Business Owner** | Which real human approves changes and budget? | Maya Patel (VP Operations) |
| **Tech Owner** | Which engineering team keeps it alive? | Checkout Platform Team |
| **Business Capability** | Which part of the business from Pillar 1 does it serve? | Order Fulfillment |
| **Annual Run Cost** | Licenses + cloud + support hours per year | USD 420,000 |
| **Business Value (1–5)** | How much revenue or core work depends on it? | 5 (Critical) |
| **Tech Health (1–5)** | Is it modern, easy to patch, and reliable? | 4 (Healthy) |
| **Data Sensitivity** | Does it touch PII or payments (from Pillar 2)? | High (Customer PII + PCI) |

Notice how Pillar 3 (**Application**) connects directly to Pillar 1 (**Business**) and Pillar 2 (**Data**). Every app must point to a business capability it supports and the data it handles. An app that serves no active business capability is a **zombie app**—your easiest cost savings of the year.

---

## Step 2: Sort apps into three speeds (Pace Layers)

Not every piece of software should move at the same speed. Asking your general-ledger accounting system to ship experimental features every Friday is a recipe for an audit disaster. Asking your mobile shopping app to wait nine months for a release is a recipe for losing customers.

Gartner popularized a crystal-clear way to separate these speeds called **Pace Layers**. In everyday words, you sort every application into three lanes:

1. **Systems of Record (Slow & Rock-Solid):** Core platforms that hold your official books and legal truth—like accounting, payroll, core banking, or ERP. They change slowly, prioritize accuracy and audit trails, and last 10–15 years.
2. **Systems of Differentiation (Medium Speed — What Makes Us Special):** Software that powers the unique way your company beats competitors—like BrightCart's smart delivery-promise engine or custom dynamic pricing. You change these every few weeks and invest your best engineers here.
3. **Systems of Innovation (Fast Experiments):** Short-lived pilots, AI prototypes, or pop-up campaign apps built in days to test new ideas. Most get thrown away; the few winners graduate into Differentiation.

```mermaid
flowchart TB
    subgraph L3["Fast Lane — Systems of Innovation (Days to Weeks)"]
        I1["AI Gift Finder Prototype"]
        I2["Flash-Sale Pop-Up Microsite"]
    end
    subgraph L2["Competitive Lane — Systems of Differentiation (Weeks to Months)"]
        D1["Smart Delivery Promise Engine"]
        D2["Personalized Loyalty App"]
    end
    subgraph L1["Foundation Lane — Systems of Record (Years)"]
        R1["ERP & General Ledger"]
        R2["HR & Payroll Core"]
        R3["Customer Master Database"]
    end

    L3 -->|"Reads clean APIs"| L2
    L2 -->|"Posts settled facts"| L1
```

Think of Pace Layers like building a house. The concrete foundation (**System of Record**) almost never moves. The rooms and kitchen layout (**System of Differentiation**) get remodeled every few years to fit your lifestyle. The furniture and wall art (**System of Innovation**) can be rearranged this weekend.

---

## Step 3: Score apps with the T-I-M-E grid

Once you know what apps you own and how fast they should move, you need a fair way to decide where next year's budget goes. Enter the **T-I-M-E** model (also popularized by Gartner).

You score every application on just two plain scales from `1` to `5`:
- **Business Value:** How important is this app to customers, revenue, or legal compliance?
- **Technical Health:** How secure, maintainable, fast, and affordable is it to run?

Plot those two numbers on a 2×2 grid, and every app lands in one of four clear buckets:

```mermaid
flowchart TB
    subgraph TOP["High Business Value (3.0 to 5.0)"]
        direction LR
        subgraph M["M — MIGRATE (High Value, Low Tech Health)"]
            M1["Legacy Checkout v1 (Val 4.6, Health 1.8)"]
            M2["Warehouse Scanner App (Val 3.9, Health 2.1)"]
        end
        subgraph I["I — INVEST (High Value, High Tech Health)"]
            I1["Smart Delivery Engine (Val 4.8, Health 4.3)"]
            I2["Mobile Loyalty App (Val 4.4, Health 4.5)"]
        end
    end
    subgraph BOT["Low Business Value (1.0 to 2.9)"]
        direction LR
        subgraph E["E — ELIMINATE (Low Value, Low Tech Health)"]
            E1["Old Flash-Sale Site (Val 1.4, Health 2.1)"]
            E2["Acquired Payroll Tool (Val 1.5, Health 1.9)"]
        end
        subgraph T["T — TOLERATE (Low Value, High Tech Health)"]
            T1["HR & Payroll SaaS (Val 2.7, Health 4.4)"]
            T2["Room Booker Pro (Val 2.2, Health 4.1)"]
        end
    end

    M -.->|"Modernize & move right"| I
    E -.->|"Retire & archive data"| T
```

Notice how easy this grid is to read in a boardroom:
- **Top-right (`INVEST`)** is where you grow.
- **Top-left (`MIGRATE`)** is your urgent fix-it list—move these apps rightward by modernizing or replacing them.
- **Bottom-right (`TOLERATE`)** is "good enough—do not touch."
- **Bottom-left (`ELIMINATE`)** is your savings fund—turn these off to pay for your `MIGRATE` projects!

Here is what each letter tells leadership to do:

- **T — Tolerate (Low Value, High Tech Health):** The app works fine and costs little, even though it does not set you apart (for example, a clean office room-booking tool). Leave it alone. Do not spend engineering time rebuilding it.
- **I — Invest (High Value, High Tech Health):** Your crown jewels. Put your best product teams and budget here to widen your lead.
- **M — Migrate (High Value, Low Tech Health):** Danger zone! The business relies heavily on this app, but it is brittle, slow, or stuck on unsupported software (like BrightCart's 14-year-old checkout server). Plan a funded modernization or replacement.
- **E — Eliminate (Low Value, Low Tech Health):** Software that helps nobody and breaks often. Turn it off, archive its required records, and reclaim the license and cloud spend.

---

## Step 4: The simple Buy vs. Build vs. SaaS rule

Every time a team asks for a new capability, leaders argue about whether to build it from scratch or buy a vendor tool. You can end 80% of those arguments in two minutes with one rule:

> **Build only what makes customers pick you over a rival. Rent (SaaS) or buy everything else.**

Use this quick decision path:

```mermaid
flowchart TD
    Q1{"Does this make us uniquely\nbetter than competitors?"}
    Q1 -->|"Yes — Secret Sauce"| B1["BUILD custom software\n(Own the code & roadmap)"]
    Q1 -->|"No — Standard Business Need"| Q2{"Is there a trusted cloud\nSaaS tool that fits 80%+?"}
    Q2 -->|"Yes"| S1["RENT SaaS\n(Fastest launch, lowest ops)"]
    Q2 -->|"No — Heavy regulatory or\non-prem needs"| C1["BUY COTS / Package\n(Configure, avoid heavy code hacks)"]
```

A common trap is buying a commercial package (like an ERP) and then writing 200,000 lines of custom code inside it. That gives you the worst of both worlds: vendor license fees *plus* painful custom upgrades. If you buy or rent, change your internal process to fit the software—save custom engineering for true differentiation.

---

## Hands-on Labs (Python 3, stdlib only)

### Lab A — T-I-M-E Portfolio Classifier & Cost-Savings Finder

Run this script to score BrightCart's application inventory, classify every app into **Tolerate, Invest, Migrate, or Eliminate**, spot duplicate capabilities, and calculate how much annual budget you free up by retiring Eliminate apps.

```python
# lab_13a_time_portfolio.py — Classify apps into T-I-M-E and find duplicate spend
from dataclasses import dataclass
from collections import defaultdict


@dataclass(frozen=True)
class AppRecord:
    app_id: str
    name: str
    capability: str
    pace_layer: str        # "record", "differentiation", or "innovation"
    annual_cost_usd: int
    business_value: float  # 1.0 (low) to 5.0 (high)
    tech_health: float     # 1.0 (poor) to 5.0 (healthy)


def classify_time(app: AppRecord, threshold: float = 3.0) -> str:
    """Place an app into Invest, Migrate, Tolerate, or Eliminate."""
    high_value = app.business_value >= threshold
    high_health = app.tech_health >= threshold
    if high_value and high_health:
        return "INVEST"
    if high_value and not high_health:
        return "MIGRATE"
    if not high_value and high_health:
        return "TOLERATE"
    return "ELIMINATE"


def analyze_portfolio(apps: list[AppRecord]) -> dict:
    buckets: dict[str, list[AppRecord]] = defaultdict(list)
    by_capability: dict[str, list[str]] = defaultdict(list)

    for app in apps:
        bucket = classify_time(app)
        buckets[bucket].append(app)
        by_capability[app.capability].append(app.name)

    duplicates = {
        cap: names for cap, names in by_capability.items() if len(names) > 1
    }
    savings = sum(a.annual_cost_usd for a in buckets["ELIMINATE"])
    total_spend = sum(a.annual_cost_usd for a in apps)
    return {
        "buckets": dict(buckets),
        "duplicates": duplicates,
        "eliminate_savings_usd": savings,
        "total_spend_usd": total_spend,
    }


if __name__ == "__main__":
    portfolio = [
        AppRecord("APP-01", "Smart Delivery Engine", "Order Promising", "differentiation", 380_000, 4.8, 4.3),
        AppRecord("APP-02", "Legacy Checkout v1", "Checkout", "differentiation", 520_000, 4.6, 1.8),
        AppRecord("APP-03", "Cloud Payroll SaaS", "Payroll", "record", 140_000, 2.7, 4.4),
        AppRecord("APP-04", "Acquired Payroll Tool", "Payroll", "record", 110_000, 1.5, 1.9),
        AppRecord("APP-05", "Old Flash-Sale Site", "Promotions", "innovation", 95_000, 1.4, 2.1),
        AppRecord("APP-06", "Room Booker Pro", "Workplace Ops", "record", 25_000, 2.2, 4.1),
    ]

    result = analyze_portfolio(portfolio)
    for label in ("INVEST", "MIGRATE", "TOLERATE", "ELIMINATE"):
        names = [a.name for a in result["buckets"].get(label, [])]
        print(f"{label:10s}: {names}")

    print("Duplicate capabilities:", result["duplicates"])
    print(f"Immediate retirement savings: USD {result['eliminate_savings_usd']:,} / yr")

    assert [a.app_id for a in result["buckets"]["INVEST"]] == ["APP-01"]
    assert [a.app_id for a in result["buckets"]["MIGRATE"]] == ["APP-02"]
    assert sorted(a.app_id for a in result["buckets"]["TOLERATE"]) == ["APP-03", "APP-06"]
    assert sorted(a.app_id for a in result["buckets"]["ELIMINATE"]) == ["APP-04", "APP-05"]
    assert "Payroll" in result["duplicates"]
    assert result["eliminate_savings_usd"] == 205_000
    print("PASS")
```

**What this lab proves:** With just six fields per app, a 50-line script immediately surfaces USD 205,000 in annual waste (`APP-04` and `APP-05`), exposes duplicate Payroll tools, and flags `Legacy Checkout v1` as your top modernization priority.

### Lab B — Buy vs. Build vs. SaaS Decision Engine

Use this simple scorer to give product and engineering teams a transparent, repeatable recommendation whenever they propose a new system.

```python
# lab_13b_buy_vs_build.py — Plain-English Buy vs. Build vs. SaaS recommender
from dataclasses import dataclass


@dataclass(frozen=True)
class Proposal:
    name: str
    is_competitive_secret: bool   # True if customers choose us because of this
    saas_fit_percent: int         # 0 to 100: how well off-the-shelf SaaS fits
    strict_on_prem_only: bool     # True if law/hardware requires local install
    team_capacity_available: bool # True if we have engineers to maintain it


def recommend_sourcing(p: Proposal) -> tuple[str, str]:
    """Return (decision, plain_english_reason)."""
    if p.is_competitive_secret:
        if p.team_capacity_available:
            return ("BUILD", "Core differentiator with engineering capacity; own the code.")
        return ("PARTNER_THEN_BUILD", "Differentiator, but hire/free engineers before building.")

    if p.strict_on_prem_only:
        return ("BUY_COTS", "Commodity need with strict local-hosting rules; buy a package.")

    if p.saas_fit_percent >= 80:
        return ("RENT_SAAS", "Standard capability with >=80% SaaS fit; rent and stay lean.")

    return ("BUY_COTS", "Standard need without clean SaaS fit; buy and configure lightly.")


if __name__ == "__main__":
    proposals = [
        Proposal("Dynamic Delivery Pricing", True, 35, False, True),
        Proposal("Employee Expense Reports", False, 92, False, True),
        Proposal("Factory Floor PLC Monitor", False, 40, True, False),
        Proposal("AI Personal Stylist", True, 20, False, False),
    ]

    decisions = {}
    for prop in proposals:
        decision, reason = recommend_sourcing(prop)
        decisions[prop.name] = decision
        print(f"{prop.name:26s} -> {decision:18s} | {reason}")

    assert decisions["Dynamic Delivery Pricing"] == "BUILD"
    assert decisions["Employee Expense Reports"] == "RENT_SAAS"
    assert decisions["Factory Floor PLC Monitor"] == "BUY_COTS"
    assert decisions["AI Personal Stylist"] == "PARTNER_THEN_BUILD"
    print("PASS")
```

**What this lab proves:** Making sourcing rules explicit stops teams from wasting six months building an in-house expense-report app while ensuring scarce engineers stay focused on revenue-driving work.

**Three quick practice ideas:**
1. Add a `risk_score` (1–5) to Lab A so any `MIGRATE` app touching high-sensitivity PII jumps to the very top of the migration queue.
2. Add a 3-year Total Cost of Ownership (TCO) estimate to Lab B comparing `RENT_SAAS` subscription growth against `BUILD` engineer salaries.
3. Run Lab A on 10 real tools your own team uses today and see how many overlap on the same capability.

---

## Easy way to remember this

Remember **I-P-T-B** (or **"I Pack Three Bags"**):
- **I**nventory first — you cannot manage software you cannot see.
- **P**ace layers — **Record** (slow concrete), **Differentiation** (remodel often), **Innovation** (fast furniture).
- **T**IME grid — **T**olerate (meh value, healthy), **I**nvest (high/high), **M**igrate (high value, sick tech), **E**liminate (low/low).
- **B**uild only your secret sauce — rent SaaS for everything else.

---

## Review and interview Q&A

**1. Why do executives care about Application Portfolio Management?**  
Because 60–80% of a typical IT budget goes just to "keeping the lights on." APM shows which apps waste money through duplication or low value so leaders can shift funds toward growth.

**2. What is the difference between a System of Record and a System of Differentiation?**  
A System of Record holds official, legally audited truth (like payroll or general ledger) and changes slowly. A System of Differentiation is what makes customers pick you over rivals (like one-click checkout or delivery prediction) and changes frequently.

**3. An app has high business value (5/5) but awful technical health (1/5). Which T-I-M-E bucket is it in, and why not Eliminate it?**  
It belongs in **Migrate**. You cannot simply shut it down because the business depends on it every day—you must modernize or safely replace it.

**4. Why is heavy customization of an off-the-shelf SaaS or ERP tool an anti-pattern?**  
Heavy custom code locks you onto an old vendor version, makes every security upgrade expensive, and steals engineering hours from truly differentiating software.

**5. How does APM connect to Business Architecture (Pillar 1) and Data Architecture (Pillar 2)?**  
Every app in the inventory maps to a Business Capability (revealing duplicates) and records the sensitivity of the Data it stores (prioritizing security and compliance risk).

---

## 30-second chapter cheat sheet

- **Start with an 8-field Application Inventory** linking every app to an owner, business capability, annual cost, value, tech health, and data sensitivity.
- **Match change speed using Pace Layers:** Systems of Record (slow & safe), Systems of Differentiation (competitive edge), and Systems of Innovation (fast pilots).
- **Sort spending with T-I-M-E:** **T**olerate (leave alone), **I**nvest (grow), **M**igrate (modernize urgently), **E**liminate (retire and save).
- **Follow the sourcing rule:** Build custom software only for your competitive secret sauce; rent SaaS or buy packages for standard capabilities.

**Next chapter — Splitting the Business into Clean Domains.**

---

## References

1. Gartner, *Pace-Layered Application Strategy* and *TIME Model for Application Rationalization* (industry reference methodology).
2. Jeanne W. Ross, Peter Weill, and David C. Robertson, *Enterprise Architecture as Strategy*, Harvard Business Review Press.
3. Gregor Hohpe, *The Software Architect Elevator*, O'Reilly Media (chapters on portfolio rationalization and IT economics).
4. Mark Richards and Neal Ford, *Fundamentals of Software Architecture*, O'Reilly Media.
5. FinOps Foundation & Apptio TBM Council, *Technology Business Management (TBM) Taxonomy* for application cost transparency.
