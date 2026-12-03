# Postcode lookup

`lookupPostcode` returns every address for a UK postcode. Searches ignore case and spacing, so `br87re` finds `BR8 7RE`.

## Look up a postcode

Pass the postcode. The addresses sit in `addresses`.

```ts title="postcode-lookup.ts"
import { createIdpcClient, lookupPostcode } from "@ideal-postcodes/sdk";

const client = createIdpcClient({ apiKey: "ak_test" });
const { addresses } = await lookupPostcode({ client, postcode: "BR8 7RE" });
console.log(addresses);
```

Each address is an `AddressListItem`. The fields most forms need:

| Field | Type | Notes |
|---|---|---|
| `line_1`, `line_2`, `line_3` | `string` | Address lines, empty strings when unused |
| `post_town` | `string` | Royal Mail post town, a routing instruction rather than the nearest town |
| `postcode` | `string` | Formatted postcode, e.g. `BR8 7RE` |
| `uprn` | `string` | Unique Property Reference Number. A string, since 12 digits can exceed `Number.MAX_SAFE_INTEGER`. Empty when unavailable |
| `udprn` | `number \| ""` | Royal Mail Unique Delivery Point Reference Number. `0` when a UK dataset has none, `""` outside the UK |

The [API reference](https://docs.ideal-postcodes.co.uk/docs/api/postcodes) lists every field.

## Unknown postcodes

`addresses` is empty and `suggestions` carries the closest matching postcodes. If there are fewer than 3, the right postcode is likely among them. An unknown postcode costs no lookup.

```ts
const { addresses, suggestions } = await lookupPostcode({
  client,
  postcode: "BR8 7RV",
});
if (addresses.length === 0) console.log("Did you mean", suggestions);
```

Other errors, such as an invalid key, throw an [`ApiError`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/errors).

## Cost

A postcode that returns addresses costs one lookup. Your key needs one of PAF, Multiple Residence, Not Yet Built, PAF Alias, PAF Welsh, AddressBase or AddressBase Premium for UK postcodes.

## Pagination

The API returns 100 addresses per page, from page `0`. `total` counts the addresses across every page. Only a few large Multiple Residence postcodes need more than one page.

`lookupPostcode` takes `page`, so the loop never throws for an unknown postcode: `total` is `0` and the loop does not run.

```ts
const postcode = "CV4 7AL";
const { addresses, total } = await lookupPostcode({ client, postcode });
for (let page = 1; page < Math.ceil(total / 100); page++) {
  const next = await lookupPostcode({ client, postcode, page });
  addresses.push(...next.addresses);
}
```

Stop once you hold `total` addresses. A page past the end returns no addresses and the same `total`, without an error. The API pages through the first 10,000 addresses only: page `100` and above throw an `ApiError` with code `40012`.

Each page that returns addresses costs one lookup. A page past the end costs nothing. CV4 7AL holds about 5,900 addresses, so the loop makes 59 requests and spends 59 lookups. `ak_test` allows 5 lookups a day, so run it with your own key.

## Non-UK postcodes

Pass `context`, for example `context: "NLD"`. `lookupPostcode` takes the same query parameters as [`postcodes`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/postcodes). The [API reference](https://docs.ideal-postcodes.co.uk/docs/api/postcodes) documents the response.

## Try it

Select **Look up** to run the lookup. Edit the postcode in the code to try another.

```html
<button>Look up</button>
<pre></pre>
```

```javascript
  import { createIdpcClient, lookupPostcode } from "@ideal-postcodes/sdk";

  const apiKey = "ak_test"; // Replace with your own API key
  const client = createIdpcClient({ apiKey });

  document.querySelector("button").addEventListener("click", async () => {
    const result = await lookupPostcode({ client, postcode: "BR8 7RE" });
    document.querySelector("pre").textContent = JSON.stringify(result, null, 2);
  });
```

## Low-level access

`lookupPostcode` wraps `postcodes`, the generated endpoint function. Call `postcodes` directly for the full response. It throws an `ApiError` with status `404` and code `4040` on an unknown postcode, with the suggestions in the error body. See [result objects](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/errors#errors-without-throwing) to read them without a `try` block.

```ts
import { createIdpcClient, postcodes } from "@ideal-postcodes/sdk";

const client = createIdpcClient({ apiKey: "ak_test" });
const { data } = await postcodes({
  client,
  path: { postcode: "BR8 7RE" },
});
console.log(data.result);
```
