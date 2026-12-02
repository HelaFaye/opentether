# Agent Instructions

## Working method
- Read this file, the README, contribution/build instructions, and relevant source before editing. Trace the actual call path and data flow; do not infer behavior from filenames or old notes alone.
- Check the current branch, worktree status, diff, remotes, and submodules before changing anything. Preserve existing user edits and uncommitted work; never reset, clean, force-push, or overwrite it to make a task easier.
- Make small, reviewable changes. Prefer short sequential shell commands whose failures remain visible; do not use `set -e`, `exec`, or `exit` to bundle multi-step work.
- Distinguish implemented behavior from plans, guesses, and unverified device behavior.

## Plans, progress, and handoffs
- For substantial or multi-step work, keep the repository's plan, progress log, and engineering handoff current. Read them before work, update them as decisions or evidence change, and update relevant documents at the end of each work session.
- Record what changed, why, exact verification performed (commands and CI run links when available), results, remaining gaps, and next actionable steps. Do not mark work complete merely because code was written.
- Reuse the existing documentation structure. Create a new plan/progress/handoff document only when the work warrants a durable record; avoid duplicate or stale status documents.

## Verification and claims
- Before claiming success, inspect the diff and run the narrowest relevant tests, then broader build/integration checks affected by the change. Check formatting, generated outputs, and CI results where applicable.
- Add deterministic regression tests for bugs. Prefer fixtures and mocks; do not turn a test into a destructive or live-device operation.
- State exactly what passed, what failed, what was skipped, and what remains unverified. A host test, mock, or emulator result is not proof of physical-device behavior.

## Automation and upstream work
- Put repeatable, deterministic checks in CI when practical, extending existing workflows rather than adding redundant jobs.
- When a change fixes an upstream defect, inspect the current upstream implementation and contribution rules. Keep local changes separable, preserve attribution and license notices, and send a focused upstream fix or backport when useful. Do not blindly merge upstream or overwrite project-specific work.

## Project-specific guidance
This OpenWrt package routes LAN traffic through an Android device's SOCKS5 proxy using ADB forwarding and `hev-socks5-tunnel`, with per-device isolation and watchdog recovery.

- Treat routing, firewall, DNS, TUN, hotplug, ADB, and procd behavior as system-level changes. Trace the full lifecycle and rollback path before editing; a partial failure must not leave the router's default route or firewall in an unsafe state.
- Build the package using the supported OpenWrt SDK/toolchain and test service scripts in an isolated OpenWrt VM/QEMU or disposable network namespace where possible. Do not apply experimental routing/firewall changes to the user's live router as a routine test.
- Add deterministic tests for multiple devices, reconnect/watchdog behavior, stale forwards, process death, route restoration, and configuration removal. Verify the real Android ADB/SOCKS path separately on an authorized device.
- Keep `luci-app-opentether` configuration and service interfaces synchronized; update both repositories' docs when a shared contract changes.
