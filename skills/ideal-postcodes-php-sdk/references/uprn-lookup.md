# UPRN lookup

To get the address for a UPRN, call `addresses()` with the `uprn` filter and no query. The UPRN (Unique Property Reference Number) is the number UK local authorities assign to each property and Ordnance Survey maintains.

```php title="uprn_lookup.php"
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test');
$hits = $client->addresses(['uprn' => 50002012147])->result->hits;

if ($hits !== []) {
    $address = $hits[0];
    $lines = [$address->line1, $address->line2, $address->line3, $address->postTown, $address->postcode];
    echo implode(', ', array_filter($lines)), PHP_EOL;
    echo $address->latitude, ' ', $address->longitude, PHP_EOL;
}
```

This prints `9 Malyons Road, Hextable, Swanley, BR8 7RE`, then `51.4110222 0.1788442`. The `query` parameter is optional, so pass the `uprn` filter alone.

## Result
`hits` is a list of `AddressListItem` objects. The properties most integrations need:

| Property | Type | Notes |
| --- | --- | --- |
| `line1`, `line2`, `line3` | `string` | Address lines, empty strings when unused |
| `postTown`, `postcode` | `string` | Royal Mail post town and formatted postcode |
| `uprn` | `string` | Up to 12 digits, so store it as text or a 64-bit integer |
| `udprn` | `int\|string` | Royal Mail delivery point reference for the same premise |
| `latitude`, `longitude` | `float\|string` | WGS84 coordinates. Empty strings when the address has no location |

[Standard Address](https://docs.ideal-postcodes.co.uk/docs/address) lists every field.

## Several addresses per UPRN
A key with PAF Alias returns the Royal Mail record plus each alias for the same property. UPRN `1`, Bristol City Council, returns three hits: the `paf` record and two `pafa` aliases with different department lines. Check `dataset` on each hit if you want the Royal Mail record only.

## UPRN not found
`hits` is empty and the request costs nothing. It does not throw.

## Batch size
The `uprn` filter does not take a comma-separated list, so send one request per UPRN.

## Cost
One lookup when the UPRN matches an address. Your key needs one of PAF, Multiple Residence, Not Yet Built, PAF Alias, PAF Welsh, AddressBase or AddressBase Premium.

See [`addresses()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/addresses) for the other filters, such as `postcode_outward` and `post_town`.
