# Apiro

[![Latest Release](https://img.shields.io/github/v/release/flexitech-mm/apiro?display_name=tag&sort=semver)](https://github.com/flexitech-mm/apiro/releases/latest)
[![Documentation](https://img.shields.io/badge/docs-flexitech.publicvm.com-indigo)](https://flexitech.publicvm.com/apiro/docs)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-blue)](https://github.com/flexitech-mm/apiro/releases/latest)
[![Issues](https://img.shields.io/github/issues/flexitech-mm/apiro)](https://github.com/flexitech-mm/apiro/issues)

**Apiro** is a fast, local-first API workspace, visual scenario runner, and local HTTP mock server published by **Flexitech MM**.

> **About this repository:** This is the official public distribution repository for **Apiro Desktop** and **Apiro CLI** releases, checksums, and community issue tracking. Full documentation is available on the **[official Apiro website](https://flexitech.publicvm.com/apiro/docs)** (`https://flexitech.publicvm.com/apiro/docs`).

---

## Download & Install

Download the latest release for your platform from the **[Releases page](https://github.com/flexitech-mm/apiro/releases/latest)**:

| Platform | Artifact | Notes |
| --- | --- | --- |
| **Windows (x64)** | `Apiro-<version>-windows-x64.msi` / `.exe` | Native installer with bundled runtime |
| **macOS (Apple Silicon)** | `Apiro-<version>-macos-arm64.dmg` | Drag **Apiro** into `Applications` |
| **Linux (amd64)** | `Apiro-<version>-linux-amd64.deb` / `.rpm` | Debian/Ubuntu (`.deb`) and Fedora/RHEL (`.rpm`) |
| **Apiro CLI (Portable)** | `apiro-cli-<version>-<os>-<arch>.zip` / `.tar.gz` | Portable archive with bundled runtime (no Java required) |

### Verify Checksums

Every release includes a `SHA256SUMS.txt` file:

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

```powershell
# Windows (PowerShell)
Get-FileHash .\Apiro-1.0.1-windows-x64.msi -Algorithm SHA256
```

---

## Highlights

- **Local-First Workspaces & Environments:** Organize projects, folders, requests, and environments with live `${variable}` resolution previews and safe secret separation.
- **Rich Response Inspector:** Inspect JSON in Code or interactive Tree view, pin a baseline response, diff current vs. baseline (Unified or Side-by-Side), and compare historical runs.
- **Visual Scenarios:** Chain multi-step API workflows on an interactive diagram with variable extraction, assertions, and CSV/TSV datasets.
- **Built-In HTTP Mock Server:** Run local mock servers directly from Apiro Desktop or CLI with rule specificity, auth simulation, delay/failure rules, and live hit logs.
- **Interoperability:** Import and export `.apiro.json`, OpenAPI 3.x / Swagger 2.0, Postman Collection v2.1, and `cURL` commands—plus drag-and-drop project import.
- **Customizable UI:** Switch themes and icon packs or install custom theme plugins from `Settings → Plugins`. Build your own using the [Plugin Author Guide](docs/theme-author-guide.md), [sample plugin](docs/sample-plugin), [JSON schemas](docs/schemas), or browse ready-made plugins at [flexitech.publicvm.com/apiro/plugins](https://flexitech.publicvm.com/apiro/plugins).

---

## Quick Start (Desktop)

1. **Launch Apiro Desktop** after installing.
2. **Try the built-in sample project:** On the welcome screen, click **Load Sample Project** (or go to `Help → Load Sample Project`) to explore the bundled **Apiro Demo Store**.
3. **Take the 5-step Workspace Tour:** Open `Help → Workspace Tour` anytime for an interactive walkthrough of the request tree, environment switcher, response inspector, and quick settings.
4. **Send your first request:** Pick an active environment in the top bar (for example `dev`) and press `Ctrl+Enter` (`Cmd+Enter` on macOS) or click **Run**.
5. **Import existing collections:** Go to `File → Import Project…` (or drag and drop a `.apiro.json`, OpenAPI, or Postman file directly onto the Apiro window).

### Essential Keyboard Shortcuts

| Action | Windows / Linux | macOS |
| --- | --- | --- |
| Send active request | `Ctrl+Enter` | `Cmd+Enter` |
| Save changes | `Ctrl+S` | `Cmd+S` |
| Quick Search | `Ctrl+K` | `Cmd+K` |
| Command Palette | `Ctrl+Shift+P` | `Cmd+Shift+P` |
| Toggle Top/Bottom vs. Side-by-Side split | `Ctrl+Alt+L` | `Cmd+Option+L` |
| Toggle Requests sidebar | `Ctrl+\` | `Cmd+\` |
| View all keyboard shortcuts | `Ctrl+/` | `Cmd+/` |

---

## Quick Start (Apiro CLI)

Extract the portable CLI archive for your OS and run `apiro` (or `apiro.exe` on Windows):

```bash
# List available projects and requests
apiro projects
apiro list

# Send a saved request using an environment
apiro send <request> -e dev

# Export a request as a cURL command (secrets masked by default)
apiro show <request> --curl

# Run a multi-step scenario in CI (with optional JUnit/HTML reports)
apiro scenario list
apiro scenario run <scenario> -e dev

# Start the local HTTP mock server
apiro mock serve --port 8089 -e dev

# Import an OpenAPI, Postman, or Apiro manifest and check project health
apiro import <file-or-url>
apiro doctor

# See all commands and flags
apiro help
```

---

## Updates, Logs & Bug Reports

- **Checking for Updates:** Apiro checks this repository's Releases automatically (or anytime via `Help → Check for Updates…`).
- **Logs & Diagnostics:** Rolling log files are stored locally in `~/.apiro/logs/`. Open `Help → View Logs…` to inspect logs or click **Export Diagnostics (.zip)** to create a support bundle (tokens, passwords, and API keys are automatically redacted).
- **Report a Bug or Request a Feature:** Open a ticket on the **[Issues page](https://github.com/flexitech-mm/apiro/issues/new)** and attach your Apiro version (`Help → About Apiro`) and steps to reproduce.

---

Published by **Flexitech MM**.
