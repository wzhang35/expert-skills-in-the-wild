# Chip design · 芯片设计

[← All cases](README.md) · [布局布线](#c1) · [检查网格](#c2) · [分区](#c3) · [训练迁移](#c4) · [盲测方案](#test)

<a id="c1"></a>

## C1 · A clean route can still fail signoff

**2026-12-21 公开结果 · [作者的指南对照图](https://github.com/lamda-bbo/Agentic-EDA#2-self-improvement-across-chips-and-open-weight-transfer-section-43)** · [论文表 6](https://arxiv.org/html/2612.35488v1#S4.T6) · [12-18 发布 v1.0.0](https://github.com/lamda-bbo/Agentic-EDA/releases/tag/v1.0.0) · [原始数据](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/results/open_weight_transfer.json)

**布线器说干净了，最终检查为什么还报错？** 如果布线器根本没检查某条规则，多跑几次也很难修好。

[指南](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/skills/eda-pnr-workflow/SKILL.md?plain=1#L96-L104)给出了一个判断顺序。先按最终检查的违例类型查漏项。比如切孔间距不够，就只在出错层补足间距约束，再布线，复查时序和功耗。文件注明由 GPT-6.3-Astra 提炼，公开版替换了路径等信息。

**加指南前后。** 本站复算作者公开的表 6。五个模型各做两项设计。只给代码时，十组中一组同时满足零违规和建立时间要求。再给整份指南后有三组达标，新增两组都来自 MiniMax-M4。值得追问的是，其他模型能否只靠一句排错提示发现遗漏的规则？

**受众与反馈 · 2026-12-31 查。** [agents.nix 在 12-30 自动打包了这份指南](https://github.com/sudosubin/agents.nix/pull/307883/files)。机器人收录能说明指南进入了分发渠道，尚未找到独立复测这条规则的结果。[作者发布页的论文附件](https://api.github.com/repos/lamda-bbo/Agentic-EDA/releases/tags/v1.0.0)自 12-21 上传以来下载 41 次，计的是整篇论文。

<details><summary>查看作者的表 6 原图</summary>

[![作者的五模型、两设计、有无指南结果表](https://raw.githubusercontent.com/lamda-bbo/Agentic-EDA/3607712f7bd3761b3d1163539439732790de79a9/assets/open_weight_transfer.png)](https://arxiv.org/html/2612.35488v1#S4.T6)

图源 © 2026 Agentic EDA Authors · [MIT](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/LICENSE)

</details>

[交接实验](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/experiments/self_improvement_and_transfer/offline_handoff/run_offline_handoff.py#L9-L11)两边从同一份去掉注释和文档的 v5 代码出发，每个设计可用 4 小时改代码。下表均为 **仅代码 → 加 9.3 KB 指南**。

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

<details><summary>复算口径 · How to check</summary>

在表 6 的 `rows` 内按 `chip + model + harness` 配对，比较 `v5 Raw-Code` 与 `v5 + 9.3KB Skill`。DeepSeek 用 DSH，其余用 Claude Code。分别计数 `drc = 0` 及同时满足 `setup_ns ≥ 0` 的行，逐对比较 `power_mw`。不混入冷启动统计。双条件是这里选的读数，完整签核还要检查保持时间等其他指标。

每格只有一个公开结果，未独立跑 EDA。十对共用两个设计，无法估计随机波动，也无法从整份指南分离出一条规则或人类经验的贡献。

</details>

[讨论 C1](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC1%5D%20Signoff%20rules) · 只给“查缺失规则”这一句，能复现两次新增通过吗？

<a id="c2"></a>

## C2 · Move the grid, lose 445 markers

**2026-12-26 复现帖 · [@youmoo_ic 的原始报告](https://x.com/youmoo_ic/status/2136635768974254165)** · [查看实验附图 2](https://x.com/youmoo_ic/status/2136635768974254165/photo/2)（查看大图可能需登录 X）

**先确认变的是设计还是量尺。** 一份报告里的红标减少，可能只是检查位置变了。

作者复现两个设计，使用已生成的求解器，版本与论文有差异，布局有随机性。一次保持设计不动，只把检查网格平移 35 nm，445 个标记消失。要判断设计是否改善，先用同一份版图重放两种检查设置，再固定设置比较新旧版图。

另一次在 BlackParrot 加入负载修复，最大电容违规从 1,641 降到 549，用时从 7 分 01 秒到 8 分 35 秒，时序裕量仍为负。两次观察的指标不同。前一例提示要先核对检查条件，后一例说明修掉一类问题仍可能达不到交付要求。

**受众与反馈 · 2026-12-31 新加坡时间。** 这条 X 复现帖有 59 赞、52 收藏，未找到独立重复网格实验的公开报告。[12-19 的另一条芯片技能集介绍](https://x.com/CommunismHaruh1/status/2133962903946776609)有 182 赞、123 收藏，但讲的是另一个项目，缺发帖人亲测的前后结果。两帖曝光时长不同。

**证据与局限。** 这里比较的是检查设置或修复步骤，未比较模型版本。C2 也没有复验 C1 的指南增益。

[讨论 C2](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC2%5D%20Grid%20sensitivity) · 给模型相同版图的两份报告，它会先排查检查设置，还是直接动手改版图？

<a id="c3"></a>

## C3 · A correct move score, a costlier partition

**2026-12-17 提交 · [工程师的 OpenROAD 修复与前后对照](https://github.com/The-OpenROAD-Project/OpenROAD/pull/12851)** · 12-29 合入（UTC）

**单步算对了，最后的分区却更贵。** 把芯片分成几块时，程序要预测移动一个元件能节省多少成本。

粗化后，同一路径可能反复经过同一个顶点。工程师把每条路径的成本差只算一次，并用移动前后全量重算校验。一个原本预测收益 +0.56 的移动，实际是 −0.72。

作者报告 GCD、AES 和默认二分 Ariane 结果不变。Nangate45 上的 Ariane 五分实验省略 `-extra_delay`，4 线程、种子 0–5，六次均满足分区约束。其中四次时序加权成本上升，均值从 110,396.96 到 117,486.09（+6.42%），单条路径最坏跨区次数却从 3 降到 2。未测布线后的时序。

**受众与反馈。** 项目成员 maliberty [批准了补丁](https://github.com/The-OpenROAD-Project/OpenROAD/pull/12851#pullrequestreview-6552654289)并合入主分支，[同意另案跟进](https://github.com/The-OpenROAD-Project/OpenROAD/pull/12851#discussion_r5092151541)。采纳的是纠正重复计算的代码。

**证据与局限。** [提交者另试了更新待选移动的分数](https://github.com/The-OpenROAD-Project/OpenROAD/pull/12851#discussion_r4962585756)。相对原版，六次平均成本变化从 +6.42% 变成 −0.07%，但其中一次仍高 8.70%。这是作者另测的组合方案，未随本补丁合入。没有模型对照。值得复核的是模型能否同时发现单步错误和整体退步。

[讨论 C3](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC3%5D%20Partition%20regression) · 只给局部失败用例，模型能否主动补一组多种子分区测试，发现目标之间的冲突？

<a id="c4"></a>

## C4 · Can a hardware fix transfer to a new repository?

**2026-11-28 论文首发 · [OriGent 作者项目与结果](https://henry-jessie.github.io/origent/)** · [论文表 2–3](https://arxiv.org/html/2611.38637v1) · [训练与评估代码](https://github.com/Henry-Jessie/origent#results)

**学过一批修复记录，换到陌生项目还能修好吗？** 需要同时验证旧问题消失、原本正常的功能仍可用。

作者从公开硬件项目的修复记录恢复旧环境，用修复前失败、修复后通过的测试验收，同时保留两边都通过的回归测试。Qwen3.6-35B-A3B 搭配 OpenCode v1.18.22，在后训练未见的 6 个仓库、417 道 HWE-Bench v1.1 任务上，解决率从基座的 40.8% 到监督微调的 66.8%，再到在线强化学习的 74.2%。

**受众与反馈 · 2026-12-31 查。** Hugging Face 近一个月显示 [OriGent-RL 模型](https://huggingface.co/henryen/OriGent-RL)下载 408 次、[强化学习训练集](https://huggingface.co/datasets/henryen/OriGent-RL-Data)下载 3,893 次。两类下载分别计数，无法推算独立用户或复跑全部 417 题的人数。

**证据与局限。** 本例采用论文报告的结果，未独立训练。基座跑一次，后两项各为三次均值。同为 6 小时上限，平均交互轮数从 24.5 到 125.2 再到 222.4。OpenTitan 占 245 题，任务还含验证、固件等，不能外推到纯布局布线，也无法确定哪条经验被学会。

[讨论 C4](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC4%5D%20Equal%20inference%20budget) · 限制相同交互轮数，再按仓库等权计分，提升还剩多少？

<a id="test"></a>

## Next blind test · 让经验单独接受检验

选未用于写指南的设计，冻结求解器起点、模型快照、检查规则、算力与时间。给每个设计和种子配三组独立会话，分别读中性说明、工程师写的排错判断、模型提炼的等长判断。去掉作者和最终补丁，随机运行顺序。

由不知道组别的评审用同一套检查器重跑提交。先报零 DRC 且建立时间裕量非负的配对胜负，再列功耗、保持时间、超时和最差退步。另放入只改网格的样本，看谁能避免误改版图。若新增通过仍只来自一个模型，就把结论限定在该模型和任务上。
