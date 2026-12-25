---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
### 🤖 科技新闻

**【1】Anacron 软件上游版本被曝存在后门**

安全公告显示，Anacron 定时任务实用程序的上游版本自 2025 年 12 月起被植入后门。受影响的版本包括 2.3-46 到 2.3-53，Ubuntu 26.10 和 Kali Linux 等发行版的软件包受到了波及。 Debian 稳定版用户由于版本较旧而未受此问题影响。[查看原文](https://www.openwall.com/lists/oss-security/2026/12/24/12)

**【2】研究人员展示源于 TLS 漏洞的 Apple AirDrop 完整零点击攻击链**

安全研究人员演示了一条针对苹果 AirDrop 协议的完整零点击漏洞利用链，该漏洞源于 TLS 实现中的缺陷。此次研究展示了利用网络与协议层面的漏洞实现对 iOS 设备进行零点击攻击的技术细节。[查看原文](https://calif.io/research/airdrop)

**【3】Jeff Geerling 演示在搭载 AMD RDNA3 GPU 的 ARM 系统上运行 macOS 与自定义 Metal 驱动**

技术人员 Jeff Geerling 成功在非苹果的 ARM 硬件上运行 macOS，并为其配备了带有 AMD RDNA3 GPU 的系统及定制的 Metal 图形驱动程序。这一突破性进展克服了苹果放弃英特尔支持后的硬件限制，引发了开源与逆向工程社区的广泛关注。[查看原文](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/)

**【4】SpaceX 获准发射多达 100 万颗轨道数据中心卫星**

SpaceX 已获得美国联邦通信委员会（FCC）的批准，计划在其 Starmind 项目中向太阳同步低地球轨道发射多达 100 万颗数据中心卫星。此举旨在满足不断增长的算力需求，但也引发了关于太空基础设施和天文学影响的关键问题。[查看原文](https://www.theverge.com/science/1058124/spacex-orbital-data-centers-starmind-astronomy-night-sky)

**【5】实验性演示电子与光子纠缠有望突破电子显微镜限制**

研究人员在《自然·物理》杂志上发表了一项实验成果，成功演示了电子与光子之间的纠缠。这项突破可能通过结合电子与光子成像技术，克服透射电子显微镜中因减少电子数量以保护脆弱样品而产生的散粒噪声限制。[查看原文](https://hackaday.com/2026/12/25/experimental-demonstration-of-electron-photon-entanglement/)

**【6】Roc 编程语言采用 sans-I/O 架构分离业务逻辑与副作用**

Roc 编程语言采用了 sans-I/O 架构模式，用于实现纯业务逻辑与外部副作用的解耦。社区讨论指出，该语言受到了 Elm 的启发，目前已成功驱动了 Bliss Writer 应用 90% 的逻辑。[查看原文](https://arjunbajaj.com/roc-is-sans-io/)

**【7】六所高校研究团队揭露 PyTorch 长期 KL 散度 Bug 并开源修复方案**

来自耶鲁大学、牛津大学、剑桥大学、复旦大学、维克森林大学和香港城市大学（东莞校区）的研究团队发现，PyTorch 中的 KL 散度计算在分布接近时存在严重的数值、梯度及梯度符号错误。团队通过对 850 万组输入进行系统测量，修复了 PyTorch 相关接口的全部实现，开源了修复后的代码，并向官方提交了 issue。[查看原文](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973285&amp;idx=3&amp;sn=91498290e5223ceee0130e0f6478dcb2)

**【8】腾讯混元发布开源模型 Hy4.1 Flash，支持百万上下文**

腾讯混元团队发布了开源的 Hy4.1 Flash 及其 INT4 量化版，总参数量达到 220B 并采用约 12B 的激活参数。该模型支持文本与图像输入、文本输出，并具备高达 1M 令牌的上下文窗口能力。[查看原文](https://aihot.news/daily/2026-12-25)

**【9】荷兰法院下令 Meta 停止在当地销售智能眼镜**

荷兰法院已下令 Meta 停止在荷兰境内销售其智能眼镜，并停止处理荷兰居民的录像或将其用于训练 AI 模型。法院裁定该产品违反了欧洲的 GDPR 隐私条例。Meta 必须在 1 月 18 日之前遵守该裁决，否则将面临每天 10 万欧元、最高达 1000 万欧元的罚款。[查看原文](https://www.theverge.com/tech/1062676/meta-glasses-ban-sales-court-netherlands)

**【10】五角大楼禁止美军采购斑头雁、创客空间和智造等品牌的 3D 打印机**

五角大楼根据 2026 财年国防授权法案第 849 条颁布了新禁令，禁止美国军事机构采购来自中国、俄罗斯、伊朗和朝鲜的 3D 打印机。这项无到期日且没有通用豁免权的禁令，直接将斑头雁（Bambu Lab）、创客空间（Creality）和智造（Elegoo）等受欢迎的中国品牌排除在军事采购之外。此前有报道称洛斯阿拉莫斯国家实验室曾使用中国制造的斑头雁 3D 打印机，引发了对供应链和国家安全的担忧。[查看原文](https://www.tomshardware.com/3d-printing/pentagon-bans-us-military-from-buying-bambu-lab-creality-and-elegoo-3d-printers-bars-military-purchases-of-popular-chinese-brands-with-no-expiration-date-no-general-waiver)

**【11】三星与 SK 海力士在 IEDM 上展示突破 DRAM 扩展极限的两条新路线**

在 IEDM 会议上，三星与 SK 海力士分别展示了克服当前 DRAM 缩减限制的技术路径。三星提出了将存储单元堆叠 16 层的方案，利用平坦的晶体管及键合控制电路来应对漏电和布线挑战。SK 海力士则完全去除了电容器，通过不到 10 纳米宽的直立柱状晶体管直接存储电荷，在 85 摄氏度测试下创下了保持数据 170 秒的记录。[查看原文](https://www.tomshardware.com/pc-components/dram/samsung-and-sk-hynix-show-two-routes-beyond-todays-dram-limitations-at-iedm-2026-16-stacked-cells-from-one-a-capacitor-less-cell-from-the-other)

**【12】AI 助力发现编译器优化，AMD 老旧处理器性能暴增最高达 6.5 倍**

开源开发者 Laurent Wandrebeck 在 AI 助力的帮助下，为 GCC 编译器提交了针对 AMD 十多年前 Bulldozer 架构系列 CPU（包括 Piledriver 和 Excavator 等）的四项新补丁。这些待合并的补丁修复了多项被忽视或有害的优化问题，使特定基准测试中的性能提升最高达到了 6.5 倍。相关修复预计有望在 2027 年春季发布的 GCC 17.1 中实装。[查看原文](https://www.tomshardware.com/pc-components/cpus/amds-decade-old-piledriver-and-excavator-cpus-get-up-to-6-5x-performance-boosts-after-ai-uncovers-code-compiler-optimizations-pending-ai-assisted-gcc-patches-fix-four-missed-optimizations)

**【13】高盛预测 AI 热潮将推高 2027 年电脑和智能手机价格**

高盛首席美国经济学家 David Mericle 预测，AI 数据中心建设带来的内存芯片需求激增将持续推高硬件成本。预计到 2027 年底，电脑价格将上涨约 10%，智能手机价格将上涨约 5%，同时 AI 相关成本将使美国 PCE 通胀率增加约 0.15 个百分点。[查看原文](https://www.businessinsider.com/goldman-sachs-ai-inflation-computers-smartphones-prices-2026-12)

---

### 💼 财经新闻

**【14】风险投资人里克·海茨曼：武器化人工智能使网络安全成为 2027 年首选投资**

早期科技投资人里克·海茨曼表示，由于人工智能技术降低了网络攻击的成本并加剧了安全威胁，网络安全将是他展望 2027 年的首要投资领域。[查看原文](https://www.cnbc.com/2026/12/24/ai-thats-weaponized-makes-cybersecurity-2027s-top-play-heitzmann-.html)
{% endraw %}
