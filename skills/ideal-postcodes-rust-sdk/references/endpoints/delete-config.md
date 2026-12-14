# `client.delete_config()`

Permanently deletes a configuration object.

## Endpoint

`DELETE /keys/{key}/configs/{config}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/delete-config) for this endpoint.

This operation needs a Management Key. Set it with `Client::builder().management_key(...)`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup).

## Signature

```rust
pub async fn delete_config(&self, request: requests::DeleteConfig) -> Result<models::DeleteConfigResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::DeleteConfig` | yes | Path parameters and required values are arguments of `DeleteConfig::new`; set the others with the setter of the same name. |
| `key` | `String` | yes | Argument of `DeleteConfig::new`. The API Key. Begins `ak_`. |
| `config` | `String` | yes | Argument of `DeleteConfig::new`. User-provided configuration object name. |

## Query parameters

_None._

## Response

`models::DeleteConfigResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="delete-config.rs"
//! Delete a config.

use ideal_postcodes::Client;
use ideal_postcodes::requests::DeleteConfig;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_test").build()?;
    let request = DeleteConfig::new("ak_test", "woocommerce");
    let deleted = client
        .delete_config(request)
        .await?
        .result
        .unwrap_or_default();
    println!("Deleted: {}", deleted.deleted.unwrap_or_default());
    Ok(())
}
```
