# Chapter 9 — Redesigning Workflows Before Automating Them

*Digital Transformation: From Zero to Expert · Part 3 — Transforming Operations, Data, Tech, and AI*  
**Bhawani Shanker**

> **Where we are:** Step 9 of 24 · Part 3 (Core Engine) · Previously: Customer & Business Foundations (Part 2) · Now: Redesigning Workflows Before Automating Them · Next: Modernizing Legacy Systems and Moving to the Cloud (Ch 10)  
> **One-sentence big idea:** Never buy software to speed up a broken process—strip out useless steps first, simplify what remains, and only then automate.

---

## The Fast-Mess Trap: A Story Every Company Knows

SwiftBox Freight wanted to speed up damaged-package refunds. Under the old paper process, a simple \$35 refund needed five signatures—clerk, shift lead, depot manager, regional lead, and finance—taking four business days.

So leadership bought an expensive digital workflow tool and moved the exact same five approvals online. One month later, refunds actually took *six* days. Why? Regional managers now received 90 automated pop-ups every afternoon, tuned them out, and let approvals pile up in their inbox.

SwiftBox did not fix its refund process. It just mailed the same mess around the building faster.

---

## Bill Gates's Rule: Faster Chaos Is Still Chaos

Years ago, Bill Gates summed up digital operations in two plain sentences:

> *"The first rule of any technology used in a business is that automation applied to an efficient operation will magnify the efficiency. The second is that automation applied to an inefficient operation will magnify the inefficiency."*

Think of it like bolting a Ferrari engine onto a grocery cart with one jammed wheel. You do not finish shopping faster—you just slam into the cereal aisle at 60 miles per hour.

In tech, copying a messy manual process straight into new software has a nickname: **paving the cow path**. Just because cows wandered around a fallen tree fifty years ago does not mean you should pour concrete over that zigzag trail today. Move the tree and build a straight road first.

```mermaid
flowchart LR
    subgraph Bad["Paving the Cow Path (Automate First)"]
        B1["Customer Request"] --> B2["5 Digital Sign-Offs"]
        B2 --> B3["Inbox Pile-Up (6 Days)"]
    end
    subgraph Good["Redesign First (Clean Straight Road)"]
        G1["Customer Request"] --> G2["Auto-Approve Under $50"]
        G2 --> G3["Refund Sent (2 Minutes)"]
    end
```

---

## The 4-Step E-S-S-A Workflow Rule

Whenever a team says, "Let's automate this workflow!", pause and walk through **E-S-S-A** in strict order. Skipping straight to the last letter is how companies waste millions on software nobody likes.

```mermaid
flowchart TD
    E["1. Eliminate (Delete useless steps & old sign-offs)"] --> S1["2. Simplify (Cut handoffs, shrink forms, set clear limits)"]
    S1 --> S2["3. Standardize (One clean way across every branch)"]
    S2 --> A["4. Automate (Let software run the clean, repeatable flow)"]
```

1. **E — Eliminate:** Ask *"What happens if we stop doing this step tomorrow?"* Most old companies carry ghost rules—like a 2014 VP signature created after one bad expense report. If a step adds zero safety or customer value, delete it.
2. **S — Simplify:** Shrink what survives. Cut a 24-field form down to 6 fields you actually use. Empower frontline staff with clear guardrails—for example, any agent can refund orders under \$50 without asking a manager.
3. **S — Standardize:** Agree on *one* clean sequence and shared field names across teams. If the Mumbai branch tracks `Client_ID` while the Austin branch types `Acct No.`, any automation you build will break every Friday.
4. **A — Automate:** *Now* bring in software. Because the path is short, clear, and consistent, automation becomes cheaper to build, easier to maintain, and ten times faster for customers.

| Step | Plain-English Question | Everyday Example (Refunds) |
|---|---|---|
| **Eliminate** | Does anyone truly need this? | Drop 3 legacy manager approvals on small claims |
| **Simplify** | How do we make this effortless? | Cut form from 18 boxes to 4; set \$50 self-approval limit |
| **Standardize** | Does every team follow one rule? | Same reason codes and refund limits across all regions |
| **Automate** | What boring work can software do? | Auto-issue card refund and email receipt in 60 seconds |

---

## Spotting Hidden "Spreadsheet Glue"

Walk onto any office floor and watch people do their real job—not the neat chart hanging in the conference room. Almost everywhere, you will find **spreadsheet glue**: secret Excel trackers, sticky notes, and copy-paste emails holding disconnected apps together.

Think of spreadsheet glue like duct tape wrapped around a leaking kitchen pipe. From the hallway, the kitchen looks fine. Look under the sink, and three people spend two hours every morning copying order numbers from App A into `Master_Refunds_FINAL_v9.xlsx` and pasting them into App B.

```mermaid
flowchart LR
    subgraph Hidden["What Really Happens (Hidden Glue)"]
        A["Order App"] -->|"Manual Export"| X["Sarah's Excel (v9_FINAL.xlsx)"]
        X -->|"Copy-Paste + Email"| B["Billing App"]
    end
    subgraph Clean["After E-S-S-A Redesign"]
        A2["Order App"] -->|"Clean Direct Rule"| B2["Billing App"]
    end
```

Three dead giveaways that a workflow is held together by glue:
- **High waiting, tiny working:** A request takes 5 days end-to-end, yet humans only touch it for 12 minutes. The other 99% is sitting idle in queues. That ratio (`work time / total time`) is called **Process Cycle Efficiency**.
- **"Ask Maya" bottlenecks:** Only one veteran employee knows which secret tab to check before approving an order.
- **Re-typing the same fact twice:** Staff type the customer's phone number or order ID into two or three separate screens.

Before buying a single tool, sit beside frontline workers for two hours. Map the *real* steps—including the duct tape—and fix them with **E-S-S-A**.

---

## Easy way to remember this

- **Follow E-S-S-A in order:** **E**liminate, **S**implify, **S**tandardize, then **A**utomate.
- **Bill Gates's rule:** A Ferrari engine on a broken shopping cart only creates faster crashes.
- **Look under the sink:** Always uncover hidden **spreadsheet glue** by watching real frontline work before writing code.
- **Attack wait time, not typing time:** Cutting five minutes of typing matters little if a ticket sits waiting for a signature for three days.

---

## Hands-On Labs

### Lab A — Paving the Cow Path vs. E-S-S-A Redesign Simulator

This script compares 100 customer refund requests running through three setups: (1) old manual process, (2) "automate the mess" without removing approvals, and (3) E-S-S-A redesigned automation.

```python
# Lab A: Compare manual mess, automated mess, and E-S-S-A redesign
from dataclasses import dataclass


@dataclass
class WorkflowStats:
    name: str
    avg_total_mins: float
    avg_work_mins: float
    cycle_efficiency_pct: float


def simulate_refunds(mode: str, refund_amounts: list[int]) -> WorkflowStats:
    """Return average total time (work + wait) across refund requests."""
    total_mins_list: list[float] = []
    work_mins_list: list[float] = []

    for amount in refund_amounts:
        if mode == "manual_mess":
            # 5 manual steps: 25 mins typing + 2,400 mins (40 hrs) waiting
            work, wait = 25.0, 2400.0
        elif mode == "automated_mess":
            # Software speeds typing (25 -> 8 mins), but 5 inbox queues stay!
            work, wait = 8.0, 2100.0
        elif mode == "essa_redesign":
            # Eliminated 3 sign-offs; simplified <$50 to instant auto-approve
            if amount < 50:
                work, wait = 0.5, 0.5
            else:
                # High-value claim: 1 clean human review + automated payout
                work, wait = 6.0, 60.0
        else:
            raise ValueError(f"Unknown mode: {mode}")

        work_mins_list.append(work)
        total_mins_list.append(work + wait)

    avg_total = sum(total_mins_list) / len(total_mins_list)
    avg_work = sum(work_mins_list) / len(work_mins_list)
    efficiency = (avg_work / avg_total) * 100.0
    return WorkflowStats(mode, round(avg_total, 2), round(avg_work, 2), round(efficiency, 2))


if __name__ == "__main__":
    # 80% of refunds are small ($10-$45); 20% are larger ($60-$200)
    sample_refunds = [15, 25, 35, 40, 20, 30, 45, 18, 90, 150] * 10

    manual = simulate_refunds("manual_mess", sample_refunds)
    paved = simulate_refunds("automated_mess", sample_refunds)
    essa = simulate_refunds("essa_redesign", sample_refunds)

    for s in (manual, paved, essa):
        print(
            f"{s.name:15s} | avg_total={s.avg_total_mins:7.2f}m "
            f"| avg_work={s.avg_work_mins:5.2f}m | efficiency={s.cycle_efficiency_pct:5.2f}%"
        )

    # Automating the mess barely moves total time; E-S-S-A slashes it >100x
    assert paved.avg_total_mins > 2000
    assert essa.avg_total_mins < 20
    assert essa.cycle_efficiency_pct > paved.cycle_efficiency_pct * 10
    print("Lab A: PASS")
```

**What just happened:** Automating the messy process cut typing from 25 to 8 minutes, yet customers still waited over 2,100 minutes because all five approval queues stayed intact. Applying **E-S-S-A** first dropped average refund time from 40+ hours to 14 minutes.

**Three quick practice ideas:**
1. Raise the auto-approval threshold from `50` to `100` and measure the drop in `avg_total_mins`.
2. Add a `rework_rate` (e.g., 15% of manual forms have typos and restart) to see hidden rework costs.
3. Calculate total monthly employee hours saved across 5,000 refunds when moving from `manual_mess` to `essa_redesign`.

---

### Lab B — Hidden Spreadsheet Glue & E-S-S-A Auditor

This tool inspects a workflow step by step, calculates its Process Cycle Efficiency, spots hidden spreadsheet glue, and prints concrete E-S-S-A recommendations.

```python
# Lab B: Detect spreadsheet glue and recommend E-S-S-A actions per step
from dataclasses import dataclass


@dataclass
class Step:
    name: str
    tool: str
    work_mins: int
    wait_mins: int
    adds_value: bool
    manual_rekey: bool
    varies_by_branch: bool


def audit_workflow(steps: list[Step]) -> tuple[float, list[tuple[str, str]]]:
    """Compute cycle efficiency and assign the right E-S-S-A fix per step."""
    total_work = sum(s.work_mins for s in steps)
    total_time = sum(s.work_mins + s.wait_mins for s in steps)
    efficiency = round((total_work / total_time) * 100.0, 2)

    actions: list[tuple[str, str]] = []
    for s in steps:
        if not s.adds_value:
            actions.append((s.name, "ELIMINATE: No customer or risk value"))
        elif s.tool in {"Excel", "Email"} or s.manual_rekey:
            actions.append((s.name, "SIMPLIFY+AUTOMATE: Replace spreadsheet glue with direct link"))
        elif s.varies_by_branch:
            actions.append((s.name, "STANDARDIZE: Align rules across branches before coding"))
        elif s.wait_mins > s.work_mins * 10:
            actions.append((s.name, "SIMPLIFY: Cut approval wait queue or raise auto-limit"))
        else:
            actions.append((s.name, "AUTOMATE: Clean repeatable step ready for software"))

    return efficiency, actions


if __name__ == "__main__":
    refund_flow = [
        Step("Log Ticket", "CRM", 3, 5, True, False, False),
        Step("Copy to Refund Sheet", "Excel", 5, 120, True, True, False),
        Step("Legacy VP Sign-Off", "Email", 2, 960, False, False, False),
        Step("Regional Reason Code", "CRM", 4, 30, True, False, True),
        Step("Issue Card Payout", "Payments", 2, 10, True, False, False),
    ]

    eff, recs = audit_workflow(refund_flow)
    print(f"Current Process Cycle Efficiency: {eff}%")
    for step_name, rec in recs:
        print(f" - {step_name:22s} -> {rec}")

    rec_map = dict(recs)
    assert eff < 2.0
    assert rec_map["Legacy VP Sign-Off"].startswith("ELIMINATE")
    assert "spreadsheet glue" in rec_map["Copy to Refund Sheet"]
    assert rec_map["Regional Reason Code"].startswith("STANDARDIZE")
    assert rec_map["Issue Card Payout"].startswith("AUTOMATE")
    print("Lab B: PASS")
```

**What just happened:** The auditor uncovered a Process Cycle Efficiency under 2% (98% waiting!), marked the unused VP sign-off for **Elimination**, caught the `Excel` copy-paste glue, and flagged inconsistent regional codes for **Standardization** before automation.

**Three quick practice ideas:**
1. Remove the `ELIMINATE` step and re-run `audit_workflow` to see how much Process Cycle Efficiency jumps.
2. Add a `single_person_owner` flag to spot "Ask Maya" bus-factor bottlenecks.
3. Sort recommendations by `wait_mins` descending so leaders fix the biggest delay first.

---

## Plain-English Review & Interview Q&A

**Q1. Why does automating a bad process often make things worse?**  
Because software only speeds up the typing, not the bad rules. Five unnecessary approvals in an app still create inbox pile-ups—and now they are locked into code that is expensive to change.

**Q2. What does E-S-S-A stand for, and why must you follow the order?**  
**Eliminate, Simplify, Standardize, Automate.** You do them in order so you never waste engineering time automating a useless step or encoding five conflicting regional habits into software.

**Q3. What is "spreadsheet glue," and how do you find it?**  
Spreadsheet glue is the informal Excel files, sticky notes, and emails employees use to bridge gaps between disconnected apps. You find it by shadowing real frontline staff, not by reading policy manuals.

**Q4. Our workflow takes 3 days, but people only work on it for 20 minutes. Where should we focus?**  
Attack the **wait time**, not the 20 minutes of typing. Cutting handoffs and empowering frontline staff with small auto-approval limits removes days of idle waiting immediately.

**Q5. When is it okay to standardize *after* automating?**  
Almost never for shared core workflows. If three branches use different definitions and steps, building one automated tool forces messy exceptions and workarounds from day one.

---

## 30-second chapter cheat sheet

- **Bill Gates's rule:** Automating a broken process only magnifies the mess.
- **Avoid paving the cow path:** Redesign the road before pouring digital concrete.
- **E-S-S-A in strict order:** **E**liminate waste → **S**implify handoffs → **S**tandardize across teams → **A**utomate.
- **Expose spreadsheet glue:** Shadow frontline workers to spot manual copy-paste workarounds hidden between apps.
- **Measure wait vs. work:** Most delays live in approval queues, not in typing speed.

---

**Next chapter — Modernizing Legacy Systems and Moving to the Cloud.**  
Now that your workflows are clean and worth automating, let's tackle the aging software underneath them—and see why simply moving old servers to the cloud rarely transforms a business on its own.

---

## Technical References

1. Michael Hammer, *"Reengineering Work: Don't Automate, Obliterate,"* Harvard Business Review (1990) — https://hbr.org/1990/07/reengineering-work-dont-automate-obliterate
2. Lean Enterprise Institute, *Value Stream Mapping Lexicon* — https://www.lean.org/lexicon-terms/value-stream-mapping/
3. DORA (DevOps Research and Assessment), *Streamlining Change Approval* — https://dora.dev/capabilities/streamlining-change-approval/
4. Amazon Web Services, *What Is Business Process Management (BPM)?* — https://aws.amazon.com/what-is/business-process-management/
5. Google Cloud Architecture Center, *DevOps Process: Streamlining Change Approval* — https://cloud.google.com/architecture/devops/devops-process-streamlining-change-approval
