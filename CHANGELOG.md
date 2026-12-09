# Changelog

All notable changes are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project uses [Semantic Versioning](https://semver.org/) once it has a release.

## [Unreleased]

### Security

- Pin `undici` to 8.14.0 (above the 8.12.2 advisory floor) and `fast-xml-parser` to 5.12.1
  (GHSA-474x-hrwr-fgx4, GHSA-7cfw-w2rf-f3jc). The sprintf-js ignore is unchanged.

### Added

- S1: the template runs on `holon sidecar` (eve 0.67.2). Two-mode provider, root agent without shell, files,
  egress or self-copies, `bun run doctor`, the D13 grant-validity check, live `substrate` and `no-shell` evals.
- Verification gates: `bun run verify` (types, Biome, tests with a coverage floor, grep gate, audit, eve build,
  mutation gate, slop gate), repository git hooks, a Claude Code Stop hook, and CI that runs all of it.
- `gate-guard`: a required check run from `main`'s copy that fails any PR touching the gates, deleting or moving a
  test out of its suite, changing a non-dependency `package.json` key, or listing fewer files than it changes.
- Agent PreToolUse hook (a speed bump, not a boundary): refuses the common and quote-split spellings of the admin
  bypass, ruleset writes, pushes to `main`, force pushes, hook bypasses and raw token use; fails closed.
- CI `ruleset` job (inside `gate`) and `bun run doctor`: `main` must require `gate` and `gate-guard`, bound to the
  GitHub Actions app.
