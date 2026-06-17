# Session: warp-lite-ai-feature-ui-gating

**Date:** 2026-06-17 17:58 · **Session ID:** `de864c49-3fef-4951-80a8-941e66cfca64`

## Goal

Continuation of the **warp-lite** effort (stripped Warp: no AI / login / telemetry
/ cloud). Prior sessions left Phase 1 done (the `lite` cargo feature + runtime
deny-list that pins AI/cloud `FeatureFlag`s off) and the menu-pruning crash fixed.
But a screenshot showed the running lite app still **rendered AI/login UI** — the
deny-list only changes runtime behavior; it doesn't remove UI or compile anything
out.

User decision (via Q&A): **"Start Phase 2 compile-out."** This session introduced
an `ai` cargo feature and used it (plus `not(feature = "lite")`) to strip the
visible AI/login/cloud affordances from lite.

## Key reframing discovered during recon

The originally-scoped "Phase 2" (make `mcp`/`computer_use`/`voice_input` optional)
**cannot shrink the binary on its own**:

- `crates/ai/Cargo.toml` depends **non-optionally** on `computer_use` (line 20) and
  `rmcp` (line 48).
- `app/Cargo.toml` depends **non-optionally** on `ai` (`ai.workspace = true`,
  line 67).
- So `computer_use`/`mcp`/the `ai` crate compile in regardless of what `app` does
  with its own dep declarations. `voice_input` is the only one already optional
  (and already gated).

Truly dropping AI from the binary requires gating the in-app `app/src/ai/` module
(~464 files) **and** its ~324 consumer files (~1040 `crate::ai::` refs) **and**
flipping the crate deps to `optional` — a large multi-PR carve-out (now "Plan B").

Second hard constraint: the **always-rendered** core terminal input
(`app/src/terminal/input.rs`) calls `BlocklistAIHistoryModel::as_ref(ctx)` at ~13
**un-gated** sites. Un-registering AI singletons in lite would panic — same class
as the menu-bar crash fixed previously. So `launch()` singleton registrations were
left in place this session.

Plan file written + approved: `~/.claude/plans/async-greeting-lollipop.md`.

## What landed (2 commits on branch `warp-lite-target`)

### Commit `df6dea86` — `ai` cargo feature + input-bar/login UI gating
- **`app/Cargo.toml`**: new `ai = []` feature; added `"ai"` to the `default` list;
  made AI-anchor features imply it (`agent_mode`, `agent_view`, `cloud_mode`,
  `mcp_server`, `mcp_oauth`, `agent_mode_computer_use` → `["ai"]`) as a safety net
  so `ai` can never be off while an AI consumer feature is on. `lite` left
  untouched (already omits all AI features).
- **`app/src/lib.rs`**: 2nd `compile_error!` guard — `lite` + `ai` mutually
  exclusive (more general than the existing `lite` + `agent_mode` one).
- **`app/src/terminal/universal_developer_input.rs`**: gated the input-bar AI
  buttons in `build_buttons` — `@` context (`#[cfg(feature = "ai")]`), `+` file
  attach (`#[cfg(feature = "ai")]`), and the model selector (`show_model_selector`
  now starts with `cfg!(feature = "ai") &&`, which keeps `model_selector_element`
  "used" in lite so no unused-var warning). Matched the existing
  `#[cfg(feature = "voice_input")]` pattern right there.
- **`app/src/workspace/view.rs`** + **`util.rs`**: gated the Sign-in/Sign-up button
  (`#[cfg(not(feature = "lite"))]` — lite runs permanently logged out) and the
  legacy AI-assistant lightbulb (`#[cfg(feature = "ai")]` — it gates on
  `!AgentMode`, which is pinned *off* in lite, so it would otherwise render). Also
  gated the now-unused render fns, split the `ButtonVariant` import, and added
  `#[cfg_attr(feature = "lite", allow(...))]` on the unused mouse-state fields /
  `is_web_anonymous_user` param.

### Commit `1e60d076` — resource-center + code-review tab-bar buttons
- **Resource center lightbulb** ("Warp Essentials", cloud help): gated on
  `ContextFlag::WarpEssentials` (a ContextFlag, *not* a FeatureFlag, so the
  deny-list never touched it). Compiled out via `#[cfg(not(feature = "lite"))]` on
  the render block, the `render_resource_center_button` fn, the
  `resource_center_icon` mouse-state field, and the `ELLIPSE_SVG_PATH` unread-dot
  const.
- **Code Review toolbar button** (`±`/`Icon::Diff`, top-right): its `is_supported`
  only checked `cfg!(feature = "local_fs")`, so it showed in lite even though every
  code-review feature flag is excluded there (panel inert). Changed to
  `cfg!(all(feature = "local_fs", not(feature = "lite")))` in
  `app/src/workspace/header_toolbar_item.rs`.

## Verification (each step)

- `cargo check -p warp --bin warp-lite --no-default-features --features lite` →
  exit 0, **0 warnings** (after cleaning up each dead-code/unused-import warning).
- `cargo check -p warp --bin warp-oss` (default, `ai` on) → exit 0 — non-lite build
  unchanged.
- `./script/run-lite` → window opens, `/bin/zsh` PTY spawns, **no panic**,
  `telemetry/autoupdate/crash/mcp configs = None`. User visually confirmed the AI
  input-bar buttons, model picker, "Sign up", AI lightbulb, resource-center
  lightbulb, and code-review button are gone.
- Real exit codes captured directly (`cargo … > log 2>&1; echo $?`) per the known
  tee/tail exit-code-masking gotcha; GUI launch truth read from
  `~/Library/Logs/warp-lite.log`, not the shell exit code.

## Decisions / scope notes

- **Tools Panel button** (left side, `Icon::Tool2`, opens the generic left dev
  panel): user said **keep it for now** — it's not AI/cloud-specific.
- **`launch()` AI singleton/init registrations**: deliberately NOT gated this
  session (interleaved with cloud/persistence singletons, cross-subscriptions,
  moved-local unused-var cascades, and zero size benefit while `mod ai` compiles).
  Moved to Plan B.
- **Bottom input bar** still shows the `A` Terminal/AgentMode segmented toggle +
  slash-command pencil. The whole `UniversalDeveloperInputButtonBar` is
  AI-scaffolding (subscribes to `AISettings`, `AIRequestUsageModel`,
  `AIExecutionProfilesModel`), so reworking it is Plan B, not a one-line gate.

## Key facts / gotchas (carry forward)

- The `app` crate has no global `-D warnings` (only selective `#[allow(dead_code)]`
  and no workspace `[lints]`), so unused fields/vars in lite are warnings, not
  errors — lets us gate just render-site `with_child` calls without cascading
  `cfg` through every field + helper method. (We still cleaned the warnings for
  tidiness.)
- Top-bar layout in `app/src/workspace/view.rs`
  `add_configurable_right_side_tab_bar_controls` (~20206): renders
  `config.right_items()` (default `[CodeReview, NotificationsMailbox]`) → that's
  why the `±` top-right is the Code Review button. `default_left()` items
  (TabsPanel/ToolsPanel/AgentManagement) render on the left.
- `HeaderToolbarItemKind` (`app/src/workspace/header_toolbar_item.rs`): AgentManagement
  needs `is_any_ai_enabled` (false in lite → already hidden); NotificationsMailbox
  needs `HOANotifications` flag (off); ToolsPanel `is_supported = true` always.

## Working tree at session end

```
On branch warp-lite-target
?? ai_docs/
```
(Both code commits landed; `ai_docs/` = these session notes, untracked. The
running warp-lite GUI instance was left open for the user.)

## Next steps

- Optional: gate the Tools Panel button if the user later decides it's out of
  scope.
- **Plan B** (the actual binary shrink, multi-PR): add `app/src/ai_stubs/` inert
  shim → cluster-by-cluster make `crate::ai::` consumers compile against real
  module or stub → flip `mod ai;` to `#[cfg(feature = "ai")] mod ai;` +
  `#[cfg(not)] use ai_stubs as ai;` → make `ai`/`computer_use`/`mcp`
  `optional = true` under the `ai` feature (the step that finally drops the crates
  from the binary). Also folds in the input-bar rework. Good Workflow/parallel-agent
  candidate.
- **Plan C** (defer): graphql/cloud-object removal.

---

## Continuation — 2026-06-17 (later): Plan B measured, then AI toolbar gated

Picked up with "Start Plan B." Did the recon experiment that grounds the whole
carve-out, then the user pivoted to a cheaper UI win.

### Plan B empirically measured (then deferred)
Ran the decisive experiment: cfg-gated `mod ai` off (`#[cfg(feature = "ai")] mod
ai;` + `#[cfg(not)] mod ai_stubs; use ai_stubs as ai;`) against an **empty**
`ai_stubs`, then `cargo check -p warp --bin warp-lite --no-default-features
--features lite`.

- Result: **893 errors**. The residual always-compiled `crate::ai::` surface that
  survives lite's *existing* flag-gating is ~40 types/models: `blocklist` (84,
  incl. `BlocklistAIHistoryModel`, `agent_view::AgentViewController`),
  `agent::conversation` (`AIConversationId`/`ServerConversationToken`/
  `ConversationStatus`, 46+), `AIRequestUsageModel` (34), `llms`
  (`LLMPreferences`/`LLMModelHost`), `ambient_agents` (`AmbientAgentTaskId`),
  `persisted_workspace` (`PersistedWorkspace`/`LspTask`),
  `agent_conversations_model`, `active_agent_views_model`, `mcp`,
  `execution_profiles`, `cloud_environments`, `harness_availability`, `skills`,
  `facts`, `document`, `cloud_agent_settings`, etc.
- Full picture: **1102** `crate::ai::` refs across **321** consumer files (top:
  `terminal/view.rs` 45, `workspace/view.rs` 40, `terminal/input.rs` 32).
- Conclusion: the stub shim must replicate a LARGE inert API surface (types in
  struct fields / fn sigs + singleton models with called methods), iteratively
  (each stub layer surfaces 2nd-order method/field errors). Confirmed as a real
  multi-PR effort / good Workflow candidate. **Scaffolding fully reverted**
  (working tree clean) before doing the toolbar work.

User decision (via Q&A): defer the binary shrink; instead "just disable the input
toolbar — hide it from view and ensure no keystrokes go to it."

### What landed — commit `964e0ca5` (AI input toolbar gated out of lite)
The `UniversalDeveloperInputButtonBar` (bottom AI bar: model picker, @-context,
slash menu, `A` Terminal/Agent toggle) has exactly **one element mount**:
`column.add_child(ChildView::new(&self.universal_developer_input_button_bar)
.finish())` in **`app/src/terminal/input/universal.rs:91`**
(`render_universal_developer_input`). Gated that single statement with
`#[cfg(feature = "ai")]`.

- In lite the bar is never added to the element tree → not rendered, not in the
  focus/dispatch tree → no keystrokes or dispatched actions reach it. Satisfies
  the literal ask.
- The field stays **constructed** (`input.rs:2288`); its ~8 `.update()` call
  sites + the `view.rs` getter usages still compile → **no cascade, no
  unused-field/import warning** (`ChildView` still used for `agent_status_view`).
- **UI/runtime change only — does NOT shrink the binary** (`mod ai` still
  compiles). Removes only a handful of the 893 consumer refs.

Mount-site recon notes (carry forward): the bar's field has 15 usages in
`input.rs` but they're all state `.update()` calls (set_at_button_disabled,
set_is_in_active_terminal, set_voice_is_listening, segmented-control disabled,
udi_hovered, is_profile_model_selector_open) — NOT renders. `input.rs`'s own
render methods (`render_input_box`, etc.) never mount it; `terminal/view.rs` only
uses the getter for `.update()`. The ONLY `ChildView` mount of the bar in the
whole app is `universal.rs:91`.

### Verification
- `cargo check` **lite** (`--no-default-features --features lite`): exit 0,
  **0 errors / 0 warnings**.
- `cargo check` **oss** (default, `ai` on): exit 0 — non-lite build unchanged.
- `./script/run-lite` → GUI window opened & active (`active window changed:
  Some(WindowId(0))`, `application did become active`), terminal editor handling
  input (`EditorAction::ClearMarkedText`, `InputBuffer hook`), **no panic**.
  Runtime truth read from `~/Library/Logs/warp-lite.log` (screencapture still
  blocked → user does the visual confirm).

### Working tree at continuation end
```
On branch warp-lite-target
?? ai_docs/
```
Toolbar commit `964e0ca5` landed on top of `df6dea86`/`1e60d076`. `ai_docs/`
(these notes) still untracked. warp-lite GUI left running for the user.

### Next steps (unchanged)
- **Plan B** remains the only path to a smaller binary (the 893-error stub
  carve-out, deferred). Good Workflow/parallel-agent candidate.
- Optional: gate the Tools Panel button. **Plan C** (defer): graphql/cloud.
