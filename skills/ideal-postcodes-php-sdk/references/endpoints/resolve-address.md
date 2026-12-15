# `$client->resolveAddress()`

Returns the complete address for an autocomplete suggestion, identified by its address ID.

This is the step of the autocomplete flow that costs a lookup. Fetching suggestions does not draw on your balance.

The API returns resolved addresses, including addresses outside the UK, in a UK format (up to 3 address lines) using UK nomenclature such as postcode and county.

An ID that matches no address returns `404`.

## Endpoint

`GET /autocomplete/addresses/{address}/gbr`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/resolve-address) for this endpoint.

## Signature

```php
public function resolveAddress(string $address, array $params = []): GbrResolveAddressResponse
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `$address` | `string` | yes | ID of address suggestion provided by the API to fully resolve. |
| `$params` | `array` | no | Query parameters. Keys under [Query parameters](#query-parameters). |

## Query parameters

Pass these as keys of `$params`.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `tags` | `string\|list<string>` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |
| `remove_organisation` | `'true'` | no | Removes organisation and department names from the address lines (`line_1`, `line_2`, ...). Remaining lines move up. Useful when delivering to people rather than businesses. |

## Response

`IdealPostcodes\Responses\GbrResolveAddressResponse`. Read fields as properties, such as `$response->result`, or as an array with the API's field names. `toArray()` returns the decoded body.

## Errors

An HTTP error throws `ApiException` with the HTTP status, the API error code from `getCode()` and the decoded body. A transport failure throws `TransporterException`. See [error handling](../errors.md).

## Example

```php title="resolve-address.php"
<?php

declare(strict_types=1);

use IdealPostcodes\IdealPostcodes;

require 'vendor/autoload.php';

$client = IdealPostcodes::client('ak_test');

$response = $client->resolveAddress('paf_2670849');

$address = $response->result;

echo $address->line1, PHP_EOL;
echo $address->postTown, ', ', $address->postcode, PHP_EOL;
echo 'UPRN ', $address->uprn, ' from ', $address->dataset, PHP_EOL;
```
