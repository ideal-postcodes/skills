# Licensees

A licensee is a client of yours that uses Ideal Postcodes data under your key. Sublicensing lets a platform serve many clients from one account and one bill, with each client's usage kept separate. `createLicensee()`, `listLicensees()`, `retrieveLicensee()`, `updateLicensee()`, `regenerateLicenseeKey()` and `deleteLicensee()` create, list, read, update, rekey and cancel them.

Your key must be a sublicensing key; [contact us](https://ideal-postcodes.co.uk/contact-us) to convert one. Every method needs a [Management Key](https://docs.ideal-postcodes.co.uk/docs/sdks/php/setup#management-key).

## Add a licensee
Call `createLicensee()` with the client's legal name and address. The result carries the licensee's own key, beginning `sl_`, in `key`. The other methods identify the licensee by that key.

```php title="create.php"
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test', getenv('IDPC_MANAGEMENT_KEY'));
$licensee = $client->createLicensee('ak_test', [
    'name' => 'Example Ltd',
    'address' => '9 Malyons Road, Swanley',
    'postcode' => 'BR8 7RE',
    'whitelist' => ['https://www.example.com'],
])->result;

echo $licensee->id, ' ', $licensee->key, PHP_EOL;
```

Your licensees must accept Royal Mail's terms of use. Including them in your own terms is enough.

## List licensees
`listLicensees()` returns 10 per call by default and up to 100 with `limit`, oldest first, without cancelled ones. To fetch the next page, pass the last licensee's `id` as `starting_after`. `hasMore` says whether another page exists.

```php title="list.php"
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test', getenv('IDPC_MANAGEMENT_KEY'));
$params = ['limit' => 100];

do {
    $page = $client->listLicensees('ak_test', $params)->result;
    foreach ($page->licensees as $licensee) {
        echo $licensee->name, ': ', $licensee->daily->count, ' lookups today', PHP_EOL;
        $params['starting_after'] = $licensee->id;
    }
} while ($page->hasMore);
```

## Change or cancel
Pass your key and the licensee's `sl_` key:

- `updateLicensee()` changes the `address`, `postcode`, allowed URLs (`whitelist`) or `daily` limit. The name is fixed at creation: the API ignores a new one
- `regenerateLicenseeKey()` issues a new `sl_` key. The old one stops working at once
- `deleteLicensee()` cancels the licensee. Its key stops working. Contact us to reverse it

`retrieveLicensee()` returns one licensee by its `sl_` key.

## Billing
Each licensee buys lookups in blocks of 100, so a client who uses 60 lookups is billed for 100 and the next 40 cost nothing. Report one licensee's usage by passing `licensee` to `keyUsage()` or `keyLogs()`. See [API keys](https://docs.ideal-postcodes.co.uk/docs/sdks/php/keys).

See [`createLicensee()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/create-licensee) and [`listLicensees()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/list-licensees) for the body and parameters.
