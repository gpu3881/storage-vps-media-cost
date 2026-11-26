# 存储vps 怎么选：HDD、SSD、NVMe 哪种划算？"不限"流量怎么限、超了会断机吗？升级要重装吗（附 SixtyNet 存储套餐与每 TB 成本对比）

存储 VPS 的报价，差得最多的往往不是 CPU 和内存，而是盘用什么介质、流量按什么口径算。同样是"存几个 TB"，英国机房的 quicksrv 用纯 NVMe，500GB 起价 €9.99/月；Contabo 用高容量 SSD 压低单价，24 个月订阅摊到 €4.40/月起，但它的盘不是 NVMe，IOPS 差一个档次。

如果你要的不只是容量，还有中国方向的好线路、10Gbps 上行和 DDoS 防护，SixtyNet 的洛杉矶 LAX 系列更对口：NVMe 存储、10Gbps 带宽，另有 AS9929 中国优化版本。下面把选购存储 VPS 最容易踩空的几件事拆开讲：三种介质怎么取舍，"不限流量"的三种真实含义，年付和月付差多少，哪些操作会逼你重装。最后按三类人给出选法。

## 先对号入座：三类需求，三个方向

> 预算优先、做冷备或归档、线路无所谓：Contabo 的 Storage VPS 按每 TB 单价挑，记住 Storage 30 才是每 TB 最便宜的一档。
> 要 NVMe 速度、中国优化线路、10Gbps 和 DDoS，用来跑 Nextcloud、媒体站或国内业务的存储节点：SixtyNet 的 LAX 或 LAX-Storage 系列，年付更省。
> 只想要个带 root 的小文件服务器、预算极紧：quicksrv 的 Store-500（€9.99、500GB NVMe、英国 10Gbps）这类入门档够用。

👉 [查看 SixtyNet 存储 VPS 套餐与当前年付价](https://sixtynet.net/aff.php?aff=39)

## SixtyNet 存储与 NVMe 套餐全表

SixtyNet 在售的 VPS 主要分几条线：洛杉矶 LAX 系列（NVMe、10Gbps、带 DDoS），LAX-Storage 存储系列（RAID10 大盘），住宅 IP 系列（美国住宅 IP，80/443 端口不开放），以及 AS9929 中国优化版本。和"存储"直接相关的是前两条。

| 套餐 | vCPU 与内存 | 存储 | 流量与带宽 | 价格（计费周期） | 购买 |
| --- | --- | --- | --- | --- | --- |
| LAX-STARTER | 2 核 / 2GB | 40GB NVMe | 5TB / 10Gbps | $200/年（原价 $240） | [开通](https://sixtynet.net/aff.php?aff=39) |
| LAX-MICRO | 4 核 / 4GB | 80GB NVMe | 10TB / 10Gbps | $400/年（原价 $480） | [开通](https://sixtynet.net/aff.php?aff=39) |
| LAX-MEDIUM | 8 核 / 8GB | 160GB NVMe | 20TB / 10Gbps | $800/年（原价 $960） | [开通](https://sixtynet.net/aff.php?aff=39) |
| LAX-LARGE | 8 核 / 16GB | 320GB NVMe | 40TB / 10Gbps | $1,600/年（原价 $1,920） | [开通](https://sixtynet.net/aff.php?aff=39) |
| LAX-Storage-500G | 4 核 / 4GB | 500GB RAID10（300GB + 200GB 赠送） | 10TB / 10Gbps | 月付 $40 起 | [开通](https://sixtynet.net/aff.php?aff=39) |
| LAX-Storage-1TB | 8 核 / 8GB | 1TB RAID10（700GB + 300GB 赠送） | 15TB / 10Gbps | 月付 $80 起 | [开通](https://sixtynet.net/aff.php?aff=39) |
| Residential-STARTER | 2 核 / 2GB | 40GB NVMe | 5TB / 10Gbps | $260/年（原价 $300） | [开通](https://sixtynet.net/aff.php?aff=39) |

表里的年付价是官网展示的年缴折扣价，括号里是原价。LAX-Storage 以月付标价，年付另享折扣，两类计费周期不同，下单时以结算页显示的金额为准。此外还有 AS9929 中国优化版（2 核、4 核两档）、住宅 IP 的 4/8/16 核高档位，以及主打移动网络的 Mobile 系列，配置思路相近，价格随线路和 IP 类型变动，可在同一页面查看。

住宅 IP 系列虽然便宜，但 80/443 端口不开放，也不能拿来做常规建站，买它之前先想清楚用途。

## 三种介质：HDD+缓存、SSD、NVMe 各管一段

介质决定的不只是速度，还有你能拿它干什么。

**HDD + SSD 缓存**，Nortonhost 走这条路线。容量 0.7–3TB，月流量 10–35TB，底层是机械盘，上面加一层 SSD 缓存加速频繁读取。适合冷归档、媒体库、备份落地这类"写得少、放得久"的场景。小文件随机读写慢，跑数据库会难受。

**高容量 SSD**，Contabo 的 Storage VPS 属于这类。比 HDD 快、比 NVMe 便宜，官网明确说它是"为容量优化，而非峰值 I/O"。Nextcloud、文件同步、日志留存、数据库转储用它合适；高并发数据库、容器镜像仓库这类吃 IOPS 的活，它会拖后腿。

**纯 NVMe**，quicksrv 和 SixtyNet 的 LAX 系列都在这里。PCIe 4.0 的顺序读能到 7GB/s 量级，随机 IOPS 上百万（quicksrv 官方口径），适合数据库、搜索索引、CI 制品库、高并发文件服务。代价是每 TB 更贵。

记成一句话：放得久、读得少选 HDD 缓存，要均衡选 SSD，要快选 NVMe。

👉 [查看 SixtyNet LAX 系列的 NVMe 配置与年付价](https://sixtynet.net/aff.php?aff=39)

## "不限流量"其实有三种写法

同一句"不限流量"，在不同商家那里是三种规则，看走眼就亏。

Contabo 的写法是入站不限、不计费，出站"适用公平使用政策"，对"异常高或干扰性"的使用保留限速权。它不给你硬额度，但也不承诺你能随便跑满。

quicksrv 反过来，给明确额度（10/20/40TB，顶配 4TB 档标 unmetered），超出后把端口限速到 100Mbps，服务器不停机。它计的是出站，入站不算。

OBHost 宣称 1Gbps 不节流，也没有按请求或 API 调用的额外费用。

SixtyNet 走的是明确额度制，5TB 到 40TB 按档位递增，带宽 10Gbps，规则相对直白。

先想清楚你的出站流量会不会长期贴着上限。会，就选 quicksrv 这种"超了降速不断机"的；不会，Contabo 的 fair use 也能用；完全不想被限速，再去看 OBHost 这类宣称不节流的。

## 每 TB 到底多少钱：把年付价和月付价摊开

把价格摊到每 TB，差异立刻出来。

Contabo 用 24 个月订阅的有效月价（含税）算：

- Storage 10：€4.40 / 0.3TB ≈ €14.7/TB
- Storage 30：€11.20 / 1TB ≈ €11.2/TB
- Storage 50：€29.60 / 1.4TB ≈ €21.1/TB

最便宜的是中档的 Storage 30，不是容量最大的 Storage 50。50 档多出来的钱主要买了 14 核 50GB 内存，每 TB 反而更贵。只想要盘，Storage 30 是甜点。

quicksrv 几乎平摊在 €20/TB：Store-500 是 €9.99/0.5TB，Store-4T 是 €79.99/4TB，算下来都在这个数附近。

SixtyNet 的 LAX-Storage 是 $40/0.5TB、$80/1TB，折下来约 $80/TB，是前面两家的四倍左右。贵在 10Gbps 上行、DDoS 防护、洛杉矶到国内的线路，以及附带的 4–8 核 CPU 和 4–8GB 内存。按纯存储单价挑，它不是最便宜的；按"存储节点还要跑得动、国内连得顺"挑，这笔钱花得值。

👉 [查看 SixtyNet LAX-Storage 500GB 与 1TB 的当前价格](https://sixtynet.net/aff.php?aff=39)

## 下单前要知道的隐藏限制

Contabo 升级到别的存储套餐要重装服务器，换存储类型同样要重装并全量备份。买之前把容量一次选够，省得后面迁移。

Contabo 的盘是 SSD 不是 NVMe，官网自己也把高 I/O 场景推给 NVMe 的 Cloud VPS。Windows Server 要另付月费；非 EU 区域可能加收月费。它还是非托管，只负责网络、硬件和一键附加组件的初始安装，系统和应用排障归你。

计费上，Contabo 最短合同 1 个月，后续合同期与首期相同；后付取消要提前 4 周，预付无此要求。

SixtyNet 这边，住宅 IP 系列不开放 80/443，不能建站；存储系列的容量在下单时就定好，别指望像云盘那样随手扩。

quicksrv 超流量降速到 100Mbps，不停机，但要接受速度下降。

## 竞品放在一起看

| 品牌 | 存储介质 | 流量规则 | 起价与计费 |
| --- | --- | --- | --- |
| SixtyNet | NVMe；存储系列 RAID10 | 明确额度 5–40TB/月，10Gbps | LAX $200/年起；Storage 月付 $40 起 |
| Contabo | 高容量 SSD（非 NVMe） | 入站不限，出站 fair use，可限速 | €4.40/月起（24 个月订阅，含税） |
| quicksrv | 纯 NVMe PCIe 4.0 | 额度制，超量降速 100Mbps 不断机 | €9.99/月起（500GB） |
| Nortonhost | HDD + SSD 缓存 | 10–35TB/月 | 对比页未标价 |
| OBHost | 页面宣称大容量 HDD，又列出 NVMe 标签 | 宣称 1Gbps 不节流 | 起价 $6.00 与 $8.99 并存，以下单页为准 |

Nortonhost 走 HDD + SSD 缓存，容量 0.7–3TB，月流量 10–35TB，价格需单独向其确认。OBHost 是德国法兰克福单机房、Tier-4、14 天退款，只支持 Linux。两家在介质描述上都有些前后不一，买之前把配置和介质问清楚。

## 按场景给最终选法

只做冷备、归档、媒体库，最在乎每 TB 成本，线路无所谓：Contabo Storage VPS 选 Storage 30（1TB），每 TB 最便宜；要更大再加档，但记住升级要重装。

要跑 Nextcloud、媒体站、数据库，需要 NVMe 和高并发，还要国内访问顺、带 DDoS：SixtyNet 的 LAX 系列（40–320GB NVMe）或 LAX-Storage（500GB/1TB RAID10），年付比月付省。每 TB 单价高，但你买的是带宽和线路。

预算极紧、只要个带 root 的小文件服务器：quicksrv Store-500 或各家入门档，先用起来，不够再升。

下单前再确认两件事。一是计费周期和续费口径，Contabo 的 €4.40 是 24 个月订阅的有效月价，标价是 €5.50，低价绑定长期；SixtyNet 年付和月付差不少，看清再选。二是升级和迁移要不要重装，Contabo 换存储套餐必须重装，SixtyNet 的存储系列配置买之前就定好。

👉 [按上面的规则挑好档位，去 SixtyNet 看 LAX 与 LAX-Storage 的当前年付价](https://sixtynet.net/aff.php?aff=39)
