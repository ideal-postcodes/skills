# `client.RetrieveConfig()`

Returns a configuration by name. This request needs no Management Key, so a browser integration can read its own configuration at runtime.

## Endpoint

`GET /keys/{key}/configs/{config}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/retrieve-config) for this endpoint.

## Signature

```go
func (c *Client) RetrieveConfig(ctx context.Context, key string, config string) (*ConfigResponse, error)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `ctx` | `context.Context` | yes | Cancels the request and sets its deadline. |
| `key` | `string` | yes | The API Key. Begins `ak_`. |
| `config` | `string` | yes | User-provided configuration object name. |

## Query parameters

_None._

## Response

`*idealpostcodes.ConfigResponse`. Fields the API may leave out or send as null are pointers. `RawJSON()` returns the body as received. See [responses](../responses.md).

## Errors

An HTTP error returns `*idealpostcodes.APIError` with the HTTP status, the API error code and the body; match it with `errors.AsType`. A transport failure returns the `net/http` error, wrapped. See [error handling](../errors.md).

## Example

```go title="retrieve-config/main.go"
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	res, err := client.RetrieveConfig(context.Background(), "ak_test", "woocommerce")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(res.Result.Payload)
}
```
