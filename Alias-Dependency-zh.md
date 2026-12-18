# 别名依赖

> **0.2.7** 分别缓存别名与目标。链终点的 NXDOMAIN 只适用于目标。依赖风险采用条件联合下界。


只有当 `www` 的 CNAME 和目标地址数据**同时**新鲜时，解析器才能用缓存回答
`www.example.com A`。这是两条缓存条目之间的依赖关系，而缓存本身表达不了它：
`BTreeMap<key, data>` 里没有"某条目的可用性取决于另一条目是否新鲜"这种概念。

`src/alias.rs` 只记录这一个关系，别的不记。

## 关系本身

```
(www.example.com, CNAME) ──alias──▶ (cdn.example.net, A)
```

解析器从全局缓存分区的上游应答和缓存查询记录 CNAME 依赖。调度器根据当前 CNAME 的 RDATA 校验目标后，
再用这条关系估计刷新收益。

两个方向都存：

- `dependents(key)`：`key` 让哪些别名条目保持可服务；
- `depends_on(key)` / `closure(key, max)`：某个别名需要哪些数据保持新鲜。

## 刷新调度

维护循环通过反向边查找共享目标的查询。只要 CNAME 仍可用，刷新目标即可恢复相应应答。若 CNAME 与目标都阻塞应答，
`pairs` 调度器会计算组合刷新的收益。请求路径在返回过期应答后仍通过 `Resolver::refresh_with_dependents` 提交恢复任务。

## 有界性

`max_edges` 是硬上限；到上限后新边直接不记（等剪枝腾出空间），这样 `link` 始终是
`O(log n)`，不会把一次淘汰扫描塞进解析路径。维护线程每轮都会 `prune(now, max_age)`，
并把边数采样进统计的 `alias_edges`。

同预算对照实验和独立审计见 [刷新验收记录](../docs/refresh-validation.md)。
