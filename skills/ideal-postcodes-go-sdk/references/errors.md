# Error handling

An HTTP error returns `*idealpostcodes.APIError`. A failed connection returns the `net/http` error, wrapped with the method and path. Match them with `errors.AsType` and `errors.Is`.

## APIError
`*APIError` carries the HTTP status, the API error code and the body.

| Field | Contents |
| --- | --- |
| `StatusCode` | HTTP status, such as `404` |
| `Code` | API error code, such as `4040`. `0` when the body carries none |
| `Message` | API error message, or the HTTP status text |
| `Body` | The response body as received, as `[]byte` |

```go title="errors.go"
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
	res, err := client.Postcodes(context.Background(), "BR8 7RV", nil)

	apiErr, isAPIErr := errors.AsType[*idealpostcodes.APIError](err)
	switch {
	case isAPIErr && apiErr.Code == 4040:
		var body struct {
			Suggestions []string `json:"suggestions"`
		}
		_ = json.Unmarshal(apiErr.Body, &body)
		fmt.Println("Postcode not found. Try:", body.Suggestions)
	case isAPIErr:
		fmt.Println(apiErr.StatusCode, apiErr.Code, apiErr.Message)
	case err != nil:
		log.Fatal(err)
	default:
		fmt.Println(len(res.Result), "addresses")
	}
}
```

The message and body can echo the address or postcode you sent, so treat them as personal data when you log them. The [error codes guide](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes) lists each code and how to fix it.

## Other errors
| Error | When |
| --- | --- |
| `ErrMissingManagementKey` | A key, licensee or configuration operation on a client with no Management Key. Returned before any request is sent. Match it with `errors.Is` |
| `*ResponseError` | A success response whose body is not JSON. It holds `StatusCode`, `Body` and the decoding error, which `errors.Unwrap` returns |
| Anything else | The HTTP client could not complete the request: DNS, connection, TLS or timeout failure. The `net/http` error is wrapped, so `errors.AsType[*url.Error]` finds it |

## Timeouts and cancellation
A context deadline, a cancelled context and the HTTP client's `Timeout` all return an error that `errors.Is` matches to `context.DeadlineExceeded` or `context.Canceled`.

```go title="timeout.go"
package main

import (
	"context"
	"errors"
	"fmt"
	"time"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()

	_, err := client.Postcodes(ctx, "BR8 7RE", nil)
	if errors.Is(err, context.DeadlineExceeded) {
		fmt.Println("timed out")
	}
}
```

## Retries
The SDK never retries. A timed-out request may still have been processed and charged, so retries are left to you. Decide from the `*APIError`'s `StatusCode` and `Code`:

| Status | `Code` | Cause | Retry |
| --- | --- | --- | --- |
| `429` | `4292` | Too many requests from your IP address | Yes, after its `Retry-After` delay (1 second) |
| `429` | `4290` | Address cleanse or phone validation ran past its time limit | Once, after a short pause |
| `429` | `4291` | A key under two days old was flagged as high risk | Never. See [4291](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes#4291) |
| `5xx` | any | Server or gateway error | Yes, a bounded number of times |

Retry a network error like a `5xx`. The [error codes guide](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes#4292) explains each code.
