# `client.resolve_address()`

Returns the complete address for an autocomplete suggestion, identified by its address ID.

This is the step of the autocomplete flow that costs a lookup. Fetching suggestions does not draw on your balance.

The API returns resolved addresses, including addresses outside the UK, in a UK format (up to 3 address lines) using UK nomenclature such as postcode and county.

An ID that matches no address returns `404`.

## Endpoint

`GET /autocomplete/addresses/{address}/gbr`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/resolve-address) for this endpoint.

## Signature

```rust
pub async fn resolve_address(&self, request: requests::ResolveAddress) -> Result<models::GbrResolveAddressResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::ResolveAddress` | yes | Path parameters and required values are arguments of `ResolveAddress::new`; set the others with the setter of the same name. |
| `address` | `String` | yes | Argument of `ResolveAddress::new`. ID of address suggestion provided by the API to fully resolve. |

## Query parameters

Required parameters are arguments of the request's `new`; set the others with the setter of the same name.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `tags` | `String` | no | A comma separated list of tags to query over. |
| `remove_organisation` | `bool` | no | Removes organisation and department names from the address lines (`line_1`, `line_2`, ...). Remaining lines move up. Useful when delivering to people rather than businesses. |

## Response

`models::GbrResolveAddressResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="resolve-address.rs"
//! Retrieve the full address of an autocomplete suggestion.

use ideal_postcodes::Client;
use ideal_postcodes::requests::ResolveAddress;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let response = client
        .resolve_address(ResolveAddress::new("paf_2670849"))
        .await?;
    let address = response.result.unwrap_or_default();
    println!("{}", address.line_1.unwrap_or_default());
    println!(
        "{}, {}",
        address.post_town.unwrap_or_default(),
        address.postcode.unwrap_or_default()
    );
    if let (Some(uprn), Some(dataset)) = (address.uprn, address.dataset) {
        println!("UPRN {uprn} from {dataset}");
    }
    Ok(())
}
```
