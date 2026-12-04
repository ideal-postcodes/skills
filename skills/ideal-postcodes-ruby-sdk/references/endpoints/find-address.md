# `client.find_address`

Returns address suggestions for a partial address, ordered by relevance. Use it to power real-time address autofill.

Consider our address autocomplete JavaScript libraries, which add address lookup to a form without calling this API directly.

## API Usage

Implementing our Address Autocomplete API involves:

1. Fetch address suggestions with `/autocomplete/addresses`
2. Acquire the complete address using the ID from the suggestion

Step 2 decrements your lookup balance.

Step 1 is not a free standalone resource. We rate limit and then suspend integrations that repeatedly make autocomplete requests without a paid Step 2 request.

## Context

`context` limits the search, usually to a single country. It defaults to `GBR`, and an unrecognised context falls back to that default. If your key is not licensed for the datasets covering the context, the request is rejected.

Querying a full postcode within a supported context returns the entire address list for that postcode.

## Query Filters

Refine results by appending filters to your querystring, e.g. `postcode=sw1a2aa` for postcode `SW1A 2AA`.

UK filter values ignore case. Postcode and post town filters also ignore spaces, so `postcode=sw1a2aa` and `postcode=SW1A 2AA` are the same filter. Stripping spaces can change the meaning of a partial value: `postcode_outward=TA1 2` is read as `TA12`, a different district. Send whole outward codes, sectors and postcodes.

To apply multiple filter terms, use a comma-separated list, e.g. `postcode_outward=e1,e2,e3` combines result sets for E1, E2 and E3. Unless otherwise specified, all filters support multiple terms.

Filters combine with `AND` logic, for instance `su_organisation_indicator=Y&postcode_area=n`. The maximum is **8** filter terms.

The API does not check filter names or values:

- An unrecognised filter name is ignored, and results are returned as if it were absent
- A value that matches no address, such as a postcode that does not exist, returns an empty `hits` list with code `2000`

Neither returns an error or affects your lookup balance. Check parameter names against this reference, and treat an empty `hits` list after filtering as a possible bad value, not proof that no address exists.

## Address Bias

Preface bias searches with `bias_` to boost certain address results. Unlike filters, biasing allows unmatched addresses to appear with lower priority.

For example, use `bias_postcode_area=SW,SE` to favour addresses in the `SW` and `SE` postcode areas. An unrecognised bias name or a value that matches nothing has no effect and returns no error, so a misspelt bias looks like a bias that did nothing.

For UK addresses, bias by town with `bias_post_town`. `bias_city` applies to other countries only.

Multiple bias terms are allowed unless stated otherwise, with a combined maximum of **5**.

## Results

`limit` defaults to 10 and is capped at 100. A query that is a full UK postcode returns every address at that postcode, up to 100, whatever `limit` says.

Hits are ordered by relevance but carry no score, and the API returns its closest matches even for an unlikely query. A hit is a candidate, not a confirmed match. To check whether an address exists, send it to `POST /cleanse/addresses`, which returns a match with a confidence score or no match.

## Suggestion Format

The suggestion format is subject to change. We recommend using the suggestion as-is to avoid integration issues.

## Rate Limiting and Cost

The default rate limit is 3,000 requests per 5 minutes, counted per key and IP address. The `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` headers report where you stand.

Autocomplete API usage does not impact your balance, but resolving a suggestion to a full address requires a paid request. Autocomplete requests without subsequent paid requests may lead to rate limiting or suspension.

## Endpoint

`GET /autocomplete/addresses`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/find-address) for this endpoint.

## Signature

```ruby
def find_address(
  query: nil,
  dataset: nil,
  context: nil,
  limit: nil,
  bias_lonlat: nil,
  bias_ip: nil,
  box: nil,
  postcode_outward: nil,
  postcode: nil,
  postcode_area: nil,
  postcode_sector: nil,
  post_town: nil,
  uprn: nil,
  country: nil,
  postcode_type: nil,
  su_organisation_indicator: nil,
  bias_postcode_outward: nil,
  bias_postcode: nil,
  bias_postcode_area: nil,
  bias_postcode_sector: nil,
  bias_post_town: nil,
  bias_thoroughfare: nil,
  bias_country: nil,
  postal_code: nil,
  postal_code_2: nil,
  postal_code_3: nil,
  city: nil,
  state: nil,
  state_code: nil,
  bias_postal_code: nil,
  bias_postal_code_2: nil,
  bias_postal_code_3: nil,
  bias_city: nil,
  bias_state: nil,
  bias_state_code: nil,
  is_pobox: nil,
  is_business: nil
)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query:` | `String` | no | The partial address string entered by the user to autocomplete. |
| `dataset:` | `Array<String>` | no | Comma-separated list of datasets to search within. |
| `context:` | `String` | no | Limits search results, typically within a country. |
| `limit:` | `Integer` | no | Specifies the maximum number of records to retrieve. |
| `bias_lonlat:` | `String` | no | Bias search to a geospatial circle determined by an origin and radius in metres. Max radius is `50000`. Uses the format bias_lonlat=[longitude],[latitude],[radius in metres]. Only one geospatial bias may be provided. |
| `bias_ip:` | `Boolean, String` | no | Biases search based on approximate geolocation of IP address. |
| `box:` | `String, Array<String>` | no | Restrict search to a geospatial box determined by the "top-left" and "bottom-right" geolocations. |
| `postcode_outward:` | `String` | no | Restrict result set to addresses with a matching outward code. |
| `postcode:` | `String` | no | Restrict result set to matching postcodes only. Can be combined with query to perform a postcode and building number or name search. |
| `postcode_area:` | `String` | no | Postcode area represents the first one or two non-numeric characters of a postcode. E.g. the postcode area of `SW1A 2AA` is `SW`. |
| `postcode_sector:` | `String` | no | Postcode sector is the outward code plus first numeric of the inward code. E.g. postcode sector of `SW1A 2AA` is `SW1A 2` |
| `post_town:` | `String` | no | Restrict addresses to matching town, city or other locality identifier. |
| `uprn:` | `Integer` | no | Does not accept comma separated terms. Only a single term is permitted. |
| `country:` | `String` | no | Filters by country name. |
| `postcode_type:` | `String` | no | Useful for separating organisational and residential addresses. |
| `su_organisation_indicator:` | `String` | no | Useful for separating organisational and residential addresses. |
| `bias_postcode_outward:` | `String` | no | Boosts addresses with a matching outward code. The outward code is the first half of a postcode. For instance, the outward code of `SW1A 2AA` is `SW1A`. |
| `bias_postcode:` | `String` | no | Boost addresses which match postcode. Can be combined with query to perform a postcode and building number or name search. |
| `bias_postcode_area:` | `String` | no | Boosts if the first one or two non-numeric characters of a postcode match |
| `bias_postcode_sector:` | `String` | no | Boost postcode sector matches. The postcode sector comprises the outward code plus first numeric of the inward code. |
| `bias_post_town:` | `String` | no | Biases results to matching town, city or other locality name. |
| `bias_thoroughfare:` | `String` | no | Bias by street or thoroughfare name. |
| `bias_country:` | `String` | no | Possible values are England, Scotland, Wales, Northern Ireland, Jersey, Guernsey and Isle of Man. |
| `postal_code:` | `String` | no | Restrict results to addresses with a matching full postal code. Case, spaces and hyphens are ignored. For US addresses the full postal code is the nine digit ZIP+4 (`941021234`); filter on `postal_code_3` for a five digit ZIP. For UK addresses use `postcode`. |
| `postal_code_2:` | `String` | no | Restrict results to addresses whose postal code starts with the given segment. For US addresses this is the three digit ZIP prefix (sectional center), e.g. `941` for San Francisco. |
| `postal_code_3:` | `String` | no | Restrict results to addresses with a matching short postal code. For US addresses this is the five digit ZIP code. |
| `city:` | `String` | no | Restrict results to addresses in the named city, town or locality. Case, spaces and accents are ignored, so `San Francisco` and `sanfrancisco` match the same addresses. For UK addresses use `post_town`. |
| `state:` | `String` | no | Restrict results to addresses in the named state, province or region, e.g. `California`. Case and spaces are ignored. |
| `state_code:` | `String` | no | Restrict results to addresses with a matching state or region code, e.g. the two letter USPS state abbreviation `CA`. Case is ignored. |
| `bias_postal_code:` | `String` | no | Boost addresses with a matching full postal code (nine digit ZIP+4 for US addresses). Unmatched addresses still appear, ranked lower. |
| `bias_postal_code_2:` | `String` | no | Boost addresses whose postal code starts with the given segment (three digit ZIP prefix for US addresses). |
| `bias_postal_code_3:` | `String` | no | Boost addresses with a matching short postal code (five digit ZIP for US addresses). |
| `bias_city:` | `String` | no | Boost addresses in the named city, town or locality. Case, spaces and accents are ignored. For UK addresses use `bias_posttown`. |
| `bias_state:` | `String` | no | Boost addresses in the named state, province or region. |
| `bias_state_code:` | `String` | no | Boost addresses with a matching state or region code, e.g. `CA`. |
| `is_pobox:` | `Boolean, String` | no | `true` restricts results to PO Box addresses; `false` excludes them. For US addresses this is derived from the USPS record type (`P`). |
| `is_business:` | `Boolean, String` | no | `true` restricts results to business addresses; `false` excludes them. For US addresses this is derived from the USPS record type (`F`, a firm record). |

## Query Parameters

Pass these as keyword arguments. A keyword left out or `nil` is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `String` | no | The partial address string entered by the user to autocomplete. |
| `dataset` | `Array<String>` | no | Comma-separated list of datasets to search within. |
| `context` | `String` | no | Limits search results, typically within a country. |
| `limit` | `Integer` | no | Specifies the maximum number of records to retrieve. |
| `bias_lonlat` | `String` | no | Bias search to a geospatial circle determined by an origin and radius in metres. Max radius is `50000`. Uses the format bias_lonlat=[longitude],[latitude],[radius in metres]. Only one geospatial bias may be provided. |
| `bias_ip` | `Boolean, String` | no | Biases search based on approximate geolocation of IP address. |
| `box` | `String, Array<String>` | no | Restrict search to a geospatial box determined by the "top-left" and "bottom-right" geolocations. |
| `postcode_outward` | `String` | no | Restrict result set to addresses with a matching outward code. |
| `postcode` | `String` | no | Restrict result set to matching postcodes only. Can be combined with query to perform a postcode and building number or name search. |
| `postcode_area` | `String` | no | Postcode area represents the first one or two non-numeric characters of a postcode. E.g. the postcode area of `SW1A 2AA` is `SW`. |
| `postcode_sector` | `String` | no | Postcode sector is the outward code plus first numeric of the inward code. E.g. postcode sector of `SW1A 2AA` is `SW1A 2` |
| `post_town` | `String` | no | Restrict addresses to matching town, city or other locality identifier. |
| `uprn` | `Integer` | no | Does not accept comma separated terms. Only a single term is permitted. |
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
| `postal_code` | `String` | no | Restrict results to addresses with a matching full postal code. Case, spaces and hyphens are ignored. For US addresses the full postal code is the nine digit ZIP+4 (`941021234`); filter on `postal_code_3` for a five digit ZIP. For UK addresses use `postcode`. |
| `postal_code_2` | `String` | no | Restrict results to addresses whose postal code starts with the given segment. For US addresses this is the three digit ZIP prefix (sectional center), e.g. `941` for San Francisco. |
| `postal_code_3` | `String` | no | Restrict results to addresses with a matching short postal code. For US addresses this is the five digit ZIP code. |
| `city` | `String` | no | Restrict results to addresses in the named city, town or locality. Case, spaces and accents are ignored, so `San Francisco` and `sanfrancisco` match the same addresses. For UK addresses use `post_town`. |
| `state` | `String` | no | Restrict results to addresses in the named state, province or region, e.g. `California`. Case and spaces are ignored. |
| `state_code` | `String` | no | Restrict results to addresses with a matching state or region code, e.g. the two letter USPS state abbreviation `CA`. Case is ignored. |
| `bias_postal_code` | `String` | no | Boost addresses with a matching full postal code (nine digit ZIP+4 for US addresses). Unmatched addresses still appear, ranked lower. |
| `bias_postal_code_2` | `String` | no | Boost addresses whose postal code starts with the given segment (three digit ZIP prefix for US addresses). |
| `bias_postal_code_3` | `String` | no | Boost addresses with a matching short postal code (five digit ZIP for US addresses). |
| `bias_city` | `String` | no | Boost addresses in the named city, town or locality. Case, spaces and accents are ignored. |
| `bias_state` | `String` | no | Boost addresses in the named state, province or region. |
| `bias_state_code` | `String` | no | Boost addresses with a matching state or region code, e.g. `CA`. |
| `is_pobox` | `Boolean, String` | no | `true` restricts results to PO Box addresses; `false` excludes them. For US addresses this is derived from the USPS record type (`P`). |
| `is_business` | `Boolean, String` | no | `true` restricts results to business addresses; `false` excludes them. For US addresses this is derived from the USPS record type (`F`, a firm record). |

## Response

`IdealPostcodes::Responses::AutocompleteResponse`. Read fields with readers named as the API names them, such as `response.result`, or with `response["result"]`. `to_h` returns the decoded body.

## Errors

An HTTP error raises `IdealPostcodes::ApiError` with the HTTP `status`, the API error `code` and the decoded `body`. A transport failure raises `IdealPostcodes::TransportError`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/errors).

## Example

```ruby title="find-address.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")

response = client.find_address(query: "9 Malyons Road", limit: 5)

response.result.hits.each do |hit|
  puts "#{hit.id}: #{hit.suggestion}"
end
```
