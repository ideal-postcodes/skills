# `client.KeyUsageAsync()`

Reports the number of lookups a key consumed over a date range, as a total and a daily breakdown.

The range defaults to the last 21 days. `start` and `end` take UNIX timestamps in milliseconds, and `end` defaults to the current time. The maximum range is 90 days.

Query at most three tags at once.

## Endpoint

`GET /keys/{key}/usage`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/key-usage) for this endpoint.

This operation needs a Management Key. Pass it as the second argument to `new IdealPostcodesClient(apiKey, managementKey)`, or set `ManagementKey` in the options; the client sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/setup).

## Signature

```csharp
Task<ApiKeyUsageResponse> KeyUsageAsync(string key, KeyUsageParams? query = null, CancellationToken cancellationToken = default)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `string` | yes | The API Key. Begins `ak_`. |
| `query` | `KeyUsageParams` | no | Query parameters. Fields under [Query parameters](#query-parameters). |
| `cancellationToken` | `CancellationToken` | no | Cancels the request. |

## Query parameters

Set these on the `query` argument. Each property is the name in PascalCase, such as `PostTown` for `post_town`; required fields are constructor arguments.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `start` | `long` | no | A start date/time in the form of a UNIX Timestamp in milliseconds. E.g. `1418556452651` |
| `end` | `long` | no | An end date/time in the form of a UNIX Timestamp in milliseconds. E.g.  `1418556477882` |
| `tags` | `string` | no | A comma separated list of tags to query over. |
| `licensee` | `string` | no | Uniquely identifies a licensee. |

## Response

`ApiKeyUsageResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/responses).

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/errors).

## Example

```csharp title="key-usage.cs"
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test", "uk_test");

var response = await client.KeyUsageAsync("ak_test", new KeyUsageParams
{
    Start = DateTimeOffset.UtcNow.AddDays(-7).ToUnixTimeMilliseconds(),
    End = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds(),
});

foreach (var day in response.Result.DailyCount)
{
    Console.WriteLine($"{day.Date}: {day.Count}");
}

Console.WriteLine($"Total: {response.Result.Total}");
```
