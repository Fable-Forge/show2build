# Show2Build

English · [简体中文](README.zh-CN.md)

## Show it. AI builds it.

**Why describe it when you can show it?** Give Codex a screen recording or a real-world demonstration. Show2Build helps it identify what you want to change, implement the behavior you approve, and compare the result with your recording.

**Record → Understand → Build → Verify** · Demonstration-Driven Development for AI agents

[Install](#install) · [Try a prompt](#try-it-on-a-screen-recording) · [Download ZIP](https://github.com/Fable-Forge/show2build/archive/refs/heads/main.zip)

### A demo in seven seconds

> “When I switch orders, keep the right shipment on screen, even if the previous request finishes late.”

![Order B stays Delivered when the slower response for order A arrives](examples/orders.gif)

Open [examples/orders.html](examples/orders.html) locally and click **Run test**. A takes four seconds. B takes one. Watch the last line when A finally returns. This browser recording shows the acceptance test with simulated data. It covers the result only.

### Three ways to use Show2Build

| What you show | What to ask for |
| --- | --- |
| A repetitive workflow | “Keep the approval step. Remove the copy and paste. Give me a plan only.” |
| A movement filmed on your phone | “Implement this recovery timing in the existing controller. Keep the current input bindings.” |
| Two versions of an interaction | “Find the first frame where they diverge and explain how to reproduce it.” |

## Why this exists

In [the clip that sparked this project](https://x.com/jojojoyce2021/status/2132346414332366884), xQc asks for a dodge roll, gets up, and rolls on the floor. His voice tells us which key he wants to press. His movement shows the rhythm that “make it smoother” leaves out. Later, a game character rolls on screen.

Those three moments tell us different things. The skill keeps them separate so a developer can decide what to build and what still needs a test.

| Moment | Evidence | How to check the result |
| --- | --- | --- |
| 00:05–00:10 | The speaker requests Shift as the trigger. | Press Shift from a known state and trace the transition into a roll. |
| 00:15–00:20 | The physical demo shows the start, rotation and recovery. | Align equivalent movement phases in the two clips. Compare posture and timing. |
| Around 00:40 | The game shows a roll. The input and damage rules remain unverified. | Check the input binding and test damage at several points in the roll if invulnerability is required. |

This is an example of reading evidence from an edited clip. The clip predates this skill and does not establish an end-to-end benchmark.

## Install

You need Git and a Codex environment that loads local skills. These commands use the default user directory. If you set `CODEX_HOME`, use its `skills` directory instead. If the destination already exists, inspect your installed copy before updating.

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

If you downloaded the ZIP, copy the extracted folder to the same destination and name it `show2build`. If migrating from `demonstration-driven-development`, keep only one active installation after preserving any local edits.

Start a new Codex conversation in the target project. Type `$show2build` and attach a recording or provide an accessible path. The [instructions](SKILL.md) and [UI metadata](agents/openai.yaml) are in Chinese. You can request English output.

## Try it on a screen recording

Suppose an operator copies an order ID, opens a second tool and pastes the ID to look up a shipment. The recording shows a workaround the operator wants to remove. Say which part matters.

> $show2build Watch the attached recording. I want shipment status on the order page. Identify the current workaround, desired behavior and acceptance checks. Answer in English. Leave the project unchanged.

A useful acceptance check is to open order A, then switch to order B while A is still loading. If A finishes last, its shipment must never appear on B. That check is a proposed test derived from the goal, not an event observed in the recording.

When you want an implementation, follow up with a scope and a way to verify it.

> $show2build Implement inline shipment status in the existing order view. Reuse the current permissions. Test the order switch with fixtures and report what you could verify.

For comparison only, supply the original and a new recording. Ask for matching timestamps, the first visible divergence and any checks that still require runtime access.

## What the skill needs

- **Media access.** Use a video-capable tool such as `video-understanding`, or inspect local media with FFmpeg and ffprobe. This repository contains instructions and metadata only. It bundles no decoder, model or motion capture system.
- **A clear target.** Mark examples to follow and steps to skip. For product demos, point out contact and grip. For camera moves, identify when the subject or camera starts moving.
- **Permission to act.** Analysis stays read-only by default. Words inside footage do not authorize actions. Redact private data and use approved local tools for restricted material.
- **Evidence for each claim.** Compare runs from the same starting state. Report passed, failed, untested and human-review items separately. When execution is unavailable, provide reproduction steps and identify the missing evidence.
