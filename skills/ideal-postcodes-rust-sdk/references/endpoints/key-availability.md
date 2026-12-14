# `client.key_availability()`

Returns public information on an API Key: whether it can be used right now (`available`), the search contexts the key is licensed for (`contexts`) and the context that best matches the caller's IP address (`context`).

The endpoint accepts API Keys (beginning `ak_`) and sub-licensed keys (beginning `sl_`), and needs no Management Key.

A key that exists but cannot be used, because it has no lookups left or has breached a limit, returns `200` with `"available": false`. An unknown or malformed key returns an error.

Supply a valid Management Key and the endpoint returns the key's private details instead, as `GET /keys/{key}/details` does. A Management Key that does not own the key is rejected.

## Endpoint

`GET /keys/{key}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/key-availability) for this endpoint.

## Signature

```rust
pub async fn key_availability(&self, request: requests::KeyAvailability) -> Result<models::ApiKeyResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::KeyAvailability` | yes | Path parameters and required values are arguments of `KeyAvailability::new`; set the others with the setter of the same name. |
| `key` | `String` | yes | Argument of `KeyAvailability::new`. The API Key. Begins `ak_`. |

## Query parameters

_None._

## Response

`models::ApiKeyResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="key-availability.rs"
//! Check whether a key can make lookups.

use ideal_postcodes::Client;
use ideal_postcodes::requests::KeyAvailability;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let response = client
        .key_availability(KeyAvailability::new("ak_test"))
        .await?;
    let key = response.result.unwrap_or_default();
    println!("Available: {}", key.available.unwrap_or_default());
    println!("Context: {}", key.context.unwrap_or_default());
    Ok(())
}
```
