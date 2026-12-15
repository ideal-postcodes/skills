# Error handling

An HTTP error rejects with `ApiError`, a subclass of `Error`.

## `ApiError` properties

`ApiError` carries the HTTP status, the API error code and the parsed body.

| Property | Contents |
| --- | --- |
| `status` | HTTP status, such as `404` |
| `code` | API error code, such as `4040`. `undefined` when the body is not JSON |
| `message` | API error message, or the HTTP status text |
| `body` | Parsed JSON body, or the raw text |
| `response` | The fetch `Response` |

```ts title="errors.ts"
import { ApiError, createIdpcClient, postcodes } from "@ideal-postcodes/sdk";

const client = createIdpcClient({ apiKey: "ak_test" });
try {
  const { data } = await postcodes({ client, path: { postcode: "BR8 7RV" } });
  console.log(data.result);
} catch (e) {
  if (!(e instanceof ApiError)) throw e;
  if (e.code === 4040) console.log("Postcode not found", e.body);
  else console.error(e.status, e.code, e.message);
}
```

`ApiError` covers HTTP errors only. A network failure or an aborted request rejects with the runtime's native error, such as `TypeError` or `AbortError`. The [error codes guide](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes) lists each code and how to fix it.

## Timeout or cancellation

Check the error's `name`. A request that runs past `timeoutMs` or an `AbortSignal.timeout` rejects with `TimeoutError`. A request cancelled through an `AbortController` rejects with `AbortError`. Both are `DOMException`s, not `ApiError`s.

```ts title="timeout-error.ts"
try {
  await postcodes({ client, path: { postcode: "BR8 7RV" } });
} catch (e) {
  if (e instanceof DOMException && e.name === "TimeoutError") console.error("Request timed out");
  else throw e;
}
```

## Errors without throwing

Pass `throwOnError: false` to get `{ data, error }` instead of a rejection. For an HTTP error, `error` is the API's error body, typed per operation. `response` holds the HTTP status. For a network failure, `error` is the native error and `response` is `undefined`.

```ts title="result.ts"
const result = await postcodes({ client, path: { postcode: "BR8 7RV" }, throwOnError: false });
if (result.error) {
  if ("suggestions" in result.error) console.log(result.error.suggestions);
  else console.error(result.response?.status, result.error.code, result.error.message);
} else {
  console.log(result.data.result);
}
```

## Retries

The SDK never retries. A timed-out request may still have been processed, so retries are left to you. Decide from the `ApiError`'s `status` and `code`:

| Status | `code` | Cause | Retry |
| --- | --- | --- | --- |
| `429` | `4292` | Too many requests from your IP address | Yes, after its `Retry-After` delay (1 second) |
| `429` | `4290` | Address cleanse or phone validation ran past its time limit | Once, after a short pause |
| `429` | `4291` | A key under two days old was flagged as high risk | Never. See [4291](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes#4291) |
| `5xx` | any | Server or gateway error | Yes, a bounded number of times |

Retry a network error, such as a `TypeError`, like a `5xx`. The [error codes guide](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes#4292) explains each code.
