# Expert Skills in the Wild

**公开的新鲜专家经验，还能补上模型的哪些短板？**

What does a practitioner catch that a model still misses? Pick a case, inspect the evidence, and try to break the claim.

**2026-12-31 · 首版粗筛**　如果一个问题最近还在困扰一线操作者，也有同行跟进，相关经验对今天的模型会更有用吗？先选出值得复核的样本。人的判断能带来多少增量，还要靠同一模型有无这条经验的盲测。

| Explore · 领域 | Start here · 先看一组数据 | Try next · 盲测 |
|---|---|---|
| [Chip design · 芯片设计](chips.md) | [10 对布局布线结果，谁同时过了两关？](chips.md#c1) | [排错经验能避免误改版图吗？](chips.md#test) |
| [Visual design · 视觉设计](visual.md) | [6 道 Blender 题](visual.md#v1) · [同一首页做 30 次](visual.md#v2) | [住户能更快找到紧急电话吗？](visual.md#test) |
| [Embodied AI · 具身智能](robotics.md) | [9 项真机任务，哪些接管值得回看？](robotics.md#r1) | [示范相同，多一句解释有用吗？](robotics.md#test) |

## Quick scan · 逐案讨论

**C** = Chip design（芯片设计） · **V** = Visual design（视觉设计） · **R** = Robotics（机器人与具身智能）。数字为该领域内的案例序号。

| Case | What changed? | 证据 |
|---|---|---|
| C1 | [A clean route can still fail signoff · 布线器漏了哪条规则](chips.md#c1) | 模型提炼的指南，有无对照 |
| C2 | [Move the grid · 设计没动，445 个标记消失了](chips.md#c2) | 操作者复现 |
| C3 | [Count a path once · 改对公式后成本反升](chips.md#c3) | 工程回归 |
| C4 | [Fix an unfamiliar repo · 换仓库后还能修好吗](chips.md#c4) | 硬件后训练旁证 |
| V1 | [Frame the headphones · 取景快了，落毯慢了](visual.md#v1) | 技能和工具同时变化 |
| V2 | [Find the number · 按钮能拨号，号码看得见吗](visual.md#v2) | 设计师两轮对照 |
| V3 | [Let the scarf follow · 围巾别跟着脸一起晃](visual.md#v3) | 手工复盘与脚本 |
| V4 | [Stop the flicker · 桥下水纹为何跳闪](visual.md#v4) | 渲染补丁与目测 |
| R1 | [Before a takeover · 谁在接管前做了什么](robotics.md#r1) | 真机元数据，待看录像 |
| R2 | [Explain the miss · 抓偏之后如何纠正](robotics.md#r2) | 真机推理引导 |
| R3 | [Hand back control · 纠偏也可能打断成功](robotics.md#r3) | 仿真，外部模块迁移 |
| R4 | [Who moved next? · 松手后多出来的一步](robotics.md#r4) | 模拟器故障报告，待复现 |

## What to check first · 为什么先看这些

- **优先复核**　[V3](visual.md#v3) 有变脸反馈、失败记录和具体修法，但脚本与重画都可能解释改善。[C2](chips.md#c2) 在设计不变时改了检查网格，适合测模型能否识别误报。两例都缺最新模型的同条件对照。
- **观察**　[R4](robotics.md#r4) 有模拟器复现步骤，尚缺独立复现。下方快照中的口播冲突只是设想，还没有失败样本。
- **历史或对照**　[R1](robotics.md#r1) 是 9 月的录像索引。[C1](chips.md#c1) 可用来比较机器提炼的经验。[V2](visual.md#v2) 留作旧模型与新模型的同题比较，12 月更新文章没有刷新 11 月的实验日期。

<details><summary>一线需求和同行互动 · 2026-12-31 新加坡时间 X 快照</summary>

| 原帖日期与任务 | 赞 / 收藏 | 有哪些跟进，哪些仍缺证据 |
|---|---:|---|
| [12-28 角色动画](https://x.com/0x0funky/status/2137405429261230520) | 368 / 407 | v1.1 展示。[另一位创作者](https://x.com/ricardo1wd/status/2137563410405457979)也遇过变脸，只说打算试。V3 用的是次日 v1.2 的实测记录。 |
| [12-26 芯片复现](https://x.com/youmoo_ic/status/2136635768974254165) | 59 / 52 | C2 有操作者改了什么和代价。独立复用情况未知。 |
| [12-19 芯片技能集介绍](https://x.com/CommunismHaruh1/status/2133962903946776609) | 182 / 123 | 介绍另一个项目，缺发帖人亲测的失败、修正和结果。 |
| [12-30 口播图表](https://x.com/yihui_indie/status/2138093385193840770) | 8 / 13 | 保留的低互动线索。[评论](https://x.com/Raygood07/status/2138099952840806670)设想稿件写 55%、口播说六成，柱子该画多高？模型版本、实测冲突与修正结果均缺。 |

这些时点读数的曝光时长不同，不能据此排强弱。只在同领域、同平台、发布后相同时长内比较赞和收藏。GitHub 另看同一时间窗内的星标净增和他人复用，累计星标不代替增长。本批星标增量和未列的互动均缺测，缺测不记零。[V4 的维护者](visual.md#v4)用自己的地图复查，比表示打算试多了一步。

</details>

**怎样检验粗筛。** 每条都记下最近一次能证明问题仍在的实测日期、模型和任务。未知就只标发布、合入或文档更新日期。看操作者是否写清失败、关键动作、结果和其他可能解释。每轮另从同领域、同时间窗的候选中随机抽样，保留低互动案例。预先定好验收门槛，在同一最新模型、工具和预算下，随机给或不给这条判断或示例，评审看不到分组。分别计算粗筛样本和随机样本的命中率（达到增量门槛的案例数 / 纳入盲测的案例数），再判断哪些信号值得保留。首轮尚未盲测。

## Join in · 补证据或提反例

[查看讨论](https://github.com/wzhang35/expert-skills-in-the-wild/issues) · [提交新案例](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BCase%5D%20)

每条案例末尾都有带编号的讨论入口。请贴出**公开原始来源、任务和日期、模型与工具版本、卡点、只改了什么、怎么验收**。复测时也请留下失败和没变化的结果。中英文均可。

We recomputed C1, V1, V2 and R1 from public data. R3 reports the paper’s figures.

本站只复算公开记录，未独立运行模型、芯片设计流程、渲染或机器人实验。社交平台热度只用于发现线索。
