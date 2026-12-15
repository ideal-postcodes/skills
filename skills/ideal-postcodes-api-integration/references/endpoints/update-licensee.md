# Update Licensee

**Endpoint:** `POST /keys/{key}/licensees/{licensee}`

**Operation ID:** `UpdateLicensee`

**Tags:** Licensees

Updates a licensee's address, postcode, allowed URLs and daily limit. Returns the updated licensee. The name is fixed at creation.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `key` | path | yes | string | The API Key. Begins `ak_`. |
| `licensee` | path | yes | string | Uniquely identifies a licensee. |
| `user_token` | query | no | string | A secret key used to manage your account and API Keys. It was previously called the user token. |

## Request Body

Content-Type: `application/json` (required)

| Field | Required | Type | Description |
|---|---|---|---|
| `address` | no | string | Licensee's first, second and third line address as well as post town concatenated by commas |
| `postcode` | no | string | Licensee's postcode |
| `whitelist` | no | array<string> | A list of allowed URLs. An empty list disables the check. |
| `daily` | no | object |  |

## Request Samples

**curl**

```bash
curl -X POST 'https://api.ideal-postcodes.co.uk/v1/keys/ak_test/licensees/sl_ijoiqsxeQgXW2gkiE0X94?user_token=uk_secret' \
  -H 'Content-Type: application/json' \
  -d '{
    "daily": {
      "limit": 20000
    }
  }'
```

**JavaScript**

```javascript
import { createIdpcClient, updateLicensee } from '@ideal-postcodes/sdk';

const client = createIdpcClient({ apiKey: 'ak_test', userToken: 'uk_secret' });

const { data } = await updateLicensee({
  client,
  path: { key: 'ak_test', licensee: 'sl_ijoiqsxeQgXW2gkiE0X94' },
  body: {
    daily: {
      limit: 20000,
    },
  },
});
```

**Python**

```python
# pip install ideal-postcodes
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    result = client.update_licensee(
        "ak_test",
        "sl_ijoiqsxeQgXW2gkiE0X94",
        user_token="uk_secret",
        daily={"limit": 20000},
    )
```

**Ruby**

```ruby
# gem install ideal_postcodes
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test", management_key: "uk_secret")
result = client.update_licensee(
  "ak_test",
  "sl_ijoiqsxeQgXW2gkiE0X94",
  daily: { limit: 20000 }
).result
```

**PHP**

```php
<?php
// composer require ideal-postcodes/sdk
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test', 'uk_secret');
$result = $client->updateLicensee('ak_test', 'sl_ijoiqsxeQgXW2gkiE0X94', [
    'daily' => ['limit' => 20000],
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
	res, err := client.UpdateLicensee(context.Background(), "ak_test", "sl_ijoiqsxeQgXW2gkiE0X94", idealpostcodes.UpdateLicenseeBody{
		Daily: &idealpostcodes.UpdateLicenseeDaily{Limit: idealpostcodes.Value(20000)},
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

var response = await client.UpdateLicenseeAsync("ak_test", "sl_ijoiqsxeQgXW2gkiE0X94", new UpdateLicenseeBody
{
    Daily = new UpdateLicenseeDaily { Limit = 20000 },
});

Console.WriteLine($"{response.Result.Name}: {response.Result.Key}");
```

**Rust**

```rust
// cargo add ideal-postcodes tokio --features tokio/full
use ideal_postcodes::Client;
use ideal_postcodes::requests::{UpdateLicensee, UpdateLicenseeDaily};

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_secret").build()?;
    let request = UpdateLicensee::new("ak_test", "sl_ijoiqsxeQgXW2gkiE0X94")
        .daily(UpdateLicenseeDaily::new().limit(Some(20000)));
    let licensee = client
        .update_licensee(request)
        .await?
        .result
        .unwrap_or_default();
    println!(
        "{}: {}",
        licensee.name.unwrap_or_default(),
        licensee.key.unwrap_or_default()
    );
    Ok(())
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `result` | yes | [Licensee](../data/licensee.md) |  |
| `code` | yes | `2000` |  |
| `message` | yes | `Success` |  |

## See also

- [Live docs](https://docs.ideal-postcodes.co.uk/docs/api/update-licensee)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/index.md)
