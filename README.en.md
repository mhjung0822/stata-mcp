# Stata MCP — Stata × Claude · ChatGPT

> 한국어: [README.md](README.md)

Stata MCP lets Claude and ChatGPT **work with you in Stata (Results window, Data Browser, graphs, and so on), on the same data**. You **exchange analysis commands and results** back and forth: ask for an analysis in chat and it runs right in your Stata, or send results you ran yourself in Stata to the AI to interpret and carry on from there. While connected, you can still use Stata on your own as usual and bring in the AI only when you need it.

[![Stata MCP — AI assistant for Stata: Claude and Stata working on the same data](images/hero.png)](https://www.youtube.com/@Stata-MCP)

▶ [Watch the demos (YouTube channel)](https://www.youtube.com/@Stata-MCP)

## Install

**① Two lines in Stata** (Stata 17+)

```stata
net install stata-mcp, from("https://raw.githubusercontent.com/mhjung0822/stata-mcp/main/release") replace
```

```stata
mcp_setup, install
```

**② Install the plugin in the Claude or ChatGPT desktop app**

- Plugins → **Add** → **Add marketplace** → enter `mhjung0822/stata-mcp` → install **Stata MCP**
- **Installed from the marketplace, it updates automatically when a new version is out**
- If you installed from the file (`stata-mcp.plugin`) before, remove the existing Stata MCP plugin first, then install from the marketplace
- Screenshots and other install methods: [INSTALL.en.md](INSTALL.en.md)

**③ Check in a new chat**

```
What Stata version am I running?
```

From then on, start Stata and run `mcp_setup`.

---

## Update

Start Stata fresh and run this before connecting:

```stata
mcp_setup, update
```

- When it finishes, restart Stata again and connect with `mcp_setup`

---

## If it does not work

1. Stata Results window — does the `mcp_setup` output say `Ready for commands`?
2. The app's Plugins screen — is Stata MCP installed and switched on?
3. Fully quit the app and relaunch it (tray icon → **Quit** on Windows, **⌘Q** on Mac)

Still stuck? See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) (Korean).

---

## Documents

- [INSTALL.en.md](INSTALL.en.md) — plugin install with screenshots
- [USAGE.en.md](USAGE.en.md) — usage · control panel · settings
- [CHAT.en.md](CHAT.en.md) — using it in Claude chat
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — troubleshooting (Korean)

---

## Notice

- Each connection is counted anonymously. To turn this off: `mcp_setup, updatecheck(off)`.
- This service may be discontinued or changed depending on circumstances.

---

## License

Copyright (c) 2026 [JasonTG, Inc.](https://www.jat.co.kr/) and mhjung0822

Free for personal use and for non-commercial research and education, including non-profit institutions. Any other use, and redistribution, modification or resale without permission, is not permitted. The software is provided "as is", with no warranty or liability for its use or for any results of analyses. Terms may change in a new version. See [LICENSE](LICENSE) for the full text.

Stata is a registered trademark of StataCorp LLC. This project is an independently developed tool and is not affiliated with or endorsed by StataCorp LLC.
