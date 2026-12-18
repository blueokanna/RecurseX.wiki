# Cache admission and the change-rate model

> **0.2.7** checks owner, type and class before constructing an RRset and compares canonical records for equality. Failure holds are kept separately from negative DNS answers.


The cache is *semantic*: keys are `(name, type, class, ECS partition)`, not
raw wire messages, so a CNAME chain and an NXDOMAIN for the same name live in
different structures. Entries are partitioned into hot / warm / cold tiers
plus a per-name NXDOMAIN store.

## Observable-change model

`HazardModel` is an approximate Gamma rate model over endpoint content differences,
not exact event counts. Its Chernoff calculation is conditional on that model;
forgetting and evidence ceilings do not prove resistance to forged observations.
Stale service is disabled by default. See [the corrected derivation](Refresh-Theory.md).

Content equality compares sorted canonical records exactly, excluding TTL and RRSIG
rotation. `fingerprint()` remains useful for diagnostics and scheduling, but does
not decide equality alone. RRset construction rejects mixed owners, types, classes
and mismatched covering signatures. Forwarded answers admit only data reachable
from the question's alias chain. A nonexistent target cannot make an existing
alias owner NXDOMAIN.

`durability_score()` ranks entries; risk gates use model bounds. Neither authenticates data.

## CacheScore admission

Writes use the estimator's inputs. Fresh hits use default popularity and cost
with a locality age of zero. Consecutive hits reuse that score until a write,
model update, explicit rescore or tier change. Each hit updates the serve count
and time. Expiry, generation and the next maintenance check remain fixed.

```
CacheScore = α·popularity + β·locality + γ·durability + δ·ttl + ε·cost − ζ·memory
```

with the default weights α=0.30, β=0.18, γ=0.20, δ=0.16, ε=0.11, ζ=0.05.
Each term is normalized to `[0,1]`:

- `popularity` — the estimator's normalized query rate for the zone;
- `locality` — recency of the last serve, decaying over a window;
- `durability` — the hazard model's 60 s posterior predictive probability;
- `ttl` — TTL relative to a reference;
- `cost` — estimated resolution cost relative to a reference (expensive-to-
  resolve data is worth more);
- `memory` — estimated footprint relative to a reference (subtracted).

The score determines admission and eviction. Refresh scheduling considers
demand, dependencies and work limits. Serving a stale answer requires explicit
policy, evidence and a separate risk budget.

Admission thresholds: below `min_admit_score` the entry is not cached at all;
`hot_admit_score` promotes to the hot tier, `warm_admit_score` to warm. The
tiers have hard capacities.

## Eviction

Eviction is exact and cheap. Each tier keeps a secondary index keyed by
`(quantized score, key)`, so "the lowest-scored entry" is found and removed in
`O(log n)` — no scan of the tier, and no sampling either. The obvious
implementation (walk the tier, take the minimum) is `O(n)` per insert once the
cache is full, which makes filling a cache `O(n²)` and puts an attacker-chosen
amount of work on the insert path.

Evicting from hot or warm demotes the victim one tier instead of dropping it,
so a valuable entry gets a second chance. That demotion is deliberately *not*
recursive: a cascading demotion would make the cost of a single insert
unbounded.

An entry below `min_admit_score` is not cached at all, so what the cache keeps
is what the score says is worth keeping.

## Serve-stale and prefetch

Serve-stale is disabled by default. `stale_window_secs` controls retention
after expiry (one day by default). When stale service is enabled, the planner
checks age, evidence, dependencies and the risk budget before responding.
The resolver queues a refresh and caps the stale response TTL at
`stale_serve_ttl` (30 s by default). See [stale policy](Refresh-Theory.md#stale-policy).

## NXDOMAIN store

One NXDOMAIN covers every type at the same name, class and ECS partition.
All partitions share `nx_capacity`. NODATA also keys on the requested type.
After a CNAME chain the denial applies to the final target. Its lifetime is
the smaller of SOA TTL and MINIMUM, subject to `negative_ttl_cap` (default
300 s). A new NXDOMAIN removes older RRsets at that owner in that partition,
so an expired denial cannot expose obsolete data. Zero-lifetime records are
usable only by the transaction that received them.

## ECS

Standard forwarding and local iteration can relay a client-supplied subnet.
The resolver never derives one from the socket address. Strict forwarding and
MASQUE remove ECS before sending. A client that sent ECS receives its original
network and the effective response scope. A missing upstream option implies
scope zero. An unsolicited, duplicate or mismatched upstream ECS invalidates
the reply.

Lookup starts at the supplied prefix and works toward the global partition.
Each step checks NXDOMAIN, the requested type and an applicable CNAME before
trying a broader prefix. A global address therefore cannot mask a scoped
alias. The most restrictive scope along the chain governs the assembled
answer. A client without ECS reads only global data.

| Source | Upstream scope | Eligible requests |
| --- | --- | --- |
| `/25` | `/24` | Matching `/24` and more specific networks |
| `/16` | `/24` | The original `/16` only, as eight address bits are unknown |
| `/25` | `/0` or omitted | All clients |

The key holds `min(source, scope)` address bits. The entry retains the
original scope for exact matching, including after a restart. See
[RFC 7871 §7.3.1](https://www.rfc-editor.org/rfc/rfc7871#section-7.3.1).
RecurseX isolates scoped denials as well. [Section 7.4](https://www.rfc-editor.org/rfc/rfc7871#section-7.4)
describes differences between resolvers on negative answers. Referral NS
and glue guide the current walk. ECS queries bypass delegation reuse.
