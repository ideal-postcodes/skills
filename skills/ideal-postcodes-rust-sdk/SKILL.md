---
name: ideal-postcodes-rust-sdk
description: Use when integrating the Ideal Postcodes Rust SDK (the ideal-postcodes crate). Covers postcode and UPRN lookup, autocomplete, address cleanse, email and phone validation, API keys, licensees, optional fields, union and open enums, the blocking client and error handling, plus a reference for every API operation.
license: SEE LICENSE IN LICENSE
metadata:
  author: ideal-postcodes
  homepage: https://ideal-postcodes.co.uk
references:
  - setup.md
  - postcode-lookup.md
  - uprn-lookup.md
  - autocomplete.md
  - address-cleanse.md
  - email-validation.md
  - phone-validation.md
  - keys.md
  - licensees.md
  - responses.md
  - errors.md
  - endpoints/
---

# Ideal Postcodes Rust SDK

Call the Ideal Postcodes API from Rust 1.85 or later with one typed method and request type per API operation, async on tokio or blocking.

```bash
cargo add ideal-postcodes
cargo add tokio --features macros,rt-multi-thread
```

```rust
use ideal_postcodes::Client;
use ideal_postcodes::requests::Postcodes;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let response = client.postcodes(Postcodes::new("BR8 7RE")).await?;
    for address in response.result.unwrap_or_default() {
        println!(
            "{}, {}, {}",
            address.line_1.unwrap_or_default(),
            address.post_town.unwrap_or_default(),
            address.postcode.unwrap_or_default()
        );
    }
    Ok(())
}
```

The crate is `ideal-postcodes`; the library is `ideal_postcodes`. Create one `Client` and reuse it: clones are cheap and share one connection pool.

## Methods

Each API operation is one method, named from its operation ID in snake case: `postcodes()`, `addresses()`, `address_cleanse()`, `find_address()`, `resolve_address()`, `find_place()`, `resolve_place()`, `email_validation()`, `phone_number_validation()`, `key_availability()`, `key_details()`, `key_usage()`, `key_logs()`, `list_licensees()` and so on. `references/endpoints/` has one page per method.

Every method takes one request type from `ideal_postcodes::requests`, named after the operation in Studly case (`Postcodes`, `FindAddress`, `AddressCleanse`). `new()` takes the path parameters and required values; everything optional is a chained setter: `FindAddress::new().query("9 Malyons Road").limit(5)`, `KeyUsage::new("ak_test").start(ms).end(ms)`. Responses are in `ideal_postcodes::models`.

`client.lookup_postcode(Postcodes::new(...))` is the one hand-written method: it returns `PostcodeLookup::Found(response)` or `PostcodeLookup::NotFound { suggestions }` instead of an error for an unknown postcode. `postcodes()` returns that case as `Error::Api` with code `4040`.

## Rules agents get wrong

- **Every response field is an `Option`**, lists included (`Option<Vec<T>>`). Read with `unwrap_or_default()`, `as_deref()` or `match`; never `unwrap()` a field.
- **Unions are enums with boxed variants**, all `#[non_exhaustive]`. An unknown shape is read as the variant the enum's docs name; only native records (`NativeRecord`, `AddressListItemNative`, `PlaceNative`) have a `Raw(serde_json::Value)` variant: `AutocompleteResultHit::UkAddressSuggestion`, `CleanseResponseResult::GbrCleanseMatch`, `EmailResponseResult::Email`, `PhoneNumberResponseResult::PhoneNumber`, `NativeRecord::PafAddress`. Every `match` needs a `_` arm.
- **Fixed-value fields are open enums** (`Dataset`, `PremiseMatch`, `NetworkType`), `#[non_exhaustive]`, with `Other(String)` for values the SDK does not know. `as_str()` gives the API's spelling.
- **`extra`** on every model holds unknown fields and values of the wrong type; that field is then `None`. Serialising a model writes `extra` back. A list item of the wrong kind is dropped on decode, and is the one value serialising does not give back.
- **Keyword fields are raw identifiers**: the cleanse match is `found.r#match`.
- **`StringOrNumber`** (`udprn`, `longitude`, `latitude` on some types) is a string from one dataset and a number from another. Use `Display` or `as_f64()`.
- **Nested body objects have their own request types**, named request plus field: `UpdateKeyDetails::new(key).daily_limit(UpdateKeyDetailsDailyLimit::new().limit(Some(1000)))`. A nullable field takes an `Option`; `None` sends `null` (`limit(None)` removes the limit).
- **Timestamps** on `KeyUsage` and `KeyLogs` are `i64` milliseconds since the Unix epoch. `key_logs()` returns CSV text in a `String`, not a model.
- **`true`-only flags are `bool` setters**, sent only when true: `remove_organisation(true)`, `current_carrier(true)`.
- **Blocking**: enable the `blocking` feature and build with `Client::builder().api_key(...).build_blocking()?`. Same methods without `.await`. Never build or call it inside an async runtime.
- **TLS** is rustls by default. For the platform library: `default-features = false, features = ["native-tls"]`.
- **Licensee paging.** `list_licensees()` returns up to 100 per call; set `starting_after()` to the `id` of the last licensee while `has_more` is `Some(true)`.

## Authentication and errors

`Client::new("ak_...")` covers address, place, email and phone methods. Key management (except `key_availability()`), licensee and config methods need a Management Key (`uk_...`): `Client::builder().api_key(...).management_key(...).build()?`. Load it from a secret store and never ship it to a browser. The builder also sets `timeout()` (30 seconds by default), `user_agent()`, `http_client()` and `base_url()`.

Every method returns `Result<T, ideal_postcodes::Error>`. `Error::Api { status, code, message, body, .. }` is a 4xx or 5xx response, `code` being the API's code such as `Some(4040)`. `Error::Transport(reqwest::Error)` is a failed connection or timeout (`e.is_timeout()`). `MissingApiKey` and `MissingManagementKey` are returned before any request. `Decode` is a success body that is not a JSON object; a JSON body of an unexpected shape is never an error. The SDK never retries: a timed-out lookup may already be charged. See [error handling](./references/errors.md).

## References

- [Setup](./references/setup.md): features, TLS, the blocking client, client options and credentials
- [Postcode lookup](./references/postcode-lookup.md)
- [UPRN lookup](./references/uprn-lookup.md)
- [Autocomplete](./references/autocomplete.md)
- [Address cleanse](./references/address-cleanse.md)
- [Email validation](./references/email-validation.md)
- [Phone validation](./references/phone-validation.md)
- [API keys](./references/keys.md)
- [Licensees](./references/licensees.md)
- [Responses](./references/responses.md): options, `extra`, union and open enums, `StringOrNumber` and native records
- [Error handling](./references/errors.md)
- [Operations](./references/endpoints/index.md)
