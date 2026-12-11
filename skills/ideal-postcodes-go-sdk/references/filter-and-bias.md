# Filter and bias

A filter removes suggestions that do not match it. A bias is a preference: it can move matching addresses up the list, but it removes nothing, so other addresses still appear. Both are fields of `FindAddressParams`, alongside `Query`, which you pass to [`FindAddress()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/find-address). See [autocomplete](https://docs.ideal-postcodes.co.uk/docs/sdks/go/autocomplete) for the rest of the flow.

## Filter to an area

Set a filter, such as `PostTown`. Every suggestion is in Edinburgh.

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

	find, err := client.FindAddress(context.Background(), &idealpostcodes.FindAddressParams{
		Query:    "high street",
		PostTown: "Edinburgh",
	})
	if err != nil {
		log.Fatal(err)
	}
	for _, hit := range find.Result.Hits {
		if uk := hit.AsUkAddressSuggestion(); uk != nil {
			fmt.Println(uk.Suggestion)
		}
	}
}
```

An invalid filter term returns an empty list.

## Bias towards an area

Set a bias, such as `BiasPostTown`. Edinburgh addresses can move up the list, and addresses elsewhere can still appear.

```go title="bias.go"
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")

	find, err := client.FindAddress(context.Background(), &idealpostcodes.FindAddressParams{
		Query:        "high street",
		BiasPostTown: "Edinburgh",
	})
	if err != nil {
		log.Fatal(err)
	}
	for _, hit := range find.Result.Hits {
		if uk := hit.AsUkAddressSuggestion(); uk != nil {
			fmt.Println(uk.Suggestion)
		}
	}
}
```

To prefer addresses near a point, set `BiasLonlat` to longitude, latitude and radius in metres.

```go title="bias_location.go"
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")

	find, err := client.FindAddress(context.Background(), &idealpostcodes.FindAddressParams{
		Query:      "high street",
		BiasLonlat: "-3.19,55.95,5000",
	})
	if err != nil {
		log.Fatal(err)
	}
	for _, hit := range find.Result.Hits {
		if uk := hit.AsUkAddressSuggestion(); uk != nil {
			fmt.Println(uk.Suggestion)
		}
	}
}
```

`BiasIP: "true"` prefers addresses near the IP address that sends the request. The SDK runs on your server, so that is your server's location, not your user's. Use `BiasLonlat` with your user's location instead.

An invalid bias term has no effect.

## Filter or bias

Use a filter when every result must come from the area, such as a service that only delivers to some postcodes. Use a bias when local addresses are likely but the user may still want one elsewhere.

## Filters

| Filter | Restricts suggestions to | Example |
| --- | --- | --- |
| `Postcode` | A full postcode | `"BR8 7RE"` |
| `PostcodeOutward` | An outward code, the first half of a postcode | `"BR8"` |
| `PostcodeArea` | A postcode area, the leading letters of a postcode | `"BR"` |
| `PostcodeSector` | A postcode sector, the outward code plus the first digit of the inward code | `"BR8 7"` |
| `PostTown` | A Royal Mail post town, city or locality | `"London"` |
| `UPRN` | One UPRN. Takes an `int` and accepts a single term only | `50002012147` |
| `Country` | A country: `England`, `Scotland`, `Wales`, `Northern Ireland`, `Jersey`, `Guernsey` or `Isle of Man` | `"Scotland"` |
| `PostcodeType` | Royal Mail postcode user type: `S` small user, `L` large user | `"L"` |

`Country` never takes `United Kingdom`. Pass one of the seven values above.

A small user postcode covers a group of delivery points, 19 on average and never more than 100. A large user postcode belongs to one address, because of the volume of mail it receives or because it has a PO Box or Selectapost service.

## Biases

| Bias | Prefers | Example |
| --- | --- | --- |
| `BiasPostcode` | A full postcode | `"BR8 7RE"` |
| `BiasPostcodeOutward` | An outward code | `"BR8"` |
| `BiasPostTown` | A post town, city or locality | `"Manchester"` |
| `BiasLonlat` | A circle given as `longitude,latitude,radius`, radius in metres up to `50000` | `"-2.095,57.15,100"` |
| `BiasIP` | The approximate location of the requesting IP address. Takes `"true"` only | `"true"` |

## Multiple terms

Separate terms with commas to match any of them, such as `PostcodeArea: "SW,SE"`. Separate filters combine, so each one narrows the list further.

The API accepts at most 8 filter terms and 5 bias terms per request. `UPRN` takes one term, and `BiasLonlat` takes one circle.

## Cost

Filters and biases do not change the cost: suggestions are free, and each `ResolveAddress()` costs one lookup.

See [`FindAddress()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/find-address) for every parameter and the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/find-address) for the underlying request.
