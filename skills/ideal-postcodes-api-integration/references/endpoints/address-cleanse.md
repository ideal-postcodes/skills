# Cleanse Address

**Endpoint:** `POST /cleanse/addresses`

**Operation ID:** `AddressCleanse`

**Tags:** UK

Returns the closest match for a freeform address, with match levels for each element. The more impaired the input, the harder it is to cleanse.

## Match or no match

Cleanse returns the nearest address whenever its search finds any candidate at all. Weak or nonsense input therefore usually comes back as an address in `match` with a low `confidence` and `fit` and its match levels at `MISSING`, not as a no-match. Decide whether a result is usable from its scores, not from its shape.

A no-match has `match` set to null, `count`, `fit` and `confidence` at 0 and every match level at `NO_MATCH`. It is returned only when the input is too short to search or the search finds no candidate.

## Cost

A response with an address in `match` costs a lookup, whatever its `confidence`. A no-match is free.

## Countries

Cleanse defaults to the UK. Pass `context` with an ISO 3166-1 alpha-3 country code to cleanse an address elsewhere, e.g. `context=USA` or `context=FRA`. The address datasets your key is licensed for decide which countries it can cleanse.

In Canada (`context=CAN`), cleanse is SERP certified under Canada Post's Software Evaluation and Recognition Program: a key with `serp` enabled cleanses against Canada Post address data, and `match.native` carries the validation record. Without it, Canada cleanses against the National Address Register (NAR).

The response shape is the same for every country: a standardised address in `match`, the raw source record in `match.native` and the same confidence, fit and Match Level indicators. The Match Levels and confidence score are at their most discriminating for the UK, where cleanse runs against purpose-built indexes; elsewhere they are computed from the country's address dataset.

## Confidence score

Two scores, each from 0 to 1, describe a match from opposite sides:

- `confidence` is the share of the matched address that your input confirms. Each incorrect, missing or misspelt element lowers it, so an input without a postcode or post town scores lower even when the address is right. It is also lowered when another address matches the input nearly as well.
- `fit` is the share of your input found in the matched address. Words the address does not explain lower it, so a wrong address scores a low fit.

`count` is the number of candidate addresses the search considered, up to 10.

Each element of the matched address also gets a Match Level:

| Level | Meaning |
| --- | --- |
| `FULL` | The element appears in the input in full |
| `PARTIAL` | The element appears in the input with small differences, such as an abbreviation or a typo |
| `INCORRECT` | Only a trace of the element appears in the input. Words that happen to share a few letters with the element can produce this, even when the input has no such element |
| `MISSING` | The element does not appear in the input |
| `NA` | The matched address has no such element, such as an organisation on a residential address |
| `NO_MATCH` | Returned only on a no-match |

Typical UK results:

| Input | `confidence` | `fit` |
| --- | --- | --- |
| Full address with postcode (`9 Malyons Road, Hextable, BR8 7RE`) | 0.82 | 1 |
| Correct address without postcode or post town (`9 malyons rd hextable`) | 0.49 | 0.89 |
| Address that does not exist (`Flat 2, 1 Nowhere Lane, Atlantis AT1 1AA`) | 0.24 | 0.47 |
| Nonsense (`asdf qwerty`) | 0 | 0 |

### Choosing a confidence score threshold

Confidence alone does not separate a wrong address from a correct one given with little detail: both can score around 0.2 to 0.3. Read `fit` alongside it. A reasonable starting rule is to accept a match when `fit` is at least 0.8 and `confidence` is at least 0.2, then tune both against your own data.

Inputs differ widely between address cleanse projects. Within a project, though, they tend to repeat the same errors. Some datasets are keyed in by hand and prone to typos. Others have a persistently missing data point such as organisation name or postcode. There is no absolute threshold. Set it project by project, based on the systematic errors in the data and your business goals.

To set a threshold, load a subset of the dataset into a spreadsheet application like Excel and sort on the score. Scrolling from top to bottom shows matches from best to worst. As you reach the lower quality searches you can judge roughly:

- Which confidence scores indicate ambiguous matches (i.e. up to building level only)
- Which confidence scores indicate a poor or no match (i.e. the nearest matching address is too far from the input address)

Depending on your business goals, you can also use the Match Levels to determine an acceptable match. You may need to match only up to the thoroughfare or building name, or accurate organisation names may matter.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `tags` | query | no | string | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |
| `remove_organisation` | query | no | `true` | Removes organisation and department names from the address lines (`line_1`, `line_2`, ...). Remaining lines move up. Useful when delivering to people rather than businesses. |
| `context` | query | no | string | Identify the country of the address to cleanse. Defaults to UK (GBR) |

## Request Body

Content-Type: `application/json` (required)

| Field | Required | Type | Description |
|---|---|---|---|
| `query` | yes | string | Freeform address input to cleanse |
| `postcode` | no | string | Optionally specify the postal code for the address. |
| `post_town` | no | string | Optionally specify the city or town of the address. |
| `county` | no | string | Optionally specify the county of the address. |

## Request Samples

**curl**

```bash
curl -X POST 'https://api.ideal-postcodes.co.uk/v1/cleanse/addresses' \
  -H 'Authorization: api_key="ak_test"' \
  -H 'Content-Type: application/json' \
  -d '{
    "query": "10 downing street sw1a"
  }'
```

**JavaScript**

```javascript
import { createIdpcClient, addressCleanse } from '@ideal-postcodes/sdk';

const client = createIdpcClient({ apiKey: 'ak_test' });

const { data } = await addressCleanse({
  client,
  body: {
    query: '10 downing street sw1a',
  },
});
```

**Python**

```python
# pip install ideal-postcodes
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    result = client.address_cleanse(query="10 downing street sw1a")
```

**Ruby**

```ruby
# gem install ideal_postcodes
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")
result = client.address_cleanse(query: "10 downing street sw1a").result
```

**PHP**

```php
<?php
// composer require ideal-postcodes/sdk
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test');
$result = $client->addressCleanse([
    'query' => '10 downing street sw1a',
])->result;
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
	res, err := client.AddressCleanse(context.Background(), idealpostcodes.AddressCleanseBody{
		Query: "10 downing street sw1a",
	}, nil)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%+v\n", res.Result.Variant())
}
```

**C#**

```c#
// dotnet add package IdealPostcodes
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test");

var response = await client.AddressCleanseAsync(new AddressCleanseBody("10 downing street sw1a"));

if (response.Result is GbrCleanseMatch result)
{
    Console.WriteLine($"{result.Match.Line1}, {result.Match.Postcode} ({result.Confidence})");
}
else
{
    Console.WriteLine("No match");
}
```

**Rust**

```rust
// cargo add ideal-postcodes tokio --features tokio/full
use ideal_postcodes::Client;
use ideal_postcodes::models::CleanseResponseResult;
use ideal_postcodes::requests::AddressCleanse;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = AddressCleanse::new("10 downing street sw1a");
    let response = client.address_cleanse(request).await?;
    match response.result {
        Some(CleanseResponseResult::GbrCleanseMatch(result)) => {
            let address = result.r#match.unwrap_or_default();
            println!(
                "{}, {} ({})",
                address.line_1.unwrap_or_default(),
                address.postcode.unwrap_or_default(),
                result.confidence.unwrap_or_default()
            );
        }
        _ => println!("No match"),
    }
    Ok(())
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `code` | yes | `2000` |  |
| `message` | yes | `Success` |  |
| `result` | yes | [GbrCleanseMatch](../data/gbr-cleanse-match.md) \| [GbrCleanseNoMatch](../data/gbr-cleanse-no-match.md) |  |

## Response Example

```json
{
  "result": {
    "query": "9 Malyons Road, Hextable, BR8 7RE",
    "count": 1,
    "fit": 1,
    "confidence": 0.81818182,
    "organisation_match": "NA",
    "premise_match": "FULL",
    "postcode_match": "FULL",
    "thoroughfare_match": "FULL",
    "locality_match": "FULL",
    "post_town_match": "MISSING",
    "match": {
      "postcode": "BR8 7RE",
      "postcode_inward": "7RE",
      "postcode_outward": "BR8",
      "post_town": "Swanley",
      "dependant_locality": "Hextable",
      "double_dependant_locality": "",
      "thoroughfare": "Malyons Road",
      "dependant_thoroughfare": "",
      "building_number": "9",
      "building_name": "",
      "sub_building_name": "",
      "po_box": "",
      "department_name": "",
      "organisation_name": "",
      "udprn": 2670849,
      "postcode_type": "S",
      "su_organisation_indicator": "",
      "delivery_point_suffix": "2U",
      "line_1": "9 Malyons Road",
      "line_2": "Hextable",
      "line_3": "",
      "premise": "9",
      "longitude": 0.1788442,
      "latitude": 51.4110222,
      "eastings": 551625,
      "northings": 170252,
      "country": "England",
      "traditional_county": "Kent",
      "administrative_county": "Kent",
      "postal_county": "Kent",
      "county": "Kent",
      "district": "Sevenoaks",
      "ward": "Hextable",
      "uprn": "50002012147",
      "id": "paf_2670849",
      "country_iso": "GBR",
      "country_iso_2": "GB",
      "county_code": "",
      "language": "en",
      "umprn": "",
      "dataset": "paf",
      "native": {
        "postcode": "BR8 7RE",
        "post_town": "Swanley",
        "dependant_locality": "Hextable",
        "double_dependant_locality": "",
        "thoroughfare": "Malyons Road",
        "dependant_thoroughfare": "",
        "building_number": "9",
        "building_name": "",
        "sub_building_name": "",
        "department_name": "",
        "organisation_name": "",
        "udprn": 2670849,
        "postcode_type": "S",
        "su_organisation_indicator": "",
        "delivery_point_suffix": "2U",
        "dataset": "paf",
        "po_box": ""
      }
    }
  },
  "code": 2000,
  "message": "Success"
}
```

## See also

- [Live docs](https://docs.ideal-postcodes.co.uk/docs/api/address-cleanse)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/index.md)
