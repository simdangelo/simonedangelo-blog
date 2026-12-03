---
date: 2026-11-11
---

*This chapter is based on the [Bitly problem breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/bitly) from Hello Interview.*

# Understanding the Problem

**Bitly** is a URL shortening service that converts long URLs into short, manageable links. It also provides analytics for those links, although analytics is outside the scope of this design.

A URL shortener is one of the most common entry-level system design interview questions. Its apparent simplicity is deceptive: the core flow is easy to describe, but uniqueness, read scalability, and counter coordination at scale each require deliberate choices.

## Functional Requirements

Functional requirements are the features the system must provide to satisfy its users. In an interview, the interviewer may state them upfront, or may expect the candidate to ask clarifying questions and identify them. If the product is unfamiliar, targeted questions are the fastest way to close the gap. The objective is to isolate the three or four features that define the product, not to enumerate every secondary feature.

The core requirements are:

1. **Create a short URL.** A user submits a long URL and receives a shortened version.
   - The user may optionally provide a **custom alias**, such as `short.ly/my-custom-alias`.
   - The user may optionally provide an **expiration date**, after which the short URL stops working.
2. **Redirect to the original URL.** A user who visits the short URL is sent to the original long URL.

The following features are below the line, meaning they are out of scope:

- User authentication and account management.
- Analytics on link clicks, such as click counts and geographic data.

These features add substantial complexity without being essential to the basic operation of a URL shortener. In a real interview, it is worth discussing with the interviewer whether they belong in the design.

The requirements at a glance:

| Functional requirements | Non-functional requirements |
|---|---|
| Create a short URL from a long URL | Unique short codes |
| Optional custom alias | Redirect latency below 100 ms |
| Optional expiration date | 99.99% availability, availability over consistency |
| Redirect a short URL to its original URL | 1 billion URLs and 100 million DAU |

## Non-Functional Requirements

Non-functional requirements describe how the system behaves rather than what it does. They define qualities such as scalability, latency, security, and availability, and are usually expressed as measurable targets.

The core non-functional requirements are:

1. **Uniqueness.** Each short code maps to exactly one long URL.
2. **Low redirect latency.** Redirection should complete in under 100 ms.
3. **High availability.** The system should be available 99.99% of the time, prioritizing availability over strong consistency.
4. **Scale.** The system should support 1 billion shortened URLs and 100 million daily active users.

The following are out of scope:

- Real-time consistency for analytics.
- Advanced security features such as spam detection and malicious URL filtering.

One property of this system deserves particular emphasis: **the read-to-write ratio is extremely skewed**. Users access shortened URLs far more often than they create them. A plausible ratio is 1,000 redirects for every new short URL. This asymmetry shapes nearly every later decision, from database choice to caching strategy to service decomposition.

# The Set Up

## Defining the Core Entities

The first step is to identify the primary entities that the system persists and exchanges. At this stage, a broad list is sufficient; fields and relationships become clearer once the API and access patterns are known.

For a URL shortener, the core entities are:

1. **Original URL.** The long URL that the user wants to shorten.
2. **Short URL.** The shortened link that the user receives and shares.
3. **User.** The person who created the short URL.

## The API

The API is the contract between the client and the backend. Each functional requirement maps to one or more endpoints. Most systems of this kind use REST, so the main design decision is which HTTP method to use:

- **POST** creates a resource.
- **GET** reads a resource.
- **PUT** updates a resource.
- **DELETE** deletes a resource.

Creating a short URL is a POST because it creates a new mapping in the database:

```http
POST /urls
{
  "long_url": "https://www.example.com/some/very/long/url",
  "custom_alias": "optional_custom_alias",
  "expiration_date": "optional_expiration_date"
}
->
{
  "short_url": "http://short.ly/abc123"
}
```

Redirecting is a GET because it reads an existing mapping:

```http
GET /{short_code}
-> HTTP 302 Redirect to the original long URL
```

The choice between 301 and 302 is discussed in the redirect section.

# High-Level Design

The high-level design starts from the functional requirements and builds the simplest system that satisfies them. Performance and scale are addressed afterward, one non-functional requirement at a time.

## 1) Creating a Short URL

The first requirement is the ability to submit a long URL and receive a shortened version. At a high level, the system needs three components:

1. **Client.** A web or mobile application through which users interact with the service.
2. **Primary Server.** The application server that receives requests, validates input, and generates short codes.
3. **Database.** The persistent store that maps short codes to original URLs, together with aliases and expiration dates.

The data model is a single `URLs` table:

- `short_code` (or `custom_alias`), the lookup key
- `original_url`
- `creation_time`
- `expiration_time` (optional)
- `created_by`

The creation flow is:

1. The client sends `POST /urls` with the long URL, optional custom alias, and optional expiration date.
2. The server validates the URL format, using a library such as `is-url` or a simple validation routine.
3. The server generates a short code. For now, this is treated as a black box; the next section examines how to generate it.
4. If the user supplied a custom alias, the server verifies that it is available and uses it as the short code. To prevent custom aliases from colliding with future generated codes, generated codes can be prefixed with a character that aliases cannot contain, or the two kinds of codes can be stored in separate namespaces.
5. The server inserts the mapping into the database and returns the short URL to the client.

```mermaid
flowchart LR
    C[Client] -->|"POST /urls"| P[Primary Server]
    P -->|"1. generate short code<br/>2. INSERT mapping"| DB[(Database)]
    P -->|"short_url"| C
```

One optional optimization is **deduplication**: before generating a new code, the server checks whether the same long URL has already been shortened and returns the existing code. Most URL shorteners do not do this, because different users may want separate expiration dates, independent analytics, or different custom aliases for the same destination. Deduplication saves storage but removes those capabilities.

## 2) Redirecting to the Original URL

A short URL exists on a domain owned by the service. If the site is `short.ly`, a short URL looks like `short.ly/abc123`, and every request for that URL reaches the service's infrastructure.

```mermaid
flowchart LR
    C[Client] -->|"GET /{short_code}"| P[Primary Server]
    P -->|"SELECT by short_code"| DB[(Database)]
    DB -->|"original_url"| P
    P -->|"302 Found<br/>Location: original_url"| C
```

The redirect flow is:

1. The browser sends `GET /abc123`.
2. The server looks up `abc123` in the database.
3. If the code exists and has not expired, the server retrieves the corresponding long URL. Expiration is checked by comparing the current time with the stored expiration time. If the code has expired, the server returns `410 Gone`.
4. The server sends an HTTP redirect response, and the browser navigates to the original URL.

Expired mappings can be removed by a periodic background job, or retained with their expiration date. Either way, the cache TTL should be set to match or be shorter than the URL expiration time so that stale entries are evicted automatically.

### 301 vs 302

There are two common redirect status codes, and the choice has real consequences.

**301 Moved Permanently** indicates that the resource has moved permanently. Browsers typically cache the response, so subsequent requests for the same short URL may go directly to the long URL and bypass the service entirely.

```http
HTTP/1.1 301 Moved Permanently
Location: https://www.original-long-url.com
```

**302 Found** indicates that the resource is temporarily available at a different URL. Browsers do not cache it by default, so future requests continue to reach the service first.

```http
HTTP/1.1 302 Found
Location: https://www.original-long-url.com
```

In both cases, the browser follows the redirect automatically, and the user may never notice that a redirect occurred.

A URL shortener usually prefers **302** for three reasons:

- The service retains control over the redirection and can change or expire a link later.
- Browsers do not cache the redirect, avoiding stale behavior when a link is updated or deleted.
- Every request reaches the service, which makes click tracking possible, even though analytics is out of scope for this design.

# Potential Deep Dives

At this point the system satisfies the functional requirements. The remaining work is to satisfy the non-functional requirements: uniqueness of short codes, fast redirects, and scale. Each is examined in turn.

## 1) How Can We Ensure Short URLs Are Unique?

The high-level design treated short code generation as a black box. Opening that box reveals three constraints:

1. Short codes must be **unique**.
2. Short codes must be **as short as possible**.
3. Short codes must be **generated efficiently**.

The constraints pull against one another, which is why the problem is interesting. A few candidate approaches illustrate the tradeoffs.

### Bad Solution: Long URL Prefix

#### Approach

The simplest possible approach is to take the first N characters of the long URL as the short code. With N equal to 8, `www.linkedin.com/in/evan-king-40072280/` would become `short.ly/www.link`.

#### Challenges

This fails the uniqueness constraint immediately. Any two URLs that share the first N characters map to the same short URL. When a user requests `short.ly/www.link`, the service cannot know whether the intended destination is `www.linkedin.com/in/evan-king-40072280/`, `www.linkedin.com/in/stefanmai/`, or any of the countless other URLs with the same prefix. The approach is fundamentally broken.

### Great Solution: Hash Function

#### Approach

Uniqueness requires entropy, so the next instinct is to introduce randomness. One option is a **random number generator**: draw a random number for each new URL and use it as the short code. JavaScript's `Math.random()` is the simplest example, and a cryptographic random generator can provide greater unpredictability. Randomness alone, however, does not guarantee uniqueness. With enough URLs, the **birthday paradox** makes collisions likely, and a random draw gives the system no deterministic way to reason about or reproduce a code.

A **hash function** offers a more structured source of entropy. It takes the long URL and returns a deterministic, fixed-size output. Because the function is deterministic, the same long URL always produces the same short code without a database lookup. That property can be desirable, for deduplication, or undesirable, when multiple codes are needed for one URL or when an attacker should not be able to find an input that produces a chosen code. In the latter cases, a secret salt or nonce can be added; with a secret key, the construction becomes an HMAC and the output is no longer predictable.

**Why encode at all?** The hash output is a fixed-size binary value. SHA-256, for example, produces 256 bits. Raw binary cannot be placed directly in a URL: many byte values are not URL-safe, and the result would be unreadable and cumbersome to copy. Encoding converts the binary value into a string of characters from a chosen alphabet. The base determines how many bits each character carries: binary uses 1 bit per character, hexadecimal uses 4, base36 uses about 5.17, base62 uses about 5.95, and base64 uses 6. A larger base produces a shorter string for the same value. A 256-bit SHA-256 output, for example, would require 256 binary characters, 64 hexadecimal characters, or about 43 base62 characters.

**Why base62?** Base62 uses the ten digits, the 26 uppercase letters, and the 26 lowercase letters. Every character is URL-safe, so the code can appear in a path without percent-encoding. Base64 is slightly more compact, but its standard alphabet includes `+` and `/`; the slash is a path separator in URLs, and the plus sign can be interpreted as a space in query strings. Base64 also uses `=` padding, which is awkward in URLs. Base36 (digits and lowercase letters) avoids those characters but is less compact: it carries about 5.17 bits per character, so the same amount of entropy requires a longer code. Base62 is the practical middle ground: compact, case-sensitive, and free of reserved URL characters.

With eight base62 characters, the code space is `62^8 ≈ 218 trillion`, or about 47.6 bits of entropy. The short code keeps only the first 8 characters of the encoded hash, so it carries about 47.6 bits of information rather than the full 256 bits. Each additional character multiplies the space by 62 and adds about 5.95 bits. This is why the length of the code is a direct dial for collision probability: every character makes the space 62 times larger, and the birthday bound scales with the square root of that space.

```mermaid
flowchart LR
    U[Long URL] --> N[Canonicalize]
    N --> H["Hash function<br/>SHA-256"]
    H --> B["Base62 encode"]
    B --> T["Take first 8 characters"]
    T --> S[Short code]
```

The process in pseudocode:

```python
input_url = "https://www.example.com/some/very/long/url"

# Canonicalize first: lowercase the host, strip default ports,
# normalize a trailing slash, and so on.
canonical_url = canonicalize(input_url)

hash_code = hash_function(canonical_url)
short_code_encoded = base62_encode(hash_code)
short_code = short_code_encoded[:8]   # 8 characters
```

#### Challenges

Despite the appearance of randomness, collisions remain possible. Two different probabilities are easy to confuse:

- **Next-code collision:** if the code space has size `|S|` and `n` codes are already in use, the probability that the next generated code matches an existing one is approximately `n / |S|`.
- **Cumulative collision:** the probability that at least one collision has occurred among the `n` codes is the birthday probability.

The first can look small even at scale. The second grows much faster, and it is the one that matters for uniqueness. **The birthday paradox** explains why. Imagine a room with 23 people. Most people guess that the chance of two sharing a birthday is low, because 23 is small compared with 365. A common calculation is `23 / 365 ≈ 6%`, but that answers a different question: it is the probability that someone shares a birthday with one specific person, not the probability that any two people in the room share a birthday.

The correct approach counts pairs rather than individuals. With 23 people, there are `C(23, 2) = 23 × 22 / 2 = 253` pairs. Assuming birthdays are uniformly distributed, each pair has a `1 / 365` chance of matching. The pairs are not independent, so their probabilities cannot simply be added, but the number of pairs explains why the chance is much higher than intuition suggests.

The exact probability is easier to compute by complement. The probability that everyone has a different birthday is:

```text
P(no match) = (365/365) × (364/365) × (363/365) × ... × (343/365)
            ≈ 0.4927
```

Therefore, the probability that at least one pair matches is:

```text
P(match) = 1 - 0.4927 ≈ 0.5073
```

The effect grows quickly with the size of the group:

| People | Probability of at least one shared birthday |
|---|---|
| 10 | 11.7% |
| 23 | 50.7% |
| 30 | 70.6% |
| 50 | 97.0% |

In other words, 23 people are enough to make a shared birthday more likely than not. The result is surprising, not contradictory; the name "paradox" is historical.

The same mathematics applies to any value drawn from a finite set. If there are `d` possible values and `n` independent draws, the probability of at least one collision is approximately:

```text
P(collision) ≈ 1 - exp(-n(n-1) / (2d))
             ≈ 1 - exp(-n² / (2d))
```

The approximation is accurate when `n` is much smaller than `d`, which is the usual case in system design. The 50% threshold is reached at roughly:

```text
n ≈ 1.177 × sqrt(d)
```

This square-root relationship is the key insight. Doubling the number of possible codes does not double the number of codes needed to reach a 50% collision chance; it multiplies that number by `sqrt(2) ≈ 1.41`. Collisions scale with the square of the number of draws, not linearly.

For a well-designed hash function, the truncated output behaves enough like a uniform random draw for this model to apply. In the URL shortener, the "birthdays" are the generated short codes, and the "calendar" is the code space. With eight base62 characters, `d = 62^8 ≈ 218 trillion`. The 50% collision threshold is therefore only about 17 million codes:

```text
n ≈ 1.177 × sqrt(62^8) ≈ 17.4 million
```

At 1 billion codes, a collision is not merely likely; it is effectively certain. This is why the per-draw probability `n / |S|` can look small while the cumulative risk is high.

Reducing the probability requires more entropy, which means longer codes, and longer codes undermine the purpose of a URL shortener. Detecting and resolving collisions also requires database lookups at insertion time, adding latency and operational complexity. The three constraints, uniqueness, shortness, and efficiency, cannot all be optimized at once.

A practical implementation enforces a `UNIQUE` constraint on the short code column. If an insert fails because the code already exists, the server retries with a bounded number of attempts, typically three to five. If all attempts fail, it falls back to another strategy or returns an error. On each retry, a random salt can be added to the hash input so that the next candidate is different.

### Great Solution: Unique Counter with Base62 Encoding

#### Approach

A different approach removes collisions by construction. Instead of generating a random or hashed value, **assign each new URL the next value of a counter** and **encode that value in base62**. The first URL gets 0, the second gets 1, the third gets 2, and so on. The result is compact, deterministic, and guaranteed unique.

**Redis** is particularly well suited to managing the counter. Redis executes commands on a single thread, so there are **no race conditions** between concurrent increments, and its `INCR` command atomically increments the counter and returns the new value. Two simultaneous calls always receive different values: one may receive 1000, the other 1001. This guarantee applies to a single Redis instance and a single counter key.

```mermaid
flowchart LR
    C[Client] -->|"POST /urls"| W[Primary Server]
    W -->|"INCR"| R[(Redis counter)]
    R -->|"next integer"| W
    W -->|"base62 encode"| S[Short code]
    W -->|"INSERT mapping"| DB[(Database)]
```

Because every counter value is unique, no collision check is needed. Incrementing a counter and encoding the result is computationally cheap and supports high throughput. With appropriate counter management, the system scales horizontally. The short code can also be decoded back to the original integer, which can be useful for database lookups.

#### Challenges

The counter approach has its own challenges.

**Coordination in a distributed environment.** Redis's single-threaded execution solves atomicity, not distribution. The architecture still has to guarantee that every writer uses the same authoritative counter. The main failure modes are:

- **Multiple Write Service instances.** If an instance keeps a local counter, it will restart at 0 and generate codes that another instance has already produced.
- **Multiple regions.** If each region runs its own Redis without coordination, the regions will generate overlapping sequences. They need disjoint counter ranges or a single global counter.
- **Failover.** Redis replication is asynchronous by default. A promoted replica may be behind and reissue values that were already used. The `UNIQUE` constraint on `short_code` catches the resulting duplicates, but the write service must retry.
- **Counter batching.** Batches must be allocated atomically, for example with `INCRBY`, so that two instances never receive overlapping ranges.

The counter is therefore a shared dependency, and its replication, failover, and multi-region behavior must be designed explicitly. These concerns are addressed in the scaling section.

**Predictability.** Sequential codes are easy to enumerate. An attacker can iterate through codes and discover every URL in the system, along with the total number of URLs. If this matters, a reversible transformation such as XOR with a secret key can be applied before base62 encoding, which obfuscates the sequence without changing its length. Alternatively, the risk can be accepted: short URLs are usually intended to be shared publicly anyway.

**Length growth.** The code length grows with the counter. The practical question is how quickly. At 1 billion URLs, the counter value in base62 is `15ftgG`, which is only six characters. A six-character code space contains 62^6, or roughly 56 billion, values. Only beyond that point is a seventh character needed, and 62^7 provides over 3.5 trillion values. Even at very large scale, the codes remain short.

## 2) How Can We Ensure That Redirects Are Fast?

The next non-functional requirement is a redirect latency below 100 ms. Without optimization, the database must examine every row in the `URLs` table to find a matching short code. This is a **full table scan**, and it becomes prohibitively slow as the table grows to millions or billions of rows.

This is a textbook case of the **scaling reads** pattern. The read-to-write ratio is extreme, potentially thousands of clicks per short URL, so aggressive caching is essential.

### Good Solution: Add an Index

#### Approach

An **index** is the database equivalent of a book's table of contents or a library's card catalog. It maintains a separate, sorted structure of short codes, each pointing to the location of the full row. The database can search that structure instead of scanning every row.

Most relational databases use **B-tree indexes** by default. A B-tree index on the short code column provides `O(log n)` lookup time, which is efficient even for very large tables.

The short code should also be the **primary key** of the table. A primary key automatically creates an index and enforces uniqueness, so the design gains both query performance and data integrity. The database will reject duplicate short codes, which is also the final safety net for the counter approach described earlier.

#### Challenges

Indexing reduces lookup time dramatically, but the data still lives on disk. A modern SSD can handle roughly 100,000 IOPS (input/output operations per second), which is fast, but the volume of redirects can overwhelm a single database instance.

The arithmetic makes the problem concrete. With 100 million daily active users, each performing an average of five redirects per day, the system handles:

```text
100,000,000 users × 5 redirects = 500,000,000 redirects per day
500,000,000 / 86,400 seconds ≈ 5,787 redirects per second
```

That figure assumes traffic is evenly distributed across the day, which it is not. Traffic peaks matter, so the design should tolerate a spike of roughly 100 times the average, or about 600,000 reads per second.

Even with efficient indexes, a single database instance will struggle at that rate. Response times will rise, requests may time out, and write operations may be affected.

### Great Solution: In-Memory Cache

#### Approach

The next step is to place an **in-memory cache** such as **Redis** or **Memcached** between the application server and the database. The cache stores the hot mappings of short codes to long URLs.

When a redirect request arrives, the server checks the cache first. A **cache hit** returns the long URL directly from memory. A **cache miss** falls through to the database, retrieves the long URL, and writes it into the cache for subsequent requests.

```mermaid
flowchart LR
    C[Client] -->|"GET /{short_code}"| P[Primary Server]
    P -->|"1. GET short_code"| CA[(Redis cache)]
    CA -->|"cache hit: original_url"| P
    P -->|"2. on miss: SELECT"| DB[(Database)]
    DB -->|"original_url"| P
    P -->|"302 redirect"| C
```

The performance gap between memory and disk motivates the cache:

- Memory access: about 100 nanoseconds, or 0.0001 ms
- SSD access: about 0.1 ms
- HDD access: about 10 ms

Memory is therefore roughly 1,000 times faster than an SSD and 100,000 times faster than an HDD. In throughput terms, memory can support millions of reads per second, an SSD about 100,000 IOPS, and an HDD only 100 to 200 IOPS.

#### Challenges

Caching introduces its own difficulties:

- **Invalidation.** Updates and deletions must be reflected in the cache. The problem is smaller here because URLs are read-heavy and rarely change, but it does not disappear.
- **Warm-up.** A cold cache sends the first requests to the database until the working set is loaded.
- **Memory limits.** The cache cannot hold everything, so its size, eviction policy, and admission policy must be chosen deliberately. **LRU (Least Recently Used)** is a common default because recent short URLs tend to be the most popular.
- **Operational complexity.** A cache is another component to deploy, monitor, and reason about. Its tradeoffs and invalidation strategy should be discussed explicitly.

### Great Solution: CDNs and Edge Computing

#### Approach

Latency can be reduced further by serving the short URL domain through a **Content Delivery Network (CDN)** with points of presence (PoPs) distributed around the world. CDN nodes cache the short-code mappings, so a redirect request can be handled close to the user instead of traveling to a central data center.

The redirect logic itself can also run at the edge, using platforms such as Cloudflare Workers or AWS Lambda@Edge. In that model, a popular short code can be resolved and redirected entirely at the CDN, without reaching the origin server.

The benefit is largest for popular links, where the redirect never touches the primary infrastructure.

#### Challenges

The cost is additional complexity:

- Cache invalidation and consistency across CDN nodes are difficult.
- Edge functions require separate configuration and a different deployment model.
- CDN and edge services add cost, especially at high traffic volumes.
- Edge functions have limits on execution time, memory, and available libraries, so the redirect logic must be small and efficient.
- Debugging and monitoring are harder in a distributed edge environment than in a centralized service.

CDNs and edge computing trade cost and complexity for performance. Whether the trade is worthwhile depends on price sensitivity, user experience requirements, and traffic patterns.

## 3) How Can We Scale to 1 Billion URLs and 100 Million DAU?

Much of the scaling work is already in place: the cache absorbs the read load. The remaining question is how the write path and storage behave at the target scale.

### Database Size

Start with the size of a single row:

- Short code: about 8 bytes
- Long URL: about 100 bytes
- Creation time: about 8 bytes
- Optional custom alias: about 100 bytes
- Expiration date: about 8 bytes

That totals roughly 200 bytes. Rounding up to 500 bytes leaves room for additional metadata such as the creator ID and an analytics ID.

For 1 billion mappings:

```text
500 bytes × 1,000,000,000 rows = 500 GB
```

Modern SSDs hold far more than 500 GB, and the number of URLs on the internet provides a natural upper bound on growth. If storage ever became a constraint, the data could be sharded across multiple servers. For now, a single PostgreSQL instance is sufficient.

### Database Technology

Which database technology should the system use? Most of them would work. The cache has absorbed the heavy read throughput, and the write throughput is modest. If roughly 100,000 new URLs are created per day, that is about one new row per second, a trivial load for PostgreSQL, MySQL, or DynamoDB.

The practical advice is to choose the database with which the team is most experienced. If there is no strong preference, PostgreSQL is a safe default.

### What If the Database Goes Down?

High availability always deserves explicit treatment. Two common strategies are:

1. **Replication.** PostgreSQL and similar databases support replicas on separate servers. If the primary fails, a replica can be promoted. This adds complexity, because the application must be able to interact with any replica, and it adds operational overhead.
2. **Backups.** Periodic snapshots stored in a separate location protect against data loss and corruption. Backups are a recovery mechanism rather than an automatic failover mechanism, but they are still essential.

### Scaling the Primary Server

The read-to-write asymmetry reappears at the application layer. Reads and writes have very different resource profiles, so they can be separated into a **microservice architecture**:

- The **Read Service** handles redirects.
- The **Write Service** handles the creation of new short URLs.

Each service then scales independently. The Read Service can run many instances to absorb redirect traffic, while the Write Service needs far fewer.

Both services scale horizontally by adding instances and distributing requests across them, typically at random or through a load balancer. Horizontal scaling avoids the limits of a single machine and provides redundancy.

### What About the Counter?

Horizontal scaling of the Write Service creates a new problem. If each instance kept its own local counter, different instances would generate the same sequence of codes: 0, 1, 2, and so on. Short codes would no longer be globally unique. The system needs a single source of truth for the counter, accessible to every Write Service instance.

A centralized Redis instance solves this. It stores the counter and any other metadata that must be shared across write instances. The Write Service asks Redis for the next value, encodes it, and stores the resulting mapping. Redis is single-threaded, fast, and supports atomic increments, so all instances see a consistent sequence.

### Is the Extra Network Request a Problem?

Each new write now requires a round trip to Redis. Is that overhead acceptable? In practice, yes. Network requests are fast, and the additional round trip is small compared with the rest of the write path.

If the overhead ever matters, **counter batching** removes most of it:

1. Each Write Service instance requests a batch of counter values, for example 1,000 at a time.
2. Redis atomically increments the counter by 1,000 and returns the start of the batch.
3. The instance allocates values from the batch locally, without contacting Redis for each URL.
4. When the batch is exhausted, the instance requests another one.

Batching reduces the load on Redis while preserving global uniqueness. It also reduces the number of network calls per write.

### Counter High Availability

The counter is a critical dependency: if it is unavailable, URL creation stops. Redis Sentinel or Redis Cluster provides automatic failover. A single Redis instance can handle more than 100,000 operations per second, which far exceeds typical URL shortening rates, especially with batching.

For a multi-region deployment, each region can receive a disjoint range of counter values, for example 0 to 1 billion for region A and 1 billion to 2 billion for region B. Each region then coordinates only with its local Redis, and writes stay local. Reads can still be served globally through distributed caches.

If Redis fails before replicating its latest value, the counter may reissue a few values that were already handed out. That is acceptable because the system needs uniqueness, not continuity: the `UNIQUE` constraint rejects the duplicates, and the write service retries with the next available value.

# Final Design

The complete design combines the pieces:

- An **API Gateway** routes each request to the appropriate service.
- The **Read Service** handles `GET /{short_code}`, checking the **Redis cache** first and falling back to the **database** on a miss, then returning a 302 redirect.
- The **Write Service** handles `POST /urls`, obtains a counter value from the **global Redis counter**, generates the short code, and writes the mapping to the database.
- The **database** stores the canonical mapping and enforces uniqueness of short codes.

```mermaid
flowchart TB
    C[Clients] --> GW[API Gateway]
    GW -->|"GET /{short_code}"| RS["Read Service<br/>lookup + 302 redirect"]
    GW -->|"POST /urls"| WS["Write Service<br/>generate + save"]
    RS -->|"1. lookup"| CA[(Redis cache)]
    RS -->|"2. on miss"| DB[(Database)]
    WS -->|"INCR / batch"| GC[(Global counter<br/>Redis)]
    WS -->|"INSERT mapping"| DB
```

# What Is Expected at Each Level

The URL shortener is an entry-level system design question, but that does not make it trivial. The depth of the discussion reveals the candidate's level.

## Mid-Level

A mid-level candidate should produce a working high-level design that handles both shortening and redirection. The expected flow is: the user submits a long URL, the system generates a short code, stores the mapping, and redirects users who visit the short URL.

The candidate should recognize that short code generation must guarantee uniqueness and should propose at least one reasonable approach, either hashing or a counter. The candidate should also understand why a 302 redirect is used, even if the status code itself is unfamiliar, and should be able to discuss basic database indexing. With some prompting, the candidate should recognize that a cache improves read performance given the read-heavy workload.

## Senior

A senior candidate should drive the conversation and proactively identify the central challenges: unique code generation at scale, fast redirects, and horizontal scaling. The tradeoff between hashing, with its collision handling, and a counter, with its coordination overhead, should be articulated without prompting.

The candidate should discuss caching in detail, including invalidation for expired URLs, and should propose a reasonable database choice with justification. At the scaling stage, the candidate should recognize that separating the read and write services follows naturally from the asymmetric workload, and should understand how to scale the counter across multiple write instances using Redis or a similar coordination service.

## Staff+

A staff-level candidate should see past the textbook solution and discuss production concerns. The read-heavy nature of the system should be recognized immediately and should shape the design from the start.

The candidate should proactively raise multi-region deployment, counter range allocation, and Redis failover behavior, particularly if counter batching is part of the design. The security implications of predictable short codes should be understood, along with possible mitigations. Product thinking also matters: custom alias collision prevention, URL expiration cleanup, and the way the design would evolve as requirements change. The goal is not only to solve the problem but to show that the system can be operated and maintained at scale.
