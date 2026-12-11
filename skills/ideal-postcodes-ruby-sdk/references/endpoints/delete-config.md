# `client.delete_config`

Permanently deletes a configuration object.

## Endpoint

`DELETE /keys/{key}/configs/{config}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/delete-config) for this endpoint.

This operation needs a Management Key. Pass it as `management_key:` to `IdealPostcodes::Client.new`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/setup).

## Signature

```ruby
def delete_config(key, config)
```

## Arguments

Path parameters are positional. Names ending in `:` are keyword arguments, sent as query parameters or, for a request body, as JSON body fields. A keyword left out or `nil` is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `String` | yes | The API Key. Begins `ak_`. |
| `config` | `String` | yes | User-provided configuration object name. |

## Response

`IdealPostcodes::Responses::DeleteConfigResponse`. Read fields with readers named as the API names them, such as `response.result`, or with `response["result"]`. `to_h` returns the decoded body.

## Errors

An HTTP error raises `IdealPostcodes::ApiError` with the HTTP `status`, the API error `code` and the decoded `body`. A transport failure raises `IdealPostcodes::TransportError`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/errors).

## Example

```ruby title="delete-config.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test", management_key: ENV.fetch("IDPC_MANAGEMENT_KEY"))

response = client.delete_config("ak_test", "woocommerce")

puts "Deleted: #{response.result.deleted}"
```
