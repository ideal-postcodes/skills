---
name: ideal-postcodes-js-sdk
description: Use when integrating the Ideal Postcodes fetch-based TypeScript SDK. Covers API calls, autocomplete, errors, React or Preact Query adapters and migrating from core-axios or core-node.
license: SEE LICENSE IN LICENSE
metadata:
  author: ideal-postcodes
  homepage: https://ideal-postcodes.co.uk
references:
  - setup.md
  - autocomplete.md
  - filter-and-bias.md
  - postcode-lookup.md
  - uprn-lookup.md
  - address-cleanse.md
  - react.md
  - errors.md
  - common.md
  - migrate-from-core.md
  - endpoints/
---

# Ideal Postcodes TypeScript SDK

Call the Ideal Postcodes API with typed functions over native fetch. Supports browsers, Node.js 22 or later, Bun and Cloudflare Workers.

```bash
npm install @ideal-postcodes/sdk
```

```ts
import { createIdpcClient, findAddress } from "@ideal-postcodes/sdk";

const client = createIdpcClient({ apiKey: "ak_test" });
const { data } = await findAddress({
  client,
  query: { query: "9 Malyons Road" },
});
console.log(data.result.hits);
```

Pass the client to each operation. Each instance holds its own configuration. ESM bundlers can remove unused operations; autocomplete and framework adapters use separate imports.

## Authentication and errors

Set `apiKey` on the client. Private account operations take a Management Key instead, set as `userToken`; a client used only for them needs no `apiKey`. Never put a Management Key in browser code. HTTP errors throw an `ApiError` with the HTTP `status` and the API error `code` and `message`. Pass `throwOnError: false` to get `{ data, error }` instead. See [error handling](./references/errors.md).

## References

- [Setup](./references/setup.md): client options, request timeouts and default headers
- [Autocomplete](./references/autocomplete.md)
- [Filter and bias](./references/filter-and-bias.md)
- [Postcode lookup](./references/postcode-lookup.md)
- [UPRN lookup](./references/uprn-lookup.md)
- [Address cleanse](./references/address-cleanse.md)
- [React and Preact](./references/react.md)
- [Error handling](./references/errors.md)
- [Common behaviour](./references/common.md)
- [Migrate from the core clients](./references/migrate-from-core.md): replacing core-node, core-axios, core-browser and core-interface
- [Operations](./references/endpoints/index.md)
