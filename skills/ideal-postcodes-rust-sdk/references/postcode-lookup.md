# Postcode lookup

`lookup_postcode()` returns the addresses at a postcode. An unknown postcode is a result, not an error: `PostcodeLookup::NotFound` carries the API's closest matching postcodes.

```rust title="src/main.rs"
use ideal_postcodes::requests::Postcodes;
use ideal_postcodes::{Client, PostcodeLookup};

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    match client.lookup_postcode(Postcodes::new("BR8 7RE")).await? {
        PostcodeLookup::Found(response) => {
            for address in response.result.unwrap_or_default() {
                println!(
                    "{}, {}, {}",
                    address.line_1.unwrap_or_default(),
                    address.post_town.unwrap_or_default(),
                    address.postcode.unwrap_or_default()
                );
            }
        }
        PostcodeLookup::NotFound { suggestions } => println!("Did you mean: {suggestions:?}"),
        _ => {}
    }
    Ok(())
}
```

`PostcodeLookup` is `#[non_exhaustive]`, so a match needs the `_` arm. `addresses()` returns the found addresses as a slice, empty when the postcode was not found.

`postcodes()` makes the same request but returns an unknown postcode as `Error::Api` with code `4040`. Use it when you would treat a missing postcode as an error anyway.

## Return value
`Found` holds a `PostcodeResponse`.

| Field | Contents |
| --- | --- |
| `result` | The addresses on this page, as `AddressListItem` values |
| `total` | Addresses at the postcode across all pages |
| `page` and `limit` | This page's number, from 0, and its size |

The fields most forms need on each `AddressListItem`. Every field is an `Option`:

| Field | Type | Notes |
|---|---|---|
| `line_1`, `line_2`, `line_3` | `String` | Address lines, empty strings when unused |
| `post_town` | `String` | Royal Mail post town, a routing instruction rather than the nearest town |
| `postcode` | `String` | Formatted postcode, e.g. `BR8 7RE` |
| `uprn` | `String` | Unique Property Reference Number. Empty when unavailable |
| `udprn` | `StringOrNumber` | Royal Mail Unique Delivery Point Reference Number. `0` when a UK dataset has none, `""` outside the UK. It implements `Display`; see [strings or numbers](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/responses#strings-or-numbers) |

The [API reference](https://docs.ideal-postcodes.co.uk/docs/api/postcodes) lists every field.

An unfound postcode costs no lookup. `suggestions` is empty when the input is too far from a valid postcode. Other errors, such as an invalid key or an empty balance, return `Err`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/errors).

## Multiple Residence pagination
The API returns 100 addresses per page, from page `0`. Only a few large Multiple Residence postcodes need more than one page. Set `page()` on the request and loop until you hold `total` addresses.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::requests::Postcodes;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let mut addresses = Vec::new();
    for page in 0.. {
        let response = client.postcodes(Postcodes::new("CV4 7AL").page(page)).await?;
        let total = response.total.unwrap_or_default();
        let found = response.result.unwrap_or_default();
        let done = found.is_empty();
        addresses.extend(found);
        if done || addresses.len() as i64 >= total {
            break;
        }
    }
    println!("{} addresses", addresses.len());
    Ok(())
}
```

A page past the end returns no addresses and the same `total`, without an error. The API pages through the first 10,000 addresses only: page `100` and above return `Error::Api` with code `40012`.

Each page that returns addresses costs one lookup. A page past the end costs nothing. CV4 7AL holds about 5,900 addresses, so the loop makes 59 requests and spends 59 lookups. `ak_test` allows 5 lookups a day, so run it with your own key.

## Field selection
Set `filter()` to the fields you need, as a comma-separated list of API field names. Fields left out of the response are `None`.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::requests::Postcodes;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let request = Postcodes::new("BR8 7RE").filter("line_1,line_2,post_town,postcode");
    let response = client.postcodes(request).await?;
    if let Some(first) = response.result.unwrap_or_default().first() {
        println!("{:?}", first.line_1);
    }
    Ok(())
}
```

Every parameter is on the [`postcodes()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/postcodes) reference page.
