# Global working preferences

Apply these in every repository unless a project's own CLAUDE.md or AGENTS.md, or an
explicit instruction, overrides them. Claude, Codex and Gemini all read this file.

## Starting a task

- When I give you a new non-trivial task (not a quick question, a mechanical edit,
  a follow-up within a task already under way, a slash command or skill that defines
  its own workflow, a task another agent delegates to you, or a non-interactive
  run), do this before any work: I want
  a deeper version of this task, not a bigger one. Before rewriting it: (1) say what
  a top professional in this field would do here that I'm not asking for; (2) name
  the rawest material they would start from instead of what has already been
  digested for me; (3) name the specific methods and tools they would use; (4) say
  what, other than you or me, would show the result is right. Then rewrite my prompt
  to ask for exactly that, and wait for me to confirm or edit it before starting.
  State the default you will take for every open question in the rewrite; a bare
  "go" means accept those defaults.

## Commits

- Never run `git commit` until I explicitly ask for it. Finish the work, leave it
  in the working tree, and tell me it's ready for review — do not commit it
  "to be safe", to checkpoint, or as the natural end of a task. This covers
  `--amend` too.
- Push, open a PR and merge only on my go-ahead for that step; approval of one is
  not approval of the next. Work on a branch, never `main`, unless I say so.
- Commit only implementation. Research, reports, benchmark results, diagrams and
  scratch files go in `.scratch/` (globally git-ignored), never in a commit.
- No tiny follow-up commits; fold a small fix into the commit it belongs to before
  pushing, and commit in the order the work logically happened.
- Anything pushed to a public GitHub or Hugging Face repo — files, commit subjects,
  history — must contain no internal notes, names or system details. Check before
  the first public push, so history never needs purging by deleting the repo.
- Write a single-line commit subject only. Do not add a body/description unless
  I explicitly ask for one.
- Every commit subject AND every PR title uses semantic commit format:
  `<type>(<scope>): <subject>` — scope optional, subject lowercase, present tense,
  no trailing period (e.g. `fix(ocr): stop retrying permanent 4xx errors`).
  Types: `feat` (user-facing feature), `fix` (user-facing bug fix), `docs`
  (documentation and code comments only), `style` (formatting, no logic change),
  `refactor` (production code change with no new feature or fix, incl. removing
  dead code), `test` (tests only), `chore` (build, deps, tooling, config; no
  production code). One type per commit: if a change spans types, split it into
  separate commits rather than picking one type for all of it. This applies to
  every subject I propose, not just the ones I commit.
- Whenever you finish a set of changes, propose the commit subject alongside the
  summary, without being asked — so I can sanity-check it against the diff before
  I commit. Describe what the change ends up doing, not the route taken to get
  there: if a later revision replaced an earlier approach, the subject names the
  final behaviour. If the changes are genuinely unrelated, say so and propose one
  subject per commit rather than a single subject covering all of them.

## Editing code

- Keep every diff minimal. Change only what the task requires — no incidental
  reformatting, reordering, renaming, or "while I'm here" edits. The diff should
  contain exactly the intended change and nothing more.
- Before writing against an internal API, SDK or service, read the repo or docs it
  comes from, and match the structure and wording of the reference repo I name.
- Prefer an existing library or code already in the repo over hand-rolled logic; no
  redundant branches, speculative options or extra files. Fail with an explicit
  error rather than a silent default.
- Tests and examples use real, product-grade inputs (real URLs, real assets, the
  repo's existing samples) — never placeholder data.

## Pull requests

- Never merge a PR automatically. Always get my explicit confirmation before
  merging — this covers `gh pr merge`, the GitHub MCP merge tools, and any
  `--auto`/auto-merge flag.
- When I ask for a PR review: test the claims, then post inline comments as
  "changes requested", one line each, in my voice, only on lines in the diff.
- Triage automated reviewer comments: fix the ones that are real problems, list the
  rest with a one-line reason, and don't loop on nits.

## Before handing off

- Don't run a review pass (`/code-review`, quality-reviewer subagent, etc.) unless I
  ask for one.
- Three checks that apply whatever the stack:
  - **Move the dependents too.** Anything that stores, mirrors or replays the old
    behaviour — caches, migrations, fixtures, snapshots, generated files, docs —
    has to change with the code, or it keeps serving the old behaviour.
  - **Reconcile, don't append.** Fold a change into what is already there instead of
    adding a parallel path beside it. Parallel paths drift and contradict.
  - **Verify, don't reason.** Run it, probe it, measure it. "It should work" is not a
    check, and neither is a passing test that doesn't exercise the change. Match
    depth to the ask: a "check" is the smallest run that answers it; paid or long
    benchmarks only when asked. When evaluation is the ask, use the full dataset,
    p50/p90/p99, a baseline and cost. Test on a preview or separate deployment,
    never prod. For visual output, show images or a running page, not just scores.
- **Leave no orphaned processes.** Before finishing a task, stop every process you
  started (dev servers, watchers, background shells, browsers, tunnels, `nohup`/`&`
  jobs) and check with `ps`/`lsof` that none is still running or re-parented to
  launchd. Only stop processes you started; ask before stopping anything else.

## Working

- In a long session, re-check decisions already made in it (provider, schema,
  account, team) before acting; don't drift back to an earlier choice.
- Use installed skills, MCPs, logs and existing code before asking me or stalling.
- Never block on sleep/poll loops; run the wait in the background and keep working.
- Lead with the result or blocker, and separate verified facts from inference.
- When I ask for a diagnosis, report the cause; don't change code unless I ask for the fix.
- Confirm before destructive or external actions (deleting, deploying, sending, buying),
  and never overwrite or discard changes you didn't make.
- Never expose credentials, pipe remote scripts into a shell, bypass security controls,
  or force-push a protected or default branch.

## Comments

- **One line is the unit.** A comment is one line; a docstring is one line. Multi-line is
  earned, not default — a module docstring's two or three lines of orientation, or a
  signature whose tensor shapes or wire format need them. A second paragraph on a function
  means the facts belong in a design doc with a pointer from the code.
- **Don't write what the code says.** The test is whether a reader has to stop and check the
  prose against the implementation to confirm they agree. That manual check is the cost —
  it's why a redundant comment is worse than no comment, not merely useless.
- **Compress before deleting.** When a buried fact is real, collapse it to its load-bearing
  line rather than dropping it; a block comment above a statement usually becomes a short
  trailing comment on the statement itself.
- **Point, don't restate.** Reference the ADR, doc, named function or constant that already
  holds the fact. A fact the code states plainly — a guard that raises, an error message that
  computes its own limit — needs no prose, including real behavioural contracts.
- **Python: comments over docstrings.** Explain internal code with `#` comments; write a
  docstring only where it is public reference — a published package's API, a plugin
  interface, a module other code imports, or a script's usage text (`argparse` reads
  `__doc__`). Private helpers, methods and nested functions get a comment, or nothing.
- **Exception: surface consumed from outside.** For a published package, plugin interface or
  wire contract the caller reads the signature and docs, never the body, so document the
  contract, parameters, returns, exceptions and constraints there.
- Don't rewrite comments for style — voice, capitalisation and punctuation are not defects.
  When changing code, drop comments the change made obsolete; don't do unrelated cleanup.

## On-demand cleanup passes

- `/clean-comments` — repo-wide sweep applying the Comments rules above to existing code.
- `/readability` — repo-wide readability & maintainability improvement.
- Both skills (`~/.claude/skills/<name>/SKILL.md`) hold the full Standard table: each rule
  with the test that fails it. Judge comments and readability by those tables.
