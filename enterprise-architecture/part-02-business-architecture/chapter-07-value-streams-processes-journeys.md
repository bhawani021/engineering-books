# Chapter 7 — Value Streams, Processes, and Customer Journeys

*Enterprise Architecture: From Zero to Expert · Part 2 — Pillar 1 (B): Business Architecture*  
**Bhawani Shanker**

> **Where we are:** Step 7 of 34 · Pillar 1 of 4 (B in B-D-A-T: Business) · Previously: Business Capability Modeling and heatmaps (Ch 6) · Now: Connecting capabilities into end-to-end flows that deliver real customer value · Next: Team Structure and Conway’s Law (Ch 8)  
> **One-sentence big idea:** Capabilities sit still like ingredients on a shelf; a Value Stream puts them in motion from start to finish so you can spot where customers are left waiting.

---

## Three terms beginners always mix up

Walk into any large company and you will hear people toss around **Value Stream**, **Business Process**, and **Customer Journey** as if they all mean the exact same thing. They do not—and mixing them up causes endless confusion between architects, product managers, and operations teams.

Think of ordering a hot pizza on a Friday night:

- **Value Stream** = The big end-to-end stages that turn hunger into a delivered pizza: **Order → Pay → Bake → Deliver**. Usually 4 to 8 big blocks.
- **Business Process** = The detailed step-by-step kitchen recipe *inside* one stage (for example, inside *Bake*: stretch dough → spread sauce → add cheese → check oven at 250°C → bake 12 minutes → if burnt, remake).
- **Customer Journey** = What the hungry family actually **sees, does, and feels** along the way (easy mobile menu = *happy!*; no delivery tracker for 40 minutes = *anxious!*; hot box at the door = *relieved!*).

| Concept | Plain-English Role | Zoom Level | Primary Question Answered |
|---|---|---|---|
| **Value Stream** | Big value-creating stages from trigger to result | High (4–8 stages) | *What big steps create value end-to-end?* |
| **Business Process** | Detailed checklist, branches, and rules inside one stage | Low (10–50 steps) | *How exactly do staff and apps execute one stage?* |
| **Customer Journey** | Outside-in story of touchpoints and emotions | Outside-in | *What does the customer experience and feel?* |

```mermaid
flowchart TD
    subgraph JOURNEY["Customer Journey (What the Customer Feels)"]
        J1["Picks items easily (Happy)"] --> J2["Card declined once (Annoyed)"] --> J3["No tracking updates (Anxious)"] --> J4["Parcel arrives intact (Relieved)"]
    end
    subgraph STREAM["Value Stream (Big End-to-End Stages)"]
        V1["1. Browse & Order"] --> V2["2. Pay & Verify"] --> V3["3. Pick & Pack"] --> V4["4. Ship & Deliver"]
    end
    subgraph PROCESS["Business Process Inside Stage 2 (Pay & Verify)"]
        P1["Check Card Token"] --> P2["Run Fraud Rule"] --> P3["Capture Funds"] --> P4["Email Receipt"]
    end
    V2 -.-> P1
```

Notice how each view has a different job. Executives use the **Value Stream** to see the whole end-to-end flow. Operations and engineers use **Business Processes** to build workflows and fix bugs. Product designers use **Customer Journeys** to remove frustration.

### Seeing the customer's side clearly

Here is what an online shopper's **Customer Journey** looks like when lined up against the four **Value Stream** stages above:

| Value Stream Stage | What the Customer Does | What They Feel | Hidden Internal Cause |
|---|---|---|---|
| **1. Browse & Order** | Searches items and adds to cart | Happy | Clean catalog and fast search |
| **2. Pay & Verify** | Enters card and waits on spinner | Annoyed | Legacy checkout times out on mobile |
| **3. Pick & Pack** | Checks email for shipping news | Anxious | Warehouse stock count is wrong (backorder) |
| **4. Ship & Deliver** | Opens intact parcel on doorstep | Relieved | Reliable carrier integration |

Notice how the table connects an emotion (*Anxious*) straight to an internal cause (*wrong warehouse stock count*). That link keeps tech teams solving problems customers actually care about.

---

## Plugging Capabilities into Value Stream stages

In Chapter 6, we built a **Business Capability Map**—a neat list of *what* the company can do. Think of capabilities as tools on a pegboard. A hammer, a saw, and a wrench sitting on a wall don't build a chair until you pick them up in sequence.

A **Value Stream** is that sequence. When you plug your L2 Capabilities directly underneath each Value Stream stage (called **cross-mapping**), magic happens: you can instantly see which **Red** capability from Chapter 6 is actively choking a customer-facing stage!

```mermaid
flowchart TD
    S1["Stage 1: Browse & Order"] --> S2["Stage 2: Pay & Verify"] --> S3["Stage 3: Pick & Pack"] --> S4["Stage 4: Ship & Deliver"]
    C1["Product Catalog (Green)"] --> S1
    C2["Pricing & Promotions (Yellow)"] --> S1
    C3["Checkout & Payment (RED)"] --> S2
    C4["Fraud Detection (Green)"] --> S2
    C5["Inventory Tracking (RED)"] --> S3
    C6["Warehouse Picking (Yellow)"] --> S3
    C7["Carrier Dispatch (Green)"] --> S4
    style C3 fill:#ffcccc,stroke:#cc0000,color:#000000
    style C5 fill:#ffcccc,stroke:#cc0000,color:#000000
```

Look at that diagram. Even though *Carrier Dispatch* is Green and super fast, customers still get late packages because *Inventory Tracking* (Red) breaks Stage 3 (*Pick & Pack*). You just prevented the company from wasting money speeding up trucks when the real fire is inside the warehouse!

---

## Measuring waiting time vs. actual work time (Flow Efficiency)

Here is one of the biggest eye-openers in Enterprise Architecture. Suppose approving a new business loan takes **45 minutes of real human and computer work**, yet the customer waits **5 business days** (2,400 working minutes) to hear back. Where did the other 2,355 minutes go?

Sitting in inboxes, ticket queues, and handoffs between departments!

We measure this with a simple number called **Flow Efficiency**:

$$\text{Flow Efficiency} = \frac{\text{Active Work Time}}{\text{Active Work Time} + \text{Wait Time}} \times 100\%$$

In our loan example, Flow Efficiency is $45 / 2400 \times 100\% = 1.9\%$. In most big enterprises, Flow Efficiency sits between **5% and 15%**. That means work spends **85% to 95% of its life just waiting**.

Use this simple everyday benchmark when you measure any Value Stream:

- **Under 15% (Queue-heavy):** Normal for siloed companies; huge easy wins are hiding in manual handoffs and approval inboxes.
- **15% to 40% (Improving):** Teams have automated the biggest queues, and customers feel noticeably faster service.
- **Over 40% (High-flow):** Smooth, mostly self-service or straight-through processing where work rarely stops moving.

```mermaid
flowchart LR
    A["Stage 1: Apply (Work: 15m · Wait: 5m)"] --> H1["Handoff to Risk Team (Wait: 480m · 12% Rework)"]
    H1 --> B["Stage 2: Risk Check (Work: 20m · Wait: 40m)"]
    B --> H2["Handoff to Legal (Wait: 960m · 18% Rework)"]
    H2 --> C["Stage 3: Approve (Work: 10m · Wait: 15m)"]
    style H1 fill:#fff3cd,stroke:#cc9900,color:#000000
    style H2 fill:#ffcccc,stroke:#cc0000,color:#000000
```

### Why fixing handoffs beats speeding up work

Imagine an engineering team spends \$500,000 making *Risk Check* twice as fast—cutting active work from 20 minutes to 10 minutes. Total customer wait drops from 1,545 minutes to 1,535 minutes. **The customer feels zero difference!**

Now imagine instead you remove the manual email handoff into Legal by adding an automated pre-approved contract rule. Wait time plunges by 960 minutes—and the 18% copy-paste error rate disappears too.

That is the golden lesson of Value Stream analysis: **attack the wait queues and messy handoffs first, not just the active work time.**

---

## Mini-story: The 5-day loan that only took 45 minutes

A regional bank kept losing small-business borrowers to a fast online fintech. The bank's tech leads assumed their loan software was slow and asked for \$1.2 million to rewrite the risk-scoring screen.

Before approving the budget, an Enterprise Architect walked the **Customer Journey** and timed every stage of the **Value Stream**. The surprise? The risk-scoring screen only took **20 minutes**. Nearly **4 full days** vanished while PDF applications sat unread in a shared Legal team inbox waiting for manual copy-paste review—and 18% had typos that bounced back to Sales!

Instead of rewriting the risk screen, the bank spent \$150,000 creating a pre-approved standard contract template for loans under \$100k. Approval time dropped from 5 days to 3 hours, customer happiness soared, and the bank saved over a million dollars.

### 3 common beginner mistakes to avoid

- **Drawing departments instead of value stages:** Never name Value Stream stages *Sales → IT → Finance*. Name them after the value created (*Apply → Verify → Approve → Fund*).
- **Optimizing active work while ignoring queues:** Shaving 2 minutes off a form does nothing if the form sits in an approval queue for 3 days.
- **Skipping the Customer Journey:** Internal stages can look "Green" on paper while customers are confused or furious because nobody sends status updates.

---

## Easy way to remember this

Use **V-P-J** to keep the three concepts straight, and one sticky rule for speed:

- **V**alue Stream = Big movie chapters (*Order → Pay → Pack → Deliver*)
- **P**rocess = Detailed script inside one scene (*check card → run fraud rule → capture*)
- **J**ourney = How the audience feels watching it (*happy → annoyed → relieved*)
- **Speed rule:** *"Fix the wait, not just the work."* Almost all delay hides in the queues and handoffs between steps.

---

## Hands-on Python labs

Both labs use only standard Python 3. Run them to measure Flow Efficiency, find the real bottleneck, and link Chapter 6 capabilities into Chapter 7 value streams.

### Lab A — Flow Efficiency & Bottleneck Simulator

This script computes total lead time, active work time, wait time, and **Flow Efficiency %** across a Value Stream—then proves why cutting a big wait queue beats speeding up active work.

```python
# Lab A: Measure Flow Efficiency and compare two improvement options

def analyze_stream(stages: list[dict]) -> dict:
    """Calculate total active time, wait time, Flow Efficiency, and worst bottleneck."""
    active_mins = sum(s["work_min"] for s in stages)
    wait_mins = sum(s["wait_min"] for s in stages)
    total_mins = active_mins + wait_mins
    flow_eff = (active_mins / total_mins) * 100.0

    # Bottleneck = stage with the biggest total wait + rework penalty
    worst = max(stages, key=lambda s: s["wait_min"] * (1 + s["handoff_error_pct"] / 100.0))
    return {
        "active_mins": active_mins,
        "wait_mins": wait_mins,
        "total_mins": total_mins,
        "flow_eff": round(flow_eff, 2),
        "bottleneck": worst["stage"],
    }


def main() -> None:
    loan_stream = [
        {"stage": "1. Apply Online", "work_min": 15, "wait_min": 5, "handoff_error_pct": 2},
        {"stage": "2. Risk Check", "work_min": 20, "wait_min": 480, "handoff_error_pct": 12},
        {"stage": "3. Legal Review", "work_min": 10, "wait_min": 960, "handoff_error_pct": 18},
        {"stage": "4. Issue Funds", "work_min": 15, "wait_min": 40, "handoff_error_pct": 3},
    ]

    baseline = analyze_stream(loan_stream)
    print(f"BASELINE    | Lead: {baseline['total_mins']:4d}m | Active: {baseline['active_mins']}m | "
          f"Flow Eff: {baseline['flow_eff']:5.2f}% | Bottleneck: {baseline['bottleneck']}")

    # Option 1: Make all active work 50% faster (expensive UI/automation tweak)
    faster_work = [{**s, "work_min": s["work_min"] // 2} for s in loan_stream]
    opt1 = analyze_stream(faster_work)
    print(f"FASTER WORK | Lead: {opt1['total_mins']:4d}m | Saved: {baseline['total_mins'] - opt1['total_mins']}m")

    # Option 2: Remove the manual Legal handoff wait (auto-approved standard contract)
    no_legal_wait = [
        {**s, "wait_min": 30, "handoff_error_pct": 1} if s["stage"] == "3. Legal Review" else s
        for s in loan_stream
    ]
    opt2 = analyze_stream(no_legal_wait)
    print(f"CUT WAIT    | Lead: {opt2['total_mins']:4d}m | Saved: {baseline['total_mins'] - opt2['total_mins']}m | "
          f"New Flow Eff: {opt2['flow_eff']:5.2f}%")

    assert baseline["total_mins"] == 1545
    assert baseline["bottleneck"] == "3. Legal Review"
    assert (baseline["total_mins"] - opt2["total_mins"]) > 20 * (baseline["total_mins"] - opt1["total_mins"])
    assert opt2["flow_eff"] > baseline["flow_eff"]
    print("Lab A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Halving active work across every single stage saves only 31 minutes. Fixing one single waiting handoff saves **930 minutes**—30× bigger impact for the customer!

### Lab B — Value-Stream-to-Capability Cross-Mapper

This script plugs Chapter 6 Business Capabilities (with health scores) into Chapter 7 Value Stream stages so leaders can see which stage is most exposed to Red capabilities.

```python
# Lab B: Map Capabilities onto Value Stream stages to find weak links

def evaluate_stages(stages: list[dict], cap_health: dict[str, int]) -> list[tuple[str, int, list[str]]]:
    """Find the weakest capability inside each stage (chain is only as strong as weakest link)."""
    report = []
    for stage in stages:
        scores = [(cap, cap_health[cap]) for cap in stage["capabilities"]]
        min_health = min(score for _, score in scores)
        red_caps = [cap for cap, score in scores if score <= 2]
        report.append((stage["name"], min_health, red_caps))
        status = "AT RISK" if red_caps else "HEALTHY"
        print(f"{status:7s} | {stage['name']:18s} | Weakest Health: {min_health}/5 | Red Caps: {red_caps}")
    return report


def main() -> None:
    # Health scores from Chapter 6 (1 = broken, 5 = rock-solid)
    capability_health = {
        "Product Catalog": 4,
        "Pricing & Promotions": 3,
        "Checkout & Payment": 2,
        "Fraud Detection": 4,
        "Inventory Tracking": 1,
        "Warehouse Picking": 3,
        "Carrier Dispatch": 5,
    }

    order_value_stream = [
        {"name": "1. Browse & Order", "capabilities": ["Product Catalog", "Pricing & Promotions"]},
        {"name": "2. Pay & Verify", "capabilities": ["Checkout & Payment", "Fraud Detection"]},
        {"name": "3. Pick & Pack", "capabilities": ["Inventory Tracking", "Warehouse Picking"]},
        {"name": "4. Ship & Deliver", "capabilities": ["Carrier Dispatch"]},
    ]

    results = evaluate_stages(order_value_stream, capability_health)
    at_risk_stages = [name for name, _, reds in results if reds]
    weakest_stage = min(results, key=lambda row: row[1])[0]

    print(f"Priority stage to fix first: {weakest_stage}")
    assert at_risk_stages == ["2. Pay & Verify", "3. Pick & Pack"]
    assert weakest_stage == "3. Pick & Pack"
    print("Lab B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** A Value Stream is only as strong as its weakest capability. Cross-mapping shows exactly which customer stages are being hurt by Red capabilities.

### Try it yourself (3 quick practice ideas)

1. In Lab A, add a `rework_multiplier` so that an 18% handoff error forces 18% of requests to repeat the stage's work and wait time—see how much worse lead time gets!
2. In Lab B, add a customer emotion tag (`"Happy"`, `"Anxious"`, `"Frustrated"`) to each stage and alert whenever a `"Frustrated"` stage also has a Red capability.
3. Map a Value Stream you experience every week (like ordering coffee on an app or renewing a driver's license) and estimate its rough Flow Efficiency.

---

## Review and interview Q&As

**Q1: How do you explain the difference between a Value Stream and a Business Process in one sentence?**  
A **Value Stream** shows the big end-to-end stages that deliver value to a customer (*Order → Pay → Pack → Deliver*), while a **Business Process** zooms into the detailed step-by-step instructions *inside* one of those stages.

**Q2: Where does a Customer Journey fit alongside Value Streams?**  
A Value Stream is mostly **inside-out** (how the company produces value across stages), while a Customer Journey is **outside-in** (what the customer actually sees, waits for, and feels at every touchpoint). Using both together prevents blind spots.

**Q3: Why should you map Business Capabilities onto Value Stream stages?**  
Because a Capability Map alone doesn't show customer impact. Cross-mapping proves which Red capabilities are actively breaking high-value customer stages—making budget priorities impossible to argue against.

**Q4: What is Flow Efficiency, and why is it usually so low in big companies?**  
Flow Efficiency is `Active Work Time / (Active Work Time + Wait Time)`. It is often just 5%–15% because work sits idle in approval queues, shared inboxes, and handoffs between separate departments.

**Q5: If a stage has 10 minutes of work and 8 hours of wait time, where should an architect focus first?**  
Eliminate or automate the **8-hour wait and handoff** first. Speeding up the 10 minutes of active work barely changes what the customer feels.

---

## 30-second chapter cheat sheet

- **Know V-P-J cold:** **Value Stream** (big end-to-end stages), **Process** (detailed checklist inside one stage), **Customer Journey** (what the customer sees and feels).
- **Cross-map Capabilities to Stages:** Plug Chapter 6 capabilities under Chapter 7 stages to spot which Red capability is hurting customers right now.
- **Measure Flow Efficiency:** Compare active work time against total lead time (work + wait).
- **Attack waits and handoffs first:** Most enterprise slowness and rework lives in the gaps *between* teams, not inside the work itself.
- **Connect to teams next:** Every ugly handoff on a Value Stream diagram is usually caused by how teams are organized—which brings us right to Chapter 8.

**Next chapter — Team Structure and Conway’s Law.** You just saw how handoffs between teams ruin Flow Efficiency. In Chapter 8, you will learn why your software ends up looking just like your org chart—and how to shape teams so fast, clean software happens naturally.

---

## Authoritative references

1. The Open Group, *The TOGAF Series Guide: Value Streams* (2022).
2. Business Architecture Guild, *A Guide to the Business Architecture Body of Knowledge (BIZBOK Guide) — Section 2.4: Value Mapping*.
3. Mike Rother and John Shook, *Learning to See: Value-Stream Mapping to Create Value and Eliminate Muda* (Lean Enterprise Institute, 1999).
4. Karen Martin and Mike Osterling, *Value Stream Mapping: How to Visualize Work and Align Leadership for Organizational Transformation* (McGraw-Hill, 2014).
5. Jim Kalbach, *Mapping Experiences: A Complete Guide to Customer Alignment Through Journeys, Blueprints, and Diagrams* (O'Reilly Media, 2020).
