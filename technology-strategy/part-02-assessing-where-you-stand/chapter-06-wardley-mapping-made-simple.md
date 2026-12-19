# Chapter 6 — Wardley Mapping Made Simple

*Technology Strategy: From Zero to Expert · Part 2 — Assessing Where You Stand Today*  
**Bhawani Shanker**

> **Where we are:** Step 6 of 24 · Part 2 (Diagnosis) · Previously: Auditing Your Current Tech Landscape Honestly (Ch 5) · Now: Mapping what users need and how mature each tech piece is · Next: Tracking Market Tech Without Falling for Hype (Ch 7)  
> **One-sentence big idea:** A Wardley Map puts what customers care about on one axis and how mature each tech piece is on the other—so you stop custom-building electricity and spend engineers only where it truly wins business.

---

## The coffee shop that built its own power plant

Imagine a beloved neighborhood coffee shop famous for its secret cold-brew recipe and lightning-fast mobile ordering. Business is booming, so the owner hires five talented engineers to help the chain grow from 10 stores to 100.

Six months later, a rival chain steals half their morning commuters. Why? While the rival launched a smart loyalty app, our coffee shop's five engineers spent the entire winter hand-building a custom payment system, a custom email server, and custom server-monitoring software from scratch.

They were running a coffee shop—yet spending all their brainpower trying to build their own **electric power plant**.

Most tech teams make this exact mistake every single year. They pour precious engineering talent into reinventing boring plumbing while starving the one or two special features customers actually pay for. **Wardley Mapping**—invented by strategist **Simon Wardley**—is the simplest picture ever created to stop that waste.

---

## Why normal architecture diagrams are not maps

Walk into any tech office and you will see whiteboards covered in boxes and arrows: `Web App -> API -> Database -> Auth`. Those diagrams are useful for wiring systems together, **but they are not maps**.

Think about a real hiking map versus a scribbled list of city names connected by lines. A real map has **position** and **movement**: it tells you where north is, how far apart towns sit, and which way the river flows.

A **Wardley Map** gives your tech strategy two simple directions:

1. **Up and Down — The Value Chain (Visibility):** Start with the **User** at the very top. Everything the user directly touches sits near the top; everything hidden underneath to make it work sits lower down.
2. **Left to Right — Evolution (Maturity):** How new and weird is each piece, versus how boring and standard is it?

---

## The 4 stages of evolution (left to right)

Every technology in history marches slowly from **left to right** across four plain stages—just like electricity went from Benjamin Franklin's kite to a wall outlet you never think about.

```mermaid
flowchart LR
    G["1. Genesis (Brand New & Experimental)"] --> C["2. Custom (Hand-Built & Pricey)"]
    C --> P["3. Product (Off-the-Shelf & Packaged)"]
    P --> U["4. Commodity / Utility (Boring & Pay-Per-Use)"]
```

Here is how to spot each stage in ten seconds:

| Evolution Stage | Plain Meaning | Everyday Analogy | Real Tech Example | Smart Strategy Move |
|---|---|---|---|---|
| **1. Genesis** | Brand new, uncertain, constantly changing | First homemade electric car in a garage | A novel AI pricing model unique to your data | **Experiment small** with in-house explorers |
| **2. Custom** | Hand-built for one company; rare experts needed | A bespoke hand-tailored wedding suit | Your signature recommendation engine or workflow | **Build in-house** *only* if it beats rivals |
| **3. Product** | Packaged tools sold by competing vendors | Buying a sharp jacket off the store rack | Stripe payments, Salesforce CRM, GitHub | **Buy or subscribe**—stop hand-coding it |
| **4. Commodity / Utility** | Standardized, invisible, billed by the drop | Tap water or city wall-outlet electricity | Cloud servers, object storage, email delivery | **Rent as a utility**—never build your own |

Notice the big secret of tech strategy: **everything naturally slides to the right over time**. Twenty years ago, running your own web servers was **Custom** work that needed specialists. Today, cloud compute is a **Commodity** you rent by the second. Companies that cling to custom-building yesterday's magic get crushed by nimble rivals who rent the plumbing and focus on the top.

---

## Drawing your first Wardley Map in 20 minutes

You do not need fancy software to make a Wardley Map—a whiteboard or a sheet of printer paper works great. Just follow **four simple steps**:

1. **Put the User at the top:** Who are we serving? (Example: *Morning Coffee Commuter*.)
2. **List their need and trace downward:** What do they need, and what does *that* depend on? (Cup of Coffee → Mobile Pre-Order → Secret Taste Matcher → Payments → Cloud Hosting → Electricity.)
3. **Slide each piece left or right:** Place brand-new differentiators on the left (**Genesis / Custom**) and standard plumbing on the right (**Product / Commodity**).
4. **Circle the mismatches:** Are your engineers custom-building anything sitting on the right half? That is instant strategic waste!

```mermaid
flowchart TD
    U["User: Morning Commuter (Top of Value Chain)"] --> M["Mobile Pre-Order App (Product / Custom)"]
    U --> T["Secret Taste Matcher (Genesis -> BUILD HERE!)"]
    M --> P["Card Payments (Product -> BUY / STRIPE)"]
    M --> N["Push Alerts & Email (Commodity -> RENT)"]
    T --> D["Cloud Database (Commodity -> RENT)"]
    P --> C["Cloud Compute (Commodity -> RENT)"]
    D --> C
    C --> E["Electricity (Commodity -> PLUG IN!)"]
```

Look how clear the decision becomes the moment you see that picture. You **build** the Secret Taste Matcher because no vendor can sell your secret sauce. You **buy** Payments and **rent** Cloud Compute, Email, and Electricity so your best engineers spend 80% of their week delighting commuters instead of babysitting plumbing.

### Two classic mistakes Wardley Maps catch immediately

- **Over-building the right side:** Writing your own login system, custom email sender, or custom ticketing tool when great **Product/Commodity** services cost \$50 a month.
- **Trying to buy the left side:** Asking a software vendor to sell you an "off-the-shelf" breakthrough that makes you uniquely better than competitors. If any competitor can swipe a credit card and buy the exact same feature, it is **not** your competitive advantage!

---

## Easy way to remember this

Keep three short memory hooks handy:

- **Top-to-Bottom = Value Chain:** User at the top, invisible plumbing at the bottom.
- **Left-to-Right = G-C-P-C:** **G**enesis → **C**ustom → **P**roduct → **C**ommodity/Utility.
- **The Power-Plant Rule:** **Build on the left** where you stand out; **buy or rent on the right** so you never build your own electricity.

---

## Hands-on Python labs

Both scripts use only the Python 3 standard library. Run them to draw an ASCII Wardley Map that flags strategy misfits and calculates how much engineering power you recover by stopping custom plumbing.

### Lab A — ASCII Wardley Map & Strategy Misfit Detector

This script maps a company's components across **Visibility (Top-to-Bottom)** and **Evolution (Left-to-Right)**, then flags any component being built when it should be bought/rented (or vice versa).

```python
# Lab A: Plot a simple Wardley Map and catch Build-vs-Rent strategy misfits

STAGES = ("Genesis", "Custom", "Product", "Commodity")
RECOMMENDED = {
    "Genesis": "build_in_house",
    "Custom": "build_in_house",
    "Product": "buy_product",
    "Commodity": "rent_utility",
}


def audit_wardley_components(components: list[dict]) -> list[tuple[str, str, str]]:
    """Print an ASCII Wardley Map (high visibility at top) and return misfits."""
    # Sort from highest user visibility (top) to lowest plumbing (bottom)
    ordered = sorted(components, key=lambda c: -c["visibility"])
    print(f"{'Component (Top=User)':24s} | {'Genesis':9s} | {'Custom':9s} | {'Product':9s} | {'Commodity':9s} | Current")
    print("-" * 88)

    misfits = []
    for item in ordered:
        stage = item["stage"]
        cells = ["   [X]   " if s == stage else "    .    " for s in STAGES]
        row = " | ".join(cells)
        print(f"{item['name']:24s} | {row} | {item['current']}")

        expected = RECOMMENDED[stage]
        if item["current"] != expected:
            misfits.append((item["name"], item["current"], expected))
    return misfits


def main() -> None:
    coffee_chain_stack = [
        {"name": "Secret Taste Matcher", "visibility": 95, "stage": "Genesis", "current": "build_in_house"},
        {"name": "Mobile Order App", "visibility": 90, "stage": "Custom", "current": "build_in_house"},
        {"name": "Card Payments", "visibility": 65, "stage": "Product", "current": "build_in_house"},
        {"name": "Email & SMS Alerts", "visibility": 50, "stage": "Commodity", "current": "build_in_house"},
        {"name": "Server Monitoring", "visibility": 25, "stage": "Product", "current": "build_in_house"},
        {"name": "Cloud Servers", "visibility": 15, "stage": "Commodity", "current": "rent_utility"},
    ]

    misfits = audit_wardley_components(coffee_chain_stack)
    print("\nStrategy Misfits Flagged:")
    for name, cur, rec in misfits:
        print(f"  - {name}: currently '{cur}' -> switch to '{rec}'")

    assert [m[0] for m in misfits] == ["Card Payments", "Email & SMS Alerts", "Server Monitoring"]
    print("Lab A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** In one clean glance, the ASCII Wardley Map exposes three right-hand components (`Card Payments`, `Email & SMS Alerts`, `Server Monitoring`) that are mistakenly being custom-built instead of bought or rented.

### Lab B — Engineering Focus Reallocator (Stop Building Electricity!)

This script measures how many engineer-months per year a team burns custom-building Commodity/Product plumbing—and shows how much budget and engineering focus shifts back to differentiating work once you move right-side pieces to vendors.

```python
# Lab B: Calculate engineering capacity freed by buying Products & renting Commodities

def reallocate_focus(components: list[dict], eng_month_cost_k: int) -> dict[str, int]:
    """Compare custom-building right-side plumbing vs. buying/renting it."""
    before_eng_months_diff = 0
    before_eng_months_plumbing = 0
    after_eng_months_plumbing = 0
    vendor_annual_k = 0

    for comp in components:
        if comp["stage"] in ("Genesis", "Custom"):
            before_eng_months_diff += comp["build_eng_months"]
        else:
            before_eng_months_plumbing += comp["build_eng_months"]
            after_eng_months_plumbing += comp["rent_eng_months"]
            vendor_annual_k += comp["vendor_annual_k"]

    freed_eng_months = before_eng_months_plumbing - after_eng_months_plumbing
    before_plumbing_cost_k = before_eng_months_plumbing * eng_month_cost_k
    after_plumbing_cost_k = (after_eng_months_plumbing * eng_month_cost_k) + vendor_annual_k
    net_savings_k = before_plumbing_cost_k - after_plumbing_cost_k

    return {
        "before_diff_months": before_eng_months_diff,
        "after_diff_months": before_eng_months_diff + freed_eng_months,
        "freed_eng_months": freed_eng_months,
        "net_savings_k": net_savings_k,
    }


def main() -> None:
    components = [
        {"name": "Secret Taste Matcher", "stage": "Genesis", "build_eng_months": 14, "rent_eng_months": 14, "vendor_annual_k": 0},
        {"name": "Mobile Order App", "stage": "Custom", "build_eng_months": 18, "rent_eng_months": 18, "vendor_annual_k": 0},
        {"name": "Card Payments", "stage": "Product", "build_eng_months": 16, "rent_eng_months": 2, "vendor_annual_k": 45},
        {"name": "Email & SMS Alerts", "stage": "Commodity", "build_eng_months": 8, "rent_eng_months": 1, "vendor_annual_k": 15},
        {"name": "Server Monitoring", "stage": "Product", "build_eng_months": 10, "rent_eng_months": 1, "vendor_annual_k": 25},
    ]

    result = reallocate_focus(components, eng_month_cost_k=15)
    print(f"Differentiating focus BEFORE: {result['before_diff_months']} eng-months/yr")
    print(f"Differentiating focus AFTER:  {result['after_diff_months']} eng-months/yr (+{result['freed_eng_months']} freed!)")
    print(f"Annual net cash savings:      ${result['net_savings_k']}k/yr (after paying vendors)")

    assert result["before_diff_months"] == 32
    assert result["freed_eng_months"] == 30
    assert result["after_diff_months"] == 62
    assert result["net_savings_k"] == 365
    print("Lab B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Even *after* paying \$85k/year in vendor bills, stopping custom work on three right-side components saves **\$365k/year** and nearly **doubles** the engineering time aimed at true customer differentiation (from 32 to 62 engineer-months!).

### Try it yourself (3 quick practice ideas)

1. In Lab A, add a component at `Genesis` that a manager mistakenly tried to `buy_product` (e.g., `"Unique AI Pricing"`), and verify the detector flags it as a misfit.
2. In Lab B, simulate **evolution drift**: move `"Mobile Order App"` from `Custom` to `Product` two years from now and see how much more engineering time opens up for your next big bet.
3. Draw a 7-box Wardley Map on a single sticky note for a business you know well (a gym, clinic, or online shop) and circle one thing they should stop building by hand.

---

## Plain-English Q&As

**Q1: How is a Wardley Map different from a normal system architecture diagram?**  
An architecture diagram only shows what connects to what—like a subway map with no compass. A Wardley Map anchors everything to the **User** at the top and places every piece along **Evolution** from left to right, so you immediately see what to build versus rent.

**Q2: What if my team disagrees on whether a piece is Custom or Product?**  
That disagreement is pure gold! Putting it on a whiteboard forces a calm, fact-based chat: *"Are five vendors already selling this cleanly off the shelf?"* If yes, it is a Product—even if your team loves tinkering with it.

**Q3: Does every company map the same technology in the exact same column?**  
Almost always, yes—evolution is driven by the **whole market**, not just your company. Payment processing is a Product/Commodity across the entire world, even if your company still happens to run a custom-built payment script from 2014.

**Q4: What happens when something we custom-built evolves into a Commodity?**  
You celebrate the years of advantage it gave you, and then **plan a graceful handoff** to a standard product or utility. Holding onto old custom plumbing after the market turns it into a utility creates heavy tech debt and slows you down.

**Q5: Can non-engineers help draw a Wardley Map?**  
Absolutely—in fact, they *should*! Product managers, sales leads, and support staff know the **top of the Value Chain** (what customers actually care about) better than anyone else.

---

## 30-second chapter cheat sheet

- **Anchor on the user:** Draw the Value Chain top-to-bottom from real customer needs down to hidden plumbing.
- **Plot evolution left-to-right (G-C-P-C):** Genesis, Custom, Product, Commodity/Utility.
- **Stop building electricity:** Buy **Products** and rent **Commodities** so your best people stay focused on **Genesis/Custom** bets that win customers.
- **Respect movement:** Everything slides left-to-right over time; review your map once a year so yesterday's advantage does not become tomorrow's anchor.
- **Use maps to spark alignment:** A 20-minute whiteboard map ends weeks of circular build-vs-buy arguments.

**Next chapter — Tracking Market Tech Without Falling for Hype.** Once your Wardley Map shows where your stack stands today, Chapter 7 shows you how to scan shiny new market trends—like AI agents, new databases, and flashy frameworks—without blowing your budget on conference buzzwords.

---

## Technical References

1. Simon Wardley, *Wardley Maps: Topographical Intelligence in Business* (Creative Commons book): https://medium.com/wardleymaps
2. Learn Wardley Mapping, *Interactive Guide to Wardley Mapping*: https://learnwardleymapping.com/
3. OnlineWardleyMaps, *Free Browser-Based Wardley Mapping Tool*: https://onlinewardleymaps.com/
4. Leading Edge Forum (Simon Wardley), *On Being Lost / Value Chain & Evolution*: https://blog.gardeviance.org/
5. Thoughtworks Insights, *Using Wardley Maps to Drive Technology Strategy*: https://www.thoughtworks.com/insights/blog/architecture/demystifying-wardley-mapping
