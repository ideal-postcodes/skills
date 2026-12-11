# Filter and bias

A filter removes suggestions that do not match it. A bias is a preference: it can move matching addresses up the list, but it removes nothing, so other addresses still appear. Both are keywords to [`find_address`](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/endpoints/find-address), alongside `query:`. See [autocomplete](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/autocomplete) for the rest of the flow.

## Filter to an area

Add a filter, such as `post_town:`. Every suggestion is in Edinburgh.

```ruby title="filter.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")

hits = client.find_address(query: "high street", post_town: "Edinburgh").result.hits
hits.each { |hit| puts hit.suggestion }
```

An invalid filter term returns an empty array.

## Bias towards an area

Add a bias, such as `bias_post_town:`. Edinburgh addresses can move up the list, and addresses elsewhere can still appear.

```ruby title="bias.rb"
hits = client.find_address(query: "high street", bias_post_town: "Edinburgh").result.hits
```

To prefer addresses near a point, pass `bias_lonlat:` as longitude, latitude and radius in metres.

```ruby title="bias_location.rb"
hits = client.find_address(query: "high street", bias_lonlat: "-3.19,55.95,5000").result.hits
```

`bias_ip: true` prefers addresses near the IP address that sends the request. The SDK runs on your server, so that is your server's location, not your user's. Use `bias_lonlat:` with your user's location instead.

An invalid bias term has no effect.

## Filter or bias

Use a filter when every result must come from the area, such as a service that only delivers to some postcodes. Use a bias when local addresses are likely but the user may still want one elsewhere.

## Filters

| Filter | Restricts suggestions to | Example |
| --- | --- | --- |
| `postcode:` | A full postcode | `"BR8 7RE"` |
| `postcode_outward:` | An outward code, the first half of a postcode | `"BR8"` |
| `postcode_area:` | A postcode area, the leading letters of a postcode | `"BR"` |
| `postcode_sector:` | A postcode sector, the outward code plus the first digit of the inward code | `"BR8 7"` |
| `post_town:` | A Royal Mail post town, city or locality | `"London"` |
| `uprn:` | One UPRN. Takes an `Integer` and accepts a single term only | `50002012147` |
| `country:` | A country: `England`, `Scotland`, `Wales`, `Northern Ireland`, `Jersey`, `Guernsey` or `Isle of Man` | `"Scotland"` |
| `postcode_type:` | Royal Mail postcode user type: `S` small user, `L` large user | `"L"` |

`country:` never takes `United Kingdom`. Pass one of the seven values above.

A small user postcode covers a group of delivery points, 19 on average and never more than 100. A large user postcode belongs to one address, because of the volume of mail it receives or because it has a PO Box or Selectapost service.

## Biases

| Bias | Prefers | Example |
| --- | --- | --- |
| `bias_postcode:` | A full postcode | `"BR8 7RE"` |
| `bias_postcode_outward:` | An outward code | `"BR8"` |
| `bias_post_town:` | A post town, city or locality | `"Manchester"` |
| `bias_lonlat:` | A circle given as `longitude,latitude,radius`, radius in metres up to `50000` | `"-2.095,57.15,100"` |
| `bias_ip:` | The approximate location of the requesting IP address. Takes `true` only | `true` |

## Multiple terms

Separate terms with commas to match any of them, such as `postcode_area: "SW,SE"`. Separate filters combine, so each one narrows the list further.

The API accepts at most 8 filter terms and 5 bias terms per request. `uprn:` takes one term, and `bias_lonlat:` takes one circle.

## Cost

Filters and biases do not change the cost: suggestions are free, and each `resolve_address` costs one lookup.

See [`find_address`](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/endpoints/find-address) for every keyword and the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/find-address) for the underlying request.
