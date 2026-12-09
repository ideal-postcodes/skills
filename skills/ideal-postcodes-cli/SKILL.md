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
  source: https://github.com/ideal-postcodes/skills
  envVars:
    - name: IDPC_API_KEY
      required: true
      description: Ideal Postcodes API key
    - name: IDPC_USER_TOKEN
      required: false
      description: Required for private key endpoints (details, usage, logs, configs)
    - name: IDPC_CONFIG_DIR
      required: false
      description: Directory holding credentials.json, ahead of XDG_CONFIG_HOME and the default
references:
  - auth.md
  - keys.md
  - cleanse.md
  - email.md
  - phone.md
  - postcode.md
  - find.md
  - doctor.md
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
- Use env vars or flags. Never run `idpc auth login` without flags: it prompts. To save a key for the user, run `idpc auth login --api-key <k>`, which writes the credentials file without prompting.

## Authentication

Two credentials: `api_key` (required) and `user_token` (required for `/keys/*` reads, configs, updates). Resolution precedence — per credential:

| Priority | Source |
|---|---|
| 1 (highest) | `--api-key <k>` / `--user-token <t>` |
| 2 | `IDPC_API_KEY` / `IDPC_USER_TOKEN` env var |
| 3 (lowest) | `credentials.json` in `$IDPC_CONFIG_DIR`, else `~/.config/ideal-postcodes/` (written by `idpc auth login`) |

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
| `idpc keys` | `get`, `context`, `details`, `datasets {update}`, `update`, `usage`, `logs`, `configs {list,get,create,update,delete}` |
| `idpc cleanse` | Cleanse one address, a file, stdin, or a CSV column (`--column`) |
| `idpc email` | Validate one email, a file, or stdin |
| `idpc phone` | Validate one phone number, a file, or stdin |
| `idpc postcode` | List every address at a postcode (see `postcode.md`) |
| `idpc find` / `resolve` | Autocomplete with `--filter`, `--bias` and `--limit`, then resolve a suggestion id to a full address (paired; see `find.md`) |
| `idpc doctor` | Check the environment, connectivity and whether the key works. First stop for a failing key (see `doctor.md`) |

Read the matching reference file for flags and example output.

## Error Codes

Every error is `{"error":{"code","message","details"}}` with exit `1`. An error from the API carries its HTTP status and API code in `details.status` and `details.api_code`; the [error codes guide](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes) lists the API codes.

| `code` | Cause | Next step |
|---|---|---|
| `missing_api_key` | No API key in a flag, the environment or the credentials file | Set `IDPC_API_KEY` or pass `--api-key` |
| `missing_user_token` | The command needs a user token and none is set | Set `IDPC_USER_TOKEN` or pass `--user-token` |
| `missing_argument` | A required argument is absent | Read `idpc <command> --help` |
| `invalid_input` | A flag value, option or request the CLI or API rejected | `message` names the fault; `details.allowed` lists accepted values where there is a fixed set |
| `auth_failed` | HTTP 401. A lookup with a key the API does not recognise returns API code `4010` | Run `idpc doctor` |
| `forbidden` | HTTP 403. The key or token may not do this | Check the key's permissions |
| `not_found` | HTTP 404. `keys get` and `auth whoami` return API code `4042` for a key that does not exist | Check the key or the id |
| `rate_limited` | HTTP 429 | Back off, then retry |
| `server_error` | HTTP 5xx | Retry |
| `network_error` | The request got no response or timed out | Check the connection, then run `idpc doctor` |
| `write_failed` | The credentials file could not be written | Check the directory's permissions |
| `unexpected_error` | Anything else | Report it with the command and output |

One bad key gives two codes: `not_found` from the key commands and `auth_failed` from lookups. `idpc doctor` reports both cases as `Key not found`.

## Common Pitfalls

- **`user_token` is separate from `api_key`.** `keys details`, `keys usage`, `keys logs`, `keys update`, and all `configs` writes require both.
- **`cleanse`, `email`, `phone`, `postcode` and `resolve` cost paid lookups.** An unknown postcode costs nothing. `find` spends no lookup, but keys that autocomplete repeatedly without resolving are rate limited, then suspended: narrow with `--filter` rather than firing many queries.
- **Test `email` and `phone` for free.** The test values `test@iddqd.org` and `+447700900000` return a fixed result at no cost; use them to check an integration.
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
idpc email "test@iddqd.org"
idpc phone "+447700900000" --carrier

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
