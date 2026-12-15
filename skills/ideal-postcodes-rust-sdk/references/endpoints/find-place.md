# `client.find_place()`

Returns place suggestions for a query, ranked by relevance. Places cover countries, administrative areas at every level (such as states, counties and districts), capitals and towns that are the seat of an administrative area. Other towns and villages are not covered, nor are districts within a town or city: a county seat matches, a district inside it does not. Historical places are excluded.

## Implementing place autocomplete

Retrieving a full place takes two requests:

1. Fetch suggestions from `/places`
2. Fetch the place using the `id` on a suggestion

A query returns at most 10 suggestions. An empty query returns an empty result set. Show users the `descriptive_name`. The API drops suggestions that share one, so each name in a response identifies a single place.

## Rate limiting and cost

The rate limit is 3,000 requests per 5 minutes.

`/places` does not decrement your lookup balance, but resolving a suggestion to a full place does. We rate limit and then suspend integrations that repeatedly call `/places` without resolving.

## Endpoint

`GET /places`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/find-place) for this endpoint.

## Signature

```rust
pub async fn find_place(&self, request: requests::FindPlace) -> Result<models::PlaceResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::FindPlace` | yes | Path parameters and required values are arguments of `FindPlace::new`; set the others with the setter of the same name. |

## Query parameters

Required parameters are arguments of the request's `new`; set the others with the setter of the same name.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `String` | no | Specifies the place to query. `q` is accepted as an alias. |
| `country_iso` | `String` | no | Filter by country ISO code. Uses 3-letter country code (ISO 3166-1) standard. |
| `bias_country_iso` | `String` | no | Boost addresses in the given country, as a 3-letter ISO 3166-1 code. Bias by multiple countries with a comma-separated list, e.g. `GBR,IRL`. |
| `bias_lonlat` | `String` | no | Bias search to a geospatial circle determined by an origin and radius in metres. Max radius is `50000`. Uses the format bias_lonlat=[longitude],[latitude],[radius in metres]. Only one geospatial bias may be provided. |
| `bias_ip` | `bool` | no | Biases search based on approximate geolocation of IP address. |

## Response

`models::PlaceResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](../responses.md).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](../errors.md).

## Example

```rust title="find-place.rs"
//! Autocomplete a place.

use ideal_postcodes::Client;
use ideal_postcodes::models::PlaceResultHit;
use ideal_postcodes::requests::FindPlace;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = FindPlace::new().query("Strumpshaw").country_iso("GBR");
    let result = client.find_place(request).await?.result.unwrap_or_default();
    for hit in result.hits.unwrap_or_default() {
        if let PlaceResultHit::PlaceSuggestion(place) = hit {
            println!(
                "{}: {}",
                place.id.unwrap_or_default(),
                place.descriptive_name.unwrap_or_default()
            );
        }
    }
    Ok(())
}
```
