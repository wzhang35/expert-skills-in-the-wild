# Chip design · 芯片设计

[← 返回首页](README.md) · [C1 终检报错](#c1) · [C8 删打印语句](#c8)

研究线索　[C7 修复范围](#c7) · [复测方案](#test)

<a id="c1"></a>

## C1 · 布线器说合格，为什么终检仍报错？

> 布线器可能漏查某一层的孔距，排错时先对照终检规则，再补上那一层的限制。加整份指南后，10 组里零违规且信号按时到达的从 1 组增至 3 组，新增两次都来自 MiniMax-M4。

2026-12-21 公开结果 · [作者的指南对照图](https://github.com/lamda-bbo/Agentic-EDA#2-self-improvement-across-chips-and-open-weight-transfer-section-43) · [论文表 6](https://arxiv.org/html/2612.35488v1#S4.T6) · [12-18 发布 v1.0.0](https://github.com/lamda-bbo/Agentic-EDA/releases/tag/v1.0.0) · [原始数据](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/results/open_weight_transfer.json)

### 两次检查差在哪儿？

连接两层金属的小孔挨得太近，终检会报错。先查布线器有没有检查这条间距规则。如果漏了，只在出错层补约束，重新布线后再查违规、信号到达时间和功耗。

### 哪些模型多过了一关？

5 个模型各做 2 个设计。两组从同一份 v5 代码出发，每个设计最多用 4 小时改代码。第二行多查了一项，要求信号在规定时间前到达。

| 验收条件 | 只给代码 | 再给整份指南 |
|---|---:|---:|
| 零设计规则违规 | 3/10 | 6/10 |
| 零违规且通过建立时间检查 | 1/10 | **3/10** |

除 MiniMax-M4 外，其余四个模型两组都只有 **1/8** 同时过关。Kimi-K3.1-Pro 在第二个设计上信号到得更早，违规数却从 1,079 增至 37,670。实验没单测孔距建议。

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

十对的建立时间裕量都改善了，其中四对功耗上升，包括第二个设计上的 Kimi。

在表 6 的 `rows` 内按 `chip + model + harness` 配对，比较 `v5 Raw-Code` 与 `v5 + 9.3KB Skill`。DeepSeek 用 DSH，其余用 Claude Code。分别计数 `drc = 0` 及同时满足 `setup_ns ≥ 0` 的行，逐对比较 `power_mw`。不混入冷启动统计。双条件是这里选的读数，完整签核还要检查保持时间等其他指标。

每格只有一个公开结果，未独立跑 EDA。十对共用两个设计，无法估计随机波动，也无法从整份指南分离出一条规则或人类经验的贡献。

</details>

<details><summary>查看作者的表 6 原图</summary>

[![作者的五模型、两设计、有无指南结果表](https://raw.githubusercontent.com/lamda-bbo/Agentic-EDA/3607712f7bd3761b3d1163539439732790de79a9/assets/open_weight_transfer.png)](https://arxiv.org/html/2612.35488v1#S4.T6)

图源 © 2026 Agentic EDA Authors · [MIT](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/LICENSE)

</details>

<details><summary>受众与反馈 · 指南被自动收录</summary>

2026-12-31 查， [agents.nix 在 12-30 自动打包了这份指南](https://github.com/sudosubin/agents.nix/pull/307883/files)。自动打包只说明指南进入了分发渠道，尚未找到独立复测这条规则的结果。[作者发布页的论文附件](https://api.github.com/repos/lamda-bbo/Agentic-EDA/releases/tags/v1.0.0)自 12-21 上传以来下载 41 次，计的是整篇论文。

</details>

[讨论 C1](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC1%5D%20Signoff%20rules) · 只给“查缺失规则”这一句，能复现两次新增通过吗？　[返回首页](README.md)

<a id="c8"></a>

## C8 · 把程序做成电路，哪些打印语句可以删？

> 调试信息可以丢，后面还要用的数据得留。把这类判断写成能改代码的规则，再拦下已失败的修法，Llama-3-8B 在相同修复上限下的单次尝试通过率从 21.4% 升至 32.4%。

2026-11-05 论文首发 · 11-21 修订 · [图 3 的打印规则](https://arxiv.org/pdf/2611.07324v2#page=4) · [表 4 的四组比较](https://arxiv.org/html/2611.07324v2#S4.T4)

### 先看输出去了哪里

- `printf` 只打印调试信息，返回值和内容都不参与计算，才考虑删除。
- `sprintf` 把内容写进内存，后面可能要读。遇到文件读写，也别套用这条删除规则。

### 固定修复上限，规则和失败记录各有什么用？

[修复系统](https://arxiv.org/html/2611.07324v2#S3.SS3)可以直接按规则改代码，也可以交给模型修。每次都要让**同一版代码**既算对结果，又能转换成硬件电路。

Llama-3-8B 从同一批初稿出发，Bench4HLS 共 170 题，每题独立尝试 5 次，每次最多修 5 轮。下表分别按 850 次尝试和 170 道题计。

| 工具反馈外再加什么 | 按尝试计 | 每题至少过 1 次 |
|---|---:|---:|
| 不加 | 21.4% | 40.0% |
| 只加失败记录 | 21.5% | 40.6% |
| 只加含 71 条规则的修复库 | 26.7% | 46.5% |
| 两者都加 | **32.4%** | **50.6%** |

### 更强模型为什么还要复测？

[表 3 的其他模型](https://arxiv.org/html/2611.07324v2#S4.T3)比较直接交初稿和允许整套系统反复修复。按尝试计，GPT-6.1 Sol 从 78.71% 升至 84.59%，Claude Opus 5.5 从 77.41% 升至 92.71%。缺少重试机会相同的对照，无法单独算出规则库的收益。

<details><summary>统计口径与受众反馈</summary>

每组共 170 题、850 条路径。第二列按路径计，第三列按题计。[打印处理](https://arxiv.org/html/2611.07324v2#S3.F3)只是一条示例，实验测了整套规则。修复上限相同，实际调用和算力未必相同。

2026-12-31 查，[论文页](https://www.alphaxiv.org/abs/2611.07324)有 17 次浏览、0 条评论。未见可核验的独立复跑。

</details>

[讨论 C8](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC8%5D%20) · 只加入“先查输出去向”的规则，能减少误删结果的次数吗？　[返回首页](README.md)

<a id="c7"></a>

## C7 · 只剩 7 处超限，要把接近上限的也一起修吗？

> Opus 5.5 写的脚本扩大了修复范围，却跳过了部分目标，还引入新问题。回到同一版芯片设计，只修实测超限的 7 处，这项检查就全部通过了，尚未测过给模型核对清单的效果。

2026-12-22 论文首发 · [作者复盘与表 3](https://arxiv.org/html/2612.36377v1#S4.T3) · [原始布线记录](https://github.com/AnonymousR2021/chip-design-by-conversation/tree/4cfd8883ac70bc4e0271b6ce88d1e8d5b99661ef/L5_chip_v1.1)

### 为什么要保留上一次的版本？

这块神经网络处理器阵列要求信号在 320 皮秒内完成高低电平转换。加缓冲器能帮助信号走过长线，也会改变附近的布线，可能让别的引脚超限。

第一轮把超限点从 286 处降到 7 处。作者保留这版，让两种修法从这里出发，改完都重新计算布线的电阻和电容，再验信号。

### 对照清单，查脚本实际修了哪里

| 目标 | 新加缓冲器 | 超限点 | 耗时 |
|---|---:|---:|---:|
| 连超过 300 皮秒的也修 | 682 个 | 7 → 8 | 4.1 小时 |
| 只修超过 320 皮秒的 | 7 个 | **7 → 0** | 3.9 小时 |

大范围方案选中 843 个引脚，脚本找不到其中 112 个，直接跳过。原来 7 处有 5 处没修好，又新增 3 处。两种方案各跑一次，有漏修就很难判断预留余量本身是否有害。

<details><summary>脚本与报告能证明什么？</summary>

操作者通过对话运行模型写的脚本并回传日志。[工程记录](https://arxiv.org/html/2612.36377v1#S4)显示大范围方案涉及 684 条网线，验收未过。两组的修复前报告相同，窄范围方案的修复后报告为空文件，零超限以论文表 3 为准。

结果只针对顶层标称条件下的转换时间，未流片。

2026-12-31 查，[论文页](https://www.alphaxiv.org/abs/2612.36377)有 35 次浏览、0 条评论，关联项目有 8 颗星，未见独立复跑。

</details>

[讨论 C7](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC7%5D%20) · 只给模型上一轮报告，它会保留可退回的版本，并在扩大修复范围后复测吗？　[返回首页](README.md)

<a id="test"></a>

## Next blind test · 怎样单独检验排错经验？

- [C1](#c1) 换一批写指南时没见过的设计，固定代码、模型、检查规则、随机种子、算力和时间。每个起点随机顺序测三组独立会话，分别给中性说明、工程师判断和等长的模型归纳，隐去作者和最终补丁。
- [C8](#c8) 用同一批强模型初稿，固定修复上限和工具反馈，分别开关规则执行与失败记录，另报实际调用次数。

评审不知道分组，用相同检查器复查。C1 先看零违规且建立时间裕量非负，再报功耗、保持时间、超时与最差退步。C8 看同版代码能否通过功能和硬件综合两项检查。收益只出现在一个模型时，结论就限于该模型。

[返回首页](README.md)
