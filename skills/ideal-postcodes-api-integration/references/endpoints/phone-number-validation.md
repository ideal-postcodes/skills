# Phone Number Validation

**Endpoint:** `GET /phone_numbers`

**Operation ID:** `PhoneNumberValidation`

**Tags:** Phone Numbers

Validates a phone number and returns its country, its national and international formats and the network it was originally assigned to.

Requires an API key licensed for phone validation.

Every query other than the test numbers below decrements your lookup balance, including a number that fails to parse and a number reported as invalid.

Use a test number to test your integration. Each always returns the same response, costs no lookup and works on a key without phone validation.

| Test number | Response |
| --- | --- |
| `+447700900000` | A valid UK mobile number |
| `+12025550100` | A valid US mobile number |

Any format of a test number is accepted, such as `447700900000`, `00447700900000` or `+1 (202) 555-0100`. In a URL, encode the `+` as `%2B`.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `query` | query | yes | string | Specifies the phone number to validate. Phone number must include a country code in an acceptable format. For instance, UK phone numbers should be prefixed with `+44`, `44` or `0044`. |
| `current_carrier` | query | no | `true` | When set to `true`, the API retrieves and populates the current network of the phone number. |
| `tags` | query | no | string | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |

## Request Samples

**curl**

```bash
curl -G 'https://api.ideal-postcodes.co.uk/v1/phone_numbers' \
  -d 'api_key=ak_test' \
  -d 'query=%2B447700900000'
```

**JavaScript**

```javascript
import { createIdpcClient, phoneNumberValidation } from '@ideal-postcodes/sdk';

const client = createIdpcClient({ apiKey: 'ak_test' });

const { data } = await phoneNumberValidation({
  client,
  query: { query: '+447700900000' },
});
```

**Python**

```python
# pip install ideal-postcodes
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    result = client.phone_number_validation(query="+447700900000")
```

**Ruby**

```ruby
# gem install ideal_postcodes
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")
result = client.phone_number_validation(query: "+447700900000").result
```

**PHP**

```php
<?php
// composer require ideal-postcodes/sdk
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test');
$result = $client->phoneNumberValidation(['query' => '+447700900000'])->result;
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
	res, err := client.PhoneNumberValidation(context.Background(), "+447700900000", nil)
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

var response = await client.PhoneNumberValidationAsync(new PhoneNumberValidationParams("02071128019"));

if (response.Result is PhoneNumber result)
{
    Console.WriteLine($"{result.InternationalFormat} ({result.Country})");
}
else
{
    Console.WriteLine("Invalid phone number");
}
```

**Rust**

```rust
// cargo add ideal-postcodes tokio --features tokio/full
use ideal_postcodes::Client;
use ideal_postcodes::models::PhoneNumberResponseResult;
use ideal_postcodes::requests::PhoneNumberValidation;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = PhoneNumberValidation::new("02071128019");
    let response = client.phone_number_validation(request).await?;
    match response.result {
        Some(PhoneNumberResponseResult::PhoneNumber(phone)) => println!(
            "{} ({})",
            phone.international_format.unwrap_or_default(),
            phone.country.unwrap_or_default()
        ),
        _ => println!("Invalid phone number"),
    }
    Ok(())
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `code` | yes | `2000` |  |
| `message` | yes | `Success` |  |
| `result` | yes | PhoneNumber \| InvalidPhoneNumber |  |

## Response Example

```json
{
  "result": {
    "valid": true,
    "national_format": "07700 900000",
    "international_format": "+44 7700 900000",
    "iso_country": "GBR",
    "iso_country_2": "GB",
    "country": "United Kingdom",
    "current_carrier": {
      "network_code": null,
      "name": null,
      "country": null,
      "network_type": null
    },
    "original_carrier": {
      "network_code": null,
      "name": "Test Network",
      "country": "GB",
      "network_type": "mobile"
    }
  },
  "code": 2000,
  "message": "Success"
}
```

## See also

- [Live docs](https://docs.ideal-postcodes.co.uk/docs/api/phone-number-validation)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/index.md)
