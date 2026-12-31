# Visual design · 视觉设计

[← All cases](README.md) · [Blender](#v1) · [网页](#v2) · [角色待机](#v3) · [水面](#v4) · [盲测方案](#test)

<a id="v1"></a>

## V1 · 模型已经会量耳机轮廓，取景工具还省了什么？

> **为什么收录**　给旋转的耳机取景，作者建议量表面顶点，避免把方盒子的空角也算进画面。Sonnet 5.5 不加技能就会自己写代码这样算。两组都合格，技能包加现成工具这次省了约 391 秒，省下的可能是写代码和调试的时间。

2026-12-15 实测 · [EL4CTEO 的耳机交互对照](https://el4cteo.github.io/blender-skills/comparison/#headphones) · [作者主页](https://el4cteo.github.io/) · [作者项目](https://github.com/EL4CTEO/blender-skills) · [六题总览](https://el4cteo.github.io/blender-skills/comparison/)

### 怎样拍得够大，又不让耳罩出界？

1. **先看题目。** 65 mm 相机固定，画面右侧至少留 37.5% 放标题。耳机转动的 48 帧都要在安全区内，整段运动占用的宽或高至少达到安全区对应尺寸的 90%。
2. **再量轮廓。** 用方盒子估算，空角可能让相机退得太远。作者建议按耳机表面的点逐帧查越界，把全程轮廓叠起来检查大小。
3. **最后看贴边帧。** 渲染最靠近上、下、左、右边界的几帧和首尾帧细看。只看中间一帧，可能漏掉转到侧面才伸出去的耳罩。

### 两边都拍进去了，差在哪？

[![左为无技能组，右为使用技能包组，两边的耳机都在白色虚线内，右侧留给标题](assets/headphones-safe-area.jpg)](https://el4cteo.github.io/blender-skills/comparison/#headphones)

白色虚线框限定耳机的活动范围，右侧暗区留给标题，估算耳机大小用的三维包围盒未画出。[打开原作拖动滑杆](https://el4cteo.github.io/blender-skills/comparison/#headphones) · © 2026 EL4CTEO · [MIT](https://github.com/EL4CTEO/blender-skills/blob/main/LICENSE)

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

素材、灯光、运动和相机朝向都固定，两张图自然很像。跨度取 48 帧叠加后宽、高占安全区比例中的较大值。这里两组都按高度算。耗时按原始毫秒数四舍五入到秒。

### 合看六题，还省多少时间？

在 Claude Code 里，同一模型做六题，每种条件各跑一次。两组都完整通过 5/6 题。技能组在其余五题上合计反而多用约 348 秒，六题总耗时只少了约 1.1%。这次没单测文字建议和工具各自的贡献。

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

**证据与局限。** 两边都是 5/6 题全过，单项通过 54/55，只在医护兵播放范围上失败。各会话时长相加为 3,945.089 → 3,901.825 秒，少约 1.1%。只有耳机题记录了包内工具引用。去掉这题，余下五题反而多用 **347.556 秒**。这组对照无法分离文字指南和工具各自节省的时间。

**[看造型差异 · 35 mm 旁轴相机](https://el4cteo.github.io/blender-skills/comparison/#camera)**　同题从零建模，两边都过了 6 项检查。无技能组的取景窗更易辨认，技能组的镜头更突出，高光却淡化了取景窗边缘。单次结果难判断审美优劣。

**收音机值得单看。** 三角面少 13.67%，同时正、右、顶视图的轮廓交并比（IoU）分别从 99.858% 到 99.903%、99.548% 到 99.665%、99.803% 到 99.866%。1024 像素的正交轮廓看不到内部旋钮和网孔。落毯末帧位移则提示需要再看收尾是否稳定。

按 `runs[].task` 配对、`condition` 分组，先加 `durationMs` 再除以 1,000。合计是会话秒数，共享机器并行时的实际等待时间另计。逐项统计 `checks` 的真值，全部为真才算整题通过。核对 `metrics` 和 `toolsReferenced`。未重新运行 Blender，单次测量无法估计波动。

</details>

<details><summary>受众与反馈 · 两个外部项目移植了取景工具</summary>

**受众与反馈 · 2026-12-31 查。** [Aakruti 在 12-24 合入取景工具](https://github.com/navodiancf-lgtm/aakrutibrand/pull/13)，报告在建筑测试场景运行过它。[blender-agent 在 12-26 合入移植版](https://github.com/dansasser/blender-agent/pull/14)，用 Blender 5.2.5 检出运动方块向右越界的 7 个采样帧，还测试了竖屏安全区。两项移植都没复测耳机耗时。

**使用规模。** [skills.sh](https://www.skills.sh/el4cteo/blender-skills/blender-camera-framing) 显示该取景技能约 1,500 次安装。[npm](https://api.npmjs.org/downloads/point/2026-12-23:2026-12-29/@el4cteo%2Fblender-skills) 的 2,997 次下载覆盖 12-23 至 12-29 的整个技能包。两者都不能换算成做过此题的人数。

</details>

[讨论 V1](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV1%5D%20Framing%20without%20a%20helper) · 同一模型用同一工具，只给一组“旋转物体量顶点”的建议，能否减少主体拍得太小的次数，同时保证每帧都不出界？

<a id="v2"></a>

## V2 · 手机上能看到紧急电话，点下去会拨对吗？

> **为什么收录**　模型交付手机网页前，要分别核对紧急号码能否读到、按钮能否点击、链接能否拨对。作者首轮看到 15 页都有入口，只有 14 页能直接读到号码。本库另查两轮 30 页源码，发现两页显示正确，拨号链接却多了一个 0。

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

把按钮文字和链接里的号码分别与题面逐位核对。首轮 Sonnet 5.5 的 Impeccable 和 emil-design-eng 两页，链接都多了一个 0，自动无障碍检查却都没报错。这里只核对源码，未拨号。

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

取 `log.durationMin` 中位数，50 分钟超时也计入，不能解读为完工中位数。联合门槛要求 `log.ok` 为真，且 `axe.desktop.violations` 和 `axe.mobile.violations` 两数组均为空（1440 与 390 px）。仅复算公开日志。

</details>

<details><summary>受众与反馈 · 另一家媒体如何解读这组对照</summary>

**受众与反馈 · 2026-12-02。** [Cyrkumfleks 编辑部](https://cyrkumfleks.pl/en/articles/hundred-sessions-same-idea/) 引用[波兰语原文](https://spoko.space/pl/blog/skille-projektowe-dla-agentow-ai-test/)，讨论同一技能让不同模型的页面风格趋同。这是对两轮实验的评论，未测住户找号码的速度。截至 12-31 未找到原文公开阅读数。

</details>

<details><summary>另一条低互动线索 · 口播图表里的数字冲突</summary>

[12-30 的口播图表演示](https://x.com/yihui_indie/status/2138093385193840770)在 2026-12-31 新加坡时间读到 8 赞、13 收藏。[一条评论](https://x.com/Raygood07/status/2138099952840806670)提出，稿件写 55%、口播说六成，柱子该画多高？这是另一个场景下关于读数的假设，未见实际失败、模型版本或修复结果，不计入网页实验。

</details>

[讨论 V2](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV2%5D%20Emergency%20number) · 给页面五秒钟，哪一组读对号码的人更多？如果任务换成直接拨号，排序会变吗？

<a id="v3"></a>

## V3 · 角色一呼吸就变脸，哪些地方该动？

> **为什么收录**　每帧重画五官，角色一呼吸就可能变脸。可以把动作拆给模型和合成脚本，脸随头走、脚踩稳、围巾末梢慢半拍。改版后三个角色的身体下部都有更多像素动了，脸是否稳定还得逐帧看。

2026-12-29 三角色实测 · [作者记录的 11 种失败及修法](https://github.com/0x0funky/agent-sprite-forge/blob/256edaa4b401be93ebe910601af25c0a0df25a51/skills/generate2dsprite/references/living-idle.md#9-what-went-wrong-before) · [观看 v1.2.0 发布演示](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.2.0) · Codex CLI，具体绘图模型未注明。

### 看演示时盯住三个地方

1. **脸随头走。** 作者在[失败复盘](https://github.com/0x0funky/agent-sprite-forge/blob/256edaa4b401be93ebe910601af25c0a0df25a51/skills/generate2dsprite/references/living-idle.md#9-what-went-wrong-before)里写 “make the head a part”。把头单独做成部件，移动时沿用原脸。盯住脸上一个点，看它相对五官有没有漂移。
2. **脚踩稳。** 只固定着地且没被遮住的脚。另一条腿从前面经过时，别把后脚又盖到前面。
3. **围巾晚一点。** 根部跟着身体走，末梢稍后才跟上，避免所有部位像玩具一样同步晃动。

### 三个角色改完后，哪里动得更多？

战士和石巨人先由作者手工合成，再由脚本复用同批画稿。只有狼从头走完工具流程。

按身体下部发生变化的像素占比看，战士从 0% 到 82%，石巨人从 12% 到 80%，狼从 0% 到 87%。这项统计只看哪些位置动过，没测同一模型有无这份指南的差别。

<details><summary>验收方法、三个角色的数据与局限</summary>

[作者的验收步骤](https://github.com/0x0funky/agent-sprite-forge/blob/256edaa4b401be93ebe910601af25c0a0df25a51/skills/generate2dsprite/references/living-idle.md#7-look-at-it)先把新旧角色摆在一起，按游戏里的大小和速度看，再放大检查脚踝和围巾根部。战士和石巨人先用手工合成，再让脚本复用画稿。只有狼从头走完工具流程。

**改动前后。** [脚本](https://github.com/0x0funky/agent-sprite-forge/blob/256edaa4b401be93ebe910601af25c0a0df25a51/skills/generate2dsprite/scripts/living_idle.py#L886-L905)统计角色下部曾变化的像素位置占比。战士 0% → 82%，石巨人 12% → 80%，狼 0% → 87%。“下部”从首帧角色高度的 65% 处往下算，统计角色曾覆盖过的位置中，有多少在相邻帧间发生过变化，含尾帧到首帧。

**证据与局限。** 闪色也会抬高变化比例。三组分别用了 11、16、4 张图，未见统一的重绘预算，也缺同模型无指南基线。更值得让人盲看的是脸还闪不闪、脚会不会滑。

</details>

<details><summary>受众与反馈 · 区分新版脚本与旧版演示</summary>

**受众与反馈 · 2026-12-31 查。** 作者用自家游戏展示 46 个待机动作。[发布页两份演示附件](https://api.github.com/repos/0x0funky/agent-sprite-forge/releases/tags/v1.2.0)共下载 71 次（英文 37、中文 34）。12-30，[另一位贡献者提交了空帧修复](https://github.com/0x0funky/agent-sprite-forge/pull/81)，报告计量脚本遇到空白帧会崩溃，并补了测试。补丁尚未合入，未评价动作美感。

**旧版线索（2026-12-31 新加坡时间）。** [12-28 的 v1.1 多模型演示](https://x.com/0x0funky/status/2137405429261230520)有 368 赞、407 收藏。[一位创作者](https://x.com/ricardo1wd/status/2137563410405457979)也遇过变脸，只说打算试。这些互动属于旧帖，不能归给次日的待机方法。

</details>

[讨论 V3](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV3%5D%20Idle%20motion) · 固定画稿和重绘次数，只加入末梢延迟，盲评能辨出更自然的一版吗？同时记录闪脸与滑脚。

<a id="v4"></a>

## V4 · 水纹循环时，怎样让亮点不突然跳位？

> **为什么收录**　水纹回到起点时，亮点会突然跳位。开发者等一层完全淡出再重置，维护者在河流和熔岩里看到的跳闪减少。这条经验可用来考模型能否找准重置水纹的那一帧。

2026-12-27 提交 · [neobossa 的同屏对照与补丁 #24](https://github.com/0x0funky/agent-sprite-forge/pull/24) · 12-29 合入 · [v1.2.1 发布说明](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.2.1)

### 看第 1–2 秒桥下的亮点

- **左边，旧版。** 两层水纹已经错开滚动，但切换太突然，亮点仍会跳位。
- **右边，平滑模式。** 两层水纹交替淡入淡出。等一层完全透明才移回起点，此时另一层仍在流动。

[![neobossa 的同屏演示，左边默认水纹，右边开启平滑模式](https://raw.githubusercontent.com/neobossa/agent-sprite-forge/53ab1447649cb2d7e6f4bd71951ef730fe3a71e7/water-comparison.gif)](https://github.com/0x0funky/agent-sprite-forge/pull/24)

[neobossa 的同屏动图](https://github.com/0x0funky/agent-sprite-forge/pull/24) · 同一镜头，同一时刻。

### 怎样验证效果，又不改坏旧地图？

开启后，维护者另用自己的地图目测河流和熔岩，跳闪明显减少。关闭后，作者抽查 17 帧，与旧版逐像素一致。这是整项工程改动的结果，尚未拿它测试模型。

<details><summary>实现与对照条件 · 维护者复查与下游采纳</summary>

[着色器改动](https://github.com/0x0funky/agent-sprite-forge/blob/06979181cf99dcd1c3f9679b4e4b4bd3b8ee79f6/skills/generate2dmap/assets/top-page/shaders.js#L87-L122)还在相邻格间做平滑过渡、让水流靠岸减速，代价是增加纹理采样。两边流向相同，均用桌面 Chrome 以 20 fps 录制 6 秒。

**受众与反馈。** 同一位维护者 12-28 用[自己的地图](https://github.com/0x0funky/agent-sprite-forge/pull/24#issuecomment-8152089884)检查，12-29 又对比了[河流与熔岩](https://github.com/0x0funky/agent-sprite-forge/pull/24#issuecomment-8200255467)，认为跳闪明显减少。项目采纳为可选功能，默认关闭。[OhMyGame 在 12-30 同步了这项开关和 V3 的待机脚本](https://github.com/WhiteTowerAI/ohmygame-skills/pull/24)。这两项是同一次收录，未见下游实际开启平滑模式的记录。

**证据与局限。** 开启后的改善靠目测，未单测淡入淡出的效果，也未比较模型。

</details>

[讨论 V4](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV4%5D%20Water%20motion) · 只给模型故障录像和“透明时再回绕”的提示，能否在新地图上减少跳闪，同时守住帧耗预算？

<a id="test"></a>

## Next blind test · 把判断和工具拆开

**先测网页。** 换一组未见过的住房简报，固定模型、预算和素材，随机给中性说明或一句设计判断“手机首屏同时露出号码和拨号入口”。隐藏来源和耗时，把页面随机分给不知组别的读者，避免同一人记住答案。先测抄对号码的时间、错误与本栋停水通知查找成功率，再单独做美感盲选。保留超时和失败页。

**再测取景。** 将有无文字指南和有无取景工具交叉成四组。换新物体，独占同一机器，顺序随机，每题多次。按题报告全过率、耗时中位数和匿名构图偏好。若只有开放工具时才变快，就把结论限定为工具节省了计算时间。
