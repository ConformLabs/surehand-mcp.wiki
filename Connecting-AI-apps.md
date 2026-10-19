# Connecting AI apps

The installers connect every supported AI app they find. This page is for checking a connection, adding one
later, or setting up an app by hand.

In every app the server is called **`surehand-ae`**. (Version 1.3 used `after-effects`; see [Upgrading](Upgrading).)

## The quick way: the panel (new in 1.4)

1. In After Effects, open **Window › Extensions › Surehand MCP**.
2. Open the panel menu **☰ › Connect an AI app…**.
3. Each app shows **Connected**, **Connected · in use now**, **Not connected** or **Not installed**.
4. Click **Set up** next to an app. To remove the connection, click **Remove**.
5. Restart that app.

At the bottom, **Copy the settings** copies the JSON for any other MCP app (see [Other MCP apps](#other-mcp-apps)).

The Connect screen needs the server installed with an installer (`.pkg`, Setup `.exe` or the zip). With only the
Claude Desktop extension (`.mcpb`) it says so.

The same thing from a terminal:

```bash
node ~/.surehand/ae/server/surehand-ae.mjs clients
node ~/.surehand/ae/server/surehand-ae.mjs connect claude-desktop     # or claude-code, codex, cursor
node ~/.surehand/ae/server/surehand-ae.mjs disconnect cursor
```

Use the Node.js the installer used: `~/.surehand/node/bin/node` (Mac) or `%USERPROFILE%\.surehand\node\node.exe`
(Windows) if it installed a private one.

## Claude Desktop

**With an installer:** the entry goes into Claude Desktop's `claude_desktop_config.json`
(macOS: `~/Library/Application Support/Claude/`, Windows: `%APPDATA%\Claude\`).

1. Quit Claude Desktop completely: **Cmd+Q** on a Mac, tray icon › **Quit** on Windows. Closing the window is
   not enough.
2. Open it again.
3. Ask: *"Check After Effects is connected."*

A Claude Desktop that is running while its settings change can write its old settings back when it quits, and
the `surehand-ae` entry is lost. That is why the installers offer to restart it. If the tools are missing, see
[Troubleshooting](Troubleshooting#claude-desktop-doesnt-show-the-tools).

**With the `.mcpb`:** nothing else to do. Claude Desktop runs it as an extension; manage it under
**Settings › Extensions**.

## Claude Code

The installer runs `claude mcp add --scope user surehand-ae -- <node> <server>` when the `claude` command is
available, otherwise it writes the entry into `~/.claude.json`. Start a new Claude Code session afterwards.

To add it yourself:

```bash
claude mcp add --scope user surehand-ae -- /path/to/node ~/.surehand/ae/server/surehand-ae.mjs
```

## ChatGPT desktop app and Codex

Both read `~/.codex/config.toml` (or `$CODEX_HOME/config.toml`). The installer adds a marked block:

```toml
# >>> surehand-ae >>>
[mcp_servers.surehand-ae]
command = "/path/to/node"
args = ["/Users/<you>/.surehand/ae/server/surehand-ae.mjs"]
startup_timeout_sec = 20
tool_timeout_sec = 600
# <<< surehand-ae <<<
```

1. Restart the ChatGPT desktop app (or Codex).
2. In ChatGPT: **Settings › Plugins › Servers**. Turn **surehand-ae** on.

To add it by hand in the ChatGPT desktop app: **Add › MCP server › STDIO**, command = the Node path the
installer printed, argument = `~/.surehand/ae/server/surehand-ae.mjs` (written out in full).

## Cursor

The entry goes into `~/.cursor/mcp.json` (comments and trailing commas in that file are kept working).
Restart Cursor. The installer only connects Cursor if `~/.cursor` exists.

## ChatGPT on the web

ChatGPT in a browser can't start programs on your computer, so it needs a secure link (a tunnel). See
[ChatGPT on the web](ChatGPT-on-the-web).

## Other MCP apps

Any MCP app that can start a local (stdio) server works. Use **☰ › Connect an AI app › Copy the settings**, or
write it yourself:

```json
{
  "mcpServers": {
    "surehand-ae": {
      "command": "/path/to/node",
      "args": ["/Users/<you>/.surehand/ae/server/surehand-ae.mjs"]
    }
  }
}
```

- `command`: the Node.js 18 or later on your computer, or the private one in `~/.surehand/node`.
- `args`: the full path to the server. On Windows: `C:\\Users\\<you>\\.surehand\\ae\\server\\surehand-ae.mjs`.
- To load every tool up front, add `"--tools", "full"` after the server path, or see
  [What the AI can do](What-the-AI-can-do#core-tools-and-all-tools).

Apps that can only reach a server over HTTP can use `surehand-ae --http` (port 8766, token required). See
[Security](Security) before exposing it beyond your own computer.

## After connecting

Ask your AI app: *"Check After Effects is connected, then make a 1080p comp with an animated title and show me
frame 1."* The panel's status changes to **Ready · \<app name\>**, and the call appears in the panel's feed.

Your AI app may still ask you to confirm each tool call. That is the app's own setting, separate from Surehand's
modes; see [The Surehand panel](The-Surehand-panel#modes).
