# `client.PhoneNumberValidation()`

Validates a phone number and returns its country, its national and international formats and the network it was originally assigned to.

Requires an API key licensed for phone validation.

Every query other than the test numbers below decrements your lookup balance, including a number that fails to parse and a number reported as invalid.

Use a test number to test your integration. Each always returns the same response, costs no lookup and works on a key without phone validation.

| Test number | Response |
| --- | --- |
| `+447700900000` | A valid UK mobile number |
| `+12025550100` | A valid US mobile number |

Any format of a test number is accepted, such as `447700900000`, `00447700900000` or `+1 (202) 555-0100`. In a URL, encode the `+` as `%2B`.

## Endpoint

`GET /phone_numbers`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/phone-number-validation) for this endpoint.

## Signature

```go
func (c *Client) PhoneNumberValidation(ctx context.Context, query string, params *PhoneNumberValidationParams) (*PhoneNumberResponse, error)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `ctx` | `context.Context` | yes | Cancels the request and sets its deadline. |
| `query` | `string` | yes | Specifies the phone number to validate. Phone number must include a country code in an acceptable format. For instance, UK phone numbers should be prefixed with `+44`, `44` or `0044`. |
| `params` | `*PhoneNumberValidationParams` | no | Optional query parameters, or nil. Fields under [Query Parameters](#query-parameters). |

## Query parameters

A required parameter is a method argument. Set the rest as fields of `params`, named in Studly case (`post_town` is `PostTown`); a field left at its zero value is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `string` | yes | Specifies the phone number to validate. Phone number must include a country code in an acceptable format. For instance, UK phone numbers should be prefixed with `+44`, `44` or `0044`. |
| `current_carrier` | `bool` | no | When set to `true`, the API retrieves and populates the current network of the phone number. |
| `tags` | `string` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |

## Response

`*idealpostcodes.PhoneNumberResponse`. Fields the API may leave out or send as null are pointers. `RawJSON()` returns the body as received. See [responses](../responses.md).

## Result fields

`result` holds these fields, named as the API sends them.

| Name | Description |
| ---- | ----------- |
| `valid` | `true`: the number is a valid phone number, described by the other fields. One of `true`, `false`. |
| `national_format` | Phone number formatted to local standard. |
| `international_format` | Phone number formatted to international standard. |
| `iso_country` | Country code in 3-letter ISO format. |
| `iso_country_2` | Country code in 2-letter ISO format. |
| `country` | Full country name. |
| `current_carrier` | Representation of current phone carrier information like network code, name, country, network type. |
| `original_carrier` | Representation of original phone carrier information like network code, name, country, network type. |

## Errors

An HTTP error returns `*idealpostcodes.APIError` with the HTTP status, the API error code and the body; match it with `errors.AsType`. A transport failure returns the `net/http` error, wrapped. See [error handling](../errors.md).

## Example

```go title="phone-number-validation/main.go"
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	res, err := client.PhoneNumberValidation(context.Background(), "+44 20 7112 8019", nil)
	if err != nil {
		log.Fatal(err)
	}
	if phone := res.Result.AsPhoneNumber(); phone != nil {
		fmt.Printf("%s (%s)\n", phone.InternationalFormat, phone.Country)
		return
	}
	fmt.Println("Invalid phone number")
}
```
