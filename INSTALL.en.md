# Plugin install with screenshots

> 한국어: [INSTALL.md](INSTALL.md)

The Stata-side install (two commands) is in [README.en.md](README.en.md). This page shows the plugin install screens for Claude and ChatGPT. Read only the part for the app you use. Screenshots are from the Korean UI; button positions are the same.

Marketplace address (same for Claude and ChatGPT):

```
mhjung0822/stata-mcp
```

> Whichever method you use, run `mcp_setup` in Stata for the tools to work.

> Install with **one method only**. The marketplace install is recommended.

---

## 1. Claude — marketplace

Works in Claude Desktop and the Claude Code tab. **After installing, turn on the marketplace's auto-update (Sync automatically) and new versions arrive on their own.** It starts off; if you leave it off, update from the marketplace (Check for updates) for each new version. No need to download and upload a file again.

> If you installed from the file (`stata-mcp.plugin`) before, remove the existing **Stata MCP** on the Plugins screen first, then follow the steps below.

1. In Claude Desktop, click **Plugins** in the left sidebar

2. Click **Add** at the top right → **Add marketplace**

   <img src="images/claude-market-1.png" alt="Add marketplace in the Add menu" width="640">

3. Click **Add from repository**

   <img src="images/claude-market-2.png" alt="Add marketplace - Add from repository" width="640">

4. Enter `mhjung0822/stata-mcp` in the URL field, leave **Sync automatically** on, and click **Sync**

   <img src="images/claude-market-3.png" alt="URL field and the Sync button" width="640">

5. Click **+** (Add Stata MCP) on the **Stata MCP** entry that appears

   <img src="images/claude-market-4.png" alt="Stata MCP in the marketplace list with its add button" width="640">

   > Depending on the state of the Claude service, this screen (**Stata MCP** and its **+** button) may not appear right after you add the marketplace. If so, remove this marketplace under **Add** → **Manage marketplaces** at the top right of the Plugins screen, wait a little, and add it again from step 2. If you need it right away, download the plugin file and install it → [3-1. Claude — upload the file](#3-1-claude--upload-the-file)

6. Click **Continue** in the "This plugin includes a local MCP server" dialog

   <img src="images/claude-market-5.png" alt="Continue button in the local MCP server dialog" width="640">

> See [USAGE.en.md](USAGE.en.md) for the slash commands. In the Claude Code tab they carry the `stata-mcp:` prefix (e.g. `/stata-mcp:stata-exec`). The plugin ships the Korean skill texts; the English skill pack is in [CHAT.en.md](CHAT.en.md).

---

## 2. ChatGPT (Work · Codex) — marketplace

Works in Work and Codex in the ChatGPT desktop app. **Installed from the marketplace, the MCP connection and the skills (slash commands) are registered together.**

1. Open **Customize → Plugins** in the left menu, then click **Add** at the top right → **Add marketplace**

   <img src="images/chatgpt-market-1.png" alt="Plugins screen - Add marketplace in the Add menu" width="640">

2. Enter `mhjung0822/stata-mcp` in **Source** and click **Add marketplace** (leave the other fields empty)

   <img src="images/chatgpt-market-2.png" alt="Add plugin marketplace - Source field" width="640">

3. On the **Personal** tab, click the **+** (add) button next to **stata-mcp-chatgpt** to install it

   <img src="images/chatgpt-market-3.png" alt="Personal tab - stata-mcp-chatgpt and the + button" width="640">

4. In a new chat, ask `Is Stata MCP connected?` — if the version and working folder come back, you are connected

---

## 3. Other methods

### 3-1. Claude — upload the file

For offline use, or when the marketplace is not offered. Do not use this if you already installed from the marketplace.

> Installed from the file, it does not update automatically. For each new version, download the file again and upload it the same way.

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

7. Done when the **Stata MCP** page shows **Skills · 5** and **Connectors · 1** with the switch at the top right turned on

   <img src="images/claude-plugin-7.png" alt="Installed - Stata MCP plugin page" width="640">

### 3-2. ChatGPT — register the address only

Entering only the address gives **the MCP connection only. The skills (slash commands) are not registered automatically — you have to register them separately.** To get the skills in one go, install from the marketplace (section 2). Use this method if you changed the port.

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

4. In a new chat, ask `Is Stata MCP connected?` — if the version and working folder come back, you are connected.

> Screenshots are from the Korean UI on Mac. If you changed the port, enter that port instead of `8080` in the URL (port settings: [USAGE.en.md](USAGE.en.md) 8-4). Do not use this together with the marketplace install.
