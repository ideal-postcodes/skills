# `client.update_key_details`

Updates a key's settings and returns its private details. Only the fields you send change. A key on an unlimited plan ignores changes to `datasets`, `daily_limit` and `monthly_limit`. Datasets set by your plan cannot be changed here: sending one with a different value returns a 400.

## Endpoint

`PUT /keys/{key}/details`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/update-key-details) for this endpoint.

This operation needs a Management Key. Pass it as `management_key:` to `IdealPostcodes::Client.new`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/setup).

## Signature

```ruby
def update_key_details(
  key,
  name: nil,
  daily_limit: nil,
  monthly_limit: nil,
  individual_limit: nil,
  allowed_urls: nil,
  redact_days: nil,
  notifications: nil,
  ip_forwarding: nil,
  datasets: nil
)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `String` | yes | The API Key. Begins `ak_`. |
| `name:` | `String` | no | A name for the key |
| `daily_limit:` | `Hash` | no |  |
| `monthly_limit:` | `Hash` | no |  |
| `individual_limit:` | `Hash` | no |  |
| `allowed_urls:` | `Array<String>` | no | A list of allowed URLs. An empty list disables the check. Up to 10 allowed. |
| `redact_days:` | `Integer` | no | Number of days to preserve personal data stored in your key usage history. Set to 0 to prevent personal data storage |
| `notifications:` | `Hash` | no |  |
| `ip_forwarding:` | `Boolean` | no | Accept IP addresses forwarded in the `IDPC-Source-IP` header |
| `datasets:` | `Hash` | no | Datasets you can switch on or off for this key. Datasets set by your plan (`paf`, `mr`, `nyb`, `ecad`, `ecaf`) cannot be changed here: sending one with a different value returns a 400. |

## Query Parameters

_None._

## Request Body

Pass these as keyword arguments too; the SDK sends them as the JSON body. A keyword left out or `nil` is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `name` | `String` | no | A name for the key |
| `daily_limit` | `Hash` | no |  |
| `monthly_limit` | `Hash` | no |  |
| `individual_limit` | `Hash` | no |  |
| `allowed_urls` | `Array<String>` | no | A list of allowed URLs. An empty list disables the check. Up to 10 allowed. |
| `redact_days` | `Integer` | no | Number of days to preserve personal data stored in your key usage history. Set to 0 to prevent personal data storage |
| `notifications` | `Hash` | no |  |
| `ip_forwarding` | `Boolean` | no | Accept IP addresses forwarded in the `IDPC-Source-IP` header |
| `datasets` | `Hash` | no | Datasets you can switch on or off for this key. Datasets set by your plan (`paf`, `mr`, `nyb`, `ecad`, `ecaf`) cannot be changed here: sending one with a different value returns a 400. |

## Response

`IdealPostcodes::Responses::ApiKeyDetailsResponse`. Read fields with readers named as the API names them, such as `response.result`, or with `response["result"]`. `to_h` returns the decoded body.

## Errors

An HTTP error raises `IdealPostcodes::ApiError` with the HTTP `status`, the API error `code` and the decoded `body`. A transport failure raises `IdealPostcodes::TransportError`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/errors).

## Example

```ruby title="update-key-details.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test", management_key: ENV.fetch("IDPC_MANAGEMENT_KEY"))

response = client.update_key_details(
  "ak_test",
  name: "Checkout",
  allowed_urls: ["https://www.example.com"]
)

puts response.result.name
```
