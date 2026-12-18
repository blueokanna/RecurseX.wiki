# Testing & verification

**RecurseX 0.2.7**


## Commands

Run these checks from the repository root with Rust 1.78 or stable. CI uses
the lockfile and treats compiler and rustdoc warnings as errors. See
[the workflow](../.github/workflows/ci.yml) for the platform matrix and
repeated network tests.

```sh
export RUSTFLAGS='-D warnings' RUSTDOCFLAGS='-D warnings'
cargo fmt --all -- --check

# clippy: all features, the no_std core, and std without the transports
cargo clippy --all-targets --all-features -- -D warnings
cargo clippy --no-default-features --lib -- -D warnings
cargo clippy --no-default-features --features std --all-targets -- -D warnings

# doc: rustdoc is warning-free, and doctests are tests
cargo doc --all-features --no-deps
cargo test --doc --all-features
cargo test --doc --no-default-features

# test: what ships, on the MSRV and on stable
cargo test --all-features
cargo test
cargo test --release --all-features

# features: every frontier builds, and the two cores also *run* their tests
cargo build --no-default-features
cargo test --no-default-features --lib
cargo build --no-default-features --features std
cargo test --no-default-features --features std --lib
for f in dot doh doh3 doq masque dnssec persist; do
  cargo build --locked --no-default-features --features "$f"
done
for f in dot doh masque; do
  cargo test --locked --no-default-features --features "$f" --test encrypted_upstreams
done

# release: the profile that ships, and the examples that declare their features
cargo build --release --all-features
cargo build --release --examples --all-features
cargo build --examples --no-default-features --features std
cargo package --allow-dirty
```

The `no_std` tests catch missing imports from `alloc`. The `std`-only build
checks that integration tests gate imports of optional DNSSEC and transport
modules. The three single-feature runs exercise the TLS pool with the exact
protocols available in each build.

## What the tests cover

`answer_boundaries.rs` and the DNSSEC and listener regressions check
record ownership, classes, referral ancestry, alias-negative semantics,
signature time wraparound, RDATA ordering and default client access. Recovery
tests cover UDP blackholes, TCP retry/truncation and loopback cooldown; observations
are checked against actual query results and cache hits.

The [upstream validation record](../docs/upstream-validation.md),
[resolver benchmarks](../docs/performance.md) and
[refresh experiments](../docs/refresh-validation.md) document the local
fixtures, commands and measured outcomes. Public samples cover a single
network. Device behavior and calibration on production traces require separate measurements.

- **Wire codec** (`message`, `rdata`, `name`, `qtype`, `edns`) — parse /
  serialize round-trips, name compression, truncation, error responses,
  NSEC bitmaps, EDNS options.
- **Cache** — insert/lookup across tiers, CNAME chains, serve-stale,
  NXDOMAIN store and its capacity, ECS partitioning, exact-lowest eviction,
  prefetch candidacy, sweep.
- **Stability & admission** — the hazard model's approximate update, the
  evidence ceiling that bounds accumulated model influence, fingerprint TTL-independence, score thresholds, the memory term (which
  must actually move the score).
- **Estimator / planner / alias graph / upstream** — probability growth, TOD
  profile size, bounded memory, alias edges in both directions and pruning,
  cost ranking, timeouts creating a path model. The estimator also verifies
  its self-contained `exp` and rounding against reference values.
- **Keyed identity & affinity** — the quantiser is one bucket per doubling and
  total over every `f64` including NaN; a fingerprint is stable for a fixed
  class and name and *changes* when the key does; two names in one class get
  different fingerprints; fingerprints spread over the ordering space instead
  of piling into one bin; `Debug` on a key prints nothing but `<redacted>`.
  For the affinity lottery: the selection is a pure function of key and
  subject; the share of the head slots each in-band server takes is within
  tolerance of uniform while an out-of-band server never takes one; and the
  minimal-disruption property is asserted as an **equality** — the number of
  subjects that move when a candidate is withdrawn equals the number that
  candidate was winning.
- **Value of information** — monotone in the consequence class, in the trust
  penalty, in `V`, and in how long ago the entry was last observed; bounded by
  the risk of not acting; exactly zero when there is nothing to learn; and
  finite for a class whose consequence coefficient is infinite. The scheduler is
  tested against the starvation it prevents: the reservation is asserted
  side by side with the value sort that would starve without it, and whether a
  class is represented is checked per class rather than in aggregate.
- **Policy** — rate limiting, filtering, token buckets.
- **Engine & resolver** — response classification (answer / NXDOMAIN /
  NODATA / referral / empty), QNAME minimization steps, negative TTL rules,
  coalescing (including an owner that vanishes without publishing), the
  CNAME-to-alias-edge wiring, AD/CD response flags, and the server's UDP and
  TCP paths against a stub upstream.
- **Config** — JSON round-trip, minimal document, forwarder default ports.
- **TLS pools and MASQUE** — `tests/encrypted_upstreams.rs` exercises pool
  saturation, deadlines, metered retries and DNS over a loopback CONNECT-UDP
  proxy with a separate UDP server. It also checks failed Upgrade responses,
  malformed capsules and truncated DNS replies.
- **Encrypted transports** cover framing, error codes, QUIC packet protection,
  ACK ranges and TLS handshakes. `tests/quic_interop.py` uses aioquic for
  independent DoQ and HTTP/3 checks, including Retry, a split certificate
  flight, peer identity, DNS message IDs, HTTP media type and cache age.
  `tests/http_dns.rs` checks HTTP/2 and HTTP/3 reuse and identity changes
  with a courierust server. Unit tests exercise truncated DER fields, RSA
  sign octets, certificate list boundaries, invalid key shares, out-of-order
  CRYPTO fragments and excessive stream reassembly offsets.
- **Timeouts** — `tests/iterative_path.rs` ends a dead walk at the engine's
  `query_budget_ms`, and asserts that a walk whose budget is already spent stops
  without touching the network. The DoQ transport's test puts a clock on the
  same contract: a 200 ms budget has to fail inside a second, because the
  transport used to floor the caller at ten seconds and nothing short of a clock
  could see it.
- **DNSSEC** — an authentic openssl-generated 1024-bit RSA/SHA-256 vector
  verifies; tampering with the digest or the signature fails; DNSKEY parsing
  edge cases (zero-length → 4-byte exponent).
- **Persistence** covers v2 migration, v3 ECS scope and NXDOMAIN isolation,
  TTL caps, clock rollback, disabled tiers and concurrent atomic saves.
- **Server lifecycle** — every loop stops on request: the UDP receivers, the
  handler pool, the TCP accept loop, the per-connection reader and the
  maintenance thread are all started and stopped inside a test with a
  watchdog, and a connection that goes idle (or drips one byte at a time) is
  closed instead of holding a thread forever.

## Integration tests (`tests/`)

These use the crate the way an embedder does — public API only, no access to
internals:

- `recursive_resilience.rs` counts packets for missing glue, cyclic NS sets,
  family selection, long names, EDNS negotiation, exact failure holds and
  unreachable delegations. The fixtures also check recovery after expiry.
- `openssl_dot.py` drives the `forward_resolver` example against an independent
  TLS 1.2 server. It tests signature negotiation, handshake limits, a stalled
  retry, replacement certificates, reuse and recovery after EOF.
- `iterative_path.rs` records the questions received during delegation,
  recovery and ECS retries. Minimized probes use A and omit ECS. A NODATA
  response to a probe leaves other types untouched. The suite also checks
  exact-source matching, cross-type NXDOMAIN, budget exhaustion, empty
  answers, and rejection of a twelve-server unglued referral before any
  address lookup.
- `end_to_end.rs` builds a resolver from a JSON document, binds a UDP and a
  TCP listener on port 0, queries both over the wire, asserts the second
  query is served from cache without a new upstream query, restarts a
  "process" from its `persist` snapshot (and asserts the restart needs no
  network), drives a configured forwarder, and stops everything through
  `Server::shutdown`/`Resolver::shutdown` with a join watchdog.
- `wire_robustness.rs` is the decoder's adversary: 20,000 deterministic
  pseudo-random buffers (seeded SplitMix64, so a failure reproduces), half of
  them with plausible header counts; hostile count fields; a compression
  pointer cycle; every truncation boundary of a valid message. It asserts the
  parser never panics, that anything it accepts re-encodes to something it
  accepts again, and that `truncate_for_udp` never exceeds the limit it was
  given while keeping the question and setting TC.
- `parser_robustness.rs` covers the parsers `wire_robustness.rs` cannot reach
  through `Message::parse`: every one of the 40 rdata decoders called
  directly on garbage, an `end` pointing deliberately past the end of the
  buffer, the EDNS option walker, the RSA verifier, QUIC response deframing,
  and the TLS handshake parsers. Random bytes only exercise the *rejection*
  path — these decoders require the rdata to be consumed exactly, so
  arbitrary input is almost always refused — which is why the accepted path
  is pinned down separately by a hand-written corpus of well-formed rdata for
  12 types that must re-encode byte-for-byte.

## Reading bytes that came off the network

Every wire parser reads through `crate::wire::WireBytes`, an extension trait on
`[u8]` whose reads are checked and — this is the point — contain no indexing
expression. `slice[i]` and `&slice[a..b]` answer "is there a byte here?" by
panicking, and a panic reached from a packet is a remote denial of service. With
`buf.byte_at(i)?` / `buf.u16_at(i)?` / `buf.slice_at(i, n)?` / `array_at::<N>(i)`,
the compiler cannot emit a bounds check that panics, only one that returns
`None`. The arithmetic inside is `checked_add`, so a length field of `usize::MAX`
is an error rather than a wrap. `wire::capped(bytes, limit)` is the encoding-side
counterpart, replacing `&x[..x.len().min(N)]` for length prefixes.

The crate is linted with `clippy::indexing_slicing` over the library, and that is
enforced rather than aspired to: `lib.rs` carries
`#![cfg_attr(not(test), warn(clippy::indexing_slicing))]`, so
`cargo clippy --all-targets -- -D warnings` fails on a new index expression in
shipped code. It is deliberately *not* applied to the crate's own test modules
(`cfg(not(test))`) or to the `tests/` and `examples/` targets, which are separate
crates: indexing a fixture is the clearest way to say what its bytes are, and a
wrong index there is a failing test rather than a remote fault.

The two hand-written codecs in `transports/doq/` were the last 120 sites and are
now at zero. Two things are worth recording about that conversion:

- The trap is real and it is quiet. A TLS handshake length is three octets, and
  the first attempt at this rewrite read one as a `u32` and masked it — which is
  exactly one byte away from consuming the first byte of the body it describes.
  The existing reassembly tests caught it. The fix is `WireBytes::u24_at`, which
  exists so that "three octets" cannot be spelled as "four octets, minus one".
- Some of those sites were not panics-in-waiting but live bugs. `on_stream` grew
  its reassembly buffer to the offset carried by a `STREAM` frame *before*
  checking the buffer cap, so a peer could name a terabyte and the process would
  ask the allocator for it — a one-packet remote OOM. It now bounds the length
  through `reassembly_end` (checked arithmetic, cap compared first), which has a
test of its own.

The DNS wire parsers, which have `wire_robustness.rs` and `parser_robustness.rs`
behind them, converted first and cleanly.

## Panics and lock poisoning

Every mutex in the crate is `crate::sync::Mutex`, not `std::sync::Mutex`.
The difference is one policy decision made in one place: `lock()` recovers
from poisoning instead of returning a `LockResult`, so it cannot fail. The
one reader/writer lock — the manual clock, which is read on every query — is
`crate::sync::RwLock` for the same reason.

`std::sync::Mutex` poisons itself when a thread panics while holding it, and
every later `lock().unwrap()` then panics too — a single bug on a single
thread becomes a permanent refusal to answer *any* query, because the poison
never clears. The data behind these locks is a cache, a popularity model, a
rate limiter, and connection pools: each is revalidated on use or safely
discardable, none holds an invariant whose violation could produce a wrong
answer rather than a failed lookup, and the crate denies `unsafe_code`, so a
torn value cannot become undefined behaviour. `src/sync.rs` has a test that
poisons a lock with a deliberate panic and then asserts the lock still hands
back the value it held; `src/time.rs` has the same test for the clock.

A reader/writer lock needs one thing a mutex does not. Its `Display` impl can
be reached from inside a panic message, so it must not block: a plain `read()`
there would wait on a writer held by the thread that is panicking, and a
same-thread re-entrant read is documented as liable to panic — an abort while
reporting an abort. The clock therefore renders through `try_read()` and
prints `ManualClock(<locked>)` rather than waiting, and `src/time.rs` asserts
exactly that with the write guard held.

## Independent clients and public-network checks

On Windows, explicitly run `cargo test --all-features --test system_client_interop -- --ignored --nocapture`.
It temporarily binds loopback port 53 and asks the OS nslookup client for a fixed
hosts record over UDP and TCP, then shuts down. An occupied port fails the check;
no existing service is stopped and system DNS settings are unchanged. This checks
wire interoperability, not public recursive resolution.

`cargo run --no-default-features --features std --example quick_check` exercises the
real authoritative network. Report timeouts, empty answers and response codes as
observed. The [recorded probes](../docs/upstream-validation.md) cover one network
and include verification status, failed connections and selected retry counters.
Successful address resolution alone cannot establish a DNSSEC chain.
