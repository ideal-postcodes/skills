# Postcode lookup

`lookup` returns the addresses at a postcode, or the API's closest matching postcodes when it is not found. It never raises for an unknown postcode.

```ruby title="lookup.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")
lookup = client.lookup("BR8 7RE")

if lookup.found?
  lookup.addresses.each do |address|
    puts "#{address.line_1}, #{address.post_town}, #{address.postcode}"
  end
else
  puts "Did you mean: #{lookup.suggestions.join(', ')}"
end
```

## Return value

An `IdealPostcodes::Client::PostcodeLookup`.

| Reader | Contents |
| --- | --- |
| `found?` | `true` when the postcode exists |
| `addresses` | The addresses on this page, as `AddressListItem` objects. `[]` when not found |
| `suggestions` | The closest matching postcodes when not found, otherwise `[]` |
| `total` | Addresses at the postcode across all pages. `0` when not found |

Each address is an `AddressListItem`. The readers most forms need:

| Reader | Type | Notes |
| --- | --- | --- |
| `line_1`, `line_2`, `line_3` | `String` | Address lines, empty strings when unused |
| `post_town` | `String` | Royal Mail post town, a routing instruction rather than the nearest town |
| `postcode` | `String` | Formatted postcode, e.g. `BR8 7RE` |
| `uprn` | `String` | Unique Property Reference Number. Up to 12 digits, so store it as text or a 64-bit integer. Empty when unavailable |
| `udprn` | `Integer \| String` | Royal Mail Unique Delivery Point Reference Number. `0` when a UK dataset has none, `""` outside the UK |

The [API reference](https://docs.ideal-postcodes.co.uk/docs/api/postcodes) lists every field.

An unfound postcode costs no lookup. Other errors, such as an invalid key or an empty balance, still raise `IdealPostcodes::ApiError`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/errors).

## Raw response

`postcodes` returns the full `PostcodeResponse`, with `page`, `limit` and `total`, and raises `ApiError` with code `4040` when the postcode is not found. Use it when you want the raw response.

```ruby title="retrieve.rb"
response = client.postcodes("BR8 7RE", page: 0)

puts "#{response.total} addresses, #{response.result.size} on this page"
```

## Pagination

The API returns 100 addresses per page, from page `0`. Only a few large Multiple Residence postcodes need more than one page.

`lookup` takes `page:`, so the loop never raises for an unknown postcode: `addresses` is `[]` and the loop stops.

```ruby title="pages.rb"
addresses = []
page = 0

loop do
  lookup = client.lookup("CV4 7AL", page: page)
  addresses.concat(lookup.addresses)
  page += 1
  break if lookup.addresses.empty? || addresses.size >= lookup.total
end
```

Stop once you hold `total` addresses. A page past the end returns no addresses and the same `total`, without an error. The API pages through the first 10,000 addresses only: page `100` and above raise `ApiError` with code `40012`.

Each page that returns addresses costs one lookup. A page past the end costs nothing. CV4 7AL holds about 5,900 addresses, so the loop makes 59 requests and spends 59 lookups. `ak_test` allows 5 lookups a day, so run it with your own key.

## Field filter

Pass `filter:` with the fields you need, as a comma-separated string or an array. Fields left out of the response read as `nil`.

```ruby title="filter.rb"
lookup = client.lookup("BR8 7RE", filter: %w[line_1 line_2 post_town postcode])
```

`lookup` takes every keyword `postcodes` does. Each one is on the [`postcodes`](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/endpoints/postcodes) reference page.
