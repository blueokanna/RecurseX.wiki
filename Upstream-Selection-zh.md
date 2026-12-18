# 上游选择成本模型

> **0.2.7** 的委派走查、NS 地址发现、重试和回退共用截止时间。冷启动与委派复用的报文计数见[验收记录](../docs/upstream-validation.md)。


按裸 RTT 挑权威服务器是错的。一台 92% 时间都很快的服务器，把重传和 SERVFAIL 罚分算进去后，
**期望上**可能比一台稍慢但从不失败的服务器更贵。

## 每权威路径模型

每个 `(权威, 端点)` 对都带一个小统计模型：

- EWMA RTT 与 RTT 方差；
- 丢包计数与 SERVFAIL 计数；
- 跟踪路径数有上限（`bounded_paths`）。

## 期望解析成本

选路按

```
cost = rtt_ewma + conn_setup + loss_penalty + failure_penalty
loss_penalty    = RTO · p_loss / (1 − p_loss)
failure_penalty = RTO · p_servfail · 1.5
```

`p_loss` / `p_servfail` 是平滑过的失败概率，`RTO` 是重传预算。未知路径给一个中性先验
（100ms 一跳加传输建立），并**略微优先**，好让它们被探测——否则一台新的、可能更好的服务器
永远学不到。

## 反馈

每次交换都回填 `record_success` / `record_timeout` / `record_servfail`。开始失败的服务器积累
罚分，恢复的按 EWMA 衰减回去。解析器只在交换预算内查询达标的服务器，`max_servers_tried` 和
`max_total_attempts` 兜底，病理区烧不穿整个请求超时。

## 传输建立

`Proto::setup_rtts()` 估计冷启动成本。UDP 为零，TCP、DoQ 和 DoH3 为一个 RTT，DoT 和 DoH 为两个 RTT，
MASQUE 计入 HTTP/1.1 升级后为三个 RTT。实际连接复用情况可通过 `Resolver::tls_pool_report` 查看。
迭代查询遇到 UDP 超时或截断时，可在剩余预算允许的情况下重试 TCP。

## 交换级失败策略

权威服务器按排序依次尝试。双栈可用时，第二个名额留给另一地址族。每台候选服务器取得一次机会后才开始下一轮。对相同问题和端点，UDP 尝试最多三次，回根和 EDNS 重试都计入。外部 NS 按需解析地址，为终点问题预留交换次数。

`ForwarderSet::exchange_with` 遇到 REFUSED、SERVFAIL、别名循环或不支持的扩展 RCODE 时可尝试下一候选。NXDOMAIN 和带有效 DNAME 溢出证明的 YXDOMAIN 可以结束本次交换。有备用时，回环转发端点超时或发生 I/O 故障后冷却五秒，网络变化清除冷却。所有候选都在冷却时，仍会探测最后一个。

`engine.failureCacheSecs` 控制首次失败的抑制时间。相同问题与不可达委派使用独立内存索引。只有完整委派的所有地址均未应答，才会限制同区其他名称重复访问父区。区顶点的 DS 仍可向父区查询。本地有效数据优先。详见 [RFC 9520](https://www.rfc-editor.org/rfc/rfc9520)。
