# `client.ResolvePlaceAsync()`

Returns the full place for a place ID taken from a `/places` suggestion.

On top of the fields carried by the suggestion, the response adds coordinates, language and the underlying dataset record.

Each request decrements your lookup balance. An unknown ID returns `404`.

## Endpoint

`GET /places/{place}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/resolve-place) for this endpoint.

## Signature

```csharp
Task<ResolvePlaceResponse> ResolvePlaceAsync(string place, ResolvePlaceParams? query = null, CancellationToken cancellationToken = default)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `place` | `string` | yes | ID of place suggestion |
| `query` | `ResolvePlaceParams` | no | Query parameters. Fields under [Query parameters](#query-parameters). |
| `cancellationToken` | `CancellationToken` | no | Cancels the request. |

## Query parameters

Set these on the `query` argument. Each property is the name in PascalCase, such as `PostTown` for `post_town`; required fields are constructor arguments.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `tags` | `string` | no | A comma separated list of tags to query over. |

## Response

`ResolvePlaceResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/responses).

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/errors).

## Example

```csharp title="resolve-place.cs"
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test");

var response = await client.ResolvePlaceAsync("geonames_7296662");

var place = response.Result;

Console.WriteLine($"{place.DescriptiveName} ({place.CountryIso})");
Console.WriteLine($"{place.Latitude}, {place.Longitude}");
```
