# Persistence (L3 tier)

The `persist` feature saves the semantic cache in a single `rustbinary`
frame. A restart retains the stability model and admission score of each
restored entry. The loader clears validation flags and skips positive DNAME
RRsets because the snapshot cannot re-establish a validated subtree redirect.
DNSSEC validation still requires a complete chain and any applicable proofs.

## Format

`src/cache/persist.rs` writes format **v3**. The header identifies the format
and save time. Each entry contains a canonical owner, type, class, optional
ECS partition, tier, record data, timestamps, serve count, model state and
score. RRsets use DNS wire format with uncompressed names.

Version 3 stores the original scope alongside the known ECS address bits.
NXDOMAIN entries record the class and partition and apply across types.
The reader accepts global v2 entries, including IN NXDOMAIN. It skips v2
subnet entries because the saved prefix alone cannot establish which clients
may reuse the answer. Older readers reject a v3 frame.

## Write path

`save_to` creates a unique temporary file, writes and synchronizes the frame,
then atomically replaces the destination. Windows retries transient sharing
failures. Unix also synchronizes the parent directory. The maintenance loop
uses `save_interval_ms` (60 s by default in JSON). `Resolver::persist_cache()`
requests an immediate save.

## Restore rules

- A missing file restores zero entries. `load_from` reports I/O and codec errors.
- The loader bounds file size, collection lengths, nesting and decoding work.
- Entries with future insertion times or nonpositive lifetimes are discarded.
  The return value counts successful admissions, including entries evicted
  later during the same load. A disabled tier cannot admit an entry.
- Restored lifetimes respect the saved absolute expiry, the individual record
  and signature TTLs, and the current TTL caps. Expired NXDOMAIN entries are
  discarded. Other entries within the stale window enter the cold tier and
  remain subject to the configured stale policy.

## Tests

`cargo test --all-features --lib cache::persist::tests` exercises binary
round trips, concurrent saves, expiry, admission limits, malformed records,
exact source matching, scoped NXDOMAIN and v2 migration.
