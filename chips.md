# Chip design · 芯片设计

[← All cases](README.md) · [布局布线](#c1) · [检查网格](#c2) · [分区](#c3) · [训练迁移](#c4) · [盲测方案](#test)

<a id="c1"></a>

## C1 · A clean route can still fail signoff

**布线器说干净了，最终检查为什么还报错？** 只管增加迭代次数，可能永远修不好一条布线器根本没建模的规则。

[Agentic-EDA v1.0.0](https://github.com/lamda-bbo/Agentic-EDA/releases/tag/v1.0.0) · 2026-12-18 发布，12-21 公开[表 6 数据](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/results/open_weight_transfer.json) · 模型归纳，公开结果复算

[指南](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/skills/eda-pnr-workflow/SKILL.md?plain=1#L96-L104)给出了一个判断顺序。先按最终检查的违例类型查漏项。比如切孔间距不够，就只在出错层补足间距约束，再布线，复查时序和功耗。文件注明由 GPT-6.3-Astra 提炼，公开版替换了路径等信息。

**Setup slack improved in every pair. Only MiniMax-M4 gained new passes on both checks.** [交接实验](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/experiments/self_improvement_and_transfer/offline_handoff/run_offline_handoff.py#L9-L11)两边从同一份去掉注释和文档的 v5 代码出发，每个设计可用 4 小时改代码。下表均为 **仅代码 → 加 9.3 KB 指南**。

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

**怎么看。** 零 DRC 从 3/10 到 6/10。再要求裕量非负，从 1/10 到 3/10。去掉 MiniMax-M4，两边都只有 1/8。Kimi 在第二个设计上裕量虽有改善，违例却大增，功耗也上升。十对中有四对功耗上升。

<details><summary>复算口径 · How to check</summary>

在表 6 的 `rows` 内按 `chip + model + harness` 配对，比较 `v5 Raw-Code` 与 `v5 + 9.3KB Skill`。DeepSeek 用 DSH，其余用 Claude Code。分别计数 `drc = 0` 及同时满足 `setup_ns ≥ 0` 的行，逐对比较 `power_mw`。不混入冷启动统计。双条件是这里选的读数，完整签核还要检查保持时间等其他指标。

每格只有一个公开结果，未独立跑 EDA。十对共用两个设计，无法估计随机波动，也无法从整份指南分离出一条规则或人类经验的贡献。

</details>

[讨论 C1](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC1%5D%20Signoff%20rules) · 只给“查缺失规则”这一句，能复现两次新增通过吗？

<a id="c2"></a>

## C2 · Move the grid, lose 445 markers

**先确认变的是设计还是量尺。** [@youmoo_ic 的复现与附图 2](https://x.com/youmoo_ic/status/2136635768974254165/photo/2) · 2026-12-26 · 操作者报告，部分读者查看大图需登录 X

作者复现两个设计，使用已生成的求解器，版本与论文有差异，布局有随机性。一次保持设计不动，只把检查网格平移 35 nm，445 个标记消失。要判断设计是否改善，先用同一份版图重放两种检查设置，再固定设置比较新旧版图。

另一次在 BlackParrot 加入负载修复，最大电容违规从 1,641 降到 549，用时从 7 分 01 秒到 8 分 35 秒，时序裕量仍为负。两次观察的指标不同。这里没有模型版本间的对照，也没有独立复跑。

[讨论 C2](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC2%5D%20Grid%20sensitivity) · 给模型相同版图的两份报告，它会先排查检查设置，还是直接动手改版图？

<a id="c3"></a>

## C3 · A correct move score, a costlier partition

**单步算对了，最后的分区却更贵。** [OpenROAD #12851](https://github.com/The-OpenROAD-Project/OpenROAD/pull/12851) · 2026-12-17 提交，12-29 合入 · 工程回归，未比较模型

粗化后，同一路径可能反复经过同一个顶点。工程师把每条路径的成本差只算一次，并用移动前后全量重算校验。一个原本预测收益 +0.56 的移动，实际是 −0.72。

作者报告 GCD、AES 和默认二分 Ariane 结果不变。Nangate45 上的 Ariane 五分实验省略 `-extra_delay`，4 线程、种子 0–5，六次均满足分区约束。其中四次时序加权成本上升，均值从 110,396.96 到 117,486.09（+6.42%），单条路径最坏跨区次数却从 3 降到 2。未测布线后的时序。

[讨论 C3](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC3%5D%20Partition%20regression) · 只给局部失败用例，模型能否主动补一组多种子分区测试，发现目标之间的冲突？

<a id="c4"></a>

## C4 · Can a hardware fix transfer to a new repository?

**训练后能解决更多新仓库里的问题吗？** [OriGent v1，表 2–3](https://arxiv.org/html/2611.38637v1) · 2026-11-28 · 论文报告，训练迁移旁证

作者从公开硬件项目的修复记录恢复旧环境，用修复前失败、修复后通过的测试验收，同时保留两边都通过的回归测试。Qwen3.6-35B-A3B 搭配 OpenCode v1.18.22，在后训练未见的 6 个仓库、417 道 HWE-Bench v1.1 任务上，解决率从基座的 40.8% 到监督微调的 66.8%，再到在线强化学习的 74.2%。

基座跑一次，后两项各为三次均值。同为 6 小时上限，平均交互轮数从 24.5 到 125.2 再到 222.4。OpenTitan 占 245 题，任务还含验证、固件等，不能外推到纯布局布线，也无法确定哪条经验被学会。

[讨论 C4](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC4%5D%20Equal%20inference%20budget) · 限制相同交互轮数，再按仓库等权计分，提升还剩多少？

<a id="test"></a>

## Next blind test · 让经验单独接受检验

选未用于写指南的设计，冻结求解器起点、模型快照、检查规则、算力与时间。给每个设计和种子配三组独立会话，分别读中性说明、工程师写的排错判断、模型提炼的等长判断。去掉作者和最终补丁，随机运行顺序。

由不知道组别的评审用同一套检查器重跑提交。先报零 DRC 且建立时间裕量非负的配对胜负，再列功耗、保持时间、超时和最差退步。另放入只改网格的样本，看谁能避免误改版图。若新增通过仍只来自一个模型，就把结论限定在该模型和任务上。
