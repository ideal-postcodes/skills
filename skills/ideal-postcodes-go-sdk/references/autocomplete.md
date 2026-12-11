# Autocomplete

`FindAddress()` turns a partial address into suggestions as the user types. `ResolveAddress()` turns the chosen suggestion into a full address.

```go title="autocomplete.go"
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	ctx := context.Background()
	client := idealpostcodes.NewClient("ak_test")

	find, err := client.FindAddress(ctx, &idealpostcodes.FindAddressParams{Query: "9 Malyons Road", Limit: 5})
	if err != nil {
		log.Fatal(err)
	}
	if len(find.Result.Hits) == 0 {
		log.Fatal("no matches")
	}
	hit := find.Result.Hits[0].AsUkAddressSuggestion()
	if hit == nil {
		log.Fatal("not a UK address")
	}

	res, err := client.ResolveAddress(ctx, hit.ID, nil)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%s, %s, %s\n", res.Result.Line1, res.Result.PostTown, res.Result.Postcode)
}
```

## Find suggestions
Call `FindAddress()` with the partial address as `Query`. The response holds `Result.Hits`, one per suggestion. An empty list means nothing matched.

A hit is one of two types. `AsUkAddressSuggestion()` returns a UK suggestion. `AsAddressSuggestion()` returns a suggestion outside the UK. The accessor for the other type returns nil. In the API's JSON a UK hit reads:

```json
{
  "id": "paf_2670849",
  "suggestion": "9 Malyons Road, Hextable, Swanley, BR8",
  "udprn": 2670849,
  "urls": { "udprn": "/v1/udprn/2670849" }
}
```

`ID` (`string`) is what `ResolveAddress()` takes. `Suggestion` (`string`) is the text to show. `UDPRN` (`int`) is Royal Mail's Unique Delivery Point Reference Number, on UK hits only. A suggestion outside the UK has `ID`, `Suggestion` and an empty `URLs`.

`FindAddressParams` takes every other [`FindAddress()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/find-address) parameter: `Limit`, `Context` to search another country, and the filters and biases in [filter and bias](https://docs.ideal-postcodes.co.uk/docs/sdks/go/filter-and-bias). See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/find-address) for each one.

The SDK runs on your server. Have the browser send each keystroke to an endpoint of yours that calls `FindAddress()`, so your key never leaves the server. [Server-side typeahead](#server-side-typeahead) shows the routes.

## Switch country
`KeyAvailability()` lists the countries a key can search. It needs no credentials and costs nothing.

```go title="countries.go"
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	ctx := context.Background()
	client := idealpostcodes.NewClient("ak_test")

	key, err := client.KeyAvailability(ctx, "ak_test")
	if err != nil {
		log.Fatal(err)
	}
	for _, country := range key.Result.Contexts {
		fmt.Println(country.Emoji, country.Description, country.ISO3)
	}

	// Context follows your server's IP address, so search the user's choice, defaulting to the UK.
	iso3 := "GBR"
	find, err := client.FindAddress(ctx, &idealpostcodes.FindAddressParams{Query: "9 Malyons Road", Context: iso3})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(len(find.Result.Hits), "suggestions")
}
```

Each entry in `Contexts` has `ISO3` (the `Context` code), `ISO2`, `Description`, `Emoji` and `Rgeo`. `Rgeo` says whether the API offers reverse geolocation, finding addresses near a point, in that country. Autocomplete does not use it, so a country picker can ignore it. `Context` is the licensed country that best matches the IP address the request came from, or empty when none does. When the SDK runs on your server, that is your server's address, so take the user's choice over it.

## Resolve a suggestion
Pass the hit's `ID` to `ResolveAddress()`. The result is an `Address` with `Line1`, `Line2`, `Line3`, `PostTown`, `Postcode` and the other standard fields. Its identifiers are `UPRN`, a `string` of up to 12 digits, and `UDPRN`, a `Scalar` holding a number, or `""` outside the UK. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/go/responses) for how to read it.

`Native` holds the raw record from the address's source dataset, when the API returns one. It is nil otherwise, so check it before reading dataset-specific fields.

```go title="native.go"
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	res, err := client.ResolveAddress(context.Background(), "paf_2670849", nil)
	if err != nil {
		log.Fatal(err)
	}
	if native := res.Result.Native; native != nil {
		if paf := native.AsPafAddress(); paf != nil {
			fmt.Println(paf.DeliveryPointSuffix)
		}
	}
}
```

## Server-side typeahead

Have the browser call two routes on your server: one that suggests addresses on each pause in typing, and one that resolves the chosen suggestion. Debounce in the browser. Share one client across handlers: it is safe for concurrent use.

This `net/http` server returns `502` for an API error and `404` for an unknown address. Passing `r.Context()` stops a call when the browser drops the request. `/suggest` is free. `/addresses/{id}` costs one lookup per call, so call it only when the user picks a suggestion.

```go title="main.go"
package main

import (
	"encoding/json"
	"errors"
	"log"
	"net/http"
	"os"
	"strings"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

var client = idealpostcodes.NewClient(os.Getenv("IDEAL_POSTCODES_API_KEY"))

func main() {
	http.HandleFunc("GET /suggest", suggest)
	http.HandleFunc("GET /addresses/{id}", resolve)
	log.Fatal(http.ListenAndServe(":8080", nil))
}

func suggest(w http.ResponseWriter, r *http.Request) {
	query := strings.TrimSpace(r.URL.Query().Get("q"))
	if query == "" {
		writeJSON(w, http.StatusOK, []any{})
		return
	}
	country := r.URL.Query().Get("country")
	if country == "" {
		country = "GBR"
	}
	res, err := client.FindAddress(r.Context(), &idealpostcodes.FindAddressParams{Query: query, Context: country})
	if err != nil {
		writeError(w, err)
		return
	}
	writeJSON(w, http.StatusOK, res.Result.Hits)
}

func resolve(w http.ResponseWriter, r *http.Request) {
	res, err := client.ResolveAddress(r.Context(), r.PathValue("id"), nil)
	if err != nil {
		writeError(w, err)
		return
	}
	writeJSON(w, http.StatusOK, res.Result)
}

func writeError(w http.ResponseWriter, err error) {
	var apiErr *idealpostcodes.APIError
	if errors.As(err, &apiErr) && apiErr.StatusCode == http.StatusNotFound {
		writeJSON(w, http.StatusNotFound, map[string]string{"error": apiErr.Message})
		return
	}
	writeJSON(w, http.StatusBadGateway, map[string]string{"error": "Upstream lookup failed"})
}

func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	_ = json.NewEncoder(w).Encode(v)
}
```

## Cost
Suggestions are free. Each `ResolveAddress()` costs one lookup. The API rate limits, then suspends, integrations that request suggestions without resolving any. The default limit is 3,000 suggestion requests per 5 minutes for each key and IP address.

## Errors
An HTTP error returns `*APIError`. A failed connection returns the `net/http` error, wrapped. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/go/errors) and [`ResolveAddress()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/resolve-address) for the parameters.
