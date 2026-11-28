# Stata MCP — Stata × Claude · ChatGPT

> 한국어: [README.md](README.md)

Stata MCP lets Claude and ChatGPT **work with you in Stata (Results window, Data Browser, graphs, and so on), on the same data**. You **exchange analysis commands and results** back and forth: ask for an analysis in chat and it runs right in your Stata, or send results you ran yourself in Stata to the AI to interpret and carry on from there. While connected, you can still use Stata on your own as usual and bring in the AI only when you need it.

[![Stata MCP — AI assistant for Stata: Claude and Stata working on the same data](images/hero.png)](https://www.youtube.com/@Stata-MCP)

▶ [Watch the demos (YouTube channel)](https://www.youtube.com/@Stata-MCP)

## Quick install

**① Two lines in Stata** (Stata 17+)

```stata
net install stata-mcp, from("https://raw.githubusercontent.com/mhjung0822/stata-mcp/main/release") replace
```

```stata
mcp_setup, install
```

**② Install the plugin in the Claude or ChatGPT desktop app**

- Plugins → **Add** → **Add marketplace** → enter `mhjung0822/stata-mcp` → install **Stata MCP**

**③ Check in a new chat**

```
What Stata version am I running?
```

From then on, start Stata and run `mcp_setup`. Step-by-step details are in sections 1–5 below.

For usage and troubleshooting after install see [USAGE.en.md](USAGE.en.md).

---

## 1. Prerequisites

| Item | Version |
|------|------|
| Stata | 17+ (19 recommended) |
| Claude Desktop or the ChatGPT desktop app | latest — [Claude](https://claude.ai/download) · [ChatGPT](https://chatgpt.com/download) |

---

## 2. Stata-side install

Two lines in Stata:

```stata
net install stata-mcp, from("https://raw.githubusercontent.com/mhjung0822/stata-mcp/main/release") replace
```

```stata
mcp_setup, install
```

- `net install …` — installs the Stata commands (ado) and the connection module
- `mcp_setup, install` — downloads the server program and the help DB (~32MB), then connects (internet connection required, first time only)

To update later, **start Stata fresh and run this before connecting**:

```stata
mcp_setup, update
```

- `mcp_setup, update` — reinstalls the latest version and also fetches the server program and help DB when they have changed. If it gives an error, run the two install lines above again

> To apply an update, **restart Stata again** and connect with `mcp_setup`.

> The Claude extension (`.mcpb`) is updated separately. When a new version is out, download the file again from section 4-1 and install it the same way.

> To change the ports (default 8080/8001), edit `BRIDGE_PORT`/`DRONE_PORT` in `.stata_mcp/stata_mcp.properties` under your home folder — the file is created automatically on first start.

> If your PC cannot run the server program, see "서버 프로그램이 실행되지 않는 PC" in [TROUBLESHOOTING.md](TROUBLESHOOTING.md) (Korean).

---

## 3. Start the server

```stata
mcp_setup
```

Connects this Stata to Claude. Run this one line each time you start Stata (on first install, `mcp_setup, install` already connects). You can start Stata and Claude in either order.

> The old command `mcp_connect` still works.

> The server shuts down automatically once both Stata and Claude are closed. You can also start it from the GUI control panel (`db mcp`) — see [USAGE.en.md](USAGE.en.md).

> On connect, Stata MCP checks once for a new version and shows a notice in the Results window if there is one (restart Stata, then run `mcp_setup, update` before connecting). Only the number of connections is counted, anonymously. To turn this off: `mcp_setup, updatecheck(off)`. Versions that are no longer supported won't connect and show a notice instead.

> ⚠️ **If `mcp_setup` says Java 17 or later is required, or a red `java.lang.UnsupportedClassVersionError` appears and the drone won't start** — Stata's bundled Java is outdated. Run `update all` in Stata, **restart Stata**, then run `mcp_setup` again. Details in the troubleshooting section of [USAGE.en.md](USAGE.en.md).

---

## 4. Install the plugin (Claude · ChatGPT)

Install it only for the app you use.

### 4-1. Install from the marketplace (Claude · ChatGPT)

In Claude it works in Claude Desktop and the Claude Code tab; in ChatGPT it works in Work and Codex in the desktop app. The steps are the same in both apps.

1. Open the Plugins screen
2. Click **Add** at the top right → **Add marketplace**
3. Enter `mhjung0822/stata-mcp` and add it
4. Install the plugin that appears

| | Claude | ChatGPT (Work · Codex) |
|---|---|---|
| 1. Plugins screen | **Plugins** in the left sidebar | **Customize → Plugins** in the left menu |
| 3. Address | **Add from repository** → enter it in URL → **Sync** | enter it in **Source** → **Add marketplace** (leave the other fields empty) |
| 4. Install | **Install** **Stata MCP** → **Continue** in the "local MCP server" dialog | the **+** (add) button next to **stata-mcp-chatgpt** on the **Personal** tab |

**2. Add → Add marketplace**

<table>
<tr><th>Claude</th><th>ChatGPT</th></tr>
<tr><td><img src="images/claude-market-1.png" alt="Claude - Add marketplace in the Add menu" width="420"></td><td><img src="images/chatgpt-market-1.png" alt="ChatGPT - Add marketplace in the Add menu" width="420"></td></tr>
</table>

**3. Address**

<table>
<tr><th>Claude</th><th>ChatGPT</th></tr>
<tr><td><img src="images/claude-market-2.png" alt="Claude - URL field and the Sync button" width="420"></td><td><img src="images/chatgpt-market-2.png" alt="ChatGPT - Source field and the Add marketplace button" width="420"></td></tr>
</table>

**4. Install** (in ChatGPT you must click the **+** button)

<img src="images/chatgpt-market-3.png" alt="ChatGPT - stata-mcp-chatgpt and the + button on the Personal tab" width="640">

> Screenshots are from the Korean UI; button positions are the same. Run `mcp_setup` (step 3) in Stata for the tools to work. In Claude, leave **Sync automatically** on and new versions arrive on their own. See [USAGE.en.md](USAGE.en.md) for the slash commands. In the Claude Code tab they carry the `stata-mcp:` prefix (e.g. `/stata-mcp:stata-exec`). The plugin ships the Korean skill texts; the English skill pack is in [CHAT.en.md](CHAT.en.md).

### 4-2. Other methods

<details>
<summary><b>Claude — upload the file</b> (offline, or when the marketplace is not offered)</summary>

1. [Download `stata-mcp.plugin`](https://raw.githubusercontent.com/mhjung0822/stata-mcp/main/claude-plugins/stata-mcp.plugin)

   <img src="images/claude-plugin-1.png" alt="stata-mcp.plugin in the Downloads folder" width="640">

2. In Claude Desktop, click **Plugins** in the left sidebar

3. Click **Add** at the top right → **Upload plugin**

   <img src="images/claude-plugin-3.png" alt="Plugins screen - Upload plugin in the Add menu" width="640">

4. **Drag** the downloaded file onto this screen, or pick it with Browse

   <img src="images/claude-plugin-4.png" alt="Upload plugin screen" width="640">

5. When the preview shows **stata-mcp**, click **Upload**

   <img src="images/claude-plugin-5.png" alt="File selected - preview and Upload button" width="640">

6. In the "This plugin includes a local MCP server" dialog, click **Continue**

   <img src="images/claude-plugin-6.png" alt="Local MCP server notice" width="640">

7. Done when the **Stata MCP** page shows **Skills · 11** and **Connectors · 1** with the switch at the top right turned on

   <img src="images/claude-plugin-7.png" alt="Installed - Stata MCP plugin page" width="640">

> To update, upload the new `.plugin` file the same way.

</details>

<details>
<summary><b>ChatGPT — register the address only</b> (MCP connection only · if you changed the port)</summary>

1. In the ChatGPT desktop app, click your **profile** at the bottom left → **Settings** → open **Integrations → Plugins** in the left list.

   <img src="images/chatgpt-mcp-1.png" alt="ChatGPT Settings - Plugins" width="640">

2. Open the **MCP** tab at the top, then click **Add** (top right) → **Add MCP server**.

   <img src="images/chatgpt-mcp-2.png" alt="MCP tab - Add - Add MCP server" width="640">

3. Fill in the form as below and click **Save** at the bottom right.
   - **Name**: `Stata-mcp` (any name is fine)
   - **Type**: select **Streamable HTTP**
   - **URL**: `http://127.0.0.1:8080/mcp`
   - Leave the bearer token, headers, and env-var headers fields **empty**

   <img src="images/chatgpt-mcp-3.png" alt="Connect to a custom MCP - example" width="640">

4. In a new chat, type `What Stata version am I running?` — if the version comes back, you are connected.

> Screenshots are from the Korean UI on Mac. If you changed the port (see section 2), enter that port instead of `8080` in the URL. Do not use this together with the marketplace install.

</details>

### 4-3. Also use it in Claude chat (optional)

The chat surface uses the extension and the skill zip instead of the plugin — see [CHAT.en.md](CHAT.en.md). Skip this if you only use Claude Desktop or Claude Code.

---

## 5. Connection test

Start with both Stata and Claude Desktop **fully quit** — closing the Claude window
leaves it running in the background, so quit via the tray icon → **Quit** on Windows,
or **⌘Q** on Mac. Then start them in this order:

```
1. Start Stata → run mcp_setup
2. Start Claude Desktop
```

Either order works.

Then, in a Claude Desktop conversation (or the Claude Code tab) or a new ChatGPT chat, type either of these:

```
What Stata version am I running?
```

```
/stata-setup
```

If the version and edition come back (e.g. StataNow/MP 19.5), the installation is complete. `/stata-setup` also checks the environment and working folder in one go (in the Claude Code tab: `/stata-mcp:stata-setup`).

If not, check in order:

1. Stata Results window — does the `mcp_setup` output say `Ready for commands`? (if not, see step 3, Start the server)
2. Claude: **Plugins** in the left sidebar — is **Stata MCP** switched on? (for chat: Settings → Extensions). If it is on but nothing works, fully quit and relaunch Claude Desktop
3. ChatGPT: **Customize → Plugins** — is **stata-mcp-chatgpt** in the installed list?

For everyday usage see [USAGE.en.md](USAGE.en.md) — startup order, control panel, push notifications, help lookup, troubleshooting. Rare environment issues: [TROUBLESHOOTING.md](TROUBLESHOOTING.md) (Korean).

---

## Notice

- Each connection is counted anonymously. To turn this off: `mcp_setup, updatecheck(off)`.
- This service may be discontinued or changed depending on circumstances.

---

## License

Copyright (c) 2026 [JasonTG, Inc.](https://www.jat.co.kr/) and mhjung0822

Free for personal use and for non-commercial research and education, including non-profit institutions. Any other use, and redistribution, modification or resale without permission, is not permitted. The software is provided "as is", with no warranty or liability for its use or for any results of analyses. Terms may change in a new version. See [LICENSE](LICENSE) for the full text.

Stata is a registered trademark of StataCorp LLC. This project is an independently developed tool and is not affiliated with or endorsed by StataCorp LLC.
