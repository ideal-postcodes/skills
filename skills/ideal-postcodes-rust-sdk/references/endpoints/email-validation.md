# `client.email_validation()`

Validates an email address and reports whether it is deliverable.

Requires an API key licensed for email validation. A query over 320 characters is rejected.

A validated address decrements your lookup balance. An address the API cannot check returns `unknown` and costs no lookup. An address whose domain does not resolve, or publishes no MX records, returns `not_deliverable` and also costs no lookup. Only those two domain failures populate `suggestions`. Every other response returns an empty list.

Use `test@iddqd.org` to test your integration. It always returns the same `deliverable` response, costs no lookup and works on a key without email validation. The query is matched ignoring case and surrounding whitespace.

## Endpoint

`GET /emails`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/email-validation) for this endpoint.

## Signature

```rust
pub async fn email_validation(&self, request: requests::EmailValidation) -> Result<models::EmailResponse, Error>
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `request` | `requests::EmailValidation` | yes | Path parameters and required values are arguments of `EmailValidation::new`; set the others with the setter of the same name. |

## Query parameters

Required parameters are arguments of the request's `new`; set the others with the setter of the same name.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `String` | yes | Specifies the email address to validate |
| `tags` | `String` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |

## Response

`models::EmailResponse`. Every field is an `Option`, and a value of an unexpected type is kept in the type's `extra` map, so a change in the API never fails a call. See [responses](../responses.md).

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

An HTTP error returns `Error::Api` with the status, the API's error code, its message and the raw body. A connection or timeout failure returns `Error::Transport`. An operation that needs a credential the client lacks returns `Error::MissingApiKey` or `Error::MissingManagementKey` before any request. See [error handling](../errors.md).

## Example

```rust title="email-validation.rs"
//! Validate an email address.

use ideal_postcodes::Client;
use ideal_postcodes::models::EmailResponseResult;
use ideal_postcodes::requests::EmailValidation;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = EmailValidation::new("support@ideal-postcodes.co.uk");
    let response = client.email_validation(request).await?;
    match response.result {
        Some(EmailResponseResult::Email(email)) => {
            if let Some(result) = email.result {
                println!("{result}");
            }
            println!("Deliverable: {}", email.deliverable.unwrap_or_default());
            println!("Disposable: {}", email.disposable.unwrap_or_default());
        }
        _ => println!("Deliverability unknown"),
    }
    Ok(())
}
```
