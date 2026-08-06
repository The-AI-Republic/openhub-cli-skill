# OpenHub CLI command reference

## Contents

- [Install](#install)
- [Authenticate](#authenticate)
- [Global options](#global-options)
- [Discover and install apps](#discover-and-install-apps)
- [Inspect and call tools](#inspect-and-call-tools)
- [Manage local AI routing](#manage-local-ai-routing)
- [Environment variables](#environment-variables)

## Install

Linux x86-64/ARM64 and macOS Intel/Apple Silicon:

```sh
curl -fsSL https://raw.githubusercontent.com/The-AI-Republic/openhub/main/cli/install.sh | sh
```

Windows x86-64 from PowerShell:

```powershell
irm https://raw.githubusercontent.com/The-AI-Republic/openhub/main/cli/install.ps1 | iex
```

The wrappers select the newest stable `openhub-cli-v*` release, install the matching platform artifact, and start browser authorization. Use `OPENHUB_SKIP_LOGIN=1` to install without signing in. Pin a release with `OPENHUB_VERSION=0.1.0`; override the destination with `OPENHUB_CLI_INSTALL_DIR`.

The repository and its release artifacts must be accessible to the current user. If GitHub returns 404 or 403, report the access requirement rather than requesting or embedding a personal access token.

When working inside an authorized OpenHub source checkout, build from source with:

```sh
cargo install --path cli
```

Always verify the result:

```sh
openhub --version
openhub --help
```

## Authenticate

Standard browser flow:

```sh
openhub login
```

Headless or alternate deployment:

```sh
openhub --gateway-url https://gateway.example.com login \
  --hub-url https://hub.example.com \
  --no-browser
```

Revoke the saved CLI/apps key and remove it locally:

```sh
openhub logout
```

Forget only the local copy, leaving the remote key active:

```sh
openhub logout --local-only
```

## Global options

Global options may be placed before a subcommand:

```text
--gateway-url <URL>        Gateway base URL, /mcp endpoint, or /v1 API base
--api-key <KEY>            App-scoped key; prefer a saved login or environment secret
--timeout-seconds <1-3600> Request timeout; default 30
--output <text|json>       Output format; default text
```

Prefer `--output json` for automation. `--raw` belongs to `app call` and conflicts with JSON output.

## Discover and install apps

Browse or search the catalog:

```sh
openhub --output json app search
openhub --output json app search "send email" --limit 25
openhub --output json app search --cursor <next-cursor>
```

Inspect a stable catalog app ID:

```sh
openhub --output json app get <app-id>
```

List installed apps and their connection state:

```sh
openhub --output json app list
```

Install an agent-installable catalog app:

```sh
openhub --output json app install <app-id>
```

`app install` can return a browser connection step rather than a callable connection. Follow the response instead of assuming success.

The aliases `search-apps`, `get-app`, `list-installed`, `get-tool-schema`, and `install-app` are also accepted, but canonical command names are preferred in generated instructions.

## Inspect and call tools

List an installed app's callable tools with hydrated schemas:

```sh
openhub --output json app tools <app-slug>
```

Fetch authoritative schemas for up to 25 complete tool names:

```sh
openhub --output json app schema \
  openhub_app_gmail_tool_search_messages \
  openhub_app_gmail_tool_get_message
```

Call with a JSON object:

```sh
openhub --output json app call gmail search_messages \
  --json '{"query":"from:customer@example.com newer_than:7d","limit":10}'
```

Prefer a file for complex objects:

```sh
openhub --output json app call hubspot create_contact \
  --json-file request.json \
  --idempotency-key create-contact-<stable-operation-id>
```

For simple non-secret values, repeat `--param`:

```sh
openhub --output json app call gmail search_messages \
  --param query=invoice \
  --param limit=10
```

Each `--param KEY=VALUE` value is decoded as JSON when possible and otherwise treated as a string. A repeated key's last value wins. `--json` and `--json-file` are mutually exclusive; either may be combined with `--param`, whose values override matching keys.

When an app has multiple connections, use the full tool name returned by `app tools`:

```sh
openhub --output json app call gmail \
  openhub_app_gmail_conn_work-a1b2c3_tool_search_messages \
  --param query=invoice
```

## Manage local AI routing

Launch the interactive terminal UI:

```sh
openhub tui
```

Use `openhub tui --no-browser` when authorization links must be printed instead of opened. The TUI manages separate, agent-scoped credentials and local model-routing configuration; `openhub login` manages the CLI/apps credential. Do not substitute one for the other.

## Environment variables

```text
OPENHUB_API_KEY           Existing app-scoped key for headless CLI automation
OPENHUB_GATEWAY_URL       Gateway base URL, /mcp endpoint, or /v1 API base
OPENHUB_HUB_URL           Website origin used for login and TUI authorization
OPENHUB_TIMEOUT_SECONDS   Request timeout from 1 through 3600 seconds
OPENHUB_OUTPUT            text or json
OPENHUB_SKIP_LOGIN        Skip login in the platform installer wrapper
OPENHUB_VERSION           Release version selected by the installer wrapper
OPENHUB_CLI_INSTALL_DIR   Installer destination
OPENHUB_DOWNLOAD_ROOT     Approved mirror containing installer and archives
```

Never print environment values that may contain credentials.
