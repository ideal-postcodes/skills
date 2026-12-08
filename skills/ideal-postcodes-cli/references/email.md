# idpc email

Validate email addresses: `GET /emails`. Requires `api_key`. Each input counts as a paid lookup, except the test address `test@iddqd.org`, which always returns the response below at no cost.

## Usage

```
idpc email [options] [query]
idpc email --file input.txt
idpc email --stdin
```

| Flag | Description |
|---|---|
| `-f, --file <path>` | Read one email per line |
| `--stdin` | Read one email per line from stdin |
| `-o, --out <path>` | Write CSV to a file (batch mode only) |

Exactly one of: `[query]`, `--file`, `--stdin`. Requests are tagged `cli`.

## Output

**Single input** (always JSON):

```json
{
  "query": "test@iddqd.org",
  "response": {
    "result": {
      "result": "deliverable",
      "deliverable": true,
      "disposable": false,
      "free": false,
      "role": false,
      "catchall": false,
      "suggestions": []
    },
    "code": 2000,
    "message": "Success"
  }
}
```

`code` is `2000` and `message` is `Success` whenever the request succeeds, whatever the verdict. Read `result.result`, not `code`.

### Deciding valid

`result` is one of three values:

| `result` | Meaning | Billed |
|---|---|---|
| `deliverable` | The mailbox accepts mail | Yes |
| `not_deliverable` | The mailbox does not accept mail, the domain does not resolve or publishes no MX records | Yes, except the two domain failures |
| `unknown` | The API could not check the address. `deliverable`, `role`, `free`, `disposable` and `catchall` are `null` | No |

- Malformed input such as `not-an-email` is not an error: it returns `code: 2000` and `not_deliverable`.
- Treat `unknown` as unchecked, not invalid: retry later or accept the address.
- `suggestions` lists unvalidated corrections, for example a typo'd domain. Only the two domain failures fill it; every other response returns `[]`.
- `deliverable` alone decides delivery. `role` (`admin@`, `support@`), `catchall` (the domain accepts any mailbox, so `deliverable` proves little) and `disposable` (a throwaway service) are policy flags: decide whether to accept each for your use.

**Multiple inputs** (file or stdin) emit CSV by default; pass `--json` for the `{ count, results: [{ query, response }] }` shape. CSV columns:

```
query,status,result,deliverable,disposable,free,role,catchall,suggestions
```

The CSV follows RFC 4180: fields with commas or quotes are quoted, and every row ends in CRLF (`\r\n`), which Excel expects. Line tools such as `cut`, `awk` and `grep` see the `\r` at the end of the last field, so strip it first (`tr -d '\r'`) or read the file with a CSV parser.

A row that fails its lookup doesn't abort the batch: in CSV its `status` becomes `Error: <message>`; in JSON its entry is `{ query, error: { code, message } }`. The batch still exits `0`. Filter on `status` or the `error` key to find failures. Auth/permission failures (`auth_failed`, `forbidden`) are the exception: they abort the whole run since every row would fail identically.

## Agent patterns

```bash
# Single: is it deliverable?
idpc email "test@iddqd.org" | jq -r .response.result.result

# Batch to CSV
cat emails.txt | idpc email --stdin > emails.csv

# Batch as JSON
cat emails.txt | idpc email --stdin --json | jq '.results[] | select(.response.result.result != "deliverable")'
```

## Error codes

- `missing_argument`: no `[query]`, `--file` or `--stdin` supplied
- `auth_failed`: invalid key, or key lacks paid email validation permission
- `rate_limited`: back off and retry
- `invalid_input`: malformed request rejected by the API
