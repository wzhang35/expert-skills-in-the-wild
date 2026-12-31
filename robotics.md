# Embodied AI · 具身智能

[← All cases](README.md) · [真机接管](#r1) · [推理纠偏](#r2) · [仿真迁移](#r3) · [接管边界](#r4) · [盲测方案](#test)

<a id="r1"></a>

## R1 · What happened just before the operator took over?

**想看人为什么出手，先找一段前后都能看清的录像。** [BodenAI 固定版本](https://huggingface.co/datasets/BodenAI/RW-RL-HIL-Dataset/tree/9290f5a96dc91ea58256e81d9ce2dd9621890b51) · [数据说明](https://huggingface.co/datasets/BodenAI/RW-RL-HIL-Dataset/blob/9290f5a96dc91ea58256e81d9ce2dd9621890b51/README.md) · 2026-09-17 发布的较早样本，R1Lite 真机，策略具体版本未公开

从九份 `meta/episodes.jsonl` 重算。把人连续操作的区间算作一段，要求它**前后两侧各自**有至少 45 或 75 帧无人接管（15 fps 下的 3 或 5 秒）。最后两列额外要求整个回合只有一次接管。阈值由本页选定，目标是筛出值得回看的片段。

| 任务 | 总回合 | 有接管回合 | 接管段 | ≥45 帧段 | ≥75 帧段 | 单次且 ≥45 帧（回合数） | 单次且 ≥75 帧（回合数） |
|---|---:|---:|---:|---:|---:|---:|---:|
| 擦桌 | 384 | 372 | 628 | 508 | 486 | 138 | 138 |
| 叠衣 | 321 | 321 | 515 | 490 | 432 | 176 | 157 |
| 晾衣 | 291 | 291 | 1515 | 1373 | 1126 | 4 | 4 |
| 装喷头 | 424 | 424 | 915 | 826 | 606 | 123 | 123 |
| 套垃圾袋 | 461 | 450 | 701 | 644 | 539 | 262 | 259 |
| 插充电器 | 275 | 275 | 422 | 421 | 421 | 128 | 128 |
| 倒水泡茶 | 177 | 177 | 597 | 562 | 531 | 2 | 2 |
| 换纸巾盒并抽纸 | 509 | 350 | 525 | 477 | 346 | 202 | 149 |
| 铲猫砂 | 505 | 408 | 590 | 556 | 535 | 267 | 258 |
| **合计** | **3347** | **3068** | **6408** | **5857** | **5022** | **1302** | **1218** |

**These are review candidates. Success is unknown.** 两侧窗口从 3 秒加到 5 秒，候选少了 835 段。更影响取样的是“只接管一次”。铲猫砂保留 267/505 回合，晾衣只有 4/291，尽管晾衣有 1,373 段满足三秒条件。若只看单次接管，容易遗漏需要分步纠正的任务。

<details><summary>复算步骤与两个边界样本 · How to check</summary>

1. 每行是一个回合。按起点排列 `intervention_ranges`，每段的 `start_frame` 与 `end_frame` 都计入接管。用 `length` 表示总帧数。
2. 当前段为 [s, e]。上一段终点 p 缺省为 −1，下一段起点 n 缺省为 `length`。两侧连续自主帧数分别为 `s − p − 1` 和 `n − e − 1`。取较小值，分别与 45、75 比较。仅计单次时，先要求原始数组长度为 1，再筛窗口。
3. [铲猫砂回合 1](https://huggingface.co/datasets/BodenAI/RW-RL-HIL-Dataset/blob/9290f5a96dc91ea58256e81d9ce2dd9621890b51/scoop_cat_litter_into_trash_can/meta/episodes.jsonl#L2) 共 981 帧，接管 [702, 826]，两侧 702、154 帧，两档都收。[晾衣回合 29](https://huggingface.co/datasets/BodenAI/RW-RL-HIL-Dataset/blob/9290f5a96dc91ea58256e81d9ce2dd9621890b51/hang_clothes_on_drying_rack/meta/episodes.jsonl#L30) 的 [700, 708] 后第 722 帧又接管，仅相隔 13 帧，两档都剔除。
4. 用同一批区间展开逐帧掩码复核，四列合计一致。若只看距回合首尾的距离，两档会误计为 6,179 和 5,924 段。未与底层逐帧文件独立对账。

</details>

尚未观看录像，元数据没有任务成功标签。交还控制权不能证明机器人恢复成功，279 个无接管回合也不能直接算作成功。以下论文各用自己的实验，不能给这些片段补标签。

[讨论 R1](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BR1%5D%20Intervention%20windows) · 同一任务里，单次和多次接管的第一段分别暴露了哪些判断失误？

<a id="r2"></a>

## R2 · Tell the robot why the grasp failed

**人除了示范怎么改，还解释为什么改。** [OopsieRecover v1，图 4](https://arxiv.org/html/2611.08462v1#S4.F4) · 2026-11-05 · 真机论文，推理时引导

抓取错位、盖不上盖子、放置时碰倒物品，都可能让任务中断。作者为每个真机任务提供 3–6 条带原因的人工纠正，让视觉语言模型归纳何时触发、怎样的空间关系更好。执行时从冻结的 OpenPI π0.5 候选动作中挑选预计代价较低的一组。

DROID 上测放置牛角华夫饼、装咖啡胶囊和物品上架，每项评估 20 回合。基线包括 π0.5 和 HG-DAgger*。作者报告完成阶段占比从次优基线的 35.1% 到 61.0%（+25.9 个百分点）。同场景换姿态的 L1 条件下，与 π0.5 未显著分开。61% 衡量任务进度，无法据此推算整项成功率。

[讨论 R2](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BR2%5D%20Reason%20or%20trajectory) · 保留同一条动作示范，拿走操作者的解释，进度会损失多少？

<a id="r3"></a>

## R3 · When should the controller give the task back?

**机械臂走向平底锅，目标却是摩卡壶。** [RoboIntervene v1，第 5 节及图 8](https://arxiv.org/html/2612.05133v1#S5) · 2026-12-03 · 仿真论文，训练外部模块

系统在走错目标时接管，把机械臂引回目标附近，再交还控制。机器生成规则和纠正方案，人工参与复核。作者筛出 12,230 条纠偏轨迹，基于 Qwen3.8-27B 分别训练监控和纠正模块。评估时固定底层策略和配对初始场景。

| 仿真环境 | 策略 | 单独执行 → 加模块的任务成功率 |
|---|---|---:|
| LIBERO-PRO | π0.5 | 58.75% → 69.88% |
| RoboTwin 2.0 | π0.5 | 48.45% → 54.95% |
| RoboDojo | π0.5 | 10.21% → 12.41% |
| LIBERO-PRO | 训练未见的 MolmoAct2 | 58.00% → 63.20% |

在 LIBERO-PRO 的 π0.5 对照中，原本失败的回合有 30.30% 被救回，原本成功的回合有 2.34% 被打断后失败。结果支持外部模块跨策略使用，尚未分离人工复核的贡献，也未证明真机收益或底层策略学会了纠错。

[讨论 R3](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BR3%5D%20Handover%20threshold) · 换到新策略后，能否提高接管门槛，减少误干预而保住大部分救回的任务？

<a id="r4"></a>

## R4 · Who really moved on step nine?

**标签写着自主，执行的却可能是上一次人工动作。** [LeRobot #5955](https://github.com/huggingface/lerobot/issues/5955) · 2026-12-31 · 用户报告，待独立复现

报告者在 LeRobot 0.7.2 环境及主线 `bba596a` 上排查，用脚本代替手柄，在 gym-hil 0.1.14、MuJoCo 3.3.7 中让第 3–8 步受人工控制。松手后的第 9 步标为自主，仍重复最后一个人工动作，6 步变成 7 步。作者定位到前一步缓存的动作再次覆盖新指令，并在模拟测试中跳过重复覆盖做验证。

这条报告没有测试实体手柄或训练影响，与 R1 的采集系统独立。它提供了一种审计办法，不能用来断定 BodenAI 存在同一错误。

[讨论 R4](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BR4%5D%20Executed%20action) · 在交接前后同时记录策略指令、人工输入、实际执行动作和标签，能否逐步对齐？

<a id="test"></a>

## Next blind test · 单独测一句解释的价值

先从不同任务、单次和多次接管中分层抽样。让两位评审只看片段前半段，独立写出失败原因，再看接管和后续录像，标记恢复、未恢复或无法判断。按回合划分开发集与留出集，防止相邻片段泄漏。

在留出场景的仿真复测中，固定策略、候选动作预算、起点和纠正轨迹，随机给无解释、真实解释或等长无关解释。评审只看匿名录像。主指标为整项成功率，另报完成阶段占比、救回率与原成功回合受损率。只有真实解释在新场景也胜出，才有理由把增量归到解释本身。真机另行验证。
