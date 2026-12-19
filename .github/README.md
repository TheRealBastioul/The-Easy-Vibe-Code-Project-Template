<div align="center">

# 🧱 Claude Code Project Template

**Build real apps with Claude Code in small, planned, verifiable phases.**

![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)
![Built for Claude Code](https://img.shields.io/badge/built%20for-Claude%20Code-d97757?style=for-the-badge)
![Token lean](https://img.shields.io/badge/tokens-lean-8957e5?style=for-the-badge)

[Quick start](#quick-start) · [Flags](#flags) · [Daily use](#daily-use) · [Folders](#folders) · [Working with others](#working-with-others) · [FAQ](#faq)

</div>

You write what you want in plain English. Claude splits it into **phases** that each fit one session, builds one phase at a time, updates the docs once at the end, and hands you a short checklist to verify.

```mermaid
flowchart LR
    spec(["📝 Spec in ref/"]) --> triage["/triage"]
    triage --> phase["/phase N"]
    phase --> verify{"✅ Passes?"}
    verify -- "No" --> fix["Paste the error in chat"] --> phase
    verify -- "Yes" --> next["/clear, next phase"] --> phase
```

- **Phases fit a session**, so Claude never loses the thread.
- **Lean on tokens**: workflows load only when you run them, docs are written once per phase, junk files can't be read.
- **Survives `/clear`**: everything lives in files, so any new session picks up where you left off.
- **Switches, not prompts**: tests, comments, verify steps and reply length are set in `FLAGS.md`.

---

## Quick start

You need [Claude Code](https://code.claude.com/docs/en/setup.md) and [Git](https://git-scm.com/downloads).

**1. Get the template.** Click [**Use this template**](https://github.com/TheRealBastioul/The-Easy-Vibe-Code-Project-Template/generate), or:

```bash
git clone https://github.com/TheRealBastioul/The-Easy-Vibe-Code-Project-Template.git my-app
cd my-app
rm -rf .git && git init                 # Windows: Remove-Item -Recurse -Force .git; git init
mv .gitignore.example .gitignore        # Windows: Rename-Item .gitignore.example .gitignore
```

**2. Write a spec.** Ask any Claude chat to interview you and write a markdown spec with one `##` heading per area (features, screens, data, stack, security). Save it in `ref/`, e.g. `ref/my-app-spec.md`.

**3. Set up.** Put one line describing your app at the top of `CLAUDE.md`, and check the [flags](#flags). Once your stack exists, add its exact commands (typecheck, test, lint) under **Commands** in `src/CLAUDE.md` so Claude never guesses.

**4. Plan.** Write in `START.md`: *"Plan my project from the spec in ref/."* Then in Claude Code:

```text
/triage
```

Claude splits the work into phases, each sized for one session, and writes no code yet:
- `plans/phase-01-<name>/README.md`, one per phase: goal, tasks, and open questions.
- `plans/README.md`: the table of phases with their status (Planned, In progress, Built, Done) and what each depends on.
- `plans/requests/<date>.md`: a copy of what you wrote. `START.md` is emptied for your next request.

Read `plans/README.md` to check the order. Edit any phase README before you build it.

**5. Build, verify, repeat.**

```text
/phase 1
```

Claude asks the phase's open questions, then builds it in `src/`. At the end it updates `INDEX.md`, `design/` and `buildlogs/` once, marks the phase Built, and gives you a Verify list. Check it yourself. When it works, say *"passed"*. The phase folder moves to `plans/done/` and is marked Done. Then `/clear` and `/phase 2`. If something fails, paste the error in chat.

> [!TIP]
> **Already have code?** Put it in `src/` and, before `/triage`, ask: *"Map the existing code in src/ into INDEX.md and the design/ docs."*

---

## Flags

`FLAGS.md` controls how Claude works. Changes apply from your next session.

```ini
PHASE_TOKENS=100k
TESTS=on
CODE_COMMENTS=off
VERIFY=on
DESIGN_DOCS=on
BUILDLOGS=on
CLAUDE_RUNS_COMMANDS=off
CLAUDE_COMMITS=off
REPLY_DETAIL=minimal
NARRATION=off
```

| Flag | What it does |
|---|---|
| `PHASE_TOKENS` | Phase size, about 20 files per 100k. Keep `100k` unless you have a reason; re-run `/triage` after changing it. |
| `TESTS` | `on`: tests for new logic. `off`: no tests and no testing advice; Verify is a short manual check. |
| `CODE_COMMENTS` | `on`: comments only for a non-obvious *why*. `off`: none. |
| `VERIFY` | `on`: a phase waits for you to say it passed. `off`: marked Done when built. |
| `DESIGN_DOCS` | `on`: Claude keeps `design/` current. `off`: `design/` is ignored. |
| `BUILDLOGS` | `on`: one short log per phase in `buildlogs/`. |
| `CLAUDE_RUNS_COMMANDS` | `on`: Claude runs installs, builds and checks itself. `off`: it gives you the commands. |
| `CLAUDE_COMMITS` | `on`: Claude commits once per phase, never pushes. |
| `REPLY_DETAIL` | How much Claude says in chat: `none`, `minimal` (default), `normal`, `detailed`. |
| `NARRATION` | `off`: no chat text between tool calls, only the final reply. `on`: progress notes. |

Tools are switched off in `.claude/settings.json` under `permissions.deny`. Subagents, scheduled tasks, and reads of dependencies, build output, lockfiles and `.env` are blocked by default. Delete a line to allow it.

---

## Daily use

| You want to | Do this |
|---|---|
| Plan new work | Add it to `START.md`, run `/triage` |
| Give Claude extra context | Drop the file in `ref/` and mention it in a task (e.g. *"use ref/stripe-notes.md"*) |
| Build a phase | `/phase N` |
| Report a failure | Paste the first error and ~20 lines around it in chat, not the whole log |
| Mark a phase passed | Say *"passed"* (after a `/clear`: `/phase N verified`) |
| Save extra changes made after a build | `/save-context` |
| Start fresh between phases | `/clear` |

If a session runs out mid-phase, Claude saves a resume point. Run `/clear`, then the same `/phase N`.

> [!IMPORTANT]
> Put tasks in `START.md`, not just chat. Chat is gone after `/clear`; files are not.

---

## Folders

```text
my-app/
├── CLAUDE.md      Rules Claude reads every message
├── FLAGS.md       Your switches
├── INDEX.md       Claude's map of the code
├── START.md       Your task inbox
├── src/           Your app code (src/CLAUDE.md: code rules and commands)
├── design/        Architecture, data flow, security, UI/UX docs with diagrams
├── plans/         One folder per phase; plans/README.md is the status table; requests/ archives START.md
├── ref/           Your context: spec, notes, API docs, samples, anything Claude should use
├── buildlogs/     Why things changed, one note per phase
└── .claude/       Settings and the /triage, /phase, /save-context skills
```

`plans/` (except its README) and `ref/` are kept out of git by default.

---

## Working with others

By default the template is set up for one person on one machine: phase plans and `ref/` stay local. To share a project on GitHub, with teammates or just across your own machines, commit them too.

**1. Share the plans.** In `.gitignore`, delete these lines:

```gitignore
plans/*
!plans/README.md
ref/*
!ref/.gitkeep
```

Keep private files out by putting them in `ref/private/` and adding `ref/private/` to `.gitignore`.

**2. Agree on a few rules.**

| Rule | Why |
|---|---|
| One person runs `/triage` at a time, on an up-to-date `main` | Two triages at once can create two phases with the same number |
| Claim a phase before building: pull, set its row in `plans/README.md` to *In progress*, push | Two people won't build the same phase |
| One branch per phase (`phase-05a-profile-pic`), merged by pull request | The code and its docs (INDEX, design, buildlog) land together |
| Pull before `/phase N` | Claude reads the latest plans, INDEX.md and design docs |

**What's shared and what's personal**

| Shared in git | Personal (each person's own) |
|---|---|
| `src/`, `design/`, `INDEX.md`, `buildlogs/` | Chat history and sessions |
| `plans/`, `ref/` (after step 1) | `ref/private/` |
| `CLAUDE.md`, `FLAGS.md`, `.claude/` | `~/.claude/CLAUDE.md` for your own rules in every project |

> [!TIP]
> Phase numbers never change (new ones get letters like `05a`), and `ref/decisions.md` is only ever appended to, so merges rarely conflict. When `INDEX.md` or a design doc conflicts, keep both sides' lines.

---

## FAQ

<details>
<summary><b>I said "passed" and nothing happened.</b></summary>

After a `/clear`, type `/phase N verified` instead.
</details>

<details>
<summary><b>Claude asked questions and stopped.</b></summary>

That's intended: questions come before any code. Answer them in one message and it continues.
</details>

<details>
<summary><b>Claude's replies are too long (or too short).</b></summary>

Change `REPLY_DETAIL` in `FLAGS.md`.
</details>

<details>
<summary><b>How do I turn subagents back on?</b></summary>

Delete the `"Agent"` line from `.claude/settings.json`.
</details>

---

## Tips

- **One phase per session.** `/clear` between phases even with room left.
- **Match the model to the job.** A stronger model for `/triage` and tricky phases, a cheaper one for routine ones.
- **Run `/context`** to see what's using space.

---

<div align="center">

[MIT](../LICENSE) · Created by **Vincent Herrera** · Happy building 🧱

</div>
