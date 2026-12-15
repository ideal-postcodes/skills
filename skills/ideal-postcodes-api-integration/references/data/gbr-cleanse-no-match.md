# No Address Match

Returned only when the input is too short to search or the search finds no candidate. Free. Weak input usually returns an Address Match with low scores instead.

**Schema name:** `GbrCleanseNoMatch`

## Fields

| Field | Required | Type | Description | Example |
|---|---|---|---|---|
| `query` | yes | string | Always an empty string on a no-match |  |
| `match` | yes | `null` | Always null. The input was too short to search or the search found no candidate |  |
| `count` | yes | `0` | Always 0 |  |
| `fit` | yes | `0` | Always 0 |  |
| `confidence` | yes | `0` | Always 0 |  |
| `organisation_match` | yes | `NO_MATCH` | Always NO_MATCH |  |
| `premise_match` | yes | `NO_MATCH` | Always NO_MATCH |  |
| `postcode_match` | yes | `NO_MATCH` | Always NO_MATCH |  |
| `thoroughfare_match` | yes | `NO_MATCH` | Always NO_MATCH |  |
| `locality_match` | yes | `NO_MATCH` | Always NO_MATCH |  |
| `post_town_match` | yes | `NO_MATCH` | Always NO_MATCH |  |

## Used By

- [AddressCleanse](../endpoints/address-cleanse.md)
