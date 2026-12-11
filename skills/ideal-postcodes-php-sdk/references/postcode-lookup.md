# Postcode lookup

`lookup()` returns the addresses at a postcode, or the API's closest matching postcodes when it is not found. It never throws for an unknown postcode.

```php title="lookup.php"
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test');
$lookup = $client->lookup('BR8 7RE');

if ($lookup->found) {
    foreach ($lookup->addresses as $address) {
        echo $address->line1, ', ', $address->postTown, ', ', $address->postcode, PHP_EOL;
    }
} else {
    echo 'Did you mean: ', implode(', ', $lookup->suggestions), PHP_EOL;
}
```

## Return value
A `PostcodeLookup` object.

| Property | Contents |
| --- | --- |
| `found` | `true` when the postcode exists |
| `addresses` | The addresses on this page, as `AddressListItem` objects. `[]` when not found |
| `suggestions` | The closest matching postcodes when not found, otherwise `[]` |
| `total` | Addresses at the postcode across all pages. `0` when not found |

Each address is an `AddressListItem`. The properties most forms need:

| Property | Type | Notes |
| --- | --- | --- |
| `line1`, `line2`, `line3` | `string` | Address lines, empty strings when unused |
| `postTown` | `string` | Royal Mail post town, a routing instruction rather than the nearest town |
| `postcode` | `string` | Formatted postcode, e.g. `BR8 7RE` |
| `uprn` | `string` | Unique Property Reference Number. Up to 12 digits, so store it as text or a 64-bit integer. Empty when unavailable |
| `udprn` | `int\|string` | Royal Mail Unique Delivery Point Reference Number. `0` when a UK dataset has none, `''` outside the UK |

The [API reference](https://docs.ideal-postcodes.co.uk/docs/api/postcodes) lists every field.

An unfound postcode costs no lookup. Other errors, such as an invalid key or an empty balance, still throw `ApiException`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/php/errors).

## postcodes()
`postcodes()` returns the full `PostcodeResponse`, with `page`, `limit` and `total`, and throws `ApiException` with code `4040` when the postcode is not found. Use it when you want the raw response.

```php title="retrieve.php"
$response = $client->postcodes('BR8 7RE', ['page' => 0]);

echo $response->total, ' addresses, ', count($response->result), ' on this page', PHP_EOL;
```

## Multiple Residence pagination
The API returns 100 addresses per page, from page `0`. Only a few large Multiple Residence postcodes need more than one page.

`lookup()` takes `page` in its parameters, so the loop never throws for an unknown postcode: `addresses` is `[]` and the loop stops.

```php title="pages.php"
$page = 0;
$addresses = [];

do {
    $lookup = $client->lookup('CV4 7AL', ['page' => $page++]);
    array_push($addresses, ...$lookup->addresses);
} while ($lookup->addresses !== [] && count($addresses) < $lookup->total);
```

Stop once you hold `total` addresses. A page past the end returns no addresses and the same `total`, without an error. The API pages through the first 10,000 addresses only: page `100` and above throw `ApiException` with code `40012`.

Each page that returns addresses costs one lookup. A page past the end costs nothing. CV4 7AL holds about 5,900 addresses, so the loop makes 59 requests and spends 59 lookups. `ak_test` allows 5 lookups a day, so run it with your own key.

## Field selection
Pass `filter` with the fields you need, as a comma-separated string or a list. Fields left out of the response are `null` on the address object.

```php title="filter.php"
$lookup = $client->lookup('BR8 7RE', ['filter' => ['line_1', 'line_2', 'post_town', 'postcode']]);
```

Every parameter is on the [`postcodes()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/postcodes) reference page.
