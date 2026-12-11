# Dialectic agent instructions

This repository owns the Fallout: New Vegas / Tale of Two Wastelands (TTW)
32-bit xNVSE client. Its independent backend is
[DialecticServer](https://github.com/Dwemer-Dynamics/DialecticServer).

Read the [bundled entry point](Mod/Data/docs/Dialectic/AGENTS.md),
[runtime guide](Mod/Data/docs/Dialectic/agent-guide.md), and
[build guide](Mod/Data/docs/Dialectic/building.md). These are the canonical
guides shipped with the mod; edit them in place instead of duplicating them.

- Confirm remote, branch, working-tree changes and overlapping PRs. Preserve
  unrelated work; use an isolated feature branch when the checkout is active.
- Follow [CONTRIBUTING.md](CONTRIBUTING.md); normal draft PRs target `unstable`.
  A PR does not authorize deployment, promotion or release.
- Keep native builds Win32/x86, the default/custom INI split, and the single
  load-time script-runner owner. Review both sides of protocol changes.
- Use existing focused checks. Report build, package, deployment and in-game
  evidence separately. Keep generated binaries and local data out of PRs.

## Releases

- Every push or merge to `dev` publishes a beta GitHub pre-release. Every push or merge to `dialectic` publishes a normal release. That push or merge authorizes its release.
- Assets are drop-in mod-manager ZIPs, each with one top folder and a `.sha256`: `DIALECTIC_X.Y.Z_BETA.zip` and `DIALECTIC_INI_CUSTOM_X.Y.Z_BETA.zip` for betas, `DIALECTIC.zip` and `DIALECTIC_INI_CUSTOM.zip` for releases.
- Release notes list only player-facing changes. Dwemer maintainers follow the `dwemer-plugin-release` skill.

## Testing budget and shared test resources

These rules keep one change from blocking every other change on the same machine.

- **Targeted checks while working.** Lint the changed files and run only the tests for the
  code you touched, plus the quick smoke checks. Do not run the full test suite for each
  change on a development machine; the full suite runs in CI on the pull request.
- **Time budget.** No test or build command runs longer than 10 minutes. Wrap long runs in
  `timeout` (for example `timeout 10m <command>`), run them in the background, and stop and
  report if they run over. Never wait on an overrun because someone said to let it finish.
- **No full base-versus-branch comparisons.** If a test fails, rerun only the failing tests
  on the base branch to see whether the failure is new.
- **Own test database.** Use a test database only your run uses, created for the run and
  dropped afterwards. Never test against the live database or the live PostgreSQL port.
- **Shared locks have a lease.** When a shared test lock cannot be avoided, take it only for
  the command that needs it, cap that command with `timeout` (at most 15 minutes), and never
  hold it while idle, reviewing or waiting for something else.
- **Clean up before handing off.** Stop every server, worker or watcher you started, drop
  your test databases, release locks, and say so in the report.
- **Keep the suite small.** Add a test only for a real regression or high-risk behaviour that
  cannot be checked another way. Prefer removing duplicate or implementation-detail tests to
  adding more. Mark slow tests and leave them out of the default run.
