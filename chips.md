# Chip design · 芯片设计

[← All cases](README.md) · [布局布线](#c1) · [检查网格](#c2) · [分区](#c3) · [训练迁移](#c4) · [盲测方案](#test)

<a id="c1"></a>

## C1 · 布线器说合格，为什么还过不了终检？

> **为什么收录**　布线器说合格，终检却报错，模型可以先查两边用的规则差在哪儿，再决定改哪一层。加上整份排错指南后，零违规且满足信号到达时间要求的从 1/10 增至 3/10。

2026-12-21 公开结果 · [作者的指南对照图](https://github.com/lamda-bbo/Agentic-EDA#2-self-improvement-across-chips-and-open-weight-transfer-section-43) · [论文表 6](https://arxiv.org/html/2612.35488v1#S4.T6) · [12-18 发布 v1.0.0](https://github.com/lamda-bbo/Agentic-EDA/releases/tag/v1.0.0) · [原始数据](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/results/open_weight_transfer.json)

### 先查哪条规则？

1. **看终检报错。** 比如连接两层金属的小孔挨得太近，先核对布线器有没有检查这条间距规则。
2. **只在出错层补约束。** 重新布线，检查违规是否消失、信号能否按时到达、功耗有没有上升。

### 同一套工具，加指南有多少用？

5 个模型各做 2 个设计。两组都从同一份 v5 代码出发，每个设计最多用 4 小时改代码。

| 验收条件 | 只给代码 | 再给整份指南 |
|---|---:|---:|
| 零设计规则违规 | 3/10 | 6/10 |
| 零违规且通过建立时间检查 | 1/10 | **3/10** |

第二行还要求信号在规定时间前到达。新增的两组都来自 MiniMax-M4。实验比较的是整份指南，没单测上面这条间距建议。

<details><summary>查原文、十组对照和复算口径</summary>

[GPT-6.3-Astra 归纳的排错步骤](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/skills/eda-pnr-workflow/SKILL.md?plain=1#L96-L104) · 公开版替换了路径等信息。[交接实验](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/experiments/self_improvement_and_transfer/offline_handoff/run_offline_handoff.py#L9-L11)两边从同一份去掉注释和文档的 v5 代码出发，每个设计可用 4 小时改代码。下表均为 **仅代码 → 加 9.3 KB 指南**。

| 设计 | 模型 | DRC 违规数 ↓ | 建立时间裕量 ns ↑ | 功耗 mW ↓ |
|---|---|---:|---:|---:|
| ariane136 | DeepSeek-V4.1-Flash-1214 | 0 → 0 | 0.028 → 0.045 | 274.8 → 277.0 |
| ariane136 | MiniMax-M4 | 577 → 0 | −0.386 → 0.044 | 298.4 → 280.2 |
| ariane136 | Kimi-K3.1-Pro | 0 → 0 | −0.198 → −0.036 | 297.1 → 292.6 |
| ariane136 | MiMo-V2.6-Pro | 0 → 0 | −0.152 → −0.095 | 290.5 → 292.8 |
| ariane136 | Hy4 | 20 → 0 | −0.383 → −0.230 | 298.4 → 291.6 |
| swerv_wrapper | DeepSeek-V4.1-Flash-1214 | 81213 → 45882 | −0.945 → −0.268 | 284.1 → 274.1 |
| swerv_wrapper | MiniMax-M4 | 1135 → 0 | −0.386 → 0.011 | 316.1 → 278.2 |
| swerv_wrapper | Kimi-K3.1-Pro | **1079 → 37670** | −0.668 → −0.598 | 288.2 → 322.9 |
| swerv_wrapper | MiMo-V2.6-Pro | 7471 → 337 | −0.965 → −0.797 | 301.1 → 299.1 |
| swerv_wrapper | Hy4 | 2403 → 1348 | −1.113 → −0.271 | 288.2 → 299.8 |

**证据与局限。** 零 DRC 从 3/10 到 6/10，十对的建立时间裕量都改善了。同时要求零违规和裕量非负，去掉 MiniMax-M4 后两边都只有 1/8。Kimi 在第二个设计上裕量虽有改善，违例却大增，功耗也上升。十对中有四对功耗上升。

在表 6 的 `rows` 内按 `chip + model + harness` 配对，比较 `v5 Raw-Code` 与 `v5 + 9.3KB Skill`。DeepSeek 用 DSH，其余用 Claude Code。分别计数 `drc = 0` 及同时满足 `setup_ns ≥ 0` 的行，逐对比较 `power_mw`。不混入冷启动统计。双条件是这里选的读数，完整签核还要检查保持时间等其他指标。

每格只有一个公开结果，未独立跑 EDA。十对共用两个设计，无法估计随机波动，也无法从整份指南分离出一条规则或人类经验的贡献。

</details>

<details><summary>查看作者的表 6 原图</summary>

[![作者的五模型、两设计、有无指南结果表](https://raw.githubusercontent.com/lamda-bbo/Agentic-EDA/3607712f7bd3761b3d1163539439732790de79a9/assets/open_weight_transfer.png)](https://arxiv.org/html/2612.35488v1#S4.T6)

图源 © 2026 Agentic EDA Authors · [MIT](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/LICENSE)

</details>

<details><summary>受众与反馈 · 指南被自动收录</summary>

**受众与反馈 · 2026-12-31 查。** [agents.nix 在 12-30 自动打包了这份指南](https://github.com/sudosubin/agents.nix/pull/307883/files)。机器人收录能说明指南进入了分发渠道，尚未找到独立复测这条规则的结果。[作者发布页的论文附件](https://api.github.com/repos/lamda-bbo/Agentic-EDA/releases/tags/v1.0.0)自 12-21 上传以来下载 41 次，计的是整篇论文。

</details>

[讨论 C1](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC1%5D%20Signoff%20rules) · 只给“查缺失规则”这一句，能复现两次新增通过吗？

<a id="c2"></a>

## C2 · 芯片设计没改，445 个违规标记怎么消失了？

> **为什么收录**　芯片版图没改，挪动检查网格就让 445 个违规标记消失了。这个案例可以检验模型改设计前会不会先核对检查条件。

2026-12-26 复现帖 · [@youmoo_ic 的原始报告](https://x.com/youmoo_ic/status/2136635768974254165) · [查看实验附图 2](https://x.com/youmoo_ic/status/2136635768974254165/photo/2)（查看大图可能需登录 X）

### 操作者只改了什么？

**版图不变 → 检查网格平移 35 纳米 → 445 个标记消失。**

这说明检查位置会影响计数，无法断定消失的标记全是误报。

### 怎么比较新旧设计？

先用同一张版图试两套检查设置，确认计数是否受影响。再把网格固定在同一位置，分别检查新旧版图。这样才能排除检查位置带来的差异。

<details><summary>另一项负载修复实验、复现条件与反馈</summary>

作者复现两个设计，使用已生成的求解器，版本与论文有差异，布局有随机性。

另一次在 BlackParrot 加入负载修复，最大电容违规从 1,641 降到 549，用时从 7 分 01 秒到 8 分 35 秒，时序裕量仍为负。这次改了设计，测的是另一类违规。

**受众与反馈 · 2026-12-31 新加坡时间。** 这条 X 复现帖有 59 赞、52 收藏，未找到独立重复网格实验的公开报告。[12-19 的另一条芯片技能集介绍](https://x.com/CommunismHaruh1/status/2133962903946776609)有 182 赞、123 收藏，但讲的是另一个项目，缺发帖人亲测的前后结果。两帖曝光时长不同。

**证据与局限。** 这里比较的是检查设置或修复步骤，未比较模型版本。C2 也没有复验 C1 的指南增益。

</details>

[讨论 C2](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC2%5D%20Grid%20sensitivity) · 给模型相同版图的两份报告，它会先排查检查设置，还是直接动手改版图？

<a id="c3"></a>

## C3 · 修好重复计数，为什么整块芯片的分区反而更差？

> **为什么收录**　工程师修正了重复计数，单次移动的得失终于算对，整块芯片分成五区后的平均成本却升了 6.42%。模型验收这类补丁时，既要核对单步得失，也要重跑整个流程。

2026-12-17 提交 · [工程师的 OpenROAD 修复与前后对照](https://github.com/The-OpenROAD-Project/OpenROAD/pull/12851) · 12-29 合入（UTC）

### 为什么会把亏算成赚？

看这条信号路径经过的元件组，**0 → 1 → 2 → 1 → 3**。第 1 组出现两次，旧程序就把移动这组元件带来的整条路径收益加了两遍。

工程师让每条路径只计一次，再用移动前后的总分核对。原先预测分区成本能降低 0.56，实际却增加了 0.72。这里的成本是评分，越低越好。

### 一步算对了，整块芯片呢？

单步评分变了，程序接下来选择移动的元件也可能变。工程师把 Ariane 分成五区，换 6 个随机起点重跑，修正后有 4 次时序加权成本上升，平均升了 6.42%。这组对照测的是工程补丁，尚未用它测模型。

<details><summary>回归用例、六次分区结果与项目采纳</summary>

[代码与回归测试](https://github.com/The-OpenROAD-Project/OpenROAD/pull/12851/files)里的路径是 0 → 1 → 2 → 1 → 3。移动第 1 组时，两个位置的影响已经包含在整条路径的成本差里。

作者报告 GCD、AES 和默认二分 Ariane 结果不变。Nangate45 上的 Ariane 五分实验省略 `-extra_delay`，4 线程、种子 0–5，六次均满足分区约束。其中四次时序加权成本上升，均值从 110,396.96 到 117,486.09（+6.42%），单条路径最坏跨区次数却从 3 降到 2。未测布线后的时序。

**受众与反馈。** 项目成员 maliberty [批准了补丁](https://github.com/The-OpenROAD-Project/OpenROAD/pull/12851#pullrequestreview-6552654289)并合入主分支，[同意另案跟进](https://github.com/The-OpenROAD-Project/OpenROAD/pull/12851#discussion_r5092151541)。采纳的是纠正重复计算的代码。

**证据与局限。** [提交者另试了更新待选移动的分数](https://github.com/The-OpenROAD-Project/OpenROAD/pull/12851#discussion_r4962585756)。相对原版，六次平均成本变化从 +6.42% 变成 −0.07%，但其中一次仍高 8.70%。这是作者另测的组合方案，未随本补丁合入。没有模型对照。

</details>

[讨论 C3](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC3%5D%20Partition%20regression) · 只给局部失败用例，模型能否主动补一组多种子分区测试，发现目标之间的冲突？

<a id="c4"></a>

## C4 · 旧版跑不起来，能拿来教模型修故障吗？

> **为什么收录**　把旧项目的修复记录做成模型训练题，先排除只因环境没配好才失败的测试，确保模型要修的确实是目标故障。经过整套训练，模型在 6 个新项目上的解决率从 40.8% 升至 74.2%。

2026-11-28 论文首发 · [OriGent 作者项目与结果](https://henry-jessie.github.io/origent/) · [论文表 2–3](https://arxiv.org/html/2611.38637v1) · [训练与评估代码](https://github.com/Henry-Jessie/origent#results)

### 一道修复题怎么验收？

OriGent 团队在旧版上打一次原补丁，对照两类测试的前后表现。

- **目标故障。** 旧版要在指定行为上出错，打补丁后才通过。如果只因缺依赖、编译失败或超时，程序根本没跑到那一步，就不能算抓到了故障。
- **已有功能。** 补丁前后都要通过，防止修好一处又弄坏另一处。

### 训练后，换项目还能解多少题？

在后训练阶段未见的 6 个项目、417 题上，作者比较了同一模型的三个阶段。

| 训练阶段 | 解决率 | 平均交互轮数 |
|---|---:|---:|
| 基座模型 | 40.8% | 24.5 |
| 加监督微调 | 66.8% | 125.2 |
| 再做在线强化学习 | **74.2%** | 222.4 |

每题时间上限相同，训练后模型也用了更多轮交互。结果反映整套训练的收益，无法单独估计筛题的贡献。

<details><summary>两套测试怎么验收、训练开销与下载数据</summary>

[论文第 3.2 节](https://arxiv.org/html/2611.38637v1#S3.SS2)说明，超过一半的候选改动没有改动测试或验证文件。团队让模型补测可观察的行为，避免只认原作者的代码写法。

[表 2](https://arxiv.org/html/2611.38637v1#S5.T2) 和 [表 3](https://arxiv.org/html/2611.38637v1#S5.T3) 对照同一模型在各阶段的表现。Qwen3.6-35B-A3B 搭配 OpenCode v1.18.22，HWE-Bench v1.1 的解决率为基座 40.8% → 监督微调 66.8% → 在线强化学习 74.2%。

**证据与局限。** 本例采用论文报告的结果，未独立训练。基座跑一次，后两项各为三次均值。同为 6 小时上限，平均交互轮数从 24.5 到 125.2 再到 222.4。OpenTitan 占 245 题，任务还含验证、固件等，不能外推到纯布局布线，也无法确定哪条经验被学会。

**受众与反馈 · 2026-12-31 查。** Hugging Face 近一个月显示 [OriGent-RL 模型](https://huggingface.co/henryen/OriGent-RL)下载 408 次、[强化学习训练集](https://huggingface.co/datasets/henryen/OriGent-RL-Data)下载 3,893 次。两类下载分别计数，无法推算独立用户或复跑全部 417 题的人数。

</details>

[讨论 C4](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC4%5D%20Equal%20inference%20budget) · 限制相同交互轮数，再按仓库等权计分，提升还剩多少？

<a id="test"></a>

## Next blind test · 让经验单独接受检验

选未用于写指南的设计，冻结求解器起点、模型快照、检查规则、算力与时间。给每个设计和种子配三组独立会话，分别读中性说明、工程师写的排错判断、模型提炼的等长判断。去掉作者和最终补丁，随机运行顺序。

由不知道组别的评审用同一套检查器重跑提交。先报零 DRC 且建立时间裕量非负的配对胜负，再列功耗、保持时间、超时和最差退步。另放入只改网格的样本，看谁能避免误改版图。若新增通过仍只来自一个模型，就把结论限定在该模型和任务上。
