# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.9.7] - 2026-11-24

### Fixed
- **Alt+Shift+R rename was dead on the DSH 0.2.2 desktop shell.** The flow asked
  for the new title with `window.prompt()`, which Electron's renderer does not
  implement ("prompt() is and will not be supported"). The throw was caught and
  treated as a cancel, so the hotkey silently did nothing while every other
  binding (all in-page DOM) kept working. Rename now opens an in-page dialog —
  same confirm-card styling, current title pre-filled and selected, Enter
  confirms, Esc or clicking outside cancels — and all hotkeys stay suspended
  while the dialog is open. The `sessions.binding(id).session.rename` API call
  itself is unchanged (verified present in 0.2.2-rc.5).

## [1.9.6] - 2026-11-11

### Added
- Show temporary `1`–`9` badges beside the first nine displayed sessions while the exact configured positional-switch modifiers are held; hide them on release or window blur.

### Changed
- **Compatibility gate widened to the 0.2.1/0.2.2 runtimes.** The DeepSeek Harness
  Desktop update (44.7.0) bundles the `@deepseek-ai/dsh@0.2.2-rc.1` runtime, and the
  0.2.0+ launcher silently skips any bundle whose `@deepseek-ai/dsh-*` peers do not
  accept the running version — so this plugin stopped loading on updated desktops.
  `peerDependencies` now accept `^0.2.1-rc.2 || ^0.2.2-rc.1` alongside
  `^0.1.1-rc.2 || ^0.2.0-rc.2`, and `dshVersions` declares both runtimes. The
  compat widening is what makes the bundle mount again; key-by-key behavioral
  re-verification against the 0.2.2 UI is still pending — the plugin's selectors
  target the long-stable sidebar/composer surfaces, but report any binding that
  misbehaves on the new runtime.

## [1.9.5] - 2026-09-30

Third port: DSH 0.2.0 — verified end-to-end on `@deepseek-ai/dsh@0.2.0-rc.2`,
the runtime bundled with DeepSeek Harness Desktop 0.2.0-rc.2. Three things the
plugin had keyed on moved, and 0.2.0 adds a launch-time compatibility gate.

### Added
- **0.2.0 compatibility.**
  - `peerDependencies` for `@deepseek-ai/dsh-client-ui-layout` and
    `@deepseek-ai/dsh-client-ui-sidebar` now accept `^0.2.0-rc.2` as well as
    `^0.1.1-rc.2`. Without this the launcher disables the bundle at startup
    ("Plugin dsh-session-hotkeys@1.9.4 is incompatible with dsh 0.2.0-rc.2") and
    the profile would need a `compatibility.json` version exemption to load it.
  - **Current session** is now resolved by `currentSessionId()`: the 0.1.x store
    field first, then 0.2.0's main-view retention (`byId[id].retainedBy.mainView`,
    the store no longer carries `current`), then the `aria-selected` sidebar row.
  - **Activation** goes through `openSessionId()`: `uiWorkspace.openSession(id)`
    on 0.2.0 — the same call the sidebar's own row click makes — and
    `sessions.open(id)` on 0.1.x. Positional switching, previous/next, pin jump
    and the panel's position, pin and archived rows all route through it, and
    report the "sessions service unavailable" warning instead of a success toast
    when neither path exists.
  - **Row-to-session mapping** prefers each row's own `data-row-key="session:<id>"`
    over the title heuristic. The heuristic skips blank sessions, which 0.2.0
    renders as "Untitled" rows carrying no store title, so `Alt+3` answered
    "Position 3 has no session" whenever a blank session sat at that position.
    Titles remain the fallback on 0.1.x, where rows carry no key.

### Verified
- Playwright against a throwaway 0.2.0-rc.2 instance (a clone of the live
  `desktop` profile, **no version exemption in `compatibility.json`**): 14/14
  checks, zero console errors — plugin activation in the sidebar, `Alt+2` and
  `Alt+3` positional switching (including a blank "Untitled" row), `Alt+↓` /
  `Alt+↑`, pin + `Ctrl+Alt+1` jump + unpin, `Alt+P`, `Alt+B`, `Alt+Shift+F`,
  `Alt+M`, `Esc` → transcript, and `Alt+N` from a non-blank session.
- Independently re-verified on 2026-10-01 against **both** runtimes from the same
  source: `@deepseek-ai/dsh@0.1.5-rc.3` booted as `dsh web`, and the 0.2.0-rc.2
  runtime bundled with the desktop app (each in a throwaway profile, `link:`ed
  source, no version exemption). Per surface: the launcher's compatibility gate
  skipped no bundle, the sidebar footer action and the overlay registered (both
  are list slots whose `id` the plugin supplies), `Alt+P` opened and closed the
  panel, `Alt+1/2/3` matched the sidebar display order, `Alt+↓`/`Alt+↑` moved one
  row, `Alt+B` toggled the sidebar (280px ↔ 56px rail), and pin + `Ctrl+Alt+1`
  returned to the pinned session — no console errors and no failed requests on
  either runtime. In the live desktop app both occupants
  (`session-hotkeys-button`, `session-hotkeys-overlay`) are active in the running
  client.
- `npm run verify` (package structure, self-contained client bundle, exports,
  patch row) passes.

## [1.9.4] - 2026-09-21

Interop fixes for dsh-split-screen, whose panes rename the composer card
marker (`data-composer-card` → `data-dsv-composer-card`).

### Fixed

- **Esc yields to a pane's `/` or `@` suggestion popup again.**
  `COMPOSER_POPUP_SELECTOR` was `[data-composer-card] [role="listbox"]` and the
  scope came from `input.closest("[data-composer-card]")` — both null inside a
  pane, so the scope silently degraded to `document`, where only the COVERED
  stock card's (always closed) popup is found. `composerPopupOpen()` therefore
  always returned false, `tryComposerBlur` fired its capture-phase
  `preventDefault()+stopPropagation()`, and Lexical's `KEY_ESCAPE_COMMAND`
  never ran: Esc jumped focus to the transcript instead of dismissing the menu
  it was pointed at. Both sites now accept either marker.
- **`Alt+Enter` cannot focus a hidden composer.** `findComposerInput` returned
  the first DOM match per selector, and the split-view workspace keeps the
  covered stock page mounted — so with no pane visible the document fallback
  focused the stock page's invisible composer and reported success while the
  caret went nowhere the user could see. Candidates now have to be actually
  rendered (`getClientRects().length > 0`), the same guard the model trigger
  already used; when nothing is visible the action says so instead.

## [1.9.3] - 2026-09-18

### Fixed
- **Model menu arrows died mid-list (the "stuck at DeepSeek-V4-Flash-Vision-Exp" bug).** DSH's model list keeps deduplicated duplicate rows **hidden** in the DOM (a "recent models" section per provider ahead of the full list), and its roving-focus handler steps through the raw entry array: `focus()` on a hidden entry silently falls to `<body>` and every arrow goes dead — wherever your list's visible/hidden partition puts the trap (for this profile, right after `DeepSeek-V4-Flash-Vision-Exp`). The keyboard bridge now **owns ↑↓ for the whole open menu**, cycling between *rendered* entries only (hidden rows skipped, both ends wrap), instead of deferring to DSH's handler while focus sat inside the menu. Enter still confirms the focused entry (DSH activates DOM focus — verified), Esc is unchanged.
  - `findModelTrigger()` now prefers the trigger whose menu is actually open when several composers coexist (split view keeps one per pane plus the covered original); the pane-scoped candidate used to win even with a foreign menu open, silently disarming the bridge.
  - The menu-open autofocus and the bridge's first/last targets use the same rendered-entries filter, so a hidden first entry can no longer swallow focus.

### Verified
- Playwright against a spare DSH instance sharing the live profile: opened the pane composer's model menu, walked ↓ through all six rendered rows (wrap at both ends), ↑ back, Enter-picked a model (trigger title updated, menu closed), Esc round trip; the pre-fix repro (stall on the first ↓ into a hidden duplicate) no longer reproduces. Zero console errors.


## [1.9.2] - 2026-09-15

### Fixed
- **DSH 0.1.5 compatibility — the plugin's second port (verified end-to-end on `@deepseek-ai/dsh@0.1.5-rc.2`).** 0.1.5 provisions its client services asynchronously and moved two pieces of the DOM it is keyed to, which together left most bindings silently dead (`Alt+1` answered "Sessions service unavailable"). Five fixes:
  - `exports.inject` now declares `sessions`, `workspaces` and `locale` besides `slots`, so cordis defers `apply()` until every service captured at apply time is live. Previously those captures raced their async providers and landed on `undefined`, silently disabling session switching, pinning, navigation, rename, archive, new session and the localized labels.
  - **New session** (`Alt+N`): 0.1.5 moved `startSession()` from the `workspaces` service to the new `uiWorkspace` service — the same call the app's own New Session flow makes. The hotkey resolves `uiWorkspace` lazily and falls back to `workspaces.startSession()` on cores that still have it.
  - **Composer**: 0.1.5 replaced the composer textarea with a Lexical contenteditable div (`data-composer-input` / `data-phase` / `data-lexical-editor`). The composer selectors, the draft-emptiness check (now `innerText`-based — the placeholder is an attribute, never content) and the caret-to-end move (Selection/Range collapse) all learned the new shape. This repairs focus-back (`Alt+Enter`), the Esc hand-off from the input, and alternate send (`Alt+Shift+Enter`).
  - **Collapsed sidebar**: 0.1.5 dropped the `data-sidebar-collapsed` attribute; the collapsed rail is now detected through the hash-tolerant `_root` + `_collapsed` class pair (both markers accepted), restoring the auto-expand step in search focus and navigation mode.
  - **Tucked-away split view**: with the split-view workspace hidden (`Alt+W`), its panes stay mounted, so scope lookups kept targeting a hidden pane's composer/transcript — focus silently fell to `<body>` while the plugin still toasted success. Element scopes, the transcript scroller and the split-view bridge delegation now require a *visible* pane, so the standard chat UI is targeted while the workspace is tucked away.
- Archived-page note no longer pins the missing unarchive API to one version ("DSH 0.1.x").

### Verified
- The full binding suite was driven with Playwright against a spare 0.1.5-rc.2 instance, in both UI states (split view open, then tucked away): positional switching `Alt+1-9`, prev/next, pin tri-state + pin jump, nav mode + ring + Esc exit, search focus, sidebar collapse/restore, model-selector focus + toggle-back, focus-back to the input, Esc hand-off round trip, archive confirmation + cancel, the archived page, new session, rename, and alternate send (empty-draft refusal plus the dispatched `Ctrl+Enter` provably reaching the composer). **38/38 checks, zero console errors.**


## [1.9.1] - 2026-09-12

### Fixed
- DSH 0.1.5 compatibility: the browser half no longer declares
  `@deepseek-ai/dsh-client-runtime` in `dsh.client.inject`. That package was
  removed in DSH 0.1.5 (split into `dsh-client-ui-renderer`,
  `dsh-client-ui-session` and the `dsh-api-*` controllers), so the declaration
  had become a dangling module id that no longer gated activation. The
  remaining entries (`dsh-client-ui-layout`, `dsh-client-ui-sidebar`) exist in
  both 0.1.1-rc.2 and 0.1.5-rc.1, and both of them transitively wait for the
  renderer/runtime layer, so activation ordering is preserved on both cores.
  The stale `@deepseek-ai/dsh-client-runtime` peer dependency was removed with
  it. Verified on 0.1.1-rc.2 and 0.1.5-rc.1 (sidebar panel button renders,
  no console errors).

## [1.9.0] - 2026-09-06

### Added
- Split view pane-close hotkey (`Alt+W` / `⌃⌥W`): closes the **focused pane** through a new `window.__dshSplitView.closeFocused()` bridge — three panes → two, two → one; the closed pane's session is untouched and stays in the sidebar. When only one pane remains, the whole workspace tucks away instead (a root class hides `.dsv-overlay` regardless of mount order; persisted in `localStorage` as `dsh.session-hotkeys.dsvHidden`, re-applied at startup) and the native single-conversation view returns. A corner pill ("⧉ Split view", bottom-right) appears while tucked away and restores the workspace with its pane tree intact; `Alt+W` restores too. A warning toast shows when no split view is open. Rebindable from the panel's Keys tab like every action.

## [1.8.1] - 2026-09-05

### Fixed
- Sidebar rail footer: plugin action buttons now stack vertically in the collapsed 56px rail instead of piling up sideways and clipping (hash-tolerant `[class*=]` selectors that survive CSS-module hash churn).

### Changed
- The hotkeys sidebar button's `sidebar.footer.action` slot order moved 0 → 40 so it keeps a stable position among other footer actions.
## [1.8.0] - 2026-09-05

### Added
- "Return focus to the chat area" (`Esc`, everywhere): hands keyboard focus to the conversation scroll area (`data-conversation-scroll`, made focusable with `tabindex="-1"` on first use; its keyboard-focus outline is suppressed, so the hand-off is visually silent) so ↑↓, PageUp/PageDown and Home/End scroll the transcript natively again. It works from any focus target and cancels the transient state on the way: the hotkeys panel closes, nav mode exits, the model menu closes without bouncing focus back to its trigger, and the composer input blurs — completing the round-trip with `Alt+Enter`. Untouched: composer suggestion popups (slash commands / @mentions) and IME composition keep their `Esc`, the draft and caret are never modified, the archive confirmation cancels exactly as before, and DSH's own Esc surfaces (dialog close, popover dismiss) still run. Rebindable from the panel's Keys tab like every action (recording `Esc` itself cancels the recorder — use Reset to restore the default). The hand-off is a toggle: pressing `Esc` again while the transcript holds focus restores the previous focus target (model selector with its ring, input with its caret, or wherever focus was; a target that left the DOM is dropped silently). The focus-ring suppression is belt-and-braces — stylesheet rules on the scroller and its conversation root plus an inline `outline: none` on the focused scroller — and split-view workspaces are honored via the `__dshSplitView.focusChat` bridge when present.
- macOS: the Esc hand-off was screened against the macOS preset — it is the only modifier-free binding (no Chrome/Safari conflicts, IME untouched, ⌘/⌃+Esc never match), and the focus toast mentions the fn+↑↓ equivalent of PgUp/PgDn on compact Mac keyboards.

## [1.7.1] - 2026-09-05

### Fixed
- Alt+B (collapse/expand sidebar) no longer fails with "Could not toggle the sidebar (layout service not ready)" on a cold boot. v1.7.0 captured `ctx.get("layout")` once during `apply`, but ui-layout provides the service later than this plugin applies (ui-layout waits for the theme service; this plugin only waits for `slots`), so the capture raced to `undefined` and every press fell into the failure toast. The layout service is now resolved at keypress time, which also fixes the sidebar re-expand step in search focus (Alt+Shift+F) and nav mode.

## [1.7.0] - 2026-09-04

### Added
- Sidebar collapse/expand hotkey (`Alt+B` / `⌃⌥B`): toggles the left conversation sidebar through DSH's layout service — the same toggle the sidebar's own collapse/expand button drives (closed ⟷ default width; on narrow viewports the layout store flips its narrow-expanded state). Rebindable from the panel's Keys tab like every other action.

## [1.6.0] - 2026-08-23

### Added
- Panel layout: the panel now opens upward from the sidebar button, caps the list at a compact half-height (≈190px) and scrolls it internally, so the whole panel stays short and fully visible on any screen; the bulky diagnostics card was removed in favor of a compact footer (current-session line only).
- Archive confirmation: `Alt+Shift+A` now opens a themed confirmation card with the session title before archiving — Enter confirms, Esc (or a click on the mask) cancels, and every other hotkey is suspended while the dialog is open. Archiving stays one key, but is no longer one accidental keypress.
- "Focus back to input" hotkey (`Alt+Enter` / `⌃⌥Enter`): returns focus to the composer's chat textarea from anywhere — including while the model menu is open — moving the caret to the end of the draft only when the input was not already focused.
- "Alternate send" hotkey (`Alt+Shift+Enter` / `⌃⌥⇧Enter`): sends the current draft through DSH's own Ctrl/Cmd+Enter composer gesture, which the submission policy resolves to the opposite of the busy-Enter preference (queue↔steer) while the agent is running and to a normal send while idle — the setting itself stays untouched. Empty drafts are refused with a toast so the empty-draft steer-queue chord is never triggered by accident. `Enter` is now a recordable rebind key.
- "Focus model selector" hotkey (`Alt+M` / `⌃⌥M`): moves keyboard focus to the composer's model selector with a forced brand highlight ring, and bridges the model menu's keyboard gaps — DSH's menu handler goes blind after a pane swap (the clicked cell unmounts and focus falls to `<body>`, killing ↑↓ and Esc), and its first ArrowDown skips the first entry. The plugin now re-targets ↑↓ to the first/last menu entry whenever focus sits outside the menu, and Enter on the trigger or inside the menu auto-highlights the first entry (with brief retries while a pane loads), so the ring is visible immediately after the menu opens and after every pane swap instead of only after the first arrow press. Esc closes and returns focus to the trigger. The key also toggles: pressing it while the selector is focused (or its menu is open) returns focus to the composer's chat input with the caret at the end of the draft. The trigger is located through its `aria-haspopup="menu"` + `_trigger` class + title/aria-label fingerprint with localized fallbacks, so other menus (locale, agent-preset, enter-behavior) are never targeted.
- Panel redesign: brand-tinted header with an Esc hint chip, segmented tab control, keycap-style combo chips, card-based diagnostics footer, themed thin scrollbars, roomier row spacing and a subtle entrance animation — everything driven by DSH theme tokens.
- New "Archived" page in the panel (`Alt+Shift+U` / `⌃⌥U`, macOS `⌃⌥U`): lists archived sessions newest-first with open and copy-id actions, plus an archived count in the Diagnostics block. The archive warning texts now point at this page instead of a dead end.
- Note: DSH 0.1.1-rc.2 exposes no public unarchive API — sessions cannot be restored from the browser (verified against dsh-client-runtime / dsh-api-remotes / dsh-workspace type contracts); archiving never deletes session logs.

## [1.5.2] - 2026-08-21

### Fixed
- Numpad digits now work for every digit action: `Alt+Numpad1-9` (Windows) / `⌃⇧Numpad1-9` (macOS) switch to the Nth session, pin/unpin/jump slots, and can be recorded as custom bindings. Previously only top-row `Digit1-9` codes matched (issue #1). Note: NumLock must be on — with NumLock off the numpad reports navigation keys (End/Home/arrows) that cannot be mapped safely.

## [1.5.1] - 2026-08-16

### Changed
- README: added Uninstall / Compatibility / Configuration / Permissions & data / Troubleshooting sections (bilingual) and a security-reporting line — radar listing compliance.
- package.json: declared peerDependencies for react and the injected @deepseek-ai client bundles.

## [1.5.0] - 2026-08-16

### Added
- Previous / next session hotkeys: `Alt+↑` / `Alt+↓` on Windows, `⌃⌥↑` / `⌃⌥↓` on macOS (Ctrl+Up/Down is Mission Control), stepping through the sidebar display order with wrap-around at both ends; both actions are rebindable from the panel.
- Diagnostics: the recent-hits list now shows the last 3 hits.

## [1.4.1] - 2026-08-16

### Changed
- Merged README.md and README.en.md into a single bilingual README (English first, 简体中文 second); README.en.md removed from the repo and the npm tarball.

## [1.4.0] - 2026-08-16

### Added
- Built-in diagnostics at the bottom of the hotkey panel: recent shortcut hits (label + combo) and sessions/workspaces/layout service availability, plus the current session id — self-service for "why didn't my shortcut fire".
- `dsh.client.immediately: true` — stage-one prefetch, so the shortcut listener registers with the first boot wave and never lags the UI it injects into.

### Changed
- Repo metadata: added `hotkeys` and `dsh` GitHub topics.

## [1.3.1] - 2026-08-16

First public release (npm + GitHub).

### Added
- Panel keyboard navigation: Up/Down move through rows with auto-scroll, Left/Right cycle the three tabs (with focus-restore fix for the tab-cycling focus loss).
- ⚠️ Danger warning on "Archive current session" (bilingual): DSH cannot unarchive yet — proceed with caution.
- Rebinding now requires at least one non-shift modifier (Ctrl / Alt / ⌘) to prevent breaking normal typing.

### Changed
- Shortcuts now fire while typing in inputs (no blur-first step needed).
- macOS: the plugin no longer intercepts the bare Option key (protects Option+letter special-character typing).
- "Nav mode" renamed to "Navigation mode" (EN).

## [1.0.0] - 2026-08-15

### Added
- Initial release: Alt+1-9 positional session switching, pin-slot tri-state (Alt+Shift+1-9), jump-to-pin (Ctrl+Alt+1-9), new-session (Alt+N), archive (Alt+Shift+A), rename (Alt+Shift+R), nav mode with highlight ring over real sidebar rows, panel (Alt+P), search focus (Alt+Shift+F).
- Conflict-free macOS presets (Ctrl+Shift+1-9 etc.) with native symbol rendering; Windows preset with AltGr guard.
- Rebindable Keys tab with conflict detection and one-click reset; bindings and pins persisted in localStorage with self-healing.
- Bilingual UI (zh/en) following the DSH locale setting; bilingual README.
