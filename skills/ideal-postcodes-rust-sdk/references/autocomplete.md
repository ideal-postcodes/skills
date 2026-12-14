# Autocomplete

`find_address()` turns a partial address into suggestions as the user types. `resolve_address()` turns the chosen suggestion into a full address.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::models::AutocompleteResultHit;
use ideal_postcodes::requests::{FindAddress, ResolveAddress};

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = FindAddress::new().query("9 Malyons Road").limit(5);
    let found = client.find_address(request).await?;
    let hits = found.result.unwrap_or_default().hits.unwrap_or_default();
    let Some(AutocompleteResultHit::UkAddressSuggestion(hit)) = hits.into_iter().next() else {
        println!("No UK matches");
        return Ok(());
    };

    let id = hit.id.unwrap_or_default();
    let response = client.resolve_address(ResolveAddress::new(id)).await?;
    let address = response.result.unwrap_or_default();
    println!(
        "{}, {}, {}",
        address.line_1.unwrap_or_default(),
        address.post_town.unwrap_or_default(),
        address.postcode.unwrap_or_default()
    );
    Ok(())
}
```

## Find suggestions
Call `find_address()` with the partial address in `query()`. The response holds `result.hits`, one per suggestion. An empty list means nothing matched.

A hit is an `AutocompleteResultHit`. `UkAddressSuggestion` is a UK suggestion, with a `udprn`. `AddressSuggestion` is a suggestion outside the UK. Each has an `id` to resolve and a `suggestion` to show. A hit of neither shape is read as `AddressSuggestion`, and the enum is `#[non_exhaustive]`, so a match needs a `_` arm.

`FindAddress` takes every other [`find_address()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/find-address) parameter as a setter: `limit()`, `context()` to search another country, and the filters and biases. See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/find-address) for each one.

The SDK runs on your server. Have the browser send each keystroke to an endpoint of yours that calls `find_address()`, so your key never leaves the server.

## Switch country
`key_availability()` lists the countries a key can search. It needs no credentials and costs nothing.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::requests::{FindAddress, KeyAvailability};

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let key = client.key_availability(KeyAvailability::new("ak_test")).await?;
    for country in key.result.unwrap_or_default().contexts.unwrap_or_default() {
        println!(
            "{} {} {}",
            country.emoji.unwrap_or_default(),
            country.description.unwrap_or_default(),
            country.iso_3.unwrap_or_default()
        );
    }

    // Context follows your server's IP address, so search the user's choice, defaulting to the UK.
    let request = FindAddress::new().query("9 Malyons Road").context("GBR");
    let found = client.find_address(request).await?;
    let hits = found.result.unwrap_or_default().hits.unwrap_or_default();
    println!("{} suggestions", hits.len());
    Ok(())
}
```

Each entry in `contexts` has `iso_3` (the `context()` code), `iso_2`, `description` and `emoji`. `context` is the licensed country that best matches the IP address the request came from, or `None` when none does. When the SDK runs on your server, that is your server's address, so take the user's choice over it.

## Resolve a suggestion
Pass the hit's `id` to `ResolveAddress::new()`. The result is an `Address` with `line_1`, `line_2`, `line_3`, `post_town`, `postcode`, `uprn` and the other standard fields. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses) for how to read them.

`native` holds the raw record from the address's source dataset, when the API returns one, as a `NativeRecord` with one variant per dataset.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::models::NativeRecord;
use ideal_postcodes::requests::ResolveAddress;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let response = client.resolve_address(ResolveAddress::new("paf_2670849")).await?;
    let address = response.result.unwrap_or_default();
    if let Some(NativeRecord::PafAddress(paf)) = address.native {
        println!("{}", paf.delivery_point_suffix.unwrap_or_default());
    }
    Ok(())
}
```

## Cost
Suggestions are free. Each `resolve_address()` costs one lookup. The API rate limits, then suspends, integrations that request suggestions without resolving any. The default limit is 3,000 suggestion requests per 5 minutes for each key and IP address.

## Errors
An HTTP error is `Error::Api`. A failed connection is `Error::Transport`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors) and [`resolve_address()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/resolve-address) for the parameters.
