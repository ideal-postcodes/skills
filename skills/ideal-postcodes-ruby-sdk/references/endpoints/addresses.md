# `client.addresses`

Returns a list of UK addresses matching the query, ordered by relevance score. `limit` defaults to 10 and caps at 100. `page` defaults to 0.

You may only extract a single address from each request. To extract multiple addresses, you must perform an individual request for each address.

If the query is a valid postcode, the API returns the whole address list for that postcode and raises the limit to 100. Use `page` to reach the rest of a postcode holding more than 100 premises. You cannot page beyond 10,000 results.

Your key needs at least one of PAF, Multiple Residence, Not Yet Built, PAF Alias, PAF Welsh, AddressBase or AddressBase Premium. Without one the request is rejected.

A request that returns at least one address costs a lookup. Empty result sets are free.

## Reverse Geocoding

Return the addresses around a point with the `lon=` and `lat=` querystring arguments. The search radius is 100m and the API sorts addresses by distance from the point.

## Filters

Narrow your results by adding filters to your query string that correspond with an address attribute.

For instance, you can restrict to postcode `SW1A 2AA` by appending `postcode=sw1a2aa`.

If a filter term is invalid, e.g. `postcode=SW1A2AAA`, the API returns an empty result set and charges no lookup.

You can also scope using multiple terms for the same filter with a comma-separated list of terms. E.g. Restrict results to E1, E2 and E3 outward codes: `postcode_outward=e1,e2,e3`. Multiple terms are `OR`'ed, i.e. the matching result sets are combined.

All filters can accept multiple terms unless stated otherwise below.

Multiple filters can also be combined. E.g. Restrict results to small user organisations in the N postcode area: `su_organisation_indicator=Y&postcode_area=n`. Multiple filters are `AND`'ed, i.e. each additional filter narrows the result set.

A combined maximum of 8 terms is allowed across all filters.

## Biases

You can boost address results that correspond with a given address attribute. All bias searches are prefixed with `bias_`.

Biased searches, unlike filtered searches, still allow unmatched addresses to appear. They rank lower.

For instance, you can boost addresses with postcode areas `SW` and `SE` by appending `bias_postcode_area=SW,SE`.

If a bias term is invalid, e.g. `bias_postcode=SW1A2AAA`, no bias is applied.

You may scope using multiple terms for the same bias with a comma-separated list of terms. E.g. Prefer results in the `E1`, `E2` and `E3` outward codes: `bias_postcode_outward=e1,e2,e3`.

All biases can accept multiple terms unless stated otherwise below.

A combined maximum of 5 terms is allowed across all biases.

## Search by Postcode and Building Name or Number

Search by postcode and building attribute with the postcode filter and query argument. E.g. For "SW1A 2AA Prime Minister" `/v1/addresses?postcode=sw1a2aa&q=prime minister`.

Using a filter means a postcode mismatch returns no results and costs no lookup.

### Search by UPRN

Search by UPRN using the `uprn` filter and excluding the query argument. E.g. `/v1/addresses?uprn=100`.

## Endpoint

`GET /addresses`

## Signature

```ruby
def addresses(
  query: nil,
  limit: nil,
  page: nil,
  filter: nil,
  lon: nil,
  lat: nil,
  postcode_outward: nil,
  postcode: nil,
  postcode_area: nil,
  postcode_sector: nil,
  post_town: nil,
  uprn: nil,
  country: nil,
  postcode_type: nil,
  su_organisation_indicator: nil,
  box: nil,
  bias_postcode_outward: nil,
  bias_postcode: nil,
  bias_postcode_area: nil,
  bias_postcode_sector: nil,
  bias_post_town: nil,
  bias_thoroughfare: nil,
  bias_country: nil,
  bias_lonlat: nil,
  tags: nil,
  remove_organisation: nil,
  dataset: nil
)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query:` | `String` | no | Specifies the address to query. |
| `limit:` | `Integer` | no | Specifies the maximum number of records to retrieve. |
| `page:` | `Integer` | no | 0 indexed indicator of the page of results to receive. Virtually all postcode results are returned on page 0. |
| `filter:` | `String, Array<String>` | no | Comma separated whitelist of address elements to return. |
| `lon:` | `Float` | no | Longitude query for reverse geocoding. |
| `lat:` | `Float` | no | Latitude query for reverse geocoding. |
| `postcode_outward:` | `String` | no | Restrict result set to addresses with a matching outward code. |
| `postcode:` | `String` | no | Restrict result set to matching postcodes only. Can be combined with query to perform a postcode and building number or name search. |
| `postcode_area:` | `String` | no | Postcode area represents the first one or two non-numeric characters of a postcode. E.g. the postcode area of `SW1A 2AA` is `SW`. |
| `postcode_sector:` | `String` | no | Postcode sector is the outward code plus first numeric of the inward code. E.g. postcode sector of `SW1A 2AA` is `SW1A 2` |
| `post_town:` | `String` | no | Restrict addresses to matching town, city or other locality identifier. |
| `uprn:` | `Integer` | no | Does not accept comma separated terms. Only a single term is permitted. |
| `country:` | `String` | no | Filters by country name. |
| `postcode_type:` | `String` | no | Useful for separating organisational and residential addresses. |
| `su_organisation_indicator:` | `String` | no | Useful for separating organisational and residential addresses. |
| `box:` | `String, Array<String>` | no | Restrict search to a geospatial box determined by the "top-left" and "bottom-right" geolocations. |
| `bias_postcode_outward:` | `String` | no | Boosts addresses with a matching outward code. The outward code is the first half of a postcode. For instance, the outward code of `SW1A 2AA` is `SW1A`. |
| `bias_postcode:` | `String` | no | Boost addresses which match postcode. Can be combined with query to perform a postcode and building number or name search. |
| `bias_postcode_area:` | `String` | no | Boosts if the first one or two non-numeric characters of a postcode match |
| `bias_postcode_sector:` | `String` | no | Boost postcode sector matches. The postcode sector comprises the outward code plus first numeric of the inward code. |
| `bias_post_town:` | `String` | no | Biases results to matching town, city or other locality name. |
| `bias_thoroughfare:` | `String` | no | Bias by street or thoroughfare name. |
| `bias_country:` | `String` | no | Possible values are England, Scotland, Wales, Northern Ireland, Jersey, Guernsey and Isle of Man. |
| `bias_lonlat:` | `String` | no | Bias search to a geospatial circle determined by an origin and radius in metres. Max radius is `50000`. Uses the format bias_lonlat=[longitude],[latitude],[radius in metres]. Only one geospatial bias may be provided. |
| `tags:` | `String, Array<String>` | no | A comma separated list of tags to query over. |
| `remove_organisation:` | `Boolean, String` | no | Removes organisation and department names from the address lines (`line_1`, `line_2`, ...). Remaining lines move up. Useful when delivering to people rather than businesses. |
| `dataset:` | `Array<String>` | no | Comma-separated list of datasets to search within. |

## Query Parameters

Pass these as keyword arguments. A keyword left out or `nil` is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `String` | no | Specifies the address to query. |
| `limit` | `Integer` | no | Specifies the maximum number of records to retrieve. |
| `page` | `Integer` | no | 0-indexed indicator of the page of results to receive. Virtually all postcode results are returned on page 0. |
| `filter` | `String, Array<String>` | no | Comma separated whitelist of address elements to return. |
| `lon` | `Float` | no | Longitude query for reverse geocoding. |
| `lat` | `Float` | no | Latitude query for reverse geocoding. |
| `postcode_outward` | `String` | no | Restrict result set to addresses with a matching outward code. |
| `postcode` | `String` | no | Restrict result set to matching postcodes only. Can be combined with query to perform a postcode and building number or name search. |
| `postcode_area` | `String` | no | Postcode area represents the first one or two non-numeric characters of a postcode. E.g. the postcode area of `SW1A 2AA` is `SW`. |
| `postcode_sector` | `String` | no | Postcode sector is the outward code plus first numeric of the inward code. E.g. postcode sector of `SW1A 2AA` is `SW1A 2` |
| `post_town` | `String` | no | Restrict addresses to matching town, city or other locality identifier. |
| `uprn` | `Integer` | no | Does not accept comma separated terms. Only a single term is permitted. |
| `country` | `String` | no | Filters by country name. |
| `postcode_type` | `String` | no | Useful for separating organisational and residential addresses. |
| `su_organisation_indicator` | `String` | no | Useful for separating organisational and residential addresses. |
| `box` | `String, Array<String>` | no | Restrict search to a geospatial box determined by the "top-left" and "bottom-right" geolocations. |
| `bias_postcode_outward` | `String` | no | Boosts addresses with a matching outward code. The outward code is the first half of a postcode. For instance, the outward code of `SW1A 2AA` is `SW1A`. |
| `bias_postcode` | `String` | no | Boost addresses which match postcode. Can be combined with query to perform a postcode and building number or name search. |
| `bias_postcode_area` | `String` | no | Boosts if the first one or two non-numeric characters of a postcode match |
| `bias_postcode_sector` | `String` | no | Boost postcode sector matches. The postcode sector comprises the outward code plus first numeric of the inward code. |
| `bias_post_town` | `String` | no | Biases results to matching town, city or other locality name. |
| `bias_thoroughfare` | `String` | no | Bias by street or thoroughfare name. |
| `bias_country` | `String` | no | Possible values are England, Scotland, Wales, Northern Ireland, Jersey, Guernsey and Isle of Man. |
| `bias_lonlat` | `String` | no | Bias search to a geospatial circle determined by an origin and radius in metres. Max radius is `50000`. Uses the format bias_lonlat=[longitude],[latitude],[radius in metres]. Only one geospatial bias may be provided. |
| `tags` | `String, Array<String>` | no | A comma separated list of tags to query over. |
| `remove_organisation` | `Boolean, String` | no | Removes organisation and department names from the address lines (`line_1`, `line_2`, ...). Remaining lines move up. Useful when delivering to people rather than businesses. |
| `dataset` | `Array<String>` | no | Comma-separated list of datasets to search within. |

## Response

`IdealPostcodes::Responses::AddressResponse`. Read fields with readers named as the API names them, such as `response.result`, or with `response["result"]`. `to_h` returns the decoded body.

## Errors

An HTTP error raises `IdealPostcodes::ApiError` with the HTTP `status`, the API error `code` and the decoded `body`. A transport failure raises `IdealPostcodes::TransportError`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/errors).

## Example

```ruby title="addresses.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")

response = client.addresses(query: "9 Malyons Road, Swanley", limit: 5)

response.result.hits.each do |address|
  puts "#{address.line_1}, #{address.post_town}, #{address.postcode}"
end

puts "#{response.result.total} addresses matched"
```
