# Chapter 15 — Services Could No Longer Discover Each Other

*Distributed Systems Through Production Failures · Part 3 — Microservices Failures*  
**Bhawani Shanker**

Two checkout pods sit on the same Kubernetes node. They run the same image, receive requests from the same gateway and use the same DNS server. One can create a payment. The other cannot find the risk service.

The deployment engineer copies the host from the failing pod’s configuration into a terminal in the healthy pod. It resolves immediately.

“Which pod did you use for the test?” asks the platform engineer.

“The one next to it.”

The engineer adds one column to the workload listing. The two pods are in different namespaces.

This fictional incident follows a checkout service during a namespace migration. Host names, IP addresses and times are illustrative. Both Python exercises use local data only. The investigation distinguishes a missing name, a missing destination and a client that remembers yesterday’s answer.

## 1. The assumption hidden in a short name

Checkout requires a risk decision before it can authorize a purchase. It also obtains a shipping estimate from a fulfilment service. The three applications began in the `commerce` namespace. The risk client uses `risk:8443`. The fulfilment client uses `shipping:8443`.

The platform team creates a new namespace called `checkout` to give the checkout deployment its own resource quotas and access policy. The application image and the two host settings stay unchanged. A gateway can send a fraction of customer traffic to the new deployment.

```mermaid
flowchart TD
    G[Gateway] --> A[Old checkout in commerce]
    G --> B[New checkout in checkout]
    A --> D[Cluster DNS]
    B --> D
    D --> R[Risk Service in commerce]
    D --> S[Shipping Service in commerce]
    R --> E[Ready risk pods]
    S --> F[Ready shipping pods]
```

In this cluster, a normal Service called `risk` in the `commerce` namespace has an IPv4 cluster address of `10.96.14.8`. The cluster domain is `cluster.local`. A fully specified Service name is `risk.commerce.svc.cluster.local`.

A resolver can expand a short input using a list of search domains. Kubernetes ordinarily includes the pod’s namespace in that list. The string `risk` relies on the caller’s location to supply the missing part of the address.

### Compare the actual search lists

The following excerpts are representative of the affected pods. The nameserver is identical.

```text
Old checkout
nameserver 10.96.0.10
search commerce.svc.cluster.local svc.cluster.local cluster.local
options ndots:5

New checkout
nameserver 10.96.0.10
search checkout.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

With the resolver behavior observed here, the old client asks for `risk.commerce.svc.cluster.local.` first. The new client asks for `risk.checkout.svc.cluster.local.`. There is no risk Service in the checkout namespace. The remaining suffixes do not identify the intended owner either.

The final dot in those DNS questions marks an absolute name. Many resolver libraries treat an input with fewer dots than the configured `ndots` threshold as a candidate for suffix expansion first. A multi-label name can therefore generate more than one DNS question. Behavior varies by runtime, resolver and failure response. Inspect the actual client before predicting the exact query sequence.

## 2. A canary passes readiness and fails checkout

The new pods pass a startup check, a local readiness check and an HTTP test of the shopping cart. All three tests operate without a risk decision. The canary receives only browsing traffic until the gateway begins routing checkout requests.

| Time (UTC) | Observation | Decision |
|---|---|---|
| 09:00 | New namespace receives the checkout deployment | Verify quotas, image digest and readiness |
| 09:04 | Canary receives 5% of browsing traffic | Compare page latency and error rate |
| 09:08 | Payment submission enters the canary | Watch approved, rejected and unavailable outcomes separately |
| 09:10 | Risk and shipping lookups fail together | Freeze the traffic increase |
| 09:12 | Existing checkout pods still authorize successfully | Route new orders back to the original deployment |
| 09:15 | Side-by-side pod tests expose different search domains | Verify qualified names from the failing namespace |
| 09:24 | Candidate uses explicit dependency names | Test fresh and previously failing clients |
| 09:35 | Controlled checkout completes through the new deployment | Resume gradual traffic movement |

For one five-minute cohort, 500 of 10,000 submission attempts reached the new deployment. Of those, 492 failed before a risk decision. The aggregate failure rate attributable to this cohort is 4.92%. The canary failure rate is 98.4%. A dashboard that groups all portal requests together dilutes the signal further.

The eight remaining attempts were retries of purchases for which an earlier risk decision could still be read from the checkout state. A request’s success therefore does not prove that a fresh DNS lookup worked.

### Contain without weakening a business rule

The team classifies a missing risk decision as temporarily unavailable. It avoids reporting a fraud decline for a customer who was never assessed. It also refuses to silently approve transactions when the risk service cannot be reached.

Shipping estimates have a different contract. The portal may display a pending estimate where the product permits it. Whether the portal can proceed to a binding order depends on the rules for shipping charges. A common infrastructure failure does not make every dependency interchangeable.

## 3. Locate the failure boundary

The first error report says “risk unavailable.” That phrase covers several distinct failures. The team follows one request from the checkout client to the risk application and stops at the first missing observation.

```mermaid
flowchart TD
    A[Resolve configured host] --> B{Usable address?}
    B -->|No| C[Check question, response and caches]
    B -->|Yes| D{Transport connects?}
    D -->|No| E[Check Service endpoints and network path]
    D -->|Yes| F{Peer identity accepted?}
    F -->|No| G[Inspect TLS identity and trust]
    F -->|Yes| H[Check application and authorization result]
```

### Step 1 — Use evidence from the failing caller

The following read-only commands assume an authorized Kubernetes context and example pod names. Substitute the affected namespace and actual pod identifiers. Use an approved diagnostic container if the application image lacks the required tools.

```bash
kubectl get pods -n commerce -o wide
kubectl get pods -n checkout -o wide
kubectl exec -n commerce checkout-old -- cat /etc/resolv.conf
kubectl exec -n checkout checkout-new -- cat /etc/resolv.conf
kubectl exec -n checkout checkout-new -- getent hosts risk
kubectl exec -n checkout checkout-new -- getent hosts risk.commerce.svc.cluster.local
```

In this incident the short name succeeds only from the original caller. The qualified name succeeds from both. That is strong evidence of caller-relative configuration. The risk application receives no request from the failing path, so increasing its pod count would not address the observed error.

A diagnostic container in a different namespace can be actively misleading. Even a tool in the same network namespace may use a different name-service library or cache. Follow the shell test with the application’s real client and capture the effective hostname it used.

### Step 2 — Separate a missing name from a missing answer

| Evidence | Likely interpretation | Next observation |
|---|---|---|
| NXDOMAIN for a candidate | The queried name is reported absent | Check the exact expanded name and namespace |
| NOERROR with no requested address data | The name may exist without that record type | Compare IPv4 and IPv6 records and Service configuration |
| SERVFAIL | The responding server could not produce a successful answer | Inspect DNS component health, synchronization and upstream errors |
| Resolver timeout | No usable reply within the client’s budget | Check DNS reachability, policy, overload and retries |
| Address returned, TCP connection fails | Discovery supplied a destination | Inspect ports, endpoints and data-plane reachability |
| TLS handshake rejects peer | Transport reached something with an unacceptable identity | Compare requested server name, certificate and trust configuration |

An application exception such as “unknown host” can combine several underlying responses. If a resolver tries four candidates and only one fails, the aggregate result depends on the resolver’s search policy. Preserve the actual question, type, response code and time before concluding that cluster DNS has failed.

### Step 3 — Verify the Service and its endpoints

```bash
kubectl get service risk -n commerce -o yaml
kubectl get endpointslices -n commerce \
  -l kubernetes.io/service-name=risk -o yaml
kubectl get pods -n commerce -l app=risk --show-labels
kubectl get networkpolicy -n checkout
kubectl get networkpolicy -n commerce
```

Read the Service’s selector, service port, target port and address family. Inspect all EndpointSlices carrying the Service label. A large Service can span multiple slices. Compare endpoint addresses, readiness and termination status with the actual backing pods. The example label `app=risk` must match the deployed selector for the comparison to be meaningful.

In this cluster the risk Service has three eligible endpoints and the expected port mapping. An authorized synthetic risk request from the new namespace succeeds when the application uses the qualified Service name. That test also exercises the transport policy, TLS identity and service authorization.

A list of policies alone cannot establish connectivity. Check the relevant egress and ingress rules and whether the network implementation enforces them. A namespace migration can change both the names the caller asks for and its permission to use the destination.

## 4. When the same symptom has another cause

A day later an engineer repeats the short-name test against a new headless Service. It resolves to several pod addresses. During a rollout, some addresses vanish from subsequent answers. Is this the original problem again?

### Normal and headless Services

A normal ClusterIP Service typically resolves to a stable virtual address. The service data plane selects a backend for the connection. A successful lookup can persist even when no ready backend remains, depending on DNS configuration. A headless Service has no cluster virtual IP. For a selector-backed headless Service, DNS can return eligible pod addresses directly. The client then needs to choose destinations and refresh its view.

```mermaid
flowchart TD
    A[Client lookup] --> B{Service type}
    B -->|ClusterIP| C[Virtual Service address]
    C --> D[Service data plane]
    D --> P[Eligible backend]
    B -->|Headless| E[Set of endpoint addresses]
    E --> F[Client selection and connection pool]
    F --> P
```

An application that takes the first address from a headless response and keeps it forever has transferred the burden of discovery into a long-lived connection pool. Removing an endpoint from DNS does not reach back into that pool to close open connections.

By default readiness influences which pod addresses are advertised. Settings such as `publishNotReadyAddresses` can deliberately change that behavior for systems that need early peer discovery. Enabling it to make a failing readiness check disappear can expose clients to pods unable to serve them.

### The negative answer that outlives the repair

At 09:15 a developer suggests creating an alias named `risk` in the new namespace. Even if an alias were appropriate, a client could continue to reuse a cached negative answer for that exact question. DNS negative caching and runtime-level failure caching have separate policies.

A newly started diagnostic process may immediately see the corrected answer while an older application process still returns a cached failure. Conversely, a runtime without its own cache can inherit a stale response from a shared resolver. A successful lookup in one process provides evidence for one path at one instant.

Check these intervals independently.

| Layer | State to inspect |
|---|---|
| Kubernetes control plane | Service and EndpointSlice changes visible to watchers |
| DNS server | Last synchronized data, plugin behavior and cache age |
| Node-local resolver | Cached positive or negative answers and forwarding path |
| Application runtime | Resolution cache settings and failure retention |
| HTTP or RPC client | Open connections, address refresh and connection lifetime |

Reducing one TTL cannot close an existing connection. It also increases lookup volume if the client actually respects that TTL. Estimate the resulting load before a cluster-wide setting change.

## 5. Restore service and remove the hidden coupling

### Shift traffic to known working callers

The original pods are healthy, but the service owner checks spare capacity before moving traffic back. If the old pool has already been reduced, the team restores capacity or admits only the checkout load it can serve. A sudden shift from a half-sized canary deployment to a half-sized old deployment could turn a discovery failure into a capacity failure.

For in-flight orders, the team uses the original order identity to determine whether a risk decision or payment attempt already exists. One failed lookup on a later retry does not establish that an earlier attempt had no effect.

### Make the dependency owner explicit

The new client configuration includes the Service name, owning namespace and cluster-specific domain. The deployment system can construct the address from these fields. A manifest that moves a caller to a different namespace must still identify its intended dependencies.

In this environment the client connects to `risk.commerce.svc.cluster.local` and asks for the server identity configured for that service. DNS test tools can use the absolute form with a trailing dot. A production client must be tested with its actual HTTP authority, TLS server name and certificate rules before changing address spelling.

```mermaid
flowchart TD
    C[Deployment configuration] --> O[Service owner and cluster domain]
    O --> V[Validate required destinations]
    V --> N[Canary in destination namespace]
    N --> R[Resolve through application runtime]
    R --> H[Verify peer and harmless operation]
    H --> G{Fresh and warm clients succeed?}
    G -->|No| B[Keep original routing]
    G -->|Yes| S[Shift customer traffic gradually]
```

### Decide what readiness should mean

If every checkout pod fails its readiness probe when a shared dependency has a transient issue, all endpoints can disappear together. A dependency check in a liveness probe can also cause synchronized restarts without fixing the shared failure. The team separates local process health from the user-visible ability to complete an order.

A pre-traffic canary runs the critical workflow from the target namespace. Runtime monitoring measures risk-decision availability independently. The application returns a controlled unavailable state where appropriate. The team reserves readiness failure for states where routing work elsewhere is likely to help.

### Account for naming collisions

The worst short-name failure might produce a successful answer. Suppose the new namespace contains a different Service also called `risk`. An unauthorized destination should fail peer or service identity checks. If the two deployments share credentials and trust settings, the wrong service could process a real request.

The migration test now asserts destination identity as well as reachability. This helps catch a misrouted successful call, a fault that ordinary DNS success metrics would reward.

## 6. Hands-on lab A — Change only the caller’s namespace

Save the block as `service_names.py` and run `python3 service_names.py`. This small resolver model implements one search policy for an IPv4-only teaching cluster. It continues after absent answers and stops at the first match. It deliberately leaves out application caches, timeouts and DNS protocol details.

```python
records = {
    "risk.commerce.svc.cluster.local.": "10.96.14.8",
    "shipping.commerce.svc.cluster.local.": "10.96.14.9",
}

def candidates(name, namespace, ndots=5):
    if name.endswith("."):
        return [name]
    absolute = name + "."
    search = [namespace + ".svc.cluster.local", "svc.cluster.local",
              "cluster.local"]
    expanded = [name + "." + suffix + "." for suffix in search]
    if name.count(".") >= ndots:
        return [absolute] + expanded
    return expanded + [absolute]

def resolve(name, namespace):
    tried = []
    for question in candidates(name, namespace):
        tried.append(question)
        if question in records:
            return records[question], tried
    return None, tried

target = "risk.commerce.svc.cluster.local."
old, old_queries = resolve("risk", "commerce")
new, new_queries = resolve("risk", "checkout")
fixed, fixed_queries = resolve(target, "checkout")
print("old", old, old_queries)
print("new", new, new_queries)
print("absolute", fixed, fixed_queries)
assert old == fixed == "10.96.14.8"
assert new is None and len(new_queries) == 4
assert len(fixed_queries) == 1
assert resolve("risk.commerce", "checkout")[0] == old

records["risk.checkout.svc.cluster.local."] = "10.96.90.1"
wrong, _ = resolve("risk", "checkout")
assert wrong != old and wrong is not None
assert resolve(target, "checkout")[0] == old
print("successful but wrong destination", wrong)
print("PASS")
```

### Reason about the question count

The old caller asks one question. The new caller asks four before giving up. The absolute form needs one question in this model. A traffic estimate based on one DNS question per logical lookup would understate the work for the failing client.

At 2,000 independent uncached lookups per second, four candidates produce 8,000 questions per second under the model. Real runtimes can ask both A and AAAA questions, cache negative answers or retry after timeouts. Measure those factors rather than applying a fixed multiplier to every platform.

The final assertion is the most important. Creating a namesake changes the failure from obvious to silent. The application has a usable IP address for the wrong service.

## 7. Hands-on lab B — Three clocks after a repair

This second Python 3 exercise uses a simulated clock. The local resolver caches a missing answer for ten seconds and a positive answer for five seconds. An application keeps a connection until explicitly drained. Those values are chosen for the exercise.

```python
zone = {}
cache = {}
connections = {}
name = "risk.commerce.svc.cluster.local."

def lookup(now):
    if name in cache:
        value, until = cache[name]
        if now < until:
            return value
    value = zone.get(name)
    cache[name] = (value, now + (10 if value is None else 5))
    return value

def peer(now):
    if name not in connections:
        address = lookup(now)
        if address is not None:
            connections[name] = address
    return connections.get(name)

assert peer(0) is None
zone[name] = "10.96.14.8"  # Service created at t=2
assert peer(3) is None
assert peer(10) == "10.96.14.8"
zone[name] = "10.96.20.1"  # Service replaced at t=12
assert lookup(13) == "10.96.14.8"
assert lookup(16) == "10.96.20.1"
assert peer(16) == "10.96.14.8"
connections.clear()
assert peer(17) == "10.96.20.1"
print("PASS")
```

At three seconds the registry is correct but the resolver is still answering from its negative cache. At 16 seconds the resolver is correct but the client is still using the old connection. This model assumes the old connection remains usable. If the peer has disappeared, actual requests may fail until the client detects the loss and reconnects.

In production, drain pools gradually and observe fresh connection rates. Simultaneously flushing every client can move the overload to DNS or TLS negotiation.

### Try three variations

1. **Compare search policies.** Pass the Service name without its trailing dot to `candidates` with thresholds of one and five. Count questions until the first match. Compare the result with the actual library used by your service.
2. **Introduce a finite connection age.** Track opening time and retire a connection after eight simulated seconds. Predict the first request time at which the new address becomes active.
3. **Model an empty destination set.** Keep the Service address resolvable but add a separate list of eligible endpoints. Make the request fail when that list is empty. Which metric would tell you to investigate EndpointSlices instead of DNS?

## 8. Five interview questions and model answers

### 1. A Service resolves from my diagnostic pod but fails from checkout. What would you compare?

I would compare the caller namespace, search list, DNS policy, runtime resolver and effective host. I would run the same short and qualified lookups in the affected environment and check the exact response codes. A successful lookup elsewhere establishes only that one path works.

### 2. The Service IP resolves correctly. Why can the client still fail?

The virtual address can exist without usable backends. I would inspect the Service port mapping, every relevant EndpointSlice, readiness, network policy and the client’s TLS identity. I would also verify whether the client is using a connection established before a recent change.

### 3. Would switching to a headless Service improve availability?

It moves endpoint selection and refresh into the client. It can help a client that understands individual peers and refreshes addresses correctly. A client that retains one address indefinitely may become less resilient during a rollout. I would test endpoint removal and reconnect behavior first.

### 4. Why does an application still report an unknown host after the Service exists?

A negative answer can survive in a DNS cache or application runtime. I would compare the authoritative state with the responses along the affected lookup path, including the process that originally failed. I would check timing before assuming the new Service definition is wrong.

### 5. How would you prevent recurrence during a namespace migration?

I would inventory relative dependency names, configure cross-namespace destinations explicitly and validate the target identity from a canary in the destination namespace. The canary should exercise a fresh critical call and a warmed connection pool. I would retain enough original capacity to reverse the traffic shift.

## 9. Closing the incident

The migration proceeds after the next canary completes a real test checkout. Its evidence includes the caller namespace, resolved address, peer identity and risk decision. A second test deliberately creates a namesake in an isolated test namespace. The checkout still reaches the correct service.

Part 3 followed requests through shared dependencies, retries, occupied workers, incompatible payloads and discovery. The next part changes the time relationship between producer and consumer. An application can successfully submit a payment event today while the service responsible for acting on it falls hours behind.

**Next chapter — Kafka Consumer Lag Reached Millions of Messages.** The producer receives acknowledgements on time. Why are merchants still waiting for yesterday’s settlements?

## Technical references

- [Kubernetes — DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Kubernetes — Debugging DNS resolution](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/)
- [Kubernetes — EndpointSlices and endpoint conditions](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
- [RFC 2308 — Negative caching of DNS queries](https://www.rfc-editor.org/rfc/rfc2308.html)
- [CoreDNS — Kubernetes plugin and endpoint behavior](https://coredns.io/plugins/kubernetes/)
