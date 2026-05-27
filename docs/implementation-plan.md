# Theme Mixer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A VS Code extension that assigns any installed color theme to each of six UI sections independently, applied live on top of the user's base theme via `workbench.colorCustomizations`.

**Architecture:** Two pure modules hold the logic - `sections` (partition every color key into a section) and `mixer` (turn section->theme assignments into an override map). `themeRegistry` reads theme JSON from disk and resolves `include` chains. `apply` writes the overrides into user settings without clobbering the user's own customizations. `extension` wires Quick Pick commands.

**Tech Stack:** TypeScript, VS Code Extension API, `tsc` (compile to `out/`), `vitest` for pure-logic unit tests, `@vscode/vsce` for packaging.

**Repo layout note:** the extension lives at the **root** of the `vs-code-theme-mixer` repo (`E:\Projects\github-jprisant\vs-code-theme-mixer`). All paths below are repo-root-relative. The design docs live in `docs/`. The repo is under git with remote `origin = https://github.com/jprisant/vs-code-theme-mixer.git`; the "Commit" steps apply directly.

---

## File structure

- `package.json` - extension manifest (commands, activation, scripts, deps)
- `tsconfig.json` - TypeScript config
- `.vscode/launch.json` - F5 "Run Extension" config
- `src/sections.ts` - pure: section list + `sectionForKey()`
- `src/mixer.ts` - pure: `computeOverrides()`
- `src/themeRegistry.ts` - I/O: discover + load + resolve themes
- `src/apply.ts` - settings merge (pure `mergeColorCustomizations` + vscode wrapper)
- `src/extension.ts` - command registration / wiring
- `test/sections.test.ts`
- `test/mixer.test.ts`
- `test/themeRegistry.test.ts`
- `test/apply.test.ts`

---

## Task 0: Scaffold the extension

**Files:**
- Create: `package.json`
- Create: `tsconfig.json`
- Create: `.vscode/launch.json`

- [ ] **Step 1: Create `package.json`**

```json
{
  "name": "theme-mixer",
  "displayName": "Theme Mixer",
  "description": "Assign any installed color theme to each UI section (editor, sidebar, tabs, panel, status bar, popups), live.",
  "version": "0.1.0",
  "publisher": "jprisant",
  "engines": { "vscode": "^1.70.0" },
  "categories": ["Other"],
  "main": "./out/extension.js",
  "activationEvents": [],
  "contributes": {
    "commands": [
      { "command": "themeMixer.setSection", "title": "Theme Mixer: Set Section Theme" },
      { "command": "themeMixer.setEditor", "title": "Theme Mixer: Set Editor Theme" },
      { "command": "themeMixer.setChrome", "title": "Theme Mixer: Set Chrome Theme" },
      { "command": "themeMixer.clearSection", "title": "Theme Mixer: Clear Section" },
      { "command": "themeMixer.clearAll", "title": "Theme Mixer: Clear All" },
      { "command": "themeMixer.reapply", "title": "Theme Mixer: Reapply" }
    ]
  },
  "scripts": {
    "compile": "tsc -p ./",
    "watch": "tsc -watch -p ./",
    "test": "vitest run"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "@types/vscode": "^1.70.0",
    "typescript": "^5.4.0",
    "vitest": "^1.6.0"
  }
}
```

- [ ] **Step 2: Create `tsconfig.json`**

```json
{
  "compilerOptions": {
    "module": "commonjs",
    "target": "ES2020",
    "outDir": "out",
    "lib": ["ES2020"],
    "sourceMap": true,
    "rootDir": "src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "exclude": ["node_modules", "test", "out"]
}
```

- [ ] **Step 3: Create `.vscode/launch.json`**

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Run Extension",
      "type": "extensionHost",
      "request": "launch",
      "args": ["--extensionDevelopmentPath=${workspaceFolder}"],
      "outFiles": ["${workspaceFolder}/out/**/*.js"],
      "preLaunchTask": "npm: compile"
    }
  ]
}
```

- [ ] **Step 4: Install dependencies**

Run: `npm install`
Expected: `node_modules/` created, no errors.

- [ ] **Step 5: Commit**

```bash
git add package.json tsconfig.json .vscode/launch.json
git commit -m "chore: scaffold theme-mixer extension"
```

---

## Task 1: `sections` - partition color keys

**Files:**
- Create: `src/sections.ts`
- Test: `test/sections.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
import { describe, it, expect } from "vitest";
import { sectionForKey, SECTIONS } from "../src/sections";

describe("sectionForKey", () => {
  it("routes representative keys to the right section", () => {
    expect(sectionForKey("editor.background")).toBe("editor");
    expect(sectionForKey("editorLineNumber.foreground")).toBe("editor");
    expect(sectionForKey("breadcrumb.background")).toBe("editor");
    expect(sectionForKey("minimapSlider.background")).toBe("editor");
    expect(sectionForKey("tab.activeBackground")).toBe("tabs");
    expect(sectionForKey("editorGroupHeader.tabsBackground")).toBe("tabs");
    expect(sectionForKey("activityBar.background")).toBe("sidebar");
    expect(sectionForKey("sideBar.foreground")).toBe("sidebar");
    expect(sectionForKey("titleBar.activeBackground")).toBe("sidebar");
    expect(sectionForKey("panel.background")).toBe("panel");
    expect(sectionForKey("terminal.foreground")).toBe("panel");
    expect(sectionForKey("statusBar.background")).toBe("statusBar");
    expect(sectionForKey("editorSuggestWidget.background")).toBe("popups");
    expect(sectionForKey("editorWidget.background")).toBe("popups");
    expect(sectionForKey("peekViewResult.background")).toBe("popups");
    expect(sectionForKey("dropdown.background")).toBe("popups");
  });

  it("leaves global/cross-cutting keys on the base", () => {
    expect(sectionForKey("foreground")).toBe("base");
    expect(sectionForKey("descriptionForeground")).toBe("base");
    expect(sectionForKey("icon.foreground")).toBe("base");
    expect(sectionForKey("button.background")).toBe("base");
  });

  it("does not put editor-group or editor-widget keys in the editor section", () => {
    expect(sectionForKey("editorGroup.border")).not.toBe("editor");
    expect(sectionForKey("editorHoverWidget.border")).not.toBe("editor");
  });

  it("exposes six assignable sections", () => {
    expect(SECTIONS.map(s => s.id)).toEqual(
      ["editor", "tabs", "sidebar", "panel", "statusBar", "popups"]
    );
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx vitest run test/sections.test.ts`
Expected: FAIL - cannot find module `../src/sections`.

- [ ] **Step 3: Write minimal implementation**

```ts
export type SectionId =
  | "editor" | "tabs" | "sidebar" | "panel" | "statusBar" | "popups" | "base";

export const SECTIONS: { id: Exclude<SectionId, "base">; label: string }[] = [
  { id: "editor",    label: "Editor (background, syntax, gutter, breadcrumb, minimap)" },
  { id: "tabs",      label: "Tabs + Editor Header" },
  { id: "sidebar",   label: "Activity Bar + Sidebar + Title Bar" },
  { id: "panel",     label: "Panel + Terminal" },
  { id: "statusBar", label: "Status Bar" },
  { id: "popups",    label: "Popups + Widgets" }
];

// Ordered: first matching rule wins. Order matters - the editor-group and
// editor-widget prefixes must be tested BEFORE the broad "editor" prefix.
const RULES: { section: Exclude<SectionId, "base">; prefixes: string[] }[] = [
  { section: "tabs",      prefixes: ["tab.", "editorGroup"] },
  { section: "popups",    prefixes: [
      "editorWidget", "editorSuggestWidget", "editorHoverWidget", "editorCommentsWidget",
      "peekView", "quickInput", "dropdown.", "list.", "listFilterWidget",
      "input.", "inputOption", "inputValidation", "menu.", "menubar.", "suggestWidget"
    ] },
  { section: "editor",    prefixes: ["editor", "breadcrumb", "minimap", "diffEditor"] },
  { section: "sidebar",   prefixes: ["activityBar", "sideBar", "titleBar"] },
  { section: "panel",     prefixes: ["panel", "terminal", "debugToolBar"] },
  { section: "statusBar", prefixes: ["statusBar"] }
];

export function sectionForKey(key: string): SectionId {
  for (const rule of RULES) {
    if (rule.prefixes.some(p => key.startsWith(p))) return rule.section;
  }
  return "base";
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npx vitest run test/sections.test.ts`
Expected: PASS (4 tests).

- [ ] **Step 5: Commit**

```bash
git add src/sections.ts test/sections.test.ts
git commit -m "feat: section key partition"
```

---

## Task 2: `mixer` - assignments to overrides

**Files:**
- Create: `src/mixer.ts`
- Test: `test/mixer.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
import { describe, it, expect } from "vitest";
import { computeOverrides, LoadedTheme } from "../src/mixer";

const dark: LoadedTheme = {
  label: "DarkBase",
  colors: { "editor.background": "#000000", "activityBar.background": "#111111", "statusBar.background": "#222222" },
  tokenColors: [{ scope: "keyword", settings: { foreground: "#ff0000" } }]
};
const light: LoadedTheme = {
  label: "LightEd",
  colors: { "editor.background": "#ffffff", "editor.foreground": "#202020", "activityBar.background": "#fafafa" },
  tokenColors: [{ scope: "keyword", settings: { foreground: "#0000ff" } }],
  semanticTokenColors: { newOperator: "#AF00DB" }
};

describe("computeOverrides", () => {
  it("only emits keys belonging to each assigned section", () => {
    const r = computeOverrides({ editor: "LightEd" }, { LightEd: light, DarkBase: dark });
    expect(r.colorCustomizations["editor.background"]).toBe("#ffffff");
    expect(r.colorCustomizations["editor.foreground"]).toBe("#202020");
    // activityBar belongs to sidebar, not editor - must NOT be emitted
    expect(r.colorCustomizations["activityBar.background"]).toBeUndefined();
  });

  it("carries syntax from the editor-section theme", () => {
    const r = computeOverrides({ editor: "LightEd" }, { LightEd: light });
    expect(r.tokenColorCustomizations?.textMateRules?.[0].settings.foreground).toBe("#0000ff");
    expect(r.semanticTokenColorCustomizations?.rules.newOperator).toBe("#AF00DB");
  });

  it("reports exactly the managed keys it wrote", () => {
    const r = computeOverrides({ editor: "LightEd" }, { LightEd: light });
    expect(r.managedKeys.sort()).toEqual(["editor.background", "editor.foreground"].sort());
  });

  it("ignores unassigned sections and missing themes", () => {
    const r = computeOverrides({ editor: "Nope", sidebar: undefined }, { LightEd: light });
    expect(r.colorCustomizations).toEqual({});
    expect(r.managedKeys).toEqual([]);
  });

  it("emits each section from its own theme", () => {
    const r = computeOverrides({ editor: "LightEd", sidebar: "DarkBase" }, { LightEd: light, DarkBase: dark });
    expect(r.colorCustomizations["editor.background"]).toBe("#ffffff");
    expect(r.colorCustomizations["activityBar.background"]).toBe("#111111");
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx vitest run test/mixer.test.ts`
Expected: FAIL - cannot find module `../src/mixer`.

- [ ] **Step 3: Write minimal implementation**

```ts
import { SECTIONS, sectionForKey, SectionId } from "./sections";

export interface LoadedTheme {
  label: string;
  colors: Record<string, string>;
  tokenColors?: any[];
  semanticTokenColors?: Record<string, any>;
}

export interface MixResult {
  colorCustomizations: Record<string, string>;
  tokenColorCustomizations?: { textMateRules: any[] };
  semanticTokenColorCustomizations?: { rules: Record<string, any> };
  managedKeys: string[];
}

export type Assignments = Partial<Record<Exclude<SectionId, "base">, string | undefined>>;

export function computeOverrides(
  assignments: Assignments,
  themes: Record<string, LoadedTheme>
): MixResult {
  const colorCustomizations: Record<string, string> = {};
  const managedKeys: string[] = [];

  for (const { id } of SECTIONS) {
    const label = assignments[id];
    if (!label) continue;
    const theme = themes[label];
    if (!theme) continue;
    for (const [key, val] of Object.entries(theme.colors)) {
      if (sectionForKey(key) === id) {
        colorCustomizations[key] = val;
        managedKeys.push(key);
      }
    }
  }

  const result: MixResult = { colorCustomizations, managedKeys };

  const editorLabel = assignments.editor;
  const editorTheme = editorLabel ? themes[editorLabel] : undefined;
  if (editorTheme) {
    if (Array.isArray(editorTheme.tokenColors)) {
      result.tokenColorCustomizations = { textMateRules: editorTheme.tokenColors };
    }
    if (editorTheme.semanticTokenColors) {
      result.semanticTokenColorCustomizations = { rules: editorTheme.semanticTokenColors };
    }
  }

  return result;
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npx vitest run test/mixer.test.ts`
Expected: PASS (5 tests).

- [ ] **Step 5: Commit**

```bash
git add src/mixer.ts test/mixer.test.ts
git commit -m "feat: mixer computeOverrides"
```

---

## Task 3: `themeRegistry` - resolve theme JSON + includes

**Files:**
- Create: `src/themeRegistry.ts`
- Test: `test/themeRegistry.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
import { describe, it, expect } from "vitest";
import { resolveTheme } from "../src/themeRegistry";

describe("resolveTheme", () => {
  it("resolves include base-first, own colors override, tokens append", () => {
    const files: Record<string, any> = {
      "/themes/base.json": { colors: { "editor.background": "#000", "sideBar.background": "#111" }, tokenColors: [{ scope: "comment", settings: { foreground: "#aaa" } }] },
      "/themes/child.json": { include: "./base.json", colors: { "editor.background": "#fff" }, tokenColors: [{ scope: "keyword", settings: { foreground: "#00f" } }], semanticTokenColors: { newOperator: "#AF00DB" } }
    };
    const t = resolveTheme("/themes/child.json", (p) => files[p.replace(/\\\\/g, "/")]);
    expect(t.colors["editor.background"]).toBe("#fff");   // child overrides base
    expect(t.colors["sideBar.background"]).toBe("#111");  // inherited from base
    expect(t.tokenColors.length).toBe(2);                 // base + child appended
    expect(t.tokenColors[1].scope).toBe("keyword");       // child appended after base
    expect(t.semanticTokenColors.newOperator).toBe("#AF00DB");
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx vitest run test/themeRegistry.test.ts`
Expected: FAIL - cannot find module `../src/themeRegistry`.

- [ ] **Step 3: Write minimal implementation**

```ts
import * as path from "path";
import * as fs from "fs";
import { LoadedTheme } from "./mixer";

export interface ThemeInfo {
  label: string;
  uiTheme: string;
  extensionId: string;
  jsonPath: string;
}

// Pure resolver: caller injects how JSON is read (so it is unit-testable).
export function resolveTheme(
  entryPath: string,
  readJson: (p: string) => any
): LoadedTheme {
  const seen = new Set<string>();
  const colors: Record<string, string> = {};
  let tokenColors: any[] = [];
  const semanticTokenColors: Record<string, any> = {};

  function walk(p: string) {
    const norm = p.replace(/\\/g, "/");
    if (seen.has(norm)) return;
    seen.add(norm);
    const j = readJson(p);
    if (!j) return;
    if (j.include) walk(path.join(path.dirname(p), j.include)); // base first
    Object.assign(colors, j.colors || {});
    if (Array.isArray(j.tokenColors)) tokenColors = tokenColors.concat(j.tokenColors);
    Object.assign(semanticTokenColors, j.semanticTokenColors || {});
  }
  walk(entryPath);

  return { label: "", colors, tokenColors, semanticTokenColors };
}

function readJsonFile(p: string): any {
  // VS Code theme JSON may contain comments; strip simple // and /* */.
  const raw = fs.readFileSync(p, "utf8");
  const noBlock = raw.replace(/\/\*[\s\S]*?\*\//g, "");
  const noLine = noBlock.replace(/^\s*\/\/.*$/gm, "");
  return JSON.parse(noLine);
}

// VS Code-dependent parts (not unit-tested; exercised in the dev host).
export function listThemes(vscodeApi: typeof import("vscode")): ThemeInfo[] {
  const out: ThemeInfo[] = [];
  for (const ext of vscodeApi.extensions.all) {
    const themes = ext.packageJSON?.contributes?.themes;
    if (!Array.isArray(themes)) continue;
    for (const t of themes) {
      out.push({
        label: t.label || t.id,
        uiTheme: t.uiTheme || "vs-dark",
        extensionId: ext.id,
        jsonPath: path.join(ext.extensionPath, t.path)
      });
    }
  }
  return out;
}

export function loadThemeByLabel(
  vscodeApi: typeof import("vscode"),
  label: string
): LoadedTheme | undefined {
  const info = listThemes(vscodeApi).find(t => t.label === label);
  if (!info) return undefined;
  const t = resolveTheme(info.jsonPath, readJsonFile);
  t.label = label;
  return t;
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npx vitest run test/themeRegistry.test.ts`
Expected: PASS (1 test). (The `vscode`-typed functions are not exercised here; vitest only imports the pure parts.)

- [ ] **Step 5: Commit**

```bash
git add src/themeRegistry.ts test/themeRegistry.test.ts
git commit -m "feat: theme registry + include resolver"
```

---

## Task 4: `apply` - merge into settings without clobbering

**Files:**
- Create: `src/apply.ts`
- Test: `test/apply.test.ts`

- [ ] **Step 1: Write the failing test**

```ts
import { describe, it, expect } from "vitest";
import { mergeColorCustomizations } from "../src/apply";

describe("mergeColorCustomizations", () => {
  it("removes previously-managed keys, keeps user keys, adds new", () => {
    const existing = { "editor.background": "#fff", "myCustom.key": "#abc" };
    const prevManaged = ["editor.background"];
    const next = { "editor.background": "#eee", "editor.foreground": "#111" };
    const out = mergeColorCustomizations(existing, prevManaged, next);
    expect(out["myCustom.key"]).toBe("#abc");      // user key preserved
    expect(out["editor.background"]).toBe("#eee");  // re-managed with new value
    expect(out["editor.foreground"]).toBe("#111");  // newly managed
  });

  it("clearing (empty next) removes managed keys but keeps user keys", () => {
    const existing = { "editor.background": "#fff", "myCustom.key": "#abc" };
    const out = mergeColorCustomizations(existing, ["editor.background"], {});
    expect(out).toEqual({ "myCustom.key": "#abc" });
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx vitest run test/apply.test.ts`
Expected: FAIL - cannot find module `../src/apply`.

- [ ] **Step 3: Write minimal implementation**

```ts
import type * as vscode from "vscode";
import { MixResult } from "./mixer";
import { Assignments } from "./mixer";

// Pure merge - the testable heart of the settings writer.
export function mergeColorCustomizations(
  existing: Record<string, string>,
  previouslyManaged: string[],
  next: Record<string, string>
): Record<string, string> {
  const out = { ...existing };
  for (const k of previouslyManaged) delete out[k];
  Object.assign(out, next);
  return out;
}

// VS Code-dependent writer (exercised in the dev host).
export async function applyMix(
  vscodeApi: typeof vscode,
  assignments: Assignments,
  result: MixResult
): Promise<void> {
  const config = vscodeApi.workspace.getConfiguration();
  const target = vscodeApi.ConfigurationTarget.Global;

  const prevManaged = config.get<string[]>("themeMixer.managedKeys") || [];
  const existing = config.get<Record<string, string>>("workbench.colorCustomizations") || {};
  const merged = mergeColorCustomizations(existing, prevManaged, result.colorCustomizations);

  await config.update("workbench.colorCustomizations", merged, target);
  await config.update("editor.tokenColorCustomizations", result.tokenColorCustomizations ?? {}, target);
  await config.update("editor.semanticTokenColorCustomizations", result.semanticTokenColorCustomizations ?? {}, target);
  await config.update("themeMixer.managedKeys", result.managedKeys, target);
  await config.update("themeMixer.assignments", assignments, target);
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npx vitest run test/apply.test.ts`
Expected: PASS (2 tests).

- [ ] **Step 5: Commit**

```bash
git add src/apply.ts test/apply.test.ts
git commit -m "feat: settings merge that preserves user customizations"
```

---

## Task 5: `extension` - wire commands (reaches the POC)

**Files:**
- Create: `src/extension.ts`

- [ ] **Step 1: Write the implementation**

```ts
import * as vscode from "vscode";
import { SECTIONS, SectionId } from "./sections";
import { computeOverrides, Assignments, LoadedTheme } from "./mixer";
import { listThemes, loadThemeByLabel } from "./themeRegistry";
import { applyMix } from "./apply";

const LIMIT_NOTICE_KEY = "themeMixer.limitNoticeShown";

function getAssignments(): Assignments {
  return vscode.workspace.getConfiguration().get<Assignments>("themeMixer.assignments") || {};
}

function loadAll(assignments: Assignments): Record<string, LoadedTheme> {
  const loaded: Record<string, LoadedTheme> = {};
  for (const label of Object.values(assignments)) {
    if (!label || loaded[label]) continue;
    const t = loadThemeByLabel(vscode, label);
    if (t) loaded[label] = t;
    else vscode.window.showWarningMessage(`Theme Mixer: could not load theme "${label}"; that section was skipped.`);
  }
  return loaded;
}

async function recomputeAndApply(assignments: Assignments) {
  const loaded = loadAll(assignments);
  const result = computeOverrides(assignments, loaded);
  await applyMix(vscode, assignments, result);
}

async function maybeShowLimitNotice(ctx: vscode.ExtensionContext) {
  if (ctx.globalState.get<boolean>(LIMIT_NOTICE_KEY)) return;
  await ctx.globalState.update(LIMIT_NOTICE_KEY, true);
  vscode.window.showInformationMessage(
    "Theme Mixer applies per-section overrides on top of your base theme. Note: some keys are shared across surfaces (e.g. editor.background, foreground), so a light Editor section can still leave the Extensions/Settings pages low-contrast. See the README."
  );
}

async function pickSection(): Promise<Exclude<SectionId, "base"> | undefined> {
  const pick = await vscode.window.showQuickPick(
    SECTIONS.map(s => ({ label: s.label, id: s.id })),
    { placeHolder: "Which UI section?" }
  );
  return pick?.id;
}

async function pickTheme(): Promise<string | undefined> {
  const labels = Array.from(new Set(listThemes(vscode).map(t => t.label))).sort();
  return vscode.window.showQuickPick(labels, { placeHolder: "Use which installed theme for this section?" });
}

async function setSection(ctx: vscode.ExtensionContext, sectionId: Exclude<SectionId, "base">) {
  const theme = await pickTheme();
  if (!theme) return;
  const assignments = getAssignments();
  assignments[sectionId] = theme;
  await recomputeAndApply(assignments);
  await maybeShowLimitNotice(ctx);
}

export function activate(ctx: vscode.ExtensionContext) {
  ctx.subscriptions.push(
    vscode.commands.registerCommand("themeMixer.setSection", async () => {
      const id = await pickSection();
      if (id) await setSection(ctx, id);
    }),
    vscode.commands.registerCommand("themeMixer.setEditor", () => setSection(ctx, "editor")),
    vscode.commands.registerCommand("themeMixer.setChrome", () => setSection(ctx, "sidebar")),
    vscode.commands.registerCommand("themeMixer.clearSection", async () => {
      const id = await pickSection();
      if (!id) return;
      const assignments = getAssignments();
      delete assignments[id];
      await recomputeAndApply(assignments);
    }),
    vscode.commands.registerCommand("themeMixer.clearAll", async () => {
      await recomputeAndApply({});
      vscode.window.showInformationMessage("Theme Mixer: all overrides cleared; base theme restored.");
    }),
    vscode.commands.registerCommand("themeMixer.reapply", async () => {
      await recomputeAndApply(getAssignments());
    })
  );
}

export function deactivate() {}
```

- [ ] **Step 2: Compile**

Run: `npm run compile`
Expected: `out/extension.js` and friends produced, no TypeScript errors.

- [ ] **Step 3: Commit**

```bash
git add src/extension.ts
git commit -m "feat: command wiring (POC reachable)"
```

---

## Task 6: POC manual verification (Extension Development Host)

**Files:** none (manual).

- [ ] **Step 1: Launch the dev host**

In VS Code with the `vs-code-theme-mixer/` repo open, press **F5** (Run Extension). A second window opens.
CLI equivalent: `code --extensionDevelopmentPath="E:\Projects\github-jprisant\vs-code-theme-mixer"`.

- [ ] **Step 2: Set a dark base theme**

In the dev-host window: `Ctrl+K Ctrl+T` -> choose **Abyss** (or any dark theme).

- [ ] **Step 3: Run the headline command**

`Ctrl+Shift+P` -> `Theme Mixer: Set Editor Theme` -> pick **Light 2026** (or any light theme).
Expected: editor pane + syntax turn light; sidebar/activity bar/tabs/status bar stay dark. The one-time limitation notice appears.

- [ ] **Step 4: Verify no clobbering and clean revert**

If you have existing `workbench.colorCustomizations`, confirm they are intact. Then run `Theme Mixer: Clear All`.
Expected: editor returns to the base (dark) theme; no leftover `editor.*` keys remain in settings; your own customizations remain.

- [ ] **Step 5: Verify no key accumulation**

Run `Set Editor Theme` -> Light Modern, then again -> Light 2026. Inspect `workbench.colorCustomizations`.
Expected: only the current theme's editor keys are present; no stale keys from the first pick.

- [ ] **Step 6: Record results**

Note PASS/FAIL for each criterion in `docs/release-plan.md` milestone `0.1.0` gate. If all pass, the POC milestone is met.

---

## Task 7: Run the full unit suite + README

**Files:**
- Create: `README.md`

- [ ] **Step 1: Run all unit tests**

Run: `npm test`
Expected: all suites green (sections, mixer, themeRegistry, apply).

- [ ] **Step 2: Write `README.md`**

```markdown
# Theme Mixer

Assign any installed VS Code color theme to each UI section independently, live.

## Sections
Editor (incl. syntax/gutter/breadcrumb/minimap), Tabs + Editor Header, Activity Bar + Sidebar + Title Bar, Panel + Terminal, Status Bar, Popups + Widgets.

## Commands
- Theme Mixer: Set Section Theme / Set Editor Theme / Set Chrome Theme
- Theme Mixer: Clear Section / Clear All / Reapply

## How it works
Your normal active theme is the base. The mixer writes per-section overrides into `workbench.colorCustomizations` (+ `editor.tokenColorCustomizations` for syntax), tracking exactly which keys it manages so it never clobbers your own customizations.

## Known limitation (important)
Some VS Code color keys are shared across surfaces - `editor.background` paints both the code editor and the Extensions/Settings/Welcome pages; `foreground`/`descriptionForeground` are global. The mixer cannot split one key into two values. So a light Editor section will still leave those auxiliary pages low-contrast. The mixer adds flexibility, not new granularity. Webview editors (markdown WYSIWYG/preview) ignore VS Code colors entirely; configure those extensions directly.
```

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "docs: theme-mixer README with limitation note"
```

---

## Self-review (completed)

- **Spec coverage:** themeRegistry (spec 4.1) = Task 3; sections (4.2) = Task 1; mixer (4.3) = Task 2; apply (4.4) = Task 4; extension/commands (4.5, 7) = Task 5; section partition (5) = Task 1; data flow (6) = Task 5; commands (7) = Task 5; limitations notice (8) = Task 5 (`maybeShowLimitNotice`) + Task 7 (README); error handling (9) = Task 5 (`loadAll` warning); testing (10) = Tasks 1-4 + Task 7; POC run/test (11) = Task 6; scope (12) = covered, future items excluded.
- **Placeholder scan:** none; all steps contain runnable code/commands.
- **Type consistency:** `LoadedTheme`/`MixResult`/`Assignments` defined in `mixer.ts` and imported consistently by `themeRegistry.ts`, `apply.ts`, `extension.ts`; `SectionId`/`SECTIONS`/`sectionForKey` defined in `sections.ts` and used consistently; command ids match between `package.json` and `extension.ts`.
