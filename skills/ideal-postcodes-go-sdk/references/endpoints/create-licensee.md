# `client.CreateLicensee()`

Creates a licensee on a key and returns it with its generated `sl_` key. The key must be enabled for sublicensing.

## Endpoint

`POST /keys/{key}/licensees`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/create-licensee) for this endpoint.

This operation needs a Management Key. Pass it with `idealpostcodes.WithManagementKey(...)` when you create the client, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/go/setup).

## Signature

```go
func (c *Client) CreateLicensee(ctx context.Context, key string, body CreateLicenseeBody) (*LicenseeResponse, error)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `ctx` | `context.Context` | yes | Cancels the request and sets its deadline. |
| `key` | `string` | yes | The API Key. Begins `ak_`. |
| `body` | `CreateLicenseeBody` | yes | The JSON request body. Fields under [Request Body](#request-body). |

## Query parameters

_None._

## Request body

Set these as fields of `body`, named in Studly case (`post_town` is `PostTown`). An optional field is a pointer, set with `new(value)`, or a map; nil sends nothing.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `name` | `string` | no | Licensee individual or organisation name |
| `address` | `string` | no | Licensee's first, second and third line address as well as post town concatenated by commas |
| `postcode` | `string` | no | Licensee's postcode |
| `whitelist` | `[]string` | no | A list of allowed URLs. An empty list disables the check. |
| `daily` | `CreateLicenseeDaily` | no |  |

## Response

`*idealpostcodes.LicenseeResponse`. Fields the API may leave out or send as null are pointers. `RawJSON()` returns the body as received. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/go/responses).

## Errors

An HTTP error returns `*idealpostcodes.APIError` with the HTTP status, the API error code and the body; match it with `errors.AsType`. A transport failure returns the `net/http` error, wrapped. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/go/errors).

## Example

```go title="create-licensee/main.go"
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test",
		idealpostcodes.WithManagementKey(os.Getenv("IDPC_MANAGEMENT_KEY")))
	res, err := client.CreateLicensee(context.Background(), "ak_test", idealpostcodes.CreateLicenseeBody{
		Name:      new("Acme Ltd"),
		Address:   new("9 Malyons Road, Swanley"),
		Postcode:  new("BR8 7RE"),
		Whitelist: new([]string{"https://www.acme.example"}),
	})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println("Licensee key:", res.Result.Key)
}
```
