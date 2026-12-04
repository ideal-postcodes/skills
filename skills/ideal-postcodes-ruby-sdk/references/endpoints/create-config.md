# `client.create_config`

Creates a named configuration on a key and returns it.

## Endpoint

`POST /keys/{key}/configs`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/create-config) for this endpoint.

This operation needs a Management Key. Pass it as `management_key:` to `IdealPostcodes::Client.new`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/setup).

## Signature

```ruby
def create_config(key, name:, payload:)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `String` | yes | The API Key. Begins `ak_`. |
| `name:` | `String` | yes | A unique name to identify the configuration payload |
| `payload:` | `String` | yes | A serialised payload of up to `65536` characters |

## Query Parameters

_None._

## Request Body

Pass these as keyword arguments too; the SDK sends them as the JSON body. A keyword left out or `nil` is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `name` | `String` | yes | A unique name to identify the configuration payload |
| `payload` | `String` | yes | A serialised payload of up to `65536` characters |

## Response

`IdealPostcodes::Responses::ConfigResponse`. Read fields with readers named as the API names them, such as `response.result`, or with `response["result"]`. `to_h` returns the decoded body.

## Errors

An HTTP error raises `IdealPostcodes::ApiError` with the HTTP `status`, the API error `code` and the decoded `body`. A transport failure raises `IdealPostcodes::TransportError`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/errors).

## Example

```ruby title="create-config.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test", management_key: ENV.fetch("IDPC_MANAGEMENT_KEY"))

payload = JSON.generate(removeOrganisation: false)
response = client.create_config("ak_test", name: "woocommerce", payload: payload)

puts "#{response.result.name} created #{response.result.created_at}"
```
