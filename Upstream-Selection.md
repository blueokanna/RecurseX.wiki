# Upstream selection cost model

> **0.2.7** uses one deadline for the walk, nested address discovery, retries and fallback. The [validation record](../docs/upstream-validation.md) includes packet counts for cold and cached delegations.


Picking an authoritative server by raw RTT is wrong. A server that is fast
92% of the time can be *more expensive in expectation* than a slightly
slower server that never fails, once retransmissions and SERVFAIL penalties
are counted.

## The per-authority path model

Each `(authority, endpoint)` pair carries a small statistical model:

- EWMA RTT and RTT variance;
- loss count and SERVFAIL count;
- a bounded number of tracked paths (`bounded_paths`).

## Expected resolution cost

Selection ranks candidates by

```
cost = rtt_ewma + conn_setup + loss_penalty + failure_penalty
loss_penalty    = RTO · p_loss / (1 − p_loss)
failure_penalty = RTO · p_servfail · 1.5
```

where `p_loss` and `p_servfail` are smoothed failure probabilities and `RTO`
is the retransmit budget. Unknown paths get a neutral prior (one 100 ms RTT
plus transport setup), and are *slightly preferred* so they get probed —
otherwise a new, possibly better server would never be learned.

## Feedback

Every exchange records `record_success` / `record_timeout` / `record_servfail`
into the model. A server that starts failing accumulates penalty; a server
that recovers decays back. The resolver only queries servers that clear the
attempt budget per exchange, bounded by `max_servers_tried` and
`max_total_attempts` so a pathological zone cannot burn the whole request
timeout.

## Transport setup

`Proto::setup_rtts()` models cold setup as zero RTTs for UDP, one for TCP,
DoQ and DoH3, two for DoT and DoH, and three for MASQUE including the
HTTP/1.1 Upgrade. These are model inputs. Actual session reuse is visible
through `Resolver::tls_pool_report`. Iterative UDP queries may retry over
TCP on timeout or truncation when the remaining budget permits it.

## Exchange-level failure policy

Authority selection keeps the best-ranked endpoint first and gives the other
address family the second turn when available. Each candidate gets a turn
before a new round begins. A given question can use at most three UDP attempts
per endpoint across restarts and EDNS retries. External nameserver addresses
are resolved on demand, leaving an exchange for the client question.

`ForwarderSet::exchange_with` can try another candidate after REFUSED, SERVFAIL,
a cyclic alias or an unsupported extended RCODE. NXDOMAIN and YXDOMAIN with a
matching DNAME overflow proof terminate the exchange. Where alternatives exist,
a loopback timeout or I/O error starts a five-second cooldown. A network change
resets it. If all candidates are cooling down, the last gets one probe.

`engine.failureCacheSecs` sets the initial hold for repeated failures. Exact
questions and unresponsive zones have separate in-memory indices. A complete
delegation whose addresses all fail to respond can suppress repeated walks
through the parent. The parent's DS for that delegation remains reachable.
Fresh local data takes priority. See [RFC 9520](https://www.rfc-editor.org/rfc/rfc9520).
