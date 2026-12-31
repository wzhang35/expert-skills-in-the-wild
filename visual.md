# Visual design · 视觉设计

[← All cases](README.md) · [Blender](#v1) · [网页](#v2) · [评论定位](#v5) · [样式追踪](#v6) · [硬件对齐](#v7) · [改版取舍](#v8) · [短信状态](#v9) · [盲测方案](#test)

<a id="v1"></a>

## V1 · Blender 加技能包后，造型、轮廓和用时各变了多少？

> **为什么收录**　Sonnet 5.5 做同样的题，加技能包后的相机镜头更突出，取景窗却更难辨。收音机少用 13.7% 的三角面，轮廓也稍微更接近原稿。耳机两版都合格，差别主要是省了约 391 秒。三种变化要分开验收。

2026-12-15 实测 · [EL4CTEO 的相机交互对照](https://el4cteo.github.io/blender-skills/comparison/#camera) · [作者主页](https://el4cteo.github.io/) · [作者项目](https://github.com/EL4CTEO/blender-skills) · [六题总览](https://el4cteo.github.io/blender-skills/comparison/)

### 三组对照，分别看哪里？

每题两次独立生成，一组直接用 Blender Python，另一组可以读指南和用配套工具。点任务名，选原站的 **Side by side** 比较两组。

| 原作 | 无技能 → 有技能包 | 能看出什么 |
|---|---|---|
| [35 mm 旁轴相机](https://el4cteo.github.io/blender-skills/comparison/#camera) | 左版紫色取景窗清楚。右版镜筒更突出，玻璃带绿色反光，机顶高光淡化了取景窗边缘。 | 两版从零建模，检查均为 6/6。尺寸和留白合格，审美未评分。 |
| [游戏收音机](https://el4cteo.github.io/blender-skills/comparison/#radio) | 同一份 37,032 面的源模型，上限 5,000 面。导出再读回，三角面数 4,184 → 3,612。 | 三个视角轮廓重合率都略升，最低值 99.55% → 99.66%。还要另看网孔、旋钮和材质。 |
| [转动的耳机](https://el4cteo.github.io/blender-skills/comparison/#headphones) | 自写取景代码 454 秒 → 调用现成工具 63 秒。 | 两版都是 48/48 帧合格。无技能组自己就会量顶点。 |

**收音机最值得复测。** [当时的减面指南](https://github.com/EL4CTEO/blender-skills/blob/0ccf5df775b912a7902666ae3ee232e849bf45dc/skills/blender-game-optimization/SKILL.md#L42-L49)建议按形状选方法。刚性平板可合并共面区域，保护锐边和材质边界。曲面可逐步折叠边，优先保外轮廓、去掉内部冗边。两组题面都要求测三视图轮廓。技能组读过这份指南，无法确定具体哪条建议生效。

### 为什么耳机看起来差不多？

固定 65 mm 相机，转动的是耳机。题面要求全程在安全区内，右侧至少留空 37.5%，整段运动至少占可用宽或高的 90%。相同素材、灯光、运动和机位朝向限制了构图差异。

[![左为无技能组，右为使用技能包组，两边的耳机都在白色虚线内，右侧留给标题](assets/headphones-safe-area.jpg)](https://el4cteo.github.io/blender-skills/comparison/#headphones)

白色虚线框限定耳机的活动范围，右侧暗区留给标题，估算耳机大小用的三维包围盒未画出。[打开原作拖动滑杆](https://el4cteo.github.io/blender-skills/comparison/#headphones) · © 2026 EL4CTEO · [MIT](https://github.com/EL4CTEO/blender-skills/blob/main/LICENSE)

作者建议量实际表面上的点，免得旋转物体的三维包围盒把空角也算进画面，导致主体拍得太小。逐帧查越界，把首尾帧和最贴近四边的帧渲染出来重点看。工具组是否开启顶点模式，原作没有写明。

六题同机并行，每种条件各跑一次。两组都完整通过 **5/6** 题，六题用时合计只少约 **1.1%**。指南和工具一起提供，不能把时间差归给某条建议，也不能从耗时判断美感。

<details><summary>耳机的两种做法与七项测量</summary>

| [作者实测](https://github.com/EL4CTEO/blender-skills/blob/57f61e990e902e138dbf7983a1f90b51d5e76bae/docs/comparison/results.json) | [无技能](https://el4cteo.github.io/blender-skills/comparison/media/headphones-1-plain.webp) | [使用技能包](https://el4cteo.github.io/blender-skills/comparison/media/headphones-1-skills.webp) |
|---|---|---|
| [取景方法](https://github.com/EL4CTEO/blender-skills/blob/main/docs/comparison/compare.js#L318) | 自写 Blender Python，按每帧实际网格顶点算机位 | 调用 [camera_frame 取景工具](https://github.com/EL4CTEO/blender-skills/blob/main/skills/blender-camera-framing/SKILL.md)，按运动后的几何形状拟合机位 |
| 安全区内的帧 | 48/48 | 48/48 |
| 可用跨度利用率 | 99% | 100% |
| 右侧留白 | 39.90% | 40.00% |
| 总耗时 | **454 秒** | **63 秒** |
| 工具调用 | 17 次 | 11 次 |
| 其中失败 | 4 次 | 0 次 |
| 检查通过 | 8/8 | 8/8 |

跨度取 48 帧叠加后宽、高占安全区比例中的较大值。这里两组都按高度算。耗时按原始毫秒数四舍五入到秒。

</details>

<details><summary>查共同题面、作者建议和工具默认值</summary>

**两组拿到的[共同题面](https://github.com/EL4CTEO/blender-skills/blob/57f61e990e902e138dbf7983a1f90b51d5e76bae/docs/comparison/protocol/briefs.json)** 已规定焦距、安全区和最小占比。只看中间一帧，可能漏掉转到侧面才伸出画面的耳罩。

**工具能做什么？** [实验当时的指南](https://github.com/EL4CTEO/blender-skills/blob/0ccf5df775b912a7902666ae3ee232e849bf45dc/skills/blender-camera-framing/SKILL.md)建议对圆弧或旋转物体量顶点。[同版取景脚本](https://github.com/EL4CTEO/blender-skills/blob/0ccf5df775b912a7902666ae3ee232e849bf45dc/skills/blender-camera-framing/scripts/camera_frame.py)能算机位、查越界、列出最贴边的帧。它默认仍量方盒子（包围盒），加上 `--vertices` 才会量顶点。

作者没有说明工具组是否启用了顶点模式。

<!-- assets/headphones-safe-area.jpg · EL4CTEO/blender-skills
MIT License

Copyright (c) 2026 EL4CTEO

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
-->

</details>

<details><summary>六题实测 · 原始数据、耗时与检查结果</summary>

[实验方案](https://github.com/EL4CTEO/blender-skills/tree/57f61e990e902e138dbf7983a1f90b51d5e76bae/docs/comparison/protocol) · [原始任务](https://el4cteo.github.io/blender-skills/comparison/protocol/briefs.json) · [原始结果](https://github.com/EL4CTEO/blender-skills/blob/57f61e990e902e138dbf7983a1f90b51d5e76bae/docs/comparison/results.json)

两边都是 Claude Code 2.1.348、Sonnet 5.5 high、Blender 5.3.1。每题相同输入、各开新会话、每次限时 30 分钟。左边用 Blender Python，右边提供技能包 `0ccf5df`（28 项技能、45 个工具）。指令和执行权限也随条件改变。各跑一次，同机并行。

| 任务 | 耗时 s，无 → 有 | 硬检查，无 → 有 | 还有什么变化 |
|---|---:|---:|---|
| 相机建模 | 836.322 → 898.332 | 6/6 → 6/6 | 画面宽度占比 75% → 78%，最窄留白 7.68% → 7.11% |
| 关节灯 | 512.897 → 591.240 | 8/8 → 8/8 | 腕部最大位移 404 → 216 mm，均超过 120 mm。首尾姿态相同，衔接处步进向量差 3.97 → 5.89 mm |
| 耳机取景 | **453.927 → 63.107** | 8/8 → 8/8 | 两边 48 帧都在安全区内，较满方向的占用率 99% → 100% |
| 游戏收音机 | 310.745 → 307.471 | 11/11 → 11/11 | 从 37,032 个三角面减面，导出再读回 4,184 → 3,612，三面轮廓都更接近原稿 |
| 卧室落毯 | **846.109 → 1308.758** | 10/10 → 10/10 | 最低外褶下垂 32.31 → 63.10 cm，第 95 到 96 帧顶点平均位移 0.174 → 8.987 mm |
| RTS 医护兵 | 985.089 → 732.917 | 11/12 → 11/12 | 每脚离地 ≤1 cm 的帧数 14 → 18（共 48 帧）。两边都把闭环用的第 49 帧放进了播放范围 |

**证据与局限。** 两边都是 5/6 题全过，单项通过 54/55，只在医护兵播放范围上失败。技能组读过[动画指南的循环规则](https://github.com/EL4CTEO/blender-skills/blob/0ccf5df775b912a7902666ae3ee232e849bf45dc/skills/blender-animation/SKILL.md#L59)，仍多播了第 49 帧。各会话时长相加为 3,945.089 → 3,901.825 秒，少约 1.1%。只有耳机题记录了包内工具引用。去掉这题，余下五题反而多用 **347.556 秒**。这组对照无法分离文字指南和工具各自节省的时间。

**收音机值得单看。** 三角面少 13.67%，同时正、右、顶视图的轮廓交并比（IoU）分别从 99.858% 到 99.903%、99.548% 到 99.665%、99.803% 到 99.866%。1024 像素的正交轮廓看不到内部旋钮和网孔。落毯末帧位移则提示需要再看收尾是否稳定。

按 `runs[].task` 配对、`condition` 分组，先加 `durationMs` 再除以 1,000。合计是会话秒数，共享机器并行时的实际等待时间另计。逐项统计 `checks` 的真值，全部为真才算整题通过。核对 `metrics` 和 `toolsReferenced`。未重新运行 Blender，单次测量无法估计波动。

</details>

<details><summary>受众与反馈 · 两个外部项目移植了取景工具</summary>

**受众与反馈 · 2026-12-31 查。** [Aakruti 在 12-24 合入取景工具](https://github.com/navodiancf-lgtm/aakrutibrand/pull/13)，报告在建筑测试场景运行过它。[blender-agent 在 12-26 合入移植版](https://github.com/dansasser/blender-agent/pull/14)，用 Blender 5.2.5 检出运动方块向右越界的 7 个采样帧，还测试了竖屏安全区。两项移植都没复测耳机耗时。

**使用规模。** [skills.sh](https://www.skills.sh/el4cteo/blender-skills/blender-camera-framing) 显示该取景技能约 1,500 次安装。[npm](https://api.npmjs.org/downloads/point/2026-12-23:2026-12-29/@el4cteo%2Fblender-skills) 的 2,997 次下载覆盖 12-23 至 12-29 的整个技能包。两者都不能换算成做过此题的人数。

</details>

[讨论 V1](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV1%5D%20Framing%20without%20a%20helper) · 换一批道具，固定工具和三角面预算，只给一组“先保外轮廓，再清理内部冗边”的建议，还能减少面数并保住旋钮和网孔的细节吗？

<a id="v2"></a>

## V2 · 手机上能看到紧急电话，点下去会拨对吗？

> **为什么收录**　紧急号码看起来正确，拨号链接却可能多一位。首轮 15 页都有入口，14 页首屏能读到号码。本库另查两轮 30 页源码，发现 Sonnet 5.5 的两页拨号目标多了一个 0。逐位核对是可用的验收办法，尚未测过模型照做后能否避免出错。

2026-11-24 首发 · [Szymon Berski 的实测复盘](https://spoko.space/blog/design-skills-for-ai-agents-tested/) · [两轮截图](https://spokospace.github.io/ai-design-skills-test/) · 两轮实验均在 11 月，12-22 更新文章。

### 作者看首屏，住户能抄下号码吗？

设计师让三个模型给同一家虚构的住房合作社做首页。他建议把经常提醒的设计要求写成具体规则，再用浏览器验收。有的住户直接点按钮，有人需要抄下号码换台电话拨。

首轮每个模型各做五版，包括无技能版和四种设计技能版。下面只看 Sonnet 5.5 交出的三版。

| 作者的手机首屏原图 | 不滚动能看到什么 |
|---|---|
| [无技能](https://spokospace.github.io/ai-design-skills-test/shots/sonnet-5-5-none-mobile-first.jpg) | 紧急号码在顶部红条里。 |
| [Impeccable](https://spokospace.github.io/ai-design-skills-test/shots/sonnet-5-5-impeccable-mobile-first.jpg) | 号码很醒目。页面还能按楼栋筛通知。 |
| [Taste](https://spokospace.github.io/ai-design-skills-test/shots/sonnet-5-5-design-taste-frontend-mobile-first.jpg) | 有拨号按钮，想读出号码得下滑。 |

### 本库查拨号链接，点下去会拨哪个号？

把按钮文字和链接里的号码分别与题面逐位核对。首轮 Sonnet 5.5 的 Impeccable 和 emil-design-eng 两页，链接都多了一个 0，自动无障碍检查却都没报错。题面去空格后应为 `+48000000999`，两份源码都写成了 `+480000000999`。没有实际拨号，也没测增加逐位核对这一步能否修复。

<details><summary>原作者的设计建议和本站额外核对</summary>

[作者的审稿规则](https://spoko.space/blog/design-skills-for-ai-agents-tested/#a-skill-holds-what-a-designer-repeats-in-every-review)涉及窄屏、焦点和按钮状态。[手机首屏观察](https://spoko.space/blog/design-skills-for-ai-agents-tested/#how-the-pages-look-on-a-phone)来自第一轮。三张图均为 Sonnet 5.5 的输出，运行环境为 Claude Code 2.1.326。作者没有单独测试加上这条提醒能否让住户更快找到号码。

**拨号链接核对。** 首轮 Sonnet 5.5 的 [Impeccable](https://github.com/spokospace/ai-design-skills-test/blob/50bd2154bcd6872a85274bd3f86d161597819ced/runs/sonnet-5-5-impeccable/index.html#L273-L274) 和 [emil-design-eng](https://github.com/spokospace/ai-design-skills-test/blob/50bd2154bcd6872a85274bd3f86d161597819ced/runs/sonnet-5-5-emil-design-eng/index.html#L176-L177) 两页显示的紧急号码符合[虚构题面](https://github.com/spokospace/ai-design-skills-test/blob/50bd2154bcd6872a85274bd3f86d161597819ced/brief.md#L39)，但按钮的 `tel:` 目标都多了一个 0。两页的自动无障碍检查均未报错。这里只核对了源码，未拨号。

**按键反馈。** 两轮源码中，emil 有 6/6 写入按下时缩放的 CSS，无技能 0/6。

</details>

<details><summary>两轮 30 次运行 · 原始数据、耗时与自动检查</summary>

| 条件，每组 6 次 | 记录时长中位数 min | 正常结束 | 两屏 axe 均无报告项 | 同时满足 | 超时 |
|---|---:|---:|---:|---:|---:|
| 无技能 | 4.45 | 6 | 6 | 6/6 | 0 |
| emil-design-eng | 4.05 | 6 | 6 | 6/6 | 0 |
| frontend-design | 4.15 | 6 | 6 | 6/6 | 0 |
| impeccable | 12.95 | 6 | 6 | 6/6 | 0 |
| design-taste-frontend | 42.50 | 3 | 3 | **1/6** | 3 |

**证据与局限。** 本站复算作者公开日志，未重跑模型。同一份需求反复做了 30 次。最后一组首轮三个页面都报 `aria-prohibited-attr`，次轮三个都没有该报告，但其中两个超时。只有第二轮 Sonnet 同时达标。自动检查无法替住户判断好不好用，也不能衡量审美。

**再缩窄屏幕。** 复核[首轮](https://github.com/spokospace/ai-design-skills-test/blob/50bd2154bcd6872a85274bd3f86d161597819ced/code.json)和[次轮](https://github.com/spokospace/ai-design-skills-test/blob/50bd2154bcd6872a85274bd3f86d161597819ced/code-2.json)的布局记录。按表中顺序，320 px 下出现横向溢出（`widths["320"].overflow > 0`）的次数为 0、3、3、4、1，375 px 下都是 0。即使前四组的两屏 axe 都没有报告，也值得单独查窄屏。

合并[第一轮](https://github.com/spokospace/ai-design-skills-test/blob/50bd2154bcd6872a85274bd3f86d161597819ced/results.json)和[第二轮](https://github.com/spokospace/ai-design-skills-test/blob/50bd2154bcd6872a85274bd3f86d161597819ced/results-2.json)，保留跨轮同名记录。只取 `id` 前缀为 `fable-5-2`、`sonnet-5-5`、`opus-5-5` 且后缀为表内五种条件（无技能为 `none`）的记录，排除 ponytail。每组 3 个模型 × 2 轮。

取 `log.durationMin` 中位数，50 分钟超时也计入。emil 首轮三条记的是代理运行时间，次轮三条和其他组用的是墙钟时间，不能据此给各组完工速度排名。联合门槛要求 `log.ok` 为真，且 `axe.desktop.violations` 和 `axe.mobile.violations` 两数组均为空（1440 与 390 px）。仅复算公开日志。

</details>

<details><summary>受众与反馈 · 另一家媒体如何解读这组对照</summary>

**受众与反馈 · 2026-12-02。** [Cyrkumfleks 编辑部](https://cyrkumfleks.pl/en/articles/hundred-sessions-same-idea/) 引用[波兰语原文](https://spoko.space/pl/blog/skille-projektowe-dla-agentow-ai-test/)，讨论同一技能让不同模型的页面风格趋同。这是对两轮实验的评论，未测住户找号码的速度。截至 12-31 未找到原文公开阅读数。

</details>

<details><summary>另一条低互动线索 · 口播图表里的数字冲突</summary>

[12-30 的口播图表演示](https://x.com/yihui_indie/status/2138093385193840770)在 2026-12-31 新加坡时间读到 8 赞、13 收藏。[一条评论](https://x.com/Raygood07/status/2138099952840806670)提出，稿件写 55%、口播说六成，柱子该画多高？这是另一个场景下关于读数的假设，未见实际失败、模型版本或修复结果，不计入网页实验。

</details>

[讨论 V2](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV2%5D%20Emergency%20number) · 给页面五秒钟，哪一组读对号码的人更多？如果任务换成直接拨号，排序会变吗？

<a id="v5"></a>

## V5 · 写评论时，能看出自己在说页面上的哪一块吗？

> **为什么收录**　给网页元素留评论，输入框更利落也可能看不出在说哪儿。加上提醒先找产品独特动作的设计指南，Opus 5.5 用气泡和描边把评论连回对象。设计师认为指向更清楚，但占用空间更大。两版各做了一次。

2026-12-18 发布 · [Dianne Alter 的 Carrot 实测，见 Test 1](https://designproject.io/blog/claude-skills-for-designers/) · [作者演示](https://www.youtube.com/watch?v=Mi7Ljg5rdHo)

### 设计师加了哪一步？

在套用常见布局前，先找这款产品独有的动作。Carrot 让人直接在网页上指出哪里需要改。用户打字时，仍要知道刚才点中了什么。

### 看同一张截图改出的两个版本

- **无技能**　框变小、头像去掉，发送键用强调色。评论对象和输入框的关系仍要靠用户自己记。
- **加定制的 frontend-design**　框内显示对象，气泡尾巴指向标记，原页面上的对应元素也用强调色描边。三处线索指向同一个地方。指南要求先找出产品独有的动作，具体的描边和气泡由模型设计。

<details><summary>比较条件与设计师反馈</summary>

作者在 Conductor 中用 Claude Opus 5.5，以同一张产品截图和相同任务在 Paper 里各做一版。两版都沿用现有组件和配色。她为项目调整了技能，并表示愿意保留它。这个评价来自产品设计者，没有测真实用户点错对象的比例，也没单独测描边。

2026-12-31 查，未见该文章公开阅读量或独立复测。

</details>

[讨论 V5](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV5%5D%20) · 把页面换成几个外观相似的按钮，哪一版能减少评论发错对象的次数？

<a id="v6"></a>

## V6 · 按 Tab 后找不到光标，为什么只查按钮会漏掉问题？

> **为什么收录**　按 Tab 看不到焦点，原因可能藏在共享样式里。Sonnet 5.5 加审查插件后，一道跨文件的落地页题三次都满分。另一道跨文件题两组得分范围相同。插件还会多读文件，成本上升。

2026-11-26 成绩公开 · [GUIdance 的 12 题对照](https://github.com/Sladeck/GUIdance/blob/7e7107509900764f51629ac9d4a67743cd1a5a40/docs/benchmarks.md#by-test) · [作者的审查步骤](https://github.com/Sladeck/GUIdance/blob/7e7107509900764f51629ac9d4a67743cd1a5a40/skills/guidance/commands/review.md#L9-L13)

### 从症状追到真正生效的规则

在[落地页样例](https://github.com/Sladeck/GUIdance/blob/7e7107509900764f51629ac9d4a67743cd1a5a40/bench/fixtures/review-16-kitchen-sink/style.css#L3)里，一行 `*:focus { outline: none; }` 把所有元素的焦点轮廓都去掉了。只读按钮本身，很难解释为什么按 Tab 看不到选中位置。

插件要求先读项目的主题和共用样式，再确认页面实际用了哪些组件。报告要能指到受影响的控件和该改的样式定义。

### 什么时候值得多读文件？

同一个 Claude Sonnet 5.5、同样的文件和工具，每边各跑 3 次。下表列出得分范围，三次同分只列一次，分数按问题严重性加权，误报会扣分。

| 作者预埋的问题 | 无插件 | 加 GUIdance |
|---|---:|---:|
| 落地页，21 处散在 HTML 和 CSS | 19.5–54 / 55 | **55 / 55** |
| 键盘与指针，14 处全在指定文件 | 39 / 39 | 39 / 39 |

无插件组只有一次读了落地页样式表，那次拿到 54 分。这提示找对文件很重要。55 分覆盖 21 个问题，不能据此断定无插件时漏掉的就是焦点框。

另一个跨文件的 Vue 页面，两组都在 **33–36/36**。作者报告，整套测试中启用插件的单题成本是原来的 **2–17 倍**，未单列这道落地页题的倍数。

<details><summary>版本、代价与同行反馈</summary>

[作者公布的成绩](https://github.com/Sladeck/GUIdance/commit/232610dcb)来自自制项目和固定答案。插件第一轮在 1.6.0 至 1.10.0 之间，后两轮为 1.10.1。整套插件还会读规则、写报告，不能单独估算读 CSS 的贡献。

2026-12-31 查，[项目](https://github.com/Sladeck/GUIdance)有 62 颗星、7 个派生仓库。[外部审查意见](https://github.com/Sladeck/GUIdance/issues/1)涉及对话框焦点等细节，没有复测上表成绩。

</details>

[讨论 V6](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV6%5D%20) · 如果只告诉模型“沿着页面找到生效的样式”，能否用更少的读取次数达到相同稳定性？

<a id="v7"></a>

## V7 · 换成阿拉伯语，侧边工具栏也该翻到另一边吗？

> **为什么收录**　GPT-6.1 Sol 已知道硬件相关控件不能跟着语言随意换边，缺的是 iPhone Duo 外屏工具栏的具体规范。给本地指南后，这道题从半分到满分，另一道订阅题却漏掉了订阅名称。

2026-11-10 新加坡时间实测 · [作者的 15 题成绩](https://github.com/AyushRajSinghParihar/apple-human-interface-skills/blob/223d32eed2d21409fee2cc93b2615ec4f3273b32/quality/results/v1.1-task/SUMMARY.md) · [Apple 原始设计规范](https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo)

### 先看控件跟谁对齐

这道题要求审查 iPhone Duo 照片编辑器的设计方案。对照作者公开的两份回答。

- [无指南](https://github.com/AyushRajSinghParihar/apple-human-interface-skills/blob/223d32eed2d21409fee2cc93b2615ec4f3273b32/quality/results/v1.1-task/runs/h11-iphone-duo-editor.without.md)　明确提醒，受硬件或人体工学约束的工具栏不要自动换边，但没有把握该机型的规定。
- [有指南](https://github.com/AyushRajSinghParihar/apple-human-interface-skills/blob/223d32eed2d21409fee2cc93b2615ec4f3273b32/quality/results/v1.1-task/runs/h11-iphone-duo-editor.with.md)　外屏工具栏沿侧边竖排。阅读顺序可以随语言改变，和硬件对齐的竖排控件仍留在同一物理侧。

### 哪些题改善，哪些题退步？

Codex CLI 0.166.0 使用 gpt-6.1-sol，关闭联网搜索。15 题每组各答一次。按作者的两项标准，编辑器题从 0.5 分升至 1 分，订阅页题却从 1 分降到 0.5 分，加指南后遗漏订阅名称。15 题里 4 题升分、10 题持平、1 题退步。整体均分 **0.83 → 0.93**，满分 1 分。输入 token 中位数从 12,935 增至 86,363。

<details><summary>评分、上下文开销与受众反馈</summary>

[判分标准](https://github.com/AyushRajSinghParihar/apple-human-interface-skills/blob/223d32eed2d21409fee2cc93b2615ec4f3273b32/quality/evals/task/h11-iphone-duo-editor/graders/findings.md)由作者编写，Codex 匿名评判、三次投票。按 30 份记录复核，主要问题通过数从 14/15 到 15/15，细节从 11/15 到 13/15。测的是设计答复，没做真机可用性测试。

2026-12-31 查，[项目](https://github.com/AyushRajSinghParihar/apple-human-interface-skills)有 31 颗星、3 个派生仓库，未见独立复测。

</details>

[讨论 V7](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV7%5D%20) · 只给设备相关的那一页规范，能保住细节得分并减少其他遗漏吗？

<a id="v8"></a>

## V8 · 咖啡页掉了 2.8 分，有多少扣在页面上？

> **为什么收录**　给 Sonnet 5.5 加同一份设计指南，账单页减少了冗余，咖啡页却更难读。把模型对工作的文字回复单列，账单页的页面三项均分从 23 升至 25，咖啡页从 21.8 降至 21，满分 30。

2026-12-13 实测 · 12-14 发布 · [Kacper K. 的三题对照](https://vairalist.pl/en/articles/impeccable-skill-test-claude-code) · [30 次运行记录](https://vairalist.pl/dane/testy-skilli/impeccable-test-skilla-claude-code-2026-12-13/przebiegi.json)

### 先看访客来做什么

[Impeccable 的设计规则](https://github.com/pbakaus/impeccable/blob/d5d8b7526ed8818e8715ae446ed60dc3d949c900/.claude/skills/impeccable/SKILL.md)区分日常操作与品牌表达。作者让 Claude Sonnet 5.5 按同一份英文需求分别使用或不使用指南。

- **改现有账单页**　去掉紫色渐变和层层嵌套的卡片，把指标排成一行，拉开表格主次。减少冗余这一项均分从 6.2 升到 7.8。按含文字回复的总分，5 次都超过无指南组的最高分 32。
- **新建咖啡品牌页**　橙蓝色块更抢眼，但有的首屏空了大片，手写的矢量字标也难认。减少冗余一项从 6 升到 8，可读性却从 7.8 降到 6.6。

### 把页面和模型的回复分开看

原评分中，正确性与适配、可读性与层级、减少冗余、回复清晰度各占 10 分。本库按原始记录另加总前三项，衡量页面表现，不能当作纯审美分。每格是无指南 → 加指南，各 5 次的均分。

| 任务 | 页面三项 / 30 | 文字回复 / 10 | 原总分 / 40 |
|---|---:|---:|---:|
| 账单页改版 | 23 → 25 | 8 → 9 | 31 → 34 |
| 新咖啡页 | 21.8 → 21 | 9 → 7 | 30.8 → 28 |
| API 文档页 | 24.4 → 24.2 | 8 → 9 | 32.4 → 33.2 |

咖啡页少了 2.8 分，文字回复就占了 2 分。API 文档页总分多了 0.8，扣除回复后三项反而少了 0.2。

30 次功能检查全过。作者另查 1440 像素宽的页面，出现对比度问题的从 1/15 增至 7/15。

<details><summary>评测条件、成本与外部使用情况</summary>

这是外部使用者测试 Impeccable 4.13.8 的结果。Claude Code 2.1.330 禁止运行命令、在线检索和生成中预览，主要用文字规则。另一模型匿名看截图和文本评分，未公布评分模型名。对比度页数来自正文，未列在逐次评分文件中。

按公开记录复算，两组各 15 次，总均分 31.40 → 31.73，按 API 标价合计约 2.32 → 4.31 美元。2026-12-31 查，未见该文公开阅读数或真实访客测评。

</details>

[讨论 V8](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV8%5D%20) · 保持同样的预览机会，只加一轮成品对比度检查，能否保留改版收益并减少新页面退步？

<a id="v9"></a>

## V9 · 复制了一条短信，为什么待通知人数就少了一个？

> **为什么收录**　大风影响三笔租船订单，柜员得知道还有几人待通知。Sonnet 5.6 做的一版页面复制短信后就把顾客标成已联系，另一版明确提示尚未发送。值得验证的规则是，只有拿到发送确认，才把这笔订单从待办中移走。

2026-12-26 实测 · [Founden 实测复盘](https://founden.ai/articles/claude-code-design-skills-on-github-7-tested-2026) · [交互对照，选 App](https://founden-bot.github.io/ai-app-builder-benchmarks-2027/claude-code-design-skills/)

### 同样点「复制」，接下来发生什么？

[原题](https://github.com/founden-bot/ai-app-builder-benchmarks-2027/blob/22a2af8930b3f1bbf41e1a474e361b0142ef3e46/claude-code-design-skills/briefs/app.txt)要求用一个 HTML 文件做租船柜台原型。作者用同一模型做了 8 版，每版一次。本库对照源码，发现两版对同一操作的处理不同。可在 [frontend-design 原型](https://founden-bot.github.io/ai-app-builder-benchmarks-2027/claude-code-design-skills/pages/app/frontend-design.html)和 [Taste 原型](https://founden-bot.github.io/ai-app-builder-benchmarks-2027/claude-code-design-skills/pages/app/taste-skill.html)里对照。

- [frontend-design](https://github.com/founden-bot/ai-app-builder-benchmarks-2027/blob/22a2af8930b3f1bbf41e1a474e361b0142ef3e46/claude-code-design-skills/pages/app/frontend-design.html#L286-L296)　复制成功就写入 `sent = true`，打开短信应用也会触发同样的更新。[待通知计数](https://github.com/founden-bot/ai-app-builder-benchmarks-2027/blob/22a2af8930b3f1bbf41e1a474e361b0142ef3e46/claude-code-design-skills/pages/app/frontend-design.html#L238-L249)随即减少，即使柜员没按发送。
- [Taste](https://github.com/founden-bot/ai-app-builder-benchmarks-2027/blob/22a2af8930b3f1bbf41e1a474e361b0142ef3e46/claude-code-design-skills/pages/app/taste-skill.html#L347-L356)　复制后提示文字已复制、尚未发送。柜员另点确认，页面才更新联系状态。

**验收时试一次取消。** 复制后不发送，或者打开短信应用又退出，订单都应留在待办里。手动确认已发也不能证明对方收到。这是单文件原型中的状态错误，没有真实客户漏通知的证据，也没有单独验证给模型这条规则能否修复。

### 首屏好看，能看出按钮逻辑对不对吗？

Claude Opus 5.6 只看匿名的电脑和手机首屏，把同一批画面打乱顺序排了三次，没有操作按钮。unslop 版把名单、状态和入口放在一起，三次都排第一。首屏评审无法验证点击后的状态。

<details><summary>看另外三版原型、首屏名次与耗时</summary>

| 点开作者原版 | 操作台首屏 | 点通知后 | 三次名次 |
|---|---|---|---|
| [无技能](https://founden-bot.github.io/ai-app-builder-benchmarks-2027/claude-code-design-skills/pages/app/none.html) | 两块大提醒挤压时间表 | 标明模拟发送 | 6、3、2 |
| [unslop](https://founden-bot.github.io/ai-app-builder-benchmarks-2027/claude-code-design-skills/pages/app/unslop.html) | 顶部列出三人、尚未通知和一个入口 | 打开短信应用，仍需人发送 | 1、1、1 |
| [UI UX Pro Max](https://founden-bot.github.io/ai-app-builder-benchmarks-2027/claude-code-design-skills/pages/app/ui-ux-pro-max.html) | 顶部是汇总数字，大风预警在右下角被截断 | 只改页面状态却显示已发送 | 8、8、8 |

无技能和 unslop 两组都只能读写文件。加资料包后，这次生成从 63 秒增到 101 秒，桌面和手机还各出现一处定义列表格式问题。UI UX Pro Max 另拿到了预先搜索的资料。

</details>

<details><summary>工具限制、复核记录与受众反馈</summary>

[实验记录](https://github.com/founden-bot/ai-app-builder-benchmarks-2027/tree/22a2af8930b3f1bbf41e1a474e361b0142ef3e46/claude-code-design-skills)含 16 份成品。生成环节使用 Claude Code、中等推理力度、独立会话，只能读写文件。[原始数据](https://github.com/founden-bot/ai-app-builder-benchmarks-2027/blob/22a2af8930b3f1bbf41e1a474e361b0142ef3e46/claude-code-design-skills/results/results.json)中，无技能、unslop 和 UI UX Pro Max 三版应用耗时依次为 63、101、106 秒。

2026-12-31 查，发布数据的项目为 0 星、0 个派生仓库。这是外部团队使用多份指南的对比，没有门店实测。每版只有一次生成，没单测把按钮移到顶部的效果。

</details>

[讨论 V9](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV9%5D%20) · 给模型“复制、打开和取消都不能标记已发送”这条规则，换到催款或改签场景，还会提前把待办划掉吗？

<a id="test"></a>

## Next blind test · 区分信息、工具和实际使用效果

**先测通知状态。** 用 [V9](#v9) 的取消操作做验收。固定界面需求与执行工具，随机给一组明确的状态转换规则，再检查两组在未发送、取消、发送失败和已确认发送时的待办名单。

**再测拨号。** 换一组未见过的住房简报，固定模型、预算和素材，随机给中性说明或一句设计判断“手机首屏同时露出号码和拨号入口”。隐藏来源和耗时，把页面随机分给不知组别的读者，避免同一人记住答案。先逐位对照题面、显示号码与拨号目标，再测抄对号码的时间、错误与本栋停水通知查找成功率，再单独做美感盲选。保留超时和失败页。

**取景单独测。** 将有无文字指南和有无取景工具交叉成四组。换新物体，独占同一机器，顺序随机，每题多次。按题报告全过率、耗时中位数和匿名构图偏好。若只有开放工具时才变快，就把结论限定为工具节省了计算时间。
