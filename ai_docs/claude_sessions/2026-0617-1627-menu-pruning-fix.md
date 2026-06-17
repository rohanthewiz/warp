# Session: menu-pruning-fix

**Date:** 2026-06-17 16:27 · **Session ID:** `d1b7a5e2-c523-4d78-aebf-410c0407a81a`

## Goal

Continuation of the **warp-lite** work (stripped-down Warp: no AI / login /
telemetry / cloud). Prior session (`2026-0612-2020-lite-feature-compilation-check`)
left Phase 1 implemented but its full app build **blocked** because this Mac had
no Xcode → `crates/warpui/build.rs` panicked compiling Metal shaders.

This session: Xcode is now installed → unblock the build, prove `./script/run-lite`
actually launches, fix whatever breaks.

## What happened

### 1. Unblocked the Metal build (Xcode 26 gotcha)
- `xcode-select -p` → `/Applications/Xcode.app/...` ✅ and `xcrun --find metal`
  resolved — but the first `cargo check` **still** failed:
  ```
  cannot execute tool 'metal' due to missing Metal Toolchain;
  use: xcodebuild -downloadComponent MetalToolchain
  ```
- Xcode 26 no longer bundles the Metal compiler. Fixed with a one-time
  `xcodebuild -downloadComponent MetalToolchain` (~688 MB download).

### 2. Verified the Phase-1 type-check (was blocked all of last session)
- `cargo check -p warp --bin warp-lite --no-default-features --features lite`
  → **exit 0**, `Finished dev profile in 1m52s`. ✅
- Real exit code captured directly (`cargo … > log 2>&1; echo $?`) to avoid the
  known tee/tail exit-code-masking gotcha.
- Log confirms `ai`/`mcp`/cloud crates still compile — expected: Phase 1 only
  pins runtime flags via the deny-list; compiling them out is Phase 2/3.

### 3. `./script/run-lite` — found and fixed a real startup crash
- First launch exited "0" but **no window**; the masked failure was a caught
  panic in `~/Library/Logs/warp-lite.log`:
  ```
  thread 'main' panicked at 'action should have a name:
  ToggleConversationListView': app/src/app_menus.rs:104
  ```
- **Root cause:** the macOS menu bar (`app/src/app_menus.rs`) builds custom
  actions whose display names come from feature-gated key bindings
  (`workspace/mod.rs` — `.with_enabled(|| FeatureFlag::X.is_enabled())`). The
  whole **AI** menu (`make_new_ai_menu`) and most of the **Drive** menu
  (`make_new_drive_menu`) are added unconditionally in `menu_bar()`, plus stray
  items (View's `ToggleConversationListView`, Blocks' `ViewSharedBlocks`). When
  the flag is off, `description_for_custom_action` returns `None` →
  `default_name`'s `debug_assert!` panics. In lite those flags are pinned off,
  so it crashes every launch. (Latent crash for *any* debug build where those
  flags are off — not lite-specific.)
- Considered per-item gating (rejected: dozens of AI/cloud menu actions,
  flag-default-dependent) and converting the 3 item-builder helpers to
  `Option<MenuItem>` (rejected: 91 call sites). Chose a **robust, zero-churn**
  fix instead.

### 4. The fix (committed `b8b808c8`)
`app/src/app_menus.rs`:
- `default_name` returns an **empty sentinel name** instead of asserting when a
  description is missing under `cfg(feature = "lite")`; the dev-time
  `debug_assert!` is kept for non-lite builds (`#[cfg(not(feature = "lite"))]`).
- New `prune_menu_items(Vec<MenuItem>) -> Vec<MenuItem>`: drops nameless leaf
  Custom items (disabled actions), recurses into submenus, and collapses
  dangling separators (leading / trailing / consecutive). Submenu *parents* are
  kept even when momentarily empty (e.g. "Open Recent" populates lazily via its
  updater).
- `menu_bar()` now prunes each menu and **drops any menu that empties out** →
  the AI and Drive menus disappear in lite; no `<NO DESCRIPTION>` placeholders.

### 5. Verified it runs
Boot log (`~/Library/Logs/warp-lite.log`):
```
[warp] Starting warp with channel state ChannelState {
    channel: Oss, app_id: ... application_name: "WarpLite",
    telemetry_config: None, autoupdate_config: None,
    crash_reporting_config: None, mcp_static_config: None }
[warpui::platform::mac::window] Opening window with id 0
[warpui::platform::mac::window] Using discrete GPU for rendering new window.
[warp::terminal::local_tty::unix] Starting shell /bin/zsh
[...] Successfully spawned child zsh process with pid 2992
```
- Process alive (GUI pid + render-helper pid), GPU window open, live zsh PTY,
  logged out, **0 errors**, no panic.
- **Screenshot blocked:** `screencapture` → "could not create image from
  display" (terminal lacks macOS Screen Recording permission). Visual check must
  be done by the user looking at the window; Quartz window enumeration was also
  unreliable from the sandboxed shell.

## Key facts / gotchas (carry forward)

- **Xcode 26**: Metal compiler is a separate component —
  `xcodebuild -downloadComponent MetalToolchain` (one-time). Already done.
- Piping cargo through `tail`/`tee` masks the real exit code — capture `$?`
  directly.
- GUI launch of `warp-lite` returns exit 0 from the launcher but the app may
  detach/relaunch; check `~/Library/Logs/warp-lite.log` for the truth, not the
  shell exit code.
- `Menu`/`MenuItem` live in `crates/warpui_core/src/platform/menu.rs`;
  `CustomMenuItem.properties.name` and `.submenu` are `pub` (the prune pass
  relies on this).
- `LITE_DISABLED_FLAGS` (`crates/warp_features/src/lib.rs:985`) does **not**
  include `AgentViewConversationListView`/`GlobalSearch`; they're simply off by
  default and nothing flips them on in lite (no login, `RuntimeFeatureFlags`
  disabled).

## Changes / commits this session

| Item | Detail |
|---|---|
| commit `b8b808c8` | "Prune disabled-action menu items instead of panicking" — `app/src/app_menus.rs`, +63/-3 |
| Memory `warp-lite-stripped-build` | Updated: lite now type-checks AND runs; menu fix recorded |
| Memory `macbook-lacks-xcode-metal` | Updated: RESOLVED — Xcode 26.5 + Metal Toolchain installed; Xcode-26 gotcha recorded |

## Working tree at session end

```
On branch warp-lite-target
?? ai_docs/
```
(menu fix committed; `ai_docs/` = these session notes, untracked)

The running warp-lite instance (GUI pid 2676) was left open for the user.

## Next steps

- **Phase 2** (not started): make `mcp`/`computer_use`/`voice_input` optional
  deps tied to an `ai` feature; cfg-gate the AI singleton registrations in
  `app/src/lib.rs` (~lines 1723–2160: BlocklistAIHistoryModel,
  AgentConversationsModel, ActiveAgentViewsModel, CodebaseIndexManager, MCP
  manager) so the AI crates stop compiling into lite.
- **Phase 3**: cfg-gate `mod ai;` + ~324 consumer files via an `ai_stubs` shim.
- **Phase 4** (defer): graphql/cloud-object removal.
- Optional: visually confirm the AI/Drive menus are gone (needs the user, since
  screen capture is permission-blocked).
