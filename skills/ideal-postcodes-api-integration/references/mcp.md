# MCP server

The API is a Model Context Protocol server at `https://api.ideal-postcodes.co.uk/mcp`. Connect an agent to it to give the model address, email and phone tools directly, with no integration code.

## When to use MCP, when to use HTTP

- **MCP** - a model needs to look up, find or verify an address, email or phone number while it works: a support agent checking a customer's address, a data-cleaning agent, an assistant filling a form.
- **HTTP** - you are writing application code that calls the API. Use the endpoints in [`endpoints/`](./endpoints/index.md), or an SDK.
- **Widget** - end users type an address into a web form. Use Address Finder or Postcode Lookup.

## Requirements

- **Protocol revision `2026-07-28` only.** The server is stateless: no `initialize` handshake, no `Mcp-Session-Id`. Clients that stop at `2025-11-25` or earlier are refused with JSON-RPC error `-32022`. Clients that connect, as of November 2026: Claude Code; Codex CLI with `[features] mcp_2026_07_28 = true`; the `@modelcontextprotocol/client` v2 library with `versionNegotiation: { mode: { pin: "2026-07-28" } }` (`mode: "auto"` falls back to the older handshake and is refused). Cursor and VS Code stop at `2025-11-25` and cannot connect
- **Bearer auth on every request**: `Authorization: Bearer ak_...`. A licensee sends its own key, `Bearer sl_...`. Never put the key in the URL
- **A backend key.** A key with Allowed URLs is a browser key and is refused on every tool call with `4011`. Create a key with no Allowed URLs for MCP
- **No OAuth.** The server publishes no OAuth or Protected Resource Metadata. Configure the key as a static header
- **No streaming.** Every response is a single JSON body

## Tools

| Tool | Mirrors | Use it for |
| --- | --- | --- |
| `cleanse_address` | `POST /v1/cleanse/addresses` | The primary address tool. Verify and correct one full address: one best match. Optional `postcode`, `post_town`, `county`, `country` |
| `suggest_address` | `GET /v1/autocomplete/addresses` | Speculative candidates for an address you are unsure of (partial, mistyped, corrupt `query`), each with an `id`. Optional `country`, `limit`, `postcode`, `dataset`, `near` and `filter` |
| `resolve_address` | `GET /v1/autocomplete/addresses/{id}/gbr` | The full address for a chosen suggestion `id`. Optional `remove_organisation` |
| `lookup_postcode` | `GET /v1/postcodes/{postcode}` | Addresses at a UK, Irish, Dutch or Singapore postcode, 100 per `page`. Returns suggestions when the postcode does not exist |
| `lookup_uprn` | `GET /v1/addresses?uprn=` | The UK postal address for a UPRN |
| `validate_email` | `GET /v1/emails` | Whether an email address can receive mail |
| `validate_phone` | `GET /v1/phone_numbers` | Whether a phone number is reachable, its formats, country and network. Optional `current_carrier` |

**Start with `cleanse_address`.** Given a full address to verify, cleanse it: it returns the one best match, corrected to its official form.

**Use `suggest_address` when you are not sure what the address is**: the text is partial, mistyped or likely corrupt. It returns several candidates to compare; narrow them with `filter`, `postcode` or `near`, and call it again as you refine the query. Pass the address text as given; do not tidy it first. Choose a candidate, or ask the user, then `resolve_address` it.

`filter` is an object of any other filter or bias `GET /v1/autocomplete/addresses` takes, by its REST name: `{"post_town": "london", "bias_thoroughfare": "high street"}`. A filter excludes non-matches; a `bias_` name only ranks matches first. Unsupported names for the country are ignored. Typed arguments win over the same name in `filter`. At most 10 entries, names matching `^[a-z0-9_]+$`, values up to 128 characters. See [`endpoints/find-address.md`](./endpoints/find-address.md) for the names.

The tool list is identical for every key. `tools/list` never refuses a valid key.

## Billing

Each tool runs the same key checks and billing as the endpoint it mirrors. `suggest_address` is free but needs a positive balance. `resolve_address` costs one lookup. An unfound postcode costs nothing. `BR8 7RE` is a free test postcode: real data, answered in full, never billed.

## Errors

- **Missing or unknown key** - HTTP `401`, JSON-RPC error `4010`. The only failure that fails the request
- **Protocol failures** - negative JSON-RPC codes: `-32022` unsupported protocol version, `-32020` `Mcp-Method`/`Mcp-Name` header does not match the body, `-32602` unknown tool or malformed `tools/call` params, `-32700` invalid JSON, `-32600` body too large (`413`) or not UTF-8 (`415`)
- **Invalid tool arguments** - a tool result with `isError: true` and `Input validation error: <field>: <issue>`. Fix the argument and call again
- **API refusals** - an ordinary tool result with `isError: true` and the API's own code: `4011` key restricted to Allowed URLs, `4013` sublicensed key without its licensee, `4020` no balance, `4291` limit reached. The full list is in [`error-codes.md`](./error-codes.md). Read the message and tell the user; do not retry
- **No match** - an ordinary result with no addresses, not an error

## Raw request

```bash
curl -s https://api.ideal-postcodes.co.uk/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H "Authorization: Bearer $IDEAL_POSTCODES_API_KEY" \
  -H 'MCP-Protocol-Version: 2026-07-28' \
  -H 'Mcp-Method: tools/call' \
  -H 'Mcp-Name: lookup_postcode' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "lookup_postcode",
      "arguments": { "postcode": "BR8 7RE" },
      "_meta": {
        "io.modelcontextprotocol/protocolVersion": "2026-07-28",
        "io.modelcontextprotocol/clientCapabilities": {}
      }
    }
  }'
```

Full guide: <https://docs.ideal-postcodes.co.uk/docs/guides/mcp>
