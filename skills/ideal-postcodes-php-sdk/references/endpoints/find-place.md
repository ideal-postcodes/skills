# `$client->findPlace()`

Returns place suggestions for a query, ranked by relevance. Places cover countries, administrative areas at every level (such as states, counties and districts), capitals and towns that are the seat of an administrative area. Other towns and villages are not covered, nor are districts within a town or city: a county seat matches, a district inside it does not. Historical places are excluded.

## Implementing place autocomplete

Retrieving a full place takes two requests:

1. Fetch suggestions from `/places`
2. Fetch the place using the `id` on a suggestion

A query returns at most 10 suggestions. An empty query returns an empty result set. Show users the `descriptive_name`. The API drops suggestions that share one, so each name in a response identifies a single place.

## Rate limiting and cost

The rate limit is 3,000 requests per 5 minutes.

`/places` does not decrement your lookup balance, but resolving a suggestion to a full place does. We rate limit and then suspend integrations that repeatedly call `/places` without resolving.

## Endpoint

`GET /places`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/find-place) for this endpoint.

## Signature

```php
public function findPlace(array $params = []): PlaceResponse
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `$params` | `array` | no | Query parameters. Keys under [Query parameters](#query-parameters). |

## Query parameters

Pass these as keys of `$params`.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `string` | no | Specifies the place to query. `q` is accepted as an alias. |
| `country_iso` | `string\|list<string>` | no | Filter by country ISO code. Uses 3-letter country code (ISO 3166-1) standard. |
| `bias_country_iso` | `string\|list<string>` | no | Boost addresses in the given country, as a 3-letter ISO 3166-1 code. Bias by multiple countries with a comma-separated list, e.g. `GBR,IRL`. |
| `bias_lonlat` | `string` | no | Bias search to a geospatial circle determined by an origin and radius in metres. Max radius is `50000`. Uses the format bias_lonlat=[longitude],[latitude],[radius in metres]. Only one geospatial bias may be provided. |
| `bias_ip` | `'true'` | no | Biases search based on approximate geolocation of IP address. |

## Response

`IdealPostcodes\Responses\PlaceResponse`. Read fields as properties, such as `$response->result`, or as an array with the API's field names. `toArray()` returns the decoded body.

## Errors

An HTTP error throws `ApiException` with the HTTP status, the API error code from `getCode()` and the decoded body. A transport failure throws `TransporterException`. See [error handling](../errors.md).

## Example

```php title="find-place.php"
<?php

declare(strict_types=1);

use IdealPostcodes\IdealPostcodes;

require 'vendor/autoload.php';

$client = IdealPostcodes::client('ak_test');

$response = $client->findPlace(['query' => 'Strumpshaw', 'country_iso' => 'GBR']);

foreach ($response->result->hits as $place) {
    echo $place->id, ': ', $place->descriptiveName, PHP_EOL;
}
```
