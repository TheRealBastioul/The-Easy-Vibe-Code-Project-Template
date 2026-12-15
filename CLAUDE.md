# CLAUDE.md

<!-- Replace with one line: what the app is and who it is for. HTML comments are stripped before loading, so unfilled placeholders cost nothing. -->

Code `src/` · Design `design/` · Plan `plans/` · Reference `ref/` · History `buildlogs/`.

@FLAGS.md
@INDEX.md

## Workflow
User commands: `/triage`, `/phase N`, `/save-context`.
- New session with no command: read plans/README.md and the current phase's Resume point. A command's skill says what else to read.
- Near the session limit mid-build, follow "Out of room mid-build" in .claude/skills/phase/SKILL.md without being asked.
- Phase size: one phase = one session of about PHASE_TOKENS, one layer or feature slice, ~20 files per 100k.

## Context rules
- Grep or Glob first, then Read only the matching range (offset, limit). Never read a whole large file to find one part.
- Read each file once per session; reuse what you read. Do not re-read a file to check an edit.
- Search inline. Web search or fetch only when the task cannot proceed without it.
- Do not explore: no repo-wide ls, tree or find. INDEX.md, the task's files and Grep say where to look. Check INDEX.md before writing a new helper or folder.
- design/ (skip if DESIGN_DOCS=off): read only the needed section, and only when a task changes that area or you are unsure. ARCHITECTURE: new module, entry point or cross-layer call. DATAFLOW: models, stores, integrations. SECURITY: auth, permissions, input handling, secrets. UI/UX: shared components, screens, flows.
- Put independent reads, greps and edits in one message, not one per turn.
- Change existing files with Edit; Write only new files.
- If CLAUDE_RUNS_COMMANDS=on: use quiet or summary flags; run only the checks for changed code, the full suite once at the end.
- ref/decisions.md: Grep by keyword; never read it whole.
- ref/error.md: Grep for the first error line and read around it. Read the whole file only if that finds nothing. Name the failing line before proposing a fix. Empty the file once the user confirms the fix.
- Read buildlogs/ and plans/done/ only when the user asks.

## Rules
- YAGNI: build only what the current task needs. No speculative abstractions, options, config or docs.
- Docs record what code and git cannot. Never restate the code.
- Docs once per phase: while building or making follow-up changes, edit no file in plans/, design/, ref/, buildlogs/ or INDEX.md. The /phase closing pass saves a build; /save-context saves follow-ups. Exceptions: running out of room mid-build, and emptying ref/error.md.

## Compact instructions
Keep: current phase and task, tasks done, files changed this session, unresolved errors, decisions made, question answers, judgment calls, design facts changed (all pending the closing pass), follow-up changes not yet saved. Drop: file contents already written, resolved errors.
