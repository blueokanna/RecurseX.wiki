# Alias dependency

> **0.2.7** caches an alias and its target separately. A terminal NXDOMAIN applies only to the target. Dependency risk uses a conditional union bound.


A resolver serves `www.example.com A` from cache only while **both** the CNAME
at `www` and the target's address data are fresh. That is a dependency between
two cache entries, and a cache cannot represent it: `BTreeMap<key, data>` has
no notion of one entry being useful only while another is fresh.

`src/alias.rs` records that one relation and nothing else.

## The relation

```
(www.example.com, CNAME) ──alias──▶ (cdn.example.net, A)
```

The resolver records CNAME dependencies from upstream answers and from cache
lookups in the global partition. The scheduler verifies the current CNAME target
before using an edge to estimate refresh gain.

Both directions are stored:

- `dependents(key)` — the aliases that `key` keeps servable;
- `depends_on(key)` / `closure(key, max)` — the data an alias needs fresh.

## What it buys

Maintenance uses the reverse edges to find questions that share a target. A
single target refresh can restore every demanded answer with a usable CNAME. If
both the CNAME and target block an answer, the `pairs` scheduler can account for
the benefit of refreshing them together. The request path uses
`Resolver::refresh_with_dependents` when a serve-stale hit queues recovery.

## Bounding

`max_edges` caps the graph; at the cap a new edge is simply not recorded (the
prune makes room again), which keeps `link` at `O(log n)` instead of putting an
eviction scan on the resolution path. The maintenance thread calls
`prune(now, max_age)` on every tick and samples the edge count into the
statistics as `alias_edges`.

The budget comparison and independent audit are documented in [refresh validation](../docs/refresh-validation.md).
