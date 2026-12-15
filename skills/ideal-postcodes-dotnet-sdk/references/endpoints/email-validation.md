# `client.EmailValidationAsync()`

Validates an email address and reports whether it is deliverable.

Requires an API key licensed for email validation. A query over 320 characters is rejected.

A validated address decrements your lookup balance. An address the API cannot check returns `unknown` and costs no lookup. An address whose domain does not resolve, or publishes no MX records, returns `not_deliverable` and also costs no lookup. Only those two domain failures populate `suggestions`. Every other response returns an empty list.

Use `test@iddqd.org` to test your integration. It always returns the same `deliverable` response, costs no lookup and works on a key without email validation. The query is matched ignoring case and surrounding whitespace.

## Endpoint

`GET /emails`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/email-validation) for this endpoint.

## Signature

```csharp
Task<EmailResponse> EmailValidationAsync(EmailValidationParams query, CancellationToken cancellationToken = default)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `EmailValidationParams` | yes | Query parameters. Fields under [Query parameters](#query-parameters). |
| `cancellationToken` | `CancellationToken` | no | Cancels the request. |

## Query parameters

Set these on the `query` argument. Each property is the name in PascalCase, such as `PostTown` for `post_town`; required fields are constructor arguments.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `string` | yes | Specifies the email address to validate |
| `tags` | `string` | no | A comma-separated list of tags to record against the lookups this request charges, such as the page or form it came from. |

## Response

`EmailResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](../responses.md).

## Result fields

`result` holds these fields, named as the API sends them.

| Name | Description |
| ---- | ----------- |
| `result` | `not_deliverable` when the address was found not to accept email, otherwise `deliverable`. Agrees with `deliverable`. One of `deliverable`, `not_deliverable`, `unknown`. |
| `deliverable` | Returns `true` if the email can be delivered. |
| `disposable` | Returns `true` if email comes from a disposable email service like temp-mail. |
| `free` | Returns `true` if the email originates from a free service like Outlook or Gmail. |
| `role` | Returns `true` if the address belongs to a role rather than a person, such as `admin`, `support` or `postmaster`. |
| `catchall` | Returns `true` if this domain accepts all emails regardless of username. |
| `suggestions` | Returns an array of suggested email addresses if the email address is not deliverable. The suggested emails are not validated. |

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](../errors.md).

## Example

```csharp title="email-validation.cs"
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test");

var response = await client.EmailValidationAsync(new EmailValidationParams("support@ideal-postcodes.co.uk"));

if (response.Result is Email result)
{
    Console.WriteLine(result.Result);
    Console.WriteLine($"Deliverable: {result.Deliverable}");
    Console.WriteLine($"Disposable: {result.Disposable}");
}
else
{
    Console.WriteLine("Deliverability unknown");
}
```
