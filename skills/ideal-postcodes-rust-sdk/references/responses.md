# Responses

Every method returns a response type from `ideal_postcodes::models`, decoded from the API's JSON. Fields are snake case, as the API sends them: `line_1`, `post_town`. A name that is a Rust keyword takes the raw form, such as `r#match`.

## Optional fields
Every field is an `Option`. A field the API leaves out or sends as `null` is `None`, so read each one with `unwrap_or_default()`, `as_deref()` or a `match`. Lists are `Option<Vec<T>>` too, keeping a missing list apart from an empty one; `unwrap_or_default()` gives the empty list. An item of the wrong kind inside a list is dropped and the rest are kept.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::requests::ResolveAddress;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let response = client.resolve_address(ResolveAddress::new("paf_2670849")).await?;
    let address = response.result.unwrap_or_default();
    let lines = [&address.line_1, &address.line_2, &address.line_3];
    for line in lines.into_iter().flatten().filter(|l| !l.is_empty()) {
        println!("{line}");
    }
    println!("{}", address.postcode.as_deref().unwrap_or("no postcode"));
    Ok(())
}
```

Every model implements `Default`, `Clone`, `Debug`, `PartialEq` and serde's `Serialize` and `Deserialize`.

## Extra fields
Each type has an `extra` map, a `serde_json::Map`. It holds every field the SDK does not know, such as one the API added after this version, and any value whose type does not match the field, which then stays `None`. Read a new field from `extra` until you upgrade.

Serialising a response with `serde_json::to_string()` writes the known fields and `extra` back, so nothing the API sent is lost when you store or forward it, except a list item of the wrong kind, which was dropped when decoding.

## Fields with more than one shape
Some results come in one of several forms. Each is an enum with one variant per form, holding that type. A result of no known form is read as one of the variants, named in the enum's documentation, with its unknown fields in `extra`. Native records (`NativeRecord` and the `native` field on a place) instead keep it as JSON in a `Raw` variant. The enums are `#[non_exhaustive]`, so a match needs a `_` arm.

| Field | Enum | Variants |
| --- | --- | --- |
| `find_address()` hits | `AutocompleteResultHit` | `UkAddressSuggestion` with a `udprn`, or `AddressSuggestion` for addresses outside the UK |
| `address_cleanse()` result | `CleanseResponseResult` | `GbrCleanseMatch` with an address in `r#match`, or `GbrCleanseNoMatch` |
| `email_validation()` result | `EmailResponseResult` | `Email`, or `UnknownEmail` when deliverability cannot be checked |
| `phone_number_validation()` result | `PhoneNumberResponseResult` | `PhoneNumber`, or `InvalidPhoneNumber` |
| `find_place()` hits | `PlaceResultHit` | `PlaceSuggestion` |
| An address's `native` record | `NativeRecord` | `PafAddress`, `AbpAddress` and one per dataset |

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::models::CleanseResponseResult;
use ideal_postcodes::requests::AddressCleanse;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = AddressCleanse::new("9 Malyons Rd, Swanley, BR8");
    match client.address_cleanse(request).await?.result {
        Some(CleanseResponseResult::GbrCleanseMatch(found)) => {
            let postcode = found.r#match.unwrap_or_default().postcode;
            println!("{postcode:?} with confidence {:?}", found.confidence);
        }
        Some(CleanseResponseResult::GbrCleanseNoMatch(_)) => println!("No match"),
        other => println!("Unexpected result: {other:?}"),
    }
    Ok(())
}
```

## Strings or numbers
A few fields arrive as a string from one dataset and a number from another, such as `longitude`, `latitude` and `udprn` on some types. These are `ideal_postcodes::StringOrNumber`, with a `String` and a `Number` variant. It implements `Display`, and `as_f64()` parses either form. A number is kept exactly as sent.

## New API values
A field with a fixed set of values is an open enum, such as `PremiseMatch` on a cleanse result or `Dataset` on an address. Each known value is a variant, and a value added to the API later arrives as `Other(String)` holding the value as sent. `as_str()` and `Display` give the API's own spelling.

```rust
use ideal_postcodes::models::Dataset;

fn describe(dataset: &Dataset) -> &str {
    match dataset {
        Dataset::Paf => "Royal Mail",
        Dataset::Abp => "AddressBase Premium",
        other => other.as_str(),
    }
}
```

Decoding never fails on shape. A missing field is `None`, a wrong-typed one is `None` with the value kept in `extra`, and a whole number sent as a float, such as `2.0`, fills an integer field; `2.7` does not and stays in `extra`. Errors come from HTTP and the network only. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Native record
`native` on an address is the raw record from the address's source dataset, as a `NativeRecord` variant named for the dataset: `PafAddress` for Royal Mail PAF, `AbpAddress` for AddressBase Premium, `UspsAddress` for the United States and so on. The `dataset` field on the address says which. `native` is `None` when the API sends no record. A dataset the SDK does not know yet is `NativeRecord::Raw`, holding the record as JSON, so a new dataset never breaks your integration.

A few native fields have names that are not English, such as the Korean `법정읍면동명`. Rust accepts them as identifiers, so the field has the same name.

The [data sources](https://docs.ideal-postcodes.co.uk/docs/data) pages document every dataset's fields.
