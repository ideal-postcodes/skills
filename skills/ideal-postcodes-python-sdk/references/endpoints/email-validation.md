# `email_validation`

Validates an email address and reports whether it is deliverable.

Requires an API Key licensed for email validation. A query over 320 characters is rejected.

A validated address decrements your lookup balance. An address the API cannot check returns `unknown` and costs no lookup. An address whose domain does not resolve, or publishes no MX records, returns `not_deliverable` and also costs no lookup. Only those two domain failures populate `suggestions`. Every other response returns an empty list.

Use `test@iddqd.org` to test your integration. It always returns the same `deliverable` response, costs no lookup and needs no email validation licence. The query is matched ignoring case and surrounding whitespace.

## Endpoint

`GET /emails`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/email-validation) for this endpoint.

## Import

```python
from ideal_postcodes import IdealPostcodes
```

Call `email_validation` on the `IdealPostcodes` client. Path parameters are positional; query and body parameters are keyword-only.

## Path parameters

_None._

## Query parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `str` | yes | Specifies the email address to validate |
| `tags` | `str` | no | A comma separated list of tags to query over. Useful if you want to specify the circumstances in which the request was made. If you specify multiple tags, the response comprises only requests that satisfy all of them. Searching `"foo,bar"` queries only requests tagged both `"foo"` and `"bar"`. |

## Response type

```python
from ideal_postcodes.types import EmailValidationResult
```

`EmailValidationResult` is an alias of `Email | UnknownEmail`, from the same module.

## Result fields

`result` holds these fields, named as the API sends them.

| Name | Description |
| ---- | ----------- |
| `result` | One of `deliverable`, `not_deliverable`, `unknown`. |
| `deliverable` | Returns `true` if the email can be delivered. |
| `disposable` | Returns `true` if email comes from a disposable email service like temp-mail. |
| `free` | Returns `true` if the email originates from a free service like Outlook or Gmail. |
| `role` | Returns `true` if email address represents an organisational role like `admin`, `support`, `postmaster` etc. |
| `catchall` | Returns `true` if this domain accepts all emails regardless of username. |
| `suggestions` | Returns an array of suggested email addresses if the email address is not deliverable. The suggested emails are not validated. |

## Errors

Unsuccessful HTTP responses raise `APIError` or a subclass, with the HTTP `status` and the API error `code` and `message`. Connection failures and timeouts raise `TransportError`. Unexpected responses raise `ProtocolError`. All derive from `ClientError`. A result that does not match the spec is returned unvalidated with a `ResponseValidationWarning`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/python/errors).

## Example

```python title="email_validation.py"
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    email = client.email_validation(query="test@iddqd.org")
```
