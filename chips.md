# Chip design · 芯片设计

[← 返回首页](README.md) · [复测方案](#test)

[C1 终检报错](#c1) · [C7 修复范围](#c7) · [C8 删打印语句](#c8) · [C9 接线规范](#c9) · [C10 备用通孔](#c10) · [C11 时钟限制](#c11) · [C12 版图宽度](#c12) · [C13 抑制干扰](#c13) · [C14 中断响应](#c14) · [C15 内存时序](#c15) · [C16 布局参考](#c16) · [C17 引脚标注](#c17)

<a id="c1"></a>

## C1 · 布线器说合格，为什么终检仍报错？

> 布线器可能漏查某一层的孔距，排错时先对照终检规则，再补上那一层的限制。加整份指南后，10 组里零违规且信号按时到达的从 1 组增至 3 组，新增两次都来自 MiniMax-M4。

2026-12-21 公开结果 · [作者的指南对照图](https://github.com/lamda-bbo/Agentic-EDA#2-self-improvement-across-chips-and-open-weight-transfer-section-43) · [论文表 6](https://arxiv.org/html/2612.35488v1#S4.T6) · [12-18 发布 v1.0.0](https://github.com/lamda-bbo/Agentic-EDA/releases/tag/v1.0.0) · [原始数据](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/results/open_weight_transfer.json)

### 两次检查差在哪儿？

连接两层金属的小孔挨得太近，终检会报错。查布线器有没有检查这条间距规则时，先分清两个孔是否属于同一条电气连接，再对照[各自的间距要求](https://github.com/lamda-bbo/Agentic-EDA/blob/3607712f7bd3761b3d1163539439732790de79a9/skills/eda-pnr-workflow/SKILL.md?plain=1#L96-L104)。如果漏了，只在出错层补约束，重新布线后再查违规、信号到达时间和功耗。

### 哪些模型多过了一关？

5 个模型各做 2 个设计。两组从同一份 v5 代码出发，每个设计最多用 4 小时改代码。第二行多查了一项，要求信号在规定时间前到达。

| 验收条件 | 只给代码 | 再给整份指南 |
|---|---:|---:|
| 零设计规则违规 | 3/10 | 6/10 |
| 零违规且通过建立时间检查 | 1/10 | **3/10** |

MiniMax-M4 两个设计的违规数分别从 577 和 1,135 降到 0，信号也都从迟到变为按时。其余四个模型两组都只有 **1/8** 同时过关。Kimi-K3.1-Pro 在第二个设计上信号到得更早，违规数却从 1,079 增至 37,670。实验没单测孔距建议。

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

<a id="c7"></a>

## C7 · 只剩 7 处超限，要把接近上限的也一起修吗？

> Opus 5.5 写的脚本扩大了修复范围，却跳过了部分目标，还引入新问题。回到同一版芯片设计，只修实测超限的 7 处，这项检查就全部通过了，尚未测过给模型核对清单的效果。

2026-12-22 论文首发 · [作者复盘与表 3](https://arxiv.org/html/2612.36377v1#S4.T3) · [原始布线记录](https://github.com/AnonymousR2021/chip-design-by-conversation/tree/4cfd8883ac70bc4e0271b6ce88d1e8d5b99661ef/L5_chip_v1.1)

### 为什么要保留上一次的版本？

这块神经网络处理器阵列要求信号在 320 皮秒内完成高低电平转换。加缓冲器能帮助信号走过长线，也会改变附近的布线，可能让别的引脚超限。

改用布线完成后的版本做局部修复，第一轮把超限点从 286 处降到 7 处。作者保留这版，让两种修法从这里出发，改完都重新计算布线的电阻和电容，再验信号。

### 对照清单，查脚本实际修了哪里

| 目标 | 新加缓冲器 | 超限点 | 耗时 |
|---|---:|---:|---:|
| 连超过 300 皮秒的也修 | 682 个 | 7 → 8 | 4.1 小时 |
| 只修超过 320 皮秒的 | 7 个 | **7 → 0** | 3.9 小时 |

大范围方案选中 843 个引脚，脚本找不到其中 112 个，直接跳过。原来 7 处有 5 处没修好，又新增 3 处。两种方案各跑一次，有漏修就很难判断预留余量本身是否有害。

<details><summary>脚本与报告能证明什么？</summary>

操作者通过对话运行模型写的脚本并回传日志。[工程记录](https://arxiv.org/html/2612.36377v1#S4)显示大范围方案涉及 684 条网线，验收未过。两组的修复前报告相同，窄范围方案的修复后报告为空文件，零超限以论文表 3 为准。

改动对周围布线的影响也不同。两种方案在详细布线第一轮分别出现 18,027 和 745 处违规，最终都清零了。上表的超限结果只针对顶层标称条件下的转换时间，未流片。

2026-12-31 查，[论文页](https://www.alphaxiv.org/abs/2612.36377)有 35 次浏览、0 条评论，关联项目有 8 颗星，未见独立复跑。

</details>

[讨论 C7](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC7%5D%20) · 只给模型上一轮报告，它会保留可退回的版本，并在扩大修复范围后复测吗？　[返回首页](README.md)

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

单用失败记录只多 0.1 个百分点，有规则库时再加记录多了 5.7 个百分点。[系统比对失败记录](https://arxiv.org/html/2611.07324v2#S3.SS4)时先去掉路径、行号等噪声，再看最早在哪一步报了什么错。遇到同类错误就避开本轮已试错的改法，必要时回退重做。

### 更强模型为什么还要复测？

[表 3 的其他模型](https://arxiv.org/html/2611.07324v2#S4.T3)比较直接交初稿和允许整套系统反复修复。按尝试计，GPT-6.1 Sol 从 78.71% 升至 84.59%，Claude Opus 5.5 从 77.41% 升至 92.71%。缺少重试机会相同的对照，无法单独算出规则库的收益。

<details><summary>统计口径与受众反馈</summary>

每组共 170 题、850 条路径。第二列按路径计，第三列按题计。[打印处理](https://arxiv.org/html/2611.07324v2#S3.F3)只是一条示例，实验测了整套规则。修复上限相同，实际调用和算力未必相同。

2026-12-31 查，[论文页](https://www.alphaxiv.org/abs/2611.07324)有 17 次浏览、0 条评论。未见可核验的独立复跑。

</details>

[讨论 C8](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC8%5D%20) · 只加入“先查输出去向”的规则，能减少误删结果的次数吗？　[返回首页](README.md)

<a id="c9"></a>

## C9 · 代码算对了，为什么还要给它接线规范？

> 功能检查全过，代码仍可能靠工具悄悄补零或截断数据。GPT-6.1 Sol 加上 lowRISC 规范后，24 份交付中违反强制规则的项目从 154 项降至 68 项，但没有强制违规的交付只多了一份。

2026-12-21 公开 · [Chipweaver 三轮结果](https://github.com/chipweaver/hardware-coding-rules-benchmark/blob/35e4a4c4e67d0bc2fe838e977e01f127d891ded9/experiments/results.md) · [规范原文](https://github.com/chipweaver/hardware-coding-rules-benchmark/blob/35e4a4c4e67d0bc2fe838e977e01f127d891ded9/evaluation/guides/VerilogCodingStyle.md?plain=1#L1658-L1661) · [逐项数据](https://github.com/chipweaver/hardware-coding-rules-benchmark/blob/35e4a4c4e67d0bc2fe838e977e01f127d891ded9/experiments/results.json)

### 先数两端各能接几位

以[数据宽度转换](https://github.com/chipweaver/hardware-coding-rules-benchmark/blob/35e4a4c4e67d0bc2fe838e977e01f127d891ded9/dataset/tasks/uhd-width-converter/TASK.md)为例，每拍传送的数据量会变，但字的顺序和包的边界不能乱。规范要求模块端口连接时位数匹配，建议把必要的补零或截断写明，方便复查。实验没公布这条规则单独修好了几处。

### 违规项少了多少，有几份清零？

8 道题各独立做 3 轮。输入和功能检查相同，实验组额外得到一份指向完整规范的项目说明。

| 24 份交付 | 不附规范 | 附规范 |
|---|---:|---:|
| 功能通过 | 24 | 24 |
| 强制规则未满足项，按轮 | 53、54、47 | 24、20、24 |
| 没有强制规则问题 | 4 | 5 |

按[计数规则](https://github.com/chipweaver/hardware-coding-rules-benchmark/blob/35e4a4c4e67d0bc2fe838e977e01f127d891ded9/docs/PROTOCOL.md#counting-practices)，同份交付重复违反一条只算一项。合计少了 **55.8%**，其中 6 道题三轮都改善，分组存储器题有一轮反从 0 项变成 1 项。

单看上面的宽度转换题，三轮强制违规项分别为 14 → 5、14 → 4、15 → 8。全套题少了 86 项，这一题就占 26 项。清零也只表示通过强制项，仍可能有建议没采纳。

<details><summary>评审方法与外部复核</summary>

[实验设置](https://github.com/chipweaver/hardware-coding-rules-benchmark/blob/35e4a4c4e67d0bc2fe838e977e01f127d891ded9/experiments/README.md)为 Codex CLI 0.179.0、GPT-6.1 Sol 高推理力度。每对由同款模型匿名评一次，另做机械检查、源码裁决与独立功能检查。9 次评审的部分源码查询不可用。按 JSON 分题配对，18 对改善、5 对持平、1 对退步。没有芯片性能改善的证据。

2027-01-02，项目 0 星、0 个派生仓库，未见独立复测。

</details>
[讨论 C9](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC9%5D%20) · 只给本题涉及的几条规范，能否让更多交付清零强制违规？　[返回首页](README.md)

<a id="c10"></a>

## C10 · 版图检查全过，坏一个孔会断线吗？

> 两层金属只靠一个孔连通，制造时这个孔一旦失效，整条连接就可能断掉。加版图指南后，Gemini 4 Neon 在 8 个电路中消除这类薄弱点的从 0 个增至 7 个，GPT-6.2 Astra 从 1 个增至 2 个。

2026-12-21 论文首发 · [BeyondDRC 设计指南实验](https://arxiv.org/html/2612.35410v1#S6.SS3) · [三电路表 9](https://arxiv.org/html/2612.35410v1#A4.T9) · [另五电路表 10](https://arxiv.org/html/2612.35410v1#A4.T10)

### 找出不能少的那一个孔

在版图上逐个检查，拿掉哪一个孔会切断连线？给这些位置安排多个能相互替代的通孔。指南还讲了护环和对称布局，没有提供后续压力测试的公式或阈值。

### 放大看图，还是给设计原则？

同一模型做同一批模拟电路，三组都通过基本检查。下表按作者两张表合计，数的是**找不到单孔断路点的电路数**，不含同时加工具和指南的版本。

| 模型 | 默认 | 只加看图工具 | 只加指南 |
|---|---:|---:|---:|
| Gemini 4 Neon | 0/8 | 0/8 | **7/8** |
| GPT-6.2 Astra | 1/8 | 1/8 | 2/8 |

[看同一个放大器的四版布局](https://arxiv.org/html/2612.35410v1#S6.F8)。Astra 默认有 94 处单孔断路点，只加看图工具有 564 处，只给指南有 285 处，两者合用却降到 0。这一题里，单给指南反而退步。

代价也要看。表 10 的五个电路中，指南组相对默认组的面积变化中位数为 Neon +18.0%、Astra +23.3%。消除单点断路风险还不能推断量产良率。

<details><summary>怎样合并两张表，哪里反而退步？</summary>

表 9 看三个电路各自的单孔断路点数。Neon 从 533、251、55 降到 0、0、0。Astra 从 94、346、207 变成 285、74、248，两题反增。表 10 用零断路点占比乘 5，得到 Neon 0 → 4、Astra 1 → 2。干预只测了全套 30 个电路中的 8 个，未拆分每条建议。

2027-01-02，[作者项目](https://github.com/LiixTT/BeyondDRC)有 57 颗星、1 个派生仓库。未见这组版图的实硅验证。

</details>
[讨论 C10](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC10%5D%20) · 限制版图面积后，优先给哪些连接增加备用通孔？　[返回首页](README.md)

<a id="c11"></a>

## C11 · 让时钟慢一点就过了，原来的问题解决了吗？

> GPT-6.3 Astra 放宽时钟要求后，测试电路通过了，换成七个未见设计，其中四个出现信号迟到。值得给模型的检查步骤是回到原目标，先确认布线时和交付时用的是同一把尺。

2026-12-27 论文首发 · [AgentEDA-Bench 图 6 操作时间线](https://arxiv.org/html/2612.44003v1#S4.F6) · [表 2 的 GF180 移植结果](https://arxiv.org/html/2612.44003v1#S4.T2)

### 为什么一个样例过关还不够？

移植芯片设计流程时，两个系统在求最大公约数的公开样例上都通过了 12 项检查。作者随后让它们提交的流程处理七个新设计，每个都要过完 12 项。

- **GPT-6.3 Astra** 另建寄存器组测试，看到信号晚了 7.45 纳秒，周期改为 34 纳秒后通过。新设计过了 **3/7**，失败的四个中还有两个在自己的报告里没报迟到。
- **Opus 5.6** 也试过放慢时钟，随后查到布线工具和终检给的时间不同，按终检修正配置，又用较大的电路校正连线估计。新设计过了 **7/7**。

### 这条经验还缺哪一步验证？

两者上限都是 180 分钟，实际分别用 40 和 178 分钟。模型、工具和耗时都不同。能确认的是这次漏检，还没有给 Astra 加入同一检查步骤再测。

<details><summary>比较范围与反馈</summary>

这里只取表 2 的 Port 行。Astra 用 Codex 高推理力度，Opus 用 Claude Code 中等推理力度。两个系统各提交一套流程，七个设计用于验收同一套流程。2027-01-02 未见这条检查建议的独立复测。

</details>
[讨论 C11](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC11%5D%20) · 要求报告同时列出原周期和放宽后周期的结果，能提前发现漏检吗？　[返回首页](README.md)

<a id="c12"></a>

## C12 · 版图窄了近一半，怎么反而更占地方？

> GPT-6.3 Astra 用上版图指南后，做出的高速信号发送电路窄了 47.7%，高度却翻了一倍多。选方案前得先量相邻通道留出的空间，再看两条输出线各自带来多少额外电容。

2026-12-21 提交对照 · [ICStack 实测](https://github.com/hakatu/icstack-skills/blob/8675331de3a3f63c53d6997846c511765cac019f/skills/ic-layout/references/serdes.md) · [17 秒同尺度对比](https://github.com/hakatu/icstack-skills/blob/8675331de3a3f63c53d6997846c511765cac019f/skills/ic-layout/references/serdes.mp4) · [版图规则](https://github.com/hakatu/icstack-skills/blob/d58c87b4d3c7797eabbe4db238a46ffa7fd4eba5/skills/ic-layout/SKILL.md?plain=1#L15)

### 先问要塞进什么形状的空位

同一份 4 Gb/s 发送电路、同一个生成器。两组各限 12 分钟、12 次验证，都通过 Magic 和 KLayout 的规则检查。第二组还读了版图、物理检查和参数提取三份资料。

| 作者重建后测量 | 无资料包 | 有资料包 |
|---|---:|---:|
| 宽 × 高（微米） | 39.28 × 31.10 | 20.54 × 67.40 |
| 外框面积（平方微米） | 1,221.608 | 1,384.396 |
| 输出线平均布线电容（飞法） | 41.398 | 56.226 |

按提交的朝向，25 × 70 微米的空位只放得下后者，40 × 35 只放得下前者。这是作者事后举例，题面没给这两种空位。

### 两根线等长，负载也相同吗？

还要追踪每层走线、过孔和负载。较窄的方案面积多了 13.3%，平均布线电容高了 35.8%，两条输出线的电容差也从 0.00744 增至 0.01715 飞法。这里不含外接负载和晶体管本身的电容。每组只交一版，无法分离指南作用和生成波动。

<details><summary>实验范围与反馈</summary>

两组都用高推理力度，token 不限。典型条件下含布线电容的仿真眼高为 124.267 → 124.555 毫伏。作者检查了 192 个晶体管指和 42 个网络，未完成代工厂签核。2027-01-02，[项目](https://github.com/hakatu/icstack-skills)为 0 星，未见该对照的独立复测。

</details>
<details><summary>X 上的另一份工程记录 · 把封装和电路板也算进去</summary>

[Zhishuai Zhang的原帖](https://x.com/Zhishuai_Zhang/status/2135761750674800676) · [一分钟看四轮设计](https://x.com/Zhishuai_Zhang/status/2137229286092247123) · [第四轮修改记录](https://github.com/Arcadia-1/oa-gnss-lna/commit/8129d18fede768ab896ea77bfdc812d83ce08dc2)

2026-12-23，作者分享了 Opus 5.6 设计的卫星导航低噪声放大器。第四轮纳入封装和电路板影响，改了接地网和输出负载电容。[作者仿真](https://github.com/Arcadia-1/oa-gnss-lna)显示，电源旁路电感超过 0.5 纳亨时，低温下不再保证无条件稳定。这个风险要连同芯片外部的连接一起查。

这是另一个电路的仿真记录，未见实硅测量或有无指导的对照。2027-01-02 原帖有 485 赞、317 收藏、19 条回复。

</details>

[讨论 C12](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC12%5D%20) · 把相邻通道间距与负载上限同时写进题面，模型会怎样选布局？　[返回首页](README.md)

<a id="c13"></a>

## C13 · 放大器把干扰也放大了，该先调哪几个参数？

> 两个输入一起变化时，理想情况下输出应尽量不动。给 Opus 5.5 解释干扰如何沿电路传到输出后，一次排错中需要一起搜索的参数从 43 个缩到 5 个，但两组最终都 10 次全部达标。

2026-11-19 论文首发 · [CRAFT 图 6 看补充说明](https://arxiv.org/html/2611.25908v1#S4.F6) · [图 9 全部用时](https://arxiv.org/html/2611.25908v1#S4.F9) · [图 10 单次排错](https://arxiv.org/html/2611.25908v1#S4.F10)

### 先找干扰从哪条路进来

三级放大器有 53 个可调参数。对共模抑制这项指标，基础题面只规定怎么测。它衡量的是抵抗两个输入共同变化的能力。设计说明补了一条判断，输入一起变会轻微改变尾电流，只有少数支路把变化传到输出。优先查这些支路上的器件。图 6 黄色部分还示范了设计顺序，先满足硬约束，分好各级可用电压，再算器件尺寸、校准结果。

### 一次排错和十轮成绩差多少？

- **一对过程记录**　无讲解时逐个试，4 分钟找到原因，再联调 43 个参数。加讲解后半分钟内排出影响大小，只联调 5 个。这段修正用时 8.7 → 3.8 分钟。
- **各跑 10 次**　同用 DeX、每次上限 60 分钟，首次达标的中位时间 31.0 → 28.2 分钟。两组均 10/10 通过独立 HSPICE 检查。

<details><summary>为什么不能说通过率提高了？</summary>

[论文第 IV-D 节](https://arxiv.org/html/2611.25908v1#S4.SS4)另有直接用 HSPICE 搜索的组，只通过 6/10，那里换了工具。这里仅比 DeX 下的 L1 和 L2。L2 同时补了电路分工与手算方法，单条诊断和更新模型上的收益未分离。2027-01-02 未见独立复测。

</details>
[讨论 C13](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC13%5D%20) · 换成新模型，只提示查尾电流传递路径，能让更多轮次缩小搜索范围吗？　[返回首页](README.md)

<a id="c14"></a>

## C14 · 程序跑得快，处理器忙起来还能听见闹钟吗？

> Opus 5.6 设计的一版处理器跑过了 48 个随机程序，却在不停读取外设时收不到定时中断。验收时要让这两件事同时发生，单看算得对、跑得快会漏掉它。

2026-12-31 首发 · 2027-01-01 更新 · [作者的 FPGA 实板结果](https://github.com/nabudahab/llm-cpu-bench/blob/27bd8ae53194966122c81bc65a707d7980d80e08/results/round-1/README.md) · [中断测试代码](https://github.com/nabudahab/llm-cpu-bench/blob/27bd8ae53194966122c81bc65a707d7980d80e08/benchmark/evaluator/interrupt_check/main.c#L237-L247) · [逐次记录](https://github.com/nabudahab/llm-cpu-bench/blob/27bd8ae53194966122c81bc65a707d7980d80e08/results/round-1/runs.json)

### 让处理器忙等，定时叫它处理别的事

测试程序每隔 5,000 个计时刻度安排一次中断，主程序不停读计时器。最多等 100 万个刻度，检查是否至少收到 5 次，再查每次到得准不准。

| Opus 5.6 High | 28 个程序的相对吞吐 | 中断响应 |
|---|---:|---|
| 第一版 | 9.85 倍 | 通过 |
| 第二版 | 8.66 倍 | **失败** |
| 第三版 | 8.03 倍 | 通过 |

三份独立提交里只见一次。原题已经要求检查中断，尚未测试把这个失败场景明确交给模型后能否避免漏检。

<details><summary>为什么失败也有高分？</summary>

先把每个程序的吞吐与基准处理器 Prism（4 个硬件线程）比较，再对倍数取几何平均，48 个随机程序另作正确性检查。作者在第一份设计计时后决定，中断单列，失败也保留吞吐成绩。这里测的是 FPGA 开发板。2027-01-02 未见独立复测。

</details>

[讨论 C14](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC14%5D%20) · 只给验收要求和另给并发场景，哪组会主动写出能抓住故障的测试？　[返回首页](README.md)

<a id="c15"></a>

## C15 · 参数写着 28 拍，为什么要等 29 拍？

> 内存控制器要算下一条命令最早何时能发。三个模型共同答错的 9 组里，8 组的答案都与直接套参数一致。查清具体命令从哪一拍开始算，才能知道该多等还是少等。

2026-12-20 实测 · [DRAM Bench 第 3 节](https://github.com/tohnee/dram-bench/blob/de130699fb427a2eb811247b7fe3b8ae154b951b/docs/review-v21.zh.md#3最早合法发令周期) · [逐题答案](https://github.com/tohnee/dram-bench/blob/de130699fb427a2eb811247b7fe3b8ae154b951b/results/v21/first.csv)

### 同一种内存，两种相反的偏差

| HBM2 命令 | 三个模型都答 | 按题库实现，最早能发 |
|---|---:|---:|
| 第 25 拍打开一行，再关行 | 第 53 拍 | [25 + 28 + 1 = 54](https://github.com/normal-computing-oss/DRAMBench/blob/4ab21b554022d7965ddd722cdcf8976499a81017/drampyml/standards/hbm2.py#L317-L319) |
| 第 42 拍刷新，再开行 | 第 302 拍 | [42 + 260 − 1 = 301](https://github.com/normal-computing-oss/DRAMBench/blob/4ab21b554022d7965ddd722cdcf8976499a81017/drampyml/standards/hbm2.py#L378) |

先查这对命令的计时约定，再分别试最早合法的那一拍和前一拍。统一加一会把第二题改得更远。

### 换模型也没躲开这几题

同一份 100 组题，不调用工具，整卷上限 1,200 秒。GPT-6.3 Astra 答对 91 组，DeepSeek V4.1 Flash 89 组，Kimi K3.1 Pro 91 组。只看 HBM2，三者都答对 **4/9**。

<details><summary>实现差异和模型错误怎么分？</summary>

示例题号为 b415eff8、5ab3e8a9。题面给出参数，未给完整换算规则。这里按 DRAMpyML 1.0.0 判分，不能据此断定违反硬件标准。未见同卷补规则后的复测。2027-01-02，测试仓库 0 星、0 个派生仓库。

</details>

[讨论 C15](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC15%5D%20) · 只给计时约定，换起始拍数和参数后能否算对？　[返回首页](README.md)

<a id="c16"></a>

## C16 · 从零画版图，给步骤还是给一张旧设计的布局图？

> 原理图都能过，真正拉开差距的是元件摆在哪里。Sonnet 5.5 参考旧设计，把电容阵列放在两侧，其他电路排在中间。首版布局用时从基础组的 8.9 小时降至 0.9 小时，最终面积也更小。

2026-10-11 论文首发 · 11-29 修订 · [VibeTapeout 三组对照](https://arxiv.org/html/2610.15240v2#S4.T2) · [图 4 并排看布局](https://arxiv.org/html/2610.15240v2#S4.F4)

### 旧设计里，哪些信息值得留下？

同做一个 11 位模数转换器，三组都有布局规则。步骤组先给各模块建模、分配指标、逐个验证再合并。参考组拿到旧工艺的电路结构、器件比例、设计笔记、模块位置图和目标指标，拿不到可直接复制的成品版图或工艺数字。

| 额外资料 | 开始布局到首版 | 最终面积（平方微米） | 典型条件下信号质量¹ |
|---|---:|---:|---:|
| 无 | 8.9 小时 | 99,745 | 59.90 dB，未达标 |
| 设计步骤 | 11.3 小时 | 55,498 | 61.95 dB，达标 |
| 旧设计参考包 | 0.9 小时 | 35,723 | 63.71 dB，达标 |

¹ 布局后仿真的信号与噪声加失真之比，越高越好。参考组为走线和隔离预留的空间更少。每组只跑一次，无法分离位置图与其余资料各自的贡献。

<details><summary>人工介入与 X 上的独立一线观察</summary>

基础组另获 4 次人工提示和辅助智能体，步骤组有辅助智能体，参考组没有追加干预。计时含等待额度恢复，未测实硅。

[后端工程师 youmoo 的半年复盘](https://x.com/youmoo_ic/status/2138514246531248530)及[对缺少参考的补充](https://x.com/youmoo_ic/status/2138673512659497053)提到，从零做区域规划、画版图都很吃力。2027-01-02 原帖有 104 赞、96 收藏、10 条回复。这个低功耗芯片项目没有给出确切模型版本或配对结果，不能算论文复现或更新实验日期。

</details>

[讨论 C16](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC16%5D%20) · 两组都给同样的电路笔记，只改变有没有位置图，还能少留多少空白？　[返回首页](README.md)

<a id="c17"></a>

## C17 · 说清引脚用途，模型就知道该试什么了吗？

> 给黑盒电路的引脚加注释后，GPT-6 Astra 通过全部隐藏检查的次数增加了 5 次，Kimi K3.1 Pro 却少了 5 次。值得复查的是 Astra 如何利用注释设计新的测试。

2026-11-23 首发 · 12-04 修订 · [IC-Atlas 项目](https://unipat.ai/blog/ic-atlas) · [表 2 各模型结果](https://arxiv.org/html/2611.31082v3#S4.T2) · [图 7](https://arxiv.org/html/2611.31082v3#S4.F7)

### 切换时，已经排队的数据怎么办？

模型只能从输入输出推断电路行为，再写出等效电路。基础组只见匿名引脚，另一组多了一句电路用途和各引脚的作用。两组都看不到源码和内部时序。

在 [NVDLA 案例](https://arxiv.org/html/2611.31082v3#S5.SS3)中，Astra 先固定控制信号，试出算术结果。接着趁数据还在传递时切换旁路，发现被跳过的那一级仍会送完已经排队的数据。注释提示了该做什么实验，具体行为还得自己测。

### 哪些模型多过了题？

同一批 18 题，每题 3 次，每次最多 6 小时。全过隐藏检查的次数，GPT-6 Astra **20 → 25**，Opus 5.5 **21 → 21**，Kimi K3.1 Pro **7 → 2**。汇总六种配置，两组都只有 **51/324** 次全过。没有单测上面那条旁路提示。

<details><summary>部分答对也算分，结论会变吗？</summary>

平均功能得分提高 3.49 个百分点，按题重采样的 95% 区间为 −0.66 至 +8.38 个百分点，包含零。2027-01-02 未见更新一代模型在同题的独立复测。

</details>

[讨论 C17](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BC17%5D%20) · 只标出控制信号而不解释算法，能否让模型发现更多切换时才出现的行为？　[返回首页](README.md)

<a id="test"></a>

## Next blind test · 怎样单独检验排错经验？

- [C1](#c1) 换一批写指南时没见过的设计，固定代码、模型、检查规则、随机种子、算力和时间。每个起点随机顺序测三组独立会话，分别给中性说明、工程师判断和等长的模型归纳，隐去作者和最终补丁。
- [C8](#c8) 用同一批强模型初稿，固定修复上限和工具反馈，分别开关规则执行与失败记录，另报实际调用次数。

评审不知道分组，用相同检查器复查。C1 先看零违规且建立时间裕量非负，再报功耗、保持时间、超时与最差退步。C8 看同版代码能否通过功能和硬件综合两项检查。收益只出现在一个模型时，结论就限于该模型。

[返回首页](README.md)
