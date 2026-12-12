# Absolutely Theme

A clean, calm, and readable color theme family for Visual Studio Code, inspired by warm paper tones and modern coding tools.

Absolutely Theme balances comfort with clarity: soft backgrounds, readable contrast, restrained UI color, and carefully separated Vue / HTML syntax highlighting for long coding sessions.

[![Marketplace Version](https://vsmarketplacebadges.dev/version/yulin96.vscode-absolutely-theme.png?color=B8674C)](https://marketplace.visualstudio.com/items?itemName=yulin96.vscode-absolutely-theme)
[![Installs](https://vsmarketplacebadges.dev/installs/yulin96.vscode-absolutely-theme.png?color=B8674C)](https://marketplace.visualstudio.com/items?itemName=yulin96.vscode-absolutely-theme)
[![Rating](https://vsmarketplacebadges.dev/rating/yulin96.vscode-absolutely-theme.png?color=B8674C)](https://marketplace.visualstudio.com/items?itemName=yulin96.vscode-absolutely-theme)
[![License](https://img.shields.io/github/license/yulin96/vscode-absolutely-theme?color=B8674C)](https://github.com/yulin96/vscode-absolutely-theme/blob/main/LICENSE)

---

## 🎨 Theme Variants

Absolutely Theme includes four variants for different lighting conditions:

| Variant                   | Type  | Description                                                           | Background |  Accent   |
| :------------------------ | :---- | :-------------------------------------------------------------------- | :--------: | :-------: |
| **Absolutely Light**      | Light | The primary light theme with neutral warm-white surfaces.             | `#FAF8F3`  | `#A85438` |
| **Absolutely Light Warm** | Light | The same readable color system on warmer paper-like surfaces.         | `#FAF6ED`  | `#A85438` |
| **Absolutely Dark**       | Dark  | A calm dark theme with warm neutrals and clearer code/Git colors.     | `#252522`  | `#D98666` |
| **Proof**                 | Light | Paper-colored surfaces with green accents, inspired by Codex Proof.   | `#F5F3ED`  | `#3D755D` |

---

## ✨ Highlights

- Clearer Vue syntax highlighting: components, HTML tags, attributes, class values, variables, functions, and strings are easier to tell apart.
- More readable Git colors for modified, added, deleted, untracked, and history graph states.
- Cleaner terminal output and readable low-priority editor text, including line numbers, CodeLens, and inline Git blame.
- Restrained selection and border treatment so secondary UI stays calm and does not compete with code.
- Accent colors are reserved for meaningful states like links, cursor, active items, search, and warnings.
- Explicit Modern UI and Agents surfaces with clearer floating-panel separation and visible keyboard focus states.
- Consistent light, warm light, dark, and Proof variants.
- Proof uses a unified paper background across the editor, side bar, and terminal, with green primary buttons and neutral selections.
- In Proof, Vue templates and React JSX and TSX use the same colors for components, native tags, attributes, and quoted values. Dynamic bindings retain their JavaScript or TypeScript highlighting.

---

## 🚀 Installation

1. Open **Visual Studio Code**.
2. Open the **Extensions** panel (`Ctrl+Shift+X` or `Cmd+Shift+X`).
3. Search for **`Absolutely Theme`**.
4. Click **Install**.
5. Press `Ctrl+K Ctrl+T` (or `Cmd+K Cmd+T` on macOS) and select your preferred variant from the dropdown menu.

---

## 🛠 Customization & Tips

### Enable Semantic Highlighting

For the best visual experience, make sure semantic highlighting is enabled in your settings:

```json
"editor.semanticHighlighting.enabled": true
```

### Font Recommendations

This theme pairs beautifully with clean monospaced fonts that support ligatures. We recommend:

- [Fira Code](https://github.com/tonsky/FiraCode)
- [JetBrains Mono](https://www.jetbrains.com/lp/mono/)
- [Operator Mono](https://www.typography.com/fonts/operator/styles)

Add this to your `settings.json` for a modern, distraction-free aesthetic:

```json
{
  "editor.lineHeight": 1.6,
  "editor.fontSize": 14,
  "editor.minimap.enabled": false,
  "editor.scrollbar.horizontal": "hidden",
  "workbench.startupEditor": "none"
}
```

### Modern UI Recommendations

VS Code 1.129 introduced an experimental modern workbench with floating, rounded panels. Absolutely Theme includes dedicated surface, border, input, badge, and status colors for this layout.

Absolutely Theme requires VS Code 1.129 or later. Newer color settings take effect in versions that support them.

For a compact horizontal layout:

```json
{
  "workbench.experimental.modernUI": true,
  "workbench.activityBar.location": "top",
  "workbench.activityBar.autoHide": false,
  "workbench.shadows": false,
  "window.customTitleBarVisibility": "auto",
  "window.controlsStyle": "custom",
  "window.commandCenter": true,
  "workbench.layoutControl.enabled": true,
  "workbench.layoutControl.type": "toggles"
}
```

On Windows, VS Code 1.130 defaults to native window controls. Their background can follow the system surface instead of the theme title bar, leaving a mismatched block around the minimize, maximize, and close buttons. Set `window.controlsStyle` to `custom` so the controls use the theme title bar colors.

If you prefer the traditional vertical Activity Bar, use its compact size instead:

```json
{
  "workbench.activityBar.location": "default",
  "workbench.activityBar.compact": true
}
```

`workbench.activityBar.compact` only affects the vertical Activity Bar. Modern UI is still experimental, so its layout may change in future VS Code releases.

In VS Code 1.143, the `connected` editor tab style reads active background overrides from color customizations. Absolutely Theme supplies theme-scoped defaults for these colors so both `connected` and `pill` show the current tab against the unified editor background. Your own color customizations can override these defaults.

With [VS Code 1.147 or later](https://code.visualstudio.com/updates/v1_147#_customize-panel-corners-and-spacing), `workbench.experimental.modernUIEditorTabStyle` also controls horizontal side bar and panel tabs. Choose `connected` for tabs that join the panel or `pill` for separate rounded tabs.

For Proof, try a 6 px corner radius and keep the default panel spacing. Add this optional setting to your user settings. It applies across themes with Modern UI enabled and leaves individual tab corners unchanged.

```json
{
  "workbench.sizeCustomizations": {
    "panels.cornerRadius": 6
  }
}
```

You can override the radius for individual areas with `primarySideBar.cornerRadius`, `secondarySideBar.cornerRadius`, `editorArea.cornerRadius`, `toolsPanel.cornerRadius`, `activityBar.cornerRadius`, and `agentsWindow.chatPanels.cornerRadius` inside `workbench.sizeCustomizations`.

### Override Colors

Want to tweak the background or another specific color? You can override any theme color in your user settings:

```json
"workbench.colorCustomizations": {
  "[Absolutely Dark]": {
    "editor.background": "#1E1E1C"
  }
}
```

---

## Publishing

Pushing a stable version tag such as `v0.2.11` runs `.github/workflows/publish.yml`: it validates the version and theme JSON, packages the extension, saves the VSIX as a GitHub Actions artifact, and publishes that same package to the VS Code Marketplace.

The Marketplace publisher `yulin96` must have a Trusted Publishing policy for repository `yulin96/vscode-absolutely-theme` and workflow `publish.yml`, with no environment specified. Publishing uses OIDC; no PAT secret is required.

For each release, update `package.json` and `CHANGELOG.md`, commit the changes (including the workflow for the first release), then push a tag matching the manifest version:

```powershell
# Example: package.json version is 0.2.11
git tag v0.2.11
git push origin main
git push origin v0.2.11
```

The workflow rejects mismatched tags and prerelease tags. `.vscodeignore` excludes development files and old VSIX packages. Download the packaged VSIX from the workflow run's artifacts; this workflow does not create a GitHub Release. Use a new version for each Marketplace update.

---

## 📄 License & Credits

This project is licensed under the [MIT License](LICENSE).

Developed and designed with ❤️ by [yulin96](https://github.com/yulin96).
