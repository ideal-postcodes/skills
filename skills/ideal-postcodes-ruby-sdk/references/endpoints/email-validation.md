# `client.email_validation`

Validates an email address and reports whether it is deliverable.

Requires an API key licensed for email validation. A query over 320 characters is rejected.

A validated address decrements your lookup balance. An address the API cannot check returns `unknown` and costs no lookup. An address whose domain does not resolve, or publishes no MX records, returns `not_deliverable` and also costs no lookup. Only those two domain failures populate `suggestions`. Every other response returns an empty list.

Use `test@iddqd.org` to test your integration. It always returns the same `deliverable` response, costs no lookup and works on a key without email validation. The query is matched ignoring case and surrounding whitespace.

## Endpoint

`GET /emails`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/email-validation) for this endpoint.

## Signature

```ruby
def email_validation(query:, tags: nil)
```

## Arguments

Path parameters are positional. Names ending in `:` are keyword arguments, sent as query parameters or, for a request body, as JSON body fields. A keyword left out or `nil` is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query:` | `String` | yes | Specifies the email address to validate |
| `tags:` | `String, Array<String>` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |

## Response

`IdealPostcodes::Responses::EmailResponse`. Read fields with readers named as the API names them, such as `response.result`, or with `response["result"]`. `to_h` returns the decoded body.

## Result fields

`result` holds these fields, named as the API sends them.

| Name | Description |
| ---- | ----------- |
| `result` | `not_deliverable` when the address was found not to accept email, otherwise `deliverable`. Agrees with `deliverable`. One of `deliverable`, `not_deliverable`, `unknown`. |
| `deliverable` | Returns `true` if the email can be delivered. |
| `disposable` | Returns `true` if email comes from a disposable email service like temp-mail. |
| `free` | Returns `true` if the email originates from a free service like Outlook or Gmail. |
| `role` | Returns `true` if the address belongs to a role rather than a person, such as `admin`, `support` or `postmaster`. |
| `catchall` | Returns `true` if this domain accepts all emails regardless of username. |
| `suggestions` | Returns an array of suggested email addresses if the email address is not deliverable. The suggested emails are not validated. |

## Errors

An HTTP error raises `IdealPostcodes::ApiError` with the HTTP `status`, the API error `code` and the decoded `body`. A transport failure raises `IdealPostcodes::TransportError`. See [error handling](../errors.md).

## Example

```ruby title="email-validation.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")

response = client.email_validation(query: "support@ideal-postcodes.co.uk")

result = response.result

if result.is_a?(IdealPostcodes::Types::Email)
  puts result.result
  puts "Deliverable: #{result.deliverable}"
  puts "Disposable: #{result.disposable}"
else
  puts "Deliverability unknown"
end
```
