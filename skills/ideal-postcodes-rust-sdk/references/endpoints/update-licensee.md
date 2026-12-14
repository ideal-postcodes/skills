# `client.update_licensee()`

Updates a licensee's address, postcode, allowed URLs and daily limit. Returns the updated licensee. The name is fixed at creation.

## Endpoint

`POST /keys/{key}/licensees/{licensee}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/update-licensee) for this endpoint.

This operation needs a Management Key. Set it with `Client::builder().management_key(...)`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup).

## Signature

```rust
pub async fn update_licensee(&self, request: requests::UpdateLicensee) -> Result<models::LicenseeResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::UpdateLicensee` | yes | Path parameters and required values are arguments of `UpdateLicensee::new`; set the others with the setter of the same name. |
| `key` | `String` | yes | Argument of `UpdateLicensee::new`. The API Key. Begins `ak_`. |
| `licensee` | `String` | yes | Argument of `UpdateLicensee::new`. Uniquely identifies a licensee. |

## Query parameters

_None._

## Request body

Required fields are arguments of the request's `new`; set the others with the setter of the same name. The client sends them as a JSON body.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `name` | `String` | no | Licensee individual or organisation name |
| `address` | `String` | no | Licensee's first, second and third line address as well as post town concatenated by commas |
| `postcode` | `String` | no | Licensee's postcode |
| `whitelist` | `Vec<String>` | no | A list of allowed URLs. An empty list disables the check. |
| `daily` | `requests::UpdateLicenseeDaily` | no |  |

## Response

`models::LicenseeResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="update-licensee.rs"
//! Update a licensee.

use ideal_postcodes::Client;
use ideal_postcodes::requests::UpdateLicensee;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_test").build()?;
    let request = UpdateLicensee::new("ak_test", "56a11209ebe230380bf104c3").name("Acme Group Ltd");
    let licensee = client
        .update_licensee(request)
        .await?
        .result
        .unwrap_or_default();
    println!("{}", licensee.name.unwrap_or_default());
    Ok(())
}
```
