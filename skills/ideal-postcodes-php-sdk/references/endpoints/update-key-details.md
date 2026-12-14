# `$client->updateKeyDetails()`

Updates a key's settings and returns its private details. Only the fields you send change. A key on an unlimited plan ignores changes to `datasets`, `daily_limit` and `monthly_limit`. Datasets set by your plan cannot be changed here: sending one with a different value returns a 400.

## Endpoint

`PUT /keys/{key}/details`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/update-key-details) for this endpoint.

This operation needs a Management Key. Pass it as the second argument to `IdealPostcodes::client()`, which sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/php/setup).

## Signature

```php
public function updateKeyDetails(string $key, array $body): ApiKeyDetailsResponse
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `$key` | `string` | yes | The API Key. Begins `ak_`. |
| `$body` | `array` | yes | The JSON request body. Keys under [Request body](#request-body). |

## Query parameters

_None._

## Request body

Pass these as keys of `$body`.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `name` | `string` | no | A name for the key |
| `daily_limit` | `array{limit?: int\|null}` | no |  |
| `monthly_limit` | `array{limit?: int\|null}` | no |  |
| `individual_limit` | `array{limit?: int\|null}` | no |  |
| `allowed_urls` | `list<string>` | no | A list of allowed URLs. An empty list disables the check. Up to 10 allowed. |
| `redact_days` | `int` | no | Number of days to preserve personal data stored in your key usage history. Set to 0 to prevent personal data storage |
| `notifications` | `array{emails?: list<string>, enabled?: bool, balance_threshold?: int\|null, no_balance?: bool, limit_reached?: bool}` | no |  |
| `ip_forwarding` | `bool` | no | Accept IP addresses forwarded in the `IDPC-Source-IP` header |
| `datasets` | `array{pafa?: bool, pafw?: bool, usps?: bool, hereap?: bool, herehk?: bool, herei?: bool, herem?: bool, heremea?: bool, heremeas?: bool, herena?: bool, hereo?: bool, heresa?: bool, heret?: bool, hereee?: bool, herewe?: bool, phone?: bool, email?: bool, gnaf?: bool, kadaster?: bool, kartverket?: bool, sdfi?: bool, cannar?: bool, fodbosa?: bool, mois?: bool, upujp?: bool, bev?: bool, ban?: bool, swt?: bool, ab?: bool, abp?: bool, nip?: bool, gbrcleanse?: bool, uspscleanse?: bool}` | no | Datasets you can switch on or off for this key. Datasets set by your plan (`paf`, `mr`, `nyb`, `ecad`, `ecaf`) cannot be changed here: sending one with a different value returns a 400. |

## Response

`IdealPostcodes\Responses\ApiKeyDetailsResponse`. Read fields as properties, such as `$response->result`, or as an array with the API's field names. `toArray()` returns the decoded body.

## Errors

An HTTP error throws `ApiException` with the HTTP status, the API error code from `getCode()` and the decoded body. A transport failure throws `TransporterException`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/php/errors).

## Example

```php title="update-key-details.php"
<?php

declare(strict_types=1);

use IdealPostcodes\IdealPostcodes;

require 'vendor/autoload.php';

$client = IdealPostcodes::client('ak_test', getenv('IDPC_MANAGEMENT_KEY') ?: null);

$response = $client->updateKeyDetails('ak_test', [
    'name' => 'Checkout',
    'allowed_urls' => ['https://www.example.com'],
]);

echo $response->result->name, PHP_EOL;
```
