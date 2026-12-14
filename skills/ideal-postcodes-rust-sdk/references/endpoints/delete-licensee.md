# `client.delete_licensee()`

Cancels a licensee. Its key stops working and it drops out of the licensee list. Contact us to reverse it.

## Endpoint

`DELETE /keys/{key}/licensees/{licensee}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/delete-licensee) for this endpoint.

This operation needs a Management Key. Set it with `Client::builder().management_key(...)`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup).

## Signature

```rust
pub async fn delete_licensee(&self, request: requests::DeleteLicensee) -> Result<models::DeleteLicenseeResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::DeleteLicensee` | yes | Path parameters and required values are arguments of `DeleteLicensee::new`; set the others with the setter of the same name. |
| `key` | `String` | yes | Argument of `DeleteLicensee::new`. The API Key. Begins `ak_`. |
| `licensee` | `String` | yes | Argument of `DeleteLicensee::new`. Uniquely identifies a licensee. |

## Query parameters

_None._

## Response

`models::DeleteLicenseeResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="delete-licensee.rs"
//! Delete a licensee.

use ideal_postcodes::Client;
use ideal_postcodes::requests::DeleteLicensee;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder().management_key("uk_test").build()?;
    let request = DeleteLicensee::new("ak_test", "56a11209ebe230380bf104c3");
    let deleted = client
        .delete_licensee(request)
        .await?
        .result
        .unwrap_or_default();
    println!("Deleted: {}", deleted.deleted.unwrap_or_default());
    Ok(())
}
```
