# Upgrading

## From 1.3 (AE MCP) to 1.4 (Surehand MCP)

Version 1.4 renames the product from AE MCP to Surehand MCP and moves its files. **The move is automatic** and
deletes nothing.

### How to upgrade

Use any 1.4 installer: the Mac `.pkg`, the Windows Setup `.exe`, or **1. Install** from the 1.4 zip. See
[Installing](Installing). Then:

1. Restart After Effects.
2. Restart your AI apps.

Once 1.4.0 is the latest release, 1.3's own updater (**Update** in the AE MCP panel, or `ae-mcp update`) also
installs it: the release carries the server under the name 1.3's updater downloads. 1.4 beta versions are GitHub
pre-releases, which 1.3's updater doesn't offer, so install a beta with an installer.

Your access token is kept, so a ChatGPT connector URL keeps working. The upgrade has been tested from 1.3.4, and as a
fresh install, on macOS and Windows 11 with After Effects 2025 and 2026.

### What changes

| | 1.3 (AE MCP) | 1.4 (Surehand MCP) |
|---|---|---|
| Folder | `~/.aemcp` | `~/.surehand/ae` (this app), `~/.surehand` (shared) |
| Server file | `~/.aemcp/server/ae-mcp.mjs` | `~/.surehand/ae/server/surehand-ae.mjs` |
| Private Node.js / ffmpeg | `~/.aemcp/node`, `~/.aemcp/ffmpeg` | `~/.surehand/node`, `~/.surehand/ffmpeg` |
| Name in AI app settings | `after-effects` | `surehand-ae` |
| Command | `ae-mcp` | `surehand-ae` (`ae-mcp` still works) |
| Panel | **Window › Extensions › AE MCP** | **Window › Extensions › Surehand MCP** |
| Environment variables | `AEMCP_*` | `SUREHAND_AE_*` (`AEMCP_*` still work) |
| Claude Desktop extension | "After Effects MCP" (`after-effects`) | "Surehand MCP" (`surehand-ae`) |

Unchanged, so your scripts and settings keep working: the tool names (`ae_*`), the After Effects extension id
`com.aemcp`, the `aemcp` helper object in scripts, `aemcp://` resource addresses, your settings and your access token.

### What moves

The first time 1.4 runs (installer, update, or simply starting the server), it moves `~/.aemcp`:

- settings (`config.json`), checkpoints, project history and your other files → `~/.surehand/ae`;
- the private Node.js and ffmpeg → `~/.surehand`;
- the server file is renamed `ae-mcp.mjs` → `surehand-ae.mjs`;
- the AI apps that ran the old server are pointed at the new one: their `after-effects` entry becomes
  `surehand-ae`. An `after-effects` entry that runs some other server is left alone.

Files are renamed, not copied, so it takes no time and no extra disk space. Where a file of the same name already
exists in the new place, the old one arrives as `<name>.from-aemcp`.

### If something can't be moved

If a file is in use (for example on Windows, a running `node.exe`), the move is undone and **everything stays
where it was and keeps working from `~/.aemcp`**. The move is tried again later; installing or updating tries
right away. The reason is in `~/.surehand/migration.log`. If the move is interrupted (the computer shuts down),
the next start finishes it.

The panel's **Copy diagnostics** shows "(1.3 location, not migrated yet)" while files are still in `~/.aemcp`.

### Until After Effects restarts

An After Effects that was open during the upgrade keeps running the 1.3 extension, which reads `~/.aemcp`. So for
that time, `~/.aemcp` keeps:

- a copy of `config.json` and an empty `instances` folder, for the old extension;
- a small `server/ae-mcp.mjs` that starts the new server, for AI app settings written by 1.3;
- a link `node` to the moved Node.js;
- `MOVED.txt`, which explains all this and lists anything that stayed.

The 1.4 server accepts the old extension's token in the meantime. Settings the 1.3 panel saves in
`~/.aemcp/config.json` during this time are picked up later. Restart After Effects once to load the 1.4 extension.

If the AI calls After Effects before that restart and the old panel turns the call down, the AI is told "After
Effects is still running the previous Surehand panel (v1.3.4). Restart After Effects to finish the update." That is
all it takes: no need to re-run the installer.

Uninstalling 1.4 removes these compatibility files as well. Files of yours that stayed in `~/.aemcp` are kept.

### Backups of AI app settings

Before any AI app's settings file is changed, a backup is made next to it: the very first original as
`<file>.surehand.bak` (or the `<file>.aemcp.bak` 1.3 already made), plus a timestamped
`<file>.surehand-<time>.bak` for every change, the newest three kept. A settings file that can't be read is left
alone and reported, never overwritten.

### Claude Desktop extension (.mcpb)

The 1.4 `.mcpb` is a new extension to Claude Desktop, named Surehand MCP. After installing it, remove the old
**After Effects MCP** extension in Claude Desktop › **Settings › Extensions**.

### What 1.3 users see differently

Until you upgrade, the 1.3 panel (**AE MCP**) has no Pause AI, no approval pop-up, no ☰ screens (Chat, Connect,
Checkpoints, Activity history, Updates, Settings) and no Undo in its feed. New in 1.4 as well:
[proven edits](Proven-edits), [precomp surgery](Precomp-surgery), [project history](Project-history),
[X-ray](Project-X-ray), [Preflight](Preflight), the [stress test](Stress-test),
[versions, localization and reformat](Versions-localization-and-reformat),
[render profile, handoff and farms](Render-speed-handoff-and-farms), [chat in After Effects](Chat-in-After-Effects),
[in-chat views](In-chat-views), the [skills](Connecting-AI-apps#skills), VS Code, Windsurf / Devin Desktop and LM
Studio support, and the signed `.pkg` and Setup `.exe` installers.

## Updating within 1.4

- **In the panel:** the footer shows **· update ready** when a newer release is out. Click the version (or
  **☰ › Check for updates…**), then **Update now**.
- **From a terminal:** `node ~/.surehand/ae/server/surehand-ae.mjs update`. `update --check` only reports.
- **Claude Desktop extension:** install the new `Surehand-MCP.mcpb` from the release page.
- **Or** run the newer installer over the old one.

Then restart After Effects and your AI apps. Until After Effects restarts, the panel shows **Restart After Effects
to finish the update**, and an AI call that reaches the previous panel says the same. Restarting is all it takes.

What the updater does:

1. Downloads the server from the latest GitHub release of ConformLabs/surehand-mcp.
2. Checks it against the SHA-256 checksum published with the release.
3. Starts it and checks it reports the expected version.
4. Replaces the installed server, keeping the old one as `surehand-ae.mjs.previous`.
5. Updates the After Effects extension.

If any check fails, nothing is replaced.

The check for new versions asks GitHub at most once a day. Turn it off with `"updateCheck": false` in
`config.json` or `SUREHAND_AE_NO_UPDATE_CHECK=1`.

### Beta updates

Pre-releases are offered only when you ask for them: **☰ › Settings › Beta updates › On** in the panel,
`surehand-ae update --channel beta`, or `"updateChannel": "beta"` in `config.json`. You are then offered the newest of
the betas and the stable releases, checked and installed the same way. Turning it off (`--channel stable`) never goes
back to an older version: a newer beta stays until a newer stable release is out.

The server also checks the After Effects extension every time it starts, and installs or updates it if needed.
After Effects only loads a new extension when it starts, hence the restart.
