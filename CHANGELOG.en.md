# Changelog

Changes in each version, newest first.

## 0.15.0 (2026-12-13)

- **Usage guide added** — A guide now shows what Stata MCP can do and how to use each feature. Pick what you want to do and it shows what to say to Claude. Open it from the app's Usage tab or at https://mhjung0822.github.io/stata-mcp/guide/.
- **Survey metadata search (beta)** — Ask Claude which variables a survey has, how each was measured, and how to build the analysis data with Stata commands. It currently covers the Korea Health Panel (KIHASA · National Health Insurance Service, cohort 2 waves 1–6) and the Panel Study on Korean Children (KICCE, waves 1–16). For the Panel Study on Korean Children, the metadata (variable search · measurement) can be used but is still being verified, and data-building commands are in preparation. This is a beta. The metadata was built with care, but not every possible error has been reviewed — always check the metadata, the data structure (files, merge keys, waves), and the data-building commands and their logic (variable definitions, who was asked, missing values) against the institution's codebook and user guide. It does not provide the raw data or statistics computed directly from the raw data. **It is provided by JasonTG and may change or end at any time, depending on agreements with the survey institutions or company policy.** Survey institutions that need to discuss this can contact mhjung0822@gmail.com. Anything that looks wrong can be reported to the metadata team through Claude.
- **One Stata MCP app · push received automatically** — The Variables, push and workflow apps are tabs in one screen. Open it with `/stata-app` or "open the app". JasonTG provides the relay server, so push results arrive automatically from the start with no setup. Turn it off in Settings → push.
- **Settings added** — A Settings tab on the right of the app shows and changes start instructions, working instructions, push receiving, and updates · notices. The instruction system changed too — startup steps used to be fixed, and instructions lived in a `stata-instruction` skill uploaded to your account, which was awkward to edit. Now start and working instructions are managed in one place in Settings, so you can edit them freely. Delete any old `stata-instruction` skill, since it overlaps with the instructions.
- **`/stata-setup` starts with your saved settings and instructions** — `mcp_setup` in Stata and `/stata-setup` in Claude load your saved settings, start instructions and working instructions, and start accordingly. The default start instructions include a cat greeting in the Stata Results window and in the chat — when you see the cat on both sides, everything is connected.
- **Lower token use** — Tools and `/` commands were consolidated, so Claude reads 24% less Stata tool text in every conversation than in 0.14.1, leaving room for the survey metadata tools.
  - Removed: `/stata-vars` · `/stata-push` · `/stata-workflow` · `/stata-help` · `/stata-data-context` · `/stata-data-fullcontext` · `/stata-graph-export` — just ask in words.
  - New: `/stata-app`
- **Easier updates** — If a new version or notice is out, Claude tells you at `/stata-setup`. Say "download it" and Claude downloads it for you; restart Stata and run `mcp_setup` when convenient. If something goes wrong, roll back in the app's Settings → Update · Notices.
- Other changes
  - If Stata is not connected, `/stata-setup` says so and stops.
  - When a graph image is needed, Claude saves it as a PNG in the working folder.
  - If things get tangled, `mcp_setup, install clear` reinstalls from scratch.
  - `mcp_setup, status` shows connection, versions and setting locations on one screen. The control panel (`mcp`) now has two tabs.
  - Command output in Stata is now in English. Update and notice messages appear in Korean when Stata is in Korean.
  - Variables picked in the Variables app that are not in the current data are reported, and Claude continues with the rest.

**Upgrading from 0.14.1 (this time only)** — Restart Stata and run `mcp_setup, update` before connecting with `mcp_setup`. Restart Stata once more, connect with `mcp_setup`, then **update the plugin too** (required this time — the skills changed). In Claude, update from the marketplace (Check for updates) and turn on auto-update (Sync automatically) so later versions arrive on their own. In ChatGPT, update the plugin (no reinstall needed). You will not need the Stata-side procedure again.

## 0.14.1 (2026-11-30)

- When you connect, Stata now suggests installing the plugin from the marketplace. A marketplace install brings the skills along, and with auto-update turned on it updates when a new version comes out.
- If you already installed from the marketplace, turn the message off with `mcp_setup, hidenotice`.
