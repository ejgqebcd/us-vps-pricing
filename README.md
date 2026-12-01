# 美国vps 多少钱够用：$2/月 的机器能跑什么、“不限流量”到底限什么、标价之外还要补哪些钱？（附全套餐价格表）

Frantech（BuyVM）官网现在标的是 VPS **$2.00/月起**，入门 KVM 切片给 1GB 内存加 20GB SSD，**$3.50/月**，全系 1000Mbit 不限流量，每个服务还送 DirectAdmin 授权。个人站、小 API、监控节点、需要个美国 IP 的跳板，这类用途最便宜那档就能跑起来；真正会把预算推上去的是要装 Windows 的人，授权费经常比机器本身贵一倍。

下面把三件事讲清楚：这家现在有哪些套餐、标价之外还有哪些必付项、以及“不限流量”在不同商家嘴里分别指什么。

> **选购速览**
> - 轻量网站、API、监控：512MB 档 $3/月 或 1GB 档 $5/月 就够
> - 要跑数据库、Docker 多容器：注意 4GB 以内全是 1 核，吃 CPU 的活直接跳 8GB（$38/月，2 核）
> - 要 Windows 桌面 / RDP：机器能装，但 Windows Server 授权得另算，同类商家单卖 $19.99/月
>
> 👉 [查看 Frantech 当前全部套餐与价格](https://my.frantech.ca/aff.php?aff=7343)

## 价格表：$2 是起价，真能用的入门档是 $3.50

官网首页写的起价是 $2.00/月，展示的 KVM 切片是 1GB 内存 / 20GB SSD / $3.50 月付，含 1 个 IPv4 加一段 /48 IPv6，送 DirectAdmin 授权。购物车里按机房分组计价，能完整核到每一档价格的是 “Switzerland - AMD RYZEN KVM” 这一组，套餐名里的 CH 指瑞士机房，从 512MB 到 32GB 一共 11 档：

| 套餐 | vCPU · 内存 · 存储 | 端口 | 价格（USD/月） | 下单 |
| --- | --- | --- | --- | --- |
| CH RYZEN KVM 512MB | 1 核 · 512MB · 10GB NVMe | 1000Mbit | $3.00 | [选 512MB 档](https://my.frantech.ca/aff.php?aff=7343) |
| CH RYZEN KVM 1GB | 1 核 · 1GB · 20GB NVMe | 1000Mbit | $5.00 | [选 1GB 档](https://my.frantech.ca/aff.php?aff=7343) |
| CH RYZEN KVM 2GB | 1 核 · 2GB · 40GB NVMe | 1000Mbit | $10.00 | [选 2GB 档](https://my.frantech.ca/aff.php?aff=7343) |
| CH RYZEN KVM 4GB | 1 核 · 4GB · 80GB NVMe | 1000Mbit | $20.00 | [选 4GB 档](https://my.frantech.ca/aff.php?aff=7343) |
| CH RYZEN KVM 8GB | 2 核 · 8GB · 160GB NVMe | 1000Mbit | $38.00 | [选 8GB 档](https://my.frantech.ca/aff.php?aff=7343) |
| CH RYZEN KVM 12GB | 3 核 · 12GB · 240GB NVMe | 1000Mbit | $56.00 | [选 12GB 档](https://my.frantech.ca/aff.php?aff=7343) |
| CH RYZEN KVM 16GB | 4 核 · 16GB · 320GB NVMe | 1000Mbit | $75.00 | [选 16GB 档](https://my.frantech.ca/aff.php?aff=7343) |
| CH RYZEN KVM 20GB | 5 核 · 20GB · 400GB NVMe | 1000Mbit | $95.00 | [选 20GB 档](https://my.frantech.ca/aff.php?aff=7343) |
| CH RYZEN KVM 24GB | 6 核 · 24GB · 480GB NVMe | 1000Mbit | $115.00 | [选 24GB 档](https://my.frantech.ca/aff.php?aff=7343) |
| CH RYZEN KVM 28GB | 7 核 · 28GB · 560GB NVMe | 1000Mbit | $130.00 | [选 28GB 档](https://my.frantech.ca/aff.php?aff=7343) |
| CH RYZEN KVM 32GB | 8 核 · 32GB · 640GB NVMe | 1000Mbit | $145.00 | [选 32GB 档](https://my.frantech.ca/aff.php?aff=7343) |

每一档都是 DDR4 + NVMe、1000Mbit 不限流量、1 个 IPv4 加 /48 IPv6，可选 BGP Sessions（自己播 IP 用得上）。512MB 那档的配置清单里没写 DDoS 防护选项，其余档位都列了，需要防护的下单前确认一下。

美国机房的 KVM 切片走同一个购物车、单独分组，具体到某个美国城市的当前档位和价格，选完机房才看得到；官网首页给美国机房入门配置的口径是 1GB 内存 / 20GB SSD / $3.50 月付。全部标价都是美元、按月计费，页面上没有写年付折扣，也没有写续费价，结账页核对首期和续期金额这一步别省。

这组套餐有一处比价格更值得注意的地方：**1GB 到 4GB 四档全是 1 核**，从 8GB 才升到 2 核，之后每加 4GB 内存加 1 核。跑编译、视频转码、多用户并发这类吃 CPU 的活，4GB 档（$20/月）价格看着温和，实际会卡在单核上，该跳 8GB 就跳。

VPS 本体之外还有两类附加项：

| 附加项 | 价格 | 说明 |
| --- | --- | --- |
| DirectAdmin 授权 | 免费 | 每个服务都送，不用另买面板 |
| Block Storage 附加存储 | $1.25/月 / 256GB HDD | 独立于 VPS，可当备份盘、媒体库，或自建 S3 对象存储 |
| 额外 IPv4 | 官网未标价 | 每档已含 1 个 IPv4 + /48 IPv6，要更多需开工单问 |
| DDoS 过滤 IP | 长期用户测评里提到约 $3/月 | 基础防护与过滤 IP 是两回事 |

256GB 卖 $1.25/月这个价格，在备份和冷数据这一块比多数商家的块存储便宜得多，跑备份或者搭个私有图床的人可以顺手加一块。

## 标价之外还要补什么：三笔最容易被漏算的钱

最常见的是 Windows 授权、控制面板、额外 IP 与备份这三笔。它们通常不在套餐卡上，要滚到结账页或者附加项列表里才看得见。

**Windows 授权。** HostFinch 的 Windows VPS 页面是个典型样本：同一个页面一边写“每个套餐免费包含 Windows Server 安装”，一边把 Windows Server 2019 Standard 和 2016 Standard 列成 **$19.99/月** 的附加项，2022 Standard 要询价。$12.99/月 那档到底含不含授权，页面自己没说清。按最坏情况算，一台标价 $12.99 的 Windows VPS，真实月成本是 $32.98。看到“Windows VPS $X 起”的报价，第一个问题永远是这句：这个价含不含授权。

**控制面板。** IONOS 的 Plesk Obsidian 是 **$6/月**；HostFinch 的 Plesk Web Pro 按 1 / 10 / 30 个域名分别是 **$14 / $18 / $31** 每月。Frantech 送 DirectAdmin，这一项等于每月省下 $6 到 $31，跑多个站点的人一年下来是几百美元。

**IP 和备份。** IONOS 与 HostFinch 的额外 IPv4 都是 **$5/月一个**；IONOS 的 Acronis 云备份按 **$0.065/GB/月** 计费，100GB 数据就是每月 $6.5。Frantech 每档自带 1 个 IPv4 加 /48 IPv6，多站点和多出口够用，备份则可以用那块 $1.25 的 Block Storage 自己做。

比价时按“含授权、含面板、含备份的月成本”算一遍，很多看起来便宜的方案会掉出第一梯队。

👉 [查看带免费 DirectAdmin 授权的 Frantech 套餐](https://my.frantech.ca/aff.php?aff=7343)

## “不限流量”到底限什么

不限的通常是 GB 数，限的是端口速率，个别商家还会按机房另设月配额。

Frantech 每一档写的都是 1000Mbit Unmetered BW，也就是按端口速率跑、不按 GB 计费。OVHcloud 写 unlimited，最大带宽 3 Gbps unmetered，脚注却把亚太机房排除在外：亚太区的 VPS-1、VPS-2 各 1TB 月流量，VPS-3、VPS-4 各 3TB，VPS-5、VPS-6 各 4TB，超出后限速 10 Mbps。vShield 是 1 Gbps unmetered，HostFinch 也是 unmetered，端口 300 Mbps 到 1 Gbps 按套餐分档。

同一句“不限流量”，背后可能是 300Mbps 的端口，也可能是 3Gbps 的端口，还可能带着一条你没看见的机房脚注。买之前问三句：端口速率多少、有没有月流量上限或公平使用条款、超了是限速还是停机。1Gbps 端口满速跑一天就是 10TB 量级，端口速率才是真正的天花板。

## 机房怎么选：先看用户在哪儿

vShield 纽约机房给出的数字可以直接当参照：美东访问 **2–15ms**，到巴黎或伦敦约 **70ms**，从美西访问 **60–70ms**。跨一个美国大陆大概就是 60ms 这个量级，所以“美国机房”不是一个选项，是一堆选项。

Amaze Servers 把城市分工讲得比较清楚：迈阿密对佛罗里达、拉美和加勒比，芝加哥覆盖中西部，达拉斯覆盖中南部，西雅图覆盖太平洋西北，此外还有纽约、洛杉矶、亚特兰大。

按用户分布套：

- 美东和欧洲各一半，选纽约
- 用户集中在美西，选洛杉矶或西雅图
- 拉美、加勒比市场，选迈阿密
- 只服务美国本土、分布说不清，选芝加哥或达拉斯取中间
- 主要用户在中国、只是要一个美国 IP，机房位置对体验影响不大，挑便宜的和库存足的

Frantech 的机房分布，公开测评里的长期用户提到他在用拉斯维加斯和卢森堡节点，购物车里另有瑞士组。美国方向上以拉斯维加斯为主，服务美西和全美都合理，对欧洲和中国方向的线路则要看具体路由，别默认。

## 谁不适合买这类便宜 VPS

三类人不合适。

需要有人替你管服务器的人。Frantech 卖的是非托管服务，系统、安全、备份都得自己来。要托管、要电话支持、要“出问题有人兜底”的，加预算去买托管型方案更省心。

要跑 Windows 生产环境的人。授权成本先摆在那里，便宜 VPS 的核数和内存又通常撑不住多用户 RDP，$12.99 档给的是 1 核 2GB，开两三个会话就紧了。

大流量媒体分发。端口速率和机房配额就是瓶颈，这种活更适合独立服务器，或者对象存储加 CDN 的组合。

关于这家的口碑，公开渠道是两极的。Trustpilot 上 Frantech Solutions 的页面里，有人抱怨工单几天没人回、快照功能报故障后工单被直接关掉、PayPal 自动扣款失败导致账号被停，还有一条被误判的滥用举报直接停服；同一位用了八年以上的老用户在 WebHostingTalk 的长评里写，他开低优先级工单通常 15–30 分钟就有回复，一次约 50Gbit 的攻击被清洗掉了，商家还允许他跑 Tor 出口和中继、给他解封了 25 端口、支持 IP SWIP。两类反馈同时存在，指向的结论很一致：价格确实低，机器能用，但别把“随时有人管”当成默认配置。

## 常见问题

**能装 Windows 吗？**
Frantech 的 KVM 切片页面写的是 “Intended to run Windows Server, Linux, and other operating systems”，技术上可以装。它卖的是机器，Windows Server 授权要你自己解决。

**能加 IP 吗？**
每档含 1 个 IPv4 和一段 /48 IPv6。额外 IPv4 的价格官网没公开标，下单前开工单问；同类商家的参照价是 $5/月一个。

**流量超了会怎样？**
Frantech 写的是 1000Mbit Unmetered，按端口速率跑、不按 GB 计费。下单前确认有没有公平使用条款。

**要不要另外买控制面板？**
不用，DirectAdmin 授权是每个服务都送的。只有需要 Plesk 或 cPanel 才要额外付，Plesk 在 IONOS 是 $6/月，在 HostFinch 按域名数 $14 到 $31/月。

**有退款期或试用吗？**
套餐页上没有公开的退款期限说明，下单前开工单确认，别默认有。

**Block Storage 是干什么的？**
256GB HDD、$1.25/月的附加存储，独立于 VPS 本身，适合当备份盘、媒体库，或者自建对象存储。

## 按场景定档

只跑一个轻量网站、API 或监控 → 512MB 档 $3/月 够用，想留余量就 1GB 档 $5/月。

要装数据库、Docker、几个容器 → 2GB 档 $10/月 或 4GB 档 $20/月，但记住还是 1 核，CPU 吃紧的活别停在这儿。

多用户并发、编译、转码 → 8GB 档 $38/月 起步，2 核。

只是要个美国 IP 做登录和跳板 → 最便宜那档，多花的钱买不到你需要的东西。

要 Windows 桌面 → 先把授权费加进预算再比价。

下单前确认两件事：购物车里选的机房和套餐对得上（套餐名带 CH 的是瑞士机房，不是美国）；退款与升级政策，页面没写就开工单问清楚。

👉 [去 Frantech 购物车选机型和机房](https://my.frantech.ca/aff.php?aff=7343)
