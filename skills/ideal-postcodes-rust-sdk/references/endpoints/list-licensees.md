# `client.list_licensees()`

Returns a key's licensees, oldest first, up to 100 per request. The list omits cancelled licensees. The key must be enabled for sublicensing.

## Endpoint

`GET /keys/{key}/licensees`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/list-licensees) for this endpoint.

This operation needs a Management Key. Set it with `Client::builder().management_key(...)`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup).

## Signature

```rust
pub async fn list_licensees(&self, request: requests::ListLicensees) -> Result<models::LicenseesResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::ListLicensees` | yes | Path parameters and required values are arguments of `ListLicensees::new`; set the others with the setter of the same name. |
| `key` | `String` | yes | Argument of `ListLicensees::new`. The API Key. Begins `ak_`. |

## Query parameters

Required parameters are arguments of the request's `new`; set the others with the setter of the same name.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `starting_after` | `String` | no | ID of the licensee after which to list results. Pass the `id` of the last licensee on the previous page. |
| `limit` | `i64` | no | Specifies the maximum number of records to retrieve. |
| `query` | `String` | no | Filter results by licensee name. `q` is accepted as an alias. |

## Response

`models::LicenseesResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="list-licensees.rs"
//! List a key's licensees.

use ideal_postcodes::Client;
use ideal_postcodes::requests::ListLicensees;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_test").build()?;
    let request = ListLicensees::new("ak_test").limit(10);
    let result = client
        .list_licensees(request)
        .await?
        .result
        .unwrap_or_default();
    for licensee in result.licensees.unwrap_or_default() {
        println!(
            "{}: {} ({})",
            licensee.id.unwrap_or_default(),
            licensee.name.unwrap_or_default(),
            licensee.key.unwrap_or_default()
        );
    }
    println!("More pages: {}", result.has_more.unwrap_or_default());
    Ok(())
}
```
