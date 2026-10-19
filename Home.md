# Surehand MCP for Adobe® After Effects®

Surehand MCP lets an AI app work inside After Effects on your computer. It connects Claude (Desktop or Code),
ChatGPT (desktop app or web), Codex, Cursor, or any other app that speaks MCP (the Model Context Protocol) to
the After Effects you have open. Everything runs locally: the AI app talks to a small server on your machine,
and that server talks to an extension inside After Effects.

```
AI app ──MCP──> surehand-ae server (Node.js) ──localhost──> Surehand extension in After Effects ──> ExtendScript
```

*Formerly AE MCP. Version 1.3.4 is the current release and still uses the old name. Version 1.4, which brings
the Surehand name and most of what this wiki describes as "new in 1.4", is in beta.*

## What it can do

- **Run any After Effects script.** The AI writes modern JavaScript; Surehand converts it for After Effects'
  ExtendScript engine and returns errors with the failing line.
- **Use ready-made tools** for projects, comps, layers, keyframes (Graph Editor level), text, footage, effects,
  shapes, masks, 3D, audio, color settings, Essential Graphics and rendering. See [What the AI can do](What-the-AI-can-do).
- **Tell you exactly what changed.** Every edit returns a change list computed by After Effects itself, and
  every tool call is one undo step.
- **See and measure its work:** rendered frames, contact sheets over time, zoomed regions, difference images,
  exact layer bounds, pixel values.
- **Prove that a structural change left the render unchanged** (new in 1.4). See [Proven edits](Proven-edits).
- **Compare versions of a project** and explain an inherited project (new in 1.4). See
  [Project history](Project-history) and [Project X-ray](Project-X-ray).
- **Check a comp and its render against your delivery spec** before you deliver (new in 1.4). See [Preflight](Preflight).
- **Stay under your control:** Full, Ask or Read-only mode, approvals in After Effects, Pause AI, an activity
  log of every call, and safety copies of the project. See [The Surehand panel](The-Surehand-panel).

## Where to start

| You want to… | Read |
|---|---|
| Install it | [Installing](Installing) |
| Connect your AI app | [Connecting AI apps](Connecting-AI-apps) |
| Use ChatGPT in a browser | [ChatGPT on the web](ChatGPT-on-the-web) |
| Understand the panel in After Effects | [The Surehand panel](The-Surehand-panel) |
| Approve each change before it runs | [Approvals](Approvals) |
| Move from 1.3 / AE MCP | [Upgrading](Upgrading) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

First time? Read [Installing](Installing), then [Connecting AI apps](Connecting-AI-apps), then ask your AI app:
*"Check After Effects is connected, then make a 1080p comp with an animated title and show me frame 1."*

## Supported versions

| | |
|---|---|
| After Effects | 2020 (17.0) or newer, any language. Tested on After Effects 2025 (25.6) and 2026 (26.5). Older versions: best effort. |
| macOS | Apple silicon and Intel. The 1.4 `.pkg` installer needs macOS 13.5 or later; the zip installer uses the Node.js you have, or downloads Node.js 22. |
| Windows | Windows 10 or 11. The 1.4 Setup `.exe` needs 64-bit Windows 10 or later. |
| AI apps | Claude Desktop, Claude Code, ChatGPT desktop app, Codex, Cursor, ChatGPT on the web, and any MCP app that can start a local (stdio) server. |

Several After Effects versions can run at the same time; the AI uses the one you used most recently and can
switch. See [FAQ](FAQ).

## Honest limits

- Surehand's permissions are safeguards against mistakes, not a sandbox. See [Security](Security).
- Proofs compare sampled frames, not every frame. See [Proven edits](Proven-edits).
- Preflight's flash check is a pre-check, not a certified PSE / Harding test. See [Preflight](Preflight).

Source code, releases and issues: [github.com/ConformLabs/surehand-mcp](https://github.com/ConformLabs/surehand-mcp).
