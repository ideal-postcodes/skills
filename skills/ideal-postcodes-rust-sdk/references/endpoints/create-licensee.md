# `client.create_licensee()`

Creates a licensee on a key and returns it with its generated `sl_` key. The key must be enabled for sublicensing.

## Endpoint

`POST /keys/{key}/licensees`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/create-licensee) for this endpoint.

This operation needs a Management Key. Set it with `Client::builder().management_key(...)`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup).

## Signature

```rust
pub async fn create_licensee(&self, request: requests::CreateLicensee) -> Result<models::LicenseeResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::CreateLicensee` | yes | Path parameters and required values are arguments of `CreateLicensee::new`; set the others with the setter of the same name. |
| `key` | `String` | yes | Argument of `CreateLicensee::new`. The API Key. Begins `ak_`. |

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
| `daily` | `requests::CreateLicenseeDaily` | no |  |

## Response

`models::LicenseeResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="create-licensee.rs"
//! Create a licensee.

use ideal_postcodes::Client;
use ideal_postcodes::requests::CreateLicensee;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_test").build()?;
    let request = CreateLicensee::new("ak_test")
        .name("Acme Ltd")
        .address("9 Malyons Road, Swanley")
        .postcode("BR8 7RE")
        .whitelist(["https://www.acme.example"]);
    let licensee = client
        .create_licensee(request)
        .await?
        .result
        .unwrap_or_default();
    println!("Licensee key: {}", licensee.key.unwrap_or_default());
    Ok(())
}
```
