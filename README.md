<img src="assets/logo.svg" width="64" height="64" alt="">

# whatsmyagentdoing

**Type `/myoffice` and see what every coding agent on your machine is doing — live, in a little office.**

Who is thinking, who is running a tool, who is waiting for you, who just finished. Works with Claude Code, Codex, Gemini CLI, Antigravity CLI, Copilot CLI, OMP, Pi, Kimi Code, DeepSeek Harness, Grok Build, OpenCode and Hermes. Nothing leaves your machine.

**Website:** https://charonyuu.github.io/whatsmyagentdoing/

https://github.com/user-attachments/assets/d29fac22-a4d8-4cca-8252-6fd34c7ce713

| Click an agent to see what it's doing | Today's turns and tokens |
|---|---|
| ![Agent detail: status, model, folder, context and recent conversation](docs/detail.jpg) | ![Today panel: turns and tokens by agent and project](docs/today.jpg) |

<sub>Recorded with `--demo` (a made-up team), so no real sessions are shown.</sub>

## Install

**Easiest: ask your agent.** Paste this into Claude Code or Codex:

> Install the myoffice skill from https://github.com/Charonyuu/whatsmyagentdoing: clone it with `git clone --depth 1` into `~/.claude/skills/myoffice` (for Codex: `~/.codex/skills/myoffice`), check that `node --version` is 18 or newer, then tell me to start a new session and type /myoffice.

Or do it yourself:

```bash
# Claude Code
git clone --depth 1 https://github.com/Charonyuu/whatsmyagentdoing ~/.claude/skills/myoffice

# Codex
git clone --depth 1 https://github.com/Charonyuu/whatsmyagentdoing ~/.codex/skills/myoffice
```

Then type **`/myoffice`** (or just ask *"what are my agents doing?"*). The office opens in your browser.

Needs Node.js 18+ (22.13+ to include OpenCode and Hermes). Nothing to `npm install` — the repo runs as cloned. Prefer no skill? `node bin/cli.js` from a clone works too.

## What you get

**The office.** Agents that are working sit at their desks: a thought bubble while thinking, code scrolling on the monitor while a tool runs, standing up and waving when they need you. Recently finished ones go off duty and wander — coffee in the pantry, the couch, ping-pong, a nap at an empty desk. Hover anyone to see what they're on; click to open them in the side panel.

**Live status for every session:**

| Status | Meaning |
|---|---|
| Thinking | reasoning, or reading a tool result |
| Running | a tool call is in flight — shows which (`Bash: npm test`, `Edit app.ts`, `github · create_pr`) |
| Writing reply | started its answer, turn not finished yet |
| Waiting for you | asked you a question or needs approval |
| Done | turn finished, with the last reply |
| Interrupted / Error / Idle | |

**The side panel** groups sessions into **Needs you → Working → Finished**. Click one to see its model, folder, today's usage, how full its context window is, a copy button for the resume command, and its recent conversation (your messages, its replies and the tools it ran). Session titles float above the agents in the office; by default, titles appear for sessions needing you. Choose **Needs you**, **All**, or **Off** in **Settings → Session titles**.

In the agent panel and compact views, sessions are grouped into **Needs you → Working → Finished**, with **Errors** and **Status unknown** shown when present. Cards and details show the current-turn timer, last-log age, pending requests, and a resume command when the client supports one. The toolbar can filter any mix of clients and show subagents or idle sessions. The tab title shows how many agents are working.

**Alerts:** when an agent needs you (a question, an approval or an error) or completes a turn, the main page can send a browser notification and, with **Settings → Sound**, play a short chime. Settings let you choose which of those three categories trigger alerts and pause notifications for 15, 30 or 60 minutes. Desktop notifications and sound have independent master switches. An unchanged log is marked stale after 10 minutes. Staleness describes the age of the last log event; the dashboard keeps the last observed status and does not infer that an agent is done, idle or stuck from silence. Pending requests remain visible until the log reports a resolution.

**Today:** turns and tokens since local midnight, by agent and by project.

**2D or 3D.** **2D** is a hand-drawn canvas with no dependencies. **3D** adds real-time lighting and shadows using [Kenney](https://kenney.nl)'s CC0 models; drag to rotate, scroll to zoom. The 3D bundle only loads when you pick it.

**Scenes (3D).** Besides the office there are seven downloadable scenes: Christmas Cabin, Neon Arcade, Haunted Hollow, Pirate Cove, Café, Space Station and Castle (about 100–290 KB each). Pick one from the scene menu beside the 2D/3D controls, run `--scene pirate`, or ask your agent. Packs are data only and are checked against a pinned SHA-256 before they're installed.

![2D office with the agent panel](docs/office.jpg)

Conversation messages use a safe Markdown subset in the reading view. **Show source** displays the exact snippet received by the page; each message is limited to 1,500 characters, so longer text omitted from that snippet is not available in either view.
Headings, lists, quotes and code blocks are formatted; raw HTML stays text, images show their descriptions, and only HTTP(S) links are clickable. Card and list summaries use plain text while tool commands and error output retain their original text.

**Agent badges:** in both 2D and 3D, each provider's logo identifies its agents beside their names, including subagents. The same icons appear in the legend, list cards and filters. Open **Settings → Agent badges** to hide the office markers and legend; your choice is saved. Icons are bundled locally, with initials as a fallback if an image cannot load. See [icon sources and attribution](assets/agents/README.md).

The toolbar keeps the view, 2D/3D and pop-out controls visible. Scene, agent-filter and language menus are in the toolbar. Display options and notification settings are under **Settings**. Settings can opt into a compact PiP summary; expanding it opens the matching session list. A PiP-only project filter leaves the main dashboard and its notifications unchanged.

In the interactive pop-out, connection status and relative update time stay visible. Office status explanations collapse into a compact summary of outdated and unknown activity; expand it for the full explanation and update timestamp. Disconnect warnings remain visible.

**Pop out:** browsers with the [Document Picture-in-Picture API](https://developer.chrome.com/docs/web-platform/document-picture-in-picture) can open the office or list in an interactive, always-on-top window. The compact list shows **Needs you**, **Errors**, **Status unknown** and **Working**; a session needing a response appears once under **Needs you**. Settings can enable a count summary and limit the pop-out to selected projects; expanding the summary shows the matching list without changing the saved office/list view. View, quality, scene, filters, language and badge settings stay in sync with the main tab when browser storage is available. Closing the pop-out restores the main view, and only the main tab sends notifications.

When Document Picture-in-Picture isn't available, **Pop out** in office view starts a local, view-only video preview of the 2D or 3D office. Use its video PiP button or the browser's own video controls/context menu (such as Firefox's) to float it. Stop the preview when finished. No screen-sharing permission is needed and no video is uploaded. Background animation may run at a lower frame rate, depending on browser throttling; this fallback doesn't support list cards or clicking agents.

**Languages:** English, 繁體中文, 简体中文, 日本語, 한국어, Español, Français, Deutsch, Português and Русский. The interface follows the language you write your prompts in, falling back to your browser's; pick one from the toolbar to override.

## Supported agents

| Agent | Read from | Resume |
|---|---|---|
| Claude Code (CLI, desktop, IDE) | `~/.claude/projects/` | `claude --resume` |
| Codex (CLI, desktop, IDE) | `~/.codex/sessions/` | `codex resume` |
| Gemini CLI | `~/.gemini/tmp/` | `gemini --resume` |
| Antigravity CLI | `~/.gemini/antigravity-cli/` | `agy --conversation` |
| Copilot CLI | `~/.copilot/session-state/` | `copilot --resume` |
| OMP (oh-my-pi) | `~/.omp/agent/sessions/` — [details](docs/omp.md) | from its log |
| Pi | `~/.pi/agent/sessions/` | `pi --session` |
| Kimi Code | `~/.kimi-code/sessions/` | `kimi --session` |
| DeepSeek Harness (DSH) | `~/.dsh/sessions/` | `dsh tui --resume` |
| Grok Build | `~/.grok/sessions/` | `grok --resume` |
| OpenCode | `~/.local/share/opencode/opencode.db` | `opencode --session` |
| Hermes | `~/.hermes/state.db` (Windows: `%LOCALAPPDATA%\hermes`) | `hermes --resume` |

All of them are read-only. Paths, environment overrides and per-agent details: [How each agent is read](docs/agents.md). Sessions seen by a local Magpie gateway can be added too: [Magpie](docs/magpie.md). The Google Antigravity desktop app keeps its conversations in an undocumented binary store and isn't supported yet; its `agy` CLI is.

## Options

```
-p, --port <n>    Port (default 4545; next free one if taken)
--hours <n>       Sessions active in the last n hours (default 24)
--omp-dir <path>  OMP sessions root, or a directory passed to omp --session-dir
--no-open         Don't open the browser
--private         Hide prompts, replies and titles — status only (screen-share safe)
--json            Print one snapshot as JSON and exit
--demo            Show a made-up team instead of your sessions (screenshots, trying it out)
--stop            Stop a running dashboard (or say /myoffice stop)
--update          git pull the latest version and restart (or say /myoffice update)
--scenes          List 3D scenes, installed and downloadable
--scene <id>      Download a scene if needed and open the office in it
--install-hook    Optional: add a Claude Code hook so permission prompts show "Waiting for you"
--uninstall-hook  Remove that hook again
```

Running it again while it's up just reopens the tab.

**Updates:** the page checks the upstream repository's `main`-branch `package.json` about every half hour. When a newer version is available, it runs `git pull --ff-only` in the install folder and restarts the dashboard. If that pull fails (for example, because the clone has local changes), an **Update** button stays on the page. `--update` or `/myoffice update` starts the update from the command line. Set `WMAD_NO_UPDATE_CHECK=1` to turn off version checks and automatic updates.

## Privacy

No extra hook, configuration, or credentials are needed for local session sources. The agents write their session data locally; the dashboard reads it and serves status to the local page. The optional Claude Code notification hook is described under [shared limitations](#shared-limitations). The server binds to `127.0.0.1` and rejects requests not addressed to localhost. With `--private`, prompts, replies, and titles are omitted from the page.

The following JSONL files are used by clients that store sessions as logs:

- Claude Code: `~/.claude/projects/<project>/<session>.jsonl` (+ `subagents/`)
- Codex: `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl`. Date folders record when a chat started; discovery checks all dates and uses log modification times to find recently active chats, including months-old conversations. Inactive log contents are not read.
- Gemini CLI: `~/.gemini/tmp/<project>/chats/session-*.jsonl` (project paths from `~/.gemini/projects.json`)
- Antigravity CLI: `~/.gemini/antigravity-cli/brain/<conversation>/.system_generated/logs/transcript.jsonl`, with folders from `history.jsonl` and titles from `annotations/`. Override with `ANTIGRAVITY_HOME`. Subagents appear under their parent; Resume uses `agy --conversation`.
- Copilot CLI: `~/.copilot/session-state/<session>/events.jsonl`
- Kimi Code: `~/.kimi-code/sessions/<project>/<session>/agents/<agent>/wire.jsonl`, with names and folders from `state.json`
- DSH: `~/.dsh/sessions/<project>/<session>/session[.vN].jsonl[.zstd]`; only the latest format in a session folder is read
- Grok Build: `~/.grok/sessions/<project>/<session>/updates.jsonl`, with metadata from `summary.json`
- OMP: `~/.omp/agent/sessions/<project>/*.jsonl`, plus named profiles. Override with `WMAD_OMP_SESSIONS_DIR` or `--omp-dir`. Details: [OMP](docs/omp.md).
- Pi: `~/.pi/agent/sessions/<project>/*.jsonl`. Override with `PI_CODING_AGENT_SESSION_DIR` or `PI_CODING_AGENT_DIR`; Resume uses `pi --session`.
- OpenCode: `~/.local/share/opencode/opencode.db`, sessions and messages from its `session` / `message` / `part` tables. Override with `OPENCODE_DB`.
- Hermes: `%LOCALAPPDATA%\hermes\state.db`, sessions and messages from its `sessions` / `messages` tables. Override with `HERMES_HOME`.

`whatsmyagentdoing` reads those logs and databases read-only, turns the latest event into a status, and pushes it to the page over Server-Sent Events. Set `CLAUDE_CONFIG_DIR` / `CODEX_HOME` / `GEMINI_CLI_HOME` if yours live elsewhere.

Kimi Code, DSH and Grok Build use `KIMI_CODE_HOME`, `DSH_HOME` and `GROK_HOME`
respectively to override their home directories. Each native session gets its
own person; Kimi's separate agent wire files and explicitly identified DSH and
Grok subagent sessions use the existing subagent filter. These clients use
locally bundled Magpie icons in the existing badge positions, with initials
as a loading fallback. Resume buttons use `kimi --session`,
`dsh tui --resume` and `grok --resume`, respectively.

OpenCode and Hermes keep every session in one SQLite database instead of a log
file per session, so they are read through Node's built-in `node:sqlite` (22.13
and newer) rather than tailed. A Node without it simply leaves these two agents
out. Both databases are opened read-only, and Resume buttons use
`opencode --session` and `hermes --resume`.

The office legend follows the current sessions and client/subagent filters:
clients appear when present and disappear when no matching sessions remain.

Kimi's `turn.ended` / `agent.turn.ended`, DSH's `turn/end` and Grok's
`turn_completed` drive completed, interrupted and failed states. Individual
model calls, finished tools and background subtasks never mark the main turn
Done. Kimi interaction requests and DSH approval requests show Waiting for you.
Grok's persisted tool Pending state does not prove an approval wait, so it
remains Running. A reply without a terminal turn event does not prove the task
has stopped; the dashboard keeps the last observed status and marks old log
activity stale instead of inferring Idle or Done from silence.

Kimi and Grok logs are replayed in full on discovery, in bounded read blocks,
then tailed incrementally. Skipping the middle would lose pending tools and
approvals. Incomplete lines and UTF-8 characters wait for the next append.

DSH's compressed logs use Node's built-in zstd decoder after a one-time
concatenated-frame check, otherwise the existing `zstd` executable on PATH.
Nothing is installed automatically. Compressed DSH logs cannot be read without either decoder;
the dashboard warns and other clients continue. DSH replays changed logs
whole, at most every 5 seconds, bounded to 32 MB of decoded data. Kimi Code and Grok Build
logs up to 32 MB are replayed whole on discovery; larger ones are read head + tail. An incomplete compressed write
preserves the last readable snapshot and is retried. Large unsupported logs
are reported rather than truncated into a misleading status.

### Magpie (optional)

To include sessions observed by a local Magpie gateway, set `WMAD_MAGPIE_URL`
to its web management origin (for example, `http://127.0.0.1:3430`) and
`WMAD_MAGPIE_KEY` to its web sign-in key, then start the dashboard normally.
The key is the `k` value in Magpie's sign-in link (or its configured
`MAGPIE_WEB_KEY`), not a model-provider API key. Supply it through your local
environment; do not put it in a command-line argument, saved URL, or repository
file. Loopback origins and IP addresses assigned to this computer (including
its Tailscale interface) are accepted; arbitrary remote hosts are not.
The server uses Magpie's sign-in exchange to obtain the cookie name instead
of guessing it from the URL port. Docker's published port can therefore differ
from Magpie's internal port. No container access or Magpie changes are needed.

For multiple local Magpie instances, set `WMAD_MAGPIE_SOURCES` to a JSON array
of `{"url":"http://127.0.0.1:3430","key":"<web-sign-in-key>"}` objects, one per
instance with its own URL and key. This replaces the single-source variables.
Keep this JSON in your local process environment, not in the repository.
Each instance is polled and authenticated independently; one failed instance
does not stop the others.

The server polls `GET /api/sessions` and `GET /api/gateway/trace` every five
seconds per instance. Each `(agent, session ID)` is one person, even when two
gateways observe it; models, accounts and individual requests never become
extra people. Magpie's session list already combines its native records and
gateway records. Across instances, native metadata takes precedence, with the
newest record breaking ties, while an in-flight request from either healthy
instance means Thinking. Explicit subagent and parent-session metadata is
preserved. A session also found in local logs keeps its native status,
previews and resume command. Magpie only fills missing metadata and parent
relationships; it never overwrites the local tracker.

For gateway-only sessions, an unfinished foreground model request means
**Thinking**. Between requests the status is **Unknown**: Magpie does not expose
enough lifecycle evidence to label the session Idle or Done. A request ending
does not prove the agent finished its turn or task. Title, guardian and
compaction helper requests are ignored. Magpie's current web API does not
expose tool execution, approval waits or reliable turn-completion events;
native logs are needed for those states. The transcript API is not polled
because its conversation blocks do not establish those lifecycle events.
Gateway-only sessions do not offer a local resume command. Other clients keep
their own names and get filters in Settings, using the existing office and
list views. Idle visibility and off-duty limits remain unchanged.

`--hours`, `--private` and `--json` also apply to Magpie. Failed polls print a
credential-free warning identifying the source, clear that source's observed
activity and retry; other sources and local logs continue normally. `--json`
waits for one poll from each source and exits with an error if any fails.
The web keys and sign-in cookies stay on the server and are never sent to the
dashboard's browser.

**Privacy:** no session data is sent to a third-party service. The dashboard has no runtime dependencies — read `src/` in five minutes. (`web/office3d.js` is the 3D source; `npm run build` bundles it with three.js into `public/office3d.js`.)

## Limits

### Personal fork: evidence-based status

This fork keeps the office and list views but shows the last observed state,
not a guarantee that a process is still running. Silence never changes a reply
to Done or an active session to Idle. After ten minutes without a new log event,
nonterminal sessions are marked as having outdated information; this does not
prove that the task has stopped or made no progress. **Turn completed** means
the recorded turn ended, not that the overall task passed acceptance checks.

Dashboard connection health is shown separately from agent log activity. Each
page records when it last received a valid dashboard snapshot, using the local
date and time plus an elapsed age; this is not the time of the latest agent log.
The dashboard can stay connected while an agent has no new log entries. When
the connection drops, the page keeps the last received snapshot and marks the
current agent state unconfirmed. Reconnection is confirmed only after a valid
snapshot arrives, even if its session data is unchanged.

The header's **Log sources** menu reports each agent source as available,
missing, empty in the configured time window, unreadable, unparsable, or
unavailable. Missing means the source is absent or not installed; empty means no
logs were found in the selected window. Its timestamp is the most recent
successful read of log content, not the time the source was checked or the page
was updated. Session details separately show the allowlisted category and
original timestamp of the last observed state event, plus the source health and
its successful content-read time. These diagnostics use fixed descriptions and
do not display source paths or raw reason strings; event evidence is category
and timestamp metadata, while recent conversation content stays in its separate
view. Older snapshots without these fields are shown as unavailable; the page
does not infer them from log freshness or dashboard polling.

Source health is aggregated per agent: one unreadable or malformed log can mark
the source unhealthy even while other sessions remain readable. A successful
content read does not necessarily mean parsing succeeded. A malformed-record
warning clears after a later clean read of that file or when it leaves the
discovered set; intentionally incomplete JSONL tails are not parse failures.
Read failures retain the last readable session while retrying. Pi shares the
file-source diagnostics used by OMP. Magpie, OpenCode and Hermes source
diagnostics are currently unavailable, and unsupported event details use a
generic state-event label or no evidence rather than guessing.

Unanswered questions and approval requests are tracked separately from tool
activity. The list can show a running tool and a pending question together;
the office uses its existing waiting animation. Related answers, cancellations,
or explicit invalidation clear the corresponding requests, while unrelated
events do not. Async questions remain pending across completed turns until
answered or explicitly invalidated. Unknown sessions appear in their own list group instead of as
resting office characters. Explicit subagent metadata is required: a desktop
or IDE session source alone is not evidence of a subagent.

These improvements still depend on the log events available from each agent.
Unlogged approvals, missing identifiers, or incompatible log formats may remain
unconfirmed. They do not interrupt or control agent tasks.

These status regression checks are included in `npm run test:unit` and `npm test`. To run them alone with Node's built-in test runner:

```sh
node --test tests/status.test.js tests/status-ui.test.js
```

### Shared limitations

- Logs are written per finished block, not per token, so "Writing reply" means a reply block has landed and the turn isn't over — not a live keystroke stream.
- Claude Code doesn't log permission prompts, so a tool waiting on your approval shows as "Running" until you answer (Codex and Gemini CLI do log it, so those show "Waiting for you"). Run `node bin/cli.js --install-hook` once to add an optional Notification hook to your Claude Code settings: on a permission or question prompt it writes a small marker to `~/.whatsmyagentdoing/waiting`, and the session shows "Waiting for you" until its log moves on. New Claude Code sessions pick it up; `--uninstall-hook` removes it. If you switch Node versions, run `--install-hook` again. See [agent-specific limits](docs/agents.md#agent-specific-limits).
- Gemini CLI writes its thoughts together with the reply, so between your prompt and its first tool call or reply it simply shows "Thinking".
- OpenCode and Hermes keep their sessions in SQLite, which is read through Node's built-in `node:sqlite` (Node.js 22.13 and newer). On an older Node those two agents are skipped — the rest of the dashboard is unaffected — and the CLI prints a line saying so at startup.
- The log formats aren't public APIs. If an update changes them, statuses may degrade — please open an issue.

## Development checks

Run `npm ci` from the repository root to install the locked development dependencies. With Node.js 22.13+ and Google Chrome installed, `npm test` runs all Node regression tests, including the OpenCode and Hermes SQLite fixtures, followed by the browser checks. Older Node versions skip the SQLite-dependent cases. The dashboard's runtime requirement remains Node.js 18+.

`npm run test:unit` runs the server, custom status, UI status helpers, watcher and OMP tests without opening a browser. `npm run test:server` checks malformed URLs, file read failures and resource access boundaries. The existing `test:watcher` and `test:ui` commands remain available for focused checks.

The personal fork's **Fork CI** workflow runs the same `npm test` command on Windows and Ubuntu with Node.js 24 and Google Chrome for pushes to `feature/myoffice` and pull requests targeting that branch. It installs dependencies from the lockfile and runs only in `mis7ake7411/whatsmyagentdoing`.

`npm run test:watcher` runs isolated filesystem regression checks for session discovery, resumed old chats, the hours window, unreadable paths and large logs. It requires Node.js 18+ and never reads your real agent history.

`npm run test:magpie` checks the optional adapter against a local fake Magpie, including request/turn distinctions, cross-instance deduplication, independent authentication, Docker port mapping, local interface URLs, privacy and failures.

`npm run test:clients` checks isolated Kimi Code, DSH and Grok histories, including concurrent tools, approvals, explicit turn endings, metadata changes, forks, subagents and DSH compressed-log recovery. Compressed checks need either Node's zstd support or the `zstd` executable.

`npm run test:copilot` checks Copilot CLI parsing and discovery. `npm run test:antigravity` checks Antigravity CLI
parsing, subagents and discovery. `npm run test:hook` checks the optional
approval hook (marker files, settings install and removal, path validation) and the usage counts behind
the Today panel and context bars.

Browser development checks require Node.js 20+; the dashboard itself still runs on Node.js 18+. Run `npm ci`, then `npm run build` to rebuild the committed 3D bundle. With Google Chrome installed, `npm run test:ui` runs the browser regression checks against a temporary local server and made-up sessions. Use `WMAD_HEADED=1 npm run test:ui` to see the test windows, or set `WMAD_SCREENSHOTS` to an output folder to save screenshots. The checks cover status and freshness, notifications, client filters, PiP recovery, video-stream cleanup and responsive settings in light and dark themes. They use Chrome; Firefox and Safari's native video controls still need manual testing. See [Development checks](docs/development.md) for the upstream test guide.

## License

MIT. 3D models in `assets/kenney/` are by [Kenney](https://kenney.nl), released under CC0 (see the license files there).
