# `client.postcodes()`

Returns the complete list of addresses for a postcode. Postcode searches are space and case insensitive.

Each request looks up one postcode. To extract the addresses for several postcodes, send one request per postcode.

Use it to power postcode-driven address searches, like [Postcode Lookup](https://docs.ideal-postcodes.co.uk/docs/postcode-lookup).

Postcode lookup covers the United Kingdom, the Republic of Ireland, the Netherlands and Singapore. The API detects the format of the postcode you submit. UK and Irish postcodes are searched by default. For a Dutch or Singapore postcode, set `context` to `NLD` or `SGP`, or to `GLOBAL` to accept any supported format.

UK postcodes need PAF, Multiple Residence, Not Yet Built, PAF Alias, PAF Welsh, AddressBase or AddressBase Premium on your key. Eircodes need ECAD or ECAF. Dutch postcodes need Kadaster. Singapore postcodes need HERE Asia Pacific. Without a matching licence the request is rejected.

An unfound postcode costs no lookup. A postcode that returns addresses costs one.

## Postcode Not Found

Invalid postcodes do not affect your lookup balance. The API returns a `404` response with this body:

```json
{
  "code": 4040,
  "message": "Postcode not found",
  "suggestions": ["SW1A 0AA"]
}
```

### Suggestions

If a postcode cannot be found, the API returns the closest matching postcodes. It corrects common errors first (e.g. mixing up `O` and `0` or `I` and `1`).

If the suggestion list is small (fewer than 3), the correct postcode is likely to be among them. Notify the user or trigger new searches immediately.

The suggestion list is empty if the postcode has deviated too far from a valid postcode format.

## Paging

A small number of postcodes return more than 100 premises. The API returns 100 addresses per page, so use `page` to paginate the result set.

## Multiple Residence

With Multiple Residence on your key, each household in a shared building is its own row after the building's PAF row. The rows share the building's `udprn` and usually its `uprn`, and differ by `umprn`. Key each row on `umprn` where it is set, not `udprn`.

## Welsh Addresses

With PAF Welsh on your key, a premise in Wales that has a Welsh address appears twice: once in English and once in Welsh (e.g. post town `Newport` and `Casnewydd`). The two rows share `udprn` and `uprn`. `language` tells them apart (`en` or `cy`). Keep one row per `udprn` and `language` pair, or filter on the language you need.

## Endpoint

`GET /postcodes/{postcode}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/postcodes) for this endpoint.

## Signature

```rust
pub async fn postcodes(&self, request: requests::Postcodes) -> Result<models::PostcodeResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::Postcodes` | yes | Path parameters and required values are arguments of `Postcodes::new`; set the others with the setter of the same name. |
| `postcode` | `String` | yes | Argument of `Postcodes::new`. Postcode to retrieve |

## Query parameters

Required parameters are arguments of the request's `new`; set the others with the setter of the same name.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `filter` | `String` | no | Comma separated whitelist of address elements to return. |
| `page` | `i64` | no | 0-indexed indicator of the page of results to receive. Virtually all postcode results are returned on page 0. |
| `tags` | `String` | no | A comma separated list of tags to query over. |
| `remove_organisation` | `bool` | no | Removes organisation and department names from the address lines (`line_1`, `line_2`, ...). Remaining lines move up. Useful when delivering to people rather than businesses. |
| `dataset` | `Vec<models::Dataset>` | no | Comma-separated list of datasets to search within. |
| `context` | `String` | no | Limits search results, typically within a country. |

## Response

`models::PostcodeResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Example

```rust title="postcodes.rs"
//! Look up the addresses at a postcode.

use ideal_postcodes::Client;
use ideal_postcodes::requests::Postcodes;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let response = client.postcodes(Postcodes::new("BR8 7RE")).await?;
    for address in response.result.unwrap_or_default() {
        println!(
            "{}, {}, {}",
            address.line_1.unwrap_or_default(),
            address.post_town.unwrap_or_default(),
            address.postcode.unwrap_or_default()
        );
    }
    Ok(())
}
```
