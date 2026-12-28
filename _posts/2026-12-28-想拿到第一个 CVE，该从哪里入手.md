---
layout: post
title: "想拿到第一个 CVE，该从哪里入手"
date: "2026-12-28"
author: "r3kind1e"
header-img: "img/post-bg-Penetration Testing Student.png"
catalog:    true
tags: 
    - Research
---

# 想拿到第一个 CVE，该从哪里入手？

2026 年 12 月 28 日 · [English](./2026-12-28-chasing-your-first-cve-blog-en.md)

我通过了 eJPT，刚开始学 eCPPT，想试试漏洞研究，却拿不准自己还需要补多少 Web 开发知识。

在 INE 的 Discord 社区活动 *Chasing Your First CVE* 上，我把这个问题抛给了 INE 首席安全研究员 Ashish Bhangale。他建议我从开源 Web 应用里挑几个已经公开、相对简单的 CVE，先弄懂这些漏洞是怎么回事。第一天不必急着找新漏洞。

## 先读懂一个功能的代码

复现漏洞时，我想弄清楚数据在应用里究竟是怎么流动的。运行现成的漏洞利用程序能看到结果，但要解释这个结果，还得知道程序是怎么处理输入的。

Ashish 建议把亲手复现时观察到的现象和源代码对照起来看。读安全公告、看补丁，再回到相关代码，弄清楚**输入从哪里进入应用，经过了哪些处理，又是在哪一步出了问题**。

那要读懂多少代码才够？在他看来，能读懂用 PHP 等语言写的代码，理清一个功能的执行逻辑，就可以起步。比如，可以只看应用如何处理一次登录、一次文件上传，或者一份 PDF 文件。熟悉整个应用当然有帮助，但入门前不必先学会独立开发一套 Web 应用。

他也提醒我，找到第一个 CVE 可能要花不少时间。随手挑个软件跑一遍工具，能学到的很有限。先明确自己想弄懂什么，带着问题反复练习读代码，才会逐渐形成自己的研究方法。

## 从 NVD 的参考链接读下去

讨论 [CVE-2026-61500][nvd] 时，我在 NVD 的摘要里没看到多少细节，倒是找到了一篇 [SonicWall 的技术分析][sonicwall]。Ashish 提醒我留意 NVD 条目下的 **References**，也可以直接用 CVE 编号搜索相关技术文章。

这篇文章能帮读者理解问题是如何导致远程代码执行（RCE）的。谈到这个具体案例时，Ashish 把问题追溯到了 `Math.random()` 的使用。理解这段逻辑为什么会出问题，以后读到其他代码时，也就更容易认出相似的模式。

至于入门要不要先读论文，Ashish 认为从安全公告开始就可以。我追问怎样挑选值得复现的论文时，他聊起了自己常读的 HackerOne 公开报告。他喜欢从报告里了解研究者分析问题的思路，也分享了 [HexBrain][hexbrain]。

## AI 眼中的“绕过”，可能是产品允许的访问

大学时，我接到过一个远超当时能力范围的项目。因为缺少相关的基础知识，我很依赖 AI 写代码，却没能完全理解它在做什么，最后失去了对项目的掌控。我不想在漏洞研究中重蹈覆辙。怎么知道自己提高的是研究能力，还是使用 AI 的能力？

Ashish 举了一个访问控制列表（ACL）的例子。AI 可能把某条访问路径判定为绕过了权限检查，实际上产品在设计时就允许这样的访问。**判断这是不是误报，关键在于弄清楚该功能原本允许什么。**

读到一段看起来有问题的代码时，他建议先请 AI 解释这段代码在做什么。等自己理解了这段逻辑，再判断问题可能出在哪里。

## 计划拟好后，Ashish 会另开一段对话

Ashish 自己经常用 AI。他通常先想清楚自己想研究什么，再把具体情况和目标详细告诉 AI，让它帮忙收集信息。面对 AI 给出的多个方向，他会自己决定哪些值得继续，并据此拟出计划。

接下来，他会**新开一段对话，先讲自己的方案，再听 AI 的反馈**。按他的经验，讨论到第三轮左右，往往就能得到不错的结果。他说，这只是他个人的习惯。

在他看来，AI 可以加快研究进度。但要在 AI 判断出错时纠正它，研究者自己得先弄懂整个过程。

[nvd]: https://nvd.nist.gov/vuln/detail/cve-2026-61500
[sonicwall]: https://www.sonicwall.com/blog/rejetto-http-file-server-hfs-unauthenticated-session-forgery-to-remote-code-execution
[hexbrain]: https://hexbrainai.com/

## 参考链接

[nvd](https://nvd.nist.gov/vuln/detail/cve-2026-61500)

[sonicwall](https://www.sonicwall.com/blog/rejetto-http-file-server-hfs-unauthenticated-session-forgery-to-remote-code-execution)

[hexbrain](https://hexbrainai.com/)
