# Chapter 36 — An Expired TLS Certificate Stopped All Transactions

*Distributed Systems Through Production Failures · Part 8 — Networking and Configuration Failures*  
**Bhawani Shanker**

At 00:00:02 the first payment fails. At 00:00:20 success rates fall below 10%. Ninety seconds later, every new payment attempt is failing.

The certificate dashboard shows 76 days remaining.

The gateway owner opens the renewal history. The certificate authority issued a replacement two weeks ago. The infrastructure engineer verifies the certificate in the Kubernetes Secret. It is the replacement. The payment client’s error message points to a certificate that expired at midnight.

All three observations are correct.

This fictional incident follows an internal payment gateway that renewed a TLS certificate and continued presenting the old one. Times, certificate identifiers and metrics are illustrative. The investigation uses authorized operational checks against services the team owns. The local exercise models certificate deployment with synthetic metadata and requires no keys or network access.

## 1. Find the TLS boundary that failed

A cardholder opens a merchant’s checkout page. The browser connects to the public marketplace endpoint. Inside the platform, a payment orchestrator calls an internal authorization gateway. That gateway forwards eligible instructions to an acquiring institution over a separate authenticated connection.

Each TLS connection ends at a different service. Each can use a different certificate, issuing authority, trust policy and renewal process.

```mermaid
flowchart TD
    U[Cardholder browser] -->|Public TLS| E[Marketplace edge]
    E --> O[Payment orchestrator]
    O -->|Internal TLS| G[Authorization gateway]
    G -->|Partner TLS| B[Acquiring bank]
    C[Certificate controller] --> S[Kubernetes Secret]
    S --> M[Gateway volume mount]
    M --> G
    I[Inventory dashboard] --> S
```

The public website remains reachable. The merchant can still load product information and create a cart. The failure occurs when the orchestrator opens a connection to the authorization gateway. The gateway never receives an HTTP authorization request on that failed connection.

The gateway runs four replicas. Two months ago a deployment changed the way a configuration directory was mounted. To keep existing configuration files visible, the deployment mounted the certificate and key individually using Kubernetes `subPath` volume mounts. Each pod started successfully with the then-current certificate.

A subsequent renewal updated the Secret. Containers using that mount pattern did not automatically receive the updated files. The gateway process also reads its certificate into memory at startup. Even a correctly updated file would require the process to load it.

### Three different states of the same identity

| State | Where the team looks | Question |
|---|---|---|
| Issued | Certificate authority or controller | Was a valid replacement created? |
| Delivered | Secret version and files visible to the workload | Did the expected material reach each instance? |
| Presented | Fresh TLS handshake on the intended route | Which identity does an actual client receive? |

An organization can pass the first two checks and fail the third. Here the operational dashboard measured the Secret and called that number “days remaining on gateway.” The label quietly assumed successful distribution and activation.

## 2. Why the outage develops over ninety seconds

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 14 days earlier | Issuer creates replacement L-92 | Controller updates the production Secret |
| 23:59:30 | Existing pooled connections process authorizations | No application errors visible |
| 00:00:02 | First fresh handshake rejects L-91 | Compare the failing client with the certificate inventory |
| 00:00:20 | Most requests require fresh connections | Declare a payment incident and bound retries |
| 00:01:30 | Last previously established connection drains | New authorizations stop completely |
| 00:03:00 | Direct checks of gateway replicas all observe L-91 | Inspect mounted certificate metadata and update history |
| 00:05:00 | A replacement pod presents L-92 and passes the controlled payment path | Admit a limited share of traffic |
| 00:09:00 | All replicas present L-92 | Restore normal admission and check pending outcomes |

TLS clients commonly validate the server certificate during a full authenticated handshake. An established connection can continue carrying requests after that certificate’s expiry if neither endpoint requires another validation. Connection age limits, idle timeouts, restarts and policy determine when a fresh handshake occurs.

In this incident, the pool retires its final pre-expiry connection at 00:01:30. That duration belongs to this client configuration. It is not an expiry grace period supplied by TLS. Session resumption may also produce a different handshake from a new full connection. The investigation uses fresh client processes without reused sessions.

### What the traces show

```text
00:00:02.114 route=authorize peer=auth.payments.example
               tcp_connect_ms=3 tls=failed reason=certificate_expired
               http_request_sent=false
00:00:02.130 route=authorize connection=reused
               http_status=200 business_status=authorized
00:00:03.009 route=cart peer=public_edge result=success
```

A fast TCP connection tells the team that the network can establish a session to something at the selected address. A failed certificate check explains why HTTP processing never starts. The distinction matters when operations considers a retry.

If a fresh handshake fails before the orchestrator sends a payment request, that connection has not delivered a new authorization instruction. An earlier attempt under the same operation ID may still have reached the gateway. Resolve the operation’s complete history before inviting the customer to pay again.

### Immediate customer impact

The merchant sees an authorization service error. The UI must preserve the order reference and distinguish a technical verification failure from a bank decline. False declines affect customer support, fraud analytics and merchant conversion metrics.

Support separates attempts with no submission evidence, operations with a confirmed processor reference and ambiguous attempts that were already in flight when clients began reconnecting. The third group remains pending until reconciled.

## 3. Read the certificate evidence from the client’s perspective

A certificate includes a validity interval. In the X.509 profile the interval includes both boundary times. A verifier also checks other properties, including the chain to a configured trust anchor and whether the certificate is appropriate for the intended service. A certificate whose expiry date is in the future can still fail validation.

### Step 1 — Identify who rejected whom

The orchestrator is the client on the internal hop. It rejects the gateway’s server certificate. In a mutual TLS deployment, the server can also reject the client certificate. Before replacing a credential, identify which endpoint emitted the original verification error and which identity it was checking.

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant G as Gateway
    participant B as Bank
    O->>G: Open TCP connection
    O->>G: Begin TLS for the gateway name
    G-->>O: Present chain containing L-91
    O->>O: Reject expired certificate
    O--xG: End failed handshake
    Note over G,B: No new payment request on this connection
```

An alert reported by a peer can be less specific than the local verifier’s underlying error. Capture the client’s validation message, the service name, endpoint identity, connection type and a trusted timestamp. Do not paste keys, authorization headers or customer data into diagnostic logs.

### Step 2 — Inspect a known owned endpoint

The examples use the reserved name `auth.payments.example` and an illustrative trust bundle path. Use the authorized endpoint, approved trust roots and client network context for your environment. These commands assume OpenSSL 3. The exact tools on a developer laptop may use a different trust store from the payment service.

```bash
openssl s_client \
  -connect auth.payments.example:443 \
  -servername auth.payments.example \
  -verify_hostname auth.payments.example \
  -verify_return_error \
  -CAfile /approved/ca-bundle.pem \
  -showcerts </dev/null
```

The address passed to `-connect` selects the target. Server Name Indication, provided by `-servername`, tells a virtual host which identity the client expects the server to present. The hostname verification option checks the intended service identity. Setting the server name alone does not perform that verification.

Use the verification result and the command’s exit status. A diagnostic tool can print certificate details even after a verification problem. The `-verify_return_error` option makes the verification failure terminate the check. The chain supplied by the server can differ from the path a particular client builds with its own trust store.

When a load balancer terminates TLS, inspect that termination point. A direct test against a pod might bypass the actual certificate holder. In this incident the internal load balancer passes through the connection, so the team can compare each authorized gateway endpoint while preserving the expected service name.

### Step 3 — Compare public certificate metadata

The operations team inspects the public leaf certificate in the approved deployment artifact and the file visible inside a gateway instance. The private key is unnecessary for this comparison.

```bash
openssl x509 -in gateway-leaf.pem -noout \
  -subject -issuer -serial -dates -fingerprint -sha256 \
  -ext subjectAltName
```

Record the fingerprint together with the issuer, serial number, validity interval and expected service identifiers. Short labels such as L-91 and L-92 below are incident aliases. The actual comparison uses the full public certificate fingerprint.

| Observation point | Leaf | Expiry | Interpretation |
|---|---|---|---|
| Issuer history | L-92 | 76 days ahead | Replacement exists |
| Current Secret | L-92 | 76 days ahead | Controller published it |
| Mounted leaf on each old pod | L-91 | Midnight UTC | File delivery stopped at the mount |
| Fresh connection to each old pod | L-91 | Midnight UTC | The old identity is still served |
| Newly created gateway pod | L-92 | 76 days ahead | A fresh mount and process load the new identity |

The new pod demonstrates a viable recovery path. It does not prove that the next renewal will work in an existing pod. That requires a separate rotation exercise.

### Step 4 — Eliminate plausible alternatives

| Symptom | Evidence to collect before changing the deployment |
|---|---|
| Only one client fleet reports expiry | Compare client time synchronization, trust bundles and built certificate paths |
| Leaf dates look valid | Inspect intermediate validity and the verifier’s reported depth |
| Correct certificate on one address, wrong one elsewhere | Check listeners, virtual hosts, IP families, regions and stale replicas |
| New certificate is not yet valid | Compare trusted UTC time with the certificate’s start time |
| Handshake succeeds but HTTP returns 403 | Check application authorization and partner policy after the TLS boundary |

A clock offset can make an otherwise valid certificate appear expired or premature. Verify trusted time sources on the failing clients. Deliberately shifting production clocks to keep using an expired credential risks corrupting logs, token validity and ordering guarantees.

## 4. Restore the trusted route

### Contain the load

Repeated full handshakes create CPU work and consume connection attempts on both ends. Cap retries and request admission. Keep status lookups available when they use a separate healthy path. Pause background work that competes for the same gateway.

The operator avoids a simultaneous restart of all clients. That would retire any working connections and synchronize retries before a verified replacement exists.

### Validate the intended replacement

The platform team confirms that L-92 covers the intended service names, chains to the required roots and has a valid lifetime. The gateway’s controlled load procedure confirms that its protected key matches the certificate. Tests use the same client trust configuration as the payment service.

If renewal never occurred, follow the organization’s authorized issuance or emergency rotation procedure. If the renewal introduced a new chain, verify it against the oldest supported client bundle as well as current clients. A rollout that succeeds for the on-call engineer’s browser can still strand mobile devices or partner services.

### Bring one instance into service

The team creates a replacement gateway from the verified artifact and current Secret. Before adding it to normal traffic, it checks fresh handshakes, the observed fingerprint, a controlled request and the gateway’s ability to contact its downstream partner.

```mermaid
flowchart TD
    A[Verification failure] --> B{Replacement already issued?}
    B -->|No| C[Use approved issuance path]
    B -->|Yes| D[Validate replacement and trust path]
    C --> D
    D --> E[Activate on isolated gateway]
    E --> F{Fresh trusted connection succeeds?}
    F -->|No| G[Inspect name, chain, time and loading]
    F -->|Yes| H[Admit within tested capacity]
    H --> I[Rotate remaining instances and check each route]
```

The replacement can sustain 250 requests per second. Normal demand is 740 per second. The gateway initially accepts 200 per second while preserving capacity for controlled probes and pending operations. After three verified replicas are available, their combined rating of 750 leaves little safety margin. The incident lead waits for the fourth and checks downstream latency before reopening fully.

A rollback to L-91 would recreate the failure. The team keeps the last compatible application binary but pairs it with the new valid identity. If an emergency replacement cannot be validated, the payment route remains unavailable. A temporary bypass of certificate verification would remove the assurance that sensitive payment instructions reach the intended peer.

### Prove recovery from several places

Repeat the fresh handshake test for every active listener and relevant route. Check that the previous leaf is absent from new connections and that downstream calls resume. Compare successful authorization counts with request volume and the number of customer-visible technical failures.

A single successful connection through the service address is weak evidence in a mixed fleet. If one of four equally selected replicas is stale, the probability that ten independent probes all miss it is approximately `0.75 ** 10`, or 5.6%. Connection affinity can make repeated probes much less independent. Where possible, enumerate actual termination points and verify them individually.

## 5. Operate renewal as an end-to-end deployment

The permanent fix uses a dedicated Secret volume without per-file `subPath` mounting. Updates to an ordinary mounted Secret can take time to propagate. The application’s reload mechanism must handle the platform’s file replacement behavior and read a consistent certificate and key pair.

The gateway validates the proposed bundle before switching active connections to it. New handshakes receive the new identity. Existing connections drain under the ordinary connection policy. If validation fails, the gateway reports the failure and retains its currently valid material while operators investigate.

A service without reliable live reload can use a controlled rolling replacement triggered by a versioned Secret. The cost is capacity overlap and connection churn. A version change must trigger the rollout explicitly. Updating a Secret alone does not guarantee that existing processes restart.

```mermaid
flowchart TD
    I[Issue replacement] --> P[Publish protected bundle]
    P --> M[Deliver to workload]
    M --> V[Validate and activate]
    V --> H[Probe fresh handshake on each route]
    H --> A{Expected identity served?}
    A -->|Yes| S[Record verified rotation]
    A -->|No| O[Alert service owner]
    T[Independent expiry monitor] --> O
```

### Make the renewal window large enough to recover

The team measures the longest expected approval delay, issuance time, propagation time, deployment duration and investigation allowance. Suppose manual approval can take 12 hours, issuance two hours, distribution one hour, deployment three hours and repair of a failed rotation another 24 hours. A sequential worst-case planning estimate totals 42 hours.

A first alert at 24 hours remaining would arrive after the team’s comfortable intervention window. The organization chooses an earlier rotation target and escalating alerts based on the credential’s actual lifetime. A blanket 30-day warning would be permanently active for a seven-day identity.

Monitor the following distinct signals.

- Time remaining on the chain actually presented to each supported client group.
- Age of the latest successful renewal and any failed issuance attempts.
- Time between Secret publication and verified activation across all serving instances.
- Fraction of new handshakes failing by service identity and reason.
- Age of the last independent probe. A stopped monitor must be visible.

For environments that deliberately overlap several valid identities, compare against the authorized set for the rotation window. Requiring every endpoint to switch fingerprints in the same instant would generate misleading alarms. Place a definite deadline on retiring the previous identity.

## 6. Hands-on lab A — Detect a successful renewal that never went live

Save the program as `rotation_state.py` and run `python3 rotation_state.py`. The exercise uses only synthetic identifiers and UTC timestamps. It models a renewal pipeline. It does not implement certificate verification or replace a TLS client.

At the observation time, all controllers report the new certificate. Four replicas differ in file delivery and activation. Predict which one can both present the intended leaf and satisfy the simplified time checks.

```python
from dataclasses import dataclass, replace
from datetime import datetime, timedelta, timezone

now = datetime(2026, 5, 1, 0, 0, 2, tzinfo=timezone.utc)
midnight = now.replace(second=0)
expiry = {
    "L-91": midnight,
    "L-92": midnight + timedelta(days=76),
    "CA-7": midnight + timedelta(days=300),
    "CA-6": midnight - timedelta(days=1),
}

@dataclass(frozen=True)
class Gateway:
    desired: str
    mounted: str
    served: str
    intermediate: str

gateways = {
    "A": Gateway("L-92", "L-91", "L-91", "CA-7"),
    "B": Gateway("L-92", "L-92", "L-91", "CA-7"),
    "C": Gateway("L-92", "L-92", "L-92", "CA-6"),
    "D": Gateway("L-92", "L-92", "L-92", "CA-7"),
}

def assess(gateway, when):
    issues = []
    if gateway.mounted != gateway.desired:
        issues.append("delivery")
    if gateway.served != gateway.mounted:
        issues.append("activation")
    if when > expiry[gateway.served]:
        issues.append("leaf expired")
    if when > expiry[gateway.intermediate]:
        issues.append("intermediate expired")
    return issues

observations = {k: assess(v, now) for k, v in gateways.items()}
print(observations)
assert all(expiry[g.desired] > now for g in gateways.values())
assert observations == {
    "A": ["delivery", "leaf expired"],
    "B": ["activation", "leaf expired"],
    "C": ["intermediate expired"],
    "D": [],
}

mounted = replace(gateways["A"], mounted="L-92")
assert assess(mounted, now) == ["activation", "leaf expired"]
active = replace(mounted, served="L-92")
assert assess(active, now) == []
assert "leaf expired" not in assess(gateways["A"], midnight)
assert "leaf expired" in assess(active, now + timedelta(days=77))
assert sum([12, 2, 1, 3, 24]) == 42
print("PASS")
```

### What the assertions teach

Gateway A models the actual outage. The controller has finished, but the file is old. Updating the file alone turns A into the same condition as B. A process that still serves its cached identity needs a supported reload or a controlled restart.

Gateway C is a different failure. Its current leaf looks correct, yet the intermediate specified in this simplified path has expired. Real clients may construct alternate paths using different intermediate certificates. Repeat validation with the actual trust policy before deciding which component to replace.

Gateway D passes the modeled checks. A real handshake still needs service-name validation, a trusted path, appropriate key usage and the rest of the deployment’s security policy. The program deliberately models only time and delivery state.

## 7. Hands-on lab B — Rehearse a rotation before the deadline

Use an isolated service, test identities and an authorized test issuer. Configure two replicas and a client that always performs a new full handshake. Keep a second long-lived test connection for comparison. Use the platform’s normal deployment workflow so that the exercise includes delivery and activation.

| Controlled change | Expected observation | Evidence of recovery |
|---|---|---|
| Publish a valid replacement | Inventory advances before every serving endpoint changes | Both replicas present the approved new identity |
| Suppress reload on one test replica | Its mounted file changes but presented identity stays old | An activation alert identifies the stale replica |
| Supply a test certificate for a different hostname | The real verifier rejects the connection | The previous valid route stays healthy or the test route remains isolated |
| Stop the external probe | No new verification samples arrive | A missing-sample alarm fires independently |
| Introduce a short-lived intermediate in the test chain | The effective deadline precedes the leaf deadline | The team detects the earlier risk and deploys a valid path |

Record four timestamps for every rotation. When was the replacement issued? When did the Secret change? When did the final workload load it? When did the final external verification succeed? The fourth timestamp closes the rotation.

### Try three variations

1. In the Python lab, evaluate the fleet one hour before midnight. Identify which issues can be found before any old leaf expires.
2. Add a fifth gateway with no observed handshake. Represent its state as unknown and make the rotation fail its completion check until the missing evidence arrives.
3. Give two clients different approved intermediate paths and compare their earliest effective expiry times. Explain why a fleet-wide minimum should retain labels showing the affected client and route.

## 8. Five interview questions and model answers

### 1. The certificate manager reports a successful renewal. Why are clients still seeing expiry?

I would compare the issued certificate, the workload’s mounted public certificate and the identity presented during a fresh handshake. Distribution can fail after issuance, or a running process can keep an old certificate in memory. I would test every relevant termination point.

### 2. Why did the outage take ninety seconds to become complete?

Existing connections continued carrying traffic while new handshakes failed. I would group failures by connection age and reuse, check the pool’s retirement policy and test a fresh full handshake. The exact transition depends on client and server behavior.

### 3. The leaf has 76 days left. What else could be expired?

I would inspect the certificate path used by the failing client, especially intermediates, and check whether mutual TLS requires a client identity. I would also verify trusted time and the virtual host selected by the connection.

### 4. Would you restart every gateway immediately?

I would first verify that the replacement material is valid and available. I would activate it on one instance, test from the client’s trust context and increase capacity in stages. Simultaneous restarts can remove working connections and overload downstream services.

### 5. What evidence closes a certificate rotation?

A fresh trusted handshake presents an authorized identity for every required route and supported client group. I would also verify normal application outcomes, the retirement deadline for the previous identity and monitoring coverage for the next rotation.

## 9. Closing the incident

At the next renewal, one replica intentionally misses its reload in the test environment. The inventory dashboard shows the new certificate. A separate alert names the replica still presenting the old one. The rotation stays open until a fresh connection observes the replacement.

The team changes the dashboard title from “Gateway certificate expiry” to “Issued certificate expiry.” Beside it appears a second panel showing the earliest expiry actually observed by a client.

**Next chapter — A DNS Misconfiguration Made the Platform Unreachable.** The authoritative records are correct again. Why can one customer place an order while another still sees a missing domain?

## Technical references

- [RFC 5280 — Certificate validity and path validation](https://www.rfc-editor.org/rfc/rfc5280.html)
- [RFC 9525 — Service identity](https://www.rfc-editor.org/rfc/rfc9525.html)
- [OpenSSL s_client](https://docs.openssl.org/3.0/man1/openssl-s_client/)
- [cert-manager — Certificate resources](https://cert-manager.io/docs/usage/certificate/)
- [OpenSSL x509 — Inspecting certificates](https://docs.openssl.org/3.0/man1/openssl-x509/)
- [Kubernetes — Secret volume updates](https://kubernetes.io/docs/concepts/configuration/secret/)
- [RFC 8446 — TLS 1.3 handshake](https://www.rfc-editor.org/rfc/rfc8446.html)
