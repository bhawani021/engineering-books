# Chapter 13 — Moving from Projects to Products

*Digital Transformation: From Zero to Expert · Part 4 — People, Culture, and New Ways of Working*  
**Bhawani Shanker**

> **Where we are:** Step 13 of 24 · Part 4 (People & Culture) · Previously: Modernizing tech, data, and AI foundations (Part 3) · Now: Moving from temporary projects to lasting product teams · Next: Change Management in Plain English  
> **One-sentence big idea:** Software is never "finished" like a bridge — stop funding temporary project teams that hand off broken tools and vanish, and instead fund permanent product teams that own a customer journey from start to finish.

---

## The app nobody owned

A regional insurance company spent \$2 million on a nine-month "Claims Portal Project." Everyone worked nights and weekends to hit the big launch date in October.

On launch day, executives cut a ribbon, handed out gift cards, and declared victory. The next Monday, the project manager moved to a billing project, the contractors rolled off, and the software was handed to a tiny IT help desk.

Three months later, a phone update broke photo uploads. Angry customers flooded the call center. The help desk did not know how the code worked, and there was no budget left to improve it because "the project was already closed."

This happens in almost every traditional company. The problem was not bad engineers. The problem was treating living software like a one-time construction project.

---

## Projects vs. products in plain English

A **project** has a start date, an end date, and a fixed checklist of deliverables. Once the checklist is done, the team breaks up and walks away.

A **product** is an ongoing service that solves a real problem for customers or employees every single day. Launch day is not the finish line — launch day is simply day one.

Think of the difference between planning a wedding and running a neighborhood bakery:

- A **wedding** is a project. You rent a hall, hire temporary staff, serve one great dinner, and pack up at midnight.
- A **bakery** is a product. Opening day is just the beginning. You taste what sells, tweak recipes, fix ovens, and keep improving every morning for years.

Digital tools are bakeries, not weddings. Customer habits shift, phone operating systems update, and competitors launch new features every month. If your team disappears on opening night, the bakery falls apart.

```mermaid
flowchart LR
    subgraph P1["Old Way: Temporary Project Relay"]
        A["Approve Fixed Budget"] --> B["Form Temp Team"]
        B --> C["Build Feature List"]
        C --> D["Launch and Disband"]
        D --> E["Throw Over Wall to Support"]
        E --> F["Slow Decay and Bugs"]
    end

    subgraph P2["New Way: Permanent Product Loop"]
        G["Fund Stable Team"] --> H["Listen to Users"]
        H --> I["Build Small Release"]
        I --> J["Run and Measure"]
        J --> K["Improve Weekly"]
        K --> H
    end
```

---

## The "throw it over the wall" trap

In a project world, work moves like a slow relay race between separate departments. Business analysts write a 90-page document and toss it to designers. Designers toss drawings to programmers. Programmers toss code to testers, who toss it to IT operations.

Every time work crosses a wall, three painful things happen:

1. **Waiting piles up.** A two-hour fix sits in another team's queue for three weeks.
2. **Context disappears.** Like the children's game of telephone, the original customer need gets twisted at every handoff.
3. **Blame replaces ownership.** When something breaks at 2 a.m., operations blames developers, and developers blame business requirements.

It is like hiring a builder who leaves the house before anyone turns on the water, then handing the keys to a plumber who never saw the blueprints.

---

## What a real product team looks like

A **cross-functional product team** puts all the skills needed to deliver value inside one small, permanent group — usually 6 to 9 people. Think of a great restaurant kitchen crew: chef, prep cook, grill cook, and server working the same dinner service together instead of emailing tickets across departments.

Inside one product team, you typically find:

- **Product Manager (the "why" and "what"):** Talks to customers, prioritizes the most valuable problems, and tracks business results.
- **Engineers (the "how"):** Build, test, and run the software cleanly.
- **Designer (the "feel"):** Makes sure real humans can actually use the tool without a manual.
- **Business or Ops Expert (the "real world"):** Brings deep frontline knowledge of rules, policies, and daily workflows.

### Organize around customer journeys, not tech layers

Old companies organize teams by technical specialty: a "Database Team," a "Website Team," and a "Mobile Team." A single customer change requires coordinating five managers.

Modern companies organize teams around **customer journeys** — real experiences people care about, such as *Sign-Up*, *Checkout*, *Claims*, or *Payroll*.

```mermaid
flowchart TD
    J["Customer Claims Journey"] --> T1["Claims Product Team (7 People)"]
    T1 --> R1["Product Manager"]
    T1 --> R2["UX Designer"]
    T1 --> R3["3 Full-Stack Engineers"]
    T1 --> R4["QA / Reliability Engineer"]
    T1 --> R5["Claims Ops Specialist"]
    T1 --> O["Owns Build + Daily Operations + Outcomes"]
```

---

## "You build it, you run it"

In the project model, the people who write sloppy code rarely feel the pain when it crashes later. Support staff take the angry calls instead.

Product teams live by a simple rule coined at Amazon: **"You build it, you run it."** The same team that builds a feature also monitors it in production, fixes bugs, and talks to unhappy users.

Think of a mechanic who has to drive the car they just repaired across town. Suddenly, shortcuts disappear and craftsmanship shoots up. Quality stops being an afterthought because the team lives with its own work.

---

## How funding has to change

You cannot build permanent product teams while keeping old project budgets. Traditional budgeting asks teams to guess every feature and dollar 18 months in advance — which is like predicting next year's weather hour by hour.

Instead of funding giant one-time projects, **fund stable teams for a year** and review real results every quarter.

Think of how a city funds a **fire station**. The city does not ask firefighters to submit a 40-page business case every time a house catches fire. It funds a trained crew all year, equips them well, and judges them on response times and safety.

| Dimension | Traditional Project Model | Modern Product Model |
| :--- | :--- | :--- |
| **How money flows** | Fixed budget for a fixed feature list | Stable annual funding for a dedicated team |
| **Team lifespan** | Assembled, then broken up after launch | Long-lived (years), learning together |
| **Definition of done** | Launched on time and on budget | Customer behavior or business metric improved |
| **Handoffs** | Many walls (Biz -> IT -> QA -> Ops) | Minimal; one cross-functional team owns it |
| **After launch** | Tossed to overworked support desk | Same team runs, fixes, and evolves it |
| **Speed of learning** | Slow (months before real feedback) | Fast (small updates every week or two) |

---

## How to switch without breaking the company

Do not wake up on Monday and reorganize 500 people overnight. Big-bang reorganizations create six months of confusion while customers wait in line.

Instead, move in three calm waves — like testing a new kitchen layout in one restaurant branch before remodeling fifty stores:

```mermaid
flowchart LR
    W1["Quarter 1: Pilot 1 Painful Journey"] --> W2["Quarter 2: Measure Speed and Fewer Bugs"]
    W2 --> W3["Quarters 3-4: Launch 3 More Journey Teams"]
    W3 --> W4["Year 2: Shift Annual Budget to Team Funding"]
```

### Watch out for "fake product teams"

Some companies slap the label "Product Team" onto an old IT group without changing how decisions happen. Spot fake product teams with four quick tests:

- **The order-taker test:** Does the team only build whatever feature list executives hand down, or can they investigate *why* customers struggle?
- **The split-brain test:** Does the team hand finished software to a separate "support group" after launch? If yes, ownership is still broken.
- **The musical-chairs test:** Are engineers pulled off every three weeks to fight unrelated fires? Stability is what builds deep product mastery.
- **The vanity-date test:** Is the team praised only for hitting a deadline, even if nobody uses what they built? Real product teams celebrate customer results.

---

## Easy way to remember this

**Projects treat software like a statue; products treat software like a garden.** You carve a statue once and walk away. A garden needs a dedicated gardener every week — watering, weeding, and replanting as the seasons change.

---

## Hands-on labs

### Lab A — The Handoff Tax Simulator

Run this script to see why a cross-functional product team ships the exact same work dramatically faster than siloed project teams passing work over walls.

```python
"""Lab A: Compare siloed project handoffs vs. a cross-functional product team."""

WORK_STAGES = [
    ("Requirements", 4),
    ("Design", 6),
    ("Build", 12),
    ("Test", 5),
    ("Release", 3),
]


def simulate_project_model(stages, queue_wait_hours=24, rework_rate=0.25):
    active_hours = sum(hours for _, hours in stages)
    handoffs = len(stages) - 1
    wait_hours = handoffs * queue_wait_hours
    rework_hours = active_hours * rework_rate
    total_hours = active_hours + wait_hours + rework_hours
    flow_efficiency = (active_hours / total_hours) * 100
    return total_hours, flow_efficiency


def simulate_product_model(stages, sync_wait_hours=1, rework_rate=0.05):
    active_hours = sum(hours for _, hours in stages)
    wait_hours = (len(stages) - 1) * sync_wait_hours
    rework_hours = active_hours * rework_rate
    total_hours = active_hours + wait_hours + rework_hours
    flow_efficiency = (active_hours / total_hours) * 100
    return total_hours, flow_efficiency


proj_total, proj_eff = simulate_project_model(WORK_STAGES)
prod_total, prod_eff = simulate_product_model(WORK_STAGES)

print(f"Project model: {proj_total:.1f}h total | flow efficiency {proj_eff:.1f}%")
print(f"Product model: {prod_total:.1f}h total | flow efficiency {prod_eff:.1f}%")

assert prod_total < proj_total * 0.4, "Product team should cut lead time sharply"
assert prod_eff > proj_eff * 3.0, "Product team should triple flow efficiency"
print("PASS")
```

### Lab B — Orphan Software Detector

Run this script to audit a company's live apps and spot "orphan" systems left behind by disbanded projects.

```python
"""Lab B: Detect orphan apps that lack permanent product ownership."""

SYSTEMS = [
    {"name": "Claims Portal", "dedicated_team": False, "open_bugs": 64, "monthly_users": 18000},
    {"name": "Checkout App", "dedicated_team": True, "open_bugs": 7, "monthly_users": 45000},
    {"name": "Vendor Onboarding", "dedicated_team": False, "open_bugs": 31, "monthly_users": 2400},
    {"name": "Driver Dispatch", "dedicated_team": True, "open_bugs": 5, "monthly_users": 9500},
]


def audit_ownership(systems):
    orphans = []
    for sys in systems:
        high_risk = (not sys["dedicated_team"]) and sys["open_bugs"] >= 20
        if high_risk:
            orphans.append(sys["name"])
    return orphans


flagged = audit_ownership(SYSTEMS)
print("Orphan systems needing a permanent product team:", flagged)

assert flagged == ["Claims Portal", "Vendor Onboarding"]
assert "Checkout App" not in flagged
print("PASS")
```

### 3 practice ideas for this week

1. **Draw the handoff map:** Pick one small customer request from last month and count how many separate teams touched it before it went live. Circle every day it spent simply waiting in a queue.
2. **Name the owner:** List your company's top 10 customer-facing apps. Write down the single human who wakes up thinking about improving each one. Any blank line is an orphan product.
3. **Pilot one journey team:** Instead of reorganizing the whole company overnight, pick one painful customer journey and fund one small 6-person team for two quarters to prove the model works.

---

## 5 plain-English Q&As

**Q1: Does moving to products mean projects are completely dead?**  
No. True one-time work — like moving offices, hosting an annual conference, or shutting down an old data center — is still a great fit for a project. Use products for ongoing customer and employee capabilities that must keep evolving.

**Q2: What happens to our Project Managers?**  
Great Project Managers do not lose their jobs — they evolve. Some become Product Managers focused on customer value, some become Delivery Leads who remove roadblocks across teams, and some run the remaining true one-time projects.

**Q3: How big should a product team be?**  
Aim for 6 to 9 people — small enough to feed with two large pizzas. Smaller than 4 means one vacation stalls the team; larger than 10 means meetings eat the whole week.

**Q4: How do we convince Finance to fund teams instead of fixed projects?**  
Show Finance the hidden cost of the old way: budget overruns, rework, and abandoned software. Offer a safe trade — stable team funding paired with strict quarterly outcome reviews where funding can grow, stay flat, or shift if results stall.

**Q5: We are a small company with only 6 IT staff. Can we still do this?**  
Yes! Even a single 4-person team can work in product mode. Stop starting ten half-baked projects at once; focus the team on your top one or two customer journeys, ship small improvements weekly, and own them end to end.

---

## 30-second chapter cheat sheet

- **Software is never done.** Launch day is day one of a product's life, not the finish line.
- **End the relay race.** Replace siloed handoffs with small, permanent, cross-functional teams (6–9 people).
- **Organize by customer journey.** Align teams around real experiences like *Sign-Up*, *Claims*, or *Checkout*.
- **You build it, you run it.** Keep build and daily operations on the same team so quality stays high.
- **Fund teams, not feature wish lists.** Give stable yearly funding with quarterly outcome check-ins.

**Next chapter — Change Management in Plain English.**

---

## Technical References

- Martin Fowler — *Products Over Projects*: https://martinfowler.com/articles/products-over-projects.html
- Silicon Valley Product Group (Marty Cagan) — *Product vs. Feature Teams*: https://www.svpg.com/product-vs-feature-teams/
- Team Topologies — *Stream-Aligned Teams*: https://teamtopologies.com/key-concepts
- Mik Kersten — *Project to Product (Flow Framework)*: https://projecttoproduct.org/
- AWS Builders' Library — *You Build It, You Run It* (Werner Vogels): https://www.allthingsdistributed.com/2006/11/a_conversation_with_werner_vog.html
