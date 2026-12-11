# `client.UpdateLicenseeAsync()`

Updates a licensee's address, postcode, allowed URLs and daily limit. Returns the updated licensee. The name is fixed at creation.

## Endpoint

`POST /keys/{key}/licensees/{licensee}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/update-licensee) for this endpoint.

This operation needs a Management Key. Pass it as the second argument to `new IdealPostcodesClient(apiKey, managementKey)`, or set `ManagementKey` in the options; the client sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/setup).

## Signature

```csharp
Task<LicenseeResponse> UpdateLicenseeAsync(string key, string licensee, UpdateLicenseeBody body, CancellationToken cancellationToken = default)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `string` | yes | The API Key. Begins `ak_`. |
| `licensee` | `string` | yes | Uniquely identifies a licensee. |
| `body` | `UpdateLicenseeBody` | yes | The JSON request body. Fields under [Request body](#request-body). |
| `cancellationToken` | `CancellationToken` | no | Cancels the request. |

## Query parameters

_None._

## Request body

Set these on the `body` argument. Each property is the name in PascalCase, such as `PostTown` for `post_town`; required fields are constructor arguments. A property left `null` is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `name` | `string` | no | Licensee individual or organisation name |
| `address` | `string` | no | Licensee's first, second and third line address as well as post town concatenated by commas |
| `postcode` | `string` | no | Licensee's postcode |
| `whitelist` | `IReadOnlyList<string>` | no | A list of allowed URLs. An empty list disables the check. |
| `daily` | `UpdateLicenseeDaily` | no |  |

## Response

`LicenseeResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/responses).

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/errors).

## Example

```csharp title="update-licensee.cs"
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test", "uk_test");

var response = await client.UpdateLicenseeAsync("ak_test", "sl_hk71kco54zGSGvF9eXXrvvnMOLLNh", new UpdateLicenseeBody
{
    Whitelist = ["https://www.example.com"],
});

Console.WriteLine(string.Join(", ", response.Result.Whitelist));
```
