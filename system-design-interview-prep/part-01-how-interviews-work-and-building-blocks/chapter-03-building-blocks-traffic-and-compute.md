# Chapter 3 — Core Building Blocks Part 1: Traffic & Compute

*System Design Interview Preparation: From Zero to Offer · Part 1 — Start Here: How System Design Interviews Work & Core Building Blocks*  
**Bhawani Shanker**

> **Where we are:** Step 3 of 60 · Part 1 (Foundations & Building Blocks) · Previously: Requirements and Back-of-the-Envelope Math · Now: Core traffic and compute boxes on the whiteboard · Next: Core Building Blocks Part 2: Data, Caching & Queues  
> **One-sentence big idea:** Before a request ever touches a database, seven traffic and compute building blocks find the right server, keep static content close, spread the load, block abuse, and run your business logic cleanly.

---

## Think of your backend like a busy international airport

When you fly into a major city, you do not walk straight off the runway into the pilot's cockpit. You follow a carefully designed chain of checkpoints:

- Signs direct you to the right terminal (**DNS**).
- Local gift shops sell snacks right at the gate so you do not travel downtown (**CDN**).
- Security lines check your ID and stop people carrying forbidden items (**API Gateway & Rate Limiter**).
- A line director sends you to whichever security scanner has the shortest wait (**Load Balancer**).
- Interchangeable agents stamp passports so any desk can help any traveler (**Stateless Services**).

Every single high-scale web architecture works the exact same way. Once you understand what job each box does, drawing the left half of *any* system design whiteboard becomes automatic.

```mermaid
flowchart LR
    U["User Browser / App"] --> DNS["DNS (Phonebook)"]
    U --> CDN["CDN (Static Files & Video)"]
    U --> GW["API Gateway + Rate Limiter"]
    GW --> LB["Load Balancer (L4 / L7)"]
    LB --> S1["Stateless App Server 1"]
    LB --> S2["Stateless App Server 2"]
    LB --> S3["Stateless App Server 3"]
```

---

## 1. DNS — The Internet's Phonebook

**Everyday analogy:** You do not memorize your friend's phone number—you tap "Mom" in your contacts, and your phone dials the number.

**What it does:** **DNS (Domain Name System)** translates human-friendly names like `api.uber.com` into machine-readable IP addresses like `104.18.2.15`. Results are cached in your browser, OS, and ISP using a **TTL (Time to Live)** so lookups stay fast.

**When to draw it on the whiteboard:**
- Mention it when users are **global** and need **Geo-DNS** (routing Tokyo users to Tokyo data centers and London users to London data centers).
- Mention it for **active-passive failover** (pointing DNS to a backup region if a data center goes down, keeping in mind TTL propagation delay).

---

## 2. CDN — Neighborhood Convenience Stores for Static Content

**Everyday analogy:** Instead of driving 500 miles to a soda factory every time you are thirsty, you buy a cold bottle from the corner store two blocks away.

**What it does:** A **CDN (Content Delivery Network)** like Cloudflare, CloudFront, or Akamai places servers ("edge nodes") in hundreds of cities worldwide. It caches **static files**—images, videos, CSS, JavaScript bundles, and public HTML pages—right next to users.

- **Pull CDN (most common):** The first user in Paris asks for `photo.jpg`. The Paris edge node fetches it from your origin (e.g., S3), caches it, and serves the next 100,000 Paris users in ~10 ms without touching your servers.
- **Push CDN:** You proactively upload files to the edge ahead of time (great for massive software releases or small static sites).

**When to draw it on the whiteboard:**
- Any system with **images, videos, avatars, static assets, or global read-heavy downloads** (Instagram, YouTube, Netflix, TikTok, News sites).
- **Do NOT** put private, rapidly changing user-specific writes (like bank transfers) into a public CDN cache.

---

## 3. Reverse Proxy vs. Load Balancer (L4 vs. L7)

Candidates often confuse these two boxes because modern tools like NGINX, Envoy, and HAProxy can do both!

**Everyday analogy:**
- A **Reverse Proxy** is a company receptionist. Outsiders only ever talk to the receptionist—they never see who sits behind the closed doors. The receptionist handles badges (SSL/TLS termination), compresses packages (gzip), and hides internal office layouts.
- A **Load Balancer** is a receptionist managing a team of 20 identical clerks, sending each visitor to whoever is free right now.

### L4 vs. L7 Load Balancing (Interview Favorite!)

| Feature | Layer 4 (Transport — TCP/UDP) | Layer 7 (Application — HTTP/gRPC) |
| :--- | :--- | :--- |
| **What it inspects** | Only IP address and TCP/UDP port | Full HTTP headers, URL path, cookies, JSON |
| **Speed & Overhead** | Ultra-fast, tiny CPU cost (packet-level) | Slightly slower (must decrypt TLS & parse HTTP) |
| **Smart Routing** | Cannot read `/api/video` vs `/api/chat` | Routes `/videos/*` to Video Service, `/chat/*` to Chat Service |
| **Common Uses** | Raw TCP/UDP traffic, gaming, DB proxies, front of L7 fleet | Microservices routing, sticky sessions, auth header checks |

### Load Balancing Algorithms to Name-Drop Smartly
- **Round Robin:** Sends requests 1, 2, 3 in a circle. Great when all requests take similar effort.
- **Least Connections:** Sends the next request to the server with the fewest active connections. Much better when some requests are slow (file uploads) and others are fast (profile lookups).
- **Consistent Hashing / IP Hash:** Sends the same user or key to the same server (useful for local caches or stateful WebSockets).

```mermaid
flowchart TD
    Req["Incoming HTTP Request"] --> L4["L4 Load Balancer (TCP/IP Fast Split)"]
    L4 --> L7A["L7 Load Balancer A (Inspects URL & Headers)"]
    L4 --> L7B["L7 Load Balancer B (Inspects URL & Headers)"]
    L7A -->|"/orders/*"| Ord["Order Service"]
    L7A -->|"/search/*"| Srch["Search Service"]
    L7B -->|"/orders/*"| Ord
    L7B -->|"/search/*"| Srch
```

---

## 4. API Gateway — The Front Door Bouncer & Concierge

**Everyday analogy:** A luxury hotel lobby desk. It checks your reservation (Auth), makes sure you are not spamming room service (Rate Limiting), translates requests for different departments (Protocol Translation), and logs every visit (Metrics/Tracing).

**What it does:** An **API Gateway** sits right at the edge of your microservices. Instead of making 15 microservices each re-implement JWT verification, rate limiting, CORS, and SSL termination, you centralize those cross-cutting jobs in one managed layer (like Kong, AWS API Gateway, or Envoy).

**When to draw it on the whiteboard:** Almost every microservice design! Just remember to state its trade-off: an API Gateway can become a **single point of failure** or bottleneck if not horizontally scaled across multiple nodes.

---

## 5. Stateless vs. Stateful Services

This is one of the most important concepts in scaling compute.

- **Stateless Service:** Does **not** store user session data in local server memory. Any server can handle any request because shared state lives outside (in Redis or a database).
  - *Analogy:* Fast-food cashiers. You can walk up to any register; none of them need to remember what you ordered yesterday.
  - *Superpower:* **Horizontal scaling is effortless.** Traffic doubles? Spin up 10 more identical containers behind the Load Balancer!
- **Stateful Service:** Keeps live state in local server RAM (for example, an open **WebSocket** chat connection, an active multiplayer game room, or an in-memory shopping session).
  - *Analogy:* A personal barber who is halfway through cutting your hair—you cannot randomly swap to another chair mid-haircut.
  - *Trade-off:* Harder to scale and deploy; requires sticky routing or a connection registry (like Redis mapping `user_id → gateway_server_id`).

**Interview rule of thumb:** Keep your web/API tier **stateless** whenever possible. Only introduce **stateful** servers when you truly need persistent connections (chat, live location tracking, multiplayer games) or local in-memory state.

---

## 6. Rate Limiter — The Floodgate Protector

**Everyday analogy:** A nightclub bouncer letting in at most 10 people per minute so the dance floor never turns into a crush.

**What it does:** A **Rate Limiter** caps how many requests a user, IP, or API key can send in a time window (e.g., 100 requests/minute). If they go over, the server returns **`HTTP 429 Too Many Requests`** right at the edge—protecting your database from DDoS attacks, buggy retry loops, and noisy neighbors.

### Two Algorithms Every Candidate Should Know

| Algorithm | How It Works (Plain English) | Best Used When |
| :--- | :--- | :--- |
| **Token Bucket** | A bucket holds `N` tokens and refills at `R` tokens/sec. Each request takes 1 token. Empty bucket = reject (`429`). | You want to **allow short bursts** (e.g., user opens app and fires 5 API calls at once) |
| **Sliding Window** | Counts exact requests in the last rolling `T` seconds (often stored in Redis). | You need **strict, smooth limits** with zero boundary spikes (e.g., billing APIs) |

```mermaid
sequenceDiagram
    participant C as Client
    participant RL as API Gateway + Rate Limiter (Redis)
    participant App as Stateless App Server
    C->>RL: "Request 1..5 (Bucket has 5 tokens)"
    RL->>App: "Allowed (Tokens left: 0)"
    App-->>C: "200 OK"
    C->>RL: "Request 6 (10ms later, Bucket empty)"
    RL-->>C: "429 Too Many Requests (Retry-After: 1s)"
```

---

## Quick whiteboard decision table

| If the interview needs... | Draw this box |
| :--- | :--- |
| Global users + fast images/videos | **Geo-DNS + CDN** |
| Evenly spreading traffic across servers | **Load Balancer (L4 for TCP, L7 for HTTP paths)** |
| Auth, SSL, routing, and logging in one place | **API Gateway** |
| Stopping bots, abuse, or runaway retry storms | **Rate Limiter** (Token Bucket in Redis) |
| Easy auto-scaling under traffic spikes | **Stateless App Servers** (state in Redis/DB) |
| Real-time chat or live driver pings | **Stateful WebSocket Gateways** + Redis session map |

---

## Easy way to remember this

Follow the packet's journey with the acronym **D-C-G-L-S**: **"Don't Crash Growing Live Systems!"**

- **D**NS — Find the IP address.
- **C**DN — Serve static media near the user.
- **G**ateway (+ Rate Limiter) — Authenticate and block floods (`429`).
- **L**oad Balancer — Route L4/L7 traffic to a healthy server.
- **S**tateless Services — Run business logic so you can scale out endlessly.

---

## Hands-on Labs

### Lab A: Round-Robin vs. Least-Connections Load Balancer

This script simulates routing mixed fast and slow requests across 3 stateless servers. Notice how Least-Connections prevents slow requests from piling up on one unlucky server.

```python
def simulate_lb(strategy, request_costs, num_servers=3):
    # Track remaining active work on each server
    loads = [0] * num_servers
    peak_load = 0
    rr_index = 0

    for cost in request_costs:
        if strategy == "round_robin":
            chosen = rr_index % num_servers
            rr_index += 1
        elif strategy == "least_connections":
            chosen = loads.index(min(loads))
        else:
            raise ValueError("Unknown strategy")

        loads[chosen] += cost
        peak_load = max(peak_load, loads[chosen])
        # Simulate 1 unit of work finishing per tick across active servers
        loads = [max(0, x - 1) for x in loads]

    return peak_load

# Every 3rd request is heavy (cost=10), hitting server 0 repeatedly under Round-Robin!
workload = [10, 1, 1, 10, 1, 1, 10, 1, 1, 10, 1, 1]
rr_peak = simulate_lb("round_robin", workload)
lc_peak = simulate_lb("least_connections", workload)

assert lc_peak < rr_peak
print(f"Round-Robin peak server load: {rr_peak} | Least-Connections peak load: {lc_peak}")
print("PASS")
```

### Lab B: Token Bucket Rate Limiter

This script implements a Token Bucket rate limiter with deterministic simulated time, proving that short bursts pass, excess traffic gets rejected (`429`), and tokens refill smoothly over time.

```python
class TokenBucket:
    def __init__(self, capacity, refill_per_sec, now=0.0):
        self.capacity = float(capacity)
        self.tokens = float(capacity)
        self.refill_per_sec = float(refill_per_sec)
        self.last_refill = now

    def allow(self, now):
        elapsed = max(0.0, now - self.last_refill)
        self.tokens = min(self.capacity, self.tokens + elapsed * self.refill_per_sec)
        self.last_refill = now
        if self.tokens >= 1.0:
            self.tokens -= 1.0
            return True
        return False

bucket = TokenBucket(capacity=3, refill_per_sec=1.0, now=0.0)
# Burst of 3 succeeds immediately at t=0
results_t0 = [bucket.allow(0.0) for _ in range(4)]
assert results_t0 == [True, True, True, False]  # 4th is HTTP 429

# After 2 seconds, 2 tokens have refilled
results_t2 = [bucket.allow(2.0) for _ in range(3)]
assert results_t2 == [True, True, False]
print("t=0 burst:", results_t0, "| t=2 refill:", results_t2)
print("PASS")
```

### 3 Quick Practice Ideas
1. Sketch the entry path for **YouTube** and label which traffic hits the **CDN** versus the **API Gateway**.
2. Explain out loud in 30 seconds why you would place an **L4** load balancer in front of an **L7** load balancer at massive scale.
3. Think about a **Rate Limiter** running across 10 API Gateway nodes—why would local in-memory buckets fail, and how does a shared Redis cluster fix it?

---

## 5 Realistic Interview Follow-Up Q&As

**Q1: If my Load Balancer goes down, does my whole site go down?**  
Not if you run it in **Active-Active** or **Active-Passive** mode across multiple availability zones, with DNS or BGP Anycast routing traffic to healthy load balancers automatically.

**Q2: Where should I put the Rate Limiter—inside the app servers or at the API Gateway?**  
Put coarse rate limiting (per-IP, per-API-key) at the **API Gateway** so abusive traffic is dropped before wasting app CPU. Put business-specific limits (like *"max 3 password resets/hour"*) inside the service if needed.

**Q3: Why not make every load balancer L7 since it is smarter?**  
L7 must terminate TLS and parse every HTTP header, which consumes far more CPU and memory. For raw TCP protocols (like databases or gaming) or extreme packet volumes, L4 is cheaper and faster.

**Q4: How does a CDN know when a user updates their profile picture?**  
Two standard tricks: **versioned filenames** (best! Upload `avatar_v2.jpg` and point the URL to it—instant update with long TTL) or **cache invalidation/purging** via the CDN API.

**Q5: How do stateless servers handle logged-in users without local session memory?**  
Either store the session ID in a fast shared store like **Redis**, or use signed **JWTs (JSON Web Tokens)** sent in the HTTP `Authorization` header that any server can verify locally.

---

## 30-second chapter cheat sheet

- **DNS:** Domain-to-IP phonebook; supports Geo-DNS and failover (watch TTL lag).
- **CDN:** Caches static assets (images/video/JS) at edge locations close to users.
- **L4 vs. L7 Load Balancer:** L4 routes fast by IP/port; L7 inspects URLs, headers, and cookies for smart microservice routing.
- **API Gateway:** Single front door for auth, TLS, routing, metrics, and rate limiting.
- **Stateless vs. Stateful:** Keep app servers stateless for effortless horizontal scaling; push session state to Redis or JWTs.
- **Rate Limiter:** Returns `HTTP 429` to protect backends; use **Token Bucket** for burst-friendly limits or **Sliding Window** for strict limits.

**Next chapter — Core Building Blocks Part 2: Data, Caching & Queues.**

---

## Technical References

1. Cloudflare Learning Center — *What is a CDN & How DNS Works*: https://www.cloudflare.com/learning/cdn/what-is-a-cdn/
2. NGINX Documentation — *HTTP (L7) and TCP/UDP (L4) Load Balancing*: https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/
3. AWS Architecture — *Amazon API Gateway & Edge Services*: https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html
4. Stripe Engineering Blog — *Scaling Your API with Rate Limiters*: https://stripe.com/blog/rate-limiters
5. Envoy Proxy Documentation — *Architecture Overview*: https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/arch_overview
