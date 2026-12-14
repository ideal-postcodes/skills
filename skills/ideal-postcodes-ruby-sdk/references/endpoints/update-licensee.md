# `client.update_licensee`

Updates a licensee's address, postcode, allowed URLs and daily limit. Returns the updated licensee. The name is fixed at creation.

## Endpoint

`POST /keys/{key}/licensees/{licensee}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/update-licensee) for this endpoint.

This operation needs a Management Key. Pass it as `management_key:` to `IdealPostcodes::Client.new`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/setup).

## Signature

```ruby
def update_licensee(
  key,
  licensee,
  name: nil,
  address: nil,
  postcode: nil,
  whitelist: nil,
  daily: nil
)
```

## Arguments

Path parameters are positional. Names ending in `:` are keyword arguments, sent as query parameters or, for a request body, as JSON body fields. A keyword left out or `nil` is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `String` | yes | The API Key. Begins `ak_`. |
| `licensee` | `String` | yes | Uniquely identifies a licensee. |
| `name:` | `String` | no | Licensee individual or organisation name |
| `address:` | `String` | no | Licensee's first, second and third line address as well as post town concatenated by commas |
| `postcode:` | `String` | no | Licensee's postcode |
| `whitelist:` | `Array<String>` | no | A list of allowed URLs. An empty list disables the check. |
| `daily:` | `{ ?limit: Integer? }` | no |  |

## Response

`IdealPostcodes::Responses::LicenseeResponse`. Read fields with readers named as the API names them, such as `response.result`, or with `response["result"]`. `to_h` returns the decoded body.

## Errors

An HTTP error raises `IdealPostcodes::ApiError` with the HTTP `status`, the API error `code` and the decoded `body`. A transport failure raises `IdealPostcodes::TransportError`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/errors).

## Example

```ruby title="update-licensee.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test", management_key: ENV.fetch("IDPC_MANAGEMENT_KEY"))

response = client.update_licensee("ak_test", "YOUR_LICENSEE_KEY", whitelist: ["https://www.example.com"])

puts response.result.whitelist
```
