# Address Match

**Schema name:** `GbrCleanseMatch`

## Fields

| Field | Required | Type | Description | Example |
|---|---|---|---|---|
| `query` | yes | string | The address searched, which is your query with any `postcode`, `post_town` or `county` from the request appended |  |
| `match` | yes | [Address](./address.md) | The nearest address. Weak or nonsense input still returns one, so check `confidence` and `fit` before using it |  |
| `count` | yes | integer | The number of candidate addresses the search considered, up to 10. Cleanse returns the closest one. |  |
| `fit` | yes | number | The share of your input found in the matched address, from 0 to 1. Words the address does not explain lower it, so a wrong address scores a low fit. Elements you leave out do not lower it. Read it alongside `confidence`: a correct address given with little detail and a wrong address can have similar confidence, but the wrong one has the lower fit. |  |
| `confidence` | yes | number | The share of the matched address that your input confirms, from 0 to 1. Each incorrect, missing or misspelt element lowers it, so an input without a postcode or post town scores lower even when the address is right. It is also lowered when another address matches the input nearly as well. 0 means no element of the matched address appears in the input: the address is a guess, but it is still returned and still costs a lookup. |  |
| `organisation_match` | yes | `FULL` \| `PARTIAL` \| `INCORRECT` \| `MISSING` \| `NA` | How closely the organisation of the matched address appears in the input. FULL: appears in the input in full. PARTIAL: appears with small differences, such as an abbreviation or a typo. INCORRECT: only a trace appears in the input. MISSING: does not appear in the input. NA: the matched address has no such element. |  |
| `premise_match` | yes | `FULL` \| `PARTIAL` \| `INCORRECT` \| `MISSING` \| `NA` | How closely the premise of the matched address appears in the input. FULL: appears in the input in full. PARTIAL: appears with small differences, such as an abbreviation or a typo. INCORRECT: only a trace appears in the input. MISSING: does not appear in the input. NA: the matched address has no such element. |  |
| `postcode_match` | yes | `FULL` \| `PARTIAL` \| `INCORRECT` \| `MISSING` \| `NA` | How closely the postcode of the matched address appears in the input. FULL: appears in the input in full. PARTIAL: appears with small differences, such as an abbreviation or a typo. INCORRECT: only a trace appears in the input. MISSING: does not appear in the input. NA: the matched address has no such element. |  |
| `thoroughfare_match` | yes | `FULL` \| `PARTIAL` \| `INCORRECT` \| `MISSING` \| `NA` | How closely the street of the matched address appears in the input. FULL: appears in the input in full. PARTIAL: appears with small differences, such as an abbreviation or a typo. INCORRECT: only a trace appears in the input. MISSING: does not appear in the input. NA: the matched address has no such element. |  |
| `locality_match` | yes | `FULL` \| `PARTIAL` \| `INCORRECT` \| `MISSING` \| `NA` | How closely the locality of the matched address appears in the input. FULL: appears in the input in full. PARTIAL: appears with small differences, such as an abbreviation or a typo. INCORRECT: only a trace appears in the input. MISSING: does not appear in the input. NA: the matched address has no such element. |  |
| `post_town_match` | yes | `FULL` \| `PARTIAL` \| `INCORRECT` \| `MISSING` \| `NA` | How closely the post town of the matched address appears in the input. FULL: appears in the input in full. PARTIAL: appears with small differences, such as an abbreviation or a typo. INCORRECT: only a trace appears in the input. MISSING: does not appear in the input. NA: the matched address has no such element. |  |

## Used By

- [AddressCleanse](../endpoints/address-cleanse.md)
