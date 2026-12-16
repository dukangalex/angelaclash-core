# 规则匹配 Rust 模块 — 桌面 A/B 报告（2026-12-16）

## 判定：收益实锤，建议扩大（下一模块 DNS），真机门待用户授权

| 指标 | Go mihomo v1.19.35（中位数） | Rust 模块（中位数） | 变化 | 阈值 | 结果 |
|---|---|---|---|---|---|
| 正确性（差分） | 金标准 | 22346 查询 0 不一致 | 100% | 100% | ✓ |
| 规则结构常驻内存增量 | 46.5 MB | 10.1 MB | -78% | -30% | ✓ 实锤 |
| p50 匹配延迟 | 1.22 ms | 0.95 µs | -99.9% | -20% | ✓ 实锤 |
| p99 匹配延迟 | 3.0 ms | 5.4 µs | -99.8% | — | ✓ |
| 吞吐 | ~820 qps | ~427k qps | ~520x | +25% | ✓ 实锤 |
| CPU/查询 | 1.18 ms | 1.7 µs | -99.9% | -20% | ✓ 实锤 |
| 加载时间 | 0.3–1.9 s（噪声大） | 0.08–0.13 s | 更快 | — | ✓ |

原始数据：go-bench.txt（Go 3 轮×3 次）、ab-alternating.txt（Rust/Go 交替各 3 次）。
方法与口径见 method.md。机器为共享 CPU 云电脑，墙钟/qps 有节流噪声，
CPU 时间与 p50 跨轮稳定，判定以这两项+内存为准。

## 必须说清的归因
差距主要来自**算法**而非语言：mihomo 是线性扫描（38k 规则逐条 Match，
每条域名规则还对 host 做 ToLower），Rust 模块按类型建索引
（后缀哈希、Aho-Corasick 关键词、CIDR 区间二分、geosite 排序 arena 二分），
取最小命中下标保持首命中语义。同样的索引写在 Go 里也能拿回大部分延迟收益；
内存 -78% 里有紧凑 arena/无 GC 保留的语言因素。结论不变——
「增量换模块」这条路拿到了收益，但收益来源是重设计数据结构，
后续模块（DNS）评估时不能按语言红利外推。

语料规模说明：38k 规则是大订阅量级；规则少时绝对差距同比缩小，
但内存与 p99 的相对优势在 geosite cn（11 万条）这类大数据集上依然成立。

## 正确性覆盖
- correctness 集：34 规则全类型（含嵌套 NOT、src/no-resolve 参数、lan、
  v4-in-v6、尾点、大小写、CIDR 边界）× 2346 查询，0 不一致。
- bench 集：38407 规则 × 20000 查询，0 不一致。sink 校验值两边一致。
- 语料生成器曾有 bug（params 被 target 替换截坏、部分规则不可达），
  已修复并重新生成金标准后全量重跑。

## 已知差异/未实现（生产化前要补）
- DOMAIN-REGEX：mihomo 用 regexp2（支持环视/反向引用），Rust regex 不支持，
  此类 pattern 加载报错。需 fancy-regex 或正则子集约束+回退。
- 未实现类型（加载报错）：DOMAIN-WILDCARD、PROCESS-*-WILDCARD、RULE-SET、
  SUB-RULE、IP-ASN、IP-SUFFIX、IN-*、REMATCH-NAME、DSCP、UID。
- GEOSITE Domain/Full 中 */+ 通配 label 按字面（Go trie 按通配）；
  Unicode 小写/EqualFold 为近似（ASCII 精确）。
- @attr 按 mihomo 源码 AND 语义实现；GEOIP lan 按 Go netip 实测语义
  （IsPrivate 不含 100.64.0.0/10）。

## 下一步建议
1. FFI 旁路嵌入概念车（开关可回滚），补齐未实现类型与正则回退。
2. 真机测量（内存/CPU/耗电）等用户授权后做，桌面数字不证明手机收益。
3. 下一模块 DNS：有状态+时序，收益归因与金标准设计需单独论证，不外推本轮数字。
