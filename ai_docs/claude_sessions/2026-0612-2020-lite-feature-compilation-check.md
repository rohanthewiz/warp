# Session: lite-feature-compilation-check

**Date:** 2026-06-12 20:20 · **Session ID:** `7a99cfae-494c-4f7f-a282-ad4526fd42e3`

## Goal

Create a stripped-down version of Warp ("warp-lite"): the core terminal —
blocks, graphical line editor, spec/history autocomplete, tabs/panes — with
**no AI features**, and additionally no login/auth, no telemetry/crash
reporting, and no cloud features (Drive, sync, sharing). Non-AI extras
(themes, command palette, workflows, keybindings) are kept.

Decisions made by user via Q&A:
- **Approach:** compile-time strip (cargo features + cfg gates), not runtime-only.
- **Scope:** strip AI + login + telemetry + cloud; keep non-AI extras.
- **Deliverable:** new binary target in this repo (not a fork).

## Key architecture findings (from exploration)

- Core terminal is self-contained: `crates/warp_terminal` (PTY/ANSI/grid),
  `crates/editor` (line editor), `crates/warp_completer` (spec-based, no LLM),
  `app/src/terminal/` (blocks), `app/src/pane_group/` + `app/src/workspace/`
  (tabs/panes), `crates/warpui`/`warpui_core` (GPU UI).
- AI lives in `crates/ai` (83 files), `crates/mcp`, `crates/computer_use`,
  `crates/voice_input`, and `app/src/ai/` (~464 files) — but is compiled
  **unconditionally** today. Cargo features like `agent_mode` are empty markers
  that only flip runtime `FeatureFlag` defaults via `app/src/features.rs`.
  ~1,040 `use crate::ai` references in 324 files outside the module.
- `FeatureFlag::is_enabled()` (`crates/warp_features/src/lib.rs`) resolves:
  test overrides → user preferences → global flag state → false.
- Login-less boot already exists: `SkipFirebaseAnonymousUser` flag with
  onboarding flags off boots straight to workspace (`app/src/root_view.rs` ~1692).
- The `warp-oss` bin target ships with telemetry/crash/autoupdate configs = None.
- Cargo unions features across all bins in one invocation → per-bin stripping
  must come from a documented `--no-default-features` build command.
- `skip_login` is the wrong tool (installs a fake test user); lite runs
  genuinely logged out instead.

## Changes made (Phase 0 + Phase 1)

| File | Change |
|---|---|
| `crates/warp_features/Cargo.toml` | new `lite = []` feature |
| `crates/warp_features/src/lib.rs` | `LITE_DISABLED_FLAGS` deny-list (~36 flags: AgentMode, AgentView, CloudMode*, MCP, codebase indexing, AI analytics, session sharing, ForceLogin, RuntimeFeatureFlags, Autoupdate, Changelog, Welcome/GetStartedTab) checked **first** in `is_enabled()` under `cfg(feature = "lite")` — user prefs and server experiments cannot re-enable |
| `crates/warp_core/Cargo.toml` | `lite = ["warp_features/lite"]` forwarding feature |
| `app/Cargo.toml` | `[[bin]] warp-lite` (`src/bin/lite.rs`, `required-features = ["lite"]`); curated `lite` feature set (~35 non-AI features: classic completions, settings_file, shell_selector, ligatures, rect_selection, kitty protocol/images, tabs/panes extras, workflows, command palette file search, file_tree/vim_code_editor/markdown viewing, `skip_firebase_anonymous_user`) |
| `app/src/bin/lite.rs` (new) | modeled on `oss.rs`: `Channel::Oss`, AppId `dev.warp.WarpLite`, telemetry/crash/autoupdate/mcp configs `None`, own embedded plist, no URL scheme |
| `app/src/lib.rs` | `compile_error!` if `lite` + `agent_mode` both enabled (feature-union poisoning guard) |
| `script/run-lite` (new, +x) | canonical command: `cargo run -p warp --bin warp-lite --no-default-features --features lite` |

Runtime UI gating confirmed to follow pinned flags: AI settings page hides via
`should_render() → AgentMode.is_enabled()` (`settings_view/ai_page.rs:3898`);
agent input mode / Ask-AI context menus gate on the same flag
(`terminal/view.rs:14234` and ~16 files total).

## Verification status

Passed:
- `cargo check -p warp_features --features lite` ✅ (deny-list variant names valid)
- `cargo check -p warp_core --features lite` ✅
- `cargo tree -f '{f}' -p warp --no-default-features --features lite` → resolved
  feature set is exactly the curated list, **0** AI/cloud features ✅
- Optional deps (`voice_input`, `sentry`, `minidumper`, `rquickjs`) excluded
  from lite dependency graph ✅

**Blocked — full app build/type-check:** this Mac has no Xcode
(`xcode-select -p` → CommandLineTools), so `crates/warpui/build.rs` panics
compiling Metal shaders (`xcrun: unable to find utility "metal"`). This also
breaks the **stock `warp-oss`** build — machine issue, not a code issue.
App-level code with `--features lite` has NOT been fully type-checked yet.

> Gotcha discovered: piping cargo through `tail` masks the exit code — early
> "exit 0" results were false positives; always read full output.

**To unblock:** install Xcode from the App Store, then
`sudo xcode-select -s /Applications/Xcode.app/Contents/Developer`, then
`./script/run-lite`. Minor compile fixes may surface since the lite feature
combination is new.

## Remaining phases (not yet done)

- **Phase 2** (1–2 wks): make `mcp`, `computer_use`, `voice_input` optional
  deps tied to an `ai` feature; cfg-gate AI singleton registrations in
  `app/src/lib.rs` (~lines 1723–2160: BlocklistAIHistoryModel,
  AgentConversationsModel, ActiveAgentViewsModel, CodebaseIndexManager, MCP
  manager).
- **Phase 3** (3–6 wks): cfg-gate `mod ai;` + ~324 consumer files; prefer an
  `ai_stubs` shim module (`#[cfg(not(feature = "ai"))] use ai_stubs as ai;`)
  over thousands of scattered cfgs. Incremental by subsystem, both feature
  polarities kept green.
- **Phase 4** (defer indefinitely): `graphql`/cloud-object removal — high
  entanglement (warp_server_client, warp_server_auth, cloud_object_*,
  managed_secrets all depend on it); dead code is cheap, removal expensive.

## Working tree at session end

```
 M app/Cargo.toml
 M app/src/lib.rs
 M crates/warp_core/Cargo.toml
 M crates/warp_features/Cargo.toml
 M crates/warp_features/src/lib.rs
?? app/src/bin/lite.rs
?? script/run-lite
```

Uncommitted. Plan file: `~/.claude/plans/i-would-like-to-snoopy-marble.md`.
Memory saved: `warp-lite-stripped-build`, `macbook-lacks-xcode-metal`.
