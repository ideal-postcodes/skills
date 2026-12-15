# `$client->phoneNumberValidation()`

Validates a phone number and returns its country, its national and international formats and the network it was originally assigned to.

Requires an API key licensed for phone validation.

Every query other than the test numbers below decrements your lookup balance, including a number that fails to parse and a number reported as invalid.

Use a test number to test your integration. Each always returns the same response, costs no lookup and works on a key without phone validation.

| Test number | Response |
| --- | --- |
| `+447700900000` | A valid UK mobile number |
| `+12025550100` | A valid US mobile number |

Any format of a test number is accepted, such as `447700900000`, `00447700900000` or `+1 (202) 555-0100`. In a URL, encode the `+` as `%2B`.

## Endpoint

`GET /phone_numbers`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/phone-number-validation) for this endpoint.

## Signature

```php
public function phoneNumberValidation(array $params): PhoneNumberResponse
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `$params` | `array` | yes | Query parameters. Keys under [Query parameters](#query-parameters). |

## Query parameters

Pass these as keys of `$params`.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `string` | yes | Specifies the phone number to validate. Phone number must include a country code in an acceptable format. For instance, UK phone numbers should be prefixed with `+44`, `44` or `0044`. |
| `current_carrier` | `'true'` | no | When set to `true`, the API retrieves and populates the current network of the phone number. |
| `tags` | `string\|list<string>` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |

## Response

`IdealPostcodes\Responses\PhoneNumberResponse`. Read fields as properties, such as `$response->result`, or as an array with the API's field names. `toArray()` returns the decoded body.

## Result fields

`result` holds these fields, named as the API sends them.

| Name | Description |
| ---- | ----------- |
| `valid` | `true`: the number is a valid phone number, described by the other fields. One of `true`, `false`. |
| `national_format` | Phone number formatted to local standard. |
| `international_format` | Phone number formatted to international standard. |
| `iso_country` | Country code in 3-letter ISO format. |
| `iso_country_2` | Country code in 2-letter ISO format. |
| `country` | Full country name. |
| `current_carrier` | Representation of current phone carrier information like network code, name, country, network type. |
| `original_carrier` | Representation of original phone carrier information like network code, name, country, network type. |

## Errors

An HTTP error throws `ApiException` with the HTTP status, the API error code from `getCode()` and the decoded body. A transport failure throws `TransporterException`. See [error handling](../errors.md).

## Example

```php title="phone-number-validation.php"
<?php

declare(strict_types=1);

use IdealPostcodes\IdealPostcodes;
use IdealPostcodes\Types\PhoneNumber;

require 'vendor/autoload.php';

$client = IdealPostcodes::client('ak_test');

$response = $client->phoneNumberValidation(['query' => '+44 20 7112 8019']);

$result = $response->result;

if ($result instanceof PhoneNumber) {
    echo $result->internationalFormat, ' (', $result->country, ')', PHP_EOL;
} else {
    echo 'Invalid phone number', PHP_EOL;
}
```
