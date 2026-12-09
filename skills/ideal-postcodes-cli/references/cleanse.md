# idpc cleanse

Clean messy address strings with `POST /cleanse/addresses`. Requires `api_key`. Each input counts as a paid lookup.

## Usage

```
idpc cleanse [options] [query]
idpc cleanse --file input.txt
idpc cleanse --stdin
idpc cleanse --file orders.csv --column address
```

| Flag | Description |
|---|---|
| `-f, --file <path>` | Read one address per line |
| `--stdin` | Read one address per line from stdin |
| `-o, --out <path>` | Write CSV to a file (batch mode only) |
| `--column <name>` | Read `--file` or `--stdin` as CSV with a header row, taking each address from this column |
| `--context <iso3>` | ISO-3 country hint (GBR, USA, …) |

Exactly one of: `[query]`, `--file`, `--stdin`. Requests are tagged `cli`.

## Output

**Single input** (always JSON). `response.result` is one object, not an array. Trimmed output:

```json
{
  "query": "9 malyons rd, swanley br8 7re",
  "response": {
    "result": {
      "query": "9 malyons rd, swanley br8 7re",
      "count": 1,
      "fit": 0.91304348,
      "confidence": 0.94545455,
      "organisation_match": "NA",
      "premise_match": "FULL",
      "postcode_match": "FULL",
      "thoroughfare_match": "PARTIAL",
      "locality_match": "FULL",
      "post_town_match": "FULL",
      "match": {
        "line_1": "9 Malyons Road",
        "line_2": "Hextable",
        "line_3": "",
        "post_town": "Swanley",
        "postcode": "BR8 7RE",
        "udprn": 2670849,
        "uprn": "50002012147",
        "id": "paf_2670849",
        "country_iso": "GBR"
      }
    },
    "code": 2000,
    "message": "Success"
  }
}
```

| Field | Meaning |
|---|---|
| `match` | The closest address, in full. `null` when nothing matched |
| `count` | Addresses that matched the input, 0 to 10. `match` is the closest |
| `confidence` | 0 to 1. `1` is a full match, `0` means no element matched completely |
| `fit` | 0 to 1. Compares only the elements present in the input, so a partial address can score `1` |
| `*_match` | One indicator each for organisation, premise, postcode, thoroughfare, locality and post town |

Match indicators:

| Value | Meaning |
|---|---|
| `FULL` | Exact match |
| `PARTIAL` | Close but not exact |
| `INCORRECT` | The input and the matched address disagree |
| `MISSING` | The input lacks this element and the matched address has it. An element the API does not recognise also reports `MISSING`: an unknown postcode such as `BR8 9ZZ` does |
| `NA` | The matched address does not use this element |

**Multiple inputs** (file or stdin) emit CSV by default; pass `--json` for the `{ count, results: [{ query, response }] }` shape. Rows keep the order of the input. With `--column`, each CSV row starts with the input's other columns, in their order, and each JSON result carries them as `input`, so no join is needed. A blank address cell returns `Error: Empty query` and spends no lookup. CSV columns:

```
query,status,full_address,confidence,fit,line_1,line_2,line_3,post_town,postcode,postcode_match,premise_match,thoroughfare_match,locality_match,post_town_match,organisation_match,latitude,longitude,uprn,udprn,id,language,country_iso,country_iso_2,organisation_name,department_name,po_box,premise,building_name,building_number,sub_building_name,county
```

The CSV follows RFC 4180: fields with commas or quotes are quoted, and every row ends in CRLF (`\r\n`), which Excel expects. Line tools such as `cut`, `awk` and `grep` see the `\r` at the end of the last field, so strip it first (`tr -d '\r'`) or read the file with a CSV parser.

A row that fails its lookup doesn't abort the batch: in CSV its `status` becomes `Error: <message>`; in JSON its entry is `{ query, error: { code, message } }`. The batch still exits `0`. Auth/permission failures (`auth_failed`, `forbidden`) are the exception: they abort the whole run.

## Unmatched addresses

An address that does not match is not an error. The response is still code `2000` and the row's `status` is `Success`, and the API often returns its nearest guess. `asdf qwerty` returns a real address in `match` with `confidence` 0, `fit` 0 and every indicator `MISSING`.

`confidence` alone does not separate a wrong guess from a right partial match. These rows come from one live run:

| Input | Match | `confidence` | `fit` | `premise_match` | `thoroughfare_match` | `postcode_match` |
|---|---|---|---|---|---|---|
| `742 Evergreen Terrace, Springfield, BR8 9ZZ` (fabricated) | Evergreens, Chelmsford CM1 6TA | 0.26 | 0.56 | `MISSING` | `MISSING` | `MISSING` |
| `9 Malyons Road` | 9 Malyons Road, Swanley BR8 7RE | 0.45 | 1 | `FULL` | `FULL` | `MISSING` |
| `9 Malyons Road, Swanley, BR8 7RE` | 9 Malyons Road, Swanley BR8 7RE | 1 | 1 | `FULL` | `FULL` | `FULL` |

The partial match scores low `confidence` because the input omits the town and postcode, yet `fit` is `1`: every element it gave agrees. The fabricated address has a postcode, but `postcode_match` is `MISSING` because the postcode does not exist, and neither its premise nor its street matched.

Classify each row from `fit` and the indicators, not from `confidence`:

1. Unmatched: `match` is `null`, or `confidence` is `0`.
2. Suspect: `fit` is below `1`, or `premise_match` or `thoroughfare_match` is not `FULL`, or the input had a postcode and `postcode_match` is `MISSING`. Review these by hand.
3. Matched: everything else. Sort by `confidence` to see which matched rows rest on the least input.

There is no absolute `confidence` threshold. Tune the rule on a sample of your own rows.

## Agent patterns

```bash
# Single: the matched address
idpc cleanse "9 malyons rd, swanley br8 7re" | jq .response.result.match

# Batch to CSV
cat messy.txt | idpc cleanse --stdin > clean.csv

# CSV in, CSV out: order_id and other columns come first in each row
idpc cleanse --file orders.csv --column address --out clean.csv

# Batch to JSON, keep confident matches
cat messy.txt | idpc cleanse --stdin --json \
  | jq '[.results[] | select(.response.result.confidence >= 0.9)]'
```

## Error codes

- `missing_argument`: no `[query]`, `--file` or `--stdin` supplied
- `auth_failed`: invalid key, or key lacks paid cleanse permission
- `rate_limited`: 30 req/sec per IP, so back off
- `invalid_input`: malformed body rejected by the API
