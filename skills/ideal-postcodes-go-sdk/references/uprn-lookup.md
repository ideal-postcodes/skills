# UPRN lookup

To get the address for a UPRN, call `Addresses()` with the `UPRN` filter and no query. The UPRN (Unique Property Reference Number) is the number UK local authorities assign to each property and Ordnance Survey maintains.

```go title="uprn.go"
package main

import (
	"context"
	"fmt"
	"log"
	"strings"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	res, err := client.Addresses(context.Background(), &idealpostcodes.AddressesParams{UPRN: 50002012147})
	if err != nil {
		log.Fatal(err)
	}
	if len(res.Result.Hits) == 0 {
		return
	}
	address := res.Result.Hits[0]
	var lines []string
	for _, line := range []string{address.Line1, address.Line2, address.Line3, address.PostTown, address.Postcode} {
		if line != "" {
			lines = append(lines, line)
		}
	}
	fmt.Println(strings.Join(lines, ", "))
	if lat, ok := address.Latitude.Float64(); ok {
		lon, _ := address.Longitude.Float64()
		fmt.Printf("%.5f, %.5f\n", lat, lon)
	}
}
```

This prints `9 Malyons Road, Hextable, Swanley, BR8 7RE`, then `51.41102, 0.17884`. `Query` is optional, so set the `UPRN` filter alone. `Latitude` and `Longitude` are `Scalar`: `Float64()` returns the number and an `ok` that is false when the address has no coordinates.

## Result
`Hits` holds `AddressListItem` structs. The fields most integrations need:

| Field | Type | Notes |
|---|---|---|
| `Line1`, `Line2`, `Line3` | `string` | Address lines, empty strings when unused |
| `PostTown`, `Postcode` | `string` | Royal Mail post town and formatted postcode |
| `UPRN` | `string` | Up to 12 digits, so store it as text or an `int64` |
| `UDPRN` | `Scalar` | Royal Mail delivery point reference for the same premise |
| `Latitude`, `Longitude` | `Scalar` | WGS84 coordinates. Empty when the address has no location. Read them with `Float64()`; see [strings or numbers](https://docs.ideal-postcodes.co.uk/docs/sdks/go/responses#strings-or-numbers) |

[Standard Address](https://docs.ideal-postcodes.co.uk/docs/address) lists every field.

## Several addresses per UPRN
A key with PAF Alias returns the Royal Mail record plus each alias for the same property. UPRN `1`, Bristol City Council, returns three hits: the `paf` record and two `pafa` aliases with different department lines. Check `Dataset` on each hit if you want the Royal Mail record only.

## UPRN not found
`Hits` is empty and the request costs nothing. It does not return an error.

## Batch size
Send one request per UPRN: the `UPRN` filter takes a single value. A `Client` is safe for concurrent use, so send them from several goroutines if you need throughput.

## Cost
One lookup when the UPRN matches an address. Your key needs one of PAF, Multiple Residence, Not Yet Built, PAF Alias, PAF Welsh, AddressBase or AddressBase Premium.

See [`Addresses()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/addresses) for the other filters, such as `PostcodeOutward` and `PostTown`.
