# `keyAvailability`

Returns whether an API key can be used now, the search contexts it is licensed for and the context that best matches the caller's IP address. The response reports these as `available`, `contexts` and `context`.

The endpoint accepts API keys (beginning `ak_`) and sub-licensed keys (beginning `sl_`), and needs no Management Key.

A key that exists but cannot be used, because it has no lookups left or has breached a limit, returns `200` with `"available": false`. An unknown or malformed key returns an error.

Supply a valid Management Key and the endpoint returns the key's private details instead, as `GET /keys/{key}/details` does. A Management Key that does not own the key is rejected.

## Endpoint

`GET /keys/{key}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/key-availability) for this endpoint.

## Import

```ts
import { keyAvailability } from "@ideal-postcodes/sdk";
```

## Path parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `string` | yes | The API Key. Begins `ak_`. |

## Query parameters

_None._

## Response type

```ts
import type { KeyAvailabilityResponse } from "@ideal-postcodes/sdk";
```

The `result` property has the type `ApiKey`.

```ts
import type { ApiKey } from "@ideal-postcodes/sdk";
```

## Errors

HTTP errors throw an `ApiError` with the HTTP `status` and the API error `code` and `message`. Network failures and aborts reject with the runtime's native error. Pass `throwOnError: false` to get `{ data, error }` instead. See [error handling](../errors.md).

## Example

```ts title="key-availability.ts"
import { createIdpcClient, keyAvailability } from "@ideal-postcodes/sdk";

export const example = async () => {
  const client = createIdpcClient({});
  const { data } = await keyAvailability({
    client,
    path: { key: "ak_test" },
  });
  return data;
};
```
