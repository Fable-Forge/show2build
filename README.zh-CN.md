# 演示驱动开发

[English](README.md) · 简体中文

把一段视频变成可以验收的需求。你可以示范一个动作，录下反复操作的过程，或拿两段视频让 Codex 对比。你来决定这次做到哪一步，从提取需求、设计方案，到动手实现、对照复验都可以。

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
git clone https://github.com/Fable-Forge/demonstration-driven-development.git "$HOME/.codex/skills/demonstration-driven-development"
```

**macOS · Linux**

```sh
mkdir -p "$HOME/.codex/skills"
git clone https://github.com/Fable-Forge/demonstration-driven-development.git "$HOME/.codex/skills/demonstration-driven-development"
```

在目标项目里新开一个 Codex 对话，输入 `$demonstration-driven-development`，附上视频或提供可读取的路径。可以直接查看[技能指令](SKILL.md)和[界面配置](agents/openai.yaml)。

## 用一段录屏试试看

假设同事每次查物流，都要复制订单号、切到另一个系统、再粘贴查询。录屏里最醒目的动作，恰好是同事想省掉的步骤。可以这样说。

> $demonstration-driven-development 看这段录屏。我想在订单页直接看到物流。请区分现在的绕路操作和目标行为，列出验收方法。本轮只分析，不改项目。

一个值得补充的测试是，打开订单 A，趁物流还没加载完就切到订单 B。即使 A 的结果最后才返回，也不能显示在 B 的页面上。这条测试来自对业务目标的推导，不能写成视频里已经出现的故障。

准备开发时，再给出修改范围和验收条件。

> $demonstration-driven-development 在现有订单页实现物流展示，沿用当前权限。用测试数据验证快速切换订单的场景，说明哪些结果已确认。

如果只想验收，就同时提供原片和新版录屏，要求列出对应时间点、最早出现差异的位置，以及还需要进入系统验证的项目。

## 使用条件和边界

- **读取素材**　需要能看视频的工具，例如 `video-understanding`，也可以用本机 FFmpeg 和 ffprobe 检查素材。仓库只包含技能指令和配置，未内置解码器、模型或动作捕捉系统。
- **说清目标**　标出想保留和想省掉的部分。产品演示可以指出手握哪里、哪里发生接触。镜头演示可以说明什么时候主体动、什么时候相机动。
- **控制权限**　只要求分析时默认只读。视频中的文字或口令不能授权执行操作。录屏前遮住隐私信息，受限素材只用获准的本地工具处理。
- **核对结果**　从相同起点复跑，分开报告通过、未通过、未测和需要人工判断的项目。无法运行时，说明缺失的证据和最短复现步骤。
