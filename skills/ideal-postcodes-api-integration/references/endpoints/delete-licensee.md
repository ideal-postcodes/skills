# Cancel Licensee

**Endpoint:** `DELETE /keys/{key}/licensees/{licensee}`

**Operation ID:** `DeleteLicensee`

**Tags:** Licensees

Cancels a licensee. Its key stops working and it drops out of the licensee list. Contact us to reverse it.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `key` | path | yes | string | The API Key. Begins `ak_`. |
| `licensee` | path | yes | string | Uniquely identifies a licensee. |
| `user_token` | query | no | string | A secret key used to manage your account and API Keys. It was previously called the user token. |

## Request Samples

**curl**

```bash
curl -X DELETE 'https://api.ideal-postcodes.co.uk/v1/keys/ak_test/licensees/sl_ijoiqsxeQgXW2gkiE0X94?user_token=uk_secret'
```

**JavaScript**

```javascript
import { createIdpcClient, deleteLicensee } from '@ideal-postcodes/sdk';

const client = createIdpcClient({ apiKey: 'ak_test', userToken: 'uk_secret' });

const { data } = await deleteLicensee({
  client,
  path: { key: 'ak_test', licensee: 'sl_ijoiqsxeQgXW2gkiE0X94' },
});
```

**Python**

```python
# pip install ideal-postcodes
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    result = client.delete_licensee("ak_test", "sl_ijoiqsxeQgXW2gkiE0X94", user_token="uk_secret")
```

**Ruby**

```ruby
# gem install ideal_postcodes
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test", management_key: "uk_secret")
result = client.delete_licensee("ak_test", "sl_ijoiqsxeQgXW2gkiE0X94").result
```

**PHP**

```php
<?php
// composer require ideal-postcodes/sdk
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test', 'uk_secret');
$result = $client->deleteLicensee('ak_test', 'sl_ijoiqsxeQgXW2gkiE0X94')->result;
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
	res, err := client.DeleteLicensee(context.Background(), "ak_test", "sl_ijoiqsxeQgXW2gkiE0X94")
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

var response = await client.DeleteLicenseeAsync("ak_test", "sl_ijoiqsxeQgXW2gkiE0X94");

Console.WriteLine($"Deleted: {response.Result.Deleted}");
```

**Rust**

```rust
// cargo add ideal-postcodes tokio --features tokio/full
use ideal_postcodes::Client;
use ideal_postcodes::requests::DeleteLicensee;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_secret").build()?;
    let request = DeleteLicensee::new("ak_test", "sl_ijoiqsxeQgXW2gkiE0X94");
    let result = client
        .delete_licensee(request)
        .await?
        .result
        .unwrap_or_default();
    println!("Deleted: {}", result.deleted.unwrap_or_default());
    Ok(())
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `result` | yes | object |  |
| `code` | yes | `2000` |  |
| `message` | yes | `Success` |  |

## See also

- [Live docs](https://docs.ideal-postcodes.co.uk/docs/api/delete-licensee)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/index.md)
