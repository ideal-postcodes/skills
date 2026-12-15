# `client.FindPlaceAsync()`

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

```csharp
Task<PlaceResponse> FindPlaceAsync(FindPlaceParams? query = null, CancellationToken cancellationToken = default)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `FindPlaceParams` | no | Query parameters. Fields under [Query parameters](#query-parameters). |
| `cancellationToken` | `CancellationToken` | no | Cancels the request. |

## Query parameters

Set these on the `query` argument. Each property is the name in PascalCase, such as `PostTown` for `post_town`; required fields are constructor arguments.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `string` | no | Specifies the place to query. `q` is accepted as an alias. |
| `country_iso` | `string` | no | Filter by country ISO code. Uses 3-letter country code (ISO 3166-1) standard. |
| `bias_country_iso` | `string` | no | Boost addresses in the given country, as a 3-letter ISO 3166-1 code. Bias by multiple countries with a comma-separated list, e.g. `GBR,IRL`. |
| `bias_lonlat` | `string` | no | Bias search to a geospatial circle determined by an origin and radius in metres. Max radius is `50000`. Uses the format bias_lonlat=[longitude],[latitude],[radius in metres]. Only one geospatial bias may be provided. |
| `bias_ip` | `string` | no | Biases search based on approximate geolocation of IP address. |

## Response

`PlaceResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](../responses.md).

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](../errors.md).

## Example

```csharp title="find-place.cs"
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test");

var response = await client.FindPlaceAsync(new FindPlaceParams { Query = "Strumpshaw", CountryIso = "GBR" });

foreach (var place in response.Result.Hits)
{
    Console.WriteLine($"{place.Id}: {place.DescriptiveName}");
}
```
