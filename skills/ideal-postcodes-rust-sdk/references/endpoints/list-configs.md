# `client.list_configs()`

Returns every configuration stored against a key, oldest first.

## Endpoint

`GET /keys/{key}/configs`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/list-configs) for this endpoint.

This operation needs a Management Key. Set it with `Client::builder().management_key(...)`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup).

## Signature

```rust
pub async fn list_configs(&self, request: requests::ListConfigs) -> Result<models::ConfigsResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::ListConfigs` | yes | Path parameters and required values are arguments of `ListConfigs::new`; set the others with the setter of the same name. |
| `key` | `String` | yes | Argument of `ListConfigs::new`. The API Key. Begins `ak_`. |

## Query parameters

_None._

## Response

`models::ConfigsResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="list-configs.rs"
//! List a key's configs.

use ideal_postcodes::Client;
use ideal_postcodes::requests::ListConfigs;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_test").build()?;
    let result = client
        .list_configs(ListConfigs::new("ak_test"))
        .await?
        .result
        .unwrap_or_default();
    for config in result.configs.unwrap_or_default() {
        println!(
            "{} updated {}",
            config.name.unwrap_or_default(),
            config.updated_at.unwrap_or_default()
        );
    }
    Ok(())
}
```
