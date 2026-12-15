# Find Place

**Endpoint:** `GET /places`

**Operation ID:** `FindPlace`

**Tags:** Place Search

Returns place suggestions for a query, ranked by relevance. Places cover countries, administrative areas at every level (such as states, counties and districts), capitals and towns that are the seat of an administrative area. Other towns and villages are not covered, nor are districts within a town or city: a county seat matches, a district inside it does not. Historical places are excluded.

## Implementing place autocomplete

Retrieving a full place takes two requests:

1. Fetch suggestions from `/places`
2. Fetch the place using the `id` on a suggestion

A query returns at most 10 suggestions. An empty query returns an empty result set. Show users the `descriptive_name`. The API drops suggestions that share one, so each name in a response identifies a single place.

## Rate limiting and cost

The rate limit is 3,000 requests per 5 minutes.

`/places` does not decrement your lookup balance, but resolving a suggestion to a full place does. We rate limit and then suspend integrations that repeatedly call `/places` without resolving.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `query` | query | no | string | Specifies the place to query. `q` is accepted as an alias. |
| `country_iso` | query | no | string | Filter by country ISO code. Uses 3-letter country code (ISO 3166-1) standard. |
| `bias_country_iso` | query | no | string | Boost addresses in the given country, as a 3-letter ISO 3166-1 code. |
| `bias_lonlat` | query | no | string | Bias search to a geospatial circle determined by an origin and radius in metres. Max radius is `50000`. |
| `bias_ip` | query | no | `true` | Biases search based on approximate geolocation of IP address. |

## Request Samples

**curl**

```bash
curl -G 'https://api.ideal-postcodes.co.uk/v1/places' \
  -d 'api_key=ak_test' \
  -d 'query=london'
```

**JavaScript**

```javascript
import { createIdpcClient, findPlace } from '@ideal-postcodes/sdk';

const client = createIdpcClient({ apiKey: 'ak_test' });

const { data } = await findPlace({
  client,
  query: { query: 'london' },
});
```

**Python**

```python
# pip install ideal-postcodes
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    result = client.find_place(query="london")
```

**Ruby**

```ruby
# gem install ideal_postcodes
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")
result = client.find_place(query: "london").result
```

**PHP**

```php
<?php
// composer require ideal-postcodes/sdk
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test');
$result = $client->findPlace(['query' => 'london'])->result;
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
	res, err := client.FindPlace(context.Background(), &idealpostcodes.FindPlaceParams{
		Query: "london",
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

var response = await client.FindPlaceAsync(new FindPlaceParams { Query = "london" });

foreach (var place in response.Result.Hits)
{
    Console.WriteLine($"{place.Id}: {place.DescriptiveName}");
}
```

**Rust**

```rust
// cargo add ideal-postcodes tokio --features tokio/full
use ideal_postcodes::Client;
use ideal_postcodes::models::PlaceResultHit;
use ideal_postcodes::requests::FindPlace;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = FindPlace::new().query("london");
    let result = client.find_place(request).await?.result.unwrap_or_default();
    for hit in result.hits.unwrap_or_default() {
        if let PlaceResultHit::PlaceSuggestion(place) = hit {
            println!(
                "{}: {}",
                place.id.unwrap_or_default(),
                place.descriptive_name.unwrap_or_default()
            );
        }
    }
    Ok(())
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `code` | yes | `2000` |  |
| `message` | yes | `Success` |  |
| `result` | yes | object |  |

## Response Example

```json
{
  "result": {
    "hits": [
      {
        "id": "geonames_2643743",
        "name": "London",
        "descriptive_name": "London, Greater London, England",
        "country_iso": "GBR"
      },
      "… 2 more items …"
    ]
  },
  "code": 2000,
  "message": "Success"
}
```

## See also

- [Live docs](https://docs.ideal-postcodes.co.uk/docs/api/find-place)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/index.md)
