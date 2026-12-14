# `client.retrieve_config()`

Returns a configuration by name. This request needs no `user_token`, so a browser integration can read its own configuration at runtime.

## Endpoint

`GET /keys/{key}/configs/{config}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/retrieve-config) for this endpoint.

## Signature

```rust
pub async fn retrieve_config(&self, request: requests::RetrieveConfig) -> Result<models::ConfigResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::RetrieveConfig` | yes | Path parameters and required values are arguments of `RetrieveConfig::new`; set the others with the setter of the same name. |
| `key` | `String` | yes | Argument of `RetrieveConfig::new`. The API Key. Begins `ak_`. |
| `config` | `String` | yes | Argument of `RetrieveConfig::new`. User-provided configuration object name. |

## Query parameters

_None._

## Response

`models::ConfigResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="retrieve-config.rs"
//! Retrieve a config. Needs no credential.

use ideal_postcodes::Client;
use ideal_postcodes::requests::RetrieveConfig;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = RetrieveConfig::new("ak_test", "woocommerce");
    let config = client
        .retrieve_config(request)
        .await?
        .result
        .unwrap_or_default();
    println!("{}", config.payload.unwrap_or_default());
    Ok(())
}
```
