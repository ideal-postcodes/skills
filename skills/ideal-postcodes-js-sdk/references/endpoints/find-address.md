# `findAddress`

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

## Import

```ts
import { findAddress } from "@ideal-postcodes/sdk";
```

## Path parameters

_None._

## Query parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `api_key` | `string` | no | Your unique identifier that allows access to our APIs. Begins `ak_`. Available from your dashboard. |
| `query` | `string` | no | The partial address string entered by the user to autocomplete. |
| `dataset` | `Array<Dataset>` | no | Comma-separated list of datasets to search within. Filters results to only include addresses from the specified datasets. Useful for keys with multiple overlapping datasets enabled (e.g. `paf` and `abp`). |
| `context` | `string` | no | Limits search results, typically within a country. |
| `limit` | `number` | no | Specifies the maximum number of records to retrieve. By default the limit is 10. Requesting a larger result set adds latency. A value above 100 is reduced to 100 without an error. |
| `bias_lonlat` | `string` | no | Bias search to a geospatial circle determined by an origin and radius in metres. Max radius is `50000`. Uses the format bias_lonlat=[longitude],[latitude],[radius in metres]. Only one geospatial bias may be provided. |
| `bias_ip` | `"true"` | no | Biases search based on approximate geolocation of IP address. Set to `true` to enable. |
| `box` | `string` | no | Restrict search to a geospatial box determined by the "top-left" and "bottom-right" geolocations. Supply 4 comma-separated values ordered `top_left_lon,top_left_lat,bottom_right_lon,bottom_right_lat`. The top-left longitude must be less than the bottom-right longitude, and the top-left latitude greater than the bottom-right latitude. A box which fails either check is ignored. Only one geospatial box can be provided. |
| `postcode_outward` | `string` | no | Restrict result set to addresses with a matching outward code. The outward code is the first half of a postcode. E.g. the outward code for `SW1A 2AA` is `SW1A`. |
| `postcode` | `string` | no | Restrict result set to matching postcodes only. Can be combined with query to perform a postcode and building number or name search. |
| `postcode_area` | `string` | no | Postcode area represents the first one or two non-numeric characters of a postcode. E.g. the postcode area of `SW1A 2AA` is `SW`. Can be combined with query to perform a postcode and building search. |
| `postcode_sector` | `string` | no | Postcode sector is the outward code plus first numeric of the inward code. E.g. postcode sector of `SW1A 2AA` is `SW1A 2` |
| `post_town` | `string` | no | Restrict addresses to matching town, city or other locality identifier. |
| `uprn` | `number` | no | Does not accept comma-separated terms. Only a single term is permitted. |
| `country` | `string` | no | Filters by country name. In the GBR context, the country is never United Kingdom. It is England, Scotland, Wales, Northern Ireland, Jersey, Guernsey or Isle of Man. |
| `postcode_type` | `string` | no | Useful for separating organisational and residential addresses. |
| `su_organisation_indicator` | `string` | no | Useful for separating organisational and residential addresses. |
| `bias_postcode_outward` | `string` | no | Boosts addresses with a matching outward code. The outward code is the first half of a postcode. For instance, the outward code of `SW1A 2AA` is `SW1A`. |
| `bias_postcode` | `string` | no | Boost addresses which match postcode. Can be combined with query to perform a postcode and building number or name search. |
| `bias_postcode_area` | `string` | no | Boosts if the first one or two non-numeric characters of a postcode match The postcode areas of SW1A 2AA and N1 6RT are SW and N respectively. |
| `bias_postcode_sector` | `string` | no | Boost postcode sector matches. The postcode sector comprises the outward code plus first numeric of the inward code. |
| `bias_post_town` | `string` | no | Biases results to matching town, city or other locality name. |
| `bias_thoroughfare` | `string` | no | Bias by street or thoroughfare name. |
| `bias_country` | `string` | no | Possible values are England, Scotland, Wales, Northern Ireland, Jersey, Guernsey and Isle of Man. |
| `postal_code` | `string` | no | Restrict results to addresses with a matching full postal code. Case, spaces and hyphens are ignored. For US addresses the full postal code is the nine-digit ZIP+4 (`941021234`); filter on `postal_code_3` for a five-digit ZIP. |
| `postal_code_2` | `string` | no | Restrict results to addresses whose postal code starts with the given segment. For US addresses this is the three-digit ZIP prefix (sectional center), e.g. `941` for San Francisco. |
| `postal_code_3` | `string` | no | Restrict results to addresses with a matching short postal code. For US addresses this is the five-digit ZIP code. |
| `city` | `string` | no | Restrict results to addresses in the named city, town or locality. Case, spaces and accents are ignored, so `San Francisco` and `sanfrancisco` match the same addresses. |
| `state` | `string` | no | Restrict results to addresses in the named state, province or region, e.g. `California`. Case and spaces are ignored. |
| `state_code` | `string` | no | Restrict results to addresses with a matching state or region code, e.g. the two-letter USPS state abbreviation `CA`. Case is ignored. |
| `bias_postal_code` | `string` | no | Boost addresses with a matching full postal code (nine-digit ZIP+4 for US addresses). Unmatched addresses still appear, ranked lower. |
| `bias_postal_code_2` | `string` | no | Boost addresses whose postal code starts with the given segment (three-digit ZIP prefix for US addresses). |
| `bias_postal_code_3` | `string` | no | Boost addresses with a matching short postal code (five-digit ZIP for US addresses). |
| `bias_city` | `string` | no | Boost addresses in the named city, town or locality. Case, spaces and accents are ignored. |
| `bias_state` | `string` | no | Boost addresses in the named state, province or region. |
| `bias_state_code` | `string` | no | Boost addresses with a matching state or region code, e.g. `CA`. |
| `is_pobox` | `"true" \| "false"` | no | `true` restricts results to PO Box addresses; `false` excludes them. For US addresses this is derived from the USPS record type (`P`). |
| `is_business` | `"true" \| "false"` | no | `true` restricts results to business addresses; `false` excludes them. For US addresses this is derived from the USPS record type (`F`, a firm record). |

## Response type

```ts
import type { FindAddressResponse } from "@ideal-postcodes/sdk";
```

## Errors

HTTP errors throw an `ApiError` with the HTTP `status` and the API error `code` and `message`. Network failures and aborts reject with the runtime's native error. Pass `throwOnError: false` to get `{ data, error }` instead. See [error handling](../errors.md).

## Example

```ts title="find-address.ts"
import { createIdpcClient, findAddress } from "@ideal-postcodes/sdk";

export const example = async () => {
  const client = createIdpcClient({ apiKey: "ak_test" });
  const { data } = await findAddress({
    client,
    query: { query: "9 Malyons Road" },
  });
  return data;
};
```
