# Find Address

**Endpoint:** `GET /autocomplete/addresses`

**Operation ID:** `FindAddress`

**Tags:** Address Search

Returns address suggestions for a partial address, ordered by relevance. Use it to power real-time address autofill.

To add address autocomplete to a form without calling this API directly, use [Address Finder](https://docs.ideal-postcodes.co.uk/docs/address-finder).

## API usage

Address autocomplete takes two requests:

1. Fetch address suggestions as the user types, with this request
2. Pass the `id` of the suggestion the user picks to Resolve Address for the complete address

## Context

`context` limits the search, usually to a single country. It defaults to `GBR`, and an unrecognised context falls back to that default. If your key is not licensed for the datasets covering the context, the request is rejected.

Querying a full postcode within a supported context returns the entire address list for that postcode.

## Query filters

Refine results with filter parameters. For example, a `postcode` filter of `sw1a2aa` restricts results to postcode `SW1A 2AA`.

UK filter values ignore case. Postcode and post town filters also ignore spaces, so `postcode` values `sw1a2aa` and `SW1A 2AA` are the same filter. Stripping spaces can change the meaning of a partial value: a `postcode_outward` of `TA1 2` is read as `TA12`, a different district. Send whole outward codes, sectors and postcodes.

For UK addresses, filter by town with `post_town` and by postcode with `postcode`, rather than `city` and `postal_code`.

To apply multiple terms to one filter, pass a comma-separated list. For example, a `postcode_outward` of `e1,e2,e3` combines the result sets for E1, E2 and E3. Unless otherwise specified, all filters support multiple terms.

Different filters combine with `AND` logic: `su_organisation_indicator` set to `Y` with `postcode_area` set to `n` returns small user organisations in the N postcode area only. The maximum is **8** filter terms.

The API does not check filter names or values:

- An unrecognised filter name is ignored, and results are returned as if it were absent
- A value that matches no address, such as a postcode that does not exist, returns an empty `hits` list with code `2000`

Neither returns an error or affects your lookup balance. Check parameter names against this reference, and treat an empty `hits` list after filtering as a possible bad value, not proof that no address exists.

## Address bias

Bias parameters carry the `bias_` prefix and favour addresses rather than restricting the set. For example, set `bias_postcode_area` to `SW,SE` to favour addresses in the `SW` and `SE` postcode areas.

A bias adds a fixed amount to the relevance of each matching address:

- It reorders addresses that match the query about equally well. For `downing street`, a `bias_post_town` of `Preston` brings the Preston addresses to the top
- It does not lift an address above others that match the query more closely. For `10 downing street`, a `bias_post_town` of `London` still ranks the London address, which also carries an organisation name, below closer matches in other towns
- It never adds an address that does not match the query

When results must come from an area, use a filter such as `post_town` or `postcode_area` instead.

An unrecognised bias name or a value that matches nothing has no effect and returns no error, so a misspelt bias looks like a bias that did nothing.

For UK addresses, bias by town with `bias_post_town`. `bias_city` applies to other countries only.

Multiple bias terms are allowed unless stated otherwise, with a combined maximum of **5**.

## Results

`limit` defaults to 10 and is capped at 100. A query that is a full UK postcode returns every address at that postcode, up to 100, whatever `limit` says.

Hits are ordered by relevance but carry no score, and the API returns its closest matches even for an unlikely query. A hit is a candidate, not a confirmed match. To check whether an address exists, send it to Cleanse Address, which returns a match with a confidence score or no match.

Hits that match the query about equally well have no fixed order. Identical requests may return them in a different order, and a smaller `limit` is not the start of a larger one: for `10 downing street`, the top hit at a `limit` of 5 is missing at a `limit` of 3. Request the number of suggestions you show, and do not rely on position among close matches.

## Suggestion format

The suggestion format is subject to change. We recommend using the suggestion as-is to avoid integration issues.

## Rate limiting and cost

The default rate limit is 3,000 requests per 5 minutes, counted per key and IP address. The `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` headers report where you stand.

Suggestions do not draw on your lookup balance. Resolving a suggestion to a full address costs a lookup.

Suggestions are meant to be followed by a resolve. We rate limit and then suspend integrations that repeatedly fetch suggestions without resolving any.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `query` | query | no | string | The partial address string entered by the user to autocomplete. |
| `dataset` | query | no | array | Comma-separated list of datasets to search within. |
| `context` | query | no | string | Limits search results, typically within a country. |
| `limit` | query | no | integer | Specifies the maximum number of records to retrieve. |
| `bias_lonlat` | query | no | string | Bias search to a geospatial circle determined by an origin and radius in metres. Max radius is `50000`. |
| `bias_ip` | query | no | `true` | Biases search based on approximate geolocation of IP address. |
| `box` | query | no | string | Restrict search to a geospatial box determined by the "top-left" and "bottom-right" geolocations. |
| `postcode_outward` | query | no | string | Restrict result set to addresses with a matching outward code. |
| `postcode` | query | no | string | Restrict result set to matching postcodes only. |
| `postcode_area` | query | no | string | Postcode area represents the first one or two non-numeric characters of a postcode. E.g. the postcode area of `SW1A 2AA` is `SW`. |
| `postcode_sector` | query | no | string | Postcode sector is the outward code plus first numeric of the inward code. E.g. postcode sector of `SW1A 2AA` is `SW1A 2` |
| `post_town` | query | no | string | Restrict addresses to matching town, city or other locality identifier. |
| `uprn` | query | no | integer | Does not accept comma-separated terms. Only a single term is permitted. |
| `country` | query | no | string | Filters by country name. |
| `postcode_type` | query | no | string | Useful for separating organisational and residential addresses. |
| `su_organisation_indicator` | query | no | string | Useful for separating organisational and residential addresses. |
| `bias_postcode_outward` | query | no | string | Boosts addresses with a matching outward code. |
| `bias_postcode` | query | no | string | Boost addresses which match postcode. |
| `bias_postcode_area` | query | no | string | Boosts if the first one or two non-numeric characters of a postcode match |
| `bias_postcode_sector` | query | no | string | Boost postcode sector matches. The postcode sector comprises the outward code plus first numeric of the inward code. |
| `bias_post_town` | query | no | string | Biases results to matching town, city or other locality name. |
| `bias_thoroughfare` | query | no | string | Bias by street or thoroughfare name. |
| `bias_country` | query | no | string | Possible values are England, Scotland, Wales, Northern Ireland, Jersey, Guernsey and Isle of Man. |
| `postal_code` | query | no | string | Restrict results to addresses with a matching full postal code. Case, spaces and hyphens are ignored. For US addresses the full postal code is the nine-digit ZIP+4 (`941021234`); filter on `postal_code_3` for a five-digit ZIP. |
| `postal_code_2` | query | no | string | Restrict results to addresses whose postal code starts with the given segment. For US addresses this is the three-digit ZIP prefix (sectional center), e.g. `941` for San Francisco. |
| `postal_code_3` | query | no | string | Restrict results to addresses with a matching short postal code. For US addresses this is the five-digit ZIP code. |
| `city` | query | no | string | Restrict results to addresses in the named city, town or locality. Case, spaces and accents are ignored, so `San Francisco` and `sanfrancisco` match the same addresses. |
| `state` | query | no | string | Restrict results to addresses in the named state, province or region, e.g. `California`. Case and spaces are ignored. |
| `state_code` | query | no | string | Restrict results to addresses with a matching state or region code, e.g. the two-letter USPS state abbreviation `CA`. Case is ignored. |
| `bias_postal_code` | query | no | string | Boost addresses with a matching full postal code (nine-digit ZIP+4 for US addresses). Unmatched addresses still appear, ranked lower. |
| `bias_postal_code_2` | query | no | string | Boost addresses whose postal code starts with the given segment (three-digit ZIP prefix for US addresses). |
| `bias_postal_code_3` | query | no | string | Boost addresses with a matching short postal code (five-digit ZIP for US addresses). |
| `bias_city` | query | no | string | Boost addresses in the named city, town or locality. Case, spaces and accents are ignored. |
| `bias_state` | query | no | string | Boost addresses in the named state, province or region. |
| `bias_state_code` | query | no | string | Boost addresses with a matching state or region code, e.g. `CA`. |
| `is_pobox` | query | no | `true` \| `false` | `true` restricts results to PO Box addresses; `false` excludes them. For US addresses this is derived from the USPS record type (`P`). |
| `is_business` | query | no | `true` \| `false` | `true` restricts results to business addresses; `false` excludes them. For US addresses this is derived from the USPS record type (`F`, a firm record). |

## Request Samples

**curl**

```bash
curl -G 'https://api.ideal-postcodes.co.uk/v1/autocomplete/addresses' \
  -d 'api_key=ak_test' \
  --data-urlencode 'query=10 downing'
```

**JavaScript**

```javascript
import { createIdpcClient } from '@ideal-postcodes/sdk';
import { createAutocomplete } from '@ideal-postcodes/sdk/autocomplete';

const client = createIdpcClient({ apiKey: 'ak_test' });

// Debounces keystrokes, drops superseded requests and caches suggestions
const autocomplete = createAutocomplete({ client });

const hits = await autocomplete.find({ query: '10 downing' });
if (hits?.length) {
  const address = await autocomplete.resolve({ hit: hits[0] });
}
```

**JavaScript (direct)**

```javascript
import { createIdpcClient, findAddress } from '@ideal-postcodes/sdk';

const client = createIdpcClient({ apiKey: 'ak_test' });

const { data } = await findAddress({
  client,
  query: { query: '10 downing' },
});
```

**Python**

```python
# pip install ideal-postcodes
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    result = client.find_address(query="10 downing")
```

**Ruby**

```ruby
# gem install ideal_postcodes
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")
result = client.find_address(query: "10 downing").result
```

**PHP**

```php
<?php
// composer require ideal-postcodes/sdk
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test');
$result = $client->findAddress(['query' => '10 downing'])->result;
```

**Go**

```go
// go get go.ideal-postcodes.co.uk/sdk
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	res, err := client.FindAddress(context.Background(), &idealpostcodes.FindAddressParams{
		Query: "10 downing",
	})
	if err != nil {
		log.Fatal(err)
	}
	for _, hit := range res.Result.Hits {
		fmt.Printf("%+v\n", hit.Variant())
	}
}
```

**C#**

```c#
// dotnet add package IdealPostcodes
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test");

var response = await client.FindAddressAsync(new FindAddressParams { Query = "10 downing" });

foreach (var hit in response.Result.Hits)
{
    Console.WriteLine($"{hit.Id}: {hit.Suggestion}");
}
```

**Rust**

```rust
// cargo add ideal-postcodes tokio --features tokio/full
use ideal_postcodes::Client;
use ideal_postcodes::models::AutocompleteResultHit;
use ideal_postcodes::requests::FindAddress;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = FindAddress::new().query("10 downing");
    let result = client
        .find_address(request)
        .await?
        .result
        .unwrap_or_default();
    for hit in result.hits.unwrap_or_default() {
        if let AutocompleteResultHit::UkAddressSuggestion(hit) = hit {
            println!(
                "{}: {}",
                hit.id.unwrap_or_default(),
                hit.suggestion.unwrap_or_default()
            );
        }
    }
    Ok(())
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `result` | yes | object |  |
| `code` | yes | `2000` |  |
| `message` | yes | `Success` |  |

## Response Example

```json
{
  "result": {
    "hits": [
      {
        "id": "paf_23747771",
        "suggestion": "Prime Minister & First Lord Of The Treasury, 10 Downing Street, London, SW1A",
        "udprn": 23747771,
        "urls": {
          "udprn": "/v1/udprn/23747771"
        }
      },
      "… 1 more items …"
    ]
  },
  "code": 2000,
  "message": "Success"
}
```

## See also

- [Live docs](https://docs.ideal-postcodes.co.uk/docs/api/find-address)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/index.md)
