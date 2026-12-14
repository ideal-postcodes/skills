# Address cleanse

`addressCleanse` matches a freeform UK address to the closest address on file. It returns the match, a confidence score and a match level for each address element.

## Clean an address

Send the address as `body.query`. The match and its score sit in `data.result`.

```ts title="address-cleanse.ts"
import { createIdpcClient, addressCleanse } from "@ideal-postcodes/sdk";

const client = createIdpcClient({ apiKey: "ak_test" });
const { data } = await addressCleanse({
  client,
  body: { query: "9 Malyons Road, Swanley, BR8 7RE" },
});
const { result } = data;
if (result.match && result.fit >= 0.8 && result.confidence >= 0.2) {
  console.log(result.match.line_1, result.match.postcode, result.confidence);
} else {
  console.log("No match");
}
```

## Match or no match

Cleanse returns the nearest address whenever its search finds any candidate, so weak or nonsense input usually comes back as a `GbrCleanseMatch` with low scores and its match levels at `MISSING`, not as a no-match. `asdf qwerty` returns a real company at confidence 0. Judge a result by `confidence` and `fit`, not by its type.

A `GbrCleanseNoMatch` has `match` set to `null`, every score at 0 and every match level at `NO_MATCH`. It comes back only when the input is too short to search or nothing is found.

## Cost

Every result with an address in `match` costs one lookup, whatever its confidence, so a junk row that comes back as a weak match is charged. A no-match costs nothing.

## Confidence threshold

`confidence` is the share of the matched address that your input confirms, from 0 to 1. Each wrong, missing or misspelt element lowers it, so an address without a postcode scores lower even when it is right. `fit` is the share of your input found in the matched address, from 0 to 1, so a wrong address scores a low fit. `count` is the number of candidates the search considered, up to 10.

| Input | Confidence | Fit |
| --- | --- | --- |
| `9 Malyons Road, Hextable, BR8 7RE` | 0.82 | 1 |
| `9 malyons rd hextable` (no postcode) | 0.49 | 0.89 |
| `Flat 2, 1 Nowhere Lane, Atlantis AT1 1AA` (does not exist) | 0.24 | 0.47 |
| `asdf qwerty` | 0 | 0 |

Confidence alone does not separate a wrong address from a right one given with little detail, so read fit alongside it. The example above accepts a match when fit is at least 0.8 and confidence at least 0.2. Treat that as a starting point: each source repeats its own mistakes, so cleanse a sample, sort it by both scores and move the thresholds to where the matches start to go wrong.

The result also scores each element separately, in `organisation_match`, `premise_match`, `thoroughfare_match`, `locality_match`, `post_town_match` and `postcode_match`: `FULL`, `PARTIAL` (abbreviated or misspelt), `INCORRECT` (only a trace of it in the input), `MISSING` (not in the input) or `NA` (the address has no such element). The [API reference](https://docs.ideal-postcodes.co.uk/docs/api/address-cleanse) explains each level.

See [`addressCleanse`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/address-cleanse) for the request fields.

## Try it

Select **Cleanse** to run the cleanse. Edit the address in the code to try another.

```html
<button>Cleanse</button>
<pre></pre>
```

```javascript
  import { createIdpcClient, addressCleanse } from "@ideal-postcodes/sdk";

  const apiKey = "ak_test"; // Replace with your own API key
  const client = createIdpcClient({ apiKey });

  document.querySelector("button").addEventListener("click", async () => {
    const { data } = await addressCleanse({
      client,
      body: { query: "9 Malyons Road, Swanley, BR8 7RE" },
    });
    document.querySelector("pre").textContent = JSON.stringify(data, null, 2);
  });
```
