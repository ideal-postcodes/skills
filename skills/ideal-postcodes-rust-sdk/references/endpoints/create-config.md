# `client.create_config()`

Creates a named configuration on a key and returns it.

## Endpoint

`POST /keys/{key}/configs`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/create-config) for this endpoint.

This operation needs a Management Key. Set it with `Client::builder().management_key(...)`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup).

## Signature

```rust
pub async fn create_config(&self, request: requests::CreateConfig) -> Result<models::ConfigResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::CreateConfig` | yes | Path parameters and required values are arguments of `CreateConfig::new`; set the others with the setter of the same name. |
| `key` | `String` | yes | Argument of `CreateConfig::new`. The API Key. Begins `ak_`. |

## Query parameters

_None._

## Request body

Required fields are arguments of the request's `new`; set the others with the setter of the same name. The client sends them as a JSON body.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `name` | `String` | yes | A unique name to identify the configuration payload |
| `payload` | `String` | yes | A serialised payload of up to `65536` characters |

## Response

`models::ConfigResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="create-config.rs"
//! Create a config.

use ideal_postcodes::Client;
use ideal_postcodes::requests::CreateConfig;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_test").build()?;
    let request = CreateConfig::new("ak_test", "woocommerce", r#"{"removeOrganisation":false}"#);
    let config = client
        .create_config(request)
        .await?
        .result
        .unwrap_or_default();
    println!(
        "{} created {}",
        config.name.unwrap_or_default(),
        config.created_at.unwrap_or_default()
    );
    Ok(())
}
```
