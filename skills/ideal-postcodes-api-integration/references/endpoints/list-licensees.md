# List Licensee

**Endpoint:** `GET /keys/{key}/licensees`

**Operation ID:** `ListLicensees`

**Tags:** Licensees

Returns a key's licensees, oldest first, up to 100 per request. The list omits cancelled licensees. The key must be enabled for sublicensing.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `key` | path | yes | string | The API Key. Begins `ak_`. |
| `starting_after` | query | no | string | ID of the licensee after which to list results. Pass the `id` of the last licensee on the previous page. |
| `user_token` | query | no | string | A secret key used to manage your account and API Keys. It was previously called the user token. |
| `limit` | query | no | integer | Specifies the maximum number of records to retrieve. |
| `query` | query | no | string | Filter results by licensee name. `q` is accepted as an alias. |

## Request Samples

**curl**

```bash
curl -G 'https://api.ideal-postcodes.co.uk/v1/keys/ak_test/licensees' \
  -d 'user_token=uk_secret'
```

**JavaScript**

```javascript
import { createIdpcClient, listLicensees } from '@ideal-postcodes/sdk';

const client = createIdpcClient({ apiKey: 'ak_test', userToken: 'uk_secret' });

const { data } = await listLicensees({
  client,
  path: { key: 'ak_test' },
});
```

**Python**

```python
# pip install ideal-postcodes
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    result = client.list_licensees("ak_test", user_token="uk_secret")
```

**Ruby**

```ruby
# gem install ideal_postcodes
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test", management_key: "uk_secret")
result = client.list_licensees("ak_test").result
```

**PHP**

```php
<?php
// composer require ideal-postcodes/sdk
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test', 'uk_secret');
$result = $client->listLicensees('ak_test')->result;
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
	res, err := client.ListLicensees(context.Background(), "ak_test", nil)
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

var response = await client.ListLicenseesAsync("ak_test");

foreach (var licensee in response.Result.Licensees)
{
    Console.WriteLine($"{licensee.Name}: {licensee.Key}");
}
```

**Rust**

```rust
// cargo add ideal-postcodes tokio --features tokio/full
use ideal_postcodes::Client;
use ideal_postcodes::requests::ListLicensees;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_secret").build()?;
    let request = ListLicensees::new("ak_test");
    let result = client
        .list_licensees(request)
        .await?
        .result
        .unwrap_or_default();
    for licensee in result.licensees.unwrap_or_default() {
        println!(
            "{}: {}",
            licensee.name.unwrap_or_default(),
            licensee.key.unwrap_or_default()
        );
    }
    Ok(())
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `result` | yes | object | List of licensees |
| `message` | yes | `Success` |  |
| `code` | yes | `2000` |  |

## See also

- [Live docs](https://docs.ideal-postcodes.co.uk/docs/api/list-licensees)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/index.md)
