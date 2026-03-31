# URL Shortener — System Design Interview Guide

> **Role-play format**: Think of this as an interviewer walking you through the expected solution, how to structure your answer, and the curveball follow-ups you'll face.

---

## 1 — How to Open the Conversation (First 3–5 min)

Start by **clarifying requirements** before jumping into design. This is what separates strong candidates.

### Functional Requirements (ask these)
| Question | Expected Answer |
|---|---|
| Given a long URL, generate a shorter URL? | Yes — core feature |
| Given a short URL, redirect to the original? | Yes — core feature |
| Can users pick custom aliases? | Nice-to-have, mention it |
| Do links expire? | Yes, configurable TTL |
| Analytics (click count, geo, referrer)? | Good to mention as extension |

### Non-Functional Requirements (state these)
| Requirement | Target |
|---|---|
| **Availability** | 99.99% — reads are critical |
| **Latency** | < 100 ms for redirect |
| **Read : Write ratio** | ~100 : 1 (read-heavy) |
| **Scale** | ~100 M URLs created/day → ~10 K writes/s, ~1 M reads/s |
| **Durability** | URL mapping must never be lost |

### Back-of-envelope Estimation
```
URLs/day   = 100 M
URLs/5 yrs = 100 M × 365 × 5 ≈ 180 B
Short-key length: 62^7 ≈ 3.5 T combinations → 7 chars is enough
Storage per record ≈ 500 bytes
Total storage ≈ 180 B × 500 B ≈ 90 TB over 5 years
```

---

## 2 — API Design

```
POST /api/v1/shorten
  Body: { "long_url": "https://...", "custom_alias": "abc", "expiry": "2026-12-31" }
  Response: { "short_url": "https://tiny.url/aB3xK9z" }

GET /{short_key}
  Response: 301/302 Redirect → long_url

GET /api/v1/stats/{short_key}
  Response: { "clicks": 102345, "created_at": "..." }
```

> **Interview tip:** Mention **301 (permanent)** vs **302 (temporary)** redirect trade-off.
> - 301 → browser caches, reduces server load, but you lose analytics.
> - 302 → every request hits your server, better for analytics.

---

## 3 — High-Level Architecture

```
┌──────────┐       ┌───────────────┐       ┌──────────────┐
│  Client   │──────▶│  API Gateway  │──────▶│  App Servers │
│ (Browser) │◀──────│  / Load Bal.  │◀──────│  (Stateless) │
└──────────┘       └───────────────┘       └──────┬───────┘
                                                   │
                          ┌────────────────────────┼────────────────────────┐
                          │                        │                        │
                    ┌─────▼─────┐          ┌───────▼───────┐        ┌──────▼──────┐
                    │   Cache    │          │   Database    │        │  Key Gen    │
                    │  (Redis)   │          │ (NoSQL / SQL) │        │  Service    │
                    └───────────┘          └───────────────┘        └─────────────┘
```

### Components

| Component | Role |
|---|---|
| **API Gateway / LB** | Rate limiting, SSL termination, routing |
| **App Servers** | Stateless services handling shorten + redirect |
| **Key Generation Service** | Generates unique 7-char short keys (see below) |
| **Database** | Stores `short_key → long_url` mapping |
| **Cache (Redis)** | Caches hot/recent URLs to serve redirects fast |

---

## 4 — Short Key Generation (The Core Problem)

This is where the interviewer will drill deep. Know **all three** approaches:

### Approach A — Base62 Encoding of Auto-increment ID

```
DB auto-increment ID → Base62 encode → short key
Example: ID 125,432 → base62 → "dnh"
```

| ✅ Pros | ❌ Cons |
|---|---|
| Simple, no collisions | Single point of failure (DB sequence) |
| Predictable key length growth | Keys are sequential → guessable / security risk |

**Fix for single point of failure:** Use multiple DB servers with different ID ranges (Server 1: odd IDs, Server 2: even IDs), or a distributed ID generator like **Twitter Snowflake**.

---

### Approach B — MD5/SHA256 Hash + Truncation

```
hash = MD5(long_url)
short_key = hash[0:7]   // take first 7 chars (base62 encoded)
```

| ✅ Pros | ❌ Cons |
|---|---|
| No coordination needed | Hash collisions possible |
| Deterministic (same URL → same key) | Need collision resolution (append counter, rehash) |

**Collision resolution:**
1. Check DB — if key exists and maps to a different URL, append a counter and rehash.
2. Use **Bloom filter** for fast collision checks before hitting DB.

---

### Approach C — Pre-generated Key Pool (⭐ Recommended in interviews)

```
┌──────────────┐         ┌──────────────┐
│  Key Gen     │────────▶│  Key DB      │
│  Service     │         │ (unused keys)│
└──────┬───────┘         └──────────────┘
       │  fetch batch
       ▼
┌──────────────┐
│  App Server  │  picks from local pool
└──────────────┘
```

- **Offline process** pre-generates all possible 7-char base62 keys and stores them in a Key DB.
- App servers fetch a **batch** (e.g., 1000 keys) into local memory.
- When a key is used, it moves from `unused` → `used` table.

| ✅ Pros | ❌ Cons |
|---|---|
| Zero collisions | Slightly more infra (key DB) |
| No runtime computation | Wasted keys if a server crashes mid-batch |
| Fast — just pick next key from memory | |

> **This is the approach interviewers usually want to hear.** It scales horizontally and avoids all collision issues.

---

## 5 — Database Design

### Schema

```sql
Table: url_mapping
─────────────────────────────────
| short_key  VARCHAR(7) PK      |
| long_url   TEXT NOT NULL       |
| user_id    BIGINT              |
| created_at DATETIME            |
| expires_at DATETIME            |
─────────────────────────────────
```

### SQL vs NoSQL?

| Factor | SQL (PostgreSQL) | NoSQL (DynamoDB / Cassandra) |
|---|---|---|
| Schema | Simple, fits well | Also fits (key-value) |
| Scale | Sharding needed at high scale | Built-in horizontal scaling |
| Reads | Fast with index on PK | Very fast key-value lookup |
| **Verdict** | Fine for moderate scale | **Better at massive scale** |

> **Interview tip:** Say *"I'd start with NoSQL (DynamoDB/Cassandra) because this is essentially a key-value lookup with a read-heavy workload."*

### Partitioning Strategy
- **Hash-based partitioning** on `short_key` — distributes data uniformly.
- Avoid range-based partitioning (sequential keys create hotspots).

---

## 6 — Caching Strategy

```
Read Flow:
  Client → Cache (Redis) → hit? return long_url
                          → miss? query DB → store in cache → return
```

| Decision | Choice | Why |
|---|---|---|
| Eviction policy | **LRU** | Frequently accessed URLs stay cached |
| Cache size | ~20% of daily traffic | ~20 M entries × 500 B ≈ 10 GB — fits in memory |
| Write policy | **Write-around** | Only cache on read-miss (most URLs are rarely accessed) |

---

## 7 — Read & Write Flow (End-to-End)

### Write (Shorten)
```
1. Client sends POST /shorten { long_url }
2. App server gets a key from Key Gen Service (or local batch)
3. Store (short_key, long_url) in DB
4. Return short_url to client
```

### Read (Redirect)
```
1. Client sends GET /aB3xK9z
2. App server checks Redis cache
3. Cache hit  → 302 redirect to long_url
4. Cache miss → query DB → populate cache → 302 redirect
5. (Async) Increment analytics counter
```

---

## 8 — Scaling & Reliability

| Concern | Solution |
|---|---|
| **App layer scaling** | Stateless servers behind LB → horizontal scale |
| **DB scaling** | Shard by hash of `short_key` |
| **Cache scaling** | Redis cluster with consistent hashing |
| **Availability** | Multi-region deployment, DB replication |
| **Rate limiting** | API Gateway + token bucket (per user/IP) |
| **Monitoring** | Latency p99, cache hit ratio, error rates |

---

## 9 — Interview Follow-Up Questions & Answers

These are the curveballs interviewers love to throw:

### Q1: "How do you handle the same long URL submitted multiple times?"
> **Option A:** Return the same short URL (lookup by `long_url` — needs a secondary index or separate mapping table).
> **Option B:** Generate a new short URL each time (simpler, no extra lookup).
> Trade-off: deduplication saves storage but adds latency on writes.

### Q2: "How do you handle expired URLs?"
> - Lazy deletion: check `expires_at` on read; return 404 if expired.
> - Background cleanup: cron job deletes expired rows and reclaims keys.

### Q3: "How do you prevent abuse (spam, phishing)?"
> - Rate limiting per user/IP.
> - URL blacklist check against known malicious domains.
> - CAPTCHA for anonymous users.
> - Integrate with Google Safe Browsing API.

### Q4: "How would you add analytics?"
> - Don't block the redirect flow — use **async event processing**.
> - On each redirect, push an event to **Kafka → analytics consumer → time-series DB (ClickHouse)**.
> - Store: timestamp, geo (from IP), referrer, device, short_key.

### Q5: "What if the Key Generation Service is a bottleneck?"
> - Each app server pre-fetches a batch of keys (e.g., 10K).
> - Multiple KGS instances, each assigned a non-overlapping key range.
> - If a server dies, those unused keys are simply lost (acceptable at 3.5 T total keys).

### Q6: "301 vs 302 redirect — which one and why?"
> - **302 (Temporary)** if you want analytics (every click hits your server).
> - **301 (Permanent)** if you want to reduce load (browser caches it).
> - Most real systems (Bitly, TinyURL) use **301** for popular links and **302** for tracked campaigns.

### Q7: "How would you make this globally distributed?"
> - Deploy app servers + Redis in multiple regions (US, EU, Asia).
> - Use **GeoDNS** to route users to the nearest region.
> - DB replication: async replicas in each region (eventual consistency is fine for reads).
> - Writes go to a primary region, replicated globally.

### Q8: "How do you handle a hot/viral URL?"
> - Cache it in Redis with high priority (pin it / extend TTL).
> - Use a **CDN** — the redirect can be served at the edge.
> - Rate limit reads per short_key if needed.

### Q9: "What about custom aliases?"
> - Check if the alias is already taken (DB lookup).
> - Reserve the alias atomically (DB unique constraint / conditional write).
> - Apply length and character restrictions.

### Q10: "How do you ensure the short key is truly unique across distributed servers?"
> - **Pre-generated key pool** (Approach C) with atomic key claiming.
> - If using hashing, use a distributed lock or optimistic concurrency (check-and-insert with unique constraint).

---

## 10 — Summary: Your 30-Minute Interview Script

| Time | What to Cover |
|---|---|
| **0–5 min** | Clarify requirements, back-of-envelope math |
| **5–8 min** | API design (POST shorten, GET redirect) |
| **8–15 min** | High-level architecture diagram + key generation deep dive |
| **15–20 min** | Database choice, schema, partitioning |
| **20–25 min** | Caching strategy, read/write flow |
| **25–30 min** | Scaling, reliability, follow-up discussions |

> [!TIP]
> **Golden rule**: Always discuss trade-offs. Never present one approach as "the only way." Interviewers want to see you **compare options and justify your choice**.
