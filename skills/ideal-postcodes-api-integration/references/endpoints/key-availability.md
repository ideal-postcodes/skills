# Availability

**Endpoint:** `GET /keys/{key}`

**Operation ID:** `KeyAvailability`

**Tags:** Keys

Returns whether an API key can be used now, the search contexts it is licensed for and the context that best matches the caller's IP address. The response reports these as `available`, `contexts` and `context`.

The endpoint accepts API keys (beginning `ak_`) and sub-licensed keys (beginning `sl_`), and needs no Management Key.

A key that exists but cannot be used, because it has no lookups left or has breached a limit, returns `200` with `"available": false`. An unknown or malformed key returns an error.

Supply a valid Management Key and the endpoint returns the key's private details instead, as `GET /keys/{key}/details` does. A Management Key that does not own the key is rejected.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `key` | path | yes | string | The API Key. Begins `ak_`. |

## Request Samples

**curl**

```bash
curl 'https://api.ideal-postcodes.co.uk/v1/keys/ak_test'
```

**JavaScript**

```javascript
import { createIdpcClient, keyAvailability } from '@ideal-postcodes/sdk';

const client = createIdpcClient({ apiKey: 'ak_test' });

const { data } = await keyAvailability({
  client,
  path: { key: 'ak_test' },
});
```

**Python**

```python
# pip install ideal-postcodes
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    result = client.key_availability("ak_test")
```

**Ruby**

```ruby
# gem install ideal_postcodes
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")
result = client.key_availability("ak_test").result
```

**PHP**

```php
<?php
// composer require ideal-postcodes/sdk
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test');
$result = $client->keyAvailability('ak_test')->result;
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
	res, err := client.KeyAvailability(context.Background(), "ak_test")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%+v\n", res.Result)
}
```

**C#**

```c#
// dotnet add package IdealPostcodes
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test");

var response = await client.KeyAvailabilityAsync("ak_test");

Console.WriteLine($"Available: {response.Result.Available}");
```

**Rust**

```rust
// cargo add ideal-postcodes tokio --features tokio/full
use ideal_postcodes::Client;
use ideal_postcodes::requests::KeyAvailability;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = KeyAvailability::new("ak_test");
    let key = client
        .key_availability(request)
        .await?
        .result
        .unwrap_or_default();
    println!("Available: {}", key.available.unwrap_or_default());
    Ok(())
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `result` | yes | [ApiKey](../data/api-key.md) |  |
| `message` | yes | `Success` |  |
| `code` | yes | `2000` |  |

## Error Status Codes

| HTTP | Code | Message |
|---|---|---|
| 404 |  | Invalid Key |

## See also

- [Live docs](https://docs.ideal-postcodes.co.uk/docs/api/key-availability)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/index.md)
