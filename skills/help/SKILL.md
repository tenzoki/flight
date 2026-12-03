---
description: Explain what flight is, how to use it day-to-day, and what each slash command does. Walks the user through the workflow in plain English. Optional topic argument routes the answer (workflow / commands / files / language / style / tasks).
argument-hint: [workflow | commands | files | language | style | tasks]
allowed-tools: [Read]
---

# /flight:help — what is flight and how do I use it?

This skill teaches the user about flight. The audience is non-technical — explain plainly, no jargon dump.

If the user passed a topic argument (`/flight:help workflow`), jump to that section. Otherwise, give the short overview, then offer to go deeper on any topic.

## Short overview (default response)

> **Flight is a lightweight AI work companion.** You talk to me and I help: I analyse documents, discuss topics, and draft written outputs such as analyses, summaries, plans, slide decks, and requests for proposal. What I produce for you lands at your project root.
>
> 1. Open Claude in a folder where you want to work.
> 2. Type `/flight:start` once to set things up.
> 3. Just talk to me: analyse a document, draft something, discuss an idea.
> 4. When you are done, type `/flight:land` to close the session cleanly.
>
> **Commands:** `/flight:start`, `/flight:land`, `/flight:memo`, `/flight:rfp-write`, `/flight:rfp-review`, `/flight:check-claims`, `/flight:textify`, `/flight:log-activity`, `/flight:cadence`, `/flight:cleanup`, `/flight:archive`, `/flight:unlock`, `/flight:help`. `/flight:help commands` says what each one does.
>
> More on one topic: `/flight:help <topic>`, with workflow / commands / files / language / style / tasks.

## Topic: workflow

> **A typical flight session looks like this:**
>
> 1. **Start.** Open Claude in your project folder. Type `/flight:start`. I will read your CLAUDE.md, show you any open tasks, and tell you what we did last time.
> 2. **Work.** Just talk to me. Examples:
>    - "Analyze this PDF I'm about to share."
>    - "Draft a one-page summary of <topic> for <audience>."
>    - "Help me think through whether to do X or Y."
>    - "Remember that I prefer concise output." (I will offer to file this as a project memo.)
> 3. **Track decisions and tasks as we go.** When something important is decided, I will offer to file it under `flight-workbench/decisions/`. When you mention a task, I will offer to add it to your open-task list.
> 4. **Land.** When you are done for the day or session, type `/flight:land`. I will write a session summary to history and carry forward any unresolved tasks into your task list.

## Topic: commands

> **The slash commands:**
>
> **`/flight:start`** — Sets up the workbench (creates `flight-workbench/` and copies the style profiles) and reads CLAUDE.md. Safe to re-run any time; it never overwrites your content.
>
> **`/flight:land`** — Closes the session: writes a summary to history and carries unresolved tasks forward into `flight-workbench/memos/tasks-<user>.md`. It does not touch CLAUDE.md (that file is shared with other tools).
>
> **`/flight:memo <text>`** — Quick capture. Short imperative ("call Stefan about the schema") becomes an open task in `flight-workbench/memos/tasks-<user>.md`. Longer text becomes a memo in `flight-workbench/memos/memos-<user>.md`. If unsure, I will ask.
>
> **`/flight:rfp-write <text, file, or web address>`** — Writes a request for proposal (RFP) from your notes, a file, or a web page, in your project language. I ask once for what a bidder cannot do without (budget, deadlines, evaluation criteria, contact) and mark anything still missing as `[OPEN: …]` instead of inventing it. The RFP lands at your project root.
>
> **`/flight:rfp-review [file]`** — Checks an RFP with fresh eyes, without the material it was written from, and lists gaps and weak points as numbered questions, the blocking ones first. You answer by number and I work the answers into the RFP.
>
> **`/flight:check-claims [file]`** — Checks every sentence in a document that says something is missing, not named or not covered, with fresh eyes and without our conversation: it searches your original project files in every language they use. You see each claim with the search and the first hit; where a hit contradicts a sentence, I propose a correction that cites the hit, and I change only the sentences you confirm. Without a file, it checks the document I last wrote for you.
>
> **`/flight:textify [request]`** — Works in a `pipeline/` folder inside the folder you are in; "create the pipeline" sets it up. Put recordings in `raw/audio/`, rough notes in `raw/notes/`, office files, PDFs and images in `raw/office/`, and your own writing in `raw/text/`. I turn each file into one revised Markdown document in `output/`, and each subfolder into one document, with any pictures it needs beside it; every passage I added is marked `[ADDED: …]`. Each original then moves to `done/`, with a plain-text copy beside it. A file I cannot read stays in `raw/`, and I tell you why. Recordings need the program Whisper on your computer; without it they stay in `raw/`, I say so and do the rest.
>
> **`/flight:log-activity`** — Scans this project (git commits, plus the flight-workbench history, decisions, and memos) and writes a dated record to `activity-log-<user>.md` at the project root. If fusion already keeps an activity log here, flight reuses that same file and just adds its own days — no second file. Without git it logs workbench activity only.
>
> **`/flight:cadence`** — Reads your session logs (the flight, fusion, and scout workbenches, whichever exist), the activity log, and git, then writes ranked topic lists to `flight-workbench/cadence-<user>.md`: the topics since yesterday, the topics of the last 7 days, and the recurring themes ranked by how many sessions they keep reappearing in. A higher-level digest on top of `/flight:log-activity`.
>
> **`/flight:cleanup`** — Trims your open-task list. Removes tasks you have marked closed (e.g. with `[x]`), and asks you about each task that looks stale or redundant. Strippings go to `flight-workbench/archive/` so nothing is lost.
>
> **`/flight:archive`** — Moves old workbench files (history, memos, decisions) into a timestamped archive bundle. Pre-defined scopes (recent / mid / deep) or describe in your own words ("everything older than April").
>
> **`/flight:unlock`** — Writes a permissions file so you stop getting "Allow Bash? Allow Write?" prompts in this project. Takes effect on next session.
>
> **`/flight:help`** — This explainer.

## Topic: files

> **Where flight keeps things:**
>
> ```
> your-project/
> ├── CLAUDE.md                        ← project language and facts (read every session)
> ├── <prefix>-<your-deliverable>.md   ← documents flight produces for you (project root, default location)
> ├── .claude/settings.local.json      ← optional, written by /flight:unlock
> ├── pipeline/                        ← optional, created by /flight:textify (raw/ for your material, output/ for the documents, done/ for the finished originals)
> └── flight-workbench/                ← internal scaffolding for flight's own tracking
>     ├── history/                     ← one file per session, the durable record (auto-logged)
>     ├── decisions/                   ← important choices you asked me to track
>     ├── memos/                       ← your open tasks (tasks-<user>.md) + memos (memos-<user>.md), via /flight:memo only
>     ├── archive/                     ← /flight:archive and /flight:cleanup move stuff here
>     ├── stilwerk/                    ← style profiles (professional-voice for documents, chat-voice for chat; read-only)
>     └── .flight-setup                ← marker showing when setup ran
> ```
>
> **Project root vs. workbench.** Your deliverables — analyses, drafts, summaries, slide decks, anything flight produces *for you* — sit at the project root next to `CLAUDE.md`, easy to find. `flight-workbench/` is internal scaffolding: session histories, decision records, archived items, and style profiles. You do not need to look in there day-to-day. In particular, `flight-workbench/memos/` is reserved for your open tasks and memos filed via `/flight:memo` — it is **not** where deliverables go.
>
> **Filename rule:** every file flight creates has a date-time prefix. The default format is `YYYY-MM-DD_HH-MM`, like `2026-05-28_04-50-meeting-notes.md` — easy to sort and find. If you want a different shape (e.g. full year, with seconds), set the env var `FLIGHT_FILE_PREFIX` to a `date(1)` strftime string (e.g. `export FLIGHT_FILE_PREFIX='%Y%m%d-%H%M%S'`).
>
> **Where to look for things:** if you cannot find something, ask me "did we talk about X?" — I always check the history folder.

## Topic: language

> **Default is English.** If you want to work in another language, just tell me — I will ask whether to switch the project's language permanently (recorded in CLAUDE.md). Once set, I respond in that language and apply the matching style profiles: a chat-voice profile for conversational replies and a professional-voice profile for documents.
>
> Two profile pairs ship with flight, for English and German: professional-voice (`professional-voice-en.yaml`, `professional-voice-de.yaml`) for documents, and chat-voice (`chat-voice-en.yaml`, `chat-voice-de.yaml`) for chat. For other languages I read the English profile, understand the intent, and apply it in your language.

## Topic: style

> **I apply one of two style profiles, depending on what I am producing.** For chat and conversational replies, I apply the chat-voice profile at `flight-workbench/stilwerk/chat-voice-<LANG>.yaml` — it keeps replies lean, direct, and to the point. For polished documents, I apply the professional-voice profile at `flight-workbench/stilwerk/professional-voice-<LANG>.yaml` — it shapes vocabulary, sentence rhythm, and register so the output reads professionally and respects your time.
>
> **For a risk analysis, a feasibility analysis, or decision support I work to a stricter shape.** I name the largest consequences first, measured by money, people, time, and whether the step can be undone, and before I finish I argue the case against my own conclusion and say which parts of it hold up. Say "quick" if you want the short version: every part stays in, each one held to a single sentence, and the case against my own conclusion is never what goes. I do not always recognise one of these three from the way a request is worded. If you want the stricter shape and I have not offered it, say "treat this as a risk analysis" (or as a feasibility analysis, or as decision support) and I will work to that shape.
>
> You usually do not need to know more. Just chat normally for a quick reply; mention "draft a one-page memo" or "produce a clean summary" when you want a polished document.

## Topic: tasks

> **Open tasks live in `flight-workbench/memos/tasks-<user>.md`** (one file per computer user). They show up automatically every time you `/flight:start`. They are deliberately not kept in CLAUDE.md, because that file is shared with other tools that would overwrite them.
>
> **Three ways tasks get there:**
>
> 1. You run `/flight:memo <task>`.
> 2. You tell me in chat ("can we add X to my list?") — I will offer to file it.
> 3. `/flight:land` carries unresolved tasks forward from the session you just closed.
>
> **Three ways tasks leave:**
>
> 1. You mark a task done in `tasks-<user>.md` (start the line with `- [x]`), then run `/flight:cleanup`.
> 2. `/flight:cleanup` flags stale or redundant tasks and asks you what to do.
> 3. You edit `tasks-<user>.md` directly — it is just a text file, you own it.
