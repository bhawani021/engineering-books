# Chapter 9 — Build vs. Buy vs. Partner vs. Open Source

*Technology Strategy: From Zero to Expert · Part 3 — Making the Big Strategic Bets*  
**Bhawani Shanker**

> **Where we are:** Step 9 of 24 · Part 3 (Strategic Bets) · Previously: Mapping Tech & Capabilities (Part 2) · Now: Build vs. Buy vs. Partner vs. Open Source · Next: Cloud, Platform, and Ecosystem Strategy (Ch 10)  
> **One-sentence big idea:** Only build the rare technology that makes customers choose you over rivals; buy boring commodities, partner for regulated reach, and pick open source only when you can afford to feed and care for it.

---

## The Custom Payroll Trap: A Story Every Tech Team Recognizes

FreshCart was a fast-growing grocery delivery app loved for its 20-minute deliveries. When the company reached 150 employees, the finance team asked for payroll software that cost \$40,000 a year. Two senior engineers looked at the invoice and said, "Why pay that? Give us six weeks and we will build a better payroll app ourselves!"

Six weeks turned into eight months. Tax laws changed in three states, direct deposits failed on a Friday evening, and those two best engineers spent every month fixing payroll bugs instead of improving delivery routing. Meanwhile, a rival launched 15-minute delivery and stole a third of FreshCart's customers.

FreshCart saved \$40,000 in software fees and lost \$4 million in growth. They built a commodity instead of focusing on their edge.

---

## The 4-Way Sourcing Rule: Know Your Secret Sauce

Every capability in your business falls into one of two buckets: **Core Advantage** (your secret sauce—why customers pick you) or **Context** (necessary plumbing that customers expect to work quietly in the background).

Think of a famous neighborhood bakery. Its secret sauce is its 48-hour sourdough recipe and warm service. Nobody visits the bakery because the owner welded their own flour mixer or coded their own cash register.

To choose cleanly between **Build**, **Buy**, **Partner**, and **Open Source**, pair Core Advantage with **Wardley Evolution** (a simple map showing how mature a technology is, from brand-new experiment to boring utility like tap water or electricity).

```mermaid
flowchart LR
    G["1. Genesis (Brand New Idea)"] --> C["2. Custom-Built (Early & Changing)"]
    C --> P["3. Product (Mature Tools Exist)"]
    P --> U["4. Commodity (Standard Utility)"]
    G -.-> B1["Usually BUILD"]
    C -.-> B2["BUILD or OPEN SOURCE"]
    P -.-> B3["BUY or PARTNER"]
    U -.-> B4["BUY Utility"]
```

Once you know how mature a capability is and whether it wins customers, follow this clear four-way decision tree:

```mermaid
flowchart TD
    Q1{"Does this directly make customers choose us over rivals?"}
    Q1 -->|"Yes (Secret Sauce)"| BUILD["BUILD (Own the code & speed)"]
    Q1 -->|"No (Supporting Plumbing)"| Q2{"Does it need licenses, bank rails, or local reach?"}
    Q2 -->|"Yes"| PARTNER["PARTNER (Borrow trusted reach)"]
    Q2 -->|"No"| Q3{"Do we need deep code control AND have ops staff to run it?"}
    Q3 -->|"Yes"| OSS["OPEN SOURCE (Customize & operate)"]
    Q3 -->|"No"| BUY["BUY SaaS (Rent a proven tool)"]
```

1. **Build:** Write custom software *only* for capabilities that directly separate you from competitors and change fast—like FreshCart's live delivery-routing algorithm.
2. **Buy:** Rent mature commercial software (**SaaS**, Software as a Service—software you subscribe to online like Netflix instead of installing yourself) for standard plumbing like payroll, email, HR, accounting, and helpdesks.
3. **Partner:** Team up with an established specialist when winning requires banking licenses, insurance underwriting, telecom networks, or regional distribution that would take years to earn alone.
4. **Open Source:** Use community-built software whose code is public when you need flexibility or want to avoid steep vendor lock-in—*only* if you have engineers ready to host, patch, and monitor it.

| Option | Best Wardley Stage | Everyday Analogy | Biggest Hidden Risk |
|---|---|---|---|
| **Build** | Genesis / Custom-Built | Baking your own signature sourdough | Slowing down on maintenance forever |
| **Buy (SaaS)** | Product / Commodity | Plugging into city electricity | Price hikes or rigid features |
| **Partner** | Regulated / Distribution | Selling your bread in a big grocery chain | Partner goals drift away from yours |
| **Open Source** | Custom / Product | Adopting a "free" puppy | High staff cost to patch and run it |

---

## "Free Like a Puppy": The Hidden Cost of Open Source

Many leaders hear "open source is free" and think they found a magic budget hack. In technology, experienced engineers joke that open source is **free like a puppy, not free like a free lunch**.

The shelter might charge you \$0 to adopt the puppy. Over the next ten years, however, you pay for food, vaccines, training, vet visits, and daily walks in the rain.

The same thing happens with **Total Cost of Ownership (TCO)**—the complete lifetime bill of owning software, not just the day-one license price.

```mermaid
flowchart LR
    subgraph Visible["What You See on Day 1"]
        V1["License Fee: $0"]
    end
    subgraph Hidden["What You Pay Every Year (TCO)"]
        H1["Cloud Servers & Backups"]
        H2["Security Patches & Upgrades"]
        H3["Engineer Time & On-Call Alerts"]
        H4["Downtime & Compliance Audits"]
    end
    Visible --> Hidden
```

If you have a 5-person startup and self-host an open-source database or email server to save \$500 a month, one weekend outage or half an engineer's salary costs ten times more than simply buying a managed service. Open source shines when you run at large scale *or* when you buy a **managed open-source** service (paying a vendor to walk the puppy while keeping standard, portable tech).

---

## Easy way to remember this

- **Build your recipe, buy your oven:** Spend precious engineering talent on customer-winning advantages, never on custom payroll or email.
- **Map maturity first:** Brand-new ideas lean toward **Build**; boring utilities almost always lean toward **Buy**.
- **Partner for permission and reach:** Borrow banking licenses, payment rails, and local networks instead of waiting three years to build them.
- **Open source is free like a puppy:** Count hosting, patching, upgrades, and engineer hours (**TCO**) before saying yes.

---

## Hands-On Labs

### Lab A — 4-Way Sourcing Decision Engine

This script encodes the 4-way sourcing rule (Wardley Evolution + Core Advantage + Regulated Reach + Ops Staff) and evaluates six realistic business capabilities.

```python
# Lab A: 4-way Build vs. Buy vs. Partner vs. Open Source recommender
from dataclasses import dataclass


@dataclass
class Capability:
    name: str
    is_core_advantage: bool
    wardley_stage: str          # genesis, custom, product, commodity
    needs_regulated_reach: bool
    needs_deep_control: bool
    has_ops_team: bool


def recommend_sourcing(cap: Capability) -> str:
    """Return BUILD, PARTNER, OPEN_SOURCE, or BUY with a clear reason."""
    if cap.is_core_advantage and cap.wardley_stage in {"genesis", "custom"}:
        return "BUILD: Core secret sauce; own the speed and IP"
    if cap.needs_regulated_reach:
        return "PARTNER: Borrow licensed rails or distribution reach"
    if cap.needs_deep_control and cap.has_ops_team and cap.wardley_stage != "commodity":
        return "OPEN_SOURCE: High control with staff ready to operate it"
    if cap.needs_deep_control and not cap.has_ops_team:
        return "BUY: Managed service beats self-hosting without ops staff"
    return "BUY: Mature commodity; rent it and focus engineers elsewhere"


if __name__ == "__main__":
    capabilities = [
        Capability("20-Min Delivery Routing", True, "custom", False, True, True),
        Capability("Employee Payroll", False, "commodity", False, False, True),
        Capability("Local Bank Payout Rails", False, "product", True, False, True),
        Capability("Custom Search Index", False, "product", False, True, True),
        Capability("Small Startup Analytics DB", False, "product", False, True, False),
        Capability("Team Video Conferencing", False, "commodity", False, False, False),
    ]

    results = {}
    for c in capabilities:
        rec = recommend_sourcing(c)
        results[c.name] = rec
        print(f"{c.name:28s} -> {rec}")

    assert results["20-Min Delivery Routing"].startswith("BUILD")
    assert results["Employee Payroll"].startswith("BUY")
    assert results["Local Bank Payout Rails"].startswith("PARTNER")
    assert results["Custom Search Index"].startswith("OPEN_SOURCE")
    assert results["Small Startup Analytics DB"].startswith("BUY")
    print("Lab A: PASS")
```

**What just happened:** The engine sent only the company's secret sauce (`20-Min Delivery Routing`) to `BUILD`, routed licensed bank rails to `PARTNER`, chose `OPEN_SOURCE` only when the team both needed control and had ops staff, and stopped the small startup from adopting a "free puppy" it could not maintain.

**Three quick practice ideas:**
1. Add a capability for `AI Fraud Detection` (`is_core_advantage=True`, `wardley_stage="genesis"`) and check the recommendation.
2. Add a `has_managed_oss_option` flag so teams without ops staff can choose `BUY_MANAGED_OSS` instead of raw self-hosting.
3. Add a warning when someone marks more than 25% of capabilities as `is_core_advantage=True` (a classic "everything is special" trap).

---

### Lab B — "Free Like a Puppy" 3-Year TCO Calculator

This script compares the true 3-year **Total Cost of Ownership** of buying a managed SaaS tool versus self-hosting a "\$0 license" open-source alternative at two company sizes.

```python
# Lab B: Compare 3-year Total Cost of Ownership (SaaS vs. Self-Hosted Open Source)
from dataclasses import dataclass


@dataclass
class Scenario:
    name: str
    users: int
    saas_per_user_year: float
    oss_hosting_year: float
    engineer_fte_fraction: float   # e.g., 0.35 means 35% of one engineer's year
    engineer_loaded_cost: float
    annual_incident_risk: float


def three_year_tco(s: Scenario) -> tuple[float, float, str]:
    """Return (saas_3yr, oss_3yr, winner) in USD."""
    saas_3yr = round(s.users * s.saas_per_user_year * 3, 2)
    oss_yearly = (
        s.oss_hosting_year
        + (s.engineer_fte_fraction * s.engineer_loaded_cost)
        + s.annual_incident_risk
    )
    oss_3yr = round(oss_yearly * 3, 2)
    winner = "BUY_SAAS" if saas_3yr < oss_3yr else "SELF_HOST_OSS"
    return saas_3yr, oss_3yr, winner


if __name__ == "__main__":
    small_team = Scenario(
        name="50-Person Startup",
        users=50,
        saas_per_user_year=240.0,      # $12k/yr SaaS bill
        oss_hosting_year=6_000.0,
        engineer_fte_fraction=0.35,    # patching, upgrades, on-call
        engineer_loaded_cost=160_000.0,
        annual_incident_risk=8_000.0,
    )
    large_org = Scenario(
        name="2,500-Person Enterprise",
        users=2500,
        saas_per_user_year=240.0,      # $600k/yr SaaS bill
        oss_hosting_year=45_000.0,
        engineer_fte_fraction=1.2,
        engineer_loaded_cost=180_000.0,
        annual_incident_risk=25_000.0,
    )

    for sc in (small_team, large_org):
        saas, oss, winner = three_year_tco(sc)
        print(f"{sc.name:24s} | SaaS 3yr=${saas:10,.0f} | OSS 3yr=${oss:10,.0f} | Winner: {winner}")

    s_saas, s_oss, s_win = three_year_tco(small_team)
    l_saas, l_oss, l_win = three_year_tco(large_org)
    assert s_win == "BUY_SAAS" and s_oss > s_saas * 5
    assert l_win == "SELF_HOST_OSS" and l_oss < l_saas
    print("Lab B: PASS")
```

**What just happened:** For the 50-person startup, "free" open source actually cost over 5x more than SaaS (`$210,000` vs. `$36,000` over 3 years) once engineer care and hosting were counted. At 2,500 users, however, SaaS per-seat fees snowballed to `$1.8M`, making a dedicated open-source platform team pay off handsomely.

**Three quick practice ideas:**
1. Find the exact breakeven number of `users` where `SELF_HOST_OSS` becomes cheaper than `BUY_SAAS`.
2. Add a `saas_annual_price_hike = 0.08` (8% yearly renewal increase) to see how vendor hikes shift the 3-year math.
3. Add a `migration_setup_cost` in Year 1 for open source to model initial setup and training effort.

---

## Plain-English Review & Interview Q&A

**Q1. Our engineers say they can build an internal CRM in two months and save \$60k/year. Should we let them?**  
Almost never. A CRM is a mature commodity, not your secret sauce. Two months of building turns into years of bug fixes, security patches, and lost focus on features customers actually pay you for.

**Q2. What does "free like a puppy" mean for open source?**  
It means the upfront license fee is \$0, just like adopting a puppy from a shelter—but the ongoing cost of servers, upgrades, security patches, and engineer time (**TCO**) is very real.

**Q3. How does Wardley Evolution help with Build vs. Buy?**  
Technologies evolve from brand-new experiments (**Genesis**) to standard utilities (**Commodity**). You should **Build** on the left side where innovation wins customers, and **Buy** on the right side where utilities are cheap and reliable.

**Q4. When is Partnering better than both Building and Buying?**  
When the bottleneck is not code, but licenses, trust, or distribution—such as local banking rails, regulated healthcare networks, or global logistics carriers that take years to assemble on your own.

**Q5. Can a "Build" decision today turn into a "Buy" decision five years later?**  
Yes! What is cutting-edge today often becomes a standard commodity five years later (just like companies once built custom payment pages and now plug in Stripe). Smart leaders periodically retire custom plumbing when mature tools catch up.

---

## 30-second chapter cheat sheet

- **Guard your engineers' focus:** Only **Build** the small slice of tech that directly wins customers.
- **Follow Wardley Evolution:** Build early-stage differentiators; Buy mature commodities.
- **Partner for reach and regulation:** Borrow licensed rails and distribution instead of spending years recreating them.
- **Price the full puppy:** Compare 3-year **Total Cost of Ownership** (servers + staff + upgrades), never just sticker price.
- **Re-check every year:** Yesterday's custom secret sauce often becomes tomorrow's cheap utility.

---

**Next chapter — Cloud, Platform, and Ecosystem Strategy.**  
Now that you know what to build and what to rent, let's decide where your software should live—and how to turn your strongest internal capabilities into APIs and partner ecosystems that bring in brand-new revenue.

---

## Technical References

1. Simon Wardley, *Wardley Maps: Topographical Intelligence in Business* (Creative Commons Online Book) — https://medium.com/wardleymaps
2. Martin Fowler, *Utility vs. Strategic Dichotomy* — https://martinfowler.com/bliki/UtilityVsStrategicDichotomy.html
3. Thoughtworks, *Technology Radar: Build vs. Buy Decisions* — https://www.thoughtworks.com/insights/blog/architecture/build-vs-buy
4. Geoffrey Moore, *Core vs. Context Framework Summary* (Harvard Business Review) — https://hbr.org/2004/07/darwin-and-the-demon-innovating-within-established-enterprises
5. Cloud Native Computing Foundation (CNCF), *Cloud Native Maturity Model* — https://maturitymodel.cncf.io/
