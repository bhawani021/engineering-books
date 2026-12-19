# Chapter 28 — Enterprise AI Architecture and Executive Leadership

*Enterprise Architecture: From Zero to Expert · Part 7 — Running Enterprise Architecture in the Real World*  
**Bhawani Shanker**

> **Where we are:** Step 28 of 34 · Part 7 (Running EA in the Real World — Completing All Theory!) · Previously: Fixing Legacy Systems and Technical Debt (Ch 27) · Now: Enterprise AI Architecture and Executive Leadership · Next: Practice 1 (Level 1) — Fixing a Slow Architecture Review Board (Ch 29, Part 8)  
> **One-sentence big idea:** Modern Enterprise Architects pair two superpower skills: turning chaotic **Shadow AI** into a safe, governed platform (**AI Gateway + Safe RAG**) and guiding the **CEO, CFO, and Board** with plain-English roadmaps and influence — without needing to be everyone's boss.

---

## Part 1: Turning Messy Shadow AI Into a Safe Platform

Walk into almost any large company today and you will see **Shadow AI** everywhere. Sales reps paste confidential client contracts into public chatbots. Five different teams swipe credit cards for five different LLM API keys. Nobody knows what customer data left the building, and nobody knows why this month's AI token bill hit \$90,000!

You cannot ban AI — employees will just use it on their personal phones. Instead, Enterprise Architecture builds a **Paved Road for Safe AI** using two clean building blocks: an **AI Gateway** and **Safe RAG**.

### The AI Gateway: Your Company's Smart Front Reception Desk

Think of an **AI Gateway** like the **front reception desk of a secure headquarters**. Nobody walks straight off the street into the server room, and no package leaves the building without passing the front desk.

Every internal app and chatbot sends its AI prompts through one central **AI Gateway**, which automatically handles four vital jobs:

1. **Strip Secrets & PII (Privacy Shield):** Before a prompt leaves your network, the gateway detects and masks credit cards, Social Security numbers, passwords, and API keys (`"My SSN is 123-45-6789"` -> `"My SSN is [REDACTED_SSN]"`).
2. **Smart Model Routing (Save 70% on Cost!):** Why hire a \$500/hour brain surgeon to put on a Band-Aid? The gateway routes simple tasks (summarizing a note, classifying a ticket) to fast, cheap **small models**, and saves expensive **frontier models** only for complex reasoning or coding.
3. **Token Budgets & Rate Limits (AI FinOps):** Each team gets a monthly token budget cap so one buggy loop cannot rack up a \$50,000 bill overnight.
4. **Full Audit Trail:** Logs *who* asked *which model* at *what time* (with secrets stripped) so legal and compliance teams sleep soundly.

```mermaid
flowchart LR
    Apps["Internal Apps & Copilots"] --> GW["Enterprise AI Gateway<br/>(Front Reception Desk)"]
    subgraph Controls["Built-In Guardrails"]
        PII["1. Mask PII & Secrets"]
        Budget["2. Check Team Token Cap"]
        Log["3. Write Audit Log"]
    end
    GW --> Controls
    Controls -- "Easy Task (Cheap & Fast)" --> Small["Small LLM<br/>(e.g., $0.20 / 1M tokens)"]
    Controls -- "Hard Task (Deep Reasoning)" --> Big["Frontier LLM<br/>(e.g., $10.00 / 1M tokens)"]
```

### Safe RAG: Let AI Only Read What the Employee Is Allowed to See

Large Language Models do not know your company's latest HR policies, product manuals, or customer tickets. **RAG** (short for *Retrieval-Augmented Generation*) fixes that in a super simple way: before answering a question, the system searches your company documents, grabs the 3 most relevant paragraphs, and hands them to the AI as an **open-book cheat sheet**.

Here is the massive security trap many teams miss: **Naive RAG leaks company secrets!** Suppose you dump *every* company document — including CEO salary spreadsheets and upcoming layoff memos — into one giant search index. Then a brand-new summer intern asks the chatbot *"What is the VP of Sales paid?"* — and the helpful AI reads the confidential spreadsheet and prints the answer!

**Safe RAG (Permission-Aware Retrieval)** solves this with one ironclad rule: **filter documents by the asking user's permissions *before* the AI ever sees them!** Think of a strict librarian who checks your employee badge *before* walking into the archive room. If you are not allowed to open a folder in Google Drive or SharePoint, the AI is never allowed to retrieve it for you either.

```mermaid
flowchart LR
    User["Employee + Role Badge<br/>(e.g., Support Agent)"] --> Auth["1. Check Access Permissions<br/>(ACL Filter BEFORE Search)"]
    Auth --> Search["2. Search ONLY Allowed Docs<br/>(Public + Support Docs)"]
    Search --> Prompt["3. Send Safe Excerpts to<br/>AI Gateway -> LLM"]
    Prompt --> Ans["Grounded, Permission-Safe<br/>Answer + Citations"]
```

---

## Part 2: Executive Leadership & 3-Horizon Roadmaps

Even the cleanest AI Gateway or cloud design dies in a drawer if the **CEO, CFO, and Board** do not understand why it matters.

### Speak the Executive Language (Risk, Speed, Money)

Here is the single biggest mistake technical architects make in the boardroom: they talk about *plumbing* instead of *outcomes*.

| What architects accidentally say (Tech Fog) | What the CEO / CFO / Board actually hears (Clear Value) |
|---|---|
| *"We need to refactor the monolith into event-driven microservices using Kafka."* | *"Today, launching a new pricing promotion takes 6 weeks. Separating Pricing cuts launch time to 3 days and protects \$4M in holiday revenue."* |
| *"We need an AI Gateway with PII regex scrubbing and ACL-filtered vector embeddings."* | *"Right now, staff are pasting confidential contracts into public AI tools. In 60 days, we give everyone safe AI while cutting legal leak risk and capping AI bills at \$15k/month."* |
| *"We have 40% legacy technical debt on an EOL RDBMS."* | *"Our billing database loses security support in 9 months. Upgrading now costs \$250k and prevents a potential \$2M regulatory fine."* |

Notice the formula: **every executive sentence connects technology to one of three things — Money (revenue/cost), Speed (time to market), or Risk (outages/fines/brand trust).**

### Build a Flexible 3-Year Roadmap in 3 Horizons (Now / Next / Later)

Never hand executives a rigid 36-month Gantt chart down to the exact Tuesday in Year 3 — everyone knows the market will change in six months! Instead, use a living **3-Horizon Roadmap**:

- **Now (0–6 Months — Firm Commitments):** Funded projects with clear owners, monthly milestones, and quick visible wins that build executive trust.
- **Next (6–18 Months — Planned Priorities):** Sequenced platform investments tied to next year's business goals, refined every quarter as you learn.
- **Later (18–36 Months — Strategic North Star):** Directional bets (e.g., new markets, full legacy retirement, next-gen AI automation) kept flexible until the time comes.

```mermaid
flowchart LR
    H1["NOW (0–6 Months)<br/>Firm Commitments & Quick Wins<br/>(AI Gateway, Tier-1 Guardrails)"] --> H2["NEXT (6–18 Months)<br/>Core Platform Moves<br/>(Strangler Invoices, Cloud FinOps)"]
    H2 --> H3["LATER (18–36 Months)<br/>Strategic North Star<br/>(ERP Decommission, Global Scale)"]
```

### Leading Through Influence (Without Being Everyone's Boss)

Here is a humbling truth about being an Enterprise Architect: **almost nobody reports to you.** Product VPs control roadmaps, Engineering Directors control developers, and the CFO controls budgets.

If you try to lead by barking orders (*"Because the Architecture Standard says so!"*), teams will tune you out. Real EA leadership runs on **Influence Without Authority** built on four everyday habits:

1. **Listen first, draw second:** Sit with product teams and ops engineers to understand their real daily pain before proposing a blueprint.
2. **Make their job easier:** Bring Paved Roads, reusable templates, and budget backing — people follow leaders who remove obstacles.
3. **Give credit generously:** When a modernization succeeds, put the Product Manager and Engineering Team on stage, not yourself.
4. **Stay calm under pressure:** Be the steady adult in the room who lays out clear options, honest trade-offs, and reversible experiments instead of winning technical arguments.

---

## Easy way to remember this

Use **"G-R-E-N"** — **Gateway, Safe RAG, Executive Language, Now-Next-Later**:

- **G — AI Gateway:** One secure reception desk to strip PII/secrets, route cheap vs. smart models, cap token budgets, and keep audit logs.
- **R — Safe RAG:** Always check the employee's permission badge *before* retrieving company documents for the AI.
- **E — Executive Language:** Translate tech acronyms into **Money, Speed, and Risk** — and lead through trust and influence, not job titles.
- **N — Now / Next / Later:** Replace brittle 3-year schedules with a flexible 3-Horizon Roadmap updated every quarter.

---

## Hands-On Python Labs

Both labs use Python 3's standard library only. Run them to test a working Enterprise AI Gateway (PII redaction + smart cheap/frontier routing + budget cap) and a Permission-Aware Safe RAG filter that blocks accidental secret leaks.

### Lab A — Enterprise AI Gateway (PII Shield, Smart Router & Token Budget Cap)

This script builds a mini AI Gateway that scrubs SSNs and email addresses before calling an LLM, routes easy tasks to a cheap model and hard tasks to a frontier model, and blocks calls once a team hits its monthly dollar budget.

```python
"""Lab 28A: Enterprise AI Gateway — PII Redaction, Smart Model Routing & Budget Cap."""
import re
from dataclasses import dataclass

SSN_RE = re.compile(r"\b\d{3}-\d{2}-\d{4}\b")
EMAIL_RE = re.compile(r"\b[\w.+-]+@[\w-]+\.[\w.-]+\b")

MODEL_COST_PER_1K = {
    "small-fast": 0.0005,     # Cheap model for summaries & tagging
    "frontier-pro": 0.0150,   # 30x pricier model reserved for hard reasoning
}


@dataclass
class TeamBudget:
    team: str
    monthly_limit_usd: float
    spent_usd: float = 0.0


def scrub_pii(text: str) -> tuple[str, int]:
    """Mask SSNs and emails before prompts ever leave the company."""
    redactions = 0
    cleaned, n1 = SSN_RE.subn("[REDACTED_SSN]", text)
    cleaned, n2 = EMAIL_RE.subn("[REDACTED_EMAIL]", cleaned)
    redactions = n1 + n2
    return cleaned, redactions


def route_and_execute(prompt: str, complexity: str, tokens_k: float, budget: TeamBudget) -> dict:
    safe_prompt, redacted = scrub_pii(prompt)
    model = "frontier-pro" if complexity == "hard" else "small-fast"
    est_cost = round(tokens_k * MODEL_COST_PER_1K[model], 4)

    if budget.spent_usd + est_cost > budget.monthly_limit_usd:
        return {"status": "BLOCKED_BUDGET", "model": model, "redacted": redacted, "prompt": safe_prompt}

    budget.spent_usd = round(budget.spent_usd + est_cost, 4)
    return {"status": "ALLOWED", "model": model, "cost_usd": est_cost, "redacted": redacted, "prompt": safe_prompt}


def main() -> None:
    support_budget = TeamBudget(team="customer-support", monthly_limit_usd=0.05)

    r1 = route_and_execute(
        prompt="Summarize ticket for jane.doe@acme.com SSN 123-45-6789.",
        complexity="easy",
        tokens_k=10.0,
        budget=support_budget,
    )
    r2 = route_and_execute(
        prompt="Design a complex multi-region failover plan.",
        complexity="hard",
        tokens_k=2.0,
        budget=support_budget,
    )
    r3 = route_and_execute(
        prompt="Run a huge unapproved batch job.",
        complexity="hard",
        tokens_k=5.0,
        budget=support_budget,
    )

    print("Call 1 (Easy + PII)   :", r1)
    print("Call 2 (Hard Allowed) :", r2)
    print("Call 3 (Over Budget)  :", r3)
    print(f"Final team spend      : ${support_budget.spent_usd:.4f} / ${support_budget.monthly_limit_usd:.2f}")

    assert r1["status"] == "ALLOWED" and r1["model"] == "small-fast"
    assert r1["redacted"] == 2 and "123-45-6789" not in r1["prompt"] and "jane.doe@acme.com" not in r1["prompt"]
    assert r2["status"] == "ALLOWED" and r2["model"] == "frontier-pro"
    assert r3["status"] == "BLOCKED_BUDGET"
    assert support_budget.spent_usd == 0.035
    print("Lab 28A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** One central AI Gateway automatically strips two sensitive PII fields before they leave your network, saves `30x` on token cost by sending the summary to `small-fast`, and halts a runaway batch job before it breaks the team's monthly budget.

### Lab B — Permission-Aware Safe RAG Filter & 3-Horizon Roadmap Sorter

This script verifies that an intern searching company documents *cannot* retrieve executive salary memos (Safe RAG), and organizes enterprise initiatives cleanly into a **Now / Next / Later** 3-Horizon roadmap.

```python
"""Lab 28B: Permission-Aware Safe RAG Retriever & 3-Horizon Roadmap Planner."""
from dataclasses import dataclass


@dataclass(frozen=True)
class KnowledgeDoc:
    doc_id: str
    title: str
    allowed_roles: frozenset[str]
    keywords: frozenset[str]


def safe_rag_retrieve(user_role: str, query_word: str, docs: list[KnowledgeDoc]) -> list[str]:
    """Rule: Check user permission badge BEFORE returning any document to the LLM."""
    q = query_word.lower()
    matched = [
        d.doc_id
        for d in docs
        if user_role in d.allowed_roles and q in d.keywords
    ]
    return matched


def assign_horizon(months_to_start: int) -> str:
    if months_to_start <= 6:
        return "NOW (0-6m: Firm Commitment)"
    if months_to_start <= 18:
        return "NEXT (6-18m: Planned Priority)"
    return "LATER (18-36m: North Star)"


def main() -> None:
    corpus = [
        KnowledgeDoc("DOC-1", "Public Return Policy", frozenset({"intern", "support", "exec"}), frozenset({"policy", "refund"})),
        KnowledgeDoc("DOC-2", "VP Executive Compensation", frozenset({"exec", "hr_director"}), frozenset({"policy", "salary"})),
        KnowledgeDoc("DOC-3", "Support Escalation Playbook", frozenset({"support", "exec"}), frozenset({"policy", "refund", "escalation"})),
    ]

    # Both the intern and the executive ask about "policy"
    intern_docs = safe_rag_retrieve("intern", "policy", corpus)
    exec_docs = safe_rag_retrieve("exec", "policy", corpus)
    print(f"Safe RAG for intern ('policy'): {intern_docs}")
    print(f"Safe RAG for exec   ('policy'): {exec_docs}")

    # Organize 3 strategic initiatives into Now / Next / Later horizons
    initiatives = [
        ("Deploy Enterprise AI Gateway", 2),
        ("Strangler Fig Billing Migration", 10),
        ("Full Legacy ERP Decommission", 24),
    ]
    roadmap = {name: assign_horizon(month) for name, month in initiatives}
    for name, horizon in roadmap.items():
        print(f"  {name:34s} -> {horizon}")

    assert intern_docs == ["DOC-1"]  # Confidential VP pay doc is strictly blocked!
    assert exec_docs == ["DOC-1", "DOC-2", "DOC-3"]
    assert roadmap["Deploy Enterprise AI Gateway"].startswith("NOW")
    assert roadmap["Strangler Fig Billing Migration"].startswith("NEXT")
    assert roadmap["Full Legacy ERP Decommission"].startswith("LATER")
    print("Lab 28B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Even though all three documents match the keyword `"policy"`, the intern's chatbot only receives `DOC-1` — making it physically impossible for the LLM to leak `DOC-2` (Executive Compensation). Meanwhile, the 3-Horizon mapper turns complex multi-year work into a crisp boardroom story.

**3 Quick Practice Ideas:**
1. In Lab A, add a regex pattern to redact hardcoded API keys starting with `sk-` (`sk-[A-Za-z0-9]+`) before prompts hit the LLM.
2. In Lab B, add a `department` attribute so a Finance manager cannot see HR medical leave documents even if both have the `manager` role.
3. Rewrite one technical project you are working on right now into a **2-sentence CEO pitch** using only Money, Speed, and Risk — zero technical acronyms!

---

## Review & Interview Q&A

**Q1: Why is banning generative AI tools usually a terrible enterprise strategy?**  
**A:** Employees still need to move fast, so bans push usage underground into **Shadow AI** (personal accounts, unlogged prompts, pasted company secrets). Giving staff a safe, fast **AI Gateway** brings AI into the light where you can protect data and control bills.

**Q2: What are the four core jobs of an Enterprise AI Gateway?**  
**A:** Masking PII/secrets before prompts leave the company, routing simple vs. hard prompts to cheap vs. frontier models, enforcing team token budgets/rate limits, and writing compliance audit logs.

**Q3: What is the single biggest security bug in enterprise RAG systems, and how do you fix it?**  
**A:** Indexing restricted documents (like payroll or M&A plans) into a shared search index without access controls, allowing any employee to trick the chatbot into revealing secrets. Fix it with **Safe RAG**: enforce the asking user's real permissions (ACLs) *before* documents reach the LLM.

**Q4: Why do 3-Horizon Roadmaps (Now / Next / Later) beat rigid 3-year Gantt charts?**  
**A:** Business priorities and technology shift every few quarters. A 3-Horizon roadmap gives firm dates only for the next 6 months ("Now"), keeps 6–18 months ("Next") well-sequenced, and treats 18–36 months ("Later") as a flexible North Star you can adjust cleanly.

**Q5: How can an Enterprise Architect get busy teams to follow a strategy when nobody reports to them?**  
**A:** Through **Influence Without Authority**: listen to teams' real bottlenecks first, provide Paved Roads that make their lives easier, translate technical tradeoffs into business outcomes (Money, Speed, Risk), and share credit generously.

---

## 30-second chapter cheat sheet

- **Tame Shadow AI with an AI Gateway:** Scrub PII/secrets, route easy work to cheap models and hard work to frontier models, cap token bills, and log every request.
- **Make RAG Safe:** Check the asking employee's access permissions *before* retrieving company documents so chatbots never leak private data.
- **Speak Boardroom English:** Frame every architecture pitch around **Money, Speed, and Risk** — leave internal tech jargon outside the boardroom.
- **Plan in 3 Horizons (Now / Next / Later)** and lead by **making teams faster**, not by pulling rank.
- **Congratulations — you have finished all seven theory parts of Enterprise Architecture!** In Part 8, we put every skill to work across six real-world practice scenarios, stepping smoothly from Level 1 to Level 6.

**Next chapter — Practice 1 (Level 1) — Fixing a Slow Architecture Review Board.**

---

## References

- OWASP Top 10 for Large Language Model Applications (Sensitive Data Disclosure & RAG Security) — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- NIST AI Risk Management Framework (AI RMF 1.0) — https://www.nist.gov/itl/ai-risk-management-framework
- Gregor Hohpe, *The Software Architect Elevator* (O'Reilly, 2020 — Communicating with Executives & Leading Without Authority)
- Chip Huyen, *AI Engineering* (O'Reilly, 2025 — RAG, Guardrails, Routing & Evaluation)
- FinOps Foundation: *Managing AI & LLM Token Spend* — https://www.finops.org/
