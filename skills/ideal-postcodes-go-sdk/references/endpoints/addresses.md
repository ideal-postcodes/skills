# `client.Addresses()`

Returns a list of UK addresses matching the query, ordered by relevance score. `limit` defaults to 10 and caps at 100. `page` defaults to 0.

You may only extract a single address from each request. To extract multiple addresses, you must perform an individual request for each address.

If the query is a valid postcode, the API returns the whole address list for that postcode and raises the limit to 100. Use `page` to reach the rest of a postcode holding more than 100 premises. You cannot page beyond 10,000 results.

Your key needs at least one of PAF, Multiple Residence, Not Yet Built, PAF Alias, PAF Welsh, AddressBase or AddressBase Premium. Without one the request is rejected.

A request that returns at least one address costs a lookup. Empty result sets are free.

## Reverse geocoding

Return the addresses around a point with the `lon` and `lat` parameters. The search radius is 100m and the API sorts addresses by distance from the point.

## Filters

Narrow your results with filter parameters that correspond with an address attribute.

For instance, a `postcode` filter of `sw1a2aa` restricts results to postcode `SW1A 2AA`.

If a filter term is invalid, such as a `postcode` of `SW1A2AAA`, the API returns an empty result set and charges no lookup.

You can also scope using multiple terms for the same filter with a comma-separated list of terms. For example, a `postcode_outward` of `e1,e2,e3` restricts results to the E1, E2 and E3 outward codes. Multiple terms are `OR`'ed, i.e. the matching result sets are combined.

All filters can accept multiple terms unless stated otherwise below.

Multiple filters can also be combined. For example, `su_organisation_indicator` set to `Y` with `postcode_area` set to `n` restricts results to small user organisations in the N postcode area. Multiple filters are `AND`'ed, i.e. each additional filter narrows the result set.

A combined maximum of 8 terms is allowed across all filters.

## Biases

You can boost address results that correspond with a given address attribute. All bias searches are prefixed with `bias_`.

Biased searches, unlike filtered searches, still allow unmatched addresses to appear. They rank lower.

For instance, you can boost addresses in postcode areas `SW` and `SE` by setting `bias_postcode_area` to `SW,SE`.

If a bias term is invalid, such as a `bias_postcode` of `SW1A2AAA`, no bias is applied.

You may scope using multiple terms for the same bias with a comma-separated list of terms. For example, a `bias_postcode_outward` of `e1,e2,e3` prefers results in the `E1`, `E2` and `E3` outward codes.

All biases can accept multiple terms unless stated otherwise below.

A combined maximum of 5 terms is allowed across all biases.

## Search by postcode and building name or number

Search by postcode and building attribute with the `postcode` filter and the query. For example, to find "SW1A 2AA Prime Minister", set `postcode` to `sw1a2aa` and the query to `prime minister`.

Using a filter means a postcode mismatch returns no results and costs no lookup.

### Search by UPRN

Search by UPRN with the `uprn` filter and no query. For example, set `uprn` to `100`.

## Endpoint

`GET /addresses`

## Signature

```go
func (c *Client) Addresses(ctx context.Context, params *AddressesParams) (*AddressResponse, error)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `ctx` | `context.Context` | yes | Cancels the request and sets its deadline. |
| `params` | `*AddressesParams` | no | Optional query parameters, or nil. Fields under [Query Parameters](#query-parameters). |

## Query parameters

A required parameter is a method argument. Set the rest as fields of `params`, named in Studly case (`post_town` is `PostTown`); a field left at its zero value is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `string` | no | Specifies the address to query. |
| `limit` | `int` | no | Specifies the maximum number of records to retrieve. |
| `page` | `int` | no | 0-indexed indicator of the page of results to receive. Virtually all postcode results are returned on page 0. |
| `filter` | `string` | no | Comma-separated list of the address elements to return. |
| `lon` | `float64` | no | Longitude query for reverse geocoding. |
| `lat` | `float64` | no | Latitude query for reverse geocoding. |
| `postcode_outward` | `string` | no | Restrict result set to addresses with a matching outward code. |
| `postcode` | `string` | no | Restrict result set to matching postcodes only. Can be combined with query to perform a postcode and building number or name search. |
| `postcode_area` | `string` | no | Postcode area represents the first one or two non-numeric characters of a postcode. E.g. the postcode area of `SW1A 2AA` is `SW`. |
| `postcode_sector` | `string` | no | Postcode sector is the outward code plus first numeric of the inward code. E.g. postcode sector of `SW1A 2AA` is `SW1A 2` |
| `post_town` | `string` | no | Restrict addresses to matching town, city or other locality identifier. |
| `uprn` | `int` | no | Does not accept comma-separated terms. Only a single term is permitted. |
| `country` | `string` | no | Filters by country name. |
| `postcode_type` | `string` | no | Useful for separating organisational and residential addresses. |
| `su_organisation_indicator` | `string` | no | Useful for separating organisational and residential addresses. |
| `box` | `string` | no | Restrict search to a geospatial box determined by the "top-left" and "bottom-right" geolocations. |
| `bias_postcode_outward` | `string` | no | Boosts addresses with a matching outward code. The outward code is the first half of a postcode. For instance, the outward code of `SW1A 2AA` is `SW1A`. |
| `bias_postcode` | `string` | no | Boost addresses which match postcode. Can be combined with query to perform a postcode and building number or name search. |
| `bias_postcode_area` | `string` | no | Boosts if the first one or two non-numeric characters of a postcode match |
| `bias_postcode_sector` | `string` | no | Boost postcode sector matches. The postcode sector comprises the outward code plus first numeric of the inward code. |
| `bias_post_town` | `string` | no | Biases results to matching town, city or other locality name. |
| `bias_thoroughfare` | `string` | no | Bias by street or thoroughfare name. |
| `bias_country` | `string` | no | Possible values are England, Scotland, Wales, Northern Ireland, Jersey, Guernsey and Isle of Man. |
| `bias_lonlat` | `string` | no | Bias search to a geospatial circle determined by an origin and radius in metres. Max radius is `50000`. Uses the format bias_lonlat=[longitude],[latitude],[radius in metres]. Only one geospatial bias may be provided. |
| `tags` | `string` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |
| `remove_organisation` | `bool` | no | Removes organisation and department names from the address lines (`line_1`, `line_2`, ...). Remaining lines move up. Useful when delivering to people rather than businesses. |
| `dataset` | `[]string` | no | Comma-separated list of datasets to search within. |

## Response

`*idealpostcodes.AddressResponse`. Fields the API may leave out or send as null are pointers. `RawJSON()` returns the body as received. See [responses](../responses.md).

## Errors

An HTTP error returns `*idealpostcodes.APIError` with the HTTP status, the API error code and the body; match it with `errors.AsType`. A transport failure returns the `net/http` error, wrapped. See [error handling](../errors.md).

## Example

```go title="addresses/main.go"
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	res, err := client.Addresses(context.Background(), &idealpostcodes.AddressesParams{
		Query: "9 Malyons Road, Swanley",
		Limit: 5,
	})
	if err != nil {
		log.Fatal(err)
	}
	for _, address := range res.Result.Hits {
		fmt.Printf("%s, %s, %s\n", address.Line1, address.PostTown, address.Postcode)
	}
	fmt.Println(res.Result.Total, "addresses matched")
}
```
