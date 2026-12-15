# Email Validation

**Endpoint:** `GET /emails`

**Operation ID:** `EmailValidation`

**Tags:** Emails

Validates an email address and reports whether it is deliverable.

Requires an API key licensed for email validation. A query over 320 characters is rejected.

A validated address decrements your lookup balance. An address the API cannot check returns `unknown` and costs no lookup. An address whose domain does not resolve, or publishes no MX records, returns `not_deliverable` and also costs no lookup. Only those two domain failures populate `suggestions`. Every other response returns an empty list.

Use `test@iddqd.org` to test your integration. It always returns the same `deliverable` response, costs no lookup and works on a key without email validation. The query is matched ignoring case and surrounding whitespace.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `query` | query | yes | string | Specifies the email address to validate |
| `tags` | query | no | string | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |

## Request Samples

**curl**

```bash
curl -G 'https://api.ideal-postcodes.co.uk/v1/emails' \
  -d 'api_key=ak_test' \
  --data-urlencode 'query=test@iddqd.org'
```

**JavaScript**

```javascript
import { createIdpcClient, emailValidation } from '@ideal-postcodes/sdk';

const client = createIdpcClient({ apiKey: 'ak_test' });

const { data } = await emailValidation({
  client,
  query: { query: 'test@iddqd.org' },
});
```

**Python**

```python
# pip install ideal-postcodes
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    result = client.email_validation(query="test@iddqd.org")
```

**Ruby**

```ruby
# gem install ideal_postcodes
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")
result = client.email_validation(query: "test@iddqd.org").result
```

**PHP**

```php
<?php
// composer require ideal-postcodes/sdk
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test');
$result = $client->emailValidation(['query' => 'test@iddqd.org'])->result;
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
	res, err := client.EmailValidation(context.Background(), "test@iddqd.org", nil)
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

var response = await client.EmailValidationAsync(new EmailValidationParams("foo@domain.com"));

if (response.Result is Email result)
{
    Console.WriteLine($"{result.Result}, deliverable: {result.Deliverable}");
}
else
{
    Console.WriteLine("Deliverability unknown");
}
```

**Rust**

```rust
// cargo add ideal-postcodes tokio --features tokio/full
use ideal_postcodes::Client;
use ideal_postcodes::models::EmailResponseResult;
use ideal_postcodes::requests::EmailValidation;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = EmailValidation::new("foo@domain.com");
    let response = client.email_validation(request).await?;
    match response.result {
        Some(EmailResponseResult::Email(email)) => {
            println!("Deliverable: {}", email.deliverable.unwrap_or_default());
        }
        _ => println!("Deliverability unknown"),
    }
    Ok(())
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `code` | yes | `2000` |  |
| `message` | yes | `Success` |  |
| `result` | yes | Email \| UnknownEmail |  |

## Response Example

```json
{
  "result": {
    "result": "deliverable",
    "deliverable": true,
    "catchall": false,
    "free": false,
    "role": false,
    "disposable": false,
    "suggestions": []
  },
  "code": 2000,
  "message": "Success"
}
```

## See also

- [Live docs](https://docs.ideal-postcodes.co.uk/docs/api/email-validation)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/index.md)
