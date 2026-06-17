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
