# `client.PhoneNumberValidationAsync()`

Validates a phone number and returns its country, its national and international formats and the network it was originally assigned to.

Requires an API key licensed for phone validation.

Every query other than the test numbers below decrements your lookup balance, including a number that fails to parse and a number reported as invalid.

Use a test number to test your integration. Each always returns the same response, costs no lookup and works on a key without phone validation.

| Test number | Response |
| --- | --- |
| `+447700900000` | A valid UK mobile number |
| `+12025550100` | A valid US mobile number |

Any format of a test number is accepted, such as `447700900000`, `00447700900000` or `+1 (202) 555-0100`. In a URL, encode the `+` as `%2B`.

## Endpoint

`GET /phone_numbers`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/phone-number-validation) for this endpoint.

## Signature

```csharp
Task<PhoneNumberResponse> PhoneNumberValidationAsync(PhoneNumberValidationParams query, CancellationToken cancellationToken = default)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `PhoneNumberValidationParams` | yes | Query parameters. Fields under [Query parameters](#query-parameters). |
| `cancellationToken` | `CancellationToken` | no | Cancels the request. |

## Query parameters

Set these on the `query` argument. Each property is the name in PascalCase, such as `PostTown` for `post_town`; required fields are constructor arguments.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `string` | yes | Specifies the phone number to validate. Phone number must include a country code in an acceptable format. For instance, UK phone numbers should be prefixed with `+44`, `44` or `0044`. |
| `current_carrier` | `string` | no | When set to `true`, the API retrieves and populates the current network of the phone number. |
| `tags` | `string` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |

## Response

`PhoneNumberResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](../responses.md).

## Result fields

`result` holds these fields, named as the API sends them.

| Name | Description |
| ---- | ----------- |
| `valid` | `true`: the number is a valid phone number, described by the other fields. One of `true`, `false`. |
| `national_format` | Phone number formatted to local standard. |
| `international_format` | Phone number formatted to international standard. |
| `iso_country` | Country code in 3-letter ISO format. |
| `iso_country_2` | Country code in 2-letter ISO format. |
| `country` | Full country name. |
| `current_carrier` | Representation of current phone carrier information like network code, name, country, network type. |
| `original_carrier` | Representation of original phone carrier information like network code, name, country, network type. |

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](../errors.md).

## Example

```csharp title="phone-number-validation.cs"
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test");

var response = await client.PhoneNumberValidationAsync(new PhoneNumberValidationParams("+44 20 7112 8019"));

if (response.Result is PhoneNumber result)
{
    Console.WriteLine($"{result.InternationalFormat} ({result.Country})");
}
else
{
    Console.WriteLine("Invalid phone number");
}
```
