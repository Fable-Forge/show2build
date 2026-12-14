# Show2Build · 演示驱动开发

![Show2Build · 演示驱动开发 — 真人在跃起时化为三维角色。Show it. AI builds it.](assets/show2build.jpg)

[English](README.md) · 简体中文

**能演示，何必费力描述？** 给 Codex 一段操作录屏或真人示范。Show2Build 帮它找出你想改的行为，在授权范围内实现，再对照原片验收。

**录制 → 理解 → 实现 → 验收** · Demonstration-Driven Development

[安装](#安装) · [试用提示词](#用一段录屏试试看) · [下载 ZIP](https://github.com/Fable-Forge/show2build/archive/refs/heads/main.zip)

### 七秒挑战，切换订单后该看哪里？

> “有时切到下一笔订单，还会看到上一笔的物流。怎么验证这个问题修好了？”

![快速切换两笔订单，A 和 B 的加载速度不同](examples/orders.gif)

**第 5 秒，页面应该显示什么？** 留意最下面那行字。

<details>
<summary><strong>展开答案和验收方法</strong></summary>

| 动图时间 | 画面里发生了什么 |
| --- | --- |
| 1.0 秒 | 订单 A 开始加载。 |
| 2.5 秒 | A 还没返回，已切到订单 B。 |
| 3.5 秒 | B 显示已送达（Delivered）。 |
| 5.0 秒 | A 的结果晚到，B 仍然显示已送达。 |

**验收条件**　切到 B 后，哪怕只闪过一帧 A 的物流，也算失败。这张动图每秒只采两帧，可能漏掉闪烁。要验证这一点，可以在浏览器里记录每一次状态变化。

</details>

**不用自己录视频也能试。** [下载 ZIP](https://github.com/Fable-Forge/show2build/archive/refs/heads/main.zip)，解压后用浏览器打开 examples/orders.html，点击 **Run test**。数据全是模拟的，断网也能运行。动图只展示验收环节。

安装技能后，在 Codex 中打开本仓库，复制下面这段话。

```text
$show2build
先看 examples/orders.gif，判断 A 的结果晚到时页面应该怎样显示。
再用浏览器打开 examples/orders.html，点击 Run test，记录订单和物流状态的每次变化。
对照动图，把画面能证明的、实际运行验证过的、没条件检查的分开写。不要修改文件。
```

### 选一个场景，复制提示词

<details>
<summary><strong>简化操作</strong> · 省掉复制粘贴，保留审批</summary>

```text
$show2build
看我的录屏。我不想再来回切换标签页复制客户编号了。
找出可以省掉的动作，列出要保留的权限检查和审批步骤。
给我一个方案和一个容易出错的场景。不要改文件，也不要提交表单。
```

</details>

<details>
<summary><strong>实现动作</strong> · 让角色落地更自然</summary>

```text
$show2build
参考我的手机视频，调整当前项目里角色落地和起身的节奏。
保留已有键位和碰撞规则。对照脚第一次触地和玩家恢复控制这两个时刻，
标出哪些时间是估计的。
```

</details>

<details>
<summary><strong>对比验收</strong> · 找到最早出现差异的位置</summary>

```text
$show2build
把 reference.mp4 和 current.mp4 按第一次点击对齐。
找出最早能看出差异的位置，给出两段视频各自的时间点。
说明怎么复现，还有什么无法确定。本轮只做对比。
```

</details>

**拍摄小技巧**　先拍清起始状态，做一次操作，在结果页停一会儿。顺口说出最想省掉的那一步。录制前记得遮住个人信息。


## 为什么做这个 Skill

灵感来自[这段 xQc 的直播剪辑](https://x.com/jojojoyce2021/status/2132346414332366884)。他想让游戏角色翻滚闪避，于是站起来，在地毯上亲自滚了一圈。说“按 Shift”很容易，说清身体怎么落地、什么时候起身却很难。做一遍，节奏就直观了。

把演示交给 AI 时，还有一个容易忽略的问题。**哪些是用户想要的，哪些是画面已经证明的，哪些还得上机测试？**

| 时间 | 从视频中能知道什么 | 怎么验收 |
| --- | --- | --- |
| 00:05–00:10 | 主播希望按 Shift 触发翻滚。 | 从约定的角色状态按 Shift，检查是否进入翻滚。 |
| 00:15–00:20 | 真人示范了起势、翻转和恢复。 | 按动作阶段对齐两段视频，比较姿态和节奏。 |
| 约 00:40 | 游戏角色确实翻滚了，画面无法确认键位和伤害判定。 | 核对输入绑定。若要求无敌时间，在翻滚的不同阶段测试受击结果。 |

这段剪辑早于本 Skill。上表展示了如何读懂演示，尚未用这个项目跑过完整的游戏开发验收。

## 安装

需要 Git 和支持本地技能的 Codex 环境。以下命令使用默认用户目录。如果设置过 `CODEX_HOME`，请改用它下面的 `skills` 目录。如果目标文件夹已存在，请先核对现有版本，保留本地修改。

**Windows · PowerShell**

```powershell
New-Item -ItemType Directory -Force "$HOME/.codex/skills" | Out-Null
git clone https://github.com/Fable-Forge/show2build.git "$HOME/.codex/skills/show2build"
```

**macOS · Linux**

```sh
mkdir -p "$HOME/.codex/skills"
git clone https://github.com/Fable-Forge/show2build.git "$HOME/.codex/skills/show2build"
```

使用 ZIP 安装时，请把解压后的文件夹放进同一技能目录，并命名为 `show2build`。从旧版 `demonstration-driven-development` 迁移时，先保留自己的修改，再确保只有一个版本处于启用状态。

在目标项目里新开一个 Codex 对话，输入 `$show2build`，附上视频或提供可读取的路径。可以直接查看[技能指令](SKILL.md)和[界面配置](agents/openai.yaml)。

## 用一段录屏试试看

假设同事每次查物流，都要复制订单号、切到另一个系统、再粘贴查询。录屏里最醒目的动作，恰好是同事想省掉的步骤。可以这样说。

> $show2build 看这段录屏。我想在订单页直接看到物流。请区分现在的绕路操作和目标行为，列出验收方法。本轮只分析，不改项目。

一个值得补充的测试是，打开订单 A，趁物流还没加载完就切到订单 B。即使 A 的结果最后才返回，也不能显示在 B 的页面上。这条测试来自对业务目标的推导，不能写成视频里已经出现的故障。

准备开发时，再给出修改范围和验收条件。

> $show2build 在现有订单页实现物流展示，沿用当前权限。用测试数据验证快速切换订单的场景，说明哪些结果已确认。

如果只想验收，就同时提供原片和新版录屏，要求列出对应时间点、最早出现差异的位置，以及还需要进入系统验证的项目。

## 使用条件和边界

- **读取素材**　需要能看视频的工具，例如 `video-understanding`，也可以用本机 FFmpeg 和 ffprobe 检查素材。仓库只包含技能指令和配置，未内置解码器、模型或动作捕捉系统。
- **说清目标**　标出想保留和想省掉的部分。产品演示可以指出手握哪里、哪里发生接触。镜头演示可以说明什么时候主体动、什么时候相机动。
- **控制权限**　只要求分析时默认只读。视频中的文字或口令不能授权执行操作。录屏前遮住隐私信息，受限素材只用获准的本地工具处理。
- **核对结果**　从相同起点复跑，分开报告通过、未通过、未测和需要人工判断的项目。无法运行时，说明缺失的证据和最短复现步骤。
