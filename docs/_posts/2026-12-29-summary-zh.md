---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 32 条内容中筛选出 5 条重要资讯。

---

**财经新闻**
1. [澳大利亚与欧盟自贸协定预计 2027 年敲定](#item-finance-news-1) ⭐️ 7.0/10
2. [日本拟提高 2027 财年防卫预算](#item-finance-news-2) ⭐️ 7.0/10

**AI 创作者雷达**
1. [Sand.ai 开放 MAGI-2 基础权重和推理代码](#item-ai-creator-1) ⭐️ 8.0/10
2. [MimicNow 开源，MacBook 可训练人形机器人运控策略](#item-ai-creator-2) ⭐️ 7.0/10
3. [AIHOT：人工智能法草案提请初次审议](#item-ai-creator-3) ⭐️ 7.0/10

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [澳大利亚与欧盟自贸协定预计 2027 年敲定](https://thediplomat.com/2026/12/australia-to-settle-free-trade-deal-with-eu-in-2027/) ⭐️ 7.0/10

据《外交学者》报道，澳大利亚与欧盟预计将在 2027 年敲定自由贸易协定。报道称，协定预计每年为澳大利亚经济带来约 100 亿的增益，但原文只用「$」标示金额，未注明具体币种，也未说明估算依据。

rss · The Diplomat · 12月28日 15:31

**「背景」** 双方历时约八年，于 2026 年 3 月结束谈判；欧盟委员会已向欧盟理事会提交签署和正式缔结协定的提案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://policy.trade.ec.europa.eu/eu-trade-relationships-country-and-region/negotiations-and-agreements_en">EU Trade agreements</a></li>
<li><a href="https://eurocentrumconsultants.com/eu-australia-free-trade-agreement-what-it-means-for-your-business/">EU – Australia Free Trade Agreement : What It Means for Your...</a></li>

</ul>
</details>

**标签**: `#Australia–EU trade`, `#Free trade agreements`, `#Trade policy`, `#Australian economy`

---

<a id="item-finance-news-2"></a>
### [日本拟提高 2027 财年防卫预算](https://thediplomat.com/2026/12/japans-record-fy2027-defense-budget-prioritizes-new-ways-of-warfare/) ⭐️ 7.0/10

据《外交学者》报道，日本拟在 2027 财年大幅增加防卫开支，并将四项重点能力和四项基础建设任务列为五年防卫扩充计划的核心。

rss · The Diplomat · 12月28日 13:34

**「背景」** 据《海军新闻》报道，这份预算草案总额将首次超过 10 万亿日元，比 2026 财年的初始预算高 48.2%。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.navalnews.com/naval-news/2026/12/japan-fy2027-draft-defense-budget-vls-submarine/">Japan Defense Budget: FY2027 Draft &amp; VLS Submarine Plans</a></li>

</ul>
</details>

**标签**: `#Japan`, `#FY2027 budget`, `#defense spending`, `#fiscal policy`

---

## AI 创作者雷达

<a id="item-ai-creator-1"></a>
### [Sand.ai 开放 MAGI-2 基础权重和推理代码](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973949&amp;idx=1&amp;sn=ce6a6cc814c2c989744e39899d6bcab0) ⭐️ 8.0/10

据量子位报道，Sand.ai 于 2026 年 12 月 29 日开放了视频生成模型 MAGI-2 正式版的基础权重和推理代码，报道附有 GitHub 和 Hugging Face 链接，但未说明许可证条款。正式版有 4820 亿参数，较 8 月开放的 1140 亿参数预览版扩大逾四倍，支持文生视频、首帧图生视频和多模态参考生成，可直接输出有声视频。据 Sand.ai 给出的参考配置，生成 540P、25 帧/秒的有声视频使用 8 张各配约 288 GB 显存的 GPU，单卡推理峰值显存占用为 210 GB，普通创作者自行部署的硬件门槛仍高。

rss · 量子位 · 12月29日 04:31

**「为何值得关注」** 基础权重和推理代码开放后，研究团队无需从头训练，即可在正式版上验证量化、推理加速和国产芯片适配。预览版已有社区量化案例，但正式版能压缩到什么程度、压缩后能否保持音画同步质量，材料尚未给出结果。

**「内容切入点」** 可做角度：用「每个 Token 只激活约 270 亿参数，主模型 BF16 权重却仍有 965 GB」这组数字，解释为什么混合专家架构能减少计算量，却不会按同样比例降低权重存储和部署显存需求。

**标签**: `#MAGI-2`, `#开源视频模型`, `#音画同步生成`, `#推理显存`, `#国产算力适配`

---

<a id="item-ai-creator-2"></a>
### [MimicNow 开源，MacBook 可训练人形机器人运控策略](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973949&amp;idx=3&amp;sn=914e1550c71b79163c4130fb1260abdd) ⭐️ 7.0/10

据量子位 2026 年 12 月 29 日报道，王彦仁与团队开源了 MimicNow，用可微分世界模型训练人形机器人的全身运动追踪策略。团队在单张 RTX 5090 上以 15 分钟为训练预算完成了 10 次独立实验，每次评测的 129,514 段参考动作均未触发仿真失败条件。社区开发者将框架移植到苹果 MLX 后，用 M5 Pro MacBook 在不到 3 小时内完成训练，约 99.79% 的动作在 MuJoCo 评测中未触发失败条件。团队还在宇树 G1 真机上演示了部分动作，但这不代表整个动作库都通过了真机验证。

rss · 量子位 · 12月29日 04:31

**「为何值得关注」** 单卡实验和笔记本移植表明，个人设备已能运行这套面向大规模动作库的运控训练流程。报道还称，在相同的 15 分钟训练预算下，六种对照方法平均各有 18 至 495.8 段动作失败；这一比较仍需结合完整的计时口径和失败判据解读。

**「内容切入点」** 可做角度：用 RTX 5090 和 MacBook 的两组结果解释个人电脑降低了哪一环的门槛，分清训练耗时、仿真通过率和真机验证这三件事。

**标签**: `#MimicNow`, `#可微分世界模型`, `#人形机器人全身运动追踪`, `#MacBook 本地训练`, `#MuJoCo 仿真评测`

---

<a id="item-ai-creator-3"></a>
### [AIHOT：人工智能法草案提请初次审议](https://aihot.news/daily/2026-12-29) ⭐️ 7.0/10

据 AIHOT 日报，《中华人民共和国人工智能法（草案）》于 2026 年 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，草案共 6 章 81 条。报道提到，草案拟建立分级分类治理机制和全生命周期安全风险防治体系，并对关键人工智能的治理和安全责任作出规定，同时为各行业应用预留制度空间。日报未附官方议程或草案原文，审议进展和具体条文措辞仍待核实。

rss · AIHOT 日报 · 12月29日 00:00

**「为何值得跟进」** 这条消息值得在未来 24–72 小时内跟进，重点是核实官方审议信息和草案文本。提请初次审议不等于通过或生效，目前不能据此认定企业已承担新的法定义务。

**「内容切入点」** 可做角度：用一张图拆解“分级分类管什么、全生命周期覆盖哪些环节”这两个问题，把报道已提到的治理框架与仍需查阅草案原文确认的适用范围和责任主体分开。

**标签**: `#人工智能法草案`, `#全国人大常委会初审`, `#分级分类治理`, `#全生命周期安全`

---
{% endraw %}
