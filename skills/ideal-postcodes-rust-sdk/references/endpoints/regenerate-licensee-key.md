# `client.regenerate_licensee_key()`

Regenerates a licensee's key and returns the licensee with the new key. The previous key stops working immediately, so update any integration that uses it.

## Endpoint

`POST /keys/{key}/licensees/{licensee}/regenerate-key`

This operation needs a Management Key. Set it with `Client::builder().management_key(...)`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup).

## Signature

```rust
pub async fn regenerate_licensee_key(&self, request: requests::RegenerateLicenseeKey) -> Result<models::LicenseeResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::RegenerateLicenseeKey` | yes | Path parameters and required values are arguments of `RegenerateLicenseeKey::new`; set the others with the setter of the same name. |
| `key` | `String` | yes | Argument of `RegenerateLicenseeKey::new`. The API Key. Begins `ak_`. |
| `licensee` | `String` | yes | Argument of `RegenerateLicenseeKey::new`. Uniquely identifies a licensee. |

## Query parameters

_None._

## Response

`models::LicenseeResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="regenerate-licensee-key.rs"
//! Issue a new key for a licensee.

use ideal_postcodes::Client;
use ideal_postcodes::requests::RegenerateLicenseeKey;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_test").build()?;
    let request = RegenerateLicenseeKey::new("ak_test", "56a11209ebe230380bf104c3");
    let licensee = client
        .regenerate_licensee_key(request)
        .await?
        .result
        .unwrap_or_default();
    println!("New licensee key: {}", licensee.key.unwrap_or_default());
    Ok(())
}
```
