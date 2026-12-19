# Chapter 12 — Data Governance, Privacy, and Country Rules

*Enterprise Architecture: From Zero to Expert · Part 3 — Pillar 2 (D): Data Architecture*  
**Bhawani Shanker**

> **Where we are:** Step 12 of 34 · Pillar 2 of 4 (D in B-D-A-T: Data) · Previously: Analytics Platforms: Warehouses, Lakes, Lakehouses, and Data Mesh (Ch 11) · Now: Data Governance, Privacy, and Country Rules · Next: Managing the Application Portfolio (Ch 13)  
> **One-sentence big idea:** Good data governance is not red tape—it is clear ownership, simple sensitivity labels, traceable lineage, and built-in privacy and country rules so teams move fast without breaking the law.

---

## Lightweight Data Governance: Three Clear Jobs

Mention "Data Governance" and engineers picture endless committees and 40-page PDFs. Real governance is the exact opposite. Think of it like running a well-organized restaurant kitchen: everyone knows who sets the recipe rules, who checks food freshness, and who keeps the ovens safe.

You only need **three clear roles** for every important dataset:

| Role | Plain-English job | Who usually holds it |
|---|---|---|
| **Data Owner** | **Decides the rules** — who may access the data and how long we keep it | Business leader (e.g., VP of Finance) |
| **Data Steward** | **Watches quality** — defines business terms, fixes duplicates, reviews quality alerts | Domain analyst or product operations lead |
| **Data Custodian** | **Runs the servers** — implements encryption, backups, access controls, and retention jobs | Platform, DBA, or Cloud Security engineer |

```mermaid
flowchart LR
    O["Data Owner (Business Leader: Decides Rules)"] --> S["Data Steward (Caretaker: Watches Quality & Definitions)"]
    S --> C["Data Custodian (Engineer: Enforces Security & Storage)"]
    C -.->|"Audit & Quality Reports"| O
```

Notice the clean split: engineers should never have to guess legal policy, and business leaders should never have to configure database encryption keys.

---

## Four Sensitivity Stickers: Data Classification

You don't lock a public takeout menu inside a bank vault, and you don't leave customer passport scans on a lobby desk. **Data Classification** puts one of four simple stickers on every dataset so security controls apply automatically:

1. **Public:** Safe for the entire internet (product catalog, marketing blog, press releases).
2. **Internal:** For employees and contractors only (org charts, internal runbooks, sprint boards).
3. **Confidential:** Business-sensitive secrets (pricing formulas, supplier contracts, unreleased quarterly earnings).
4. **Restricted / `PII`:** **Personally Identifiable Information** and regulated secrets—names paired with phone/email, passport or Aadhaar numbers, SSNs, health records, or card tokens. Requires strict encryption, masking in non-production environments, least-privilege access, and full audit logs.

---

## Data Lineage and the Six Simple Quality Checks

Imagine the CFO looks at the board slide and asks: *"Why did Europe revenue drop 12% this morning—and where did this number even come from?"*

**Data Lineage** is the farm-to-table nutrition label for your numbers. It traces every report field backward through every SQL transform and pipeline right back to the raw source table. Without lineage, debugging a broken executive metric takes three days of Slack detective work.

Alongside lineage, measure **Data Quality** using six plain-English checks:

| Quality check | Plain-English question | Everyday example |
|---|---|---|
| **Completeness** | Are required fields filled in? | No blank `email` or `order_id` |
| **Accuracy** | Does it match the real world? | Charged `$50` matches the bank settlement |
| **Consistency** | Do two systems tell the same story? | CRM and Billing show the same customer status |
| **Timeliness** | Is it fresh enough to act on? | Fraud feed updated within 5 minutes |
| **Uniqueness** | Are there duplicate rows? | One record per `order_id` |
| **Validity** | Does it match allowed rules/codes? | Country is `IN` or `US`, not `"??? "` |

---

## Keeping vs. Deleting: Retention, Legal Holds, and Crypto-Shredding

Keeping data forever is not "playing it safe"—it is storing radioactive waste. Data you no longer hold cannot be stolen in a breach.

- **Retention Schedule:** A written expiry timer per dataset (e.g., keep raw click logs 90 days; keep tax invoices 7 years as required by law; auto-delete after expiry).
- **Legal Hold:** A sudden "pause button" on deletion when a regulator or lawsuit requires preserving specific records untouched.
- **Right-to-Erasure & `Crypto-Shredding`:** Privacy laws let customers say, *"Delete all my personal data."* That is easy in a live database—but what about immutable read-only backups from last month? You can't rewrite a thousand archived backup tapes!

The clever engineering solution is **`Crypto-Shredding`**: encrypt each user's `PII` with **their own unique encryption key** stored in a Key Management Service (`KMS`). When the user asks to be erased, you delete their live row **and destroy their unique key**. Instantly, every old backup copy of their `PII` turns into permanently unreadable scrambled noise.

```mermaid
flowchart LR
    U["User PII (Name, Email, Phone)"] -->|"Encrypt with User Key K_42"| B["Live DB & Immutable Backups (Ciphertext)"]
    KMS["Key Vault (Stores K_42)"] -->|"Erasure Request: Destroy K_42"| X["Key Gone Forever"]
    X -.->|"Result"| B2["Old Backups = Unreadable Noise (Crypto-Shredded)"]
```

Think of it like locking each guest's diary in its own tiny steel box: instead of hunting down every photocopy of the locked box across ten warehouses, you simply melt the only key.

---

## Country Data Rules: Sovereignty, GDPR, and India DPDP

Data does not float in a lawless cloud. Every country has rules about where its citizens' personal data can live and travel—called **Data Sovereignty** (the data obeys the laws of the country it sits in) and **Data Residency** (keeping data physically inside a chosen border).

- **EU `GDPR` (General Data Protection Regulation):** Requires clear user consent, purpose limitation, right-to-erasure, 72-hour breach reporting, and strict rules before moving EU citizens' personal data outside the European Economic Area.
- **India `DPDP` (Digital Personal Data Protection Act):** Requires clear, affirmative consent in plain language, strong security safeguards, breach notification, parental consent for children, and compliance with government restrictions on cross-border transfers (alongside RBI payment localization rules).

How do global companies stay fast *and* legal? **Regional Pinning**: route each user's personal records to a local regional data cell (`eu-central` for EU users, `ap-south` for Indian users) and only send *anonymized* totals (like "420 orders in Berlin") to global dashboards.

```mermaid
flowchart TD
    G["Global Router (Checks User Country)"]
    G -->|"EU Citizen (GDPR)"| EU["EU Region Cell (PII Stays in EU)"]
    G -->|"India Citizen (DPDP)"| IN["India Region Cell (PII Stays in India)"]
    EU -->|"Anonymized Counts Only"| BI["Global Executive Dashboard (Zero PII)"]
    IN -->|"Anonymized Counts Only"| BI
```

---

## Easy way to remember this

- **Three governance jobs = O-S-C:** **O**wner makes rules, **S**teward checks quality, **C**ustodian guards servers.
- **Four stickers = P-I-C-R:** **P**ublic, **I**nternal, **C**onfidential, **R**estricted (`PII`).
- **Six quality checks = C-A-C-T-U-V:** Completeness, Accuracy, Consistency, Timeliness, Uniqueness, Validity.
- **Crypto-Shredding rule:** **"Melt the user's key, not the whole backup archive."**
- **Country rule:** **Pin personal data locally; roll up anonymous numbers globally.**

---

## Hands-On Labs

### Lab A — Data Quality Scorer (6 Checks) + Column Lineage Tracer

This lab scores a customer dataset across all 6 data quality dimensions and traces an executive dashboard KPI backward to its exact raw source tables.

```python
# Lab A: 6-dimension Data Quality check + Backward Data Lineage tracer
VALID_COUNTRIES = {"IN", "EU", "US"}


def score_data_quality(rows: list[dict], expected_emails: dict[str, str], max_age_min: int) -> dict[str, float]:
    n = len(rows)
    seen_ids: set[str] = set()
    complete = accurate = consistent = timely = unique = valid = 0

    for r in rows:
        if r.get("id") and r.get("email") and r.get("country"):
            complete += 1
        # Accuracy: email matches verified external directory
        if expected_emails.get(r["id"]) == r.get("email"):
            accurate += 1
        # Consistency: billing and CRM status agree
        if r.get("crm_status") == r.get("billing_status"):
            consistent += 1
        if r.get("age_minutes", 999) <= max_age_min:
            timely += 1
        if r["id"] not in seen_ids:
            unique += 1
            seen_ids.add(r["id"])
        if r.get("country") in VALID_COUNTRIES:
            valid += 1

    return {
        "completeness": round(complete / n, 2),
        "accuracy": round(accurate / n, 2),
        "consistency": round(consistent / n, 2),
        "timeliness": round(timely / n, 2),
        "uniqueness": round(unique / n, 2),
        "validity": round(valid / n, 2),
    }


def trace_lineage(target: str, parents_map: dict[str, list[str]]) -> list[str]:
    """Walk backward from a dashboard KPI to every upstream raw source."""
    sources: list[str] = []
    stack = [target]
    visited: set[str] = set()
    while stack:
        node = stack.pop()
        if node in visited:
            continue
        visited.add(node)
        upstream = parents_map.get(node, [])
        if not upstream:
            sources.append(node)
        else:
            stack.extend(upstream)
    return sorted(sources)


if __name__ == "__main__":
    sample_rows = [
        {"id": "c1", "email": "a@co.com", "country": "IN", "crm_status": "ACTIVE", "billing_status": "ACTIVE", "age_minutes": 3},
        {"id": "c2", "email": "b@co.com", "country": "EU", "crm_status": "ACTIVE", "billing_status": "PAUSED", "age_minutes": 4},
        {"id": "c3", "email": "", "country": "ZZ", "crm_status": "ACTIVE", "billing_status": "ACTIVE", "age_minutes": 45},
        {"id": "c1", "email": "a@co.com", "country": "IN", "crm_status": "ACTIVE", "billing_status": "ACTIVE", "age_minutes": 3},  # Dup
    ]
    verified = {"c1": "a@co.com", "c2": "b@co.com", "c3": "c@co.com"}
    scores = score_data_quality(sample_rows, verified, max_age_min=15)
    print("Quality scores:", scores)

    lineage_graph = {
        "board_revenue_kpi": ["gold_daily_revenue"],
        "gold_daily_revenue": ["silver_orders", "ref_fx_rates"],
        "silver_orders": ["bronze_checkout_cdc", "bronze_refunds_cdc"],
    }
    raw_sources = trace_lineage("board_revenue_kpi", lineage_graph)
    print("Raw sources for board_revenue_kpi:", raw_sources)

    assert scores == {
        "completeness": 0.75,
        "accuracy": 0.75,
        "consistency": 0.75,
        "timeliness": 0.75,
        "uniqueness": 0.75,
        "validity": 0.75,
    }
    assert raw_sources == ["bronze_checkout_cdc", "bronze_refunds_cdc", "ref_fx_rates"]
    print("Lab A: PASS")
```

**What just happened:** The scorer quantified all six quality checks—exposing the missing email, invalid country `"ZZ"`, stale 45-minute row, CRM/Billing mismatch, and duplicate `c1`—while the lineage tracer immediately mapped `board_revenue_kpi` back to its three exact raw upstream feeds.

**Three quick practice ideas:**
1. Add a minimum quality gate (e.g., fail the pipeline if `uniqueness < 0.99` or `validity < 1.0`).
2. Add *forward* impact analysis: given `ref_fx_rates`, list every downstream Gold table and dashboard that will break if it goes stale.
3. Tag each source in `lineage_graph` with its `Data Owner` so alerts page the right leader automatically.

---

### Lab B — Regional Residency Guard, Legal Hold, and Crypto-Shredding

This lab enforces EU `GDPR` and India `DPDP` regional pinning, protects records under Legal Hold from automatic retention expiry, and demonstrates per-user **Crypto-Shredding** on an immutable backup.

```python
# Lab B: Data sovereignty pinning + Retention/Legal Hold + Crypto-Shredding
import base64
import hashlib
import secrets

ALLOWED_REGION = {"EU": "eu-central", "IN": "ap-south", "US": "us-east"}


def check_residency(user_country: str, target_region: str) -> None:
    required = ALLOWED_REGION[user_country]
    if target_region != required:
        raise PermissionError(
            f"Sovereignty block: {user_country} PII must stay in {required}, not {target_region}"
        )


def should_delete_record(age_days: int, retention_days: int, legal_hold: bool) -> bool:
    """Legal Hold always pauses automatic deletion until cleared."""
    if legal_hold:
        return False
    return age_days > retention_days


def xor_cipher(data: bytes, key: bytes) -> bytes:
    """Simple deterministic stream transform using SHA-256 keystream (demo only)."""
    stream = hashlib.sha256(key).digest()
    return bytes(b ^ stream[i % len(stream)] for i, b in enumerate(data))


if __name__ == "__main__":
    # 1. Verify regional pinning blocks cross-border violations
    check_residency("IN", "ap-south")
    check_residency("EU", "eu-central")
    blocked = False
    try:
        check_residency("EU", "us-east")  # Illegal GDPR transfer!
    except PermissionError as err:
        blocked = True
        print("Residency guard:", err)
    assert blocked

    # 2. Verify Retention vs. Legal Hold
    assert should_delete_record(age_days=400, retention_days=365, legal_hold=False) is True
    assert should_delete_record(age_days=400, retention_days=365, legal_hold=True) is False

    # 3. Demonstrate Crypto-Shredding on an immutable backup
    kms: dict[str, bytes] = {"user_42": secrets.token_bytes(32)}
    original_pii = b"priya.nair@mail.com|+91-98000-11111"

    # Immutable backup stores ciphertext encrypted with user_42's unique key
    immutable_backup = base64.b64encode(xor_cipher(original_pii, kms["user_42"]))
    recovered_before = xor_cipher(base64.b64decode(immutable_backup), kms["user_42"])
    assert recovered_before == original_pii

    # User invokes Right-to-Erasure -> delete key from KMS (backup untouched!)
    del kms["user_42"]
    print("Key destroyed. Immutable backup still exists, readable?", "user_42" in kms)
    assert "user_42" not in kms
    assert b"priya.nair" not in immutable_backup
    print("Lab B: PASS")
```

**What just happened:** The residency guard stopped an EU user's PII from landing in `us-east`, the retention rule kept a 400-day-old record alive because of a Legal Hold, and deleting `user_42`'s key rendered the untouched immutable backup permanently unreadable.

**Three quick practice ideas:**
1. Extend `check_residency` to permit *anonymized* rows (zero PII) to replicate to a global analytics region.
2. Add an audit log recording every key creation, access, and crypto-shredding timestamp for regulators.
3. Replace the toy XOR stream with a real envelope-encryption pattern (data key wrapped by a regional KMS master key) in your cloud sandbox.

---

## Plain-English Review & Interview Q&A

**Q1. What is the difference between a Data Owner, a Data Steward, and a Data Custodian?**  
The **Owner** (business leader) sets the rules and access policy, the **Steward** (domain caretaker) defines terms and monitors quality, and the **Custodian** (engineer) runs the databases, encryption, and backups.

**Q2. Why do companies classify data into Public, Internal, Confidential, and Restricted?**  
So security effort matches actual risk. Restricted `PII` gets strict encryption, masking, and auditing, while Public product catalogs stay open and fast without wasted bureaucracy.

**Q3. How does Crypto-Shredding solve Right-to-Erasure for immutable backups?**  
Each user's `PII` is encrypted with a unique per-user key. When the user requests erasure, destroying that key renders every historical backup copy of their data permanently unreadable without rewriting archives.

**Q4. What happens if a retention policy clashes with a Legal Hold?**  
The **Legal Hold always wins** until Legal officially lifts it. Deleting evidence during an active investigation or lawsuit creates severe legal penalties.

**Q5. How can a global SaaS product satisfy both EU `GDPR` and India `DPDP` without building two separate codebases?**  
Deploy the same software into isolated regional cells (`eu-central`, `ap-south`), pin each user's personal records to their home region, and aggregate only anonymized counts globally.

---

## 30-second chapter cheat sheet

- **Three roles:** **Owner** sets policy, **Steward** guards quality, **Custodian** runs tech.
- **Four classification stickers:** Public, Internal, Confidential, and Restricted (`PII`).
- **Trustworthy numbers:** Track **Data Lineage** from source to board slide and monitor all **6 quality checks**.
- **Delete safely:** Enforce retention timers, pause for **Legal Holds**, and use **Crypto-Shredding** for immutable backups.
- **Respect borders:** Pin personal data to regional cells to satisfy EU `GDPR` and India `DPDP`, and roll up only anonymized totals globally.

---

**Next chapter — Managing the Application Portfolio.**  
You have now completed **Pillar 2 (D — Data)** of **B-D-A-T**! With your business capabilities mapped and your data modeled, unified, and governed, we step directly into **Pillar 3 (A — Application Architecture)**—starting with how to take inventory of every app in your company and decide what to keep, fix, replace, or retire.

---

## References

1. European Union, *General Data Protection Regulation (GDPR)*, Regulation (EU) 2016/679.
2. Government of India, *The Digital Personal Data Protection Act, 2023 (DPDP Act)*.
3. DAMA International, *DAMA-DMBOK* (2nd ed., 2017), Chapters 3 (Data Governance) & 13 (Data Quality).
4. NIST Special Publication 800-88 Rev. 1, *Guidelines for Media Sanitization* (Cryptographic Erase / Crypto-Shredding).
5. John Ladley, *Data Governance: How to Design, Deploy, and Sustain an Effective Data Governance Program* (2nd ed., Academic Press, 2019).
