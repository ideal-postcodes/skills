# `client.AddressCleanse()`

Returns the closest matching address for a freeform address input, with Match Level indicators describing how closely each element of the suggested address matches the input. The more impaired the input address, the harder it is to cleanse.

A cleanse that returns a match costs a lookup. A no-match response is free.

## Countries

Cleanse defaults to the UK. Pass `context` with an ISO 3166-1 alpha-3 country code to cleanse an address elsewhere, e.g. `context=USA` or `context=FRA`. The address datasets your key is licensed for decide which countries it can cleanse.

The response shape is the same for every country: a standardised address in `match`, the raw source record in `match.native` and the same confidence, fit and Match Level indicators. The Match Levels and confidence score are at their most discriminating for the UK, where cleanse runs against purpose-built indexes; elsewhere they are computed from the country's address dataset.

## Confidence Score

Each incorrect, missing or misspelt element subtracts from the overall confidence score.

### Deciding on an Acceptable Confidence Score Threshold

Inputs differ widely between address cleanse projects. Within a project, though, they tend to repeat the same errors. Some datasets are keyed in by hand and prone to typos. Others have a persistently missing datapoint such as organisation name or postcode. There is no absolute Confidence Score threshold. Set the acceptable score project by project, based on the systematic errors in the data and your business goals.

To set a threshold, load a subset of the dataset into a spreadsheet application like Excel and sort on the score. Scrolling from top to bottom shows matches from best to worst. As you reach the lower quality searches you can judge roughly:

- Which confidence scores indicate ambiguous matches (i.e. up to building level only)
- Which confidence scores indicate a poor or no match (i.e. the nearest matching address is too far from the input address)

Depending on your business goals, you can also use the Match Levels to determine an acceptable match. You may need to match only up to the thoroughfare or building name, or accurate organisation names may matter.

## Endpoint

`POST /cleanse/addresses`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/address-cleanse) for this endpoint.

## Signature

```go
func (c *Client) AddressCleanse(ctx context.Context, body AddressCleanseBody, params *AddressCleanseParams) (*CleanseResponse, error)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `ctx` | `context.Context` | yes | Cancels the request and sets its deadline. |
| `body` | `AddressCleanseBody` | yes | The JSON request body. Fields under [Request Body](#request-body). |
| `params` | `*AddressCleanseParams` | no | Optional query parameters, or nil. Fields under [Query Parameters](#query-parameters). |

## Query parameters

A required parameter is a method argument. Set the rest as fields of `params`, named in Studly case (`post_town` is `PostTown`); a field left at its zero value is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `tags` | `string` | no | A comma separated list of tags to query over. |
| `remove_organisation` | `bool` | no | Removes organisation and department names from the address lines (`line_1`, `line_2`, ...). Remaining lines move up. Useful when delivering to people rather than businesses. |
| `context` | `string` | no | Identify the country of the address to cleanse. Defaults to UK (GBR) |

## Request body

Set these as fields of `body`, named in Studly case (`post_town` is `PostTown`). An optional field is a pointer, set with `new(value)`, or a map; nil sends nothing.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `string` | yes | Freeform address input to cleanse |
| `postcode` | `string` | no | Optionally specify the postal code for the address. |
| `post_town` | `string` | no | Optionally specify the city or town of the address. |
| `county` | `string` | no | Optionally specify the county of the address. |

## Response

`*idealpostcodes.CleanseResponse`. Fields the API may leave out or send as null are pointers. `RawJSON()` returns the body as received. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/go/responses).

## Result fields

`result` holds these fields, named as the API sends them.

| Name | Description |
| ---- | ----------- |
| `query` | Originally submitted query. |
| `match` | Nearest matching address. |
| `count` | The number of addresses we matched to the input. We return the closest match by default. |
| `fit` | A score represented as a number between 1 and 0. Fit compares the address elements present in your query against the matching address elements. It does not incorporate elements you have not presented in the score. Fit and `confidence` are usually equal. Base decisions on `confidence`. |
| `confidence` | A confidence score represented as a number between 1 and 0. 1 indicates a full match. 0 indicates no complete matching elements. |
| `organisation_match` | Match indicator for the organisation. One of `FULL`, `PARTIAL`, `INCORRECT`, `MISSING`, `NA`, `NO_MATCH`. |
| `premise_match` | Match indicator for the premise. One of `FULL`, `PARTIAL`, `INCORRECT`, `MISSING`, `NA`, `NO_MATCH`. |
| `postcode_match` | Match indicator for the postcode. One of `FULL`, `PARTIAL`, `INCORRECT`, `MISSING`, `NA`, `NO_MATCH`. |
| `thoroughfare_match` | Match indicator for the street. One of `FULL`, `PARTIAL`, `INCORRECT`, `MISSING`, `NA`, `NO_MATCH`. |
| `locality_match` | Match indicator for the locality. One of `FULL`, `PARTIAL`, `INCORRECT`, `MISSING`, `NA`, `NO_MATCH`. |
| `post_town_match` | Match indicator for the post_town. One of `FULL`, `PARTIAL`, `INCORRECT`, `MISSING`, `NA`, `NO_MATCH`. |

## Errors

An HTTP error returns `*idealpostcodes.APIError` with the HTTP status, the API error code and the body; match it with `errors.AsType`. A transport failure returns the `net/http` error, wrapped. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/go/errors).

## Example

```go title="address-cleanse/main.go"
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
		Query:    "9 Malyons Rd, Swanley, BR8",
		Postcode: new("BR8 7RE"),
	}, nil)
	if err != nil {
		log.Fatal(err)
	}
	// Weak input still returns a GbrCleanseMatch, so check the scores too
	if match := res.Result.AsGbrCleanseMatch(); match != nil && match.Fit >= 0.8 && match.Confidence >= 0.2 {
		fmt.Printf("%s, %s\n", match.Match.Line1, match.Match.Postcode)
		fmt.Println("Confidence:", match.Confidence)
		return
	}
	fmt.Println("No match")
}
```
