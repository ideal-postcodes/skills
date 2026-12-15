---
name: ideal-postcodes-go-sdk
description: Use when integrating the Ideal Postcodes Go SDK (go.ideal-postcodes.co.uk/sdk). Covers postcode and UPRN lookup, autocomplete, address cleanse, email and phone validation, API keys, licensees, union and pointer fields, and error handling, plus a reference for every API operation.
license: SEE LICENSE IN LICENSE
metadata:
  author: ideal-postcodes
  homepage: https://ideal-postcodes.co.uk
references:
  - setup.md
  - postcode-lookup.md
  - uprn-lookup.md
  - autocomplete.md
  - filter-and-bias.md
  - address-cleanse.md
  - email-validation.md
  - phone-validation.md
  - keys.md
  - licensees.md
  - responses.md
  - errors.md
  - endpoints/
---

# Ideal Postcodes Go SDK

Call the Ideal Postcodes API from Go 1.26 or later with one typed method per API operation, on the standard library alone.

```bash
go get go.ideal-postcodes.co.uk/sdk
```

```go
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	lookup, err := client.Postcodes(context.Background(), "BR8 7RE", nil)
	if err != nil {
		log.Fatal(err)
	}
	for _, address := range lookup.Result {
		fmt.Printf("%s, %s, %s\n", address.Line1, address.PostTown, address.Postcode)
	}
}
```

The package name is `idealpostcodes` and the import path ends in `sdk`, so always import it as `idealpostcodes "go.ideal-postcodes.co.uk/sdk"`. Create one client and reuse it; it is safe for concurrent use.

## Methods

Each API operation is one method, named from its operation ID: `Postcodes()`, `Addresses()`, `AddressCleanse()`, `FindAddress()`, `ResolveAddress()`, `FindPlace()`, `ResolvePlace()`, `EmailValidation()`, `PhoneNumberValidation()`, `KeyAvailability()`, `KeyDetails()`, `KeyUsage()`, `KeyLogs()`, `ListLicensees()` and so on. `references/endpoints/` has one page per method with its exact signature.

Arguments come in a fixed order: `context.Context`, then path parameters and required query parameters as strings, then a `<Op>Body` struct where the operation takes a JSON body, then a `*<Op>Params` struct for optional query parameters, or nil. For example `client.FindAddress(ctx, &idealpostcodes.FindAddressParams{Query: "9 Malyons Road"})` and `client.KeyUsage(ctx, "ak_test", nil)`.

## Rules agents get wrong

- **Params fields are plain values.** A zero value is not sent, so `Limit: 0` means "use the default".
- **Body fields are pointers.** Set optional ones with Go's built-in `new`: `Name: new("Example Ltd")`. Free-form objects are `map[string]any`.
- **Response pointers mean absent or null.** A field the API may leave out or send as null is `*T`. Check for nil before dereferencing.
- **Unions need an accessor.** A field with several shapes, such as an autocomplete hit or an address's `Native` record, is a struct with `As<Variant>()` methods that return a pointer or nil, plus `Variant()` and `Raw()`. Write `if s := hit.AsUkAddressSuggestion(); s != nil { ... }`, never a type assertion on the struct.
- **`Scalar` fields** (`UDPRN`, `Longitude`, `Latitude` on some types) are a string from one dataset and a number from another. Read them with `String()`, or with `Float64()` or `Int64()`, which return the value and an `ok` that is false for null or a non-number.
- **Decoding never fails on shape.** Unknown fields, unknown enum values and unknown datasets decode without error; `RawJSON()` on a response returns the body as received. Enum-like fields are plain strings, so always handle an unrecognised value.
- **Names** are Studly case with Go initialisms: `ID`, `UPRN`, `CountryISO`, `AllowedURLs`, `APIKeyDetails`, `PostTown`. Country codes stay Studly: `UkAddressSuggestion`, `GbrCleanseMatch`. A JSON name that starts without a Latin letter gets an `X` prefix.
- **Timestamps** such as `KeyUsageParams.Start` are `time.Time`; the SDK sends epoch milliseconds.
- **Licensee paging.** `ListLicensees()` returns up to 100 per call; set `StartingAfter` to the `ID` of the last licensee to fetch the next page while `HasMore` is true.

## Authentication and errors

Pass the API key to `NewClient()`. Key management (except `KeyAvailability()`), licensee and config methods also need a Management Key (`uk_...`), passed with `idealpostcodes.WithManagementKey(...)`. Load it from a secret store and never ship it to a browser. Other options: `WithHTTPClient`, `WithBaseURL`, `WithUserAgent`.

An HTTP error returns `*idealpostcodes.APIError` with `StatusCode`, the API error `Code` (such as 4040 for a postcode not found), `Message` and `Body`; match it with `errors.AsType`. A Management Key method on a client without one returns `ErrMissingManagementKey` before any request; match it with `errors.Is`. A non-JSON success body returns `*ResponseError`. Network failures return the wrapped `net/http` error. Timeouts come from the context or the HTTP client, and `errors.Is(err, context.DeadlineExceeded)` holds for both. The SDK never retries: a timed-out lookup may already be charged. See [error handling](./references/errors.md).

## References

- [Setup](./references/setup.md): client options, Management Key, timeouts and credentials
- [Postcode lookup](./references/postcode-lookup.md)
- [UPRN lookup](./references/uprn-lookup.md)
- [Autocomplete](./references/autocomplete.md)
- [Filter and bias](./references/filter-and-bias.md)
- [Address cleanse](./references/address-cleanse.md)
- [Email validation](./references/email-validation.md)
- [Phone validation](./references/phone-validation.md)
- [API keys](./references/keys.md)
- [Licensees](./references/licensees.md)
- [Responses](./references/responses.md): pointers, unions, `Scalar`, raw JSON and native records
- [Error handling](./references/errors.md)
- [Operations](./references/endpoints/index.md)
