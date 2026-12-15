# src

Loads only when Claude reads a file in src/.

- Match the surrounding code. No new folder, dependency or abstraction unless the current task needs it.
- Keep files under ~300 lines; split by responsibility so reads and edits stay small.
- If CLAUDE_RUNS_COMMANDS=on, after a change run the narrowest check (typecheck or the one test file), not the whole suite.
- TESTS=on: tests for new logic sit next to the code. Off: write and run none.
- CODE_COMMENTS=off: none, except tool directives (lint/type pragmas, license headers). On: only a non-obvious why.
<!-- Add project code rules above, one line each: layering, auth, error handling. -->

## Commands
<!-- Exact commands so Claude never guesses, one per line, e.g.
- Typecheck: npm run typecheck
- One test file: npx vitest run <path>
- Lint/format: npm run lint -- --fix -->

