# Postcode lookup

`postcodes` returns every address at a UK postcode. It ignores case and spacing, so `br87re` finds `BR8 7RE`.

```python title="postcode_lookup.py"
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    for address in client.postcodes("BR8 7RE"):
        print(address.line_1, address.post_town, address.postcode)
```

## Result

A list of `AddressListItem` models, one per address. Each carries the formatted lines `line_1` to `line_3`, `post_town`, `postcode`, `uprn`, `udprn`, `longitude` and `latitude`. 9 Malyons Road returns `uprn="50002012147"` and `udprn=2670849`.

Pass `filter` to return only the fields you need, such as `filter="line_1,post_town,postcode"`. The method then returns a list of dictionaries instead of models.

## Unknown postcodes

The call raises `NotFoundError`, API code `4040`, and costs nothing. `error.suggestions` holds the closest real postcodes. With fewer than 3 suggestions, the right one is usually among them.

```python title="not_found.py"
from ideal_postcodes import IdealPostcodes, NotFoundError

with IdealPostcodes("ak_test") as client:
    try:
        addresses = client.postcodes("BR8 7RV")
    except NotFoundError as error:
        print("Did you mean", error.suggestions)
```

## Cost

One lookup for a postcode that returns addresses. Your key needs one of PAF, Multiple Residence, Not Yet Built, PAF Alias, PAF Welsh, AddressBase or AddressBase Premium.

## Pagination

The API returns 100 addresses per page, from page `0`. Only a few large Multiple Residence postcodes need more than one page.

`postcodes` takes `page` and returns that page's addresses as a `Page`, a list that also carries `total` (addresses across every page), `page` and `limit`. Each is `None` if the API omits it. The Python SDK has no separate lookup method: `postcodes` raises `NotFoundError` for an unknown postcode, so catch it as above.

```python title="pages.py"
from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    addresses = []
    page = 0
    while True:
        batch = client.postcodes("CV4 7AL", page=page)
        addresses.extend(batch)
        if len(batch) < 100:
            break
        page += 1
```

Stop when a page holds fewer than 100 addresses. A page past the end returns an empty list, without an error. The API pages through the first 10,000 addresses only: page `100` and above raise `APIError` with code `40012`.

Each page that returns addresses costs one lookup. A page past the end costs nothing. CV4 7AL holds about 5,900 addresses, so the loop makes 59 requests and spends 59 lookups. `ak_test` allows 5 lookups a day, so run it with your own key.

Irish, Dutch and Singapore postcodes need `context`. See [`postcodes`](./endpoints/postcodes.md).
