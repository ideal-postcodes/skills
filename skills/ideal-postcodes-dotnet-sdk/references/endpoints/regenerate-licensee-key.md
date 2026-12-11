# `client.RegenerateLicenseeKeyAsync()`

Regenerates a licensee's key and returns the licensee with the new key. The previous key stops working immediately, so update any integration that uses it.

## Endpoint

`POST /keys/{key}/licensees/{licensee}/regenerate-key`

This operation needs a Management Key. Pass it as the second argument to `new IdealPostcodesClient(apiKey, managementKey)`, or set `ManagementKey` in the options; the client sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/setup).

## Signature

```csharp
Task<LicenseeResponse> RegenerateLicenseeKeyAsync(string key, string licensee, CancellationToken cancellationToken = default)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `string` | yes | The API Key. Begins `ak_`. |
| `licensee` | `string` | yes | Uniquely identifies a licensee. |
| `cancellationToken` | `CancellationToken` | no | Cancels the request. |

## Query parameters

_None._

## Response

`LicenseeResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/responses).

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/errors).

## Example

```csharp title="regenerate-licensee-key.cs"
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test", "uk_test");

var response = await client.RegenerateLicenseeKeyAsync("ak_test", "sl_hk71kco54zGSGvF9eXXrvvnMOLLNh");

Console.WriteLine($"New licensee key: {response.Result.Key}");
```
