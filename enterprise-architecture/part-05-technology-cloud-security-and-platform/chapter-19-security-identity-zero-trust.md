# Chapter 19 — Enterprise Security, Identity, and Zero Trust

*Enterprise Architecture: From Zero to Expert · Part 5 — Pillar 4 (T): Technology, Cloud, Security, and Platform Architecture*  
**Bhawani Shanker**

> **Where we are:** Step 19 of 34 · Pillar 4 of 4 (T in B-D-A-T: Technology) · Previously: Reliability, Uptime, and Disaster Recovery (Ch 18) · Now: Enterprise Security, Identity, and Zero Trust · Next: Platform Engineering and Observability (Ch 20)  
> **One-sentence big idea:** Modern security is built in from day one by treating **identity** as the front door, checking every request with **Zero Trust**, locking keys inside vaults with **Envelope Encryption**, and proving compliance automatically in code.

---

## Security Built In, Not Bolted On at the End

In older companies, security teams were called two weeks before launch to "sign off" on an app. They always found giant holes, delayed the launch, and everyone ended up frustrated.

In modern Enterprise Architecture, security is **built into the foundation from day one** — right inside the Landing Zone, the identity system, and the build pipeline. You do not add brakes to a car after it hits the highway.

---

## Identity (IAM) Made Easy: Three Kinds of "Who"

**IAM (Identity and Access Management)** simply answers two questions: *"Who are you?"* (**Authentication**) and *"What are you allowed to touch?"* (**Authorization**).

Almost every security headache becomes clear once you realize an enterprise has **three distinct kinds of identities**, and you should never mix them in the same database:

1. **Employees & Contractors (Workforce Identity):** Staff signing into email, cloud consoles, HR, and internal tools. Managed in a central Identity Provider (IdP) like Entra ID or Okta.
2. **Customers (Customer IAM / CIAM):** Millions of external shoppers or patients signing into your website or mobile app with passwords, passkeys, or social logins.
3. **Software Services (Workload / Machine Identity):** Servers, microservices, and background jobs talking to databases and APIs. They should use short-lived cryptographic tokens or certificates — **never** static passwords pasted into source code!

### Four Everyday IAM Building Blocks

- **SSO (Single Sign-On via OIDC / SAML):** One company login unlocks all approved apps, protected by strong Multi-Factor Authentication (MFA). **OIDC** (OpenID Connect) is the clean, JSON-based standard for modern web and mobile apps; **SAML** is the older XML standard still used by many enterprise SaaS tools.
- **SCIM (Automatic Onboarding & Offboarding):** **SCIM** is a standard plumbing pipe between your HR system and your apps. The minute HR marks an employee as "left the company," SCIM automatically locks their accounts across all 50 SaaS apps — no forgotten "ghost accounts."
- **Least Privilege (RBAC & ABAC):** Give every person and service *only* the minimum access needed for their job. **RBAC** grants access by role ("Support Agent"), while **ABAC** adds context ("Support Agent *only* for EU customers during business hours").
- **Just-in-Time (JIT) Access:** Nobody should hold permanent "super-admin" power on production databases. With JIT, an engineer requests elevated access for a specific incident, gets approved, and the key vanishes automatically two hours later.

```mermaid
flowchart LR
    HR["HR System<br/>(Join / Move / Leave)"] -- "SCIM Auto-Sync" --> IdP["Enterprise IdP<br/>(Workforce SSO + MFA)"]
    IdP -- "OIDC / SAML" --> Apps["Internal & SaaS Apps<br/>(RBAC / ABAC + JIT)"]

    Cust["Customers"] --> CIAM["Customer IdP (CIAM)<br/>(Passkeys / MFA)"] --> Store["Customer Storefront"]
    SvcA["Order Service"] -- "Short-Lived Cert (mTLS)" --> SvcB["Payment Service"]
```

---

## Zero Trust: The Airport Security Analogy

Years ago, corporate security worked like a **medieval castle with a moat**. Anyone outside the office firewall was blocked, while anyone inside the office Wi-Fi or VPN was trusted almost everywhere.

That model broke completely. Attackers steal one employee's laptop password, walk right across the VPN moat, and move freely from app to app.

**Zero Trust** flips the rule to **"Never trust by location; always verify every door."**

Think of it like **airport security**. Driving into the airport parking lot (joining the office Wi-Fi or VPN) does *not* let you walk onto an airplane. At the checkpoint, officers verify your ID and scan your bag (identity + device health). At the boarding gate, they scan your boarding pass again to make sure you only enter *your* exact flight (Least Privilege). Even flight crew swipe badges between doors (service-to-service **mTLS**, where both sides prove their identity with certificates before exchanging data).

```mermaid
flowchart TB
    subgraph Old["Old Castle-and-Moat (Broken)"]
        VPN["Office Wi-Fi / VPN"] --> Open["Flat Internal Network<br/>(One stolen laptop = full access)"]
    end

    subgraph ZT["Zero Trust (Check Every Door)"]
        Req["Every Request<br/>(User or Service)"] --> PDP["Policy Decision Check<br/>(Identity + Device Health + Context)"]
        PDP -- "Verified + Least Privilege" --> Target["Specific App / API<br/>(Encrypted via mTLS)"]
        PDP -- "Untrusted / Stale" --> Deny["Blocked & Logged"]
    end
```

---

## Encryption & Key Management: Envelope Encryption

You should encrypt sensitive data both **in transit** (moving over the network via TLS/mTLS) and **at rest** (sitting on disk or in a database). The tricky question is: *where do you safely keep the encryption keys?*

If you store the secret key right next to the locked data, a thief takes both. If you send every single megabyte of customer data to a central hardware vault (**KMS / HSM**) to encrypt it, the vault becomes a slow bottleneck.

Enter **Envelope Encryption** — one of the cleanest ideas in security.

Think of it like **locking a jewelry box inside a bank vault**:
1. You generate a fast, unique **Data Encryption Key (DEK)** to lock the customer's file (the jewelry box).
2. You send *only* that tiny DEK to your cloud **KMS (Key Management Service)**, which locks the DEK using a master **Key Encryption Key (KEK)** that never leaves the tamper-proof vault (**HSM**).
3. You save the locked data and the locked DEK together, then wipe the plain DEK from memory.

To decrypt later, an authorized service asks KMS to unwrap the DEK, opens the file, and discards the plain DEK. Best of all, when security policy asks you to rotate the master KEK every year, you only re-wrap the tiny DEKs — you never have to re-encrypt terabytes of data!

```mermaid
flowchart LR
    Plain["Sensitive Data"] --> Enc["Encrypt with DEK"] --> Cipher["Encrypted Data"]
    DEK["Fresh Data Key (DEK)"] --> Enc
    DEK --> KMS["Cloud KMS / HSM<br/>(Master KEK never leaves vault)"] --> EDEK["Encrypted DEK<br/>(Stored beside data)"]
```

---

## Compliance-as-Code: Stop Taking Manual Screenshots

Every regulated enterprise faces audits: **SOC 2** (trust controls), **PCI DSS** (credit cards), **ISO 27001** (security management), or **HIPAA** (health records).

Traditionally, engineers spent three painful weeks every year taking manual screenshots of cloud settings to prove rules were followed. Worse, a misconfiguration on Tuesday could stay invisible until next year's audit.

**Compliance-as-Code** replaces screenshots with automated scripts that inspect your cloud and code continuously:
- *"Is every production database encrypted with KMS?"* -> Checked automatically every hour.
- *"Does every S3 storage bucket block public access?"* -> Blocked automatically before deployment.
- *"Have all terminated employees been deactivated via SCIM within 1 hour?"* -> Verified automatically with an audit log.

Auditors love it because evidence is continuous and tamper-proof; engineers love it because audit prep drops from weeks to minutes.

---

## Easy way to remember this

Use **V-L-E-A** to keep enterprise security crystal clear:

- **V — Verify every door (Zero Trust):** Office Wi-Fi or VPN proves nothing; check identity, device, and context every time.
- **L — Least privilege + live offboarding:** Use SSO, SCIM (instant exit), RBAC/ABAC, and short-lived JIT admin access.
- **E — Envelope encryption:** Lock the data with a fast DEK; lock the DEK inside KMS/HSM.
- **A — Automate proof (Compliance-as-Code):** Let software check SOC 2 / PCI / ISO controls continuously instead of manual screenshots.

---

## Hands-On Python Labs

Both labs use only the Python 3 standard library. Run them to experience live Zero-Trust + SCIM revocation and Envelope Encryption + Compliance-as-Code checks.

### Lab A — Zero-Trust Policy Engine & Instant SCIM Offboarding

This script models a Zero-Trust access gate. Notice how a user who is "inside the office VPN" is still blocked if their laptop is unhealthy, their JIT token expired, or HR just terminated them via SCIM.

```python
"""Lab 19A: Zero-Trust Policy Engine with Instant SCIM Offboarding & JIT Expiry."""
from dataclasses import dataclass


@dataclass
class Identity:
    user_id: str
    kind: str  # "employee", "customer", "service"
    role: str
    active: bool  # synced in real time by SCIM from HR


@dataclass(frozen=True)
class AccessRequest:
    user_id: str
    resource: str
    on_office_vpn: bool  # intentionally ignored by Zero Trust!
    device_compliant: bool
    jit_minutes_remaining: int


def evaluate_zero_trust(
    identities: dict[str, Identity], req: AccessRequest
) -> tuple[bool, str]:
    """Verify identity, SCIM status, device health, role, and JIT expiry."""
    ident = identities.get(req.user_id)
    if ident is None or not ident.active:
        return (False, "DENY: Identity missing or deactivated via SCIM.")

    if not req.device_compliant:
        return (False, "DENY: Device failed security posture check (VPN does not bypass).")

    if req.resource == "prod-db-admin":
        if ident.role != "sre":
            return (False, "DENY: Least privilege violated (requires 'sre' role).")
        if req.jit_minutes_remaining <= 0:
            return (False, "DENY: Just-in-Time elevation ticket expired.")

    return (True, "ALLOW: Verified identity, healthy device, and valid least-privilege scope.")


def main() -> None:
    directory = {
        "alice": Identity("alice", "employee", "sre", active=True),
        "bob": Identity("bob", "employee", "analyst", active=True),
    }

    # 1. Alice (SRE) with healthy laptop and active 30-min JIT ticket -> ALLOW
    ok_req = AccessRequest("alice", "prod-db-admin", False, True, jit_minutes_remaining=30)
    # 2. Bob on office VPN with unhealthy laptop -> DENY (Zero Trust ignores VPN!)
    bad_dev = AccessRequest("bob", "bi-report", on_office_vpn=True, device_compliant=False, jit_minutes_remaining=0)
    # 3. Alice after JIT expires -> DENY
    expired_jit = AccessRequest("alice", "prod-db-admin", True, True, jit_minutes_remaining=0)

    r1 = evaluate_zero_trust(directory, ok_req)
    r2 = evaluate_zero_trust(directory, bad_dev)
    r3 = evaluate_zero_trust(directory, expired_jit)

    # 4. HR triggers SCIM offboarding for Alice -> instant lockout everywhere!
    directory["alice"].active = False
    r4 = evaluate_zero_trust(directory, ok_req)

    for label, res in [("Valid JIT", r1), ("VPN + Bad Device", r2), ("Expired JIT", r3), ("Post-SCIM Offboard", r4)]:
        print(f"- {label}: {res[1]}")

    assert r1[0] is True
    assert r2[0] is False
    assert r3[0] is False
    assert r4[0] is False
    print("Lab 19A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Being on `on_office_vpn=True` grants Bob zero free pass when his device is unhealthy, and the moment HR flips `active=False` via SCIM, Alice's previously valid request is blocked instantly.

### Lab B — Envelope Encryption Simulator & Compliance-as-Code Auditor

This lab demonstrates two core ideas: (1) **Envelope Encryption**, including rotating the master KMS key without re-encrypting the underlying data payload (using a simple stdlib XOR+HMAC teaching cipher; in real systems always use vetted AES-GCM via cloud KMS), and (2) an automated **Compliance-as-Code** check for SOC 2 / PCI controls.

```python
"""Lab 19B: Envelope Encryption (with KEK Rotation) & Compliance-as-Code Audit."""
import hashlib
import hmac
import secrets


def _xor_stream(data: bytes, key: bytes) -> bytes:
    """Educational stream cipher using SHA-256 keystream (use AES-GCM in production)."""
    out = bytearray()
    counter = 0
    while len(out) < len(data):
        block = hashlib.sha256(key + counter.to_bytes(4, "big")).digest()
        out.extend(block)
        counter += 1
    return bytes(a ^ b for a, b in zip(data, out))


class MockKMS:
    """Simulates a cloud KMS vault whose master KEKs never leave the vault."""

    def __init__(self) -> None:
        self._keks: dict[str, bytes] = {"kek-v1": secrets.token_bytes(32)}

    def wrap_dek(self, dek: bytes, kek_id: str) -> bytes:
        return _xor_stream(dek, self._keks[kek_id])

    def unwrap_dek(self, wrapped_dek: bytes, kek_id: str) -> bytes:
        return _xor_stream(wrapped_dek, self._keks[kek_id])

    def rotate_kek(self, new_kek_id: str) -> None:
        self._keks[new_kek_id] = secrets.token_bytes(32)


def audit_compliance(resources: list[dict]) -> list[str]:
    """Automated SOC 2 / PCI Compliance-as-Code rules."""
    failures: list[str] = []
    for r in resources:
        if not r["encrypted_with_kms"]:
            failures.append(f"{r['name']}: FAIL (PCI/SOC2 requires KMS encryption at rest)")
        if r["public_access"]:
            failures.append(f"{r['name']}: FAIL (Public storage access is forbidden)")
        if not r["mtls_enabled"]:
            failures.append(f"{r['name']}: FAIL (Zero Trust requires mTLS in transit)")
    return failures


def main() -> None:
    kms = MockKMS()
    secret_record = b"customer=42;pan_token=tok_9981;region=EU"

    # Step 1: Lock data with a fresh DEK, then lock DEK with KMS kek-v1
    dek = secrets.token_bytes(32)
    ciphertext = _xor_stream(secret_record, dek)
    wrapped_dek_v1 = kms.wrap_dek(dek, "kek-v1")
    mac = hmac.new(dek, ciphertext, hashlib.sha256).hexdigest()

    # Step 2: Rotate master KEK to kek-v2 -> only re-wrap the 32-byte DEK!
    kms.rotate_kek("kek-v2")
    unwrapped = kms.unwrap_dek(wrapped_dek_v1, "kek-v1")
    wrapped_dek_v2 = kms.wrap_dek(unwrapped, "kek-v2")

    # Step 3: Decrypt payload using kek-v2 without ever touching ciphertext during rotation
    recovered_dek = kms.unwrap_dek(wrapped_dek_v2, "kek-v2")
    recovered_plain = _xor_stream(ciphertext, recovered_dek)
    assert hmac.compare_digest(hmac.new(recovered_dek, ciphertext, hashlib.sha256).hexdigest(), mac)
    assert recovered_plain == secret_record
    print("Envelope encryption + KEK rotation verified:", recovered_plain.decode())

    # Step 4: Run Compliance-as-Code audit across cloud resources
    infra = [
        {"name": "payments-db", "encrypted_with_kms": True, "public_access": False, "mtls_enabled": True},
        {"name": "legacy-bucket", "encrypted_with_kms": True, "public_access": True, "mtls_enabled": True},
    ]
    findings = audit_compliance(infra)
    print("Compliance-as-Code findings:", findings)

    assert len(findings) == 1 and "legacy-bucket" in findings[0]
    print("Lab 19B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Rotating the master vault key (`kek-v1` -> `kek-v2`) only re-wraps a tiny 32-byte DEK while leaving the encrypted payload untouched. Meanwhile, Compliance-as-Code catches `legacy-bucket` instantly before an auditor ever sees it.

**3 Quick Practice Ideas:**
1. In Lab A, add an ABAC rule allowing `analyst` users to view `eu-reports` *only* when their `region == "EU"`.
2. In Lab B, add a new Compliance-as-Code rule checking that every resource has `key_age_days <= 365`.
3. List all places your team currently stores passwords or API keys and mark which ones should move to short-lived workload identities.

---

## Review & Interview Q&A

**Q1: Why shouldn't employees and customers share the same Identity Provider (IdP) setup?**  
**A:** They have totally different lifecycles and risk profiles. Employees are tied to HR (SCIM offboarding, corporate laptops, internal admin access), whereas customers sign up by the millions on personal devices and need consumer-friendly recovery flows. Keeping them separate stops a customer portal bug from leaking internal admin access.

**Q2: What is the difference between OIDC/SAML and SCIM?**  
**A:** **OIDC and SAML** handle *logging in* (SSO — proving who you are at the door). **SCIM** handles *account lifecycle* (automatically creating, updating, and deleting user accounts when HR changes someone's role or terminates them).

**Q3: How do you explain Zero Trust to a business leader in two sentences?**  
**A:** Zero Trust means we stop assuming someone is safe just because they are on the office Wi-Fi or VPN. Like airport security, we verify who you are, whether your device is healthy, and whether you actually need that specific resource on every single request.

**Q4: Why use Envelope Encryption instead of sending all data directly to KMS?**  
**A:** KMS hardware vaults have strict size and throughput limits. Encrypting data locally with a fast DEK and only locking the tiny DEK in KMS gives you both high speed and easy master-key rotation without re-encrypting terabytes of files.

**Q5: How does Compliance-as-Code save engineering time?**  
**A:** Instead of pausing product work every year to hunt for screenshots for SOC 2 or PCI audits, automated checks test rules continuously in CI/CD and production, producing live audit evidence automatically.

---

## 30-second chapter cheat sheet

- **Separate your 3 identities:** Employees (Workforce IdP), Customers (CIAM), and Software Services (short-lived workload certs/tokens — never hard-coded passwords).
- **Automate identity hygiene:** Use **SSO (OIDC/SAML)** to log in, **SCIM** to kill accounts the second someone leaves, and **Least Privilege + JIT** so nobody holds permanent admin power.
- **Adopt Zero Trust:** Treat the corporate network like a public coffee shop — verify identity, device health, and permission at every hop (and use **mTLS** between services).
- **Use Envelope Encryption:** Encrypt data with a fast DEK and lock the DEK inside a KMS/HSM vault.
- **Prove rules with Compliance-as-Code** so SOC 2, PCI, and ISO checks run automatically every day.

**Next chapter — Platform Engineering and Observability.**

---

## References

- NIST Special Publication 800-207: *Zero Trust Architecture* — https://csrc.nist.gov/publications/detail/sp/800-207/final
- OpenID Connect (OIDC) Core Specification & RFC 7644 (SCIM Protocol) — https://openid.net/developers/how-connect-works/
- AWS KMS Developer Guide: *Envelope Encryption Concepts* — https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#enveloping
- Evan Gilman & Doug Barth, *Zero Trust Networks: Building Secure Systems in Untrusted Networks* (O'Reilly)
- Open Policy Agent (OPA) Documentation: *Policy-as-Code & Compliance Automation* — https://www.openpolicyagent.org/docs/
