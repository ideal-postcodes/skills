# `$client->emailValidation()`

Validates an email address and reports whether it is deliverable.

Requires an API key licensed for email validation. A query over 320 characters is rejected.

A validated address decrements your lookup balance. An address the API cannot check returns `unknown` and costs no lookup. An address whose domain does not resolve, or publishes no MX records, returns `not_deliverable` and also costs no lookup. Only those two domain failures populate `suggestions`. Every other response returns an empty list.

Use `test@iddqd.org` to test your integration. It always returns the same `deliverable` response, costs no lookup and works on a key without email validation. The query is matched ignoring case and surrounding whitespace.

## Endpoint

`GET /emails`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/email-validation) for this endpoint.

## Signature

```php
public function emailValidation(array $params): EmailResponse
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `$params` | `array` | yes | Query parameters. Keys under [Query parameters](#query-parameters). |

## Query parameters

Pass these as keys of `$params`.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `string` | yes | Specifies the email address to validate |
| `tags` | `string\|list<string>` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |

## Response

`IdealPostcodes\Responses\EmailResponse`. Read fields as properties, such as `$response->result`, or as an array with the API's field names. `toArray()` returns the decoded body.

## Result fields

`result` holds these fields, named as the API sends them.

| Name | Description |
| ---- | ----------- |
| `result` | `not_deliverable` when the address was found not to accept email, otherwise `deliverable`. Agrees with `deliverable`. One of `deliverable`, `not_deliverable`, `unknown`. |
| `deliverable` | Returns `true` if the email can be delivered. |
| `disposable` | Returns `true` if email comes from a disposable email service like temp-mail. |
| `free` | Returns `true` if the email originates from a free service like Outlook or Gmail. |
| `role` | Returns `true` if the address belongs to a role rather than a person, such as `admin`, `support` or `postmaster`. |
| `catchall` | Returns `true` if this domain accepts all emails regardless of username. |
| `suggestions` | Returns an array of suggested email addresses if the email address is not deliverable. The suggested emails are not validated. |

## Errors

An HTTP error throws `ApiException` with the HTTP status, the API error code from `getCode()` and the decoded body. A transport failure throws `TransporterException`. See [error handling](../errors.md).

## Example

```php title="email-validation.php"
<?php

declare(strict_types=1);

use IdealPostcodes\IdealPostcodes;
use IdealPostcodes\Types\Email;

require 'vendor/autoload.php';

$client = IdealPostcodes::client('ak_test');

$response = $client->emailValidation(['query' => 'support@ideal-postcodes.co.uk']);

$result = $response->result;

if ($result instanceof Email) {
    echo $result->result, PHP_EOL;
    echo 'Deliverable: ', var_export($result->deliverable, true), PHP_EOL;
    echo 'Disposable: ', var_export($result->disposable, true), PHP_EOL;
} else {
    echo 'Deliverability unknown', PHP_EOL;
}
```
