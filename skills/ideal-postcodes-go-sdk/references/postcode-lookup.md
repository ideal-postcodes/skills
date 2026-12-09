# Postcode lookup

`Postcodes()` returns the addresses at a postcode. An unknown postcode returns an `*APIError` with code `4040`, whose body holds the API's closest matching postcodes.

```go title="lookup.go"
package main

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	res, err := client.Postcodes(context.Background(), "BR8 7RE", nil)

	if apiErr, ok := errors.AsType[*idealpostcodes.APIError](err); ok && apiErr.Code == 4040 {
		var body struct {
			Suggestions []string `json:"suggestions"`
		}
		_ = json.Unmarshal(apiErr.Body, &body)
		fmt.Println("Did you mean:", body.Suggestions)
		return
	}
	if err != nil {
		log.Fatal(err)
	}
	for _, address := range res.Result {
		fmt.Printf("%s, %s, %s\n", address.Line1, address.PostTown, address.Postcode)
	}
}
```

## Return value
A `*PostcodeResponse`.

| Field | Contents |
| --- | --- |
| `Result` | The addresses on this page, as `AddressListItem` structs |
| `Total` | Addresses at the postcode across all pages |
| `Page` and `Limit` | This page's number, from 0, and its size |

Each address is an `AddressListItem`. The fields most forms need:

| Field | Type | Notes |
|---|---|---|
| `Line1`, `Line2`, `Line3` | `string` | Address lines, empty strings when unused |
| `PostTown` | `string` | Royal Mail post town, a routing instruction rather than the nearest town |
| `Postcode` | `string` | Formatted postcode, e.g. `BR8 7RE` |
| `UPRN` | `string` | Unique Property Reference Number. A string, since 12 digits need 64 bits. Empty when unavailable |
| `UDPRN` | `Scalar` | Royal Mail Unique Delivery Point Reference Number. `0` when a UK dataset has none, `""` outside the UK. Read it with `String()` or `Int64()`; see [strings or numbers](https://docs.ideal-postcodes.co.uk/docs/sdks/go/responses#strings-or-numbers) |

The [API reference](https://docs.ideal-postcodes.co.uk/docs/api/postcodes) lists every field.

An unfound postcode costs no lookup. The closest matching postcodes come back in the error body, or none when the input is too far from a valid postcode. Other errors, such as an invalid key or an empty balance, also return `*APIError`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/go/errors).

## Multiple Residence pagination
The API returns 100 addresses per page, from page `0`. Only a few large Multiple Residence postcodes need more than one page.

The Go SDK has no separate lookup method. `Postcodes()` takes `Page` and returns that page's addresses. It returns an `*APIError` with code `4040` for an unknown postcode, so handle that as above before you loop.

```go title="pages.go"
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	var addresses []idealpostcodes.AddressListItem
	for page := 0; ; page++ {
		res, err := client.Postcodes(context.Background(), "CV4 7AL", &idealpostcodes.PostcodesParams{Page: page})
		if err != nil {
			log.Fatal(err)
		}
		addresses = append(addresses, res.Result...)
		if len(res.Result) == 0 || len(addresses) >= res.Total {
			break
		}
	}
	fmt.Println(len(addresses), "addresses")
}
```

Stop once you hold `Total` addresses. A page past the end returns no addresses and the same `Total`, without an error. The API pages through the first 10,000 addresses only: page `100` and above return an `*APIError` with code `40012`.

Each page that returns addresses costs one lookup. A page past the end costs nothing. CV4 7AL holds about 5,900 addresses, so the loop makes 59 requests and spends 59 lookups. `ak_test` allows 5 lookups a day, so run it with your own key.

## Field selection
Set `Filter` to the fields you need, as a comma-separated list of API field names. Fields left out of the response stay at their zero value, such as `""`.

```go title="filter.go"
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	res, err := client.Postcodes(context.Background(), "BR8 7RE", &idealpostcodes.PostcodesParams{
		Filter: "line_1,line_2,post_town,postcode",
	})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(res.Result[0].Line1)
}
```

Every parameter is on the [`Postcodes()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/postcodes) reference page.
