---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
### 🤖 科技新闻

**【1】OpenAI 在 GitHub 连续发布数学手稿，宣称攻克完整强 BSD 猜想**

OpenAI 于 2026 年 12 月 25 日在 GitHub 上传多篇数学手稿，宣称不仅证明了弱版 BSD 猜想，更进一步攻克了完整强 BSD 猜想，并将结论推广至高维阿贝尔簇。这些研究成果目前仍处于未核查状态，最终裁决权仍掌握在人类数学家手中。[查看原文](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&amp;mid=2652752812&amp;idx=1&amp;sn=e4b4baf8d4f0c992883bf64cbeb24fdd)

**【2】Asahi Linux 发布进度报告 7.4**

Asahi Linux 项目发布了进度报告 7.4，详细介绍了针对 Apple Silicon 硬件的复杂逆向工程工作。报告深入剖析了触控板 Taptic Engine 行为以及音频子系统机制等技术细节。[查看原文](https://asahilinux.org/2026/12/progress-report-7-4/)

**【3】SK 海力士提前量产 HBM4E 八层 32 GB 版本**

SK 海力士于 12 月 27 日宣布提前启动下一代 AI 内存 HBM4E 的量产，并率先投产八层 32 GB 版本。该产品由 8 颗 32 Gb DRAM 裸片垂直堆叠，采用第六代 10 纳米级工艺与 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效较上一代提升逾 20%。[查看原文](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry)

**【4】JSON Huang：用于在 GPU 上解析 JSON 的新算法与库**

作者 matthewmatthew 推出了名为 JSON Huang 的 GPU JSON 解析算法及相应的 pleasant 库，旨在实现超越 CPU 方案（如 simdjson）的吞吐量与能效。该算法利用并行前缀和与状态机进行计算，引发了社区关于基准测试、与现有 cuJSON 对比以及性能临界点的讨论。[查看原文](http://chunkofcoal.com/posts/gpu-json/)

**【5】SHA-512 新型碰撞攻击研究发布**

近期的一项学术研究详细介绍了针对简化版 38 步 SHA-512 的新型加速碰撞攻击。研究显示，38 步碰撞的计算复杂度已大幅降至 2^53.58，不过完整的 80 步 SHA-512 依然保持安全。[查看原文](https://eprint.iacr.org/2026/3595)

**【6】AI 债务保险成本飙升至历史新高**

与人工智能基础设施融资相关的债务保险成本已飙升至历史最高水平。这一现象表明，金融市场对人工智能投资带来的巨额资本支出和潜在财务风险的担忧与日俱增。[查看原文](https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de)

**【7】英伟达 AI 芯片占全球 EUV 产能份额从 2023 年的 1%跃升至 6-9%**

根据 Epoch AI 的数据分析，英伟达对其 AI 芯片的全球极紫外光刻（EUV）产能占用率已从 2023 年的 1%大幅增长至 6%到 9%之间。这一显著增长反映了当前人工智能热潮对半导体制造和供应链硬件构成的极高需求。[查看原文](https://epoch.ai/data-insights/nvidia-euv-capacity-share)

**【8】Tinyapps.org：维护适用于 Windows 与 Mac 的 1.44MB 以下轻量软件目录**

Tinyapps.org 长期维护着一份体积小于 1.44MB、可完整放入单张 3.5 英寸软盘的 Windows 与 Mac 软件目录。这一极具复古风格的轻量级软件合集引发了社区关于早期软盘存储限制和调制解调器下载历史的回忆。[查看原文](https://tinyapps.org/)

**【9】使用静态站点生成器发布 Git 仓库**

Simon Willison 介绍了 Alex Chan 的一项新成果，该成果利用 Git 的“哑协议”成功将公开项目从 GitHub 迁移至静态主机。通过这种方法，用户可以使用普通的静态文件 HTTP 服务来托管只读的 Git 仓库。[查看原文](https://simonwillison.net/2026/Dec/27/git-repos-static/)

**【10】AI 编程助手如何改变开发者的技术债务容忍度**

Simon Willison 发文探讨了 AI 编码助手如何降低重构的摩擦成本，从而显著减少开发者对技术债务的容忍度。以往用于权衡短期优势的技术债务，现在可以通过向 AI 发送重构、更新测试和文档等指令在几分钟内轻松解决。[查看原文](https://simonwillison.net/2026/Dec/27/hn-51072289/)

**【11】开源网页应用 Bookworm 可将 PDF 和 EPUB 转换为 3D 翻页图书**

Bookworm 是一款全新的开源浏览器应用，可将 PDF、EPUB、FB2、TXT 和 CBZ 文件转换为带有 3D 翻页动画的交互式虚拟图书。该应用支持离线存储、注释、书签、快捷键控制以及通过 Firestore 进行的可选加密多设备同步。用户可以通过 GitHub Pages 使用在线演示、自行托管该应用，或通过导出 JSON 文件在不同设备间手动迁移阅读进度。[查看原文](https://www.tomshardware.com/software/applications/open-source-web-app-turns-pdfs-and-epubs-into-3d-books-you-can-leaf-through-in-a-browser-bookworm-supports-annotations-bookmarks-and-encrypted-multi-device-sync)

**【12】“Roughly Here”网站通过网络延迟与光速估算用户位置**

由软件工程师谛·伯格霍夫（Gage Berghoff）创建的“Roughly Here”网站在无需 GPS 或 IP 地址的情况下，通过测量浏览器到全球 50 多个公共服务器的网络延迟来估算用户的近似位置。该项目利用了光在光纤线络中传播的物理特性，通过响应时间推算距离，并可用了于测试 VPN 是否正常工作。[查看原文](https://www.tomshardware.com/software/maps/roughly-here-website-estimates-your-location-using-network-latency-and-the-speed-of-light-in-fiber-optic-cables-latency-between-browser-and-public-servers-provides-an-approximate-area-helps-with-vpn-location-testing)

**【13】PS5 自制程序通过前置 USB-C 接口解锁 DisplayPort 输出**

开发者 coldreactor64 发布了一款 PS5 自制程序载荷，通过修改前置 USB-C 控制器的设备过滤规则，成功解锁了 DisplayPort 替代模式（DP Alt Mode）输出。该项目允许 PS5 主机连接除官方支持的 VR 头显之外的外部显示设备，利用 USB-PD 身份识别机制欺骗主机完成 DisplayPort 通信协商。[查看原文](https://www.tomshardware.com/video-games/playstation/ps5-homebrew-unlocks-displayport-output-on-the-front-usb-c-port-native-payload-lets-users-add-custom-adapters-beyond-vr-headsets)

---

### 💼 财经新闻

**【14】中国前 11 月工业企业利润增长 14.8%**

国家统计局 12 月 27 日公布的数据显示，2026 年前 11 个月中国规模以上工业企业利润同比增长 14.8%，利润总额达 7.45 万亿元人民币；其中电子设备制造商利润同比激增 103.1%。[查看原文](https://www.peopleapp.com/column/30053859878-500007847075)
{% endraw %}
