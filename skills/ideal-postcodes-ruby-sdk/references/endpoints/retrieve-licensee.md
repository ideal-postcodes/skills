# `client.retrieve_licensee`

Retrieve

Returns a licensee by its `sl_` key. A cancelled or unknown licensee returns `404`.

## Endpoint

`GET /keys/{key}/licensees/{licensee}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/retrieve-licensee) for this endpoint.

This operation needs a Management Key. Pass it as `management_key:` to `IdealPostcodes::Client.new`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/setup).

## Signature

```ruby
def retrieve_licensee(key, licensee)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `String` | yes | API Key |
| `licensee` | `String` | yes | Licensee Key |

## Query Parameters

_None._

## Response

`IdealPostcodes::Responses::LicenseeResponse`. Read fields with readers named as the API names them, such as `response.result`, or with `response["result"]`. `to_h` returns the decoded body.

## Errors

An HTTP error raises `IdealPostcodes::ApiError` with the HTTP `status`, the API error `code` and the decoded `body`. A transport failure raises `IdealPostcodes::TransportError`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/errors).

## Example

```ruby title="retrieve-licensee.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test", management_key: "uk_test")

response = client.retrieve_licensee("ak_test", "56a11209ebe230380bf104c3")

puts "#{response.result.name}: #{response.result.key}"
```
