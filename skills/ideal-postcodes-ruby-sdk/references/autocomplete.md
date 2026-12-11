# Autocomplete

`find_address` turns a partial address into suggestions as the user types. `resolve_address` turns the chosen suggestion into a full address.

```ruby title="autocomplete.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")

hits = client.find_address(query: "9 Malyons Road", limit: 5).result.hits
abort "No matches" if hits.empty?

address = client.resolve_address(hits.first.id).result
puts "#{address.line_1}, #{address.post_town}, #{address.postcode}"
```

## Find suggestions

Call `find_address` with the partial address as `query:`. The response holds `result.hits`, an array of suggestions. An empty array means nothing matched. A UK hit is a `Types::UkAddressSuggestion`. In the API's JSON it reads:

```json
{
  "id": "paf_2670849",
  "suggestion": "9 Malyons Road, Hextable, Swanley, BR8",
  "udprn": 2670849,
  "urls": { "udprn": "/v1/udprn/2670849" }
}
```

`id` (`String`) is what `resolve_address` takes. `suggestion` (`String`) is the text to show. `udprn` (`Integer`) is Royal Mail's Unique Delivery Point Reference Number. Hits outside the UK are `Types::AddressSuggestion` objects, with `id`, `suggestion` and an empty `urls` but no `udprn`.

It takes every other [`find_address`](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/endpoints/find-address) keyword too: `limit:`, `context:` to search another country, and the filters and biases in [filter and bias](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/filter-and-bias), such as `post_town:` or `bias_post_town:`. See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/find-address) for each one.

The SDK runs on your server. Have the browser send each keystroke to an endpoint of yours that calls `find_address`, so your key never leaves the server. [Server-side typeahead](#server-side-typeahead) shows the routes.

## Switch country

`key_availability` lists the countries a key can search. It needs only the API key and costs nothing.

```ruby title="countries.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")
key = client.key_availability("ak_test").result

key.contexts.each do |country|
  puts "#{country.emoji} #{country.description} #{country.iso_3}"
end

# `context` follows your server's IP address, so search the user's choice, defaulting to the UK.
context = "GBR"
hits = client.find_address(query: "9 Malyons Road", context: context).result.hits
```

Each entry in `contexts` has `iso_3` (the `context:` code), `iso_2`, `description`, `emoji` and `rgeo`. `rgeo` says whether the API offers reverse geolocation, finding addresses near a point, in that country. Autocomplete does not use it, so a country picker can ignore it. `context` is the licensed country that best matches the IP address the request came from, or an empty string when none does. When the SDK runs on your server, that is your server's address, so take the user's choice over it.

## Resolve a suggestion

Pass the hit's `id` to `resolve_address`. The result is an `Address` with `line_1`, `line_2`, `line_3`, `post_town`, `postcode` and the other standard fields. Its identifiers are `uprn`, a `String` of up to 12 digits, and `udprn`, an `Integer`, or `""` outside the UK. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/responses) for how to read it.

`native` holds the raw record from the address's source dataset, when the API returns one. It is `nil` otherwise, so check its class before reading dataset-specific fields.

```ruby title="native.rb"
address = client.resolve_address("paf_2670849").result

puts address.native.delivery_point_suffix if address.native.is_a?(IdealPostcodes::Types::PafAddress)
```

## Server-side typeahead

Have the browser call two routes on your server: one that suggests addresses on each pause in typing, and one that resolves the chosen suggestion. Debounce in the browser. Create one client when the app boots and share it: it holds no connection, so every thread can use it.

This Sinatra app returns `502` for an API error and `404` for an unknown address. `/suggest` is free. `/addresses/:id` costs one lookup per call, so call it only when the user picks a suggestion.

```ruby title="app.rb"
require "json"
require "sinatra"
require "ideal_postcodes"

CLIENT = IdealPostcodes::Client.new(api_key: ENV.fetch("IDEAL_POSTCODES_API_KEY"))

get "/suggest" do
  content_type :json
  query = params["q"].to_s.strip
  halt JSON.generate([]) if query.empty?

  hits = CLIENT.find_address(query: query, context: params.fetch("country", "GBR")).result.hits
  JSON.generate(hits.map(&:to_h))
rescue IdealPostcodes::ApiError
  halt 502, JSON.generate(error: "Suggestions failed")
end

get "/addresses/:id" do
  content_type :json
  JSON.generate(CLIENT.resolve_address(params["id"]).result.to_h)
rescue IdealPostcodes::ApiError => e
  halt e.status == 404 ? 404 : 502, JSON.generate(error: e.message)
end
```

In Rails, put the client in an initializer and the two actions in a controller. The calls and the error mapping stay the same.

## Cost

Suggestions are free. Each `resolve_address` costs one lookup. The API rate limits, then suspends, integrations that request suggestions without resolving any. The default limit is 3,000 suggestion requests per 5 minutes for each key and IP address.

## Errors

An HTTP error raises `IdealPostcodes::ApiError`. A failed connection raises `IdealPostcodes::TransportError`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/errors). See [`resolve_address`](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/endpoints/resolve-address) for the parameters.
