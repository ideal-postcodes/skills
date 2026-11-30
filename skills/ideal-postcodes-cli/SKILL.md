---
name: ideal-postcodes-cli
description: >
  Drive api.ideal-postcodes.co.uk from the terminal — manage API keys
  (balance, usage, allowed-URL configs, lookup logs), cleanse messy addresses,
  list the addresses at a postcode, validate email addresses and phone
  numbers, and find specific addresses from partial queries via the `idpc` CLI.
  Use when the user wants to inspect or update an Ideal Postcodes account,
  cleanse addresses in bulk, list a postcode, validate emails or phone
  numbers, or pin down a specific address from a partial query. Always load this skill before running
  `idpc` — it defines the
  non-interactive flag contract and output shape that keep agent runs
  deterministic.
license: SEE LICENSE IN LICENSE
metadata:
  author: ideal-postcodes
  source: https://github.com/ideal-postcodes/atlas/tree/main/packages/cli-ideal
  envVars:
    - name: IDPC_API_KEY
      required: true
      description: Ideal Postcodes API key
    - name: IDPC_USER_TOKEN
      required: false
      description: Required for private key endpoints (details, usage, logs, configs)
references:
  - auth.md
  - keys.md
  - cleanse.md
  - email.md
  - phone.md
  - postcode.md
  - find.md
---

# Ideal Postcodes CLI (`idpc`)

## Installation

Requires Node.js 22 or later.

```bash
npm install -g @ideal-postcodes/cli
idpc --version
```

## Agent Protocol

The CLI auto-detects non-TTY environments and emits JSON — no `--json` flag needed when piping or running headless.

**Rules for agents:**

- Supply ALL required flags. The CLI will NOT prompt when stdin is not a TTY.
- `-q / --quiet` suppresses any status output and implies `--json`.
- Exit `0` = success, `1` = error.
- Both success and error JSON go to **stdout** — parse it uniformly, then check for an `error` key and the exit code:
  ```json
  {"error":{"code":"...","message":"...","details":{...}}}
  ```
- Destructive commands (e.g. `keys configs delete`) require `--yes` in non-TTY.
- Use env vars or flags. Never rely on `idpc auth login` from an agent.

## Authentication

Two credentials: `api_key` (required) and `user_token` (required for `/keys/*` reads, configs, updates). Resolution precedence — per credential:

| Priority | Source |
|---|---|
| 1 (highest) | `--api-key <k>` / `--user-token <t>` |
| 2 | `IDPC_API_KEY` / `IDPC_USER_TOKEN` env var |
| 3 (lowest) | `~/.config/ideal-postcodes/credentials.json` (written by `idpc auth login`) |

Missing api_key → error code `missing_api_key`. Missing user_token on a command that needs it → `missing_user_token`.

## Global Flags

| Flag | Description |
|------|-------------|
| `--api-key <k>` | Override API key for this invocation |
| `--user-token <t>` | Override user token |
| `--json` | Force JSON (auto in non-TTY) |
| `-q, --quiet` | Suppress status, implies `--json` |
| `--base-url <url>` | Override API base (diagnostics only) |

## Available Commands

| Group | Subcommands |
|---|---|
| `idpc auth` | `login`, `logout`, `whoami` |
| `idpc keys` | `get`, `details`, `update`, `usage`, `logs`, `configs {list,get,create,update,delete}` |
| `idpc cleanse` | Cleanse one address, a file, or stdin |
| `idpc email` | Validate one email, a file, or stdin |
| `idpc phone` | Validate one phone number, a file, or stdin |
| `idpc postcode` | List every address at a postcode (see `postcode.md`) |
| `idpc find` / `resolve` | Autocomplete with `--filter`, `--bias` and `--limit`, then resolve a suggestion id to a full address (paired; see `find.md`) |
| `idpc doctor` | Env + connectivity check |

Read the matching reference file for flags and example output.

## Common Pitfalls

- **`user_token` is separate from `api_key`.** `keys details`, `keys usage`, `keys logs`, `keys update`, and all `configs` writes require both.
- **`cleanse`, `email`, `phone`, `postcode` and `resolve` cost paid lookups.** An unknown postcode costs nothing. `find` spends no lookup, but keys that autocomplete repeatedly without resolving are rate limited, then suspended: narrow with `--filter` rather than firing many queries.
- **To list a postcode, use `idpc postcode`, not `find`.** An unknown postcode exits `0` with `addresses: []` and the closest postcodes in `suggestions`.
- **`find` suggestions end at the outward code** (`BR8`). Filter with `--filter postcode=...` or `resolve` to pin the full postcode.
- **`--filter` / `--bias` keys are the API parameter names**, bias keys without `bias_`. An unknown key fails with `invalid_input` and lists the allowed keys in `details.allowed`.
- **`cleanse` / `email` / `phone` batch mode emits CSV** unless `--json` is passed; a single query always emits JSON.
- **Parse errors are JSON.** A missing argument (`idpc find` with no query) returns `missing_argument`; an unknown option or command returns `invalid_input`.
- **`keys logs` emits raw CSV**, not JSON, and rejects `--json` / `-q` with `invalid_input`. Redirect to a file or pipe into your CSV tooling.
- **Credentials file is `0600`.** If your umask is unusual, `idpc auth login` may fail with `write_failed`.

## Quick Examples

```bash
# Cleanse one address (JSON to stdout)
idpc cleanse "10 downing street, london"

# Batch cleanse
cat addresses.txt | idpc cleanse --stdin

# Validate an email or phone number
idpc email "support@example.com"
idpc phone "+442071128019" --carrier

# Batch validate emails to a CSV
cat emails.txt | idpc email --stdin > emails.csv

# List the addresses at a postcode
idpc postcode "BR8 7RE"

# Find a specific address within a postcode and resolve it
ID=$(idpc find "9 malyons" --filter postcode=BR87RE | jq -r '.suggestions[0].id')
idpc resolve "$ID"

# Search an area, favouring one town
idpc find "high street" --filter postcode_area=BR --bias post_town=Swanley --limit 20

# Inspect a key
idpc keys details

# Add an allowed URL
idpc keys configs update web --allowed-urls https://example.com,https://www.example.com
```

## Full documentation

The full Ideal Postcodes documentation — every guide, API reference, and integration — is available as a single file at [llms.txt](https://docs.ideal-postcodes.co.uk/llms.txt). Point your agent there for anything this skill doesn't cover.

The CLI has no command for address search (`/addresses`), UDPRN or UMPRN lookups, or place search. The `ideal-postcodes-api-integration` skill covers calling the API directly.

An agent that needs address, email or phone lookups while it works, rather than a shell command, can connect to the MCP server at `https://api.ideal-postcodes.co.uk/mcp` instead. The `ideal-postcodes-api-integration` skill covers it, as does <https://docs.ideal-postcodes.co.uk/docs/guides/mcp>.
