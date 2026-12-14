# UPRN lookup

To get the address for a UPRN, call `addresses()` with the `uprn()` filter and no query. The UPRN (Unique Property Reference Number) is the number UK local authorities assign to each property and Ordnance Survey maintains.

```rust title="src/main.rs"
use ideal_postcodes::Client;
use ideal_postcodes::requests::Addresses;

#[tokio::main]
async fn main() -> Result<(), ideal_postcodes::Error> {
    let client = Client::new("ak_test");
    let response = client.addresses(Addresses::new().uprn(50002012147)).await?;
    let hits = response.result.unwrap_or_default().hits.unwrap_or_default();
    if let Some(address) = hits.first() {
        println!(
            "{}, {}, {}",
            address.line_1.as_deref().unwrap_or_default(),
            address.post_town.as_deref().unwrap_or_default(),
            address.postcode.as_deref().unwrap_or_default()
        );
    }
    Ok(())
}
```

This prints `9 Malyons Road, Swanley, BR8 7RE`. `query()` is optional, so set the `uprn()` filter alone.

## Several addresses per UPRN
A key with PAF Alias returns the Royal Mail record plus each alias for the same property. UPRN `1`, Bristol City Council, returns three hits: the `paf` record and two `pafa` aliases with different department lines. Check `dataset` on each hit if you want the Royal Mail record only.

## UPRN not found
`hits` is empty and the request costs nothing. It does not return an error.

## Batch size
Send one request per UPRN: the `uprn()` filter takes a single value. A `Client` is cheap to clone and its clones share one connection pool, so run requests concurrently if you need throughput.

## Cost
One lookup when the UPRN matches an address. Your key needs one of PAF, Multiple Residence, Not Yet Built, PAF Alias, PAF Welsh, AddressBase or AddressBase Premium.

See [`addresses()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/addresses) for the other filters, such as `postcode_outward()` and `post_town()`.
