# Changelog

All notable changes to this project are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows [SemVer](https://semver.org/).

## [0.8.0] - 2026-12-12

### Added

- `tend-tests`: a "Prove it bites" step. After the new test passes, the skill makes one small temporary break in the target function, confirms the new test fails for that reason, restores the function, and checks with `git status --porcelain` that the source file is back to its committed state. The step is skipped, and reported as `not run`, when the source file is untracked or already has uncommitted edits. A test that passes against the break is strengthened and tried again. The result is reported as a `Mutation:` line.
- `tend-tests`: a fourth pre-write question — each assertion checks the parts (returned fields, arguments passed) against literal expected values, not a length or a call count alone.
- `tend-tests`: the final report lists each check as `ran`, `not run`, or `⚠ unvalidated`.
- `tend-a11y`, `tend-docs`, `tend-refactor`, `tend-security`: the output ends with a `Siblings: <path:line …> | none` line listing same-shape hits the scan already produced and this run left alone. No extra search is run for it.
- Sweep template (`tend-onboard/assets/tend-sweep.yml`): a scope guard step. Before anything is staged, plain shell fails the job when a `tend-tests` run changed or added a path that is not a test file (`*.test.*`, `*.spec.*`, or under `tests/`, `test/`, `__tests__/`), or a `tend-docs` run changed a path under `src/`. A `tend-tests` run interrupted between its temporary break and the restore can no longer have the broken source file committed into a sweep PR. Existing installs get the guard by re-running `/tend-onboard` or copying the step.
- `tend-refactor`: `component-extraction` findings name, per replaced call site, the existing test that renders it, or mark it `render unverified: <route>`; unverified routes are listed in the finding block.

### Changed

- `tend-a11y`, `tend-perf`, `tend-refactor`, `tend-security`, `tend-tests`: affected test files are run with the test runner directly (e.g. `vitest run <file>`). A package `test` script that chains suites passes extra arguments to its last command only, so `<pm> test <file>` can run every suite.
- `tend-docs`: the closing check also runs once against the committed doc (`git show HEAD:<doc>`). It must show the drift there and not in the working tree; a check that is quiet on both was never aimed at the drift.
- `tend-tests`: "never touch source files" now has one stated exception, the temporary break above, which is restored before the diff is shown.

## [0.7.0] - 2026-08-14

### Changed

- `tend-onboard`, `tend-refactor`, `tend-security`, `tend-tests`: added failure branches for their validator scripts. A validator that runs and rejects still blocks unconditionally; a validator that cannot run (missing `node`, missing script, usage error) now continues with a recorded `⚠ unvalidated` label rather than leaving the outcome undefined. Both cases exit `1`, so the branches key on the error text.
- `tend-onboard`: a config that could not be validated must not be left on disk unmarked for the other `tend-*` skills to trust — it is now either removed or stamped unvalidated.
- `tend-tests`: added an explicit stop for repos with no test runner configured; selecting a runner is a project decision, not a coverage fix.
- `tend-docs`, `tend-tests`: descriptions rewritten as human-facing prose with trigger phrasing removed, matching the house rule for skills that set `disable-model-invocation: true` (their descriptions never reach the router).

## [0.6.0] - 2026-08-06

### Added

- Unattended mode, opt-in via onboarding: `tend-onboard` now offers (Phase 4) to install a GitHub Actions sweep workflow with a user-chosen cadence. The template ships inside the skill at `skills/tend-onboard/assets/tend-sweep.yml`; the workflow — never the skill — commits and opens one labeled PR per fix, gated by an open-PR cap and per-skill duplicate guard.
- README "Unattended use" section documenting the wrapper design and its backpressure.
- `tend-onboard` evals (the one skill that was missing them).

### Fixed

- `tend-refactor`'s scoped-style extraction guidance now describes Svelte's compile-time scoping class semantics instead of Astro slot scoping.

## [0.5.0] - 2026-07-10

### Added

- Initial release: tend-onboard, tend-security, tend-perf, tend-refactor, tend-a11y, tend-tests, and tend-docs skills.

[0.8.0]: https://github.com/robcsaszar/tend/releases/tag/v0.8.0
[0.7.0]: https://github.com/robcsaszar/tend/releases/tag/v0.7.0
[0.6.0]: https://github.com/robcsaszar/tend/releases/tag/v0.6.0
[0.5.0]: https://github.com/robcsaszar/tend/releases/tag/v0.5.0
