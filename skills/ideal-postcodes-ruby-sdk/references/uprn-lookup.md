# UPRN lookup

To get the address for a UPRN, call `addresses` with the `uprn:` filter and no query. The UPRN (Unique Property Reference Number) is the number UK local authorities assign to each property and Ordnance Survey maintains.

```ruby title="uprn_lookup.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")
address = client.addresses(uprn: 50002012147).result.hits.first

if address
  lines = [address.line_1, address.line_2, address.line_3, address.post_town, address.postcode]
  puts lines.reject(&:empty?).join(", ")
  puts "#{address.latitude} #{address.longitude}"
end
```

This prints `9 Malyons Road, Hextable, Swanley, BR8 7RE`, then `51.4110222 0.1788442`. The `query:` keyword is optional, so pass the `uprn:` filter alone.

## Result

`hits` is an array of `AddressListItem` objects. The readers most integrations need:

| Reader | Type | Notes |
| --- | --- | --- |
| `line_1`, `line_2`, `line_3` | `String` | Address lines, empty strings when unused |
| `post_town`, `postcode` | `String` | Royal Mail post town and formatted postcode |
| `uprn` | `String` | Up to 12 digits, so store it as text or a 64-bit integer |
| `udprn` | `Integer \| String` | Royal Mail delivery point reference for the same premise |
| `latitude`, `longitude` | `Float \| String` | WGS84 coordinates. Empty strings when the address has no location |

[Standard Address](https://docs.ideal-postcodes.co.uk/docs/address) lists every field.

## Several addresses per UPRN

A key with PAF Alias returns the Royal Mail record plus each alias for the same property. UPRN `1`, Bristol City Council, returns three hits: the `paf` record and two `pafa` aliases with different department lines. Check `dataset` on each hit if you want the Royal Mail record only.

## UPRN not found

`hits` is empty and the request costs nothing. It does not raise.

## One UPRN per request

The `uprn:` filter does not take a comma-separated list, so send one request per UPRN.

## Cost

One lookup when the UPRN matches an address. Your key needs one of PAF, Multiple Residence, Not Yet Built, PAF Alias, PAF Welsh, AddressBase or AddressBase Premium.

See [`addresses`](https://docs.ideal-postcodes.co.uk/docs/sdks/ruby/endpoints/addresses) for the other filters, such as `postcode_outward:` and `post_town:`.
