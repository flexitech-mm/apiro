# Apiro Theme & Plugin Author Guide

Apiro plugins are declarative folders containing themes, icon packs, and font files. No code executes when loading a plugin, and any malformed plugin is isolated cleanly on the **Settings -> Plugins** page without interrupting application startup.

Browse ready-made themes, icon packs, and fonts at **[https://flexitech.publicvm.com/apiro/plugins](https://flexitech.publicvm.com/apiro/plugins)**.

## Installation Folder

Apiro scans this directory on startup and whenever you click **Reload** in **Settings -> Plugins**:

```text
~/.apiro/plugins/
```

Each plugin lives in its own subfolder:

```text
~/.apiro/plugins/acme.midnight/
  plugin.json
  themes/midnight.json
  icons/rounded.json
  fonts/FiraSans-Regular.ttf
```

## 1. Plugin Manifest (`plugin.json`)

```json
{
  "$schema": "../schemas/plugin.schema.json",
  "id": "acme.midnight",
  "name": "Midnight",
  "version": "1.0.0",
  "apiro": ">=1.0.0",
  "contributes": {
    "themes": [
      {
        "id": "midnight",
        "name": "Midnight",
        "base": "dark",
        "file": "themes/midnight.json"
      }
    ],
    "iconPacks": [
      {
        "id": "rounded",
        "name": "Rounded",
        "file": "icons/rounded.json"
      }
    ],
    "fonts": [
      {
        "family": "Fira Sans",
        "files": ["fonts/FiraSans-Regular.ttf"]
      }
    ]
  }
}
```

- Paths must stay inside the plugin directory (no absolute paths or `..` traversal).
- Built-in theme IDs (`light`, `dark`) and built-in icon pack ID (`default`) cannot be overridden.
- Required manifest fields are `id`, `name`, and `version`.

## 2. Theme Files (`themes/*.json`)

A theme inherits every key from its declared `base` (`"light"` or `"dark"`), so you only need to specify overrides.

- **`ui`**: JavaFX CSS color variables (`-fx-*`, `-app-*`, `-method-*`, `-dg-*`). Accepts hex (`#RRGGBB`, `#RRGGBBAA`), `rgb(...)`, `rgba(...)`, `transparent`, or another variable reference (such as `-fx-primary`).
- **`editor`**: Code editor syntax and chrome colors (`background`, `background-inset`, `foreground`, `token-keyword`, etc.). Must be color literals.
- **`fonts`**: Optional `"ui"` and `"mono"` font family names. Pair with `contributes.fonts` to bundle `.ttf` or `.otf` font files.
- **`iconPack`**: Optional icon pack ID applied when the Icon pack setting is set to **Theme default**.

When contributed through `plugin.json`, `id`, `name`, and `base` may be omitted from the theme JSON file.

## 3. Icon Packs (`icons/*.json`)

Icon packs override shapes from a 24x24 grid using a single SVG path string per key. Any icon omitted from a pack automatically falls back to Apiro's built-in `default` icon pack.

Available icon keys (38 total, listed in `docs/schemas/icon-pack.schema.json`):

`play`, `stop`, `plus`, `minus`, `search`, `folder`, `folder-open`, `folder-plus`, `edit`, `copy`, `refresh`, `trash`, `save`, `wrap`, `tree`, `history`, `globe`, `mock`, `settings`, `contrast`, `chevron-right`, `chevron-down`, `close`, `tune`, `check`, `filter`, `locate`, `expand-all`, `more`, `folder-badge-lock`, `folder-badge-user`, `folder-badge-cart`, `folder-badge-gear`, `folder-badge-pulse`, `folder-badge-file`, `sidebar`, `split-h`, `split-v`.

## 4. Packaging & Sharing (`.zip`)

Zip the plugin folder so `plugin.json` lives inside the plugin root folder (for example `acme.midnight/plugin.json`). Users can install it from **Settings -> Plugins -> Upload** using either a local `.zip` file or a direct URL.

## 5. Editor Autocomplete (JSON Schemas)

Reference the schemas in `docs/schemas/` via `$schema` to enable autocomplete and validation in VS Code or IntelliJ IDEA:

- `docs/schemas/plugin.schema.json`
- `docs/schemas/theme.schema.json`
- `docs/schemas/icon-pack.schema.json`
