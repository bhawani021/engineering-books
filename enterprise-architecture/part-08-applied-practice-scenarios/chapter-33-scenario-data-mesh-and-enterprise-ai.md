# Chapter 33 — Practice 5 (Level 5) — Building a Data Mesh and Safe Enterprise AI Platform

*Enterprise Architecture: From Zero to Expert · Part 8 — Step-by-Step Practice Scenarios*  
**Bhawani Shanker**

> **Where we are:** Step 33 of 34 · Part 8 (Practice Scenarios — Level 5 of 6) · Skills practiced: Ch 10, 11, 12, 19, 26, 28 · Next: Practice 6 (Master Capstone) — Chief Architect 3-Year Transformation Roadmap (Ch 34)  
> **One-sentence big idea:** Unblock analytics and stop shadow AI leaks by publishing domain-owned **Data Products** guarded by CI contracts and funneling every LLM call through one **Enterprise AI Gateway**.

---

## The Situation (Plain Brief)

Meet **Meridian Industrial**, a `$650M` B2B equipment and maintenance company with four operating divisions: **Sales**, **Supply Chain**, **Field Service**, and **Finance**.

Right now, two separate fires are burning at the exact same time:

1. **A 6-month central data backlog (Ch 10 & 11):** One overworked 12-person central Data Warehouse team builds every pipeline for the whole company. Whenever Sales or Field Service renames a database column, downstream Finance dashboards break silently—and the four divisions can't even agree on one customer count.
2. **Shadow AI chaos (Ch 12, 19, 26, 28):** Tired of waiting on IT, business teams launched **12 unapproved AI pilots** on corporate credit cards. Staff are pasting private supplier contracts and customer PII straight into external LLMs. Worse, one homegrown RAG chatbot ignores document permissions—allowing a summer intern to search confidential CFO board memos—while untracked LLM bills hit **`$140,000/month`**.

The CEO asks you for one connected architecture that fixes both problems in **9 months** without banning AI innovation.

---

## What Is Broken Today (As-Is)

Both crises come from the same root cause: **central bottlenecks on good work, and zero guardrails on risky work**.

- **Central ETL bottleneck:** The central data team tries to understand schemas owned by four divisions they don't sit inside. Tickets queue up for 6 months, and nobody owns upstream data quality.
- **No Data Contracts:** App teams deploy schema changes with zero warning, breaking nightly reports and AI pipelines downstream.
- **12 direct-to-vendor LLM paths:** Teams hardcode personal API keys directly to outside AI vendors—bypassing identity (SSO), PII scrubbing, audit logs, and FinOps budgets.
- **Unsafe RAG retrieval:** Vector databases index all company PDFs in one flat bucket without checking who is allowed to read each document.
- **Frontier-model waste:** Every simple FAQ lookup or ticket summary calls the priciest reasoning model (`$15/1M` tokens) instead of a fast small model (`$0.25/1M` tokens).

```mermaid
flowchart LR
    subgraph DataFire["Crisis 1: Central Data Bottleneck"]
        Divs["4 Divisions (Sales, Supply, Service, Finance)"] -->|"Unannounced Schema Changes"| CentralDW["12-Person Central DW Team (6-Month Backlog)"]
        CentralDW --> BrokenBI["Broken Reports & Conflicting Customer Counts"]
    end

    subgraph AIFire["Crisis 2: 12 Shadow AI Pilots ($140k/mo)"]
        Staff["Employees + Interns"] -->|"Pastes Private Contracts & PII"| Pilots["12 Unapproved AI Bots (Credit Card Keys)"]
        FlatVec["Flat Vector DB (No Document ACLs!)"] --> Pilots
        Pilots -->|"All Prompts -> Priciest Frontier LLM"| ExtLLM["External LLM Vendors (No Audit / No Budget Cap)"]
    end
```

---

## Our Target Plan & Key ADR

We solve both problems together by pairing a **Pragmatic Data Mesh (Ch 10–12)** with a mandatory **Enterprise AI Gateway (Ch 19, 26, 28)**:

1. **Domain-Owned Data Products + CI Data Contracts (Ch 10, 11, 12):**
   - Each division publishes clean, documented **Data Products** (`customers_golden_dp`, `b2b_orders_dp`, `service_tickets_dp`) linked by one MDM golden `customer_id` (Ch 10).
   - Every Data Product ships with a **Data Contract** (schema, owner, freshness SLA, PII tags, upstream lineage) enforced automatically in CI/CD. Breaking a column fails the pull request *before* production.
   - The 12-person central data team stops writing endless one-off ETL scripts and becomes a **Self-Serve Data Platform Team** offering templates, catalog discovery, and contract checks.
2. **One Central Enterprise AI Gateway (Ch 19, 26, 28):**
   - Network egress blocks direct external LLM calls; every approved AI app routes through the **AI Gateway** with corporate SSO identity.
   - The gateway runs **four automatic checks** on every single request:
     1. **PII Scrubber (Ch 12):** Masks emails, phone numbers, SSNs, and tax IDs *before* any prompt reaches an LLM.
     2. **ACL-Safe RAG Filter (Ch 19):** Checks the user's SSO groups against document access lists *before* vector retrieval—so restricted CFO memos never even enter the prompt context.
     3. **Smart Model Router (Ch 26 FinOps):** Routes simple classification, extraction, and FAQ tasks to a fast small model (`$0.25/1M` tokens) and reserves frontier models (`$15/1M` tokens) strictly for complex multi-step reasoning.
     4. **Department Token Budgets & Audit Log (Ch 26 & 28):** Tracks real-time spend per department, enforces monthly caps, and logs metadata for security audits.

```mermaid
flowchart TB
    subgraph Mesh["Pillar 1: Domain Data Mesh (Ch 10-12)"]
        S["Sales Data Product + CI Contract"] --> Cat["Self-Serve Data Catalog & Lineage"]
        F["Field Service Data Product + CI Contract"] --> Cat
        M["Golden Customer MDM (Ch 10)"] --> Cat
    end

    Cat --> Vec["ACL-Tagged Enterprise Vector Index"]

    subgraph Gateway["Pillar 2: Enterprise AI Gateway (Ch 19, 26, 28)"]
        User["SSO User (Role + Dept)"] --> Scrub["1. PII Scrubber"]
        Scrub --> ACL["2. Pre-Retrieval ACL RAG Check"]
        Vec --> ACL
        ACL --> Route["3. Smart Model Router + 4. Dept Budget Cap"]
    end

    Route -->|"Simple Tasks ($0.25/1M)"| Small["Small Fast LLM"]
    Route -->|"Complex Reasoning ($15/1M)"| Frontier["Frontier LLM"]
```

### Key Decision — ADR-033: Domain Data Products & Mandatory AI Gateway Over Central Scaling and Open LLM Keys

- **Status:** Accepted · **Door type (Ch 23):** Two-way door for model vendors behind the gateway; strategic shift for data ownership
- **Context:** Meridian faces a 6-month analytics backlog, silent schema breakages, PII leaks in 12 shadow AI pilots, ACL leaks in RAG search, and `$140k/mo` untracked LLM spend.
- **Decision:** Shift data ownership to domain Data Products with CI Data Contracts, and mandate all enterprise AI traffic flow through one central AI Gateway enforcing PII scrubbing, pre-retrieval ACLs, model tiering, and department budgets.
- **Trade-offs accepted:** Product engineering teams now spend `~10%` of sprint capacity maintaining their Data Contracts, and AI teams must register apps on the gateway (a 1-day self-serve flow) instead of swiping a credit card.
- **Why it wins:** Analytics delivery drops from 6 months to 2 weeks, PII and ACL leaks stop immediately, and AI bills drop by over `55%` in the first quarter.

---

## Step-by-Step Rollout (9-Month Plan)

We **stop the AI bleeding first** (fastest ROI and biggest legal risk), then scale the Data Mesh behind it:

```mermaid
flowchart LR
    W1["Months 1-3: Launch AI Gateway & Retire Shadow Keys"] --> W2["Months 4-6: First 3 Domain Data Products + CI Contracts"]
    W2 --> W3["Months 7-9: ACL-Safe RAG + All 4 Divisions Self-Serve"]
```

- **Months 1–3 (Stop Shadow AI & Cut Spend):** Launch the Enterprise AI Gateway as a smooth "paved road" (Ch 20). Migrate the 4 genuinely valuable pilots onto it, shut down the 8 redundant/unsafe pilots, and block raw external LLM keys at the egress proxy. Monthly spend drops from `$140k` to `~$55k` immediately.
- **Months 4–6 (Launch First 3 Data Products):** Transition the central warehouse team into the **Self-Serve Data Platform Team**. Publish three flagship Data Products—`Customer Golden Record`, `B2B Orders`, and `Field Service Tickets`—with CI Data Contracts and automated lineage tracking.
- **Months 7–9 (Connect Mesh to Safe AI):** Feed certified Data Products into the ACL-tagged vector store. Onboard all four divisions to publish new Data Products self-serve, and institute monthly FinOps token-budget reviews with division VPs.

---

## Easy way to remember this

Think of **a Farmers' Market with Airport Security**—or the four-letter rule **C-P-A-B**:

- **C — Contracts on Data Products:** Domains own their produce stall, and CI checks the freshness and label before anything hits the shelf.
- **P — PII Scrubbed first:** Mask personal details *before* any prompt leaves your building.
- **A — ACL Checked before RAG:** Check the user's badge *before* pulling documents out of the vector store—never trust the LLM to hide secrets it already read!
- **B — Budgets & Model Routing:** Don't hire a `$15` brain surgeon to answer a `$0.25` FAQ; cap every department's monthly spend.

---

## Hands-On Labs (Run Them Yourself!)

Both labs use only Python 3's standard library. Save either script to a `.py` file and run `python3 <file>.py`.

### Lab 33A — Data Product Contract & Lineage Gatekeeper

This lab runs as a CI/CD check for Meridian's Data Mesh. It verifies every Data Product has an owner, valid freshness SLA, PII tags, registered lineage, and **zero breaking schema changes** compared to the live contract.

```python
from dataclasses import dataclass, field


@dataclass
class DataContract:
    product_name: str
    domain_owner: str
    freshness_sla_minutes: int
    schema: dict[str, str]  # column_name -> data_type
    pii_columns: set[str]
    upstream_sources: list[str] = field(default_factory=list)


def validate_contract_pr(
    live_contract: DataContract | None,
    proposed: DataContract,
) -> tuple[bool, list[str]]:
    errors: list[str] = []

    if not proposed.domain_owner.strip():
        errors.append("Missing domain_owner")
    if not (1 <= proposed.freshness_sla_minutes <= 1440):
        errors.append("freshness_sla_minutes must be 1..1440")
    if not proposed.upstream_sources:
        errors.append("Missing upstream_sources (lineage is mandatory)")
    unknown_pii = proposed.pii_columns - set(proposed.schema)
    if unknown_pii:
        errors.append(f"Unknown PII columns: {sorted(unknown_pii)}")

    for col in proposed.schema:
        if any(k in col.lower() for k in ("email", "phone", "ssn")) and col not in proposed.pii_columns:
            errors.append(f"Column '{col}' looks like PII but is missing from pii_columns tag")

    if live_contract is not None:
        for col, old_type in live_contract.schema.items():
            if col not in proposed.schema:
                errors.append(f"BREAKING CHANGE: Removed existing column '{col}'")
            elif proposed.schema[col] != old_type:
                errors.append(f"BREAKING CHANGE: Column '{col}' type {old_type} -> {proposed.schema[col]}")

    return (len(errors) == 0), errors


def main() -> None:
    live_orders = DataContract(
        "b2b_orders_dp", "Sales Analytics", 30,
        {"order_id": "str", "golden_customer_id": "str", "amount_usd": "float", "buyer_email": "str"},
        {"buyer_email"}, ["erp_orders_cdc", "mdm_customer_golden"],
    )
    # Safe PR: adds one optional column without removing or changing live fields
    safe_update = DataContract(
        "b2b_orders_dp", "Sales Analytics", 30,
        {"order_id": "str", "golden_customer_id": "str", "amount_usd": "float",
         "buyer_email": "str", "discount_tier": "str"},
        {"buyer_email"}, ["erp_orders_cdc", "mdm_customer_golden"],
    )
    # Unsafe PR: renames 'amount_usd' (breaks Finance!), drops email, adds untagged phone PII
    breaking_update = DataContract(
        "b2b_orders_dp", "Sales Analytics", 30,
        {"order_id": "str", "golden_customer_id": "str", "total_usd": "float", "buyer_phone": "str"},
        set(), [],
    )

    ok_safe, errs_safe = validate_contract_pr(live_orders, safe_update)
    ok_bad, errs_bad = validate_contract_pr(live_orders, breaking_update)

    print(f"Safe PR status: {'PASS' if ok_safe else 'FAIL'} (errors={len(errs_safe)})")
    print(f"Breaking PR status: {'PASS' if ok_bad else 'BLOCKED'} (errors={len(errs_bad)})")
    for err in errs_bad:
        print(f"  x {err}")

    assert ok_safe is True and len(errs_safe) == 0
    assert ok_bad is False
    assert any("amount_usd" in e for e in errs_bad)
    assert any("buyer_phone" in e for e in errs_bad)
    assert any("lineage" in e for e in errs_bad)
    print("Lab 33A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Additive schema evolution (`safe_update`) ships in minutes without waiting on a central warehouse team, while a breaking column rename, untagged PII field, and missing lineage (`breaking_update`) are caught automatically in CI.

---

### Lab 33B — Safe AI Gateway: PII Scrubber, ACL-Safe RAG, Model Cost Router & Token Budget Cap

This lab simulates Meridian's **Enterprise AI Gateway** handling live prompts across roles (`intern`, `sales_rep`, `cfo`). It scrubs PII, enforces document ACLs *before* RAG retrieval, picks the cheapest capable model, and enforces hard department budgets.

```python
from dataclasses import dataclass
import re

EMAIL_RE = re.compile(r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}")
SSN_RE = re.compile(r"\b\d{3}-\d{2}-\d{4}\b")


@dataclass
class DocChunk:
    doc_id: str
    title: str
    allowed_roles: set[str]
    snippet: str


@dataclass
class GatewayResponse:
    allowed: bool
    reason: str
    scrubbed_prompt: str
    retrieved_docs: list[str]
    model_used: str
    cost_usd: float


class EnterpriseAIGateway:
    MODEL_PRICE_PER_1K_TOKENS = {
        "small-fast": 0.00025,    # $0.25 / 1M tokens for FAQs & summaries
        "frontier-pro": 0.01500,  # $15.00 / 1M tokens for deep reasoning
    }

    def __init__(self, knowledge_base: list[DocChunk], dept_budgets: dict[str, float]) -> None:
        self.kb = knowledge_base
        self.dept_budgets = dict(dept_budgets)
        self.dept_spend: dict[str, float] = {d: 0.0 for d in dept_budgets}

    def scrub_pii(self, text: str) -> str:
        text = EMAIL_RE.sub("[REDACTED_EMAIL]", text)
        text = SSN_RE.sub("[REDACTED_SSN]", text)
        return text

    def retrieve_acl_safe(self, user_role: str) -> list[str]:
        # Pre-retrieval ACL check: only docs matching user_role can enter context
        return [doc.doc_id for doc in self.kb if user_role in doc.allowed_roles]

    def route_model(self, complexity: str) -> str:
        return "frontier-pro" if complexity == "complex" else "small-fast"

    def handle_request(
        self,
        user_role: str,
        department: str,
        raw_prompt: str,
        complexity: str,
        estimated_tokens: int,
    ) -> GatewayResponse:
        scrubbed = self.scrub_pii(raw_prompt)
        model = self.route_model(complexity)
        cost = round((estimated_tokens / 1000.0) * self.MODEL_PRICE_PER_1K_TOKENS[model], 4)

        # Enforce hard department budget cap before calling any LLM
        if self.dept_spend[department] + cost > self.dept_budgets[department]:
            return GatewayResponse(
                allowed=False,
                reason=f"Budget cap exceeded for {department} (${self.dept_budgets[department]:.2f})",
                scrubbed_prompt=scrubbed,
                retrieved_docs=[],
                model_used="NONE",
                cost_usd=0.0,
            )

        docs = self.retrieve_acl_safe(user_role)
        self.dept_spend[department] = round(self.dept_spend[department] + cost, 4)
        return GatewayResponse(
            allowed=True,
            reason="OK",
            scrubbed_prompt=scrubbed,
            retrieved_docs=docs,
            model_used=model,
            cost_usd=cost,
        )


def main() -> None:
    kb = [
        DocChunk("DOC-FAQ-01", "Pump Maintenance Guide", {"intern", "sales_rep", "cfo"}, "Change oil every 500 hrs."),
        DocChunk("DOC-SALES-02", "Enterprise Pricing Sheet", {"sales_rep", "cfo"}, "Tier-1 discount max 12%."),
        DocChunk("DOC-CFO-99", "Q4 Acquisition Board Memo", {"cfo"}, "Confidential target valuation $90M."),
    ]
    gateway = EnterpriseAIGateway(kb, dept_budgets={"Sales": 5.00, "Finance": 20.00, "Support": 0.02})

    # 1. Intern asks FAQ with accidental PII -> scrubbed, routed to small model, CFO memo hidden!
    r1 = gateway.handle_request(
        user_role="intern",
        department="Sales",
        raw_prompt="Summarize pump guide for john.doe@acme.com (SSN 123-45-6789)",
        complexity="simple",
        estimated_tokens=4000,
    )
    print("Intern call:", r1.model_used, "| docs:", r1.retrieved_docs, "| prompt:", r1.scrubbed_prompt)
    assert "[REDACTED_EMAIL]" in r1.scrubbed_prompt and "[REDACTED_SSN]" in r1.scrubbed_prompt
    assert r1.retrieved_docs == ["DOC-FAQ-01"]
    assert "DOC-CFO-99" not in r1.retrieved_docs
    assert r1.model_used == "small-fast"

    # 2. CFO runs complex financial analysis -> frontier model allowed, sees CFO memo
    r2 = gateway.handle_request(
        user_role="cfo",
        department="Finance",
        raw_prompt="Compare Q4 acquisition scenarios against discount policy",
        complexity="complex",
        estimated_tokens=10000,
    )
    print(f"CFO call: {r2.model_used} | docs: {r2.retrieved_docs} | cost: ${r2.cost_usd:.4f}")
    assert r2.model_used == "frontier-pro"
    assert "DOC-CFO-99" in r2.retrieved_docs

    # 3. Over-budget request in Support is blocked cleanly
    r3 = gateway.handle_request(
        user_role="sales_rep",
        department="Support",
        raw_prompt="Deep multi-year risk forecast",
        complexity="complex",
        estimated_tokens=5000,
    )
    print("Over-budget call:", r3.allowed, "|", r3.reason)
    assert r3.allowed is False
    print("Lab 33B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** One clean gateway simultaneously stops PII leaks (`[REDACTED_EMAIL]`), prevents the intern from ever retrieving `DOC-CFO-99`, cuts routine prompt cost by `60x` via `small-fast`, and enforces hard FinOps caps per department.

**3 Quick Practice Ideas:**
1. In Lab 33A, add a rule requiring `freshness_sla_minutes <= 60` for any Data Product feeding real-time AI RAG indexes.
2. In Lab 33B, add a **credit-card number scrubber** regex (`\b(?:\d[ -]*?){13,16}\b`) and verify card digits are replaced with `[REDACTED_CARD]`.
3. Calculate how much Meridian saves per month if `80%` of its prompts shift from `frontier-pro` (`$15/1M`) to `small-fast` (`$0.25/1M`).

---

## 5 Realistic Panel & Executive Questions

**Q1 (VP of Sales): "Why can't my team just keep using our own OpenAI credit-card account? A central gateway sounds slow."**  
**A:** The gateway adds less than 40 milliseconds and gives your team *instant* access to multiple approved models with zero procurement delay. Direct credit-card keys expose customer PII, leave us with zero audit trail during a security review, and already ran our bill to `$140k/month`.

**Q2 (Head of Data Engineering): "Isn't Data Mesh just extra work for product teams who already have full backlogs?"**  
**A:** Today product teams already waste hours answering urgent Slack messages when their silent schema changes break Finance dashboards. A small CI Data Contract takes 30 minutes to set up once, eliminates surprise fire drills, and removes the 6-month central bottleneck.

**Q3 (CISO): "Couldn't we just tell the LLM in the system prompt, 'Do not reveal CFO documents to interns'?"**  
**A:** Never! Prompt instructions are easily tricked by prompt injection attacks. True security enforces document ACLs **before retrieval**—if an intern does not have permission to read a memo, those text chunks must never enter the LLM's context window at all.

**Q4 (CFO): "How quickly will the Enterprise AI Gateway pay for itself?"**  
**A:** In under 90 days. Simply routing routine summaries and FAQs from frontier models to small models—plus killing duplicate shadow pilots—cuts monthly LLM spend by more than `55%` (over `$75k/month` saved), while reducing legal breach risk dramatically.

**Q5 (Chief Data Officer): "If every division owns its own Data Products, how do we stop Customer IDs from drifting apart again?"**  
**A:** That is why Data Mesh pairs with **MDM (Ch 10)**—federated ownership does not mean anarchy. Every domain Data Product is required by CI contract to link customer records to our single `golden_customer_id`, keeping company-wide reporting consistent.

---

## 30-second scenario cheat sheet

- **Unblock analytics with Data Products:** Let each business domain own its data and ship changes fast without waiting 6 months on one central ETL team.
- **Enforce Data Contracts in CI/CD:** Automatically block breaking column renames, untagged PII, and missing lineage before deployment.
- **Funnel all AI through one Enterprise AI Gateway:** Shut down shadow API keys and give teams one fast, approved paved road.
- **Apply the 4 Gateway Guardrails (`P-A-R-B`):** Scrub **P**II first, check **A**CLs before RAG retrieval, **R**oute simple tasks to small models, and cap department **B**udgets.
- **Keep MDM Golden IDs (Ch 10):** Tie federated Data Products together with one authoritative `golden_customer_id`.

**Next chapter — Practice 6 (Master Capstone) — Chief Architect 3-Year Transformation Roadmap.**

---

## References

- Zhamak Dehghani, *Data Mesh: Delivering Data-Driven Value at Scale* (O'Reilly, 2022)
- Andrew Jones, *Driving Data Quality with Data Contracts* (Packt, 2023)
- OWASP Foundation: *OWASP Top 10 for Large Language Model Applications* — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- NIST: *Artificial Intelligence Risk Management Framework (AI RMF 1.0)* — https://www.nist.gov/itl/ai-risk-management-framework
- FinOps Foundation: *FinOps for AI — Managing Cloud and Token Economics* — https://www.finops.org/
