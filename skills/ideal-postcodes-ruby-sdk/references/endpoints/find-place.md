# `client.find_place`

Returns place suggestions for a query, ranked by relevance. Places cover countries, administrative areas, capitals and other administrative seats.

## Implementing Place Autocomplete

Retrieving a full place takes two requests:

1. Fetch suggestions from `/places`
2. Fetch the place using the `id` on a suggestion

A query returns at most 10 suggestions. An empty query returns an empty result set. Show users the `descriptive_name`. The API drops suggestions that share one, so each name in a response identifies a single place.

## Rate Limiting and Cost

The rate limit is 3,000 requests per 5 minutes.

`/places` does not decrement your lookup balance, but resolving a suggestion to a full place does. We rate limit and then suspend integrations that repeatedly call `/places` without resolving.

## Endpoint

`GET /places`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/find-place) for this endpoint.

## Signature

```ruby
def find_place(query: nil, country_iso: nil, bias_country_iso: nil, bias_lonlat: nil, bias_ip: nil)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query:` | `String` | no | Specifies the place to query. Can be shortened to `q=` |
| `country_iso:` | `String, Array<String>` | no | Filter by country ISO code. Uses 3 letter country code (ISO 3166-1) standard. |
| `bias_country_iso:` | `String, Array<String>` | no | Bias by country ISO code. Uses 3 letter country code (ISO 3166-1) standard. Bias by multiple countries with a comma separated list. E.g. `GBR,IRL` |
| `bias_lonlat:` | `String` | no | Bias search to a geospatial circle determined by an origin and radius in metres. Max radius is `50000`. Uses the format bias_lonlat=[longitude],[latitude],[radius in metres]. Only one geospatial bias may be provided. |
| `bias_ip:` | `Boolean, String` | no | Biases search based on approximate geolocation of IP address. |

## Query Parameters

Pass these as keyword arguments. A keyword left out or `nil` is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `String` | no | Specifies the place to query. Can be shortened to `q=` |
| `country_iso` | `String, Array<String>` | no | Filter by country ISO code. Uses 3 letter country code (ISO 3166-1) standard. |
| `bias_country_iso` | `String, Array<String>` | no | Bias by country ISO code. Uses 3 letter country code (ISO 3166-1) standard. Bias by multiple countries with a comma separated list. E.g. `GBR,IRL` |
| `bias_lonlat` | `String` | no | Bias search to a geospatial circle determined by an origin and radius in metres. Max radius is `50000`. Uses the format bias_lonlat=[longitude],[latitude],[radius in metres]. Only one geospatial bias may be provided. |
| `bias_ip` | `Boolean, String` | no | Biases search based on approximate geolocation of IP address. |

## Response

`IdealPostcodes::Responses::PlaceResponse`. Read fields with readers named as the API names them, such as `response.result`, or with `response["result"]`. `to_h` returns the decoded body.

## Errors

An HTTP error raises `IdealPostcodes::ApiError` with the HTTP `status`, the API error `code` and the decoded `body`. A transport failure raises `IdealPostcodes::TransportError`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/errors).

## Example

```ruby title="find-place.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")

response = client.find_place(query: "Strumpshaw", country_iso: "GBR")

response.result.hits.each do |place|
  puts "#{place.id}: #{place.descriptive_name}"
end
```
