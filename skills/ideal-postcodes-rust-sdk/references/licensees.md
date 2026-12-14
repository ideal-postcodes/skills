# Licensees

A licensee is a client of yours that uses Ideal Postcodes data under your key. Sublicensing lets a platform serve many clients from one account and one bill, with each client's usage kept separate. The licensee methods create, list, update and cancel them.

Your key must be a sublicensing key; [contact us](https://ideal-postcodes.co.uk/contact-us) to convert one. Every method needs a [Management Key](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/setup#management-key).

## Add a licensee
Call `create_licensee()` with the client's legal name and address. The result carries the licensee's own key, beginning `sl_`, in `key`, and its `id` for the other methods.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::requests::CreateLicensee;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder()
        .management_key(std::env::var("IDPC_MANAGEMENT_KEY").unwrap_or_default())
        .build()?;
    let request = CreateLicensee::new("ak_test")
        .name("Example Ltd")
        .address("9 Malyons Road, Swanley")
        .postcode("BR8 7RE")
        .whitelist(["https://www.example.com"]);
    let licensee = client.create_licensee(request).await?.result.unwrap_or_default();
    println!("{:?} {:?}", licensee.id, licensee.key);
    Ok(())
}
```

Your licensees must accept Royal Mail's terms of use. Including them in your own terms is enough.

## List licensees
`list_licensees()` returns 10 per call by default and up to 100 with `limit()`, oldest first, without cancelled ones. `has_more` says whether more exist: to fetch the next page, set `starting_after()` to the `id` of the last licensee on this one. Set `query()` to filter by name.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::requests::ListLicensees;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::builder()
        .management_key(std::env::var("IDPC_MANAGEMENT_KEY").unwrap_or_default())
        .build()?;
    let mut after: Option<String> = None;
    loop {
        let mut request = ListLicensees::new("ak_test").limit(100);
        if let Some(id) = &after {
            request = request.starting_after(id);
        }
        let result = client.list_licensees(request).await?.result.unwrap_or_default();
        let licensees = result.licensees.unwrap_or_default();
        for licensee in &licensees {
            println!("{:?}", licensee.name);
        }
        after = licensees.last().and_then(|l| l.id.clone());
        if result.has_more != Some(true) || after.is_none() {
            break;
        }
    }
    Ok(())
}
```

## Change or cancel
Pass the key and the licensee's `id`:

- `update_licensee()` changes the `name()`, `address()`, `postcode()`, allowed URLs (`whitelist()`) or `daily()` limit
- `regenerate_licensee_key()` issues a new `sl_` key. The old one stops working at once
- `delete_licensee()` cancels the licensee. Its key stops working. Contact us to reverse it

`retrieve_licensee()` returns one licensee by `id`.

## Billing
Each licensee buys lookups in blocks of 100, so a client who uses 60 lookups is billed for 100 and the next 40 cost nothing. Report one licensee's usage by setting `licensee()` on `KeyUsage` or `KeyLogs`. See [API keys](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/keys).

To send requests on a licensee's behalf, create a client with its `sl_` key in place of your API key.

See [`create_licensee()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/create-licensee) and [`list_licensees()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/list-licensees) for the body and parameters.
