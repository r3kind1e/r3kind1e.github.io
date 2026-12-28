---
layout: post
title: "Chasing Your First CVE — Where Should You Start"
date: "2026-12-28"
author: "r3kind1e"
header-img: "img/post-bg-Penetration Testing Student.png"
catalog:    true
tags: 
    - Research
---


# Chasing Your First CVE — Where Should You Start?

28 December 2026

I’d passed the eJPT and had just started studying for the eCPPT. I wanted to get into vulnerability research, but I wasn’t sure how much web development I needed to learn first.

At *Chasing Your First CVE*, a Q&A on INE’s Discord server, I put that question to Ashish Bhangale, Lead Security Researcher at INE. He suggested picking a few simple vulnerabilities already disclosed in open-source web applications. On day one, he’d focus on understanding a known bug. Finding a new one could wait.

## Start with the code behind one feature

When reproducing a vulnerability, I wanted to understand how data moved through the application. Running an existing exploit could show me the outcome. To explain it, I needed to understand how the program handled the input.

Ashish suggested connecting what I observed during reproduction to the source code. Reading the advisory and the patch alongside the relevant code would help me follow **where the input enters the application, what happens to it and where things go wrong**.

How much of the code would I need to understand? In Ashish’s view, being able to follow the logic of one feature in PHP or another web programming language is enough to begin. That feature might be how the application handles a login, a file upload or a PDF. Knowing the whole application helps, but you don’t need to build one from scratch before you start.

Finding a first CVE can still take time. Ashish sees little value in picking software at random and running tools on it. He said researchers gradually develop their own methods by starting with a clear question and getting better at following the code.

## Following the references in an NVD entry

When we discussed [CVE-2026-61500][nvd], I’d found few details in the NVD summary but had come across [SonicWall’s analysis][sonicwall]. Ashish pointed me to the **References** section of the entry. He also suggested searching for the CVE ID to find technical write-ups.

The article explained how the issue led to remote code execution (RCE). In this particular case, Ashish traced the problem back to the use of `Math.random()`. Understanding why that logic failed would make it easier to recognize the same pattern in other code.

I’d also asked how he chooses research papers worth reproducing. Ashish said an advisory could be enough to get started. When he wants to understand how another researcher thought through a problem, he often reads publicly disclosed reports on HackerOne. He also shared [HexBrain][hexbrain].

## When AI mistakes intended access for a bypass

At university, I was assigned a project well beyond my skill level. I lacked much of the background knowledge and leaned heavily on AI to write code I didn’t fully understand. Eventually, I lost control of the project. I wanted to avoid repeating that experience in security research. How could I tell if I was getting better at research or just getting better at using AI?

Ashish gave an example involving an access control list (ACL). A model might flag a particular access path as a bypass even though the product was designed to allow that access. **To spot the false positive, you need to know what the feature was meant to allow.**

When a piece of code looks suspicious, Ashish suggested asking AI to explain what it does. Once you understand the logic, you can form your own judgment about what might be wrong.

## A fresh conversation once the plan is ready

Ashish uses AI regularly. He usually thinks through what he wants to explore, then gives the model detailed context about the situation and his goals. He uses AI to gather information, chooses which of the suggested directions to pursue and draws up his own plan.

Then he **opens a fresh conversation, presents his plan and asks for feedback**. He often gets a useful result by the third round of discussion. He described this as his personal routine.

As Ashish put it, AI can speed up the work. Understanding the process yourself is what lets you catch and correct the model’s mistakes.

[nvd]: https://nvd.nist.gov/vuln/detail/cve-2026-61500
[sonicwall]: https://www.sonicwall.com/blog/rejetto-http-file-server-hfs-unauthenticated-session-forgery-to-remote-code-execution
[hexbrain]: https://hexbrainai.com/

## References
[nvd](https://nvd.nist.gov/vuln/detail/cve-2026-61500)

[sonicwall](https://www.sonicwall.com/blog/rejetto-http-file-server-hfs-unauthenticated-session-forgery-to-remote-code-execution)

[hexbrain](https://hexbrainai.com/)