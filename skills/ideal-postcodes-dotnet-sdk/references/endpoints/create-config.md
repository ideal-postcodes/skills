# `client.CreateConfigAsync()`

Creates a named configuration on a key and returns it.

## Endpoint

`POST /keys/{key}/configs`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/create-config) for this endpoint.

This operation needs a Management Key. Pass it as the second argument to `new IdealPostcodesClient(apiKey, managementKey)`, or set `ManagementKey` in the options; the client sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/setup).

## Signature

```csharp
Task<ConfigResponse> CreateConfigAsync(string key, CreateConfigBody body, CancellationToken cancellationToken = default)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `string` | yes | The API Key. Begins `ak_`. |
| `body` | `CreateConfigBody` | yes | The JSON request body. Fields under [Request Body](#request-body). |
| `cancellationToken` | `CancellationToken` | no | Cancels the request. |

## Query Parameters

_None._

## Request Body

Set these on the `body` argument. Each property is the name in PascalCase, such as `PostTown` for `post_town`; required fields are constructor arguments. A property left `null` is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `name` | `string` | yes | A unique name to identify the configuration payload |
| `payload` | `string` | yes | A serialised payload of up to `65536` characters |

## Response

`ConfigResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/responses).

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/errors).

## Example

```csharp title="create-config.cs"
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test", "uk_test");

var response = await client.CreateConfigAsync("ak_test", new CreateConfigBody(
    name: "woocommerce",
    payload: """{"removeOrganisation":false}"""));

Console.WriteLine($"{response.Result.Name} created {response.Result.CreatedAt}");
```
