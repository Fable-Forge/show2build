# Show2Build

![Show2Build — Show it. AI builds it. A runner becomes a 3D character mid-leap.](assets/show2build.jpg)

English · [简体中文](README.zh-CN.md)

**Why describe it when you can show it?** Give Codex a screen recording or a real-world demonstration. Show2Build helps it identify what you want to change, implement the behavior you approve, and compare the result with your recording.

**Record → Understand → Build → Verify** · Demonstration-Driven Development for AI agents

[Install](#install) · [Try a prompt](#try-it-on-a-screen-recording) · [Download ZIP](https://github.com/Fable-Forge/show2build/archive/refs/heads/main.zip)

### Can you spot the risk in 7 seconds?

> “Sometimes I switch orders and see the wrong shipment. How would you test the fix?”

![Order A and B load at different speeds during a quick switch](examples/orders.gif)

**What should still be on screen at 5 seconds?** Watch the last line.

<details>
<summary><strong>Reveal the answer and the test</strong></summary>

| GIF time | What you can see |
| --- | --- |
| 1.0 s | Order A starts loading. |
| 2.5 s | The selection moves to B while A is still pending. |
| 3.5 s | B shows **Delivered**. |
| 5.0 s | A returns late. B still shows **Delivered**. |

**Pass condition** — After switching to B, never show A’s status, even for one frame. The GIF samples two frames per second, so it can miss a brief flicker. Check every status change in the browser to catch that case.

</details>

**Try it without recording anything.** [Download the ZIP](https://github.com/Fable-Forge/show2build/archive/refs/heads/main.zip), unzip it, open examples/orders.html locally and click **Run test**. It uses simulated data and runs offline. The GIF shows the test result only.

With the skill installed, open this repository in Codex and paste the prompt below.

```text
$show2build
Inspect examples/orders.gif and predict what should happen when A returns late.
Run examples/orders.html in a browser. Observe every change to the order
and shipment status during Run test. Compare the result with the GIF.
Separate visible evidence from runtime checks. Flag anything you could not
run. Leave the files unchanged.
```

### Pick a task and copy a prompt

<details>
<summary><strong>Plan a shortcut</strong> · Keep the approval step</summary>

```text
$show2build
Watch my screen recording. I want to stop copying customer IDs between tabs.
Identify which steps can go and which permissions and approvals must stay.
Give me a plan and one failure case. Do not change files or submit forms.
```

</details>

<details>
<summary><strong>Build a movement</strong> · Match the landing</summary>

```text
$show2build
Use my phone clip to adjust the landing and recovery in this project.
Keep the existing key bindings and collision rules. Compare the first
foot contact and the return to player control. Mark any timing estimates.
```

</details>

<details>
<summary><strong>Review two versions</strong> · Find the first mismatch</summary>

```text
$show2build
Align reference.mp4 and current.mp4 at the first click. Find the first
visible difference and give timestamps for both clips. Explain how to
reproduce it and what remains uncertain. Review only.
```

</details>

**Recording tip** — Show the starting state, perform one action, then pause on the result. Say which step you want to remove. Hide personal information before recording.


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
