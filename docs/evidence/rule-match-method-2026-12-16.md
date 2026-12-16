# 规则匹配 Rust 增量模块 — 方法与环境（2026-12-16）

## 基线对象
- mihomo v1.19.35（MetaCubeX/mihomo 最新正式 tag，2026-12-16 查证），浅克隆于 ../mihomo-src。
- Go harness（../go-harness/main.go）直接 import mihomo 的 rules.ParseRule + C.Rule.Match，
  即内核真实规则引擎，非二进制黑盒。geodata 模式开（SetGeodataMode(true)），
  默认 loader=memconservative、geosite matcher=succinct（mihomo 默认值，未改）。
- 数据：MetaCubeX/meta-rules-dat latest 的 geosite.dat / geoip.dat / geoip.metadb，
  哈希见 data-hashes.txt。GEOSITE,cn=110177 条，GEOIP,CN=5431 条，GEOIP,US=250137 条。

## 语料（../corpus/gen_corpus.py，固定种子 20261216，可复跑）
- correctness：33 条规则覆盖 DOMAIN/DOMAIN-SUFFIX/DOMAIN-KEYWORD/DOMAIN-REGEX/
  IP-CIDR/IP-CIDR6（含 src、no-resolve 参数）/GEOIP（含 lan）/GEOSITE/
  PROCESS-NAME/DST-PORT/SRC-PORT（单值/区间/斜杠列表）/AND/OR/NOT/嵌套逻辑/MATCH；
  2341 条查询（系统边界：大小写、尾点、子域冒充、CIDR 边界、v4-in-v6、空 host；
  + 2000 条随机）。规则 target=T<下标>，金标准=命中规则下标。
- bench：38407 条规则（30000 DOMAIN-SUFFIX、2000 DOMAIN、300 KEYWORD、100 REGEX、
  GEOSITE cn + category-ads-all、GEOIP CN、5000 IP-CIDR、1000 IP-CIDR6、早期
  PROCESS/PORT/KEYWORD、MATCH），20000 条查询（早命中/深命中/geosite/geoip/
  全未命中/v6 混合）。金标准同样由 Go 引擎生成，Rust 在 bench 集上也做差分校验。

## 测量口径（Go/Rust 同构）
- RSS：进程内 /proc/self/status VmRSS，加载语料+规则前测一次（语料 JSON 已驻留，
  两边相同），规则+geodata 加载后 GC 后再测，差值=规则结构常驻增量。
  注意：Go 侧含 Go runtime 堆保留，Rust 侧含分配器保留——这是模块常驻成本的真实口径。
- 延迟：每查询单独计时（Go time.Now / Rust Instant），p50/p99；吞吐=总查询/墙钟；
  CPU=/proc/self/stat utime+stime。单线程。warmup 一轮后多轮取中位数。
- 机器：云电脑 Linux x86_64，4 核（共享），8GB。桌面数字不证明手机耗电。

## 已知口径限制
- 无 DNS 解析：IP 类规则直接用查询给定的 dstIP（no-resolve 语义）；真实内核里
  ResolveIP 触发解析的时序不在本模块范围。
- DOMAIN-REGEX 在 mihomo 用 regexp2（.NET 风味），Rust regex crate 为 RE2 风味；
  语料正则取通用子集。生产化需评估 fancy-regex 或正则子集约束。
- PROCESS 类只测 PROCESS-NAME；进程查找本身（FindProcess）不在模块内。
