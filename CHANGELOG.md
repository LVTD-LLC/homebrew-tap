# Changelog

## 2026-12-17

- Align the install guide with the current formula catalog.

## 2026-11-20

- Update nitpick to v0.3.3. The formula test checks that a one-token context budget preserves the patch for a new file.

## 2026-10-09

- Update nitpick to v0.3.2 with verified source checksum, privacy-limited PostHog telemetry build configuration, and an installation caveat documenting opt-out. The embedded token is public and write-only.

## 2026-10-06

- Update nitpick to v0.3.1: with the Claude Code plugin enabled, `watch install claude` no longer adds duplicate hooks, and a leftover copy is removed automatically.

## 2026-10-05

- Update nitpick to v0.3.0: verified global Codex setup, advisory background review by default, and review in folders without Git.

## 2026-10-02

- Update nitpick to v0.2.0: `nitpick watch`, background review driven by the coding agent's hooks (Claude Code, Codex, Cursor, pi, OpenCode, OpenClaw).

## 2026-10-01

- Add djass v0.1.0 (prebuilt CLI archives from djass.dev for macOS and Linux, arm64 and x86_64).

## 2026-09-30

- Add nitpick v0.1.0 (builds from the tagged source tarball).
- Remove the ReviewGate formula and its workflow.
- Remove the BarShelf cask.

## 2026-09-16

- Update ReviewGate to v0.9.5 with failed-review coverage, provider accounting, and response diagnostic fixes.
- Verify ReviewGate formula upgrades and clean installs on macOS in pull requests.
