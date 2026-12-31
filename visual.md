# Visual design · 视觉设计

[← All cases](README.md) · [Blender](#v1) · [网页](#v2) · [角色待机](#v3) · [水面](#v4) · [盲测方案](#test)

<a id="v1"></a>

## V1 · Frame headphones in a minute

**2026-12-15 实测 · [EL4CTEO 的耳机交互对照](https://el4cteo.github.io/blender-skills/comparison/#headphones)** · [作者主页](https://el4cteo.github.io/) · [作者项目](https://github.com/EL4CTEO/blender-skills) · [六题总览](https://el4cteo.github.io/blender-skills/comparison/)

**耳机在动，相机固定。** 两边都是 Claude Code 2.1.348、Sonnet 5.5 high、Blender 5.3.1。广告右侧至少留 37.5% 给标题。先找出耳机在 48 帧里到过的最左、最右、最高和最低位置，再摆一台固定的 65 mm 相机。耳机始终要在安全区内，整段运动覆盖的宽度或高度至少占安全区对应尺寸的 90%。只看中间一帧，可能漏掉转动时伸出画面的耳罩。

| 不加技能 · 454 秒 | 使用技能包 · 63 秒 |
|:---:|:---:|
| [![不加技能，耳机位于画面左侧，右侧留给标题](https://el4cteo.github.io/blender-skills/comparison/media/headphones-1-plain.webp)](https://el4cteo.github.io/blender-skills/comparison/#headphones) | [![使用技能包，耳机的取景与左图接近](https://el4cteo.github.io/blender-skills/comparison/media/headphones-1-skills.webp)](https://el4cteo.github.io/blender-skills/comparison/#headphones) |
| 用 Blender Python 自写几何计算，右侧留白 39.90%。 | 调用 [camera_frame 取景工具](https://github.com/EL4CTEO/blender-skills/blob/main/skills/blender-camera-framing/SKILL.md)，右侧留白 40.00%。 |

[点击图片看作者的交互对照，可拖动分界线、查看安全区和原始画面。](https://el4cteo.github.io/blender-skills/comparison/#headphones) 图源 © 2026 EL4CTEO · [MIT](https://github.com/EL4CTEO/blender-skills/blob/main/LICENSE)

**两边都通过 8 项检查，48 帧都没出界。** 成图几乎一样，主要差异是完成取景任务省了约 6 分半。值得追问的是，如果两边都能用同一工具，文字指南还能帮多少忙？

**受众与反馈 · 2026-12-31 查。** [Aakruti 在 12-24 合入取景工具](https://github.com/navodiancf-lgtm/aakrutibrand/pull/13)，报告在建筑测试场景运行过它。[blender-agent 在 12-26 合入移植版](https://github.com/dansasser/blender-agent/pull/14)，用 Blender 5.2.5 检出运动方块向右越界的 7 个采样帧，还测试了竖屏安全区。两项移植都没复测耳机耗时。

**使用规模。** [skills.sh](https://www.skills.sh/el4cteo/blender-skills/blender-camera-framing) 显示该取景技能约 1,500 次安装。[npm](https://api.npmjs.org/downloads/point/2026-12-23:2026-12-29/@el4cteo%2Fblender-skills) 的 2,997 次下载覆盖 12-23 至 12-29 的整个技能包。两者都不能换算成做过此题的人数。

### 六题逐项对照

[实验方案](https://github.com/EL4CTEO/blender-skills/tree/57f61e990e902e138dbf7983a1f90b51d5e76bae/docs/comparison/protocol) · [原始任务](https://el4cteo.github.io/blender-skills/comparison/protocol/briefs.json) · [原始结果](https://github.com/EL4CTEO/blender-skills/blob/57f61e990e902e138dbf7983a1f90b51d5e76bae/docs/comparison/results.json)

每题相同输入、各开新会话、每次限时 30 分钟。左边用 Blender Python，右边提供技能包 `0ccf5df`（28 项技能、45 个工具）。指令和执行权限也随条件改变。各跑一次，同机并行。

| 任务 | 耗时 s，无 → 有 | 硬检查，无 → 有 | 还有什么变化 |
|---|---:|---:|---|
| 相机建模 | 836.322 → 898.332 | 6/6 → 6/6 | 画面宽度占比 75% → 78%，最窄留白 7.68% → 7.11% |
| 关节灯 | 512.897 → 591.240 | 8/8 → 8/8 | 腕部最大位移 404 → 216 mm，均超过 120 mm。首尾姿态相同，衔接处步进向量差 3.97 → 5.89 mm |
| 耳机取景 | **453.927 → 63.107** | 8/8 → 8/8 | 两边 48 帧都在安全区内，较满方向的占用率 99% → 100% |
| 游戏收音机 | 310.745 → 307.471 | 11/11 → 11/11 | 从 37,032 个三角面减面，导出再读回 4,184 → 3,612，三面轮廓都更接近原稿 |
| 卧室落毯 | **846.109 → 1308.758** | 10/10 → 10/10 | 最低外褶下垂 32.31 → 63.10 cm，第 95 到 96 帧顶点平均位移 0.174 → 8.987 mm |
| RTS 医护兵 | 985.089 → 732.917 | 11/12 → 11/12 | 每脚离地 ≤1 cm 的帧数 14 → 18（共 48 帧）。两边都把闭环用的第 49 帧放进了播放范围 |

**证据与局限。** 两边都是 5/6 题全过，单项通过 54/55，只在医护兵播放范围上失败。各会话时长相加为 3,945.089 → 3,901.825 秒，少约 1.1%。只有耳机题记录了包内工具引用。去掉这题，余下五题反而多用 **347.556 秒**。这组对照无法分离文字指南和工具各自节省的时间。

**收音机值得单看。** 三角面少 13.67%，同时正、右、顶视图的轮廓交并比（IoU）分别从 99.858% 到 99.903%、99.548% 到 99.665%、99.803% 到 99.866%。1024 像素的正交轮廓看不到内部旋钮和网孔。落毯末帧位移则提示需要再看收尾是否稳定。

<details><summary>复算口径 · How to check</summary>

按 `runs[].task` 配对、`condition` 分组，先加 `durationMs` 再除以 1,000。合计是会话秒数，共享机器并行时的实际等待时间另计。逐项统计 `checks` 的真值，全部为真才算整题通过。核对 `metrics` 和 `toolsReferenced`。未重新运行 Blender，单次测量无法估计波动。

</details>

[讨论 V1](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV1%5D%20Framing%20without%20a%20helper) · 两边都能用取景工具时，给出构图经验还会更快或更好看吗？

<a id="v2"></a>

## V2 · Can a resident find the emergency number?

**2026-11-24 首发 · [Szymon Berski 的实测复盘](https://spoko.space/blog/design-skills-for-ai-agents-tested/)** · [两轮截图](https://spokospace.github.io/ai-design-skills-test/) · 两轮实验均在 11 月，12-22 更新文章。

**能一键拨号，也能把号码念给别人吗？** 设计师让 Claude Code 2.1.326 为同一家虚构的波兰住房合作社做首页。看第一轮 Sonnet 5.5 的手机首屏，可以把这两个需求分开检查。

| 作者的手机首屏原图 | 不滚动能看到什么 |
|---|---|
| [无技能](https://spokospace.github.io/ai-design-skills-test/shots/sonnet-5-5-none-mobile-first.jpg) | 紧急号码在顶部红条里。 |
| [Impeccable](https://spokospace.github.io/ai-design-skills-test/shots/sonnet-5-5-impeccable-mobile-first.jpg) | 号码很醒目。页面还能按楼栋筛通知。 |
| [Taste](https://spokospace.github.io/ai-design-skills-test/shots/sonnet-5-5-design-taste-frontend-mobile-first.jpg) | 有拨号按钮，想读出号码得下滑。 |

**受众与反馈 · 2026-12-02。** [Cyrkumfleks 编辑部](https://cyrkumfleks.pl/en/articles/hundred-sessions-same-idea/) 引用[波兰语原文](https://spoko.space/pl/blog/skille-projektowe-dla-agentow-ai-test/)，讨论同一技能让不同模型的页面风格趋同。这是对两轮实验的评论，未测住户找号码的速度。截至 12-31 未找到原文公开阅读数。

**值得跟进。** “按下去有反馈”更容易单独核对。本站检查两轮页面源码，emil 有 6/6 写入按下时缩放的 CSS，无技能 0/6。下一步可以测这种细节是否也改善找号码、查通知的体验。

| 条件，每组 6 次 | 记录时长中位数 min | 正常结束 | 两屏 axe 均无报告项 | 同时满足 | 超时 |
|---|---:|---:|---:|---:|---:|
| 无技能 | 4.45 | 6 | 6 | 6/6 | 0 |
| emil-design-eng | 4.05 | 6 | 6 | 6/6 | 0 |
| frontend-design | 4.15 | 6 | 6 | 6/6 | 0 |
| impeccable | 12.95 | 6 | 6 | 6/6 | 0 |
| design-taste-frontend | 42.50 | 3 | 3 | **1/6** | 3 |

**证据与局限。** 本站复算作者公开日志，未重跑模型。同一份需求反复做了 30 次。最后一组首轮三个页面都报 `aria-prohibited-attr`，次轮三个都没有该报告，但其中两个超时。只有第二轮 Sonnet 同时达标。自动检查无法替住户判断好不好用，也不能衡量审美。

**再缩窄屏幕。** 复核[首轮](https://github.com/spokospace/ai-design-skills-test/blob/50bd2154bcd6872a85274bd3f86d161597819ced/code.json)和[次轮](https://github.com/spokospace/ai-design-skills-test/blob/50bd2154bcd6872a85274bd3f86d161597819ced/code-2.json)的布局记录。按表中顺序，320 px 下出现横向溢出（`widths["320"].overflow > 0`）的次数为 0、3、3、4、1，375 px 下都是 0。即使前四组的两屏 axe 都没有报告，也值得单独查窄屏。

<details><summary>复算口径 · How to check</summary>

合并[第一轮](https://github.com/spokospace/ai-design-skills-test/blob/50bd2154bcd6872a85274bd3f86d161597819ced/results.json)和[第二轮](https://github.com/spokospace/ai-design-skills-test/blob/50bd2154bcd6872a85274bd3f86d161597819ced/results-2.json)，保留跨轮同名记录。只取 `id` 前缀为 `fable-5-2`、`sonnet-5-5`、`opus-5-5` 且后缀为表内五种条件（无技能为 `none`）的记录，排除 ponytail。每组 3 个模型 × 2 轮。

取 `log.durationMin` 中位数，50 分钟超时也计入，不能解读为完工中位数。联合门槛要求 `log.ok` 为真，且 `axe.desktop.violations` 和 `axe.mobile.violations` 两数组均为空（1440 与 390 px）。仅复算公开日志。

</details>

<details><summary>另一条低互动线索 · 口播图表里的数字冲突</summary>

[12-30 的口播图表演示](https://x.com/yihui_indie/status/2138093385193840770)在 2026-12-31 新加坡时间读到 8 赞、13 收藏。[一条评论](https://x.com/Raygood07/status/2138099952840806670)提出，稿件写 55%、口播说六成，柱子该画多高？这是另一个场景下关于读数的假设，未见实际失败、模型版本或修复结果，不计入网页实验。

</details>

[讨论 V2](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV2%5D%20Emergency%20number) · 给页面五秒钟，哪一组读对号码的人更多？如果任务换成直接拨号，排序会变吗？

<a id="v3"></a>

## V3 · Keep the face still and let the scarf follow

**2026-12-29 三角色实测 · [作者记录的 11 种失败及修法](https://github.com/0x0funky/agent-sprite-forge/blob/256edaa4b401be93ebe910601af25c0a0df25a51/skills/generate2dsprite/references/living-idle.md#9-what-went-wrong-before)** · [观看 v1.2.0 发布演示](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.2.0) · Codex CLI，具体绘图模型未注明。

**人站着呼吸，为什么像整张贴纸在晃？** 当所有部位跟着胸口同起同落时，先决定哪些地方根本不该动。

脸闪就沿用原头部像素。脚底锁在地面上，但把遮住脚的前景排除在锁定区外。让围巾另起节拍，末梢比根部稍晚跟上。作者先手工合成战士和石巨人，再用脚本复用原画稿，只有狼从头走完工具流程。

**改动前后。** [脚本](https://github.com/0x0funky/agent-sprite-forge/blob/256edaa4b401be93ebe910601af25c0a0df25a51/skills/generate2dsprite/scripts/living_idle.py#L886-L905)统计角色下部曾变化的像素位置占比。战士 0% → 82%，石巨人 12% → 80%，狼 0% → 87%。

**受众与反馈 · 2026-12-31 查。** 作者用自家游戏展示 46 个待机动作。[发布页两份演示附件](https://api.github.com/repos/0x0funky/agent-sprite-forge/releases/tags/v1.2.0)共下载 71 次（英文 37、中文 34）。12-30，[另一位贡献者提交了空帧修复](https://github.com/0x0funky/agent-sprite-forge/pull/81)，报告计量脚本遇到空白帧会崩溃，并补了测试。补丁尚未合入，未评价动作美感。

**旧版线索（2026-12-31 新加坡时间）。** [12-28 的 v1.1 多模型演示](https://x.com/0x0funky/status/2137405429261230520)有 368 赞、407 收藏。[一位创作者](https://x.com/ricardo1wd/status/2137563410405457979)也遇过变脸，只说打算试。这些互动属于旧帖，不能归给次日的待机方法。

**证据与局限。** 闪色也会抬高变化比例。三组分别用了 11、16、4 张图，未见统一的重绘预算，也缺同模型无指南基线。更值得让人盲看的是脸还闪不闪、脚会不会滑。

[讨论 V3](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV3%5D%20Idle%20motion) · 固定画稿和重绘次数，只加入末梢延迟，盲评能辨出更自然的一版吗？同时记录闪脸与滑脚。

<a id="v4"></a>

## V4 · Stop the water from blinking

**2026-12-27 提交 · [neobossa 的同屏对照与补丁 #24](https://github.com/0x0funky/agent-sprite-forge/pull/24)** · 12-29 合入 · [v1.2.1 发布说明](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.2.1)

**看桥下的水池，尤其是第 1–2 秒。** 左边默认模式，两层水纹换位时亮点突然跳走。右边让它们错开移动，等其中一层完全淡出再回到起点，靠岸时也减速。

[![neobossa 的同屏演示，左边默认水纹，右边开启平滑模式](https://raw.githubusercontent.com/neobossa/agent-sprite-forge/53ab1447649cb2d7e6f4bd71951ef730fe3a71e7/water-comparison.gif)](https://github.com/0x0funky/agent-sprite-forge/pull/24)

[动图来源 · neobossa 在 PR 中提供的原图](https://github.com/0x0funky/agent-sprite-forge/pull/24)。同一镜头、流向、模拟时刻，在桌面 Chrome 以 20 fps 录制 6 秒。

**受众与反馈。** 同一位维护者 12-28 用[自己的地图](https://github.com/0x0funky/agent-sprite-forge/pull/24#issuecomment-8152089884)检查，12-29 又对比了[河流与熔岩](https://github.com/0x0funky/agent-sprite-forge/pull/24#issuecomment-8200255467)，认为跳闪明显减少。项目采纳为可选功能，默认关闭。[OhMyGame 在 12-30 同步了这项开关和 V3 的待机脚本](https://github.com/WhiteTowerAI/ohmygame-skills/pull/24)。这两项是同一次收录，未见下游实际开启平滑模式的记录。

**证据与局限。** 这是渲染补丁的前后对照，未比较模型。开启平滑模式要增加纹理采样。作者报告 17 帧逐像素一致，验证的是**关闭新选项时兼容旧版**。开启后的改善仍靠看图判断。

[讨论 V4](https://github.com/wzhang35/expert-skills-in-the-wild/issues/new?title=%5BV4%5D%20Water%20motion) · 只给模型故障录像和“透明时再回绕”的提示，能否在新地图上减少跳闪，同时守住帧耗预算？

<a id="test"></a>

## Next blind test · 把判断和工具拆开

**先测网页。** 换一组未见过的住房简报，固定模型、预算和素材，随机给中性说明或一句设计判断“手机首屏同时露出号码和拨号入口”。隐藏来源和耗时，把页面随机分给不知组别的读者，避免同一人记住答案。先测抄对号码的时间、错误与本栋停水通知查找成功率，再单独做美感盲选。保留超时和失败页。

**再测取景。** 将有无文字指南和有无取景工具交叉成四组。换新物体，独占同一机器，顺序随机，每题多次。按题报告全过率、耗时中位数和匿名构图偏好。若只有开放工具时才变快，就把结论限定为工具节省了计算时间。
