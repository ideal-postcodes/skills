# `client.key_details()`

Returns private data on a key: remaining lookups, licensed datasets, usage limits, notification settings and the search contexts the key can serve.

## Endpoint

`GET /keys/{key}/details`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/key-details) for this endpoint.

This operation needs a Management Key. Set it with `Client::builder().management_key(...)`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup).

## Signature

```rust
pub async fn key_details(&self, request: requests::KeyDetails) -> Result<models::ApiKeyDetailsResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::KeyDetails` | yes | Path parameters and required values are arguments of `KeyDetails::new`; set the others with the setter of the same name. |
| `key` | `String` | yes | Argument of `KeyDetails::new`. The API Key. Begins `ak_`. |

## Query parameters

_None._

## Response

`models::ApiKeyDetailsResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="key-details.rs"
//! Read a key's details.

use ideal_postcodes::Client;
use ideal_postcodes::requests::KeyDetails;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_test").build()?;
    let response = client.key_details(KeyDetails::new("ak_test")).await?;
    let key = response.result.unwrap_or_default();
    println!(
        "{}: {} lookups remaining",
        key.name.unwrap_or_default(),
        key.lookups_remaining.unwrap_or_default()
    );
    Ok(())
}
```
