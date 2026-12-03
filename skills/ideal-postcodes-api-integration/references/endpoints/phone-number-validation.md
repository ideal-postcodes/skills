# Phone Number Validation

**Endpoint:** `GET /phone_numbers`

**Operation ID:** `PhoneNumberValidation`

**Tags:** Phone Numbers

Validates a phone number and returns its country, its national and international formats, and the network it was originally assigned to.

Requires an API Key licensed for phone validation.

Every query decrements your lookup balance, including a number that fails to parse and a number reported as invalid.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `query` | query | yes | string | Specifies the phone number to validate. Phone number must include a country code in an acceptable format. For instance, UK phone numbers should be prefixed with `+44`, `44` or `0044`. |
| `current_carrier` | query | no | `true` | When set to `true`, the API retrieves and populates the current network of the phone number. |
| `tags` | query | no | string | A comma separated list of tags to query over. |

## Request Samples

**curl**

```bash
curl -G 'https://api.ideal-postcodes.co.uk/v1/phone_numbers' \
  -d 'api_key=ak_test' \
  -d 'query=02071128019'
```

**JavaScript**

```javascript
import { createIdpcClient, phoneNumberValidation } from '@ideal-postcodes/sdk';

const client = createIdpcClient({ apiKey: 'ak_test' });

const { data } = await phoneNumberValidation({
  client,
  query: { query: '02071128019' },
});
```

**Python**

```python
# pip install ideal-postcodes
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    result = client.phone_number_validation(query="02071128019")
```

**Ruby**

```ruby
# gem install ideal_postcodes
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")
result = client.phone_number_validation(query: "02071128019").result
```

**PHP**

```php
<?php
// composer require ideal-postcodes/sdk
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test');
$result = $client->phoneNumberValidation(['query' => '02071128019'])->result;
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
	res, err := client.PhoneNumberValidation(context.Background(), "02071128019", nil)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%+v\n", res.Result.Variant())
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
    "national_format": "020 7112 8019",
    "international_format": "+44 20 7112 8019",
    "iso_country": "GBR",
    "iso_country_2": "GB",
    "country": "United Kingdom",
    "current_carrier": {
      "network_code": null,
      "name": "Invomo Ltd",
      "country": "GB",
      "network_type": "landline"
    },
    "original_carrier": {
      "network_code": null,
      "name": "Invomo Ltd",
      "country": "GB",
      "network_type": "landline"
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
- [Data Models](../data/)
