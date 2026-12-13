# Apiro

[![Latest Release](https://img.shields.io/github/v/release/flexitech-mm/apiro?display_name=tag&sort=semver)](https://github.com/flexitech-mm/apiro/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-blue)](https://github.com/flexitech-mm/apiro/releases/latest)
[![Issues](https://img.shields.io/github/issues/flexitech-mm/apiro)](https://github.com/flexitech-mm/apiro/issues)

Apiro is an API client from Flexitech MM that keeps your work on your own machine. You can send requests, chain them into visual scenarios and run a local HTTP mock server.

This is the public repository for Apiro Desktop and Apiro CLI. You'll find releases and checksums here, and you can report issues. Full documentation will go on the official Apiro website, which is still being built.

## Download and install

Get the latest version from the [Releases page](https://github.com/flexitech-mm/apiro/releases/latest).

| Platform | File | Notes |
| --- | --- | --- |
| Windows (x64) | `Apiro-<version>-windows-x64.msi` or `.exe` | Native installer, runtime included |
| macOS (Apple Silicon) | `Apiro-<version>-macos-arm64.dmg` | Drag Apiro into `Applications` |
| Linux (amd64) | `Apiro-<version>-linux-amd64.deb` or `.rpm` | `.deb` for Debian/Ubuntu, `.rpm` for Fedora/RHEL |
| Apiro CLI (portable) | `apiro-cli-<version>-<os>-<arch>.zip` or `.tar.gz` | Needs Java 17 or later on your `PATH` |

### Verify your download

Each release comes with a `SHA256SUMS.txt` file.

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

On Windows, get the file's hash and compare it with the matching line in `SHA256SUMS.txt`:

```powershell
# Windows (PowerShell)
Get-FileHash .\Apiro-1.0.0-windows-x64.msi -Algorithm SHA256
```

## What you can do with Apiro

- Organize projects, folders, requests and environments. `${variable}` values are previewed as you work, and secrets are kept separate.
- View JSON responses as code or as a tree. You can pin a response as a baseline, compare new ones against it (unified or side by side) and look back at earlier runs.
- Build multi-step API workflows on a diagram, with variable extraction, assertions and CSV/TSV datasets.
- Run mock servers from the desktop app or the CLI. They support rule specificity, simulated auth, delay and failure rules, and live hit logs.
- Import and export `.apiro.json`, OpenAPI 3.x / Swagger 2.0, Postman Collection v2.1 and cURL commands. You can also drag a project onto the window to import it.
- Switch themes and icon packs, or install your own theme plugins from `Settings → Plugins`.

## Getting started with the desktop app

1. Install and open Apiro Desktop.
2. To try it with sample data, click **Load Sample Project** on the welcome screen (or go to `Help → Load Sample Project`). This opens the Apiro Demo Store.
3. For a five-step walkthrough of the request tree, environment switcher, response inspector and quick settings, open `Help → Workspace Tour`.
4. Choose an environment in the top bar, such as `dev`, then click **Run** or press `Ctrl+Enter` (`Cmd+Enter` on macOS).
5. To bring in existing work, go to `File → Import Project…` or drop an `.apiro.json`, OpenAPI or Postman file onto the window.

### Keyboard shortcuts

| Action | Windows / Linux | macOS |
| --- | --- | --- |
| Send the active request | `Ctrl+Enter` | `Cmd+Enter` |
| Save changes | `Ctrl+S` | `Cmd+S` |
| Quick search | `Ctrl+K` | `Cmd+K` |
| Command palette | `Ctrl+Shift+P` | `Cmd+Shift+P` |
| Switch between top/bottom and side-by-side layout | `Ctrl+Alt+L` | `Cmd+Option+L` |
| Show or hide the Requests sidebar | `Ctrl+\` | `Cmd+\` |
| See all shortcuts | `Ctrl+/` | `Cmd+/` |

## Getting started with the CLI

Extract the archive for your OS and run `apiro` (`apiro.bat` on Windows).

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

## Updates, logs and bug reports

Apiro checks this repository for new releases automatically. You can also check yourself from `Help → Check for Updates…`.

Logs are stored on your computer in `~/.apiro/logs/`. To read them, open `Help → View Logs…`. **Export Diagnostics (.zip)** creates a support bundle with tokens, passwords and API keys redacted.

To report a bug or ask for a feature, [open an issue](https://github.com/flexitech-mm/apiro/issues/new). Include your Apiro version (from `Help → About Apiro`) and the steps to reproduce the problem.

---

Published by Flexitech MM.