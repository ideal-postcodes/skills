# `client.update_config()`

Replaces a configuration's payload and returns the updated configuration. The name is fixed at creation.

## Endpoint

`POST /keys/{key}/configs/{config}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/update-config) for this endpoint.

This operation needs a Management Key. Set it with `Client::builder().management_key(...)`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup).

## Signature

```rust
pub async fn update_config(&self, request: requests::UpdateConfig) -> Result<models::ConfigResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::UpdateConfig` | yes | Path parameters and required values are arguments of `UpdateConfig::new`; set the others with the setter of the same name. |
| `key` | `String` | yes | Argument of `UpdateConfig::new`. The API Key. Begins `ak_`. |
| `config` | `String` | yes | Argument of `UpdateConfig::new`. User-provided configuration object name. |

## Query parameters

_None._

## Request body

Required fields are arguments of the request's `new`; set the others with the setter of the same name. The client sends them as a JSON body.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `payload` | `String` | no | A serialised payload of up to `65536` characters |

## Response

`models::ConfigResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="update-config.rs"
//! Update a config.

use ideal_postcodes::Client;
use ideal_postcodes::requests::UpdateConfig;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_test").build()?;
    let request =
        UpdateConfig::new("ak_test", "woocommerce").payload(r#"{"removeOrganisation":true}"#);
    let config = client
        .update_config(request)
        .await?
        .result
        .unwrap_or_default();
    println!(
        "{} updated {}",
        config.name.unwrap_or_default(),
        config.updated_at.unwrap_or_default()
    );
    Ok(())
}
```
