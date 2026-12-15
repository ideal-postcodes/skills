# `resolvePlace`

Returns the full place for a place ID taken from a `/places` suggestion.

On top of the fields carried by the suggestion, the response adds coordinates, language and the underlying dataset record.

Each request decrements your lookup balance. An unknown ID returns `404`.

## Endpoint

`GET /places/{place}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/resolve-place) for this endpoint.

## Import

```ts
import { resolvePlace } from "@ideal-postcodes/sdk";
```

## Path parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `place` | `string` | yes | ID of place suggestion |

## Query parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `api_key` | `string` | no | Your unique identifier that allows access to our APIs. Begins `ak_`. Available from your dashboard. |
| `tags` | `string` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. They appear in key logs, and key usage can be filtered by them. |

## Response type

```ts
import type { ResolvePlaceResponse2 } from "@ideal-postcodes/sdk";
```

The `result` property has the type `Place`.

```ts
import type { Place } from "@ideal-postcodes/sdk";
```

## Errors

HTTP errors throw an `ApiError` with the HTTP `status` and the API error `code` and `message`. Network failures and aborts reject with the runtime's native error. Pass `throwOnError: false` to get `{ data, error }` instead. See [error handling](../errors.md).

## Example

```ts title="resolve-place.ts"
import { createIdpcClient, resolvePlace } from "@ideal-postcodes/sdk";

export const example = async () => {
  const client = createIdpcClient({ apiKey: "ak_test" });
  const { data } = await resolvePlace({
    client,
    path: { place: "geonames_2643743" },
  });
  return data;
};
```
