# UPRN lookup

Pass a UPRN to `addresses` as the `uprn` filter to retrieve the address it identifies. The UPRN (Unique Property Reference Number) is the number UK local authorities assign to each property and Ordnance Survey maintains.

## Look up a UPRN

Call `addresses` with `uprn` and no `query`.

```ts title="uprn-lookup.ts"
import { createIdpcClient, addresses } from "@ideal-postcodes/sdk";

const client = createIdpcClient({ apiKey: "ak_test" });
const { data } = await addresses({
  client,
  query: { uprn: 50002012147 },
});
const [address] = data.result.hits;
if (address) {
  const { line_1, line_2, line_3, post_town, postcode } = address;
  console.log([line_1, line_2, line_3, post_town, postcode].filter(Boolean).join(", "));
  console.log(address.latitude, address.longitude);
}
```

This prints `9 Malyons Road, Hextable, Swanley, BR8 7RE`, then `51.4110222 0.1788442`.

The `uprn` filter takes one UPRN per request. It does not accept a comma-separated list.

## Result

The address sits in `result.hits`. This response is trimmed to the identifiers, postal fields and coordinates:

```json
{
  "code": 2000,
  "message": "Success",
  "result": {
    "hits": [
      {
        "dataset": "paf",
        "uprn": "50002012147",
        "udprn": 2670849,
        "line_1": "9 Malyons Road",
        "line_2": "Hextable",
        "line_3": "",
        "post_town": "Swanley",
        "postcode": "BR8 7RE",
        "country": "England",
        "latitude": 51.4110222,
        "longitude": 0.1788442
      }
    ]
  }
}
```

Each hit is an `AddressListItem`. The fields most integrations need:

| Field | Type | Notes |
|---|---|---|
| `line_1`, `line_2`, `line_3` | `string` | Address lines, empty strings when unused |
| `post_town`, `postcode` | `string` | Royal Mail post town and formatted postcode |
| `udprn` | `number \| ""` | Royal Mail delivery point reference for the same premise |
| `latitude`, `longitude` | `number \| string` | WGS84 coordinates. Empty strings when the address has no location |

`dataset` names the source of the address, such as `paf` for Royal Mail's Postcode Address File. [Standard Address](https://docs.ideal-postcodes.co.uk/docs/address) lists every field.

The API returns `uprn` as a string. A UPRN runs to 12 digits, so store it as text or as a 64-bit integer. Spreadsheet applications such as Excel corrupt values of that length.

## UPRN not found

An unknown UPRN resolves with an empty `hits` array and costs nothing. It does not throw `ApiError`, so check for a hit:

```ts title="uprn-not-found.ts"
const [address] = data.result.hits;
if (!address) console.log("UPRN not found");
```

## Addresses with a UPRN

UK addresses carry a UPRN, taken from Ordnance Survey AddressBase. A small number of Great Britain addresses return an empty string while AddressBase catches up, as do addresses outside the UK. Multiple Residence premises share the UPRN of their parent premise.

## Cost

A request that returns an address costs one lookup. An empty result costs nothing. Your key needs at least one of PAF, Multiple Residence, Not Yet Built, PAF Alias, PAF Welsh, AddressBase or AddressBase Premium, or the API rejects the request.

See [`addresses`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/addresses) for every parameter and the response type.
