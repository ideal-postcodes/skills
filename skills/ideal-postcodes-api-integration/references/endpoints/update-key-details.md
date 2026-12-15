# Update Details

**Endpoint:** `PUT /keys/{key}/details`

**Operation ID:** `UpdateKeyDetails`

**Tags:** Keys

Updates a key's settings and returns its private details. Only the fields you send change. A key on an unlimited plan ignores changes to `datasets`, `daily_limit` and `monthly_limit`. Datasets set by your plan cannot be changed here: sending one with a different value returns a 400.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `key` | path | yes | string | The API Key. Begins `ak_`. |
| `user_token` | query | no | string | A secret key used to manage your account and API Keys. It was previously called the user token. |

## Request Body

Content-Type: `application/json` (required)

| Field | Required | Type | Description |
|---|---|---|---|
| `name` | no | string | A name for the key |
| `daily_limit` | no | object |  |
| `monthly_limit` | no | object |  |
| `individual_limit` | no | object |  |
| `allowed_urls` | no | array<string> | A list of allowed URLs. An empty list disables the check. Up to 10 allowed. |
| `redact_days` | no | integer | Number of days to preserve personal data stored in your key usage history. Set to 0 to prevent personal data storage |
| `notifications` | no | object |  |
| `ip_forwarding` | no | boolean | Accept IP addresses forwarded in the `IDPC-Source-IP` header |
| `datasets` | no | object | Datasets you can switch on or off for this key. Datasets set by your plan (`paf`, `mr`, `nyb`, `ecad`, `ecaf`) cannot be changed here: sending one with a different value returns a 400. |

## Request Samples

**curl**

```bash
curl -X PUT 'https://api.ideal-postcodes.co.uk/v1/keys/ak_test/details?user_token=uk_secret' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "My Updated Key",
    "daily_limit": {
      "limit": 1000
    },
    "notifications": {
      "enabled": true
    }
  }'
```

**JavaScript**

```javascript
import { createIdpcClient, updateKeyDetails } from '@ideal-postcodes/sdk';

const client = createIdpcClient({ apiKey: 'ak_test', userToken: 'uk_secret' });

const { data } = await updateKeyDetails({
  client,
  path: { key: 'ak_test' },
  body: {
    name: 'My Updated Key',
    daily_limit: {
      limit: 1000,
    },
    notifications: {
      enabled: true,
    },
  },
});
```

**Python**

```python
# pip install ideal-postcodes
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    result = client.update_key_details(
        "ak_test",
        user_token="uk_secret",
        name="My Updated Key",
        daily_limit={"limit": 1000},
        notifications={"enabled": True},
    )
```

**Ruby**

```ruby
# gem install ideal_postcodes
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test", management_key: "uk_secret")
result = client.update_key_details(
  "ak_test",
  name: "My Updated Key",
  daily_limit: { limit: 1000 },
  notifications: { enabled: true }
).result
```

**PHP**

```php
<?php
// composer require ideal-postcodes/sdk
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test', 'uk_secret');
$result = $client->updateKeyDetails('ak_test', [
    'name' => 'My Updated Key',
    'daily_limit' => ['limit' => 1000],
    'notifications' => ['enabled' => true],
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
	res, err := client.UpdateKeyDetails(context.Background(), "ak_test", idealpostcodes.UpdateKeyDetailsBody{
		Name:          new("My Updated Key"),
		DailyLimit:    &idealpostcodes.UpdateKeyDetailsDailyLimit{Limit: idealpostcodes.Value(1000)},
		Notifications: &idealpostcodes.UpdateKeyDetailsNotifications{Enabled: new(true)},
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

var response = await client.UpdateKeyDetailsAsync("ak_test", new UpdateKeyDetailsBody
{
    Name = "My Updated Key",
    DailyLimit = new UpdateKeyDetailsDailyLimit { Limit = 1000 },
    Notifications = new UpdateKeyDetailsNotifications { Enabled = true },
});

Console.WriteLine(response.Result.Name);
```

**Rust**

```rust
// cargo add ideal-postcodes tokio --features tokio/full
use ideal_postcodes::Client;
use ideal_postcodes::requests::{
    UpdateKeyDetails, UpdateKeyDetailsDailyLimit, UpdateKeyDetailsNotifications,
};

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_secret").build()?;
    let request = UpdateKeyDetails::new("ak_test")
        .name("My Updated Key")
        .daily_limit(UpdateKeyDetailsDailyLimit::new().limit(Some(1000)))
        .notifications(UpdateKeyDetailsNotifications::new().enabled(true));
    let key = client
        .update_key_details(request)
        .await?
        .result
        .unwrap_or_default();
    println!("{}", key.name.unwrap_or_default());
    Ok(())
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `result` | yes | ApiKeyDetails |  |
| `code` | yes | `2000` |  |
| `message` | yes | `Success` |  |

## Error Status Codes

| HTTP | Code | Message |
|---|---|---|
| 404 |  | Resource not found |

## See also

- [Live docs](https://docs.ideal-postcodes.co.uk/docs/api/update-key-details)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/index.md)
