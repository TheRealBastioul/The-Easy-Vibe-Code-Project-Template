<div align="center">

# 🧱 Claude Code Project Template

### Build real apps with Claude Code in small, planned, verifiable phases.

**Plan once. Build in slices. Verify. Repeat.**<br/>
Lean on tokens, heavy on results, nothing you don't need.

<br/>

![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)
![Built for Claude Code](https://img.shields.io/badge/built%20for-Claude%20Code-d97757?style=for-the-badge)
![Method: YAGNI](https://img.shields.io/badge/method-YAGNI-2ea44f?style=for-the-badge)
![Token lean](https://img.shields.io/badge/tokens-lean-8957e5?style=for-the-badge)

<br/>

[**Quick start**](#-quick-start) &nbsp;·&nbsp;
[**Daily loop**](#-the-daily-loop) &nbsp;·&nbsp;
[**Commands**](#%EF%B8%8F-commands) &nbsp;·&nbsp;
[**Flags**](#%EF%B8%8F-flags) &nbsp;·&nbsp;
[**Folders**](#-folder-map) &nbsp;·&nbsp;
[**FAQ**](#-faq)

</div>

<br/>

> [!NOTE]
> **The idea in one sentence:** you write what you want in plain English, Claude turns it into phases that each fit in one session, builds one phase at a time, writes the docs **once** at the end of each phase, and hands you a checklist to verify it.

---

## ✨ Why this template

<table>
<tr>
<td width="50%" valign="top">

### 🧩 Phases that fit a session
Work is split into slices sized by `PHASE_TOKENS` (default 100k, about 20 files). Each phase is planned, built, documented and verified in one sitting, so Claude never loses the thread.

</td>
<td width="50%" valign="top">

### 🪙 Built to save tokens
Workflows load only when you call them. Docs are written once per phase, not after every file. Junk files are blocked from being read at all.

</td>
</tr>
<tr>
<td valign="top">

### 🎛️ On/off flags
Don't want tests? Code comments? A verify step? Flip a switch in `FLAGS.md`. Block subagents and background tools in `settings.json`.

</td>
<td valign="top">

### 🗺️ Docs humans actually read
Architecture, data flow and security docs come with **Mermaid diagrams**, kept current automatically at the end of every phase.

</td>
</tr>
<tr>
<td valign="top">

### 📥 One inbox for ideas
Drop any request into `START.md`, run `/triage`, and it lands in the right phase without redoing finished work.

</td>
<td valign="top">

### 🔁 Survives `/clear`
Everything Claude needs lives in files. Start a fresh session anytime and pick up exactly where you left off.

</td>
</tr>
</table>

---

## 🧭 How it works

```mermaid
flowchart LR
    spec(["📝 Your spec<br/>in ref/"]) --> start["📥 START.md"]
    start --> triage["/triage"]
    triage --> phase["/phase N"]
    phase --> verify{"✅ Verify<br/>passes?"}
    verify -- "No" --> err["Paste output into<br/>ref/error.md"]
    err --> fix["Claude fixes it"] --> verify
    verify -- "Yes" --> ok["Tell Claude<br/>it passed"]
    ok --> clear["/clear"] --> phase
```

Every phase moves through four states. `plans/README.md` shows where each one stands.

```mermaid
stateDiagram-v2
    direction LR
    state "Planned" as P
    state "In progress" as I
    state "Built (awaiting verify)" as B
    state "Done" as D
    [*] --> P: /triage
    P --> B: /phase N
    P --> I: session ran out
    I --> B: /phase N again
    B --> D: you confirm it passed
    D --> [*]
```

> [!TIP]
> With `VERIFY=off` a phase goes straight from building to **Done**.

---

## 🚀 Quick start

> [!IMPORTANT]
> **You need:** [Claude Code](https://code.claude.com/docs/en/setup.md) and [Git](https://git-scm.com/downloads).

### 1 · Get the template

Click [**Use this template**](https://github.com/TheRealBastioul/The-Easy-Vibe-Code-Project-Template/generate) on GitHub, or clone it:

```bash
git clone https://github.com/TheRealBastioul/The-Easy-Vibe-Code-Project-Template.git my-app
cd my-app
```

### 2 · Make it yours

Start a fresh git history and turn on the ignore file, so your plans and private notes stay out of git:

| | macOS / Linux | Windows PowerShell |
|---|---|---|
| **Fresh history** | `rm -rf .git && git init` | `Remove-Item -Recurse -Force .git; git init` |
| **Ignore file** | `mv .gitignore.example .gitignore` | `Rename-Item .gitignore.example .gitignore` |

> [!TIP]
> **Already have code?** Drop it into `src/`, open Claude Code, and before your first `/triage` ask in chat:
> *"Map the existing code in src/ into INDEX.md and the design/ docs."*
> Claude fills in the index and design docs once, so triage and every phase know where everything is instead of searching.

### 3 · Write your app spec

Ask Claude (claude.ai or any chat) to interview you:

```text
I want to build <your app idea>. Ask me questions one at a time until you
understand it, then write a detailed markdown spec with one ## heading per
area: purpose, users, each feature, screens, data, tech stack, and security.
```

Save the answer as a file in `ref/`:

```text
my-app/
└── ref/
    └── my-app-spec.md
```

### 4 · Two-minute setup

| File | Do this |
|---|---|
| `CLAUDE.md` | Replace the top comment with **one line**: what the app is and who it is for. |
| `FLAGS.md` | Set your phase size and flip any switch you want. Defaults are sensible. See [Flags](#%EF%B8%8F-flags). |
| `src/CLAUDE.md` | Once your stack exists, fill in **Commands** (typecheck, one test file, lint). |

### 5 · Plan the project

Write this in `START.md`:

```text
Prepare my project using the .md file in the ref folder and create all the
plans needed for the project. If there are open questions, address them at
the phase they affect.
```

Open Claude Code in the project folder and run:

```text
/triage
```

Claude reads your spec and creates numbered phases in `plans/`. **No code is written yet.** It asks only the questions that change the phase order; everything else waits for its phase.

### 6 · Build phase 1

```text
/phase 1
```

1. If the phase has **open questions**, Claude asks them all at once and waits. Answer in one message.
2. Claude **builds every task** without stopping, writing code only.
3. At the end it does **one docs pass**: status table, `INDEX.md`, decisions, design docs and diagrams, buildlog.
4. It replies with its **judgment calls** and a **Verify checklist** for you to run.

### 7 · Verify and move on

| Result | What to do |
|---|---|
| ✅ **It works** | Say *"passed"*. After a `/clear`, type `/phase 1 verified` instead. |
| ❌ **Something fails** | Paste the error into `ref/error.md` and say *"read ref/error.md"*. |

Then start the next one:

```text
/clear
/phase 2
```

🎉 Repeat until every phase is **Done**.

---

## 🔁 The daily loop

| Situation | You do | Claude does |
|---|---|---|
| 🆕 Start a phase | `/phase N` | Reads that phase's plan and the spec sections it points to, then builds |
| ❓ Claude asks questions | Answer all of them in one message | Keeps going, records your answers at the end |
| ❌ A check fails | Paste output into `ref/error.md` | Finds the failing line, fixes it, empties the file once you confirm |
| ✅ A check passes | Say *"passed"* (or `/phase N verified`) | Marks it Done, moves it to `plans/done/` |
| ➕ More changes after a build | Ask for them, then `/save-context` | Changes code only, then updates the docs once |
| 🔋 Session running low mid-build | Nothing | Saves a resume point and tells you to `/clear` and rerun `/phase N` |
| 💡 New idea mid-project | Add it to `START.md`, then `/triage` | Slots it into the right phase |

> [!IMPORTANT]
> **You don't run `/save-context` after a normal build.** The end of `/phase N` already saved everything. Use `/save-context` only after **extra** changes you asked for once the phase was built.

---

## 📥 Using START.md

`START.md` is your **inbox**. Anything you want built, changed or fixed goes here first.

```markdown
# START

Untriaged tasks. Write freely, then run `/triage`.

- Add a dark mode toggle to the settings page
- Login should lock the account after 5 failed attempts
- The export button on the reports page crashes with large files
- Read ref/payments-notes.md and plan Stripe checkout
```

Run `/triage` and Claude:

- files each task into an existing or new phase, ordered so nothing gets redone,
- copies your exact wording into that phase so nothing is lost,
- records decisions in `ref/decisions.md`,
- clears `START.md` for next time.

> [!CAUTION]
> Put tasks in `START.md`, not just in chat. Chat is gone after `/clear`; files are not.

---

## 🗂️ What a phase looks like

Each phase is a folder with one README, `plans/phase-03-auth/README.md`:

```markdown
# Phase 03: Auth
Goal: Users can sign up, log in and log out.
Refs: ref/my-app-spec.md § Authentication

## Requested
Login should lock the account after 5 failed attempts

## Open questions
- [ ] Email verification required before first login?

## Tasks
- [ ] Session middleware · files: src/server/auth.ts · done when: /me returns 401 logged out
- [ ] Lockout after 5 failures · files: src/server/login.ts · done when: 6th attempt returns 423

## Resume point
```

Every task names **the files it touches** and **one check that proves it's done**, so Claude goes straight to the right place and knows when to stop. **Refs** point at a *section* of your spec, so Claude reads just that part instead of the whole spec every phase. Status and dependencies live only in the `plans/README.md` table.

> [!TIP]
> Give your spec clear `##` headings (Authentication, Payments, ...). That's what Refs point at.

---

## ⌨️ Commands

| Command | Run it when | What happens |
|---|---|---|
| `/triage` | You wrote tasks in `START.md` | Tasks become phases in `plans/`; no code is written |
| `/phase N` | Starting or resuming phase N | Builds the phase, writes docs once, gives you a Verify list |
| `/phase N verified` | Phase N passed and you're in a new session | Marks it Done and moves it to `plans/done/` |
| `/save-context` | You asked for extra changes after a phase was built | Updates the docs for those changes in one pass |
| `/clear` | Between phases | Built in. Starts a fresh, cheap session |
| `/context` | Curious what's using space | Built in. Shows context usage |

---

## 🎛️ Flags

### Behavior switches: `FLAGS.md`

`FLAGS.md` is loaded with **every** message, so it holds only bare `KEY=value` lines (~60 tokens). The fine print lives in the skill or folder rule that uses each flag and loads only when needed.

```ini
PHASE_TOKENS=100k
TESTS=on
CODE_COMMENTS=off
VERIFY=on
DESIGN_DOCS=on
BUILDLOGS=on
CLAUDE_RUNS_COMMANDS=off
CLAUDE_COMMITS=off
SELF_STARTED_SKILLS=off
SHORT_REPLIES=on
```

**Phase size**

| Flag | Value | Effect |
|---|---|---|
| `PHASE_TOKENS` | **`100k` (recommended default)**, `150k`, `300k`, ... | `/triage` sizes each phase to fit about this much session context: roughly **20 files per 100k**. |

> [!WARNING]
> **Keep the default unless you have a reason not to.** Smaller phases mean sharper, cheaper sessions. Bigger phases mean fewer sessions, but every message carries more context, so each turn costs more and Claude makes more mistakes late in a long session. If you raise it, stay well under your model's context window and **re-run `/triage`** so existing phases are resized.

**Switches**

| Flag | `on` | `off` |
|---|---|---|
| `TESTS` | Tests for new logic, run in Verify | No tests; Verify is build/start plus a quick manual check |
| `CODE_COMMENTS` | Comments only for a non-obvious *why* | No comments, except lint/type directives and license headers |
| `VERIFY` | Phase waits for you to confirm it passed | Phase is marked Done when the build ends |
| `DESIGN_DOCS` | `design/` is kept current; Claude reads a section when a task touches that area | `design/` is never read or written (`INDEX.md` is still kept) |
| `BUILDLOGS` | One buildlog per phase | No buildlogs |
| `CLAUDE_RUNS_COMMANDS` | Claude runs installs, builds and tests, runs the automated Verify checks itself and hands you only the manual ones | Claude gives you exact commands to run |
| `CLAUDE_COMMITS` | Claude commits once per phase, never pushes | You commit |
| `SELF_STARTED_SKILLS` | Claude may start skills on its own | Skills run only when you type them |
| `SHORT_REPLIES` | No recaps: judgment calls, blockers, next step | Fuller replies |

### Tool switches: `.claude/settings.json`

Token-hungry tools are switched off with `permissions.deny`. A denied tool is **removed from Claude's tool list**: it costs zero tokens and can't be used, even in auto mode.

| Deny entry | Blocks | Default |
|---|---|---|
| `"Agent"` | All subagents: Explore, Plan, general-purpose, forks | 🔒 blocked |
| `"CronCreate"`, `"ScheduleWakeup"`, `"Monitor"` | Scheduled tasks, self-paced loops, background monitors | 🔒 blocked |
| `"WebSearch"`, `"WebFetch"` | Web search and page fetching | 🔓 allowed |
| `Read(...)` entries | `node_modules`, build output, lockfiles, `.env` | 🔒 blocked |

> [!TIP]
> **Delete a line to allow a tool; add one to block it.** A personal settings file can't override a deny, so the line itself has to go.

---

## 📁 Folder map

```text
my-app/
├── CLAUDE.md               Rules Claude reads every message
├── FLAGS.md                Phase size and on/off behavior switches
├── INDEX.md                Claude's flat map of the code (one line per folder)
├── START.md                Your task inbox
├── LICENSE
├── src/                    Your app code
│   └── CLAUDE.md           Code rules + exact commands (loads only in src/)
├── design/                 Human-friendly docs with Mermaid diagrams
│   ├── ARCHITECTURE.md     Stack and how the parts connect (diagram)
│   ├── DATAFLOW.md         Models (ER diagram) and data flows
│   ├── SECURITY.md         Trust boundaries, auth, secrets
│   ├── UI.md               Tokens and shared components
│   └── UX.md               Screens and user flows
├── plans/                  Phases and progress
│   ├── README.md           Status table for every phase
│   ├── phase-NN-<slug>/    One folder per phase
│   └── done/               Verified phases
├── ref/                    Your spec and working notes
│   ├── <your-spec>.md      You write it
│   ├── decisions.md        Decisions log (Claude appends)
│   └── error.md            Paste failing output here (emptied once fixed)
├── buildlogs/              One short note per phase: why things changed
└── .claude/
    ├── settings.json       Tool switches and blocked files
    └── skills/             /triage, /phase, /save-context
```

| Folder | Who writes it | When | In git |
|---|---|---|---|
| `src/` | Claude | While building | ✅ |
| `INDEX.md` | Claude | Once, at the end of each phase | ✅ |
| `design/` | Claude | Once, at the end of each phase | ✅ |
| `buildlogs/` | Claude | Once, at the end of each phase | ✅ |
| `plans/` | Claude | `/triage` and the end of each phase | Only `plans/README.md` |
| `ref/` | You and Claude | Spec and errors by you; logs by Claude | ❌ |

---

## 🗺️ Design docs

The `design/` docs are written for **you** first. Diagrams show how things connect; tables hold the details, and neither repeats the other.

Claude uses two maps:

| Map | Answers | When Claude reads it |
|---|---|---|
| `INDEX.md` | *Where* does code live, and what already exists? | Every message (it's tiny: one line per folder) |
| `design/` | *How* do the parts connect? | Only the section a task touches, e.g. `SECURITY.md` for an auth task, or when unsure |

> [!NOTE]
> `INDEX.md` is updated at the end of every phase, even with `DESIGN_DOCS=off`.

| Doc | Diagram |
|---|---|
| `ARCHITECTURE.md` | Flowchart of users, modules, workers, stores and external services, grouped by layer |
| `DATAFLOW.md` | ER diagram of models and relations, flowchart of data movement, sequence diagrams for long flows |
| `SECURITY.md` | Trust-zone flowchart with the check at each boundary, plus a login sequence once auth exists |
| `UX.md` | Small flowcharts for user flows that branch |

Shapes are consistent everywhere: `([ ])` user or client · `[ ]` module · `[( )]` data store · `{{ }}` external service.

---

## 🪙 How it saves tokens

| Mechanism | Saving |
|---|---|
| Workflows live in **skills** that load only when you type the command | Nothing workflow-related rides along on every message |
| Phase reference material (`closing.md`) loads **only at the end of a phase** | The build itself carries a smaller skill |
| Docs are written **once per phase**, never mid-build | No edit-then-re-edit of the same files |
| Phases reference **spec sections**, not the whole spec | A long spec isn't re-read every phase |
| A flat **`INDEX.md`** (one line per folder) rides along with every message | Claude knows where code lives and what already exists without reading docs or searching |
| `design/` is read **only when a task touches that area**, one section at a time | Accurate on the tasks that need it, free on the ones that don't |
| No write-only docs: finished phases aren't re-ticked, buildlogs don't list files | Nothing is written that nobody reads |
| `FLAGS.md` holds bare switches; explanations live here in the README | ~60 tokens per message instead of ~400 |
| Denied tools are **removed** from Claude's tool list | No subagent, loop or monitor definitions in context |
| Dependencies, build output, lockfiles are **unreadable** | No accidental 50k-token file reads |
| Folder rules (`src/CLAUDE.md`) load only when Claude works there | Code rules don't cost anything during planning |
| Rules: grep first, read ranges, batch calls, edit don't rewrite | Fewer, smaller round trips |
| `SHORT_REPLIES=on` | No recaps of code you can already see |

---

## 🛠️ Customize

| File | What to change |
|---|---|
| `CLAUDE.md` | Your one-line app description at the top. |
| `FLAGS.md` | Phase size and behavior switches. |
| `.claude/settings.json` | Tool switches and blocked files. Add your stack's build folders if they're missing. |
| `src/CLAUDE.md` | Your code rules, one line each, and your exact commands under **Commands**. |
| `INDEX.md` | Nothing: Claude maintains it. Fix a line by hand if it's ever wrong. |
| `.gitignore` | Uncomment lines to keep `design/`, `buildlogs/`, `.claude/`, `CLAUDE.md`, `FLAGS.md` or `INDEX.md` out of your repo. |

> [!TIP]
> Comments written as `<!-- ... -->` inside CLAUDE.md files are stripped before Claude reads them, so leftover placeholders cost nothing.

---

## ❓ FAQ

<details>
<summary><b>I said "passed" and nothing happened.</b></summary>
<br/>

The `/phase` workflow only loads when you type it. In the same session as the build, *"passed"* works. After a `/clear`, type `/phase N verified`.
</details>

<details>
<summary><b>Claude asked questions and stopped. Is that normal?</b></summary>
<br/>

Yes. Open questions are asked all at once before any code is written, so nothing gets built on a wrong guess. Answer them in one message and it continues.
</details>

<details>
<summary><b>I don't want any testing.</b></summary>
<br/>

Set `TESTS=off` in `FLAGS.md`. Claude writes no tests and the Verify list becomes "build, start, quick manual check". Set `VERIFY=off` too if you want phases marked Done without a check.
</details>

<details>
<summary><b>Can Claude run the commands and commit for me?</b></summary>
<br/>

Yes: `CLAUDE_RUNS_COMMANDS=on` and `CLAUDE_COMMITS=on`. Claude commits once per phase and never pushes.
</details>

<details>
<summary><b>I asked for more changes after a phase was built. Are the docs out of date?</b></summary>
<br/>

Until you run `/save-context`, yes. Follow-up changes touch code only; `/save-context` updates every affected doc in one pass. If you confirm the phase passed first, Claude saves them for you.
</details>

<details>
<summary><b>The session ran out in the middle of a phase.</b></summary>
<br/>

Claude saves a resume point in the phase README on its own. Run `/clear`, then the same `/phase N`; it picks up from the resume point.
</details>

<details>
<summary><b>Does Claude still use ARCHITECTURE.md?</b></summary>
<br/>

Yes, when it matters. `INDEX.md` tells Claude *where* code lives on every message. A task that adds a module, an entry point or a cross-layer call also reads the Overview in `ARCHITECTURE.md`; auth tasks read `SECURITY.md`; model changes read `DATAFLOW.md`. Claude also reads them whenever it's unsure. Only the needed section is read.
</details>

<details>
<summary><b>How do I turn subagents back on?</b></summary>
<br/>

Delete the `"Agent"` line from `.claude/settings.json`.
</details>

<details>
<summary><b>Should I commit <code>plans/</code> and <code>ref/</code>?</b></summary>
<br/>

By default no: they're working notes, and `ref/` may hold private details. Only `plans/README.md` is tracked, as a progress table. Edit `.gitignore` if you want them in.
</details>

---

## 💡 Tips

- **One phase per session.** `/clear` between phases even with room left. A fresh session is cheaper and sharper.
- **Match the model to the job.** Opus for `/triage` and tricky phases, Sonnet for routine ones.
- **Prefer typed languages.** Type errors catch mistakes instantly, without a test run.
- **Add a format-on-save hook** once your stack exists, so Claude never spends tokens on formatting.
- **Files over chat.** Anything Claude must remember belongs in a file.

---

<div align="center">

## 📄 License

[MIT](LICENSE) · Created by **Vincent Herrera**

Free to use, modify and share. Keep the copyright notice in copies of the template itself.

<br/>

**Happy building.** 🧱

</div>
