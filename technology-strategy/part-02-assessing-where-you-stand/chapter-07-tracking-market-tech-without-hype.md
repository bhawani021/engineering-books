# Chapter 7 — Tracking Market Tech Without Falling for Hype

*Technology Strategy: From Zero to Expert · Part 2 — Assessing Where You Stand Today*  
**Bhawani Shanker**

> **Where we are:** Step 7 of 24 · Part 2 (Diagnosis) · Previously: Wardley Mapping Made Simple (Ch 6) · Now: Separating real technology shifts from shiny market hype · Next: Finding the One Binding Constraint (Ch 8)  
> **One-sentence big idea:** Real technology shifts deserve attention, but betting your business at the peak of hype wrecks teams—use a Tech Radar and Dan McKinley's "innovation tokens" to keep plumbing boring and spend risk only where it wins customers.

---

## The conference keynote hangover

Every autumn, the VP of Engineering at a 120-person retail company flew home from a big tech conference buzzing with excitement. After watching three slick stage demos, he kicked off a bold Q4 rewrite using a brand-new programming language, a hyped distributed database, and a bleeding-edge orchestration framework—all at the exact same time.

Six months later, the team had shipped **zero** new features for shoppers. Half of engineering was stuck filing bug reports against version 0.4 open-source libraries, and nobody knew why checkout slowed down every Friday night.

Think of market tech hype like walking into a glossy kitchen-gadget shop after watching late-night infomercials. Buying a \$400 Wi-Fi egg-peeler, an automated garlic laser, and a futuristic soup robot feels thrilling at the register—until your counter is buried in clutter and dinner still takes twice as long to cook.

Good tech strategists do not ignore new technology, and they do not chase every buzzword either. They use **three simple filters** to separate lasting breakthroughs from expensive toys.

---

## Filter 1: The Gartner Hype Cycle (spotting the emotional rollercoaster)

Almost every new technology—from cloud computing to blockchain to generative AI—rides the exact same five-stage emotional rollercoaster, famous as the **Gartner Hype Cycle**.

```mermaid
flowchart LR
    S1["1. Innovation Trigger (Cool Lab Demo)"] --> S2["2. Peak of Inflated Expectations (Hype Danger Zone!)"]
    S2 --> S3["3. Trough of Disillusionment (Wait, It Broke!)"]
    S3 --> S4["4. Slope of Enlightenment (Real Patterns Emerge)"]
    S4 --> S5["5. Plateau of Productivity (Boring & Dependable)"]
```

Here is what each stop feels like in plain English:

1. **Innovation Trigger:** A clever prototype goes viral online. Early tinkerers love it, though no real business case exists yet.
2. **Peak of Inflated Expectations:** Headlines scream *"Adopt this by Friday or go bankrupt!"* Vendors slap the buzzword onto every brochure. **This is the worst moment to bet your core business.**
3. **Trough of Disillusionment:** Early buyers hit real-world bugs, surprise bills, and missing docs. Blog posts declare the tech "dead."
4. **Slope of Enlightenment:** Quiet, practical teams figure out the exact two or three jobs the tool actually does brilliantly. **This is the sweet spot for smart business adoption.**
5. **Plateau of Productivity:** The tool becomes normal, boring, and widely trusted—like HTTPS or relational databases.

Think of it like a viral fitness fad versus a proven training plan. You do not need to be the very first guinea pig at the Peak; waiting 12 to 18 months until real best practices appear on the **Slope of Enlightenment** lets someone else pay the tuition for early bugs!

---

## Filter 2: The Tech Radar (4 simple buckets)

Once you spot a promising trend, how do you stop every squad from adopting a different pet tool? You keep a simple, shared **Tech Radar**—popularized by **Thoughtworks**—that sorts every tool into **four plain rings**.

| Tech Radar Ring | Plain Rule | Allowed Scope | Innovation Token Cost | Everyday Example |
|---|---|---|---|---|
| **Adopt** | Proven, boring, default choice | Use freely in core production apps | **0 tokens** | PostgreSQL, standard REST APIs, Python |
| **Trial** | Strong promise; proven by peers | Test in **one** real, low-risk project | **1 token** | A mature new observability or AI eval tool |
| **Assess** | Interesting idea on the horizon | Read docs or build a 2-day toy demo; **no production!** | **0 tokens** (sandbox only) | Brand-new coding framework or v0.x database |
| **Hold** | Proceed with caution—do not start new work here | Either too immature/hyped OR old legacy being retired | **Blocked** | Over-hyped v0.2 tech or aging 2011 legacy bus |

Think of the Tech Radar like a restaurant menu board for engineers. **Adopt** is the daily menu everyone cooks well; **Trial** is the single chef's special being tested on Friday night; **Assess** is tasting a new spice in the back kitchen; **Hold** means *"Please stop ordering this."*

```mermaid
flowchart TD
    N["Shiny New Technology Spotted"] --> Q1{"Real Business Pain Solved?"}
    Q1 -->|"No (Just Cool Demo)"| H["HOLD (Skip for Now)"]
    Q1 -->|"Yes"| Q2{"Battle-Tested with Clear Failure Docs?"}
    Q2 -->|"No (Peak of Hype / v0.x)"| A1["ASSESS (2-Day Toy Spike Only)"]
    Q2 -->|"Yes, Emerging"| Q3{"Do We Have an Innovation Token Left?"}
    Q3 -->|"No (Budget Full)"| H2["HOLD / WAIT (Finish Current Bets First)"]
    Q3 -->|"Yes"| T["TRIAL (1 Low-Risk Real Project)"]
    Q2 -->|"Yes, Widely Boring & Proven"| AD["ADOPT (Safe Default Choice)"]
```

---

## Filter 3: Innovation Tokens ("Choose Boring Technology")

Even when a new tool sits nicely in **Trial**, adopting *five* new tools at once will still sink your team.

Staff engineer **Dan McKinley** gave the tech world one of its smartest strategic rules: **"Choose Boring Technology."** Every company only has about **three innovation tokens** to spend at any one time.

What is an **innovation token**? Imagine you are cooking a big holiday dinner for 30 guests. You can safely try **one** bold, unfamiliar main dish—say, a tricky French roast—*as long as* the mashed potatoes, salad, and bread are boring recipes you have cooked fifty times. If you try **six** brand-new recipes on the same night, dinner burns and guests go home hungry.

Boring technology is not "old" or "bad." **Boring means its failure modes are already well understood.** When PostgreSQL slows down at 3:00 a.m., ten thousand Stack Overflow answers tell you how to fix it in five minutes. When a 6-month-old hyped database crashes at 3:00 a.m., you are completely alone in the dark.

**The golden rule:** Save your **3 innovation tokens** strictly for the few places that make customers choose you over rivals (your left side on Chapter 6's Wardley Map!). Use boring, dependable **Adopt** tools for everything else.

### A 10-minute "hype immunity" test before saying yes

Before you let any shiny new tool into production, ask four blunt questions out loud in a 10-minute review:

- **What exact pain disappears?** If the answer starts with *"Someday we might scale to Google's size..."*, say no.
- **Who has run this in real production for 2+ years?** Conference demos never crash; Tuesday night traffic does.
- **What happens when it breaks at 3:00 a.m.?** Check whether clear debugging guides, backups, and hiring talent already exist.
- **Which boring tool are we replacing—and is the switch worth 1 of our 3 tokens?** If you cannot name the token you are spending, park the tool in **Assess** for six months and re-check later.

---

## Easy way to remember this

Keep three quick rules in your pocket whenever a shiny buzzword hits your inbox:

- **Skip the Peak, buy the Slope:** Wait out the Gartner Hype Peak so other companies pay the early-bug tax.
- **Sort with A-T-A-H:** **A**dopt (default), **T**rial (one safe pilot), **A**ssess (toy demo only), **H**old (not now).
- **Guard your 3 Innovation Tokens:** Keep plumbing boring; spend risk *only* where it wins real business.

---

## Hands-on Python labs

Both scripts use only the Python 3 standard library. Run them in your terminal to classify hyped tools onto a Tech Radar and enforce a strict 3-token innovation budget.

### Lab A — Hype Filter & Tech Radar Classifier

This script scores candidate market technologies using four objective signals—production maturity, clear business value, known failure-mode docs, and hype level—and places each into **Adopt, Trial, Assess, or Hold**.

```python
# Lab A: Filter market hype and assign each candidate tool to a Tech Radar ring

def classify_tech(tool: dict) -> tuple[str, str]:
    """Place a technology into Adopt, Trial, Assess, or Hold with a plain reason."""
    if not tool["solves_real_pain"]:
        return "Hold", "No clear business pain solved (shiny toy)"
    if tool["at_hype_peak"] and tool["prod_years"] < 2:
        return "Assess", "At Peak of Hype; run a 2-day sandbox spike only"
    if tool["prod_years"] >= 4 and tool["failure_docs_mature"]:
        return "Adopt", "Boring, battle-tested, and safe as a default"
    if tool["prod_years"] >= 2 and tool["failure_docs_mature"]:
        return "Trial", "On the Slope of Enlightenment; safe for 1 real pilot"
    return "Assess", "Still maturing; monitor without risking production"


def main() -> None:
    candidates = [
        {"name": "PostgreSQL", "solves_real_pain": True, "prod_years": 25, "failure_docs_mature": True, "at_hype_peak": False},
        {"name": "OpenTelemetry", "solves_real_pain": True, "prod_years": 3, "failure_docs_mature": True, "at_hype_peak": False},
        {"name": "HyperMeshDB v0.4", "solves_real_pain": True, "prod_years": 1, "failure_docs_mature": False, "at_hype_peak": True},
        {"name": "Blockchain Loyalty", "solves_real_pain": False, "prod_years": 6, "failure_docs_mature": True, "at_hype_peak": False},
    ]

    placements = {}
    print(f"{'Technology':20s} | {'Ring':8s} | Plain Reason")
    print("-" * 74)
    for item in candidates:
        ring, reason = classify_tech(item)
        placements[item["name"]] = ring
        print(f"{item['name']:20s} | {ring:8s} | {reason}")

    assert placements == {
        "PostgreSQL": "Adopt",
        "OpenTelemetry": "Trial",
        "HyperMeshDB v0.4": "Assess",
        "Blockchain Loyalty": "Hold",
    }
    print("\nLab A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Instead of arguing over keynote hype, four simple questions immediately park `HyperMeshDB v0.4` safely in **Assess**, reject `Blockchain Loyalty` as **Hold**, approve `OpenTelemetry` for a single **Trial**, and keep `PostgreSQL` as **Adopt**.

### Lab B — Dan McKinley's Innovation Token Budget Checker

This script checks a proposed project architecture against a **3-token innovation budget** and warns you if tokens are wasted on boring plumbing instead of true customer differentiators.

```python
# Lab B: Enforce the 3-Innovation-Token rule and flag tokens wasted on plumbing

def evaluate_stack(stack: list[dict], max_tokens: int = 3) -> dict:
    """Count spent innovation tokens and detect tokens spent on non-differentiators."""
    spent = 0
    wasted_on_plumbing = []
    smart_bets = []

    for choice in stack:
        tokens = 0 if choice["boring"] else 1
        spent += tokens
        if tokens > 0:
            if choice["differentiator"]:
                smart_bets.append(choice["area"])
            else:
                wasted_on_plumbing.append(choice["area"])

    status = "APPROVED" if (spent <= max_tokens and not wasted_on_plumbing) else "REWORK NEEDED"
    return {
        "spent": spent,
        "over_budget": spent > max_tokens,
        "smart_bets": smart_bets,
        "wasted_on_plumbing": wasted_on_plumbing,
        "status": status,
    }


def main() -> None:
    # Proposal 1: Conference-hangover stack (too many shiny tools on boring plumbing!)
    hype_proposal = [
        {"area": "Primary Database", "tool": "HyperMeshDB v0.4", "boring": False, "differentiator": False},
        {"area": "Message Queue", "tool": "BrandNewBus", "boring": False, "differentiator": False},
        {"area": "Backend Language", "tool": "ShinyLang", "boring": False, "differentiator": False},
        {"area": "AI Fit Recommender", "tool": "Custom ML Model", "boring": False, "differentiator": True},
    ]

    # Proposal 2: Boring plumbing + 1 focused innovation token where customers feel it
    disciplined_proposal = [
        {"area": "Primary Database", "tool": "PostgreSQL", "boring": True, "differentiator": False},
        {"area": "Message Queue", "tool": "Managed SQS", "boring": True, "differentiator": False},
        {"area": "Backend Language", "tool": "Python", "boring": True, "differentiator": False},
        {"area": "AI Fit Recommender", "tool": "Custom ML Model", "boring": False, "differentiator": True},
    ]

    r1 = evaluate_stack(hype_proposal)
    r2 = evaluate_stack(disciplined_proposal)
    print(f"Hype Proposal:        {r1['spent']}/3 tokens -> {r1['status']} (Wasted on: {r1['wasted_on_plumbing']})")
    print(f"Disciplined Proposal: {r2['spent']}/3 tokens -> {r2['status']} (Smart bets: {r2['smart_bets']})")

    assert r1["over_budget"] is True
    assert r1["wasted_on_plumbing"] == ["Primary Database", "Message Queue", "Backend Language"]
    assert r2["status"] == "APPROVED" and r2["spent"] == 1
    print("Lab B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** The conference-hangover plan burns **4 tokens**—three of them wasted on plumbing customers never see. Swapping back to boring plumbing frees up capacity while still spending **1 focused token** on the AI Fit Recommender that actually grows sales.

### Try it yourself (3 quick practice ideas)

1. In Lab A, add a rule that automatically places any tool with `"vendor_going_end_of_life": True` into **Hold** (remember, Hold catches both over-hyped babies *and* aging dinosaurs).
2. In Lab B, give brand-new **v0.x** tools a cost of **2 innovation tokens** instead of 1, and see how fast an architecture blows past its budget.
3. List the top 8 technologies your team uses today and sort each one into **Adopt, Trial, Assess, or Hold**—notice how many innovation tokens you are secretly spending right now!

---

## Plain-English Q&As

**Q1: If we mostly choose "boring technology," won't our best engineers get bored and quit?**  
Great engineers do not crave debugging broken version 0.3 databases at midnight—they crave solving **meaningful business problems** and shipping work that customers love. Boring plumbing lets them spend their creativity on the exciting top-of-stack features that truly matter.

**Q2: How do I know if a shiny new trend is a real shift (like cloud or AI) vs. passing hype?**  
Look for **two signals**: real paying customers solving an expensive everyday pain (not just vendor demos), and a growing set of honest articles explaining the tool's **limitations and failure modes**. When only hype brochures exist, keep it in **Assess**.

**Q3: How often should a company update its Tech Radar?**  
Twice a year (every 6 months) is the sweet spot. Updating weekly causes whiplash; updating once every five years lets teams silently drift into chaos.

**Q4: What happens when a "Trial" technology succeeds on its pilot project?**  
You write down what broke, how to monitor it, and how to run it safely—then promote it to **Adopt** and earn your innovation token back for the next big bet!

**Q5: Can a tiny 5-person startup afford more innovation tokens than a big bank?**  
Actually, small startups have *fewer* spare hours to babysit broken infrastructure! Even fast-moving startups win by using boring databases and cloud defaults so they can spend their 1 or 2 precious tokens purely on their breakthrough product idea.

---

## 30-second chapter cheat sheet

- **Ride the Slope, skip the Peak:** Use the **Gartner Hype Cycle** to avoid betting core systems during peak buzzword fever.
- **Sort tools with a Tech Radar (A-T-A-H):** **Adopt** (default), **Trial** (one safe pilot), **Assess** (toy experiment), **Hold** (do not start new work).
- **Choose Boring Technology:** Boring tools have known failure modes and fast fixes at 3:00 a.m.
- **Respect your 3 Innovation Tokens:** Spend novelty *only* on the few differentiating problems that beat competitors.
- **Review twice a year:** Keep your radar fresh so new winners graduate to Adopt and dead tools retire to Hold.

**Next chapter — Finding the One Binding Constraint.** Now that you know how to inspect your stack, map what matters, and filter market noise, Chapter 8 wraps up Part 2 by showing you how to pinpoint the **single bottleneck** choking business growth—so every dollar of your strategy lands where it actually counts.

---

## Technical References

1. Dan McKinley, *Choose Boring Technology*: https://boringtechnology.club/
2. Thoughtworks, *Technology Radar (Adopt, Trial, Assess, Hold)*: https://www.thoughtworks.com/radar
3. Gartner, *Gartner Hype Cycle Research Methodology*: https://www.gartner.com/en/research/methodologies/gartner-hype-cycle
4. Will Larson, *An Elegant Puzzle / Writing an Engineering Strategy*: https://lethain.com/eng-strategies/
5. Martin Fowler, *Radar FAQ & Technology Strategy Notes*: https://martinfowler.com/articles/radar-faq.html
