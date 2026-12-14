# `client.resolve_place()`

Returns the full place for a place ID taken from a `/places` suggestion.

On top of the fields carried by the suggestion, the response adds coordinates, language and the underlying dataset record.

Each request decrements your lookup balance. An unknown ID returns `404`.

## Endpoint

`GET /places/{place}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/resolve-place) for this endpoint.

## Signature

```rust
pub async fn resolve_place(&self, request: requests::ResolvePlace) -> Result<models::ResolvePlaceResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::ResolvePlace` | yes | Path parameters and required values are arguments of `ResolvePlace::new`; set the others with the setter of the same name. |
| `place` | `String` | yes | Argument of `ResolvePlace::new`. ID of place suggestion |

## Query parameters

Required parameters are arguments of the request's `new`; set the others with the setter of the same name.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `tags` | `String` | no | A comma separated list of tags to query over. |

## Response

`models::ResolvePlaceResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="resolve-place.rs"
//! Retrieve a place.

use ideal_postcodes::Client;
use ideal_postcodes::requests::ResolvePlace;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let response = client
        .resolve_place(ResolvePlace::new("geonames_7296662"))
        .await?;
    let place = response.result.unwrap_or_default();
    println!(
        "{} ({})",
        place.descriptive_name.unwrap_or_default(),
        place.country_iso.unwrap_or_default()
    );
    if let (Some(latitude), Some(longitude)) = (place.latitude, place.longitude) {
        println!("{latitude}, {longitude}");
    }
    Ok(())
}
```
