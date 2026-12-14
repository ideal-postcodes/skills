# Address cleanse

`addressCleanse()` matches a freeform UK address to the closest address on file and scores the match. Use it to clean addresses you already hold, such as a CRM export.

```php title="cleanse.php"
use IdealPostcodes\IdealPostcodes;
use IdealPostcodes\Types\GbrCleanseMatch;

$client = IdealPostcodes::client('ak_test');
$result = $client->addressCleanse(['query' => '9 Malyons Rd, Swanley, BR8 7RE'])->result;

if ($result instanceof GbrCleanseMatch && $result->fit >= 0.8 && $result->confidence >= 0.2) {
    echo $result->match->line1, ', ', $result->match->postcode, ' (', $result->confidence, ')', PHP_EOL;
} else {
    echo 'No match', PHP_EOL;
}
```

## Match or no match
Cleanse returns the nearest address whenever its search finds any candidate, so weak or nonsense input usually comes back as a `GbrCleanseMatch` with low scores and its match levels at `MISSING`, not as a no-match. `asdf qwerty` returns a real company at confidence 0. Judge a result by `confidence` and `fit`, not by its class.

A `GbrCleanseNoMatch` has `match` set to `null`, every score at 0 and every match level at `NO_MATCH`. It comes back only when the input is too short to search or nothing is found.

## Separate postcode
If your records keep the postcode or post town in their own fields, add them to the body as `postcode` and `post_town` alongside `query` rather than joining them into it. The second argument takes the query parameters: `tags`, `context` and `remove_organisation`.

## Addresses outside the UK
Pass `context` in the second argument with the country's ISO 3166-1 alpha-3 code. Cleanse defaults to the UK. The address datasets your key is licensed for decide which countries it can cleanse.

```php title="cleanse-usa.php"
$result = $client->addressCleanse(
    ['query' => '1600 Pennsylvania Avenue NW, Washington, DC 20500'],
    ['context' => 'usa'],
)->result;
```

The result has the same shape for every country, so a match elsewhere is still a `GbrCleanseMatch` and the check above works unchanged.

## Organisation in address lines
Pass `remove_organisation` as `'true'` in the second argument. The organisation and department names are dropped from the address lines and the remaining lines move up. Use it when you deliver to people rather than businesses.

```php title="cleanse-lines.php"
$result = $client->addressCleanse(
    ['query' => '10 Downing Street, London, SW1A 2AA'],
    ['remove_organisation' => 'true'],
)->result;

// $result->match->line1 is "10 Downing Street", not the organisation
```

`organisationName`, `departmentName` and the `native` record are unchanged. If removing the names would leave no address lines, they are kept.

## Confidence score
`confidence` is the share of the matched address that your input confirms, from 0 to 1. Each wrong, missing or misspelt element lowers it, so an address without a postcode scores lower even when it is right. `fit` is the share of your input found in the matched address, from 0 to 1, so a wrong address scores a low fit. `count` is the number of candidates the search considered, up to 10.

| Input | Confidence | Fit |
| --- | --- | --- |
| `9 Malyons Road, Hextable, BR8 7RE` | 0.82 | 1 |
| `9 malyons rd hextable` (no postcode) | 0.49 | 0.89 |
| `Flat 2, 1 Nowhere Lane, Atlantis AT1 1AA` (does not exist) | 0.24 | 0.47 |
| `asdf qwerty` | 0 | 0 |

Confidence alone does not separate a wrong address from a right one given with little detail, so read fit alongside it. The example above accepts a match when fit is at least 0.8 and confidence at least 0.2. Treat that as a starting point: each source repeats its own mistakes, so cleanse a sample, sort it by both scores and move the thresholds to where the matches start to go wrong.

The result also scores each element separately, in `organisationMatch`, `premiseMatch`, `thoroughfareMatch`, `localityMatch`, `postTownMatch` and `postcodeMatch`: `FULL`, `PARTIAL` (abbreviated or misspelt), `INCORRECT` (only a trace of it in the input), `MISSING` (not in the input) or `NA` (the address has no such element). The [API reference](https://docs.ideal-postcodes.co.uk/docs/api/address-cleanse) explains each level.

## Cost
Every result with an address in `match` costs one lookup, whatever its confidence, so a junk row that comes back as a weak match is charged. A no-match costs nothing.

See [`addressCleanse()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/address-cleanse) for the body and parameters.
