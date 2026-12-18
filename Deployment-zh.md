# 部署与失败边界

**RecurseX 0.2.7**

## 监听与生命周期

`Server::new` 默认只允许回环客户端，即使绑定 `0.0.0.0` 或 `::` 也一样。
局域网服务需在 `ServerConfig::allowed_clients` 明确配置 `IpCidr` 网段。
访问检查会规范化 IPv4 映射的 IPv6 地址；UDP 在入队前拒绝未授权客户端，TCP 在分配处理线程前拒绝。
这是程序接口，当前 `Config` JSON 尚无 `allowed_clients` 字段。

UDP 与 TCP 必须绑定同一端口。使用端口零时，把 `bind_udp` 返回的地址传给 `bind_tcp`。
任一绑定失败都应停止并等待已经启动的服务器线程。当前不提供面向客户端的加密 DNS 监听器。

预取、清扫和周期持久化需要显式启动 `spawn_maintenance()`。
退出时先通知 server 和 resolver，再等待 server 与 maintenance 的句柄结束。
套接字和队列以 100 毫秒间隔检查停止标记；正在进行的解析可能用完剩余上游预算。
停止不等于能够立即抢占依赖内部的阻塞 I/O。

## 资源上限

默认 2 个 UDP 接收线程、8 个 UDP 处理线程、1024 个排队数据报、1024 个并发 TCP 连接，
TCP 空闲超时 30 秒。UDP 接收缓冲配置实际生效，并限制在 512..65535 字节。
移动端应设置更小的队列与线程上限。TCP 上限为零表示显式不限量，不适合不可信网络。
报文读取有总截止时间，持续滴入字节不能无限延长连接寿命。

按源 IP 限速只能尽力而为，伪造源地址能绕开单桶限制。
EDNS 协商限制响应大小，并不限制响应与请求的放大比。
递归服务仍需防火墙、源地址校验和网络侧限速。允许 `0.0.0.0/0` 或 `::/0` 会显式开放公共递归，
进程内资源上限不能代替对流量型攻击的防护。

## 上游行为

纯递归要求网络能够访问权威服务器的 UDP/TCP 53 端口。网络丢弃、重定向或限制这些流量时，
传输恢复算法不能保证这条路径永远成功。备用转发器必须由配置明确选择；
受隐私策略约束的路由不会悄悄访问未配置的公共 DNS。

部署私有根时，`engine.rootServers` 接受 IP 或带端口的地址，后续权威查询使用 `engine.authPort`。
根列表为空时使用内置根提示。地址无效或端口为零会导致配置加载失败。解析器先轮询不同权威服务器，
为备用服务器保留时间和交换次数。UDP 超时或截断时可在原截止时间内改用 TCP，TCP 截断应答会被丢弃。

验证委派复用时，请连续查询**同一区内的不同名称**，观察 `Resolver::stats_snapshot()` 中的
`delegation_hits` 和 `delegation_restarts`。重复查询同一名称可能直接命中应答缓存。
如果回根比例持续升高，依次检查父区 NS、子区 glue、权威应答标志和当前出口的可达性。
启用 DNSSEC 验证、携带 DO 或 ECS、查询 DS 或 DNSKEY 时会跳过委派复用。

`engine.ednsUdpSize` 默认 1,232 字节。完整名称重试会增加名称和 ECS 披露，所以 `engine.qnameMinimizationFallback` 默认关闭。
结合 `minimization_fallbacks`、`edns_fallbacks`、`ns_address_recoveries` 和 `failure_cache_hits` 可区分回退、地址恢复与失败抑制。`engine.failureCacheSecs` 初值为 1 秒，允许 1–300 秒。
TLS 连接池中的 `handshake_retries` 统计兼容握手重试，`reconnects` 统计复用失败后的重连。

JSON 配置通过 `forwarderCaFile` 加载 PEM 信任根，库调用者可使用 `EngineConfig::forwarder_roots`
或 `set_forwarder_roots(roots, true)`。DoT、DoH、DoH3 和 DoQ 支持分离连接 IP 与 TLS 名称。
DoH 和 DoH3 使用证书名称作为 HTTP authority，拒绝重定向，并扣除 HTTP `Age`。
DoQ 与 DoH3 共用实验性的 QUIC 实现，尚缺完整拥塞控制、密钥更新和连接迁移。HTTP/3 使用静态 QPACK。

DoT、DoH、MASQUE 每个传输身份最多并发四条连接，每条连接同时只处理一个请求。
连接池等待计入总时限。复用断连时，普通未签名查询最多再消耗一次交换额度。排障时可结合上游错误和
`Resolver::tls_pool_report(proto)` 的增量区分等待超时、建连失败和复用断连。
有备用上游时，回环转发器发生 I/O 错误或超时会避让五秒。出口网络代次改变后，避让状态和旧连接失效。

### MASQUE 代理要求

`masque://192.0.2.10/192.0.2.53:53#proxy.example` 固定连接 `192.0.2.10:443`，验证 `proxy.example`，
请求代理打开通往 `192.0.2.53:53` 的 UDP 套接字。代理须支持 HTTP/1.1 `connect-udp` 升级、RFC 9298
标准路径模板和 RFC 9297 Capsule。仅支持 HTTP/3 或要求 WARP 认证的服务无法使用该配置。
收到合法的 101 应答只表示隧道已建立，目标可达性需通过匹配的 DNS 应答确认。

代理和目标 IP 不同时，`dns.max-upstream-exposures` 至少设为 2。隧道组只允许 MASQUE，默认组使用隧道时，
备用组也必须使用隧道。代理可读取查询并通过明文 UDP 转发，严格隐私模式会拒绝该传输。截断应答不会触发直连。

安全随机数使用 OS 播种的 ChaCha20，每产生 1 MiB 输出重新播种。
SplitMix64 用于非安全采样与确定性测试。随机数不能代替上游来源、事务 ID 和问题一致性检查。
局部验签不能置 AD，见 [DNSSEC](DNSSEC-zh.md)。

## 观测与排查

`observation::configure(capacity)` 开启记录，默认关闭，最大容量 512。
快照统计完成的解析器调用，不是包数；嵌套调用可能分别记录。
每条记录最多保留八条、每条 256 字节的答案摘要。争用时丢弃并统计观测，不阻塞解析。
`configure(0)` 关闭并清空历史；记录不落盘，清除历史不清 DNS 缓存。

分别验证 UDP、TCP、冷递归、缓存命中、权威否定回答和已配置的备用路径。
应区分响应码、传输错误、证书失败和工作预算耗尽。成功绑定端口只说明监听器已启动，不说明权威解析可达。
