# Autocomplete

`findAddress()` turns a partial address into suggestions as the user types. `resolveAddress()` turns the chosen suggestion into a full address.

```php title="autocomplete.php"
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test');

$hits = $client->findAddress(['query' => '9 Malyons Road', 'limit' => 5])->result->hits;
if ($hits === []) {
    exit('No matches');
}

$address = $client->resolveAddress($hits[0]->id)->result;
echo $address->line1, ', ', $address->postTown, ', ', $address->postcode, PHP_EOL;
```

## Find suggestions
Call `findAddress()` with the partial address as `query`. The response holds `result->hits`, a list of suggestions. An empty list means nothing matched. A UK hit is a `UkAddressSuggestion`. In the API's JSON it reads:

```json
{
  "id": "paf_2670849",
  "suggestion": "9 Malyons Road, Hextable, Swanley, BR8",
  "udprn": 2670849,
  "urls": { "udprn": "/v1/udprn/2670849" }
}
```

`id` (`string`) is what `resolveAddress()` takes. `suggestion` (`string`) is the text to show. `udprn` (`int`) is Royal Mail's Unique Delivery Point Reference Number. Hits outside the UK are `AddressSuggestion` objects, with `id`, `suggestion` and an empty `urls` but no `udprn`.

The same array takes any other [`findAddress()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/find-address) parameter: `limit`, `context` to search another country, and the filters and biases in [filter and bias](https://docs.ideal-postcodes.co.uk/docs/sdks/php/filter-and-bias), such as `post_town` or `bias_post_town`. See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/find-address) for each one.

The SDK runs on your server. Have the browser send each keystroke to an endpoint of yours that calls `findAddress()`, so your key never leaves the server.

## Switch country
`keyAvailability()` lists the countries a key can search. It needs only the API key and costs nothing.

```php title="countries.php"
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test');
$key = $client->keyAvailability('ak_test')->result;

foreach ($key->contexts as $country) {
    echo $country->emoji, ' ', $country->description, ' ', $country->iso3, PHP_EOL;
}

// `context` follows your server's IP address, so search the user's choice, defaulting to the UK.
$context = 'GBR';
$hits = $client->findAddress(['query' => '9 Malyons Road', 'context' => $context])->result->hits;
```

Each entry in `contexts` has `iso3` (the `context` code), `iso2`, `description`, `emoji` and `rgeo`. `rgeo` says whether the API offers reverse geolocation, finding addresses near a point, in that country. Autocomplete does not use it, so a country picker can ignore it. `context` is the licensed country that best matches the IP address the request came from, or an empty string when none does. When the SDK runs on your server, that is your server's address, so take the user's choice over it.

## Resolve a suggestion
Pass the hit's `id` to `resolveAddress()`. The result is an `Address` with `line1`, `line2`, `line3`, `postTown`, `postcode` and the other standard fields. Its identifiers are `uprn`, a `string` of up to 12 digits, and `udprn`, an `int`, or `''` outside the UK. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/php/responses) for how to read it.

`native` holds the raw record from the address's source dataset, when the API returns one. It is `null` otherwise, so narrow it before reading dataset-specific fields.

```php title="native.php"
use IdealPostcodes\Types\PafAddress;

$address = $client->resolveAddress('paf_2670849')->result;

if ($address->native instanceof PafAddress) {
    echo $address->native->deliveryPointSuffix, PHP_EOL;
}
```

## Cost
Suggestions are free. Each `resolveAddress()` costs one lookup. The API rate limits, then suspends, integrations that request suggestions without resolving any. The default limit is 3,000 suggestion requests per 5 minutes for each key and IP address.

## Errors
An HTTP error throws `ApiException`. A failed connection throws `TransporterException`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/php/errors). See [`resolveAddress()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/resolve-address) for the parameters.
