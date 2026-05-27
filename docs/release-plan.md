# Theme Mixer - Release Plan

- Status: Draft
- Date: 2026-05-26
- Related: `spec.md`, `implementation-plan.md`

## 1. Versioning

Semantic versioning. Pre-1.0 while the section model may still change.

- `0.1.0` - POC milestone: Editor-section command applies + clears live (internal only).
- `0.2.0` - Feature-complete v1: all 6 sections, all commands, syntax, limitation notice, unit tests green.
- `0.3.0` - Hardening: edge cases (broken includes, missing themes), README, one-time notice copy finalized.
- `1.0.0` - Stable section model + docs; first candidate for public distribution.

## 2. Distribution channels

Staged, lowest-risk first:

1. **Dev junction (local)** - link `theme-mixer/` into `%USERPROFILE%\.vscode\extensions\` (same pattern as the hybrid themes) for daily personal use against the live source. Primary channel through `0.2.0`.
2. **VSIX (portable)** - `npx @vscode/vsce package` produces `theme-mixer-X.Y.Z.vsix`; `code --install-extension` on any machine. Used from `0.2.0` for use on other machines / sharing.
3. **Marketplace + Open VSX (public)** - only at `1.0.0`, and only if there is intent to publish. Requires a publisher account, icon, LICENSE, repository field, and a CHANGELOG. Open VSX mirrors for non-Microsoft editors.

## 3. Milestone gates

Each milestone ships only when its gate passes.

- `0.1.0` gate: POC success criteria in `spec.md` section 11 all pass manually in the Extension Development Host.
- `0.2.0` gate: unit tests green (`sections` partition total/non-overlapping; `mixer` exact-output); all six sections verified manually against at least two base themes (one dark, one light); `Clear All` restores prior state byte-for-byte; user-authored customizations provably preserved.
- `0.3.0` gate: error paths exercised (delete a referenced theme, corrupt `themeMixer.*`); README complete with the limitation section; first-run notice shown once and not again.
- `1.0.0` gate: no open correctness bugs for 1 week of personal daily use; section model declared stable.

## 4. Rollout steps (per release)

1. Bump `version` in `theme-mixer/package.json`.
2. Run unit tests; run the manual checklist for the milestone gate.
3. Update `CHANGELOG.md` (added/changed/fixed).
4. Package: `npx @vscode/vsce package`.
5. Install/refresh the dev junction (or `code --install-extension` the VSIX).
6. Reload window; smoke-test the headline command.
7. Tag (if the project becomes a git repo): `theme-mixer-vX.Y.Z`.

## 5. Rollback

- The extension only writes to `workbench.colorCustomizations`, `editor.tokenColorCustomizations`, and `themeMixer.*` in user settings.
- `Theme Mixer: Clear All` is the in-product rollback: it removes every mixer-managed key and restores the pure base theme.
- Hard rollback: disable/uninstall the extension, then delete the `themeMixer.*` keys and any leftover managed keys from `settings.json` (the managed-key list makes the exact set known).
- Because managed keys are tracked and removed-then-rewritten on every apply, a bad release cannot silently accumulate stale overrides.

## 6. Risks and mitigations

- **Clobbering user customizations** - mitigated by the managed-keys tracking design (only mixer-written keys are ever removed). Covered by a unit test.
- **Theme JSON format drift** (new VS Code keys, new `include` shapes) - the prefix-rule partition degrades gracefully (unknown keys map to `base`); revisit the section map per VS Code minor as needed.
- **User confusion about the washout limitation** - mitigated by README section + one-time notice; not a code fix.
- **Marketplace publishing prerequisites** - deferred to `1.0.0`; not on the critical path for personal use.

## 7. Success metric

The maintainer can mix any two installed themes by section, live, with one command, and revert cleanly - and understands (from the notice/README) exactly which surfaces the mixer cannot fix.
