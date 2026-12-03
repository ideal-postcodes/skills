# Create Licensee

**Endpoint:** `POST /keys/{key}/licensees`

**Operation ID:** `CreateLicensee`

**Tags:** Licensees

Creates a licensee on a key and returns it with its generated `sl_` key. The key must be enabled for sublicensing.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `key` | path | yes | string | The API Key. Begins `ak_`. |
| `user_token` | query | no | string | A secret key used to manage your account and API Keys. It was previously called the user token. |

## Request Body

Content-Type: `application/json` (required)

| Field | Required | Type | Description |
|---|---|---|---|
| `name` | no | string | Licensee individual or organisation name |
| `address` | no | string | Licensee's first, second and third line address as well as post town concatenated by commas |
| `postcode` | no | string | Licensee's postcode |
| `whitelist` | no | array<string> | A list of allowed URLs. An empty list disables the check. |
| `daily` | no | object |  |

## Request Samples

**curl**

```bash
curl -X POST 'https://api.ideal-postcodes.co.uk/v1/keys/ak_test/licensees?user_token=uk_secret' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Qwerty Widgets Limited",
    "address": "12 High Street, Manchester",
    "postcode": "BR8 7RE",
    "whitelist": [],
    "daily": {
      "limit": 10000
    }
  }'
```

**JavaScript**

```javascript
import { createIdpcClient, createLicensee } from '@ideal-postcodes/sdk';

const client = createIdpcClient({ apiKey: 'ak_test', userToken: 'uk_secret' });

const { data } = await createLicensee({
  client,
  path: { key: 'ak_test' },
  body: {
    name: 'Qwerty Widgets Limited',
    address: '12 High Street, Manchester',
    postcode: 'BR8 7RE',
    whitelist: [],
    daily: {
      limit: 10000,
    },
  },
});
```

**Python**

```python
# pip install ideal-postcodes
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    result = client.create_licensee(
        "ak_test",
        user_token="uk_secret",
        name="Qwerty Widgets Limited",
        address="12 High Street, Manchester",
        postcode="BR8 7RE",
        whitelist=[],
        daily={"limit": 10000},
    )
```

**Ruby**

```ruby
# gem install ideal_postcodes
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test", management_key: "uk_secret")
result = client.create_licensee(
  "ak_test",
  name: "Qwerty Widgets Limited",
  address: "12 High Street, Manchester",
  postcode: "BR8 7RE",
  whitelist: [],
  daily: { limit: 10000 }
).result
```

**PHP**

```php
<?php
// composer require ideal-postcodes/sdk
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test', 'uk_secret');
$result = $client->createLicensee('ak_test', [
    'name' => 'Qwerty Widgets Limited',
    'address' => '12 High Street, Manchester',
    'postcode' => 'BR8 7RE',
    'whitelist' => [],
    'daily' => ['limit' => 10000],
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
	client := idealpostcodes.NewClient("ak_test", idealpostcodes.WithManagementKey("uk_secret"))
	res, err := client.CreateLicensee(context.Background(), "ak_test", idealpostcodes.CreateLicenseeBody{
		Name:      new("Qwerty Widgets Limited"),
		Address:   new("12 High Street, Manchester"),
		Postcode:  new("BR8 7RE"),
		Whitelist: new([]string{}),
		Daily:     map[string]any{"limit": 10000},
	})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%+v\n", res.Result)
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `result` | yes | [Licensee](../data/licensee.md) |  |
| `code` | yes | `2000` |  |
| `message` | yes | `Success` |  |

## See also

- [Live docs](https://docs.ideal-postcodes.co.uk/docs/api/create-licensee)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/)
