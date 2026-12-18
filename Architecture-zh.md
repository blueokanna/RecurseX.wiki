# 架构

> **0.2.7** 在请求入队前检查客户端访问权限。应答数据、委派路由、验证证据和失败记录分别存储，独立过期。


RecurseX 是流水线，不是一坨。每层只干一件事，通过窄接口往下传，所以算法核心是 `no_std`，
联网部分隔离在 `std` feature 后面。

| # | 架构层 | 主要文件 / 模块 | 核心职责 |
|---:|---|---|---|
| **1** | **客户端层** | `server.rs` | UDP/TCP 监听<br>按查询构造应答 |
| **2** | **查询处理** | `query.rs`<br>`policy.rs` | Normalize（规范化）<br>请求去重（Dedup）<br>请求合并（Coalesce）<br>0x20 编码<br>速率限制（Rate Limit） |
| **3** | **多层缓存** | `cache/`<br>`hazard.rs`<br>`risk.rs`<br>`voi.rs`<br>`provenance.rs`<br>`stability.rs`<br>`cache/score.rs`<br>`cache/persist.rs` | Hot / Warm / Cold + NXDOMAIN<br>ECS 分区<br>变化率后验（`HazardModel`）<br>风险预算与后果分级<br>信息价值调度<br>答案依赖 DAG<br>分数准入（Score Admission）<br>过期缓存服务（Serve-stale）<br>预取（Prefetch）<br>L3 持久化 |
| **4** | **解析引擎** | `resolver.rs`<br>`engine.rs`<br>`budget.rs`<br>`dnssec/` | Root → TLD → 权威服务器<br>CNAME / DNAME<br>委派（Referrals）<br>每次解析的工作信封（NXNS 门）<br>DNSSEC 校验 |
| **5** | **上游传输** | `transport.rs`<br>`transports/`<br>`forward.rs` | `DnsTransport` trait<br>UDP / TCP / DoT / DoH / DoH3 / DoQ / MASQUE<br>`ForwarderSet` |
| **6** | **安全 / 策略** | `policy.rs`<br>`query.rs`<br>`dnssec/` | 限速（Rate Limit）<br>过滤（Filtering）<br>防欺骗校验（Anti-spoofing）<br>DNSSEC 判定（Verdict） |

## 一次递归查询的数据流

1. **客户端层**收到线格式报文（UDP 数据报或 TCP 流），由 `message.rs` / `rdata.rs` /
   `name.rs` 的编解码器解析。
2. **查询处理**按客户端限速，以规范化名称、类型、类别、ECS 分区和 DNSSEC 标志构造 `QueryKey`。
   域名策略、hosts 和 Fake-IP 先于应答缓存生效。
3. **缓存**在未启用验证且 DO 为 0 时，可直接返回同分区精确匹配的新鲜记录，无需占用查询合并槽。
   其他同键请求共享一次解析。负责解析的线程再次检查缓存，遍历别名和更宽的 ECS 范围。
   等待者保留各自的截止时间。过期服务默认关闭，开启后每个请求单独接受风险检查。
4. **解析引擎**沿树走。从根提示开始，一级级跟委派，全程受一个**每次解析的工作信封**约束（一份
   宣称的服务器数超过我们愿意查询的上限的转介，会在发出**第一个地址查询之前**就被拒），做
   QNAME 最小化（RFC 9156）、追 CNAME/DNAME、过滤 bailiwick 外数据，（开了 `dnssec` 时）
   校验应答链。
5. **上游传输**按所选协议发线格式查询。UDP 截断回退 TCP；加密传输按 feature 隔离。
6. **安全/策略**穿插其中：入口限速、引擎层应答匹配（ID + 问题回显）、缓存时 bailiwick
   规则、最后 DNSSEC 判定。

缓存和估计器使用 `Clock`（`time.rs`）。网络截止时间、失败抑制期和委派寿命使用单调时钟 `Instant`。

## no_std 边界在哪

`--no-default-features` 只构建线格式编解码、缓存、危险模型、风险预算、答案依赖图、工作信封、
估计器、别名图、上游模型、策略和规划器（仅 `alloc`）。socket、线程、解析器、服务器、JSON 配置、
加密传输都是 `std` 门控。no_std 核心让预测机制可以移植到只要「模型」不要「网络」的嵌入式目标。

## 错误模型

一个 `Error` 类型（`error.rs`），带 `kind`——wire、protocol、internal、transport、io、
config。解析器在客户端边界把失败映射成 DNS 应答（SERVFAIL），内部错误不泄露线格式细节。
