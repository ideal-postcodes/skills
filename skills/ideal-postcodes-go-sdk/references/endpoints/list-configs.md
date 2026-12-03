# `client.ListConfigs()`

Returns every configuration stored against a key, oldest first.

## Endpoint

`GET /keys/{key}/configs`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/list-configs) for this endpoint.

This operation needs a Management Key. Pass it with `idealpostcodes.WithManagementKey(...)` when you create the client, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/go/setup).

## Signature

```go
func (c *Client) ListConfigs(ctx context.Context, key string) (*ConfigsResponse, error)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `ctx` | `context.Context` | yes | Cancels the request and sets its deadline. |
| `key` | `string` | yes | The API Key. Begins `ak_`. |

## Query Parameters

_None._

## Response

`*idealpostcodes.ConfigsResponse`. Fields the API may leave out or send as null are pointers. `RawJSON()` returns the body as received. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/go/responses).

## Errors

An HTTP error returns `*idealpostcodes.APIError` with the HTTP status, the API error code and the body; match it with `errors.AsType`. A transport failure returns the `net/http` error, wrapped. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/go/errors).

## Example

```go title="list-configs/main.go"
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
	res, err := client.ListConfigs(context.Background(), "ak_test")
	if err != nil {
		log.Fatal(err)
	}
	for _, config := range res.Result.Configs {
		fmt.Printf("%s updated %s\n", config.Name, config.UpdatedAt)
	}
}
```
