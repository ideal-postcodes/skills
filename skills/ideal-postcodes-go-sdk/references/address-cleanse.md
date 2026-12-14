# Address cleanse

`AddressCleanse()` matches a freeform UK address to the closest address on file and scores the match. Use it to clean addresses you already hold, such as a CRM export.

```go title="cleanse.go"
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	res, err := client.AddressCleanse(context.Background(), idealpostcodes.AddressCleanseBody{
		Query: "9 Malyons Rd, Swanley, BR8 7RE",
	}, nil)
	if err != nil {
		log.Fatal(err)
	}
	if match := res.Result.AsGbrCleanseMatch(); match != nil && match.Fit >= 0.8 && match.Confidence >= 0.2 {
		fmt.Printf("%s, %s (%v)\n", match.Match.Line1, match.Match.Postcode, match.Confidence)
		return
	}
	fmt.Println("No match")
}
```

## Match or no match
Cleanse returns the nearest address whenever its search finds any candidate, so weak or nonsense input usually comes back as a `GbrCleanseMatch` with low scores and its match levels at `MISSING`, not as a no-match. `asdf qwerty` returns a real company at confidence 0. Judge a result by `Confidence` and `Fit`, not by its type.

A `GbrCleanseNoMatch` has `Match` set to nil, every score at 0 and every match level at `NO_MATCH`. It comes back only when the input is too short to search or nothing is found. `res.Result.Variant()` returns either, for a type switch.

## Separate postcode
If your records keep the postcode or post town in their own fields, set `Postcode` and `PostTown` on the body alongside `Query` rather than joining them into it. Both are optional, so set them with `new(value)`. The last argument takes the query parameters: `Tags`, `Context` and `RemoveOrganisation`.

## Addresses outside the UK
Set `Context` to the country's ISO 3166-1 alpha-3 code. Cleanse defaults to the UK. The address datasets your key is licensed for decide which countries it can cleanse.

```go title="cleanse_usa.go"
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	res, err := client.AddressCleanse(context.Background(),
		idealpostcodes.AddressCleanseBody{Query: "1600 Pennsylvania Avenue NW, Washington, DC 20500"},
		&idealpostcodes.AddressCleanseParams{Context: "usa"})
	if err != nil {
		log.Fatal(err)
	}
	if match := res.Result.AsGbrCleanseMatch(); match != nil {
		fmt.Println(match.Match.Postcode)
	}
}
```

The result has the same shape for every country, so a match elsewhere is still a `GbrCleanseMatch` and the check above works unchanged.

## Organisation in address lines
Set `RemoveOrganisation` to `true`. The organisation and department names are dropped from the address lines and the remaining lines move up. Use it when you deliver to people rather than businesses.

```go title="cleanse_lines.go"
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	res, err := client.AddressCleanse(context.Background(),
		idealpostcodes.AddressCleanseBody{Query: "10 Downing Street, London, SW1A 2AA"},
		&idealpostcodes.AddressCleanseParams{RemoveOrganisation: true})
	if err != nil {
		log.Fatal(err)
	}
	if match := res.Result.AsGbrCleanseMatch(); match != nil {
		fmt.Println(match.Match.Line1) // "10 Downing Street", not the organisation
	}
}
```

`OrganisationName`, `DepartmentName` and the `Native` record are unchanged. If removing the names would leave no address lines, they are kept.

## Confidence score
`Confidence` is the share of the matched address that your input confirms, from 0 to 1. Each wrong, missing or misspelt element lowers it, so an address without a postcode scores lower even when it is right. `Fit` is the share of your input found in the matched address, from 0 to 1, so a wrong address scores a low fit. `Count` is the number of candidates the search considered, up to 10.

| Input | Confidence | Fit |
| --- | --- | --- |
| `9 Malyons Road, Hextable, BR8 7RE` | 0.82 | 1 |
| `9 malyons rd hextable` (no postcode) | 0.49 | 0.89 |
| `Flat 2, 1 Nowhere Lane, Atlantis AT1 1AA` (does not exist) | 0.24 | 0.47 |
| `asdf qwerty` | 0 | 0 |

Confidence alone does not separate a wrong address from a right one given with little detail, so read fit alongside it. The example above accepts a match when fit is at least 0.8 and confidence at least 0.2. Treat that as a starting point: each source repeats its own mistakes, so cleanse a sample, sort it by both scores and move the thresholds to where the matches start to go wrong.

The result also scores each element separately, in `OrganisationMatch`, `PremiseMatch`, `ThoroughfareMatch`, `LocalityMatch`, `PostTownMatch` and `PostcodeMatch`: `FULL`, `PARTIAL` (abbreviated or misspelt), `INCORRECT` (only a trace of it in the input), `MISSING` (not in the input) or `NA` (the address has no such element). The [API reference](https://docs.ideal-postcodes.co.uk/docs/api/address-cleanse) explains each level.

## Cost
Every result with an address in `match` costs one lookup, whatever its confidence, so a junk row that comes back as a weak match is charged. A no-match costs nothing.

See [`AddressCleanse()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/address-cleanse) for the body and parameters.
