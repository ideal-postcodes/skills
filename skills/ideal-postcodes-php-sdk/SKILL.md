---
name: ideal-postcodes-php-sdk
description: Use when integrating the Ideal Postcodes PHP SDK (ideal-postcodes/sdk on Packagist), its Symfony bundle or its Laravel package. Covers postcode and UPRN lookup, autocomplete, address cleanse, email and phone validation, API keys, licensees and error handling, plus a reference for every API operation.
license: SEE LICENSE IN LICENSE
metadata:
  author: ideal-postcodes
  homepage: https://ideal-postcodes.co.uk
references:
  - setup.md
  - postcode-lookup.md
  - uprn-lookup.md
  - autocomplete.md
  - filter-and-bias.md
  - address-cleanse.md
  - email-validation.md
  - phone-validation.md
  - keys.md
  - licensees.md
  - responses.md
  - errors.md
  - endpoints/
---

# Ideal Postcodes PHP SDK

Call the Ideal Postcodes API from PHP 8.3 or later with one typed method per API operation and read-only response objects. The SDK sends requests through the PSR-18 client already in the project, found by `php-http/discovery`, so Guzzle and Symfony HttpClient both work.

```bash
composer require ideal-postcodes/sdk
```

```php
use IdealPostcodes\IdealPostcodes;

$client = IdealPostcodes::client('ak_test');

$lookup = $client->lookup('BR8 7RE');
foreach ($lookup->addresses as $address) {
    echo $address->line1, ', ', $address->postTown, ', ', $address->postcode, PHP_EOL;
}
```

Create one client and reuse it. Each API operation is one method on it, named from its operation ID: `postcodes()`, `addresses()`, `addressCleanse()`, `findAddress()`, `resolveAddress()`, `findPlace()`, `resolvePlace()`, `emailValidation()`, `phoneNumberValidation()`, `keyAvailability()`, `keyDetails()`, `keyUsage()` and so on. Path parameters are positional, then `$body` for operations that take a JSON body, then `$params` for query parameters, in the API's snake_case names. The search text is the `query` key of `$params` (of `$body` for `addressCleanse()`), as in `$client->findAddress(['query' => '9 Malyons Road', 'limit' => 5])`. Responses are read-only objects with camelCase properties, the API's own field names through array access, `toArray()` for the decoded body and `JsonSerializable`.

## Scope

Every API operation has a method, including autocomplete (`findAddress()` then `resolveAddress()`), place search, configs, licensees, email and phone validation. `lookup()` is the one convenience: it turns the 4040 postcode-not-found response into `found`, `addresses` and `suggestions` instead of an exception. The guides cover the common tasks; `references/endpoints/` has one page per method.

## Authentication and errors

Pass the API key to `IdealPostcodes::client()`. Key management (except `keyAvailability()`), licensee and config methods also need a Management Key (`uk_...`) as the second argument, or `Factory::withManagementKey()`. The SDK sends credentials in the `Authorization` header; load the Management Key from a secret store and never ship it to a browser. An HTTP error throws `ApiException` with `getStatusCode()`, the API error `getCode()`, `getMessage()` and the parsed `getBody()`. Network failures throw `TransporterException`, invalid JSON throws `UnserializableResponse`, and a Management Key operation without a key throws `MissingManagementKey` before any request. All extend `IdealPostcodesException`. The SDK never retries: a timed-out lookup may already be charged. See [error handling](./references/errors.md).

## Symfony

`ideal-postcodes/symfony-bundle` configures the client from `config/packages/ideal_postcodes.yaml` and registers the client as an autowirable service, so a controller type-hints `IdealPostcodes\Client`. See the [Symfony page](https://docs.ideal-postcodes.co.uk/docs/sdks/php/symfony).

## Laravel

`ideal-postcodes/laravel` reads `IDPC_API_KEY` and `IDPC_MANAGEMENT_KEY` from `.env`, binds the client in the container, so a controller type-hints `IdealPostcodes\Client`, and adds an `IdealPostcodes\Laravel\Facades\IdealPostcodes` facade with every client method as a static call, such as `IdealPostcodes::lookup('BR8 7RE')`. Package discovery registers both; `php artisan vendor:publish --tag=ideal-postcodes-config` exposes the other options. Laravel 12 and 13. In tests, bind a mock PSR-18 client to `Psr\Http\Client\ClientInterface` before the first request; it covers the facade too. The SDK class shares the facade's short name, so build a client to `swap()` in with the fully qualified `\IdealPostcodes\IdealPostcodes::factory()`. See the [Laravel page](https://docs.ideal-postcodes.co.uk/docs/sdks/php/laravel).

## References

- [Setup](./references/setup.md): client options, HTTP client choice, timeouts and headers
- [Postcode lookup](./references/postcode-lookup.md)
- [UPRN lookup](./references/uprn-lookup.md)
- [Autocomplete](./references/autocomplete.md)
- [Filter and bias](./references/filter-and-bias.md)
- [Address cleanse](./references/address-cleanse.md)
- [Email validation](./references/email-validation.md)
- [Phone validation](./references/phone-validation.md)
- [API keys](./references/keys.md)
- [Licensees](./references/licensees.md)
- [Responses](./references/responses.md): properties, array access, unions and testing with a mock client
- [Error handling](./references/errors.md)
- [Operations](./references/endpoints/)
