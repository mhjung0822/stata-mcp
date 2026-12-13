# Stata MCP — Stata × Claude · ChatGPT

> 한국어: [README.md](README.md)

Stata MCP lets Claude and ChatGPT **work with you in Stata (Results window, Data Browser, graphs, and so on), on the same data**. You **exchange analysis commands and results** back and forth: ask for an analysis in chat and it runs right in your Stata, or send results you ran yourself in Stata to the AI to interpret and carry on from there. While connected, you can still use Stata on your own as usual and bring in the AI only when you need it.

[![Stata MCP — AI assistant for Stata: Claude and Stata working on the same data](images/hero.png)](https://www.youtube.com/@Stata-MCP)

▶ [Watch the demos (YouTube channel)](https://www.youtube.com/@Stata-MCP)

## Install

**① Two lines in Stata** (Stata 17+)

```stata
net install stata-mcp, from("https://raw.githubusercontent.com/mhjung0822/stata-mcp/main/release") replace
mcp_setup, install
```

**② Install the plugin in the Claude or ChatGPT desktop app**

Marketplace address:

```
mhjung0822/stata-mcp
```

| | Claude | ChatGPT (Work · Codex) |
|---|---|---|
| 1. Plugins screen | **Plugins** in the left sidebar | **Customize → Plugins** in the left menu |
| 2. Add marketplace | **Add** → **Add marketplace** → **Add from repository** | **Add** → **Add marketplace** |
| 3. Enter the address | enter **`mhjung0822/stata-mcp`** in URL → **Sync** | enter **`mhjung0822/stata-mcp`** in **Source** → **Add marketplace** |
| 4. Install | **Install** **Stata MCP** → **Continue** | the **+** (add) button next to **stata-mcp-chatgpt** on the **Personal** tab |

- **In Claude, turn on the marketplace's auto-update (Sync automatically) and new versions arrive on their own** — it starts off; if you leave it off, update from the marketplace (Check for updates) for each new version. In ChatGPT, update the plugin for each new version (no reinstall needed)
- Use **only one** of the two: the marketplace or the file (`stata-mcp.plugin`). If you installed from the file before, remove the existing Stata MCP plugin first, then install from the marketplace
- Screenshots and other install methods: [INSTALL.en.md](INSTALL.en.md)

**③ Check in a new chat** — use either one

Way 1 (recommended) — also applies instructions, opens the app and receives pushes

```
/stata-setup
```

Way 2 — just ask

```
Is Stata MCP connected?
```

- Just asking is enough to use the Stata tools. `/stata-setup` also applies your working instructions, opens the Stata MCP app, starts receiving pushes and tells you about new versions, all at once (in the Claude Code tab: `/stata-mcp:stata-setup`). See [USAGE.en.md](USAGE.en.md) 2-2 for the difference

From then on, run `mcp_setup` in Stata and `/stata-setup` in Claude.

What changed in the new version is on the [news page](https://mhjung0822.github.io/stata-mcp/news/) (Korean).

---

## Documents

- [INSTALL.en.md](INSTALL.en.md) — plugin install with screenshots
- [USAGE.en.md](USAGE.en.md) — usage · updating · control panel · settings
- [CHAT.en.md](CHAT.en.md) — using it in Claude chat
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — when it does not connect · troubleshooting (Korean)

---

## Notice

- Each connection is counted anonymously. To turn this off: `mcp_setup, updatecheck(off)`.
- This service may be discontinued or changed depending on circumstances.

---

## License

Copyright (c) 2026 [JasonTG, Inc.](https://www.jat.co.kr/) and mhjung0822

Free for personal use and for non-commercial research and education, including non-profit institutions. Any other use, and redistribution, modification or resale without permission, is not permitted. The software is provided "as is", with no warranty or liability for its use or for any results of analyses. Terms may change in a new version. See [LICENSE](LICENSE) for the full text.

Stata is a registered trademark of StataCorp LLC. This project is an independently developed tool and is not affiliated with or endorsed by StataCorp LLC.
