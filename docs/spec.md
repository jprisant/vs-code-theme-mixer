# Theme Mixer - Design Spec

- Status: Approved (design), pre-implementation
- Date: 2026-05-26
- Owner: jprisant
- Related: the static "Hybrid" themes in the parent repo (`../..`), which this generalizes.

## 1. Problem and background

VS Code applies one color theme globally. A "dark UI, light editor" split is possible inside a single theme (the Hybrid themes prove it), but it hits a hard ceiling: many color keys are **shared** across regions the user perceives as separate. `editor.background` paints the code editor AND the Extensions/Settings/Welcome pages; `foreground`/`descriptionForeground` are global text colors shared by dark chrome and light content. No theme can give one key two values, so "light editor but dark Extensions page" is impossible, and a light editor leaves the auxiliary pages washed out.

A "Theme Mixer" does not remove that ceiling. Its value is **flexibility**: let the user assign any installed theme to a region (section) of the UI, live, without hand-editing JSON. It is the parent repo's build script generalized to arbitrary installed themes, made interactive, and applied via VS Code's only native override channel.

## 2. Goals / non-goals

Goals:
- Assign an installed color theme to each of a small set of UI **sections** independently.
- Apply instantly, on top of the user's normal (base) theme, via `workbench.colorCustomizations` and `editor.tokenColorCustomizations`.
- Never destroy the user's own manual customizations.
- Be honest about the shared-key ceiling in docs and a one-time notice.

Non-goals (v1):
- A webview control panel (commands + Quick Pick only).
- Per-base-theme scoped customizations.
- Workspace vs user settings choice (v1 writes user settings).
- Exporting a mix as a standalone static theme file.

## 3. Key constraints (validated)

- There is **no stable API** to read a non-active theme's colors. `vscode.window.activeColorTheme.getColor()` reads only the active theme; reading arbitrary themes (issue microsoft/vscode#32813) is still open. `tokenColors` cannot be read via API at all.
- Therefore the mixer **reads theme JSON files from disk**. Every installed theme is discoverable through `vscode.extensions.all[].packageJSON.contributes.themes` (each entry has `label`, `path`, `uiTheme`); the JSON is read from the extension's install directory and `include` chains are resolved by reading the referenced files.
- Reading JSON yields only **explicitly-set** keys. Keys a source theme leaves unset are simply not overridden, so they fall back to the base theme. This is acceptable and usually better than guessing.
- Shared-key ceiling (restated): `editor.background`, `foreground`, `descriptionForeground`, `icon.foreground` are single keys used across multiple visual regions. The mixer cannot separate them. By default the global text keys stay on the base theme.

## 4. Architecture and components

Five units, each with one responsibility. The two that hold the core logic (`sections`, `mixer`) are pure (no VS Code API) so they can be unit-tested in plain Node.

### 4.1 `themeRegistry`
- `listThemes(): ThemeInfo[]` - enumerate installed themes from `vscode.extensions.all`. `ThemeInfo = { label, uiTheme, extensionId, jsonPath }`.
- `loadTheme(info): LoadedTheme` - read the theme JSON, resolve the `include` chain (base first, overrides last), and return `{ label, uiTheme, colors: Record<string,string>, tokenColors: TokenRule[], semanticTokenColors: object }`.
- Only I/O unit. Caches loaded themes by path.

### 4.2 `sections` (pure)
- `SECTIONS` - the 6 section ids and display names.
- `sectionForKey(colorKey): SectionId` - ordered prefix rules; returns the owning section, or `"base"` for keys intentionally left to the base theme (e.g. global text keys).
- `EDITOR_CARRIES_SYNTAX = true` - the Editor section also carries `tokenColors` + `semanticTokenColors`.

### 4.3 `mixer` (pure)
- `computeOverrides(assignments, loadedThemes): MixResult` where `assignments: Record<SectionId, label|undefined>` and `MixResult = { colorCustomizations: Record<string,string>, tokenColorCustomizations?: {textMateRules}, semanticTokenColorCustomizations?: object, managedKeys: string[] }`.
- For each assigned section, take every key the assigned theme defines whose `sectionForKey` equals that section, and emit it. For the Editor section, additionally emit syntax customizations from that theme's tokens.
- `managedKeys` is the exact set of color keys the mixer wrote, so `apply` can cleanly remove them next time.

### 4.4 `apply`
- Reads current `workbench.colorCustomizations` from user settings, removes the previously-managed keys (tracked in `themeMixer.managedKeys`), merges in the new `MixResult.colorCustomizations`, writes back. Same pattern for `editor.tokenColorCustomizations` / semantic.
- Persists `themeMixer.assignments` and `themeMixer.managedKeys`.
- Guarantees user-authored customizations (keys the mixer never managed) are preserved.

### 4.5 `extension`
- Registers commands; wires Quick Pick to `themeRegistry.listThemes()`; calls `mixer` + `apply`.

## 5. The six sections and key partition

Prefix rules, evaluated in order (first match wins):

1. **Editor** - keys matching `editor`, `editorGutter`, `editorLineNumber`, `editorCursor`, `editorWhitespace`, `editorIndentGuide`, `editorRuler`, `editorBracket*`, `editorCodeLens`, `editorOverviewRuler`, `editorLink`, `editorStickyScroll`, `breadcrumb`, `minimap`, `diffEditor`; plus `tokenColors`/`semanticTokenColors`. Excludes the editor-group/header and widget keys captured below.
2. **Tabs + Editor Header** - `tab`, `editorGroup`, `editorGroupHeader`.
3. **Activity Bar + Sidebar** - `activityBar`, `activityBarBadge`, `activityBarTop`, `sideBar`, `sideBarSectionHeader`, `sideBarTitle`, `titleBar`.
4. **Panel + Terminal** - `panel`, `panelTitle`, `panelInput`, `terminal`, `terminalCursor`, `debugToolBar`.
5. **Status Bar** - `statusBar`, `statusBarItem`.
6. **Popups + Widgets** - `editorWidget`, `editorSuggestWidget`, `editorHoverWidget`, `peekView*`, `quickInput*`, `dropdown`, `list`, `input`, `inputOption`, `inputValidation`, `menu`, `notebook` popovers, `editorCommentsWidget`.

Everything else (including `foreground`, `descriptionForeground`, `icon.foreground`, `errorForeground`, `focusBorder`, `badge`, `button`, `progressBar`, git decorations) maps to `"base"` and is not overridden in v1. Rationale: these are global/cross-cutting; moving them per-section creates the washout/contrast problems documented in section 8.

The partition is asserted **total** (every known key resolves) and **non-overlapping** (each key one section) by a unit test over the full color-key list.

## 6. Data flow

```
User runs "Theme Mixer: Set Section Theme"
  -> Quick Pick: choose section
  -> Quick Pick: choose theme (from themeRegistry.listThemes)
  -> update themeMixer.assignments[section] = label
  -> load all assigned themes (themeRegistry.loadTheme)
  -> mixer.computeOverrides(assignments, loaded)
  -> apply.write(MixResult)   // merges into colorCustomizations, preserves user keys
  -> VS Code repaints live
```

## 7. Commands (Quick Pick)

- `Theme Mixer: Set Section Theme` - pick section, then theme.
- `Theme Mixer: Set Editor Theme` / `Set Chrome Theme` - shortcuts to the two most common.
- `Theme Mixer: Clear Section` - remove one section's overrides.
- `Theme Mixer: Clear All` - remove all mixer-managed keys, restore pure base theme.
- `Theme Mixer: Reapply` - recompute (use after switching base theme).

## 8. Known limitations (must stay visible)

- **Shared keys**: `editor.background` and the global text keys cannot be split per surface. A light Editor section will still wash out the Extensions/Settings/Welcome pages, exactly like the Hybrid themes. The mixer adds flexibility, not granularity.
- **Webview editors** (Markdown WYSIWYG, markdown preview) ignore VS Code colors entirely; the mixer cannot affect them (configure those extensions directly).
- **Partial source themes**: keys a chosen theme does not define are left to the base theme, which may not match the chosen theme's intended look for that section.

These are surfaced in the README and a one-time `showInformationMessage` on first apply.

## 9. Error handling

- Missing/unreadable theme JSON, or a broken `include`: skip that section, `showWarningMessage` naming the theme, keep other sections applied.
- Corrupt `themeMixer.*` state: treat as empty (no managed keys), continue.
- Never throw into the command handler without a user-facing message.

## 10. Testing strategy

- **Pure unit tests (Node, no VS Code host):**
  - `sections`: partition is total + non-overlapping over a fixture list of all color keys; spot-check representative keys land in the right section.
  - `mixer`: given fixture themes (reuse the JSONs in `../default-windows/.../themes`) and an assignment, assert the exact `colorCustomizations` + `managedKeys`.
  - `themeRegistry.resolveInclude`: a theme with an `include` resolves base-first/override-last correctly.
- **Manual / integration (Extension Development Host):** the POC checklist in section 11.

## 11. POC: how to run and test

The POC is the thinnest vertical slice that proves the engine end to end: one command that sets the **Editor** section to a chosen theme and applies it live.

To run:
1. Open the `theme-mixer/` folder in VS Code (`code E:\Projects\github-jprisant\vs-code-theme\theme-mixer`).
2. Run `npm install` (dev deps only).
3. Press **F5** ("Run Extension"). This launches a second VS Code window, the **Extension Development Host**, with the extension loaded.
   - CLI equivalent: `code --extensionDevelopmentPath="E:\Projects\github-jprisant\vs-code-theme\theme-mixer"`.
4. In the dev-host window, set a **dark** base theme (e.g. Abyss) via `Ctrl+K Ctrl+T`.
5. Run `Theme Mixer: Set Editor Theme` (Command Palette), pick a **light** theme (e.g. Light 2026).
6. Verify: the editor pane and syntax turn light while the activity bar/sidebar/tabs/status bar stay dark, and your own existing `colorCustomizations` (if any) are untouched. Run `Theme Mixer: Clear All` and verify the base theme returns intact.

POC success criteria:
- Editor section override applies and repaints live.
- Clearing restores the exact prior state (no leftover keys, user customizations preserved).
- Switching the picked editor theme twice does not accumulate stale keys.

## 12. Scope

- **v1 (this spec):** 6 sections, commands + Quick Pick, user-settings apply, syntax follows Editor, clear/reapply, honest-limitation notice, pure-logic unit tests.
- **Later:** webview panel, per-base-theme scoping, workspace settings target, "export current mix as static theme", import/share mix presets.
