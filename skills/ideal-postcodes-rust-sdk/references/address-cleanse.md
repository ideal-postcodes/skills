# Address cleanse

`address_cleanse()` matches a freeform UK address to the closest address on file and scores the match. Use it to clean addresses you already hold, such as a CRM export.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::models::CleanseResponseResult;
use ideal_postcodes::requests::AddressCleanse;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = AddressCleanse::new("9 Malyons Rd, Swanley, BR8 7RE");
    let response = client.address_cleanse(request).await?;
    match response.result {
        Some(CleanseResponseResult::GbrCleanseMatch(found)) if found.confidence > Some(0.0) => {
            let address = found.r#match.unwrap_or_default();
            println!(
                "{}, {} ({})",
                address.line_1.unwrap_or_default(),
                address.postcode.unwrap_or_default(),
                found.confidence.unwrap_or_default()
            );
        }
        _ => println!("No match"),
    }
    Ok(())
}
```

## Match or no match
Match on the result and check the score. A match is `GbrCleanseMatch`, with a `confidence` above 0 and the matched `Address` in `r#match` (`match` is a Rust keyword). A no-match is `GbrCleanseNoMatch`, with every score at 0, no address and every match level at `NO_MATCH`. A result of neither shape is read as `GbrCleanseMatch`, so check `confidence` rather than the variant alone.

## Separate postcode
If your records keep the postcode or post town in their own fields, set `postcode()` and `post_town()` on the request alongside the query rather than joining them into it. The other setters are `county()`, `context()`, `tags()` and `remove_organisation()`.

## Addresses outside the UK
Set `context()` to the country's ISO 3166-1 alpha-3 code. Cleanse defaults to the UK. The address datasets your key is licensed for decide which countries it can cleanse.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::models::CleanseResponseResult;
use ideal_postcodes::requests::AddressCleanse;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request =
        AddressCleanse::new("1600 Pennsylvania Avenue NW, Washington, DC 20500").context("usa");
    let response = client.address_cleanse(request).await?;
    if let Some(CleanseResponseResult::GbrCleanseMatch(found)) = response.result {
        println!("{:?}", found.r#match.unwrap_or_default().postcode);
    }
    Ok(())
}
```

The result has the same shape for every country, so a match elsewhere is still a `GbrCleanseMatch` and the check above works unchanged.

## Organisation in address lines
Set `remove_organisation(true)`. The organisation and department names are dropped from the address lines and the remaining lines move up. Use it when you deliver to people rather than businesses.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::models::CleanseResponseResult;
use ideal_postcodes::requests::AddressCleanse;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = AddressCleanse::new("10 Downing Street, London, SW1A 2AA").remove_organisation(true);
    let response = client.address_cleanse(request).await?;
    if let Some(CleanseResponseResult::GbrCleanseMatch(found)) = response.result {
        // "10 Downing Street", not the organisation
        println!("{:?}", found.r#match.unwrap_or_default().line_1);
    }
    Ok(())
}
```

`organisation_name`, `department_name` and the `native` record are unchanged. If removing the names would leave no address lines, they are kept.

## Confidence score
The right threshold depends on your data. Each wrong, missing or misspelt element lowers the score, and one source tends to repeat the same mistakes. Cleanse a sample, sort it by `confidence` and set your threshold where the matches start to go wrong.

The result also scores each element separately, in `organisation_match`, `premise_match`, `thoroughfare_match`, `locality_match`, `post_town_match` and `postcode_match`. Each is an open enum such as `PremiseMatch::Full`; see [new API values](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses#new-api-values). The [API reference](https://docs.ideal-postcodes.co.uk/docs/api/address-cleanse) explains each level.

## Cost
One lookup for a match. A no-match costs nothing.

See [`address_cleanse()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/address-cleanse) for the body and parameters.
