# Chapter 10 — Modernizing Legacy Systems and Moving to the Cloud

*Digital Transformation: From Zero to Expert · Part 3 — Transforming Operations, Data, Tech, and AI*  
**Bhawani Shanker**

> **Where we are:** Step 10 of 24 · Part 3 (Core Engine) · Previously: Redesigning Workflows Before Automating Them (Ch 9) · Now: Modernizing Legacy Systems and Moving to the Cloud · Next: Becoming a Data-Driven Business (Ch 11)  
> **One-sentence big idea:** Simply copying old software onto cloud servers rarely transforms a company—modernize slice by slice behind clean APIs, and actually turn the old system off when done.

---

## The Double-Bill Surprise

Oakridge Insurance spent \$4 million moving its 22-year-old policy software from its basement server room into the cloud. Executives popped champagne and declared victory: "We're a cloud company now!"

Six months later, reality hit. Adding one new discount still took four months. The app still crashed during month-end renewals. Worse, Oakridge's monthly IT bill *nearly doubled*—because they paid for giant cloud servers running 24/7 while keeping the basement server room alive for three old billing reports nobody dared to touch.

Oakridge changed *where* the old software lived, without changing *how* it worked.

---

## Why "Lift-and-Shift" Alone Rarely Transforms a Company

A **legacy system** is simply older, tightly tangled software that still runs vital parts of your business. Think of a 20-year-old house where the kitchen light switch accidentally turns off the garage outlet. It works—until you try to remodel.

When leaders rush to the cloud, they often pick **lift-and-shift** (also called *Rehost*): copying that old software as-is onto rented cloud machines.

Think of lift-and-shift like moving a noisy, leaking refrigerator from your basement into a shiny new apartment. You changed the address, not the fridge. It still leaks, still burns electricity all night, and still breaks when overloaded.

Lift-and-shift *is* useful in one narrow case: escaping an expiring data-center lease quickly. Just never mistake moving the box for modernizing the business.

| Modernization Path | Everyday Analogy | Speed | Real Business Payoff |
|---|---|---|---|
| **Retire** | Throw out junk before moving | Fast | Instant savings; zero upkeep |
| **Lift-and-Shift (Rehost)** | Move old fridge to new house | Fast | Exits data center; little agility gain |
| **Replatform** | Swap old boiler for managed heating | Medium | Less server babysitting; moderate savings |
| **Refactor (Modernize)** | Remodel kitchen for modern cooking | Gradual | Faster features, auto-scaling, real agility |

---

## Modernizing Slice by Slice: APIs and the Strangler Fig

Once leaders realize lift-and-shift is not enough, they often swing to the opposite extreme: the **Big Bang Rewrite**. They hire 50 engineers to rebuild the entire 20-year-old system from scratch over three years, promising to flip one giant switch on launch day.

Big Bang Rewrites fail almost every time. Why? While you spend three years building in a dark tunnel, competitors launch new products, laws change, and your business outgrows the blueprint before launch day arrives.

```mermaid
flowchart LR
    subgraph BigBang["Big Bang Rewrite (High Crash Risk)"]
        BB1["Year 1: Build"] --> BB2["Year 2: Build"] --> BB3["Year 3: Flip Switch & Pray"]
    end
    subgraph Strangler["Strangler Fig (Slice by Slice)"]
        SF1["Month 2: Quotes Live"] --> SF2["Month 5: Claims Live"] --> SF3["Month 9: Billing Live & Old Off"]
    end
```

The proven alternative combines two plain ideas:

1. **APIs (Application Programming Interfaces):** Think of an **API** as a clean restaurant order window. Waiters do not walk into the kitchen to stir soup; they slide a standard ticket through the window and get a dish back. Putting clean APIs in front of old software lets new mobile apps talk to it safely without untangling twenty years of messy code overnight.
2. **The Strangler Fig Pattern:** Named by architect Martin Fowler after a tropical fig tree that grows gradually around an old tree until it stands on its own. Instead of shutting down your legacy system, place a smart **API Gateway (traffic router)** in front of it and replace *one business slice at a time*.

```mermaid
flowchart TD
    U["Customers & Staff Apps"] --> GW["API Gateway (Smart Traffic Router)"]
    GW -->|"/quotes (Migrated)"| N1["New Cloud Quote Service"]
    GW -->|"/claims (Migrated)"| N2["New Cloud Claims Service"]
    GW -->|"/billing (Still Old)"| L["Legacy Monolith (Shrinking Slice by Slice)"]
```

Every few weeks, one more slice moves to clean cloud software. Customers see improvements right away, risk stays tiny, and if a new slice misbehaves, the router flips traffic back in seconds.

---

## Turning Off Legacy Systems (Escaping the Double-Bubble)

Here is the silent budget killer of digital transformation: **never finishing the last 5%**.

Teams celebrate migrating 95% of traffic to the cloud, then rush off to the next shiny project. Meanwhile, two dusty reports and one rare customer tier still rely on the old mainframe. Because you cannot unplug it, you pay for *both* worlds at once—a trap called the **double-bubble cost**.

Think of renting a brand-new apartment while still paying the mortgage on your old house for two years just because your winter coats are sitting in the attic.

```mermaid
flowchart LR
    S1["100% Traffic on Cloud"] --> S2["Read-Only Archive (30 Days)"]
    S2 --> S3["Cancel Legacy Licenses"]
    S3 --> S4["Power Off Old Servers"]
    S4 --> S5["Savings Unlocked"]
```

Follow three simple decommissioning rules:
- **Tie "done" to shutdown:** A migration is not complete when the new app launches—it is complete when the old server is powered off and its license is cancelled.
- **Archive, don't run:** Export old tax or legal records to cheap read-only cloud storage instead of paying six figures a year to keep an antique database spinning.
- **Right-size cloud machines:** Cloud is like a hotel electric bill—turn off test servers at night and let production scale down during quiet hours, or cloud costs will beat your old server room.

---

## Easy way to remember this

- **Lift-and-shift ≠ transformation:** Moving a leaky fridge to a new apartment gives you a leaky fridge with a new address.
- **API = restaurant order window:** Hide old kitchen clutter behind clean, standard tickets.
- **Strangler Fig beats Big Bang:** Replace one slice at a time behind a traffic router so value ships every month with tiny risk.
- **No shutdown, no savings:** Always power off the old box and cancel its licenses to escape the **double-bubble** bill.

---

## Hands-On Labs

### Lab A — Strangler Fig Traffic Router Simulator

This script simulates an API Gateway migrating four business slices (`/quotes`, `/claims`, `/billing`, `/reports`) from a legacy system to cloud services wave by wave, proving zero downtime and detecting the exact moment the legacy box can be safely powered off.

```python
# Lab A: Strangler Fig API router migrating slices safely to zero legacy traffic
from dataclasses import dataclass


@dataclass
class RouteLog:
    wave: int
    cloud_hits: int
    legacy_hits: int
    ready_to_decommission: bool


class StranglerGateway:
    def __init__(self, migrated_routes: set[str]) -> None:
        self.migrated_routes = migrated_routes

    def route(self, endpoint: str) -> str:
        """Send migrated endpoints to cloud; keep the rest safely on legacy."""
        if endpoint in self.migrated_routes:
            return f"cloud:{endpoint}"
        return f"legacy:{endpoint}"


def run_wave(wave_num: int, migrated: set[str], traffic: list[str]) -> RouteLog:
    gw = StranglerGateway(migrated)
    cloud_hits = 0
    legacy_hits = 0

    for ep in traffic:
        target = gw.route(ep)
        if target.startswith("cloud:"):
            cloud_hits += 1
        else:
            legacy_hits += 1

    return RouteLog(
        wave=wave_num,
        cloud_hits=cloud_hits,
        legacy_hits=legacy_hits,
        ready_to_decommission=(legacy_hits == 0),
    )


if __name__ == "__main__":
    daily_traffic = ["/quotes", "/quotes", "/claims", "/billing", "/reports"] * 10
    waves = [
        (1, set()),
        (2, {"/quotes"}),
        (3, {"/quotes", "/claims", "/billing"}),
        (4, {"/quotes", "/claims", "/billing", "/reports"}),
    ]

    logs = [run_wave(num, routes, daily_traffic) for num, routes in waves]
    for log in logs:
        print(
            f"Wave {log.wave} | cloud={log.cloud_hits:2d} | legacy={log.legacy_hits:2d} "
            f"| decommission_legacy={log.ready_to_decommission}"
        )

    assert logs[0].legacy_hits == 50 and not logs[0].ready_to_decommission
    assert logs[1].cloud_hits == 20 and logs[1].legacy_hits == 30
    assert logs[2].legacy_hits == 10 and not logs[2].ready_to_decommission
    assert logs[3].cloud_hits == 50 and logs[3].ready_to_decommission
    print("Lab A: PASS")
```

**What just happened:** The gateway kept 100% of requests working across all four waves while shifting slices smoothly from legacy to cloud. Even when only `/reports` remained in Wave 3, the check clearly blocked shutdown—until Wave 4 reached zero legacy hits and unlocked decommissioning.

**Three quick practice ideas:**
1. Add a `canary_pct` (e.g., send only 10% of `/claims` traffic to cloud first) to test new slices safely.
2. Add a simulated cloud error flag that automatically falls back to `legacy` if a new service fails.
3. Track latency per wave (e.g., legacy = 400 ms, cloud = 40 ms) and print average response speedup.

---

### Lab B — Cloud Double-Bubble Cost Calculator

This script compares 24-month IT spend across three choices: (1) staying on legacy, (2) lift-and-shift where legacy is never shut down (double-bubble), and (3) Strangler Fig with cloud auto-scaling and clean decommissioning in Month 10.

```python
# Lab B: Compare 24-month cost of double-bubble vs. disciplined decommissioning
def simulate_24_month_cost(strategy: str) -> int:
    """Return total 24-month cost in USD."""
    total = 0

    for month in range(1, 25):
        if strategy == "stay_legacy":
            # Old servers + pricey support licenses grow slightly every year
            total += 50_000
        elif strategy == "double_bubble":
            # Moved to oversized 24/7 cloud VMs AND forgot to shut off legacy!
            legacy_cost = 45_000
            cloud_cost = 40_000
            total += legacy_cost + cloud_cost
        elif strategy == "strangler_clean":
            # Months 1-9: temporary overlap while migrating slices
            # Month 10+: legacy turned off; cloud auto-scales down at night
            if month <= 9:
                legacy_cost = 50_000 - (month * 2_000)
                cloud_cost = 8_000 + (month * 2_000)
                total += legacy_cost + cloud_cost
            else:
                archive_storage = 500
                autoscaled_cloud = 24_000
                total += archive_storage + autoscaled_cloud
        else:
            raise ValueError(f"Unknown strategy: {strategy}")

    return total


if __name__ == "__main__":
    stay = simulate_24_month_cost("stay_legacy")
    bubble = simulate_24_month_cost("double_bubble")
    clean = simulate_24_month_cost("strangler_clean")

    print(f"Stay on legacy (24m):      ${stay:>10,}")
    print(f"Double-bubble trap (24m):  ${bubble:>10,}")
    print(f"Strangler + shutdown (24m):${clean:>10,}")

    savings_vs_bubble = (bubble - clean) / bubble * 100
    print(f"Savings vs double-bubble:  {savings_vs_bubble:.1f}%")

    # Double-bubble blows up the budget; shutting down legacy unlocks huge savings
    assert bubble > stay * 1.5
    assert clean < stay
    assert savings_vs_bubble > 50.0
    print("Lab B: PASS")
```

**What just happened:** Leaving the legacy platform running alongside 24/7 cloud servers drove 24-month costs to \$2.04M (nearly double doing nothing). Migrating cleanly and shutting down legacy in Month 10 cut total 24-month spend to \$890k—saving over 56% versus the double-bubble trap.

**Three quick practice ideas:**
1. Delay legacy shutdown from Month 10 to Month 18 and measure the exact dollar cost of procrastination.
2. Add a one-time \$150,000 migration engineering budget to `strangler_clean` and calculate the break-even month.
3. Model a `weekend_shutdown_discount` for non-production cloud environments to quantify FinOps savings.

---

## Plain-English Review & Interview Q&A

**Q1. Why isn't "lift-and-shift" enough for digital transformation?**  
Lift-and-shift only changes where your old software runs, not how it is built. Slow release cycles, brittle code, and crashes move right into the cloud with you—often at a higher monthly bill.

**Q2. How would you explain the Strangler Fig approach to a non-technical executive?**  
Instead of tearing down our old store and closing for two years to rebuild, we remodel one aisle at a time while customers keep shopping. Every couple of months, a new aisle opens with zero shutdown risk.

**Q3. What role do APIs play in legacy modernization?**  
APIs act like a clean order window in front of messy old systems. New mobile apps and partners talk to the clean API, which lets engineers swap out the old engine behind the curtain without breaking anyone's app.

**Q4. Why do companies' IT bills sometimes *increase* after moving to the cloud?**  
Two main reasons: leaving cloud servers sized for peak traffic 24/7 instead of auto-scaling, and failing to turn off the old legacy servers ("double-bubble" spending).

**Q5. When does a "Big Bang Rewrite" actually make sense?**  
Only when a system is tiny, isolated, and cheap to rebuild in a few weeks. For large, mission-critical core systems with decades of hidden business rules, slice-by-slice modernization is far safer.

---

## 30-second chapter cheat sheet

- **Lift-and-shift is relocation, not transformation:** Old habits and slow code follow you to the cloud.
- **Skip the Big Bang:** Multi-year full rewrites usually stall before delivering value.
- **Use APIs + Strangler Fig:** Place a traffic router in front of legacy and modernize one business slice at a time.
- **Finish the last 5%:** Archive old data, cancel legacy licenses, and power off old boxes to avoid the **double-bubble** cost trap.
- **Scale smartly:** Cloud saves money only when workloads scale down during quiet hours.

---

**Next chapter — Becoming a Data-Driven Business.**  
Now that your core systems are modernizing cleanly in the cloud, let's fix what flows through them—turning dirty, siloed spreadsheets and month-old slide decks into trusted, real-time frontline decisions.

---

## Technical References

1. Martin Fowler, *Strangler Fig Application* — https://martinfowler.com/bliki/StranglerFigApplication.html
2. Microsoft Azure Architecture Center, *Strangler Fig Pattern* — https://learn.microsoft.com/en-us/azure/architecture/patterns/strangler-fig
3. AWS Prescriptive Guidance, *Migration Strategies (The 7 Rs)* — https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html
4. Google Cloud Architecture Center, *Migrating to Google Cloud: Getting Started* — https://cloud.google.com/architecture/migration-to-google-cloud-getting-started
5. FinOps Foundation, *FinOps Framework Overview* — https://www.finops.org/framework/
