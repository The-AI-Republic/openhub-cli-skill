---
name: openhub-cli
description: Install, authenticate, and operate the OpenHub CLI to discover, install, inspect, and call OpenHub app tools or configure OpenHub model routing. Use when an agent needs to run `openhub`, work with the OpenHub app catalog, inspect an app's live JSON schema, invoke connected services through OpenHub, troubleshoot OpenHub CLI authentication, or guide a user through OpenHub CLI setup.
---

# OpenHub CLI

Use the CLI's discovery flow instead of relying on prior knowledge of provider tools. App IDs identify catalog entries, app slugs identify installed apps, and each callable tool supplies its own authoritative JSON schema.

## Follow the safe workflow

1. Verify availability with `openhub --version`. If the command is missing, install it using the platform instructions in [references/commands.md](references/commands.md), then verify it again.
2. Authenticate interactively with `openhub login`. In a headless terminal use `openhub login --no-browser`, show the authorization URL and code to the user, and wait for them to complete authorization.
3. Use JSON output for programmatic work: place `--output json` before the subcommand, such as `openhub --output json app list`.
4. Discover before acting:
   - Search with `openhub --output json app search "<capability>" --limit 25`.
   - Inspect a result with `openhub --output json app get <app-id>`.
   - Install only the selected stable app ID with `openhub --output json app install <app-id>`.
   - If the response requires an OAuth connection, give the returned connection action or URL to the user. Do not claim the app is callable until its connection is ready.
5. Inspect installed tools with `openhub --output json app tools <app-slug>`. Treat the returned `inputSchema` as authoritative.
6. Invoke the selected tool with its complete argument object:

   ```sh
   openhub --output json app call <app-slug> <tool-name> \
     --json-file <arguments.json>
   ```

7. Parse the structured result, report the outcome, and preserve any IDs, cursors, warnings, or follow-up actions returned by the tool.

## Protect credentials and side effects

- Prefer browser login and the operating-system credential vault. Never print, persist, or repeat an API key in chat, logs, command output, or committed files.
- For headless automation, accept `OPENHUB_API_KEY` from an existing secret-bearing environment. Do not place a secret in the `--api-key` command-line argument or construct shell commands that echo it.
- Treat `openhub auth-token` as an internal credential-helper command. Do not invoke it to inspect or retrieve credentials.
- Inspect schemas immediately before calls. Do not invent provider arguments from memory or assume two apps share a request shape.
- Before a write, summarize the target and effect unless the user's request already authorizes that exact action.
- Supply `--idempotency-key <stable-key>` for create, update, send, charge, delete, or other retry-sensitive calls. Reuse the same key when retrying the same logical operation; use a new key for a new operation.
- Retry read-only calls after transient network failures. Retry a mutating call only when its outcome is unknown and the same idempotency key is available.
- Use `--json-file` for complex or sensitive argument objects so shell quoting does not corrupt them. Remove temporary argument files containing sensitive data when the task is complete and doing so is within scope.

## Resolve tools precisely

- Use the stable `appId` returned by `app search` for `app get` and `app install`.
- Use the installed app `slug` returned by `app list` for `app tools` and `app call`.
- Prefer a short tool name only when one installed connection matches. If multiple connections exist, pass the complete name returned by `app tools`, such as `openhub_app_gmail_conn_work-a1b2c3_tool_search_messages`.
- Fetch one or more full schemas directly with `openhub --output json app schema <full-tool-name> [...]` when starting from names obtained elsewhere. At most 25 names are accepted per request.
- Continue catalog searches with the exact returned cursor: `openhub --output json app search --cursor <cursor>`.

## Recover deliberately

- If `openhub` is missing after installation, inspect the install directory and `PATH`; do not repeatedly rerun a remote installer.
- On an authentication error, run `openhub login` again. Use `openhub logout --local-only` only when explicitly asked to forget the local credential without revoking the server-side key.
- If installation is disallowed, report the catalog policy and the suggested manual action from `app get`; do not bypass it.
- If a connection is incomplete, stop tool invocation and surface the connection step.
- If a short tool name is ambiguous, rerun `app tools` and use the returned fully namespaced name.
- If arguments fail validation, reread the returned schema, correct only the invalid fields, and do not guess undocumented values.
- Use `openhub tui` only for interactive configuration of OpenHub model routing for supported local coding agents. It is separate from CLI app authentication and app invocation.

Read [references/commands.md](references/commands.md) for installation variants, global options, command shapes, and examples.
