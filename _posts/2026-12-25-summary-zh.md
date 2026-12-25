---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
### 🤖 科技新闻

**【1】谷歌在 Debian anacron 软件包中发现 root 权限后门**

谷歌安全团队在审计 Debian 软件包时发现 anacron 存在后门，影响 2.3-46 至 2.3-53 版本，攻击者可借此以 root 权限运行 4 KB 的特定载荷。该后门自 2025 年 12 月起藏于错误修复代码中，具体载荷内容尚不明确但推测用于加载更多代码。谷歌已在本地验证了该后门并于 12 月 23 日向 Debian 进行了通报。[查看原文](https://www.openwall.com/lists/oss-security/2026/12/24/12)

**【2】ZeroTier 系统遭未授权访问，建议用户重建网络**

ZeroTier 于 2026 年 12 月 21 日发现系统遭到未授权访问，初步认定访问发生于 12 月 18 日至 22 日之间。此次事件涉及内部网络、数据库、有限的账单数据以及潜在的代码仓库影响。由于攻击者可能接触过托管控制器密钥，公司建议用户新建网络并迁移设备、重置多因素认证并留意账户异常。[查看原文](https://status.zerotier.com/posts/details/PEAUZTB)
{% endraw %}
