# UPRN lookup

To get the address for a UPRN, call `AddressesAsync()` with the `Uprn` filter and no query. The UPRN (Unique Property Reference Number) is the number UK local authorities assign to each property and Ordnance Survey maintains.

```csharp title="UprnLookup.cs"
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test");

var hits = (await client.AddressesAsync(new AddressesParams { Uprn = 50002012147 })).Result.Hits;

if (hits.Count > 0)
{
    var address = hits[0];
    string[] lines = [address.Line1, address.Line2, address.Line3, address.PostTown, address.Postcode];
    Console.WriteLine(string.Join(", ", lines.Where(line => line != "")));
    Console.WriteLine($"{address.Latitude} {address.Longitude}");
}
```

This prints `9 Malyons Road, Hextable, Swanley, BR8 7RE`, then `51.4110222 0.1788442`. `Query` is optional, so set the `Uprn` filter alone.

## Result
`Hits` holds `AddressListItem` objects. The properties most integrations need:

| Property | Type | Notes |
| --- | --- | --- |
| `Line1`, `Line2`, `Line3` | `string` | Address lines, empty strings when unused |
| `PostTown`, `Postcode` | `string` | Royal Mail post town and formatted postcode |
| `Uprn` | `string` | Up to 12 digits, so store it as text or a `long` |
| `Udprn` | `Scalar` | Royal Mail delivery point reference for the same premise |
| `Latitude`, `Longitude` | `Scalar` | WGS84 coordinates. Empty when the address has no location. Read them with `TryGetDouble()`; see [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/responses) |

[Standard Address](https://docs.ideal-postcodes.co.uk/docs/address) lists every field.

## Several addresses per UPRN
A key with PAF Alias returns the Royal Mail record plus each alias for the same property. UPRN `1`, Bristol City Council, returns three hits: the `paf` record and two `pafa` aliases with different department lines. Check `Dataset` on each hit if you want the Royal Mail record only.

## UPRN not found
`Hits` is empty and the request costs nothing. It does not throw.

## Batch size
One UPRN per request. The `Uprn` filter takes a single number.

## Cost
One lookup when the UPRN matches an address. Your key needs one of PAF, Multiple Residence, Not Yet Built, PAF Alias, PAF Welsh, AddressBase or AddressBase Premium.

See [`AddressesAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/addresses) for the other filters, such as `PostcodeOutward` and `PostTown`.
