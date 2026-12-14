# `client.update_key_details()`

Updates a key's settings and returns its private details. Only the fields you send change. A key on an unlimited plan ignores changes to `datasets`, `daily_limit` and `monthly_limit`. Datasets set by your plan cannot be changed here: sending one with a different value returns a 400.

## Endpoint

`PUT /keys/{key}/details`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/update-key-details) for this endpoint.

This operation needs a Management Key. Set it with `Client::builder().management_key(...)`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup).

## Signature

```rust
pub async fn update_key_details(&self, request: requests::UpdateKeyDetails) -> Result<models::ApiKeyDetailsResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::UpdateKeyDetails` | yes | Path parameters and required values are arguments of `UpdateKeyDetails::new`; set the others with the setter of the same name. |
| `key` | `String` | yes | Argument of `UpdateKeyDetails::new`. The API Key. Begins `ak_`. |

## Query parameters

_None._

## Request body

Required fields are arguments of the request's `new`; set the others with the setter of the same name. The client sends them as a JSON body.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `name` | `String` | no | A name for the key |
| `daily_limit` | `requests::UpdateKeyDetailsDailyLimit` | no |  |
| `monthly_limit` | `requests::UpdateKeyDetailsMonthlyLimit` | no |  |
| `individual_limit` | `requests::UpdateKeyDetailsIndividualLimit` | no |  |
| `allowed_urls` | `Vec<String>` | no | A list of allowed URLs. An empty list disables the check. Up to 10 allowed. |
| `redact_days` | `i64` | no | Number of days to preserve personal data stored in your key usage history. Set to 0 to prevent personal data storage |
| `notifications` | `requests::UpdateKeyDetailsNotifications` | no |  |
| `ip_forwarding` | `bool` | no | Accept IP addresses forwarded in the `IDPC-Source-IP` header |
| `datasets` | `requests::UpdateKeyDetailsDatasets` | no | Datasets you can switch on or off for this key. Datasets set by your plan (`paf`, `mr`, `nyb`, `ecad`, `ecaf`) cannot be changed here: sending one with a different value returns a 400. |

## Response

`models::ApiKeyDetailsResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="update-key-details.rs"
//! Update a key's name and allowed URLs.

use ideal_postcodes::Client;
use ideal_postcodes::requests::UpdateKeyDetails;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_test").build()?;
    let request = UpdateKeyDetails::new("ak_test")
        .name("Checkout")
        .allowed_urls(["https://www.example.com"]);
    let response = client.update_key_details(request).await?;
    println!(
        "{}",
        response.result.unwrap_or_default().name.unwrap_or_default()
    );
    Ok(())
}
```
