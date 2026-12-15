# Create Config

**Endpoint:** `POST /keys/{key}/configs`

**Operation ID:** `CreateConfig`

**Tags:** Configs

Creates a named configuration on a key and returns it.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `key` | path | yes | string | The API Key. Begins `ak_`. |
| `user_token` | query | no | string | A secret key used to manage your account and API Keys. It was previously called the user token. |

## Request Body

Content-Type: `application/json` (required)

| Field | Required | Type | Description |
|---|---|---|---|
| `name` | yes | string | A unique name to identify the configuration payload |
| `payload` | yes | string | A serialised payload of up to `65536` characters |

## Request Samples

**curl**

```bash
curl -X POST 'https://api.ideal-postcodes.co.uk/v1/keys/ak_test/configs?user_token=uk_secret' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "woocommerce",
    "payload": "{\"removeOrganisation\": false}"
  }'
```

**JavaScript**

```javascript
import { createIdpcClient, createConfig } from '@ideal-postcodes/sdk';

const client = createIdpcClient({ apiKey: 'ak_test', userToken: 'uk_secret' });

const { data } = await createConfig({
  client,
  path: { key: 'ak_test' },
  body: {
    name: 'woocommerce',
    payload: '{"removeOrganisation": false}',
  },
});
```

**Python**

```python
# pip install ideal-postcodes
import json

from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    result = client.create_config(
        "ak_test",
        user_token="uk_secret",
        name="woocommerce",
        payload=json.dumps({"removeOrganisation": False}),
    )
```

**Ruby**

```ruby
# gem install ideal_postcodes
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test", management_key: "uk_secret")
result = client.create_config(
  "ak_test",
  name: "woocommerce",
  payload: '{"removeOrganisation": false}'
).result
```

**PHP**

```php
<?php
// composer require ideal-postcodes/sdk
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test', 'uk_secret');
$result = $client->createConfig('ak_test', [
    'name' => 'woocommerce',
    'payload' => '{"removeOrganisation": false}',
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
	res, err := client.CreateConfig(context.Background(), "ak_test", idealpostcodes.CreateConfigBody{
		Name:    "woocommerce",
		Payload: `{"removeOrganisation": false}`,
	})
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

using var client = new IdealPostcodesClient("ak_test", "uk_secret");

var response = await client.CreateConfigAsync("ak_test", new CreateConfigBody(
    name: "woocommerce",
    payload: """{"removeOrganisation": false}"""));

Console.WriteLine($"{response.Result.Name} created {response.Result.CreatedAt}");
```

**Rust**

```rust
// cargo add ideal-postcodes tokio --features tokio/full
use ideal_postcodes::Client;
use ideal_postcodes::requests::CreateConfig;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_secret").build()?;
    let request = CreateConfig::new("ak_test", "woocommerce", r#"{"removeOrganisation": false}"#);
    let config = client
        .create_config(request)
        .await?
        .result
        .unwrap_or_default();
    println!(
        "{} created {}",
        config.name.unwrap_or_default(),
        config.created_at.unwrap_or_default()
    );
    Ok(())
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `result` | yes | [Config](../data/config.md) |  |
| `code` | yes | `2000` |  |
| `message` | yes | `Success` |  |

## See also

- [Live docs](https://docs.ideal-postcodes.co.uk/docs/api/create-config)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/index.md)
