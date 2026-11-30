# Agent Learning Log

> Repo-owned learning memory for the AI pipeline. Format and rules: `.claude/skills/agent-learning-loop/SKILL.md`.
> Only reusable, generic lessons belong here — one-off ticket details stay in the workpad / handoff doc.
> Do not store secrets, credentials, or customer data.

<!-- Add entries below, newest first. Example:

### LEARN-20260926-001 — {short reusable title}

- **Date**: 2026-09-26
- **Category**: Clarification / Blocker / Figma / API / UI State / Testing / Review Miss / QA Escape / Production Incident / Workflow
- **Severity**: Learning / P2 / P1 / P0 / N/A
- **Source**: Spec review / RD comment / Jira / PR review / QA / Production / Agent blocker
- **Affected area**: ...
- **Original agent question or miss**: ...
- **Human answer / observed truth**: ...
- **Generalizable lesson**: ...
- **Detection rule**: ...
- **Validation rule**: ...
- **Where to apply**: requirement-analyzer / architecture-advisor / testing-expert / code-reviewer / feature workflow / bug workflow / skill
- **Status**: Active

-->

### LEARN-20260926-003 — Large pushes over HTTPS fail with HTTP 400

- **Date**: 2026-09-26
- **Category**: Blocker
- **Severity**: Learning
- **Source**: Agent blocker (SID-1 handoff push)
- **Affected area**: Handoff / git push
- **Original agent question or miss**: `git push` failed with `RPC failed; HTTP 400 … unexpected disconnect` when the branch carried ~2.3 MB of screenshots + a PDF.
- **Human answer / observed truth**: git's default `http.postBuffer` (1 MB) switches to chunked transfer, which GitHub rejects with git 2.38. The repo now sets `http.postBuffer = 524288000`.
- **Generalizable lesson**: Keep committed evidence small (screenshots are downscaled by `ios-build screenshot`; Jira attachments are not committed). If a push still fails with HTTP 400, retry once with `git -c http.postBuffer=524288000 push …`.
- **Detection rule**: `git push` output contains `HTTP 400` / `unexpected disconnect`.
- **Validation rule**: Push succeeds; `git ls-remote --heads origin <branch>` shows the new sha.
- **Where to apply**: feature workflow / bug workflow
- **Status**: Active

### LEARN-20260926-002 — Reach non-default UI states for screenshots with launch arguments

- **Date**: 2026-09-26
- **Category**: Testing
- **Severity**: Learning
- **Source**: Agent blocker (SID-1 validation)
- **Affected area**: Validation Gate / simulator screenshots
- **Original agent question or miss**: Tried `SIMCTL_CHILD_UI_SCENARIO=content ios-build screenshot …`; env-var prefixes are rejected in unattended sessions.
- **Human answer / observed truth**: `ios-build run|screenshot` forward everything after `--` to the app as launch arguments.
- **Generalizable lesson**: Add a `#if DEBUG` hook that reads a launch argument through `UserDefaults.standard` (argument domain), e.g. `-UI_SCENARIO content`, then `ios-build screenshot <path> -- -UI_SCENARIO content`.
- **Detection rule**: A UI Acceptance Scenario needs seeded data or a specific screen that a cold launch does not show.
- **Validation rule**: Screenshot shows the intended state; the hook is compiled out of Release (`#if DEBUG`).
- **Where to apply**: feature workflow (Validation Gate) / testing-expert
- **Status**: Active

### LEARN-20260926-001 — Sync XCTest methods crash when releasing MainActor objects

- **Date**: 2026-09-26
- **Category**: Testing
- **Severity**: Learning
- **Source**: Agent blocker (SID-1 unit tests)
- **Affected area**: Unit tests for ViewModels / stores
- **Original agent question or miss**: 4 tests aborted with SIGABRT (`malloc` / `swift_task_deinitOnExecutor`) and `ios-build test` only showed `TEST FAILED`.
- **Human answer / observed truth**: The project uses `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` (Xcode 26 default). On the iOS 26.3 simulator, *synchronous* XCTest methods that create and release MainActor-isolated objects crash during deinit.
- **Generalizable lesson**: Write tests that create ViewModels / MainActor objects as `async` test methods (`func testX() async`), and mark the test class `@MainActor`.
- **Detection rule**: `ios-build test` reports a crash / SIGABRT in a test that has no failing assertion.
- **Validation rule**: `ios-build test` shows `TESTS PASSED` with the expected count.
- **Where to apply**: testing-expert / feature workflow / bug workflow
- **Status**: Active
