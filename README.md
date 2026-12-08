# flight

A lightweight AI work companion plugin for [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview). Designed for non-technical users who want a calm, capable assistant for analyzing documents, discussing topics, and producing precise written outputs — without the complexity of multi-agent orchestration.

The plugin is named **flight**; its single AI agent is named **pilot** (dispatch with `claude --agent flight:pilot`).

flight is a flightweight cousin of [fusion](https://github.com/tenzoki/fusion). Same family, much simpler.

## What flight does

- **Analyzes documents and discusses topics.** Bring a PDF, a spec, a transcript — talk it through, get a summary, draft a response.
- **Uses scout for web research when you have it installed.** If the separate [scout](https://github.com/tenzoki/scout) research plugin is installed, pilot hands research across several web sources to it and reads the cited report scout writes to `flight-workbench/research/`; without scout, pilot searches the web itself.
- **Produces well-styled written outputs.** Markdown by default; also `.pptx`, `.xlsx`, `.docx`, etc. on request. Documents apply a professional-voice stylometric profile so the prose reads cleanly; conversational replies apply a chat-voice profile that keeps them lean and direct; risk analyses, feasibility analyses, and decision support rank their findings by size and close by arguing the case against their own conclusion, and asking for one by name ("treat this as a risk analysis") gets that shape even where flight did not read the request that way. Deliverables land at the **project root** by default (next to `CLAUDE.md`), not inside `flight-workbench/`.
- **Writes and reviews requests for proposal (RFPs).** `/flight:rfp-write` drafts an RFP from text, a file, or a web page, in the project language, and marks what is missing instead of inventing it. `/flight:rfp-review` checks an RFP without the material it was written from, lists gaps and weak points as numbered questions, and works your answers into the document.
- **Turns raw material into revised documents.** `/flight:textify` works in a `pipeline/` folder: each recording, rough note, office file, PDF, image or text in `raw/` becomes one revised Markdown document in `output/`, each subfolder one document with the pictures it needs, and every passage it added is marked. The original then moves to `done/`, with a plain-text copy beside it; a file it cannot read stays in `raw/`, with the reason.
- **Tracks open tasks** in `flight-workbench/memos/tasks-<user>.md` — they show up automatically every session. (Not in `CLAUDE.md`, which is shared with other tools.)
- **Files decisions** when you ask (or when a discussion surfaces an insight worth keeping).
- **Logs every session** to `flight-workbench/history/`, so the conversation is durable even if you do not use git.

## What flight is NOT

- Not a code-writing assistant primarily (though it can write code on request).
- Not [fusion](https://github.com/tenzoki/fusion). flight defines one agent and no orchestrator, and has no Turn loops, no Coherence checks, no compliance guard.
- Not silent. Flight asks before destructive operations.

## Quick start (recommended — one line, no git)

In your terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/tenzoki/flight/main/install.sh | bash
```

This downloads flight over plain HTTPS into `~/.flight` and installs a `flight`
launcher. No git, no SSH, no Claude Code marketplace. Then, in any project folder:

```bash
flight          # starts Claude Code with the pilot agent loaded
/flight:start   # sets up this project's workbench
```

- **Update:** `flight --update` (or re-run the one-liner above).
- **Uninstall:** `flight --uninstall`.
- **Where it lives:** `flight --where` (prints the install dir).

### Quick start (Windows)

This one command works pasted into either the Command Prompt (cmd.exe) **or** PowerShell:

```
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/tenzoki/flight/main/install.ps1 | iex"
```

Alternatively, if you are already inside a PowerShell prompt, the short form also works:

```powershell
irm https://raw.githubusercontent.com/tenzoki/flight/main/install.ps1 | iex
```

If you would rather not paste a command, download `install.cmd` from the repo and
double-click it — it runs the same one-liner for you.

This downloads flight over plain HTTPS into `%USERPROFILE%\.flight` and installs a
`flight` launcher. Both forms run in memory, so they are not blocked by the default
PowerShell ExecutionPolicy that gates `.ps1` files on disk (`-ExecutionPolicy Bypass`
and the in-memory `iex` each sidestep the on-disk `.ps1` policy). Then, in any
project folder:

```powershell
flight          # starts Claude Code with the pilot agent loaded
/flight:start   # sets up this project's workbench
```

- **Update:** `flight --update` (or re-run the one-liner above).
- **Uninstall:** `flight --uninstall`.
- **Where it lives:** `flight --where` (prints the install dir).

`/flight:start` creates a `flight-workbench/` folder, copies the style profiles, initializes `CLAUDE.md` (if missing), and tells you what's on your plate.

### After updating: projects set up with an older flight

Nothing to do. flight's behaviour is defined by its pilot agent, which every update refreshes. A project's `CLAUDE.md` holds only facts about the project, such as its language, and the section "How flight behaves in this project (for Claude)" that older versions wrote there no longer governs. To save a little context in every session, you may replace that section with the short current template, [`templates/CLAUDE.md.template`](https://github.com/tenzoki/flight/blob/main/templates/CLAUDE.md.template) (with the one-line installer it is also in your install folder, which `flight --where` shows), keeping your `**Language:**` line.

One exception, if you use `/flight:textify`: from v0.16.0, one run turns each file in `pipeline/raw/` into a revised Markdown document in `pipeline/output/`, and each subfolder there into one document. The original then moves to a new folder, `pipeline/done/`, with a plain-text copy beside it. The separate step that built a document from `raw/text/` is gone, and textify no longer writes into `raw/text/`, which stays the place for your own writing. Tidy up before the first run, because `/flight:textify` with nothing after it now converts everything in `raw/` without asking. Earlier versions left every original they processed in `raw/`, so each would be transcribed or converted again. Run `/flight:textify create` first, which adds the empty `done/` folders to your pipeline and converts nothing, then move those you already have documents for to `pipeline/done/` at the same path, for example `raw/audio/memo.m4a` to `done/audio/memo.m4a`, or anywhere outside `pipeline/raw/`. Text an earlier version wrote into `raw/text/audio/`, `raw/text/notes/` or `raw/text/office/` now counts as your own writing, and each of those folders, being a subfolder, becomes one merged document of all its files: delete or move out what you do not want turned into a document.

### Where flight installs

The one-line installer writes to exactly two places — both in your home folder, nothing system-wide and nothing inside Claude Code's plugin cache:

```
~/.local/bin/flight     the `flight` command (a thin launcher script)
~/.flight/              the plugin files: .claude-plugin/, agents/, skills/,
                        templates/, stilwerk/, README, LICENSE
```

On Windows the two places are:

```
%USERPROFILE%\.local\bin\flight.cmd   the `flight` command (launcher)
%USERPROFILE%\.flight\                the plugin files
```

The launcher is one line — `claude --plugin-dir ~/.flight --agent flight:pilot "$@"` — so every run loads the plugin straight from `~/.flight`. That is why update and uninstall are reliable: there is no cache to get out of sync. `flight --where` prints the plugin path any time.

Both locations are overridable with environment variables before installing:

- `FLIGHT_HOME` — where the plugin files go (default `~/.flight`)
- `FLIGHT_BIN` — where the `flight` launcher goes (default `~/.local/bin`)

The same `FLIGHT_HOME` / `FLIGHT_BIN` overrides work on Windows (set them before running the PowerShell one-liner; the defaults map to `%USERPROFILE%\.flight` and `%USERPROFILE%\.local\bin`).

To remove flight completely: `flight --uninstall` (which is just `rm -rf ~/.flight` plus removing the launcher). Claude Code's own `~/.claude/` directory is never touched.

### Alternative: Claude Code marketplace

If you prefer the built-in plugin system (note: it uses git, which can fail when your git is configured for SSH):

```bash
/plugin marketplace add tenzoki/claude-plugins
/plugin install flight@tenzoki-plugins
```

This route gives you the slash commands, but a plain `claude` session does not start the pilot agent, and flight's conventions are defined there, not in `CLAUDE.md`.

After that, just talk. When done, `/flight:land` closes the session cleanly.

## The slash commands

| Command | What it does |
|---|---|
| `/flight:start` | Set up or refresh the workbench, read CLAUDE.md, show open tasks |
| `/flight:land` | Close the session — summary to history, carry forward unresolved tasks |
| `/flight:memo <text>` | Capture an open task (or a longer memo) |
| `/flight:rfp-write <source>` | Write a request for proposal (RFP) from text, a file, or a web page, in the project language |
| `/flight:rfp-review [file]` | Review an RFP blind for gaps and weak points, then work your answers into it |
| `/flight:check-claims [file]` | Check each claim that something is missing against the original project files, then propose corrections and apply the ones you confirm |
| `/flight:textify [request]` | Turn each recording, note, office file or text in `./pipeline/raw/` into a Markdown document in `output/`, and file the original in `done/` |
| `/flight:log-activity` | Scan project activity into `activity-log-<user>.md` (reuses fusion's log if present) |
| `/flight:cadence` | Analyse logs into ranked topic lists (yesterday, last 7 days, recurring by churn) at `flight-workbench/cadence-<user>.md` |
| `/flight:cleanup` | Strip closed/stale tasks from your task list, archive the strippings |
| `/flight:archive` | Move old workbench files into a timestamped archive bundle |
| `/flight:unlock` | Write a permissive permissions file so future sessions skip approval prompts |
| `/flight:help` | Explainer. Optional topic: workflow, commands, files, language, style, tasks |

## What gets created in your project

```
your-project/
├── CLAUDE.md                        ← project language and facts
├── <prefix>-<your-deliverable>.md   ← documents flight produces for you (project root, default location)
├── .claude/settings.local.json      ← optional, written by /flight:unlock
├── pipeline/                        ← optional, created by /flight:textify (raw/ for your material, output/ for the documents, done/ for the finished originals)
└── flight-workbench/                ← internal scaffolding for flight's own tracking
    ├── history/                     ← one file per session (auto-logged)
    ├── decisions/                   ← important choices you tracked
    ├── memos/                       ← your open tasks (tasks-<user>.md) + memos (memos-<user>.md), via /flight:memo only
    ├── archive/                     ← /flight:cleanup and /flight:archive move here
    ├── stilwerk/                    ← style profiles (professional-voice for documents, chat-voice for chat; read-only)
    └── .flight-setup                ← setup marker (when/where)
```

Your deliverables — analyses, summaries, drafts, slide decks, anything flight produces for you — sit at the project root next to `CLAUDE.md`, easy to find. `flight-workbench/` is internal scaffolding for flight's own tracking; you do not need to look in there day-to-day.

Every file flight creates carries a date-time prefix: `<prefix>-<name>.<ext>`. The default prefix renders as `YYMMDD-hhmm` (format `%y%m%d-%H%M`, e.g. `260528-0450`). You can override it by setting the environment variable `FLIGHT_FILE_PREFIX` to a `date(1)` strftime string — e.g. `export FLIGHT_FILE_PREFIX='%Y%m%d-%H%M%S'` for full-year + seconds precision. Since v0.17.1 the default is `YYMMDD-hhmm`; files already named under the old `YYYY-MM-DD_HH-MM` default stay as they are and flight still reads them, but the two forms sort separately. To keep the old names, set `export FLIGHT_FILE_PREFIX='%Y-%m-%d_%H-%M'`.

## Language

Default is English. If you work in another language, flight asks once whether to switch the project's language permanently (recorded in `CLAUDE.md`). flight ships professional-voice style profiles (for documents) and chat-voice profiles (for conversational replies) in English and German; for other languages, it reads the English profile and applies the same intent in the target language.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) v2.0.12 or higher
- That's it. No git, no Node, no Python required for the core skills. (Producing `.pptx` / `.xlsx` etc. uses Python libraries on request, but you do not need to install them upfront.) Transcribing audio with `/flight:textify` needs OpenAI's `whisper` command on your computer; without it recordings stay in `raw/` with a message and everything else works.

## License

MIT. See [LICENSE](LICENSE).
