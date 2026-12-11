# Autocomplete

The autocomplete helper turns a partial UK address into suggestions as the user types, then turns the chosen suggestion into a full address. It debounces keystrokes, drops stale requests and caches recent suggestions.

```ts title="autocomplete.ts"
import { createIdpcClient } from "@ideal-postcodes/sdk";
import { createAutocomplete } from "@ideal-postcodes/sdk/autocomplete";

const client = createIdpcClient({ apiKey: "ak_test" });
const autocomplete = createAutocomplete({ client });

const suggest = async (query: string) => {
  const hits = await autocomplete.find({ query });
  if (!hits) return; // superseded by a newer find, or cancelled
  const hit = hits[0];
  if (!hit) return; // no matches
  const address = await autocomplete.resolve({ hit });
  console.log(address.line_1);
};

await suggest("9 Malyons Road");

// Call when the input is removed or the component unmounts.
autocomplete.cancel();
```

## Find suggestions

Call `find` with the partial address as `query`. It waits for typing to pause, then resolves to an array of hits. An empty array means nothing matched. A UK hit looks like this:

```json
{
  "id": "paf_2670849",
  "suggestion": "9 Malyons Road, Hextable, Swanley, BR8",
  "udprn": 2670849,
  "urls": { "udprn": "/v1/udprn/2670849" }
}
```

| Field | Type | Notes |
|---|---|---|
| `id` | `string` | What `resolve` and [`resolveAddress`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/resolve-address) take |
| `suggestion` | `string` | Text to show the user. Do not parse it: the format may change |
| `udprn` | `number` | Royal Mail Unique Delivery Point Reference Number. UK hits only |
| `urls` | `object` | API paths for the full address. Empty outside the UK |

Hits outside the UK carry `id`, `suggestion` and an empty `urls`, with no `udprn`. Check `"udprn" in hit` before reading it.

`find` also takes any other [`findAddress`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/find-address) parameter in the same object, such as `limit`, `context` or a filter. See [filter and bias](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/filter-and-bias) to restrict or rank suggestions by postcode, post town or location.

A newer `find` resolves the previous pending call with `undefined` and aborts its request. `cancel()` does the same without starting another. Superseded calls never reject, so check for `undefined` and return early.

## Switch country

Load the countries your key can search with [`keyAvailability`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/key-availability), show them in a picker, then pass the chosen code as `context`. A key can be licensed for several countries, such as the UK (`GBR`) and Ireland (`IRL`). The check needs only the API key, so it can run in the browser.

```ts title="country-switch.ts"
import { createIdpcClient, keyAvailability } from "@ideal-postcodes/sdk";
import { createAutocomplete } from "@ideal-postcodes/sdk/autocomplete";

const apiKey = "ak_test";
const client = createIdpcClient({ apiKey });
const autocomplete = createAutocomplete({ client });

const { data } = await keyAvailability({ client, path: { key: apiKey } });
const { contexts, context } = data.result;
for (const country of contexts) console.log(country.emoji, country.description, country.iso_3);

// On a server, pass the country explicitly. In the browser, `context || "GBR"` starts with the user's country.
let country = "GBR";
await autocomplete.find({ query: "9 Malyons Road", context: country });

// When the user picks another country, search again with its code.
country = "IRL";
await autocomplete.find({ query: "1 Main Street, Dublin", context: country });
```

Each entry in `contexts` has `iso_3` (the `context` code), `iso_2`, `description`, `emoji` and `rgeo`. `rgeo` says whether the API offers reverse geolocation, finding addresses near a point, in that country. Autocomplete does not use it, so a country picker can ignore it. `context` is the licensed country that best matches the caller's IP address, or an empty string when none does. In the browser the caller is the user. On a server it is the server, so a server hosted in the US gets `USA` whoever the user is. Pass the country explicitly in server code.

## Resolve a suggestion

Pass the hit to `resolve`. It requests the full address from [`resolveAddress`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/resolve-address) at once, without a debounce.

`resolve` returns the flat `Address` model, with `line_1`, `line_2`, `line_3`, `post_town` and `postcode`. Its identifiers are `uprn`, a `string` of up to 12 digits, and `udprn`, a `number`, or `""` outside the UK. Use `native` for dataset-specific fields and narrow the union before accessing them. See the [API reference](https://openapi.ideal-postcodes.co.uk) for field definitions.

## Server-side typeahead

To keep your key off the page, have the browser call two routes on your server: one that suggests addresses on each pause in typing, and one that resolves the chosen suggestion. Debounce in the browser.

Call `findAddress` and `resolveAddress` directly on the server. Do not share one `createAutocomplete` helper across requests: a newer `find` supersedes the pending one, so one user's keystroke would cancel another user's search. Create the client at module scope, so each server process makes it once and every request shares it.

These Next.js route handlers return `502` for an API error and `404` for an unknown address. The suggest route is free. The resolve route costs one lookup per call, so call it only when the user picks a suggestion.

```ts title="app/api/suggest/route.ts"
import { ApiError, createIdpcClient, findAddress } from "@ideal-postcodes/sdk";

const client = createIdpcClient({ apiKey: process.env.IDEAL_POSTCODES_API_KEY });

export async function GET(request: Request) {
  const params = new URL(request.url).searchParams;
  const query = params.get("q")?.trim();
  if (!query) return Response.json([]);
  try {
    const { data } = await findAddress({
      client,
      query: { query, context: params.get("country") ?? "GBR" },
      signal: request.signal,
    });
    return Response.json(data.result.hits);
  } catch (error) {
    if (!(error instanceof ApiError)) throw error;
    return Response.json({ error: "Suggestions failed" }, { status: 502 });
  }
}
```

```ts title="app/api/addresses/[id]/route.ts"
import { ApiError, createIdpcClient, resolveAddress } from "@ideal-postcodes/sdk";

const client = createIdpcClient({ apiKey: process.env.IDEAL_POSTCODES_API_KEY });

export async function GET(_request: Request, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  try {
    const { data } = await resolveAddress({ client, path: { address: id } });
    return Response.json(data.result);
  } catch (error) {
    if (!(error instanceof ApiError)) throw error;
    return Response.json({ error: error.message }, { status: error.status === 404 ? 404 : 502 });
  }
}
```

## Cost

Suggestions are free. Each `resolve` costs one lookup. The API rate limits, then suspends, integrations that request suggestions without resolving any. The default limit is 3,000 suggestion requests per 5 minutes for each key and IP address.

## Options

| Option | Default | Effect |
| --- | --- | --- |
| `debounceMs` | `100` | Milliseconds of quiet before `find` sends a request |
| `cache` | `{ max: 50, ttlMs: 60_000 }` | Size and lifetime of the suggestions cache. `false` disables it |

The cache belongs to one helper instance. Create a new client and helper when credentials change.

## Exported types

`@ideal-postcodes/sdk/autocomplete` exports `CreateAutocompleteOptions`, `Autocomplete`, `Hit`, `ResolvedAddress`, `FindInput` and `ResolveInput` for typing your own wrappers.

## Errors

HTTP errors reject with [`ApiError`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/errors). Network failures reject with the runtime's native error. The helper does not cache failed requests. Pass `signal` to `find` or `resolve` to abort a request yourself, and the call rejects with `AbortError`.

React and Preact apps can use [TanStack Query](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/react#tanstack-query) for query caching instead.

## Try it

Select **Find** to run the search. Edit the query in the code to try another.

```html
<button>Find</button>
<pre></pre>
```

```javascript
  import { createIdpcClient } from "@ideal-postcodes/sdk";
  import { createAutocomplete } from "@ideal-postcodes/sdk/autocomplete";

  const apiKey = "ak_test"; // Replace with your own API key
  const client = createIdpcClient({ apiKey });
  const autocomplete = createAutocomplete({ client });

  document.querySelector("button").addEventListener("click", async () => {
    const hits = await autocomplete.find({ query: "9 Malyons Road" });
    document.querySelector("pre").textContent = JSON.stringify(hits, null, 2);
  });
```
