# Deployment and failure boundaries

**RecurseX 0.2.7**

## Listener and lifecycle

`Server::new` accepts loopback clients only, even when bound to `0.0.0.0` or `::`.
LAN service must configure `ServerConfig::allowed_clients` with explicit `IpCidr`
networks. IPv4-mapped IPv6 peers are normalized at this access check. UDP rejects
unapproved clients before queuing; TCP rejects them before allocating a handler.
This ACL is programmatic; `Config` JSON does not currently expose `allowed_clients`.

Bind UDP and TCP to the same port. In particular, when requesting port zero, use the
address returned by `bind_udp` for `bind_tcp`. If either bind fails, shut down and
join the partially started server. Client-side encrypted listeners are not provided.

Run `spawn_maintenance()` explicitly for prefetch, sweeps and scheduled persistence.
For shutdown, signal the server and resolver, then join the server and maintenance
handles. Socket and queue loops poll shutdown at 100 ms intervals; a resolution
already in progress can take its remaining upstream deadline. Shutdown is not an
instantaneous cancellation of blocking dependency I/O.

## Resource limits

Defaults: 2 UDP receivers, 8 UDP handlers, 1024 queued datagrams, 1024 concurrent TCP
connections and a 30-second TCP idle timeout. The configured UDP receive-buffer size
is honored and clamped to 512..65535 bytes. Mobile embedders should set smaller queue
and thread limits. A TCP limit of zero explicitly disables that cap; do not use it
on an untrusted network. In-message reads have a deadline, so a slow byte stream
cannot keep a connection alive indefinitely by continually resetting an idle timer.

Per-source token buckets are best effort: forged source addresses can evade them.
EDNS negotiation limits response size, not the response/request amplification ratio.
Keep recursive service behind source validation, firewall policy and appropriate
network rate limits. Allowing `0.0.0.0/0` or `::/0` explicitly opens recursion to the
world; the in-process limits do not make this safe against volumetric attacks.

## Upstream behavior

Pure recursion needs reachable authoritative UDP/TCP port 53. If a network drops,
redirects or restricts it, transport recovery cannot make that path universally work.
Configure acceptable forwarding alternatives deliberately; a privacy-constrained
route never silently escapes to an unconfigured public resolver.

For a private root, set `engine.rootServers` to literal addresses or socket
addresses. `engine.authPort` controls subsequent authority queries. An empty
root list selects built-in hints. Invalid entries and port zero fail validation.
The resolver tries distinct authorities before repeating one, reserving time
and exchanges for alternatives. UDP timeout or truncation can lead to TCP
under the original deadline. Truncated TCP responses are discarded.

`Resolver::stats_snapshot()` exposes `delegation_hits` and `delegation_restarts`.
Compare the counters while querying **different names in the same zone**. A
second lookup of the same name may hit the answer cache and never exercise the
route. A high restart rate warrants checking the parent NS set, child glue,
authoritative replies and reachability from the current network. DNSSEC, DO,
ECS, DS and DNSKEY lookups bypass delegation reuse.

`engine.ednsUdpSize` defaults to 1,232 bytes. `engine.qnameMinimizationFallback`
defaults to false because a full-name retry can disclose more labels and ECS.
Use `minimization_fallbacks`, `edns_fallbacks`, `ns_address_recoveries` and
`failure_cache_hits` to distinguish those paths. `engine.failureCacheSecs`
sets the first hold interval from 1 to 300 seconds. The default is one second.
In TLS pool reports, `handshake_retries` counts fresh compatibility handshakes
and `reconnects` counts replacement connections after reuse fails.

For TLS, load a PEM bundle with `forwarderCaFile` or supply roots through
`EngineConfig::forwarder_roots` or `set_forwarder_roots(roots, true)`. DoT,
DoH, DoH3 and DoQ accept a TLS name independent of the connection IP. Both
HTTP transports use that name as the authority, reject redirects and account
for HTTP `Age`. DoQ and DoH3 share an experimental QUIC client without full
congestion control, key updates or migration. HTTP/3 uses static QPACK.

DoT, DoH and MASQUE allow four connections per transport identity. Each
connection handles one request at a time. Pool waits consume the query
deadline. A failed reuse can incur one additional exchange for an unsigned
query. Track changes in `Resolver::tls_pool_report(proto)` alongside upstream
errors. A busy pool can time out before dialing. Loopback forwarders with
alternatives have a five-second cooldown after an I/O failure or timeout.
A network generation change clears the cooldown and invalidates old sessions.

### MASQUE proxy requirements

`masque://192.0.2.10/192.0.2.53:53#proxy.example` pins the TLS proxy at
`192.0.2.10:443` and requests a UDP socket to `192.0.2.53:53`. Use a proxy
that accepts HTTP/1.1 Upgrade with `connect-udp`, the standard RFC 9298 URI
template and RFC 9297 capsules. A proxy requiring HTTP/3 or WARP credentials
cannot use this profile. A valid 101 establishes the tunnel. Only a matching
DNS reply confirms target reachability.

Allow both distinct IPs in `dns.max-upstream-exposures`. Configure only
MASQUE entries in the group and in any fallback for a MASQUE default route.
The proxy can read queries and sends plaintext UDP. Strict privacy rejects
this transport. A truncated reply cannot trigger a direct connection.

Security randomness uses OS-seeded ChaCha20 and rekeys after 1 MiB of output.
SplitMix64 is for non-security sampling and deterministic tests. Upstream source,
transaction ID and question identity checks remain necessary alongside randomness.
See [DNSSEC](DNSSEC.md) for why local signature success cannot assert AD.

## Observations and diagnosis

Collection is off until `observation::configure(capacity)`; capacity is capped at 512.
Snapshots report completed resolver calls, not packet counts. Nested calls can appear
separately; each event retains at most eight 256-byte answer summaries. Contention
drops observations rather than blocking resolution. `configure(0)` disables and
clears the ring. History is not persisted and clearing it does not clear the cache.

Test UDP and TCP separately, then a cold recursive answer, a cache hit, an authoritative
negative and a configured fallback. Distinguish DNS response codes, transport errors,
certificate failures and work-budget exhaustion. A bound listener proves only that
the socket opened, not that authoritative resolution is reachable.
