# Update Config

**Endpoint:** `POST /keys/{key}/configs/{config}`

**Operation ID:** `UpdateConfig`

**Tags:** Configs

Replaces a configuration's payload and returns the updated configuration. The name is fixed at creation.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `key` | path | yes | string | The API Key. Begins `ak_`. |
| `config` | path | yes | string | User-provided configuration object name. |
| `user_token` | query | no | string | A secret key used to manage your account and API Keys. It was previously called the user token. |

## Request Body

Content-Type: `application/json` (required)

| Field | Required | Type | Description |
|---|---|---|---|
| `payload` | no | string | A serialised payload of up to `65536` characters |

## Request Samples

**curl**

```bash
curl -X POST 'https://api.ideal-postcodes.co.uk/v1/keys/ak_test/configs/woocommerce?user_token=uk_secret' \
  -H 'Content-Type: application/json' \
  -d '{
    "payload": "{\"removeOrganisation\": true}"
  }'
```

**JavaScript**

```javascript
import { createIdpcClient, updateConfig } from '@ideal-postcodes/sdk';

const client = createIdpcClient({ apiKey: 'ak_test', userToken: 'uk_secret' });

const { data } = await updateConfig({
  client,
  path: { key: 'ak_test', config: 'woocommerce' },
  body: {
    payload: '{"removeOrganisation": true}',
  },
});
```

**Python**

```python
# pip install ideal-postcodes
import json

from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    result = client.update_config(
        "ak_test",
        "woocommerce",
        user_token="uk_secret",
        payload=json.dumps({"removeOrganisation": True}),
    )
```

**Ruby**

```ruby
# gem install ideal_postcodes
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test", management_key: "uk_secret")
result = client.update_config(
  "ak_test",
  "woocommerce",
  payload: '{"removeOrganisation": true}'
).result
```

**PHP**

```php
<?php
// composer require ideal-postcodes/sdk
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test', 'uk_secret');
$result = $client->updateConfig('ak_test', 'woocommerce', [
    'payload' => '{"removeOrganisation": true}',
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
	res, err := client.UpdateConfig(context.Background(), "ak_test", "woocommerce", idealpostcodes.UpdateConfigBody{
		Payload: new(`{"removeOrganisation": true}`),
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

var response = await client.UpdateConfigAsync("ak_test", "woocommerce", new UpdateConfigBody
{
    Payload = """{"removeOrganisation": true}""",
});

Console.WriteLine($"{response.Result.Name} updated {response.Result.UpdatedAt}");
```

**Rust**

```rust
// cargo add ideal-postcodes tokio --features tokio/full
use ideal_postcodes::Client;
use ideal_postcodes::requests::UpdateConfig;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_secret").build()?;
    let request =
        UpdateConfig::new("ak_test", "woocommerce").payload(r#"{"removeOrganisation": true}"#);
    let config = client
        .update_config(request)
        .await?
        .result
        .unwrap_or_default();
    println!(
        "{} updated {}",
        config.name.unwrap_or_default(),
        config.updated_at.unwrap_or_default()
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

## Error Status Codes

| HTTP | Code | Message |
|---|---|---|
| 404 |  | Not Found |

## See also

- [Live docs](https://docs.ideal-postcodes.co.uk/docs/api/update-config)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/index.md)
