# Embodied AI · 具身智能

[← All cases](README.md) · [推理纠偏](#r2) · [仿真迁移](#r3) · [接管边界](#r4) · [盲测方案](#test)

<a id="r2"></a>

## R2 · 放咖啡胶囊，机械手什么时候才能松开？

> **为什么收录**　教机械臂放胶囊时，人除了示范走法，还解释了**要等胶囊到了滤托上方再松手**。模型把这类解释和示范变成筛选动作的规则，换个起点也可能用得上。整套方法让三项真机任务的平均进度提高了 25.9 个百分点，单独这句话的贡献未知。

2026-11-05 论文首发 · [OopsieRecover · 看三种方法的真机对照](https://robin-lab.cs.utexas.edu/oopsierecover/#robot) · [论文图 4](https://arxiv.org/html/2611.08462v1#S4.F4)

### 人怎么教，模型怎么用？

1. **人示范并解释。** 每项任务收集 3–6 条[人工纠正](https://robin-lab.cs.utexas.edu/oopsierecover/#method)。胶囊这段用了两条提示，移动时避开机盖和机身，到滤托上方才松手。后一句的[原话](https://robin-lab.cs.utexas.edu/oopsierecover/#t-coffeepod)是 “Open the gripper once the pod is over the filter holder.”
2. **回放验证。** 模型把示范和解释归纳成规则。研究者用原录像检查规则能否在人接管前触发，并把纠正动作排在危险动作前面。
3. **执行时筛选。** 原策略 π0.5 负责提出候选动作。风险再出现时，OopsieRecover 用规则给这些动作排序，原策略本身保持不变。

### 三项真机任务的平均进度

原始组不使用这批人工纠正，另一组在执行时用纠正规则筛选动作。

| 原始 π0.5 | π0.5 加规则筛选 | 提升 |
|---:|---:|---:|
| 35.1% | **61.0%** | 25.9 个百分点 |

表中是平均步骤完成比例，不能推算胶囊单题的成功率。另用同一批接管记录直接微调模型（HG-DAgger*），平均进度反而低于原始 π0.5。

在同一场景中只换姿态时，规则筛选与原策略的差异未达统计显著。

### 看胶囊真机视频

[作者的三组录像](https://robin-lab.cs.utexas.edu/oopsierecover/#t-coffeepod)里，原始组没抓稳胶囊，微调组提了起来却没放到位。再看纠偏过程中的两个片段。

- [第一轮 · 人接手](https://robin-lab.cs.utexas.edu/oopsierecover/assets/v/collect-round1.mp4)　看操作者如何带着胶囊绕开机盖。
- [第五轮后 · 机械臂执行](https://robin-lab.cs.utexas.edu/oopsierecover/assets/v/after-5-rounds.mp4)　看夹爪张开时，胶囊和滤托的相对位置。

<details><summary>规则验收、实验条件与受众反馈</summary>

[论文的两项检查](https://arxiv.org/html/2611.08462v1#S3.SS3.SSS4)都通过才接受规则。视觉语言模型生成规则，执行时据此给 OpenPI π0.5 提出的候选动作排序。底层策略保持不变，候选里没有可行动作时，筛选也救不回来。

DROID 真机测试包括放置牛角华夫饼、装咖啡胶囊和物品上架，每项评估 20 回合。对照包括 π0.5 和 HG-DAgger*。

**证据与局限。** 同场景换姿态对应论文的 L1 条件，原策略为 π0.5。没有单独比较同一段示范配上或拿掉这句解释的效果。

**受众与反馈 · 2026-12-31 查。** [alphaXiv 论文页](https://www.alphaxiv.org/abs/2611.08462)显示 209 次浏览。11-09，[Robotics Notebooks](https://github.com/ImChong/Robotics_Notebooks/pull/3551) 收录中英笔记。12-21，[PARIS 的相关工作](https://arxiv.org/html/2612.34830v1#S2.SS1.p1.1)讨论了用语义提示选择动作的做法。两处都是文献讨论，未提供独立真机复测。

</details>

[讨论 R2](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BR2%5D%20Reason%20or%20trajectory) · 保留同一条动作示范，拿走操作者的解释，进度会损失多少？

<a id="r3"></a>

## R3 · 机械臂拿不起铃铛，帮到哪一步就该停？

**为什么收录**　机械臂能放好铃铛，只是拿不起来。把“提起铃铛就交还控制”写进纠偏规则，能让模型只帮最需要帮的那一步。

**2026-12-03 论文首发 · [RoboIntervene 作者的铃铛对照图 6a](https://arxiv.org/html/2612.05133v1#S5.F6)** · [仿真对照结果](https://arxiv.org/html/2612.05133v1#S5)

在 RoboTwin 2.0 仿真中，机械臂要把铃铛放上秤，却一直拿不起来，直到超时。

**看图 6a 的交接点**　研究团队把接管理由、要恢复的状态和交还条件分开写。纠偏模块只帮忙提起铃铛，原策略接着把它放上秤。这样能保留原策略已经会做的部分。

**另一组仿真对照**　在 LIBERO-PRO 中，π0.5 加模块后成功率从 58.75% 升到 69.88%，但原先成功的回合也有 2.34% 转为失败。底层策略没变，真机效果还未知。

<details><summary>接管与交还的判据、三种仿真环境及外部反馈</summary>

[论文第 3 节](https://arxiv.org/html/2612.05133v1#S3)中，模型提出规则和纠正方案，人工复核。研究者在模拟器里检查局部目标是否达成、已经做好的步骤是否保住，筛出 12,230 条纠偏轨迹，基于 Qwen3.8-27B 分别训练监控和纠正模块。评测时由模块预测何时接管和交还，底层策略不变，两组从配对的初始场景出发。

铃铛案例来自 RoboTwin 2.0。另一个例子里，机械臂走向平底锅，目标却是摩卡壶。[图 8](https://arxiv.org/html/2612.05133v1#S5.F8) 显示第 140 步接管，第 304 步交还控制，第 392 步任务完成。

| 仿真环境 | 策略 | 单独执行 → 加模块的任务成功率 |
|---|---|---:|
| LIBERO-PRO | π0.5 | 58.75% → 69.88% |
| RoboTwin 2.0 | π0.5 | 48.45% → 54.95% |
| RoboDojo | π0.5 | 10.21% → 12.41% |
| LIBERO-PRO | 训练未见的 MolmoAct2 | 58.00% → 63.20% |

在 LIBERO-PRO 的 π0.5 对照中，原来失败的回合有 30.30% 转为成功，原来成功的回合有 2.34% 转为失败。配对结果不能判断每次失败是不是误干预。

**受众与反馈 · 2026-12-31 查。** [alphaXiv 论文页](https://www.alphaxiv.org/abs/2612.05133)显示 100 次浏览。[外部数据目录的 12-25 核查](https://github.com/hengyizang/lunwen/pull/382)未能确认官方数据包和划分清单，只列为候选。[REGAIN 在 12-27 的论文中](https://arxiv.org/html/2612.43849v1#S2.p1.1)提到将接管时机与纠正动作配对。两者都没独立验证表中结果。

**证据与局限。** 表中数字来自论文，未独立复跑。结果支持外部模块跨策略使用，尚未分离人工复核的贡献，也未证明真机收益或底层策略学会了纠错。

</details>

[讨论 R3](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BR3%5D%20Handover%20threshold) · 换到新策略后，能否提高接管门槛，减少误干预而保住大部分救回的任务？

<a id="r4"></a>

## R4 · 松开手柄后的第一步，到底算谁的动作？

**为什么收录**　训练数据里，控制权标签和实际执行的动作可能对不上。检查交接后的第一步，能发现被记成模型自主选择的人工指令。

**2026-12-31 20:34 新加坡时间发布 · [erwinzheng 的 LeRobot 故障报告与复现步骤](https://github.com/huggingface/lerobot/issues/5955)**

模拟器已经处理过手柄输入，下一步程序却又拿上一步缓存的人工动作覆盖新指令。按住手柄时，两步指令可能相同，松开的一刻才容易看出差别。

**报告者逐步核对了指令、动作和标签。** 脚本模拟人工接管第 3–8 步，共 6 步。第 9 步仍执行人的旧动作，标签却已变成自主。简化测试里跳过这次覆盖，实际指令就从 0.5 恢复为策略要求的 0。尚未测过对训练的影响。

<details><summary>两份日志、代码位置与报告状态</summary>

报告者在 LeRobot 0.7.2 环境及主线 `bba596a` 上排查。gym-hil 先处理手柄输入，LeRobot 在[下一步执行前](https://github.com/huggingface/lerobot/blob/bba596a450a12705ae1641bd7e42354af137d54f/src/lerobot/rl/gym_manipulator.py#L562-L569)又根据[上一条接管标记](https://github.com/huggingface/lerobot/blob/bba596a450a12705ae1641bd7e42354af137d54f/src/lerobot/processor/hil_processor.py#L514-L539)改写动作。

**模拟器记录。** 在 gym-hil 0.1.14、MuJoCo 3.3.7 中，第 3–8 步由脚本模拟人工接管，第 9 步重复了最后一个人工动作。

**简化测试。** 策略要求横向指令为 0，环境收到并执行的却是 0.5。作者在本地跳过重复覆盖后恢复为 0，未在实体手柄上验证。

**受众与反馈。** [该条 Issue](https://github.com/huggingface/lerobot/issues/5955) 在 2026-12-31 21:48 新加坡时间仍开放，0 条评论、0 个表情反应。发帖仅约一小时，尚未见独立复现。

**证据与局限。** 报告者没有测试实体手柄或训练影响。其他系统是否有同样的问题，需要另行核对。

</details>

[讨论 R4](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BR4%5D%20Executed%20action) · 在交接前后同时记录策略指令、人工输入、实际执行动作和标签，能否逐步对齐？

<a id="test"></a>

## Next blind test · 单独测一句解释的价值

参照 [R2](#r2)，为每条人工纠正示范保留操作者当时给出的解释。按回合划分开发集与留出集，避免同一回合的片段同时用于开发和评估。

在留出场景的仿真复测中，固定策略、候选动作预算、起点和纠正轨迹，随机给无解释、真实解释或等长无关解释。评审只看匿名录像。主指标为整项成功率，另报完成阶段占比、救回率与原成功回合受损率。只有真实解释在新场景也胜出，才有理由把增量归到解释本身。真机另行验证。
