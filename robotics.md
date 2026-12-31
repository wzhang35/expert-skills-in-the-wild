# Embodied AI · 具身智能

[← All cases](README.md) · [推理纠偏](#r2) · [仿真迁移](#r3) · [接管边界](#r4) · [盲测方案](#test)

<a id="r2"></a>

## R2 · Tell the robot why the grasp failed

**2026-11-05 论文首发 · [OopsieRecover 作者的真机对照视频](https://robin-lab.cs.utexas.edu/oopsierecover/#robot)** · [看人如何示范](https://robin-lab.cs.utexas.edu/oopsierecover/#method) · [论文图 4](https://arxiv.org/html/2611.08462v1#S4.F4)

**人除了示范怎么改，还解释为什么改。** [第一轮录像](https://robin-lab.cs.utexas.edu/oopsierecover/assets/v/collect-round1.mp4)里，机械臂拿着咖啡胶囊快碰到机盖，人接手带它绕开。下一步还要判断何时松爪，操作者提示等胶囊到达滤托上方再放手。[看五轮纠正之后的动作](https://robin-lab.cs.utexas.edu/oopsierecover/assets/v/after-5-rounds.mp4)。

抓取错位、盖不上盖子、放置时碰倒物品，都可能让任务中断。作者为每个真机任务提供 3–6 条带原因的人工纠正，让视觉语言模型归纳何时触发、怎样的空间关系更好。执行时从冻结的 OpenPI π0.5 候选动作中挑选预计代价较低的一组。

DROID 上测放置牛角华夫饼、装咖啡胶囊和物品上架，每项评估 20 回合。基线包括 π0.5 和 HG-DAgger*。作者报告完成阶段占比从次优基线的 35.1% 到 61.0%（+25.9 个百分点）。值得单独验证的是，模型在新场景里能否认出同样的错误，而不只会照着原来的动作走。

**受众与反馈 · 2026-12-31 查。** [alphaXiv 论文页](https://www.alphaxiv.org/abs/2611.08462)显示 209 次浏览。11-09，[Robotics Notebooks](https://github.com/ImChong/Robotics_Notebooks/pull/3551) 收录中英笔记。12-21，[PARIS 的相关工作](https://arxiv.org/html/2612.34830v1#S2.SS1.p1.1)讨论了用语义提示选择动作的做法。两处都是文献讨论，未提供独立真机复测。

**证据与局限。** 实验同时引入了示范、解释和动作筛选，无法分离一句解释的贡献。同场景换姿态的 L1 条件下，与 π0.5 未显著分开。61% 衡量任务进度，无法据此推算整项成功率。

[讨论 R2](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BR2%5D%20Reason%20or%20trajectory) · 保留同一条动作示范，拿走操作者的解释，进度会损失多少？

<a id="r3"></a>

## R3 · When should the controller give the task back?

**2026-12-03 论文首发 · [RoboIntervene 作者的纠偏过程图](https://arxiv.org/html/2612.05133v1#S5.F8)** · [仿真对照结果](https://arxiv.org/html/2612.05133v1#S5)

**机械臂走向平底锅，目标却是摩卡壶。** 看图 8 里的三个时刻。第 140 步外部模块接管，第 304 步交还控制，第 392 步任务完成。

系统在走错目标时接管，把机械臂引回目标附近，再交还控制。机器生成规则和纠正方案，人工参与复核。作者筛出 12,230 条纠偏轨迹，基于 Qwen3.8-27B 分别训练监控和纠正模块。评估时固定底层策略和配对初始场景。

| 仿真环境 | 策略 | 单独执行 → 加模块的任务成功率 |
|---|---|---:|
| LIBERO-PRO | π0.5 | 58.75% → 69.88% |
| RoboTwin 2.0 | π0.5 | 48.45% → 54.95% |
| RoboDojo | π0.5 | 10.21% → 12.41% |
| LIBERO-PRO | 训练未见的 MolmoAct2 | 58.00% → 63.20% |

在 LIBERO-PRO 的 π0.5 对照中，原本失败的回合有 30.30% 被救回，原本成功的回合有 2.34% 被打断后失败。只看平均成功率会漏掉这些误干预。

**受众与反馈 · 2026-12-31 查。** [alphaXiv 论文页](https://www.alphaxiv.org/abs/2612.05133)显示 100 次浏览。[外部数据目录的 12-25 核查](https://github.com/hengyizang/lunwen/pull/382)未能确认官方数据包和划分清单，只列为候选。[REGAIN 在 12-27 的论文中](https://arxiv.org/html/2612.43849v1#S2.p1.1)提到将接管时机与纠正动作配对。两者都没独立验证表中结果。

**证据与局限。** 表中数字来自论文，未独立复跑。结果支持外部模块跨策略使用，尚未分离人工复核的贡献，也未证明真机收益或底层策略学会了纠错。

[讨论 R3](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BR3%5D%20Handover%20threshold) · 换到新策略后，能否提高接管门槛，减少误干预而保住大部分救回的任务？

<a id="r4"></a>

## R4 · Who really moved on step nine?

**2026-12-31 20:34 新加坡时间发布 · [erwinzheng 的 LeRobot 故障报告与复现步骤](https://github.com/huggingface/lerobot/issues/5955)**

**标签写着自主，执行的却可能是上一次人工动作。** 交接时要核对控制指令和实际动作，否则评估时可能把人的最后一步记到机器人头上。

报告者在 LeRobot 0.7.2 环境及主线 `bba596a` 上排查，用脚本代替手柄，在 gym-hil 0.1.14、MuJoCo 3.3.7 中让第 3–8 步受人工控制。松手后的第 9 步标为自主，仍重复最后一个人工动作，6 步变成 7 步。作者定位到上一步缓存的动作覆盖了新指令。另做简化测试时，松手后发出的横向指令仍是 0.5，跳过重复覆盖后变回预期的 0。这个修复只在作者本地的简化测试里验证。

**受众与反馈。** [该条 Issue](https://github.com/huggingface/lerobot/issues/5955) 在 2026-12-31 21:48 新加坡时间仍开放，0 条评论、0 个表情反应。发帖仅约一小时，尚未见独立复现。

**证据与局限。** 报告者没有测试实体手柄或训练影响。其他系统是否有同样的问题，需要另行核对。

[讨论 R4](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BR4%5D%20Executed%20action) · 在交接前后同时记录策略指令、人工输入、实际执行动作和标签，能否逐步对齐？

<a id="test"></a>

## Next blind test · 单独测一句解释的价值

参照 [R2](#r2)，为每条人工纠正示范保留操作者当时给出的解释。按回合划分开发集与留出集，避免同一回合的片段同时用于开发和评估。

在留出场景的仿真复测中，固定策略、候选动作预算、起点和纠正轨迹，随机给无解释、真实解释或等长无关解释。评审只看匿名录像。主指标为整项成功率，另报完成阶段占比、救回率与原成功回合受损率。只有真实解释在新场景也胜出，才有理由把增量归到解释本身。真机另行验证。
