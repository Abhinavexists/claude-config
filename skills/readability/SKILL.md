---
name: readability
description: Repo-wide readability & maintainability improvement (behavior-preserving)
argument-hint: "[optional path/scope]"
---

Follow this prompt directly — do not hand off to another skill (e.g. `simplify`)
or its script orchestration.

Improve the code for readability, maintainability, and developer ergonomics. Not shorter or cleverer — easier for another experienced developer to read, modify, debug, and extend. Prefer clarity over cleverness.

Scope: if arguments are given, restrict to `$ARGUMENTS`; otherwise the whole repository — source, tests, utilities, scripts, config, examples, project-owned code only. Skip generated/vendored/dependency/build/cache/third-party code. Enumerate the file list up front with `git ls-files` (respecting the scope) and work through it in explicit batches, reporting reviewed-vs-total counts; don't sample silently. Apply the same standard everywhere.

Change something only when it concretely improves one or more of: readability,maintainability, correctness clarity, debuggability, ergonomics, consistency, or reduced complexity. Do not refactor for personal style or stylistic churn.

## Standard

Change code only for a rule it fails; two reviewers applying this table to the same code should reach the same verdict. Comments follow the `clean-comments` standard; a false comment in a file you review is fixed in this pass.

| # | Rule | Fails when |
|---|---|---|
| R1 | One name per concept, end to end | The same thing has different names across client, service, env vars or docs |
| R2 | One computation per value | The same value is computed twice, or by two methods that can disagree |
| R3 | Reuse, don't re-implement | A helper duplicates one already in the repo (vendored packages kept self-contained are exempt) |
| R4 | Named constants | A bare number whose meaning or unit isn't obvious at the use site, or a constant whose name states the wrong unit (a literal passed to a parameter whose name already gives its meaning needs no constant) |
| R5 | No false safety | A guard or call looks protective but can't fire, or a silent default hides a failure that should be an explicit error. Remove a no-op and add a missing log line in the pass; report, don't apply, a fix that would start throwing |
| R6 | Types, not casts | `as any` or `!` where the types already fit |
| R7 | No dead code | Unused exports, unreachable branches, or commented-out code (an export used only by tests, or a type in another export's signature, is not dead) |
| R8 | Tests can fail and don't flake | An assertion that can't fail or also passes on an unrelated failure, wall-clock timing in a unit test, or placeholder inputs where the I/O they feed isn't stubbed |
| R9 | Formatting is the formatter's | Hand formatting, or a diff the project formatter would change |

For `.py`/`.ts`/`.js`/`.rs` files, also apply the language idioms in `~/.claude/conventions/languages/<lang>.md` (e.g. Pythonic constructs and exception handling; TS type-narrowing and no floating promises; Rust `Result`/`?` over `unwrap` and iterator adapters) — reference only; this stays a self-contained pass.

Improve:
- Naming: replace vague/abbreviated/misleading/over-generic names with
  intent-revealing ones. Do NOT rename public APIs, exported symbols, config
  keys, DB fields, or externally consumed identifiers without a clearly safe
  reason.
- Control flow: prefer early returns, shallow nesting, clear branching; avoid
  needless else-after-return, clever one-liners, convoluted boolean/ternary
  expressions. Use judgment, not blind rules.
- Abstraction: remove trivial wrappers, redundant classes, single-use
  indirection, unnecessary inheritance — but keep abstractions that give real
  separation, reuse, extensibility, or domain clarity.
- Functions: one clear responsibility, understandable in/out, few params, no
  surprising side effects. Split a long function only when it genuinely aids
  comprehension.
- Data flow: make transformations explicit; add intermediates only when they
  clarify; keep return values predictable and mutable-state ownership clear.
- Error handling: fix swallowed exceptions, over-broad catches,
  misleading/inconsistent messages, lost context. Failures should say what
  failed, why, and whether it's expected. Don't add defensive checks where
  guarantees already exist.
- Consistency: align naming, structure, error handling, return conventions,
  config access, logging, async patterns, and validation across similar code.
- Organization: move misplaced helpers, split unrelated responsibilities, remove
  duplication — only when the result is clearly easier to follow. No wholesale
  repo reorg.
- Comments: fix confusing code via naming/flow/structure first; add a short *why*
  comment only when code can't express it. No "what" comments.
- Code smells: remove dead/unreachable code, duplicated logic, redundant
  vars/conversions, and magic values — only once you've established they're
  genuinely unnecessary.

Tests are production code: improve names, structure, setup/teardown, duplicated logic, unclear assertions, and confusing fixtures so each reads as "given X, when Y, expect Z." Never weaken or drop coverage to shorten tests.

Preserve behavior and contracts: no changes to public APIs, external behavior, business logic, data formats, config contracts, persistence, or concurrency semantics; no perf-sensitive changes without strong justification; no new framework/dependency/pattern for style alone.

Before finishing verify: every eligible file reviewed; public APIs and external contracts intact; behavior unchanged; result is genuinely more readable (not just different); no new inconsistencies or needless abstraction introduced. Then give a short summary: files reviewed, major readability wins, significant refactors, complexity removed, naming/structure improvements, and confirmation that behavior and external APIs were preserved.
