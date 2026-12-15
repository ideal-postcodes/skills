# `client.find_address()`

Returns address suggestions for a partial address, ordered by relevance. Use it to power real-time address autofill.

To add address autocomplete to a form without calling this API directly, use [Address Finder](https://docs.ideal-postcodes.co.uk/docs/address-finder).

## API usage

Address autocomplete takes two requests:

1. Fetch address suggestions as the user types, with this request
2. Pass the `id` of the suggestion the user picks to Resolve Address for the complete address

## Context

`context` limits the search, usually to a single country. It defaults to `GBR`, and an unrecognised context falls back to that default. If your key is not licensed for the datasets covering the context, the request is rejected.

Querying a full postcode within a supported context returns the entire address list for that postcode.

## Query filters

Refine results with filter parameters. For example, a `postcode` filter of `sw1a2aa` restricts results to postcode `SW1A 2AA`.

UK filter values ignore case. Postcode and post town filters also ignore spaces, so `postcode` values `sw1a2aa` and `SW1A 2AA` are the same filter. Stripping spaces can change the meaning of a partial value: a `postcode_outward` of `TA1 2` is read as `TA12`, a different district. Send whole outward codes, sectors and postcodes.

For UK addresses, filter by town with `post_town` and by postcode with `postcode`, rather than `city` and `postal_code`.

To apply multiple terms to one filter, pass a comma-separated list. For example, a `postcode_outward` of `e1,e2,e3` combines the result sets for E1, E2 and E3. Unless otherwise specified, all filters support multiple terms.

Different filters combine with `AND` logic: `su_organisation_indicator` set to `Y` with `postcode_area` set to `n` returns small user organisations in the N postcode area only. The maximum is **8** filter terms.

The API does not check filter names or values:

- An unrecognised filter name is ignored, and results are returned as if it were absent
- A value that matches no address, such as a postcode that does not exist, returns an empty `hits` list with code `2000`

Neither returns an error or affects your lookup balance. Check parameter names against this reference, and treat an empty `hits` list after filtering as a possible bad value, not proof that no address exists.

## Address bias

Bias parameters carry the `bias_` prefix and favour addresses rather than restricting the set. For example, set `bias_postcode_area` to `SW,SE` to favour addresses in the `SW` and `SE` postcode areas.

A bias adds a fixed amount to the relevance of each matching address:

- It reorders addresses that match the query about equally well. For `downing street`, a `bias_post_town` of `Preston` brings the Preston addresses to the top
- It does not lift an address above others that match the query more closely. For `10 downing street`, a `bias_post_town` of `London` still ranks the London address, which also carries an organisation name, below closer matches in other towns
- It never adds an address that does not match the query

When results must come from an area, use a filter such as `post_town` or `postcode_area` instead.

An unrecognised bias name or a value that matches nothing has no effect and returns no error, so a misspelt bias looks like a bias that did nothing.

For UK addresses, bias by town with `bias_post_town`. `bias_city` applies to other countries only.

Multiple bias terms are allowed unless stated otherwise, with a combined maximum of **5**.

## Results

`limit` defaults to 10 and is capped at 100. A query that is a full UK postcode returns every address at that postcode, up to 100, whatever `limit` says.

Hits are ordered by relevance but carry no score, and the API returns its closest matches even for an unlikely query. A hit is a candidate, not a confirmed match. To check whether an address exists, send it to Cleanse Address, which returns a match with a confidence score or no match.

Hits that match the query about equally well have no fixed order. Identical requests may return them in a different order, and a smaller `limit` is not the start of a larger one: for `10 downing street`, the top hit at a `limit` of 5 is missing at a `limit` of 3. Request the number of suggestions you show, and do not rely on position among close matches.

## Suggestion format

The suggestion format is subject to change. We recommend using the suggestion as-is to avoid integration issues.

## Rate limiting and cost

The default rate limit is 3,000 requests per 5 minutes, counted per key and IP address. The `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` headers report where you stand.

Suggestions do not draw on your lookup balance. Resolving a suggestion to a full address costs a lookup.

Suggestions are meant to be followed by a resolve. We rate limit and then suspend integrations that repeatedly fetch suggestions without resolving any.

## Endpoint

`GET /autocomplete/addresses`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/find-address) for this endpoint.

## Signature

```rust
pub async fn find_address(&self, request: requests::FindAddress) -> Result<models::AutocompleteResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::FindAddress` | yes | Path parameters and required values are arguments of `FindAddress::new`; set the others with the setter of the same name. |

## Query parameters

Required parameters are arguments of the request's `new`; set the others with the setter of the same name.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `String` | no | The partial address string entered by the user to autocomplete. |
| `dataset` | `Vec<models::Dataset>` | no | Comma-separated list of datasets to search within. |
| `context` | `String` | no | Limits search results, typically within a country. |
| `limit` | `i64` | no | Specifies the maximum number of records to retrieve. |
| `bias_lonlat` | `String` | no | Bias search to a geospatial circle determined by an origin and radius in metres. Max radius is `50000`. Uses the format bias_lonlat=[longitude],[latitude],[radius in metres]. Only one geospatial bias may be provided. |
| `bias_ip` | `bool` | no | Biases search based on approximate geolocation of IP address. |
| `box` | `String` | no | Restrict search to a geospatial box determined by the "top-left" and "bottom-right" geolocations. |
| `postcode_outward` | `String` | no | Restrict result set to addresses with a matching outward code. |
| `postcode` | `String` | no | Restrict result set to matching postcodes only. Can be combined with query to perform a postcode and building number or name search. |
| `postcode_area` | `String` | no | Postcode area represents the first one or two non-numeric characters of a postcode. E.g. the postcode area of `SW1A 2AA` is `SW`. |
| `postcode_sector` | `String` | no | Postcode sector is the outward code plus first numeric of the inward code. E.g. postcode sector of `SW1A 2AA` is `SW1A 2` |
| `post_town` | `String` | no | Restrict addresses to matching town, city or other locality identifier. |
| `uprn` | `i64` | no | Does not accept comma-separated terms. Only a single term is permitted. |
| `country` | `String` | no | Filters by country name. |
| `postcode_type` | `String` | no | Useful for separating organisational and residential addresses. |
| `su_organisation_indicator` | `String` | no | Useful for separating organisational and residential addresses. |
| `bias_postcode_outward` | `String` | no | Boosts addresses with a matching outward code. The outward code is the first half of a postcode. For instance, the outward code of `SW1A 2AA` is `SW1A`. |
| `bias_postcode` | `String` | no | Boost addresses which match postcode. Can be combined with query to perform a postcode and building number or name search. |
| `bias_postcode_area` | `String` | no | Boosts if the first one or two non-numeric characters of a postcode match |
| `bias_postcode_sector` | `String` | no | Boost postcode sector matches. The postcode sector comprises the outward code plus first numeric of the inward code. |
| `bias_post_town` | `String` | no | Biases results to matching town, city or other locality name. |
| `bias_thoroughfare` | `String` | no | Bias by street or thoroughfare name. |
| `bias_country` | `String` | no | Possible values are England, Scotland, Wales, Northern Ireland, Jersey, Guernsey and Isle of Man. |
| `postal_code` | `String` | no | Restrict results to addresses with a matching full postal code. Case, spaces and hyphens are ignored. For US addresses the full postal code is the nine-digit ZIP+4 (`941021234`); filter on `postal_code_3` for a five-digit ZIP. |
| `postal_code_2` | `String` | no | Restrict results to addresses whose postal code starts with the given segment. For US addresses this is the three-digit ZIP prefix (sectional center), e.g. `941` for San Francisco. |
| `postal_code_3` | `String` | no | Restrict results to addresses with a matching short postal code. For US addresses this is the five-digit ZIP code. |
| `city` | `String` | no | Restrict results to addresses in the named city, town or locality. Case, spaces and accents are ignored, so `San Francisco` and `sanfrancisco` match the same addresses. |
| `state` | `String` | no | Restrict results to addresses in the named state, province or region, e.g. `California`. Case and spaces are ignored. |
| `state_code` | `String` | no | Restrict results to addresses with a matching state or region code, e.g. the two-letter USPS state abbreviation `CA`. Case is ignored. |
| `bias_postal_code` | `String` | no | Boost addresses with a matching full postal code (nine-digit ZIP+4 for US addresses). Unmatched addresses still appear, ranked lower. |
| `bias_postal_code_2` | `String` | no | Boost addresses whose postal code starts with the given segment (three-digit ZIP prefix for US addresses). |
| `bias_postal_code_3` | `String` | no | Boost addresses with a matching short postal code (five-digit ZIP for US addresses). |
| `bias_city` | `String` | no | Boost addresses in the named city, town or locality. Case, spaces and accents are ignored. |
| `bias_state` | `String` | no | Boost addresses in the named state, province or region. |
| `bias_state_code` | `String` | no | Boost addresses with a matching state or region code, e.g. `CA`. |
| `is_pobox` | `bool` | no | `true` restricts results to PO Box addresses; `false` excludes them. For US addresses this is derived from the USPS record type (`P`). |
| `is_business` | `bool` | no | `true` restricts results to business addresses; `false` excludes them. For US addresses this is derived from the USPS record type (`F`, a firm record). |

## Response

`models::AutocompleteResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](../responses.md).

## Errors

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](../errors.md).

## Example

```rust title="find-address.rs"
//! Autocomplete an address.

use ideal_postcodes::Client;
use ideal_postcodes::models::AutocompleteResultHit;
use ideal_postcodes::requests::FindAddress;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = FindAddress::new().query("9 Malyons Road").limit(5);
    let result = client
        .find_address(request)
        .await?
        .result
        .unwrap_or_default();
    for hit in result.hits.unwrap_or_default() {
        match hit {
            AutocompleteResultHit::UkAddressSuggestion(s) => {
                println!(
                    "{}: {}",
                    s.id.unwrap_or_default(),
                    s.suggestion.unwrap_or_default()
                );
            }
            AutocompleteResultHit::AddressSuggestion(s) => {
                println!(
                    "{}: {}",
                    s.id.unwrap_or_default(),
                    s.suggestion.unwrap_or_default()
                );
            }
            _ => {}
        }
    }
    Ok(())
}
```
