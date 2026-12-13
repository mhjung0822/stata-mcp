# Usage Guide

> 한국어 문서: [USAGE.md](USAGE.md)

For installation, see [README.en.md](README.en.md).

---

## 1. Start and stop

### 1-1. Startup order

```
1. Start Stata → mcp_setup (server + drone in one go)
2. Start Claude Desktop → /stata-setup in a new conversation
```

You can start Stata and Claude in either order. From there, ask for Stata work in the chat, or send results from Stata to Claude with `llm push`.

### 1-2. Full shutdown (server + drone)

```stata
mcp_setup, shutdown
```

Disconnects this Stata (same as the control panel's [Shutdown] button). The server stops once no Stata is connected and no Claude is open.

### 1-3. Automatic shutdown

Once no Stata is connected and no Claude is open, the server stops by itself 1 second later (default). While Claude stays open, the server keeps running even if you quit and restart Stata. Use the second tab of the control panel (8-2) to turn this off (keep the server running) or adjust the wait time, or use the command:

```stata
mcp_watchdog, grace(120)
mcp_watchdog, enabled(0)
```

- `grace(120)` — wait 120 s after the stop condition is met, then stop the server
- `enabled(0)` — disable automatic shutdown (the server stays)

> The stop condition can be changed with `stata.mcp.watchdog.mode` in the settings file (8-4) — `both` (default: neither Stata nor Claude), `stata` (no Stata), `client` (no Claude).

> To stop only the server, `mcp_server, stop` also works.

---

## 2. Checking the connection

### 2-1. On the Stata side

If `mcp_setup` finishes without errors, you are connected. The command below shows connection, versions and setting locations on one screen.

```stata
mcp_setup, status
```

### 2-2. On the Claude side — just ask, or /stata-setup

There are two ways to check the connection — **use either one**. Way 1 is `/stata-setup`, way 2 is asking "Is Stata MCP connected?".

| | Way 1 · /stata-setup (recommended) | Way 2 · just ask |
|---|---|---|
| Connection check | Version and working folder + a cat greeting | Version and working folder in one line |
| Stata work (analysis · help · Variables app …) | Works right away | Works right away |
| Working instructions · start instructions | Read and applied automatically | Applied when you ask "apply my working instructions" |
| Stata MCP app | Opens automatically (can be turned off in Settings) | Opens when you ask "open the app" |
| Push auto-receive | This conversation starts receiving | Starts when you ask "turn push auto-receive on" |
| New version · notice | Mentioned once | Not mentioned (see Settings → Update · Notices in the app) |

**Starting with `/stata-setup` is recommended.** If you start by just asking, these are quietly left out of the conversation:

- Your working instructions and start instructions are not applied — Claude answers its default way
- Start settings you changed in the Settings tab (open the app · ask about the working folder) are not used
- Even with push auto-receive on, this conversation does not receive — results only pile up in the list

For a quick question or a few commands, just asking is enough. You can turn each missing piece on by asking ("apply my working instructions", "turn push auto-receive on").

Type `/stata-setup` in a new conversation (in the Claude Code tab, `/stata-mcp:stata-setup`) and everything starts at once from your saved settings.

- A cat greets you in the Stata Results window and in the chat
- Claude reads the start instructions and working instructions and follows them (2-5)
- The Stata MCP app opens in the side panel (chapter 4)
- Push results start arriving automatically (chapter 7)
- If there is a new version or notice, Claude mentions it once (8-1)

If Stata is not connected, the cat says Stata hasn't arrived yet and setup stops. Run `mcp_setup` in Stata, then `/stata-setup` again.

Whether to open the app at start, ask when the working folder differs, and receive pushes is set in the app's **Settings** tab. You can also just say "don't open the app at start".

### 2-3. First-run MCP server approval

The first time you use a new MCP server, an **approval prompt** appears (`Trust this MCP server?` / `Approve` and the like). Tools only work after you approve; once approved, it's automatic afterwards.

### 2-4. Working folder

`/stata-setup` asks whether to switch Stata's working folder when it differs from Claude's working (shared) folder. To always match it without asking (auto) or never touch it (off), change it in the Settings tab. After that, if you move the working folder with `cd` in Stata, Claude notices and tells you.

### 2-5. Start instructions and working instructions

The instructions Claude follows are stored on this PC as two documents.

| Document | Contents |
|---|---|
| Start instructions | What to do at `/stata-setup`, the greeting |
| Working instructions | How to show results, depth of interpretation, how to handle graphs |

Both come built in and **you edit them by asking**:

```
show me the instructions
add: keep interpretations short
change the greeting
undo what you just changed
reset the instructions to default
turn the instructions off
```

You can also edit them directly in the app's **Settings** tab. Changes apply from the next `/stata-setup`. If you made your own `stata-instruction` skill, move its content into the working instructions and delete the old skill.

> If it does not connect, see chapter 9, Troubleshooting.

---

## 3. Commands

### 3-1. Requesting commands

Ask for Stata work in plain language in the chat:

```
Load the auto dataset and regress price on mpg and weight
```

Claude then works through this flow:
1. Runs `sysuse auto, clear` / `regress price mpg weight` etc. in Stata
2. Receives the Stata results (output, r()/e()) and summarizes them in the chat
3. If a graph was drawn and an image is needed, Claude saves `g_….png` in the working folder with `graph export`
4. Follow-up questions/instructions are welcome (e.g. "plot the residuals too")

Claude reads the Stata return code to tell success from failure; on a syntax error it checks the help itself and retries.

### 3-2. Long-running commands (async) — set it running and keep talking

Slow commands like bootstrap / simulate / mi impute run in the background. There are three ways, and you pick one — they are not steps: ① just ask (Claude runs it asynchronously if it looks long, otherwise right away) ② say so directly, e.g. "this takes a while, run it asynchronously" ③ `/stata-async command` (the command as written, no interpretation):

```
Run a 300,000-rep bootstrap → (immediately) "Started. Feel free to do other things while it runs."
   ... chat freely in the meantime (model questions, writing, planning the next analysis) ...
Done → it arrives in the conversation on its own and Claude summarizes it → table + interpretation
```

- Other Stata commands during the run get an immediate `busy` response (no waiting, chat never blocks)
- The completed result (full output + return code + elapsed time) goes to the push store and arrives in the conversation as "[push] 새 결과" as soon as it finishes (in Summarize now — in Keep, you pick it in the push app and send it, 7-3). If you turned auto-receive off, say "check the push results" or use `/stata-pull`
- Stored r()/e() results are preserved exactly as in a normal run
- One job at a time (the Stata engine is single-threaded)

### 3-3. Graphs / saved files

| Kind | Where it goes |
|---|---|
| Graphs | `g_...png` in the working folder when an image is needed ("save the graph as a PNG") |
| Saved files (`save`/`export` etc.) | exactly the path you specified in Stata |

- Graphs are drawn in Stata's Graph window. **Claude cannot see that window**, so a graph is saved as a PNG when it goes into a document or slides, or when Claude has to look at it and judge
- The PNG goes into the working folder as `g_date_time.png` (the time it was drawn), and Claude tells you the path
- "Put this graph in Word (PowerPoint)" — saved as a PNG, then the file is attached to the document (Claude does not look at the picture). "Look at this graph for outliers" — Claude reads the picture as an image and judges
- For Claude to use the PNG file, first set a shared folder in Claude; Stata's working folder must be that folder (2-4)
- Write your scheme, size and font in the working instructions and graphs come out that way every time

### 3-4. Help / environment lookup

Tools Claude uses to check Stata syntax on its own — you rarely call them yourself, but they respond to plain language too:

```
"What options does xtreg have?"              → help overview (model list)
"Details on the vce option of xtreg fe"      → just that option's detail
"What command is su again?"                  → abbreviations resolved automatically (su→summarize, standard Stata rules)
"Find commands about cluster-robust errors"  → local keyword search → candidate commands + one-line descriptions
"Show the Stata environment/version"         → version, edition (BE/SE/MP), OS, working folder
"Summarize the current data"                 → data file, observations, variable list
"Tell me e(N) of that regression"            → one stored result (r(mean) · e(b) · macros · scalars too)
"Which results does regress leave?"          → stored-result names and meanings from the help
```

- Help returns only the part you need, cascading down — overview → model (`fe`) → option (`fe.vce`) · examples · stored results
- The DB is downloaded by `mcp_setup`, so lookups **answer instantly even while a long command is running**, with no internet needed at query time
- Help for community packages (SSC etc.) works too, if installed — use the full command name
- Refresh the help DB with `mcp_setup, updatedb` (or the control panel's [Update help DB]) — it is regenerated on the distribution side to track Stata updates

### 3-5. Rules Claude always follows

Stata MCP gives Claude the same basic rules in every connected conversation. They apply even without `/stata-setup` and cannot be changed by instructions.

| Rule | What it means |
|---|---|
| Answer from real results | Numbers only from what Stata actually returned; says so when something could not be checked |
| Protect your data | Asks first before a command that discards data or overwrites a file (drop · clear · collapse · save, replace), unless you asked for it |
| Syntax from the help | When unsure about options or syntax, checks the Stata help instead of memory |
| Workflow only when asked | Uses the workflow only when you ask for it or your instructions say so |

---

## 4. The Stata MCP app and / commands

### 4-1. The Stata MCP app

The Stata MCP app holds the Variables app, push app and workflow app as tabs in one screen; **Settings** and **Usage** on the right change instructions, push and updates and show how to use Stata MCP.

| App | What it does |
|---|---|
| Variables app | Pick variables while seeing names and labels (chapter 5) |
| push app | The list of results sent from Stata (chapter 7) |
| workflow app | Analysis by a set procedure (chapter 6) |
| Settings | Start instructions / working instructions / push / Update · Notices — four tabs (2-5, 7-3, 8-1) |
| Usage | How to use Stata MCP |

**How to open it**

- `/stata-setup` opens it (can be turned off in Settings)
- `/stata-app`, or "open the app"
- Type the address: `http://127.0.0.1:8080/app` (in the Claude Desktop browser panel or any browser; it opens only on the same PC)

### 4-2. / commands

Start a conversation with `/stata-setup`. The rest, as needed:

- `/stata-exec command` — run exactly as given, no edits or inference
- `/stata-async command` — fire off long jobs (~30s+) and keep talking; the result arrives in the conversation on its own
- `/stata-pull` — fetch push results (search with `history keyword`; reading preserves items)
- `/stata-app` — open the Stata MCP app

In the Claude Code tab the names are prefixed with `stata-mcp:` (e.g. `/stata-mcp:stata-exec`). Everything else, just ask — "open the variable page", "run it as a workflow", "find the help for regress", "summarize the current data".

**Natural language vs / commands — same job, two styles**

| What you want | In plain language | With a / command | Notes |
|---|---|---|---|
| Open data | "Open the auto dataset" | `/stata-exec sysuse auto` | If you know the exact command,<br>the command is faster and precise |
| Run a test | "Test for heteroskedasticity" | `/stata-exec estat hettest` | Plain language if you want interpretation,<br>command if you just want the output |
| Long-running job | "Run a 5000-rep bootstrap" | `/stata-async bootstrap, reps(5000):`<br>`regress price mpg weight foreign` | exec blocks the chat to the end —<br>go async from the start if it's long |
| Collect results | "Get the result I just pushed" | `/stata-pull` | search with `history keyword`,<br>re-fetch with `<id>` |
| Save a graph | "Save the graph as a PNG" | `/stata-exec graph export "g1.png"` | use the command to<br>choose the file name |

In short: **plain language = your request is interpreted and handled** / **a / command = the intended action, performed verbatim**.

### 4-3. Survey metadata search (beta)

Ask Claude which variables a survey has, how each was measured (question · options · missing codes · changes across waves), and how to build the analysis data with Stata commands. It currently covers the Korea Health Panel (KIHASA · National Health Insurance Service, cohort 2 waves 1–6) and the Panel Study on Korean Children (KICCE, waves 1–16).

```
find the smoking variables in the Korea Health Panel
how was s3 measured?
how do I follow child smartphone ownership from wave 8 to 13?
```

- It does not provide the raw data or statistics computed directly from the raw data. Claude tells you which file holds the variable and how to handle missing values and names across waves, up to the data-building commands (Stata)
- It is a beta. **It is provided by JasonTG and may change or end at any time, depending on agreements with the survey institutions or company policy.** The metadata was built with care, but not every possible error has been reviewed. Always check the metadata, the data structure (files, merge keys, waves), and the data-building commands and their logic (variable definitions, who was asked, missing values) against the institution's codebook and user guide. Survey institutions that need to discuss this can contact mhjung0822@gmail.com
- If something looks wrong or differs from the official documents, ask Claude to report it to the metadata team. In scope: metadata, data structure, data-building commands and their logic, and descriptive statistics of the data you built; results or interpretation of estimation commands are out of scope. Command errors are usually a path or file name problem, so check that first. Claude shows the organized message and files it after you confirm, and gives you a ticket number. What is kept: the message, the chosen kind, the time and connection details. Contact details are sent only if you choose; the metadata team may contact you if more context is needed. The message and contact details are not shared outside and are used only to improve metadata search and commands. Contact details are deleted one year after the report is handled. Fixes may be announced in notices or release notes, but the specific content of the feedback is not made public

※ For the Panel Study on Korean Children, the metadata (variable search · measurement) can be used but is still being verified, and data-building commands are in preparation.

---

## 5. The Variables app — pick variables while seeing names and labels

Instead of switching to the Stata window to check variable names, keep a variable list next to Claude and use what you pick there directly in your analysis.

<img src="images/vars-page-cowork.png" alt="Claude Desktop — the Claude chat in the middle, the Variables app in the browser panel on the right (model price length c.weight##i.foreign)" width="900">

**How to open it**

- The **Variables** tab of the Stata MCP app (4-1)
- "open the variable page"

**What you can do there**

- See every variable's name, storage type, display format and label at a glance. Variables with value labels have a ▶ on the row; the ▶ in the header expands or collapses all of them. `A−`/`A+` at the top right changes the text size, `?` shows the help
- Search — name, label, value labels, and typing "numeric" or "string" keeps only that type
- The input box has two fields, **Selection** and **Model**; switch between them with `Selection | Model` at the top. Each field keeps its own value
- **Selection** — the variable list for tasks with no roles (summary statistics, tabulations, graphs …). Press ✔ on a row, or type a name in the field and press Enter to make a chip (several separated by spaces; pasting works). Ranges `rep78-foreign`, wildcards `wt*` and `_all` work too, and `Expand` turns them into variable names. The header ✔ selects every variable currently shown
- **Model** — the regression model in Stata syntax on one line (`price mpg i.rep78 c.weight##i.foreign`). The first chip is Y (only one), the rest are X. Pressing a row's `Y`·`X`·`i.` tag rewrites the line as well. `To model →` moves the selection list into the line, and `Recent ▾` brings back a line you used before. Variables in the model are added to the selection list too (not the other way round)
- Interaction terms such as `c.length#i.foreign` or `c.length##foreign` go in as one chip. On confirm, a variable without a prefix inside # gets `i.` (`c.length##foreign` → `c.length##i.foreign`) so the chip shows what Stata reads. In the model, `Expand` unfolds prefixes too: `i.(rep78-trunk)` → `i.rep78 i.headroom i.trunk`
- Click a chip to edit it in place, × to remove it, drag to reorder. Type a few letters of a name and candidates appear underneath (↑↓ to choose, Tab or Enter to fill)
- A variable that does not exist becomes a warning chip; `Drop n errors` removes them all at once
- Press the `Selection n`·`Model n`·`Y`·`X`·`i.` badges to see only those variables. Drag the right edge of the `Variable` header to resize the columns; `↻` re-reads anything you changed directly in the Stata window

**How Claude uses it**

- "Summary statistics for the selected variables" → `summarize` on the variables in the selection field
- "Run the model" → `regress` with the model line exactly as written. If the line is empty, Claude asks which variables to use
- If both are empty, Claude does not guess — it asks you to pick variables in the page or name them
- The other way round, say "tag price as Y and mpg weight as X" or "make rep78 i." in chat and Claude sets the tags in the Variables app — the app and Claude work both ways

Commands run through Claude (creating, dropping, renaming or labelling variables) show up in the page immediately. Commands typed directly in the Stata window appear after you press `↻` or after the next command through Claude. Opening a different dataset clears the selection; the model comes back if that data has one stored. The model line (with the 5 in `Recent ▾`) is stored inside the data, so once you `save` it you do not have to set it up again when you work with the same data.

The model takes only one Y. Models with several endogenous variables (SEM etc.) cannot be set in the Variables app yet.

---

## 6. Workflow — analysis by a set procedure (beta)

The server asks you step by step about a panel analysis, runs it as answered and produces the report. Two procedures exist for now — **panel analysis** (linear panel models FE · RE · CRE, estimation and tests) and **panel data build** (wave files in the working folder into one panel). It is a beta: wording and order may change.

**The procedures are standardized on recent papers and methodology, and the papers they rest on are cited as references in the report (APA style).** Panel analysis needs **Stata 19 or later** (`xtreg, cre` · `estat mundlak`); with an older version it tells you at the start.

<img src="images/workflow-page-cowork.png" alt="Claude Desktop — in the chat on the left Claude hands a newly created variable to the workflow; the workflow page in the browser panel on the right asks the first question" width="900">

**How to open it**

- "run it as a workflow" — it first asks which procedure. You can name the procedure and variables, as in "FE analysis of lnwage on age tenure in the workflow"
- The **workflow** tab of the Stata MCP app
- With a browser panel (Claude Code · Claude Desktop) the workflow page opens in the panel on the right; in plain chat the same questions come as chat questions

**The page**

- Step chips at the top: `Start → Model → Panel → Variables → Report → Check → Confirm run`. Press a chip to go back to that step
- Each box has a question, the options and their explanation, with `Back` `Restart` `OK` underneath
- The first question offers **Step by step** (the four steps with explanations, one after another) or **Proceed with defaults** (keep the defaults, only check the settings, confirm once before running)

**Together with the chat**

- While answering in the page you can write in chat "drop grade in the workflow" or "where is the workflow now" and Claude applies it to the current box
- If a variable has to be created first, create it in chat and hand it to the workflow (the picture above: a log-wage variable is created and handed over, then the page continues)
- If the Variables app has a model (Y · X), the variable step takes it and only asks you to confirm; Y · X chosen in the workflow go back into the Variables app's model

**What the check looks at**

- Variables: log variables · continuous variables with value labels · categorical variables with too many levels · variables with a single value · integers that look like codes
- Panel: string time · id (suggests converting to numbers) · duplicates · declaration mismatch
- With fewer than 50 clusters, a wild cluster bootstrap table is added to FE

**Saved setup**

- A finished setup is stored in the data (and in the file once you `save`). Start again with the same data and choose 「Run after diagnostics · Run without diagnostics · Edit step by step」; 「Change settings」 at the run confirmation re-asks just one step

**The result**

- When the run finishes the report page opens — settings, result tables, sensitivity analysis, references. The HTML is saved in the working folder automatically
- The save box in the report offers `Save Word` `Save Hangul` `Save do-file` `Save all`, and the reproduction code can be saved separately. The documents contain the result tables and the sensitivity analysis, without interpretation — that is the researcher's part; ask Claude in chat when you want it

---

## 7. Push app — from Stata to Claude

### 7-1. llm push — Push from the Stata GUI (both directions)

Analyze directly in the Stata GUI, then send the results to Claude:

```stata
sysuse auto, clear
regress price mpg weight
llm push
```

Variants:

- `llm push` — pushes r()/e() (added to the store + instant notification)
- `llm push > regress price mpg weight` — runs the command after `>`, pushes the output screen + r()/e()
- `llm push, note(main spec for slides) > regress ..., robust` — attaches a note in plain language (easy to find later)
- `llm push, req(interpret the coefficients) > regress ...` — sends a request for Claude along with the result. In the conversation that turned receiving on (the one that ran /stata-setup) it arrives as "[push] 새 결과 #n — interpret the coefficients" and Claude does just that (it overrides the push app's 「요청」 box). Quotes are fine too: `req("coefficients as a table")`
- `llm push, clear` — clears unread items and pushes fresh (cleanup)

- `llm push` **stores** the result, and Claude receives it right away and summarizes it (7-3)
- Claude picks up unread items one by one — push several times in a row and they accumulate in order

### 7-2. The push store — reading does not delete

Retrieved results are not deleted, only **marked as read**. Everything is kept for the session and can be recalled in plain language:

```
"Show me that bootstrap result again"        → found in the history (table of contents) and re-fetched
"Find the ones I ran with robust"            → keyword search over commands, output, and notes
"Tag result #3 with a 'final spec' note"     → attaches a note (searchable)
"Save all results so far to a file"          → writes a snapshot file in the working folder
"Load the file I saved yesterday"            → reloads the snapshot (continue where you left off)
```

- Quitting Stata clears the list. If the connection drops suddenly, everything comes back when you reconnect; to keep results after a normal quit, save them to a file
- If the server is briefly down, results are kept and delivered later (nothing is lost)

> If the notification doesn't appear on its own, just say **"check the push results"** in the chat.

### 7-3. Auto-receive and the push app

`/stata-setup` makes the conversation **receive push results automatically**. Without `/stata-setup`, opening the app or saying "turn push auto-receive on" in that conversation also starts receiving. After `llm push` in Stata, Claude picks the result up and summarizes it as requested.

| Where | When a new result arrives |
|---|---|
| Code tab | Arrives in the conversation and Claude summarizes it |
| Claude Desktop · chat | Arrives in the conversation and Claude summarizes it. After the conversation has been idle for a few minutes it pauses, and picks up what came in when you next say something |

<img src="images/push-app-cowork.png" alt="Claude Desktop — in the chat in the middle, a new push (#8) delivered from the push app and Claude's summary; the push app in the browser panel on the right (one receiving conversation, Summarize now, the list)" width="900">

**On / off**

- Turn 「자동 받기」 (Auto-receive) on and off in the app's **Settings → push**. When off, results only pile up in the list; fetch them with "get the push results" or `/stata-pull`
- Or just ask — "turn push auto-receive off" / "on"
- See the list of push results in the **push app**

> **When receiving automatically in Claude Desktop or chat**, the signal that "a new result exists" travels through an external relay server. The result itself does not pass through the relay — it is fetched directly from this PC. To avoid the relay, add `PUSH_RELAY=off` to the settings file (8-4); in Claude Desktop and chat you then fetch results with "get the push results".

**Other items in Settings → push**

- The items below apply while auto-receive is on
- 「바로 정리」 (Summarize now) — Claude summarizes each new push right away / 「쌓아 두기」 (Keep) — pushes only pile up in the list, and only the ones you pick in the push app and send with [Claude 에게 보내기] (Send to Claude) go to Claude. Results of background (async) jobs follow the same mode
- 「요청」 (Request) — what to say along with a send (e.g. compare the two regressions in one table). 「요청 추가」 (Add request) on a card applies to that result only; a push sent with `llm push, req(…)` from Stata arrives with its request already filled in. When they overlap: what you just said in the chat > the per-result request > the general request
- 「보낸 뒤 지우기」 (Delete after sending) — a push that went to Claude (received automatically or sent from the app) is removed from the list the moment Claude takes it. Results you opened directly stay
- 「여러 대화에서 받기」 (Receive in several conversations) — off (default): only the conversation that last started receiving receives. On: every conversation that turned it on receives

**The list in the push app**

- Colors: blue = latest, gray = not sent, orange = sent
- Badge 「끈 사이 도착」 (arrived while off) = came in while no conversation was receiving; it is not sent on its own — press [보내기] (Send) if you want it. 「지연 도착」 (arrived late) = came in while the server was down (same handling)
- 「받는 대화」 (Receiving) in the header — how many conversations are receiving now. With 「없음」 (none), sent results wait until a conversation runs `/stata-setup`
- Click a card's header to expand or collapse · notes · search · filters (all · unread · async · sent)
- [저장] (Save) · [불러오기] (Load) — as `push_*.json` in Stata's working folder
- Results that arrive while Claude is answering come in right after the answer ends

While you work with the Variables app open, a new push shows a notice at its top.

---

## 8. Operations

### 8-1. Updates

When there is a new version or notice, Claude mentions it once at `/stata-setup`. **Leave the update to Claude**:

1. Say "download it" and Claude downloads the new version (your work is not affected). The **Download** button in Settings → Update · Notices does the same
2. When convenient, restart Stata and run `mcp_setup` — the new version takes over. You do not need to close Claude

- You can do it in Stata too — `mcp_setup, update` to download, then restart Stata and run `mcp_setup`
- The app's **Settings → Update · Notices** shows the current version, the downloaded one and what changed, and can **roll back to the previous version** (in Stata, `mcp_setup, rollback`)
- Ask "is the update applied?" and Claude tells you which version is running
- If things get tangled, `mcp_setup, install clear` reinstalls from scratch
- To skip the new-version check on connect, `mcp_setup, updatecheck(off)`

> **Upgrading from 0.14.1 (this time only):** restart Stata and run `mcp_setup, update` **before** connecting with `mcp_setup`. Restart Stata once more and connect with `mcp_setup`. You will not need this again.

### 8-2. Control panel (GUI) — connect, status, update and uninstall as buttons

Type `mcp` (= `db mcp`) in Stata to open the two-tab control panel — the first tab connects, opens (**Stata MCP app** · usage) and updates (**download new version**); the second holds settings such as ports and auto-shutdown.

```stata
mcp
mcp_setup
```

- `mcp` (= `db mcp`) — control-panel dialog
- `mcp_setup` — connect (server + drone). Run it each time you start Stata
- `mcp_setup, status` — connection, versions and setting locations
- `mcp_setup, install` — first install: download the server program and help DB + menu registration + connect, then print the setup menu (links to connect / disconnect / update / uninstall)
- `mcp_setup, reset` — reconnect · `mcp_setup, shutdown` — disconnect
- `mcp_setup, update` — download the new version (8-1)
- `mcp_setup, rollback` — download the previous version · `mcp_setup, install clear` — reinstall from scratch (8-1)
- `mcp_setup, updatecheck(off)` — turn off the new-version check and anonymous connection count on connect (`on` to turn it back on)

> The old command `mcp_connect` still works exactly like `mcp_setup`.

> Menu-bar registration (User ▸ Stata-MCP) is handled by `mcp_setup, install`. If the menu
> is missing on the next launch, run `mcp_menu, install` and follow the printed instructions.

### 8-3. Full uninstall

```stata
mcp_uninstall
```

- `mcp_uninstall` — preview (deletes nothing): lists targets + a confirm link
- `mcp_uninstall, confirm` — removes ado/dlg, the connection module and the server program + menu registration (keeps settings/instructions)
- `mcp_uninstall, confirm all` — also removes settings and instruction data

> The **Uninstall** button in the control panel (`mcp`) runs the preview (first line above) as well.

### 8-4. Settings file

Write one setting per line in `.stata_mcp/stata_mcp.properties` under your home folder (the file is created on first start). Restart the server for a change to take effect (`mcp_server, stop`, then `mcp_setup`).

| Setting | Meaning |
|---|---|
| `BRIDGE_PORT` / `DRONE_PORT` | Ports (default 8080 / 8001) |
| `stata.mcp.watchdog.mode` | When the server stops by itself — `both` (default) · `stata` · `client` (1-3) |
| `DATA_TOOL=on` | Turns on the tool that lets Claude read data values directly as a table (getData). Off by default |
| `PUSH_RELAY=off` | Turns off the external relay used to receive pushes automatically in Claude Desktop and chat (7-3) |
| `SVY_RELAY=off` | Turns off the survey metadata search tools (4-3) |

### 8-5. Using several Stata sessions (advanced)

Open several Stata windows and run `mcp_setup` in each — all of them connect. Claude uses one Stata window by default. When there are several, Claude asks which one to use.

#### Terminal Stata (Mac)

You can also start Stata in a terminal and connect it. Give it a name so you can pick it, e.g. "run it in c1".

```bash
stata-mp -q 'mcp_setup, name(c1)'
```

#### Separate Stata from Claude Code (Mac)

Claude Code can start extra Stata sessions with no window and run several models at the same time, while your Stata window stays free. This is off by default. To turn it on, add the line below to `stata_mcp.properties` and connect Stata again.

```
CONSOLE_TOOLS=on
```

- An extra Stata does not share the data in your window. Save the data you need to a file first.
- Up to 3 can run at the same time.

---

## 9. Troubleshooting

### 9-1. When it won't connect

- Run `mcp_setup` again in Stata (reconnects the drone)
- Check status with `mcp_setup, status`

### 9-2. Java version error on mcp_setup (drone won't start)

Symptom: `mcp_setup` stops with a message saying Stata's Java is too old and Java 17 or later is required:

```
[Stata-MCP] Stata 의 Java 가 11.0.x 입니다 — Java 17 이상이 필요합니다.
```

Or it prints this error in red:

```
java.lang.UnsupportedClassVersionError: ... has been compiled by a more recent
version of the Java Runtime (class file version 61.0), this version of the
Java Runtime only recognizes class file versions up to 55.0
```

Stata's bundled Java is outdated. Update Stata to the latest revision:

```stata
update all
```

After updating, **restart Stata** → run `mcp_setup` again.

> If updating is not an option (site licenses etc.), install JDK 17 and point Stata at it with `java set home` — see `help java`. Check the current Java with `java query`.
