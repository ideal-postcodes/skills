# Setup

Install `@ideal-postcodes/sdk`, then create a client with your API key. The SDK runs in browsers, Node.js 22 or later, Bun and Cloudflare Workers, and uses the runtime's native `fetch`.

## Create a client

Install the package, then pass your API key to `createIdpcClient`.

```bash
npm install @ideal-postcodes/sdk
```

With Yarn, run `yarn add @ideal-postcodes/sdk`. Under Yarn's default Plug'n'Play install, `tsc` cannot find the SDK's types and fails with TS2307. Run `yarn config set nodeLinker node-modules`, then `yarn install`.

The examples are ES modules and some use top-level `await`. Set `"type": "module"` in your `package.json`, or name the files `.mts`.

```ts title="client.ts"
import { createIdpcClient } from "@ideal-postcodes/sdk";

const client = createIdpcClient({ apiKey: "ak_test" });
```

## Client options

| Option | Type | Purpose |
| --- | --- | --- |
| `apiKey` | `string` | API key, sent as `api_key`. Needed for every operation except key operations |
| `userToken` | `string` | Management Key for account operations. Keep it on your server |
| `baseUrl` | `string` | Defaults to `https://api.ideal-postcodes.co.uk/v1` |
| `fetch` | `typeof fetch` | Custom fetch implementation for tests or request handling |
| `headers` | `HeadersInit` | Headers sent with every request, such as `User-Agent`. Per-call `headers` take precedence |
| `timeoutMs` | `number` | Milliseconds before each request rejects with `TimeoutError`. No timeout by default |

## Request timeout

Set `timeoutMs` on the client. A request that runs longer rejects with a `DOMException` named `TimeoutError`, as described in [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/errors#timeout-or-cancellation). A per-call `signal` can still cancel the request sooner.

```ts title="timeout.ts"
const client = createIdpcClient({ apiKey: "ak_test", timeoutMs: 30_000 });
```

To time out a single call, pass `signal: AbortSignal.timeout(5_000)` to the operation instead.

## Default headers

Pass `headers` to the client to send them with every request, for example a `User-Agent` that identifies your app. Headers passed to an operation take precedence. Browsers may drop a custom `User-Agent`, so set it on server-side clients.

```ts title="headers.ts"
const client = createIdpcClient({
  apiKey: "ak_test",
  headers: { "User-Agent": "my-app/1.0" },
});
```

## Management Key

Set `userToken` to a Management Key only to call the account operations that need it: key details, usage and logs, licensees and configs. Each [operation page](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints) says whether it needs one. A Management Key begins `uk_`. Copy it from **User Token** on the Organisation page of [your Ideal Postcodes account](https://account.ideal-postcodes.co.uk/); account admins and developers can see it. A Management Key controls your account, so keep it on your server and never use it in a client that runs in the browser. The SDK sends it in the `Authorization` header, and only to operations that accept it.

A client used only for key operations needs no `apiKey`:

```ts title="management.ts"
const client = createIdpcClient({ userToken: process.env.IDPC_MANAGEMENT_KEY });
```

## Web apps

Create one client per server process, at module scope, and share it across requests. The client holds only its options and makes each request with `fetch`, so concurrent requests can share it safely.

This Next.js route handler returns an empty list for an unknown postcode and a `502` for any other API error. `lookupPostcode` resolves an unknown postcode with no addresses rather than throwing.

```ts title="app/api/addresses/route.ts"
import { ApiError, createIdpcClient, lookupPostcode } from "@ideal-postcodes/sdk";

const client = createIdpcClient({ apiKey: process.env.IDEAL_POSTCODES_API_KEY });

export async function GET(request: Request) {
  const postcode = new URL(request.url).searchParams.get("postcode") ?? "";
  try {
    const { addresses } = await lookupPostcode({ client, postcode });
    return Response.json(addresses);
  } catch (error) {
    if (!(error instanceof ApiError)) throw error;
    return Response.json({ error: "Upstream lookup failed" }, { status: 502 });
  }
}
```

## Cloudflare Workers

The SDK runs in a Worker without the `nodejs_compat` flag. Store the API key as a secret with `npx wrangler secret put IDEAL_POSTCODES_API_KEY` and read it from `env`. Workers pass `env` to each request, so create the client in the handler.

```ts title="src/index.ts"
import { createIdpcClient, lookupPostcode } from "@ideal-postcodes/sdk";

interface Env {
  IDEAL_POSTCODES_API_KEY: string;
}

export default {
  async fetch(request, env) {
    const client = createIdpcClient({ apiKey: env.IDEAL_POSTCODES_API_KEY });
    const postcode = new URL(request.url).searchParams.get("postcode") ?? "";
    const { addresses } = await lookupPostcode({ client, postcode });
    return Response.json(addresses);
  },
} satisfies ExportedHandler<Env>;
```

## Dependencies

The root package has no runtime dependencies. Install `@tanstack/react-query` or `@tanstack/preact-query` only when using the matching [adapter](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/react#tanstack-query).

## Module formats

CommonJS consumers can use `require("@ideal-postcodes/sdk")`, though only ESM imports tree-shake. TypeScript consumers can use either NodeNext or bundler module resolution.
