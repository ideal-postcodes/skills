# `client.resolve_place`

Returns the full place for a place ID taken from a `/places` suggestion.

On top of the fields carried by the suggestion, the response adds coordinates, language and the underlying dataset record.

Each request decrements your lookup balance. An unknown ID returns `404`.

## Endpoint

`GET /places/{place}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/resolve-place) for this endpoint.

## Signature

```ruby
def resolve_place(place, tags: nil)
```

## Arguments

Path parameters are positional. Names ending in `:` are keyword arguments, sent as query parameters or, for a request body, as JSON body fields. A keyword left out or `nil` is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `place` | `String` | yes | ID of place suggestion |
| `tags:` | `String, Array<String>` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |

## Response

`IdealPostcodes::Responses::ResolvePlaceResponse`. Read fields with readers named as the API names them, such as `response.result`, or with `response["result"]`. `to_h` returns the decoded body.

## Errors

An HTTP error raises `IdealPostcodes::ApiError` with the HTTP `status`, the API error `code` and the decoded `body`. A transport failure raises `IdealPostcodes::TransportError`. See [error handling](../errors.md).

## Example

```ruby title="resolve-place.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")

response = client.resolve_place("geonames_7296662")

place = response.result

puts "#{place.descriptive_name} (#{place.country_iso})"
puts "#{place.latitude}, #{place.longitude}"
```
