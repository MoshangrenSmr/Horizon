---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 30 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [nv-uefi-unlocker 声称可在驱动加载前解锁 NVIDIA GPU 功能](#item-tech-news-1) ⭐️ 7.0/10
2. [unkernel 将 Linux 内核编译为 WebAssembly](#item-tech-news-2) ⭐️ 7.0/10

**AI 创作者雷达**
1. [Grok 5 开启测试，River-1-Base 发布开放权重](#item-ai-creator-1) ⭐️ 7.0/10
2. [《空间智能手册》开放免费阅读](#item-ai-creator-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [nv-uefi-unlocker 声称可在驱动加载前解锁 NVIDIA GPU 功能](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

登上 GitHub 日榜的 Rust 项目 nv-uefi-unlocker 声称，可在操作系统加载显卡驱动前，通过 UEFI 启用 NVIDIA GPU 的 Resizable BAR 等功能，面向 Windows、Linux 和黑苹果等可通过 UEFI 启动的系统。项目方称已在 RTX 20、30、40 和 GTX 16 系列的大多数显卡上验证，但现有资料没有提供独立验证或性能实测数据。上榜时，该仓库累计获得 8,149 颗星，当日新增 1,774 颗。

github · physicsdolphin · 1月1日 08:00

**「官方兼容性要求」** Resizable BAR 是一项 PCIe 功能，可让 CPU 一次访问更大的显存地址范围。按 NVIDIA 公布的 RTX 30 系列桌面显卡官方支持条件，启用该功能需要兼容的 CPU 和主板，以及支持 Resizable BAR 的主板 BIOS。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nvidia.com/en-us/geforce/news/geforce-rtx-30-series-resizable-bar-support/">GeForce RTX 30 Series Performance Accelerates With Resizable ...</a></li>

</ul>
</details>

**标签**: `#UEFI`, `#NVIDIA GPUs`, `#GPU firmware`, `#Resizable BAR`, `#Rust`

---

<a id="item-tech-news-2"></a>
### [unkernel 将 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 的 unkernel 将 Linux 内核编译为 WebAssembly，让开发者可以在浏览器中运行 Linux；配套的 unkernel-rs 则提供 Rust 和 Python 接口，通过 Wasmtime 运行 Linux 7.x 微型虚拟机。Simon Willison 用 Python 接口执行了 \`uname -a\`，输出显示内核版本为 \`7.3.4+\`，架构为 \`aarch64\`。这次演示验证了基本命令可以运行，但文章没有提供性能基准，也没有验证服务端沙箱的隔离强度。

rss · Simon Willison · 12月31日 23:47

**「与整机模拟的区别」** v86 通过模拟整台计算机来运行 Linux，而 unkernel 不走整机模拟这条路径，系统调用由编译为 WebAssembly 的 Linux 内核直接处理。

**标签**: `#Linux kernel`, `#WebAssembly`, `#Wasmtime`, `#sandboxing`

---

## AI 创作者雷达

<a id="item-ai-creator-1"></a>
### [Grok 5 开启测试，River-1-Base 发布开放权重](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 7.0/10

据 Simon Willison 报道，SpaceX Super Intelligence 于 2026 年 12 月 31 日公布面向编程、工程和知识工作的 Grok 5，作者已在 Grok Build 获得测试权限，但文章未说明更广泛的开放范围。第三方评测机构 Artificial Analysis 给 Grok 5 的智能指数打了 60 分，与 Gemini 4 Neon 持平，较 Grok 4.7 高 25 分。厂商称，Grok 5 有 1.8 万亿参数，使用 100 万亿个词元和 22 万块英伟达 GPU 训练了 11 天。同日，River 发布开放权重模型 River-1-Base，总参数 2.66 万亿、激活参数 528 亿，上下文长度为 100 万词元；其许可证要求下游模型的名称明确包含“River”。

rss · Simon Willison · 12月31日 23:33

**「为何值得关注」** Grok 5 的第三方指数较上一代高出 25 分，但这与厂商自报的 SpaceX 和 Tesla 工程基准是两类证据；现有材料还不能说明日常编程或工程任务能获得多大改善。

**「内容切入点」** 可做角度：以 Grok 5 比 Grok 4.7 高出的 25 分为切入点，讲清第三方综合指数和厂商内部工程基准各能说明什么，以及判断日常使用体验还缺哪些实测。

**标签**: `#Grok 5`, `#Artificial Analysis`, `#模型基准解读`, `#训练规模`

---

<a id="item-ai-creator-2"></a>
### [《空间智能手册》开放免费阅读](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&amp;mid=2652753691&amp;idx=3&amp;sn=fef8c374a8f3e52d57c18eae876d516d) ⭐️ 7.0/10

据新智元报道，英文版《空间智能手册》于 2026 年 12 月 18 日上线 arXiv（2612.31362），共 662 页，由来自 19 家机构的 38 位作者合写，可免费阅读。全书分为五部分、17 章，涵盖空间表示、感知、推理与生成，以及机器人、自动驾驶和增强现实等应用。配套网站支持在线阅读，并可检索参考文献、数据集和工具；页数、作者及机构数量仍需以原始资料核对。

rss · 新智元 · 1月1日 00:04

**「为何值得关注」** 空间智能的相关研究分散在机器人、三维视觉和多模态模型等领域，这次发布的手册把它们放在同一框架下，便于读者对照各类方法能解决什么问题。手册梳理的是已有方法和未解难题，并不意味着这些难题已有突破。

**「选题切入」** 可做角度：用“沙发能不能搬进门”区分三项能力：空间感知识别沙发和门，三维重建估计它们的形状和尺寸，空间推理判断能否转动通过；再解释为什么两张缺少共同尺度的照片不足以得出确定答案。

**标签**: `#空间智能`, `#研究手册`, `#三维视觉`, `#空间推理`, `#具身智能`

---
{% endraw %}
