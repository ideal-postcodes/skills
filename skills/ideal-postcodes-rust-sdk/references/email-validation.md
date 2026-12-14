# Email validation

`email_validation()` checks whether an email address can receive mail before you store it. It also flags disposable, free, role and catch-all addresses.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::models::EmailResponseResult;
use ideal_postcodes::requests::EmailValidation;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let response = client
        .email_validation(EmailValidation::new("support@ideal-postcodes.co.uk"))
        .await?;
    match response.result {
        Some(EmailResponseResult::Email(email)) => {
            println!("Deliverable: {:?}", email.deliverable);
            println!("Suggestions: {:?}", email.suggestions.unwrap_or_default());
        }
        _ => println!("Could not check this address"),
    }
    Ok(())
}
```

Your key needs email validation enabled.

## Result
`result` on each variant is one of three values:

| `result` | Meaning | Variant |
| --- | --- | --- |
| `deliverable` | The mailbox accepts mail | `Email`, with `deliverable` `Some(true)` |
| `not_deliverable` | Mail will bounce, or the domain cannot receive mail | `Email`, with `deliverable` `Some(false)` |
| `unknown` | The API could not check the address | `UnknownEmail`, with no flags |

An `Email` carries four more flags, each an `Option<bool>`:

- `disposable`: a throwaway domain, such as temp-mail.org
- `free`: a free provider, such as gmail.com or outlook.com
- `role`: a role mailbox, such as admin@ or support@
- `catchall`: the domain accepts mail for any mailbox, so a `deliverable` result proves less

## Corrections
When the domain does not resolve or publishes no MX records, `suggestions` can hold corrected email addresses. The API does not validate them, so check a suggestion before you use it. Every other result returns an empty list.

## Cost
One lookup for a checked address. An `unknown` result costs nothing, and neither does a domain that does not resolve or has no MX records. The API rejects an address over 320 characters with `Error::Api`.

See [`email_validation()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/email-validation) for the parameters and the [email validation guide](https://docs.ideal-postcodes.co.uk/docs/guides/email-validation) for how the checks work.
