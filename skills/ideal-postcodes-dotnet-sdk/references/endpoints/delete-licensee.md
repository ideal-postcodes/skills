# `client.DeleteLicenseeAsync()`

Cancels a licensee. Its key stops working and it drops out of the licensee list. Contact us to reverse it.

## Endpoint

`DELETE /keys/{key}/licensees/{licensee}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/delete-licensee) for this endpoint.

This operation needs a Management Key. Pass it as the second argument to `new IdealPostcodesClient(apiKey, managementKey)`, or set `ManagementKey` in the options; the client sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/setup).

## Signature

```csharp
Task<DeleteLicenseeResponse> DeleteLicenseeAsync(string key, string licensee, CancellationToken cancellationToken = default)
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

`DeleteLicenseeResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/responses).

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/errors).

## Example

```csharp title="delete-licensee.cs"
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test", "uk_test");

var response = await client.DeleteLicenseeAsync("ak_test", "sl_hk71kco54zGSGvF9eXXrvvnMOLLNh");

Console.WriteLine($"Deleted: {response.Result.Deleted}");
```
