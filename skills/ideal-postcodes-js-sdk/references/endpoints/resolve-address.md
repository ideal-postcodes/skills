# `resolveAddress`

Returns the complete address for an autocomplete suggestion, identified by its address ID.

This is the step of the autocomplete flow that costs a lookup. Fetching suggestions does not draw on your balance.

The API returns resolved addresses, including addresses outside the UK, in a UK format (up to 3 address lines) using UK nomenclature such as postcode and county.

An ID that matches no address returns `404`.

## Endpoint

`GET /autocomplete/addresses/{address}/gbr`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/resolve-address) for this endpoint.

## Import

```ts
import { resolveAddress } from "@ideal-postcodes/sdk";
```

## Path parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `address` | `string` | yes | ID of address suggestion provided by the API to fully resolve. |

## Query parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `api_key` | `string` | no | Your unique identifier that allows access to our APIs. Begins `ak_`. Available from your dashboard. |
| `tags` | `string` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. They appear in key logs, and key usage can be filtered by them. |
| `remove_organisation` | `"true"` | no | Removes organisation and department names from the address lines (`line_1`, `line_2`, ...). Remaining lines move up. Useful when delivering to people rather than businesses. Set to `true` to enable. `organisation_name`, `department_name` and the `native` record are unchanged. If removing the organisation and department would leave no address lines (e.g. `Asda PLC, London, SW1A 1AA`), they are kept and the lines are returned unchanged. Building and farm names (e.g. `hofname`, `adressetilleggsnavn`, `bdg_name`) are not removed. |

## Response type

```ts
import type { ResolveAddressResponse } from "@ideal-postcodes/sdk";
```

The `result` property has the type `Address`.

```ts
import type { Address } from "@ideal-postcodes/sdk";
```

## Errors

HTTP errors throw an `ApiError` with the HTTP `status` and the API error `code` and `message`. Network failures and aborts reject with the runtime's native error. Pass `throwOnError: false` to get `{ data, error }` instead. See [error handling](../errors.md).

## Example

```ts title="resolve-address.ts"
import { createIdpcClient, resolveAddress } from "@ideal-postcodes/sdk";

export const example = async () => {
  const client = createIdpcClient({ apiKey: "ak_test" });
  const { data } = await resolveAddress({
    client,
    path: { address: "paf_2670849" },
  });
  return data;
};
```
