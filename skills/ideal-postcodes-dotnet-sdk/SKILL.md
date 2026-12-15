---
name: ideal-postcodes-dotnet-sdk
description: Use when integrating the Ideal Postcodes .NET SDK (IdealPostcodes on NuGet) from C#. Covers postcode and UPRN lookup, autocomplete, address cleanse, email and phone validation, API keys, licensees, dependency injection and error handling, plus a reference for every API operation.
license: SEE LICENSE IN LICENSE
metadata:
  author: ideal-postcodes
  homepage: https://ideal-postcodes.co.uk
references:
  - setup.md
  - postcode-lookup.md
  - uprn-lookup.md
  - autocomplete.md
  - address-cleanse.md
  - email-validation.md
  - phone-validation.md
  - keys.md
  - licensees.md
  - responses.md
  - errors.md
  - endpoints/
---

# Ideal Postcodes .NET SDK

Call the Ideal Postcodes API from C# with one typed `…Async` method per API operation. Runs on .NET 8 or later, and on .NET Framework 4.6.2 or later through `netstandard2.0`.

```bash
dotnet add package IdealPostcodes
```

```csharp
using IdealPostcodes;

using var client = new IdealPostcodesClient("ak_test");

var lookup = await client.LookupAsync("BR8 7RE");
foreach (var address in lookup.Addresses)
{
    Console.WriteLine($"{address.Line1}, {address.PostTown}, {address.Postcode}");
}
```

Create one client and reuse it; it is thread-safe. Each API operation is one method on it, named from its operation ID: `PostcodesAsync()`, `AddressesAsync()`, `AddressCleanseAsync()`, `FindAddressAsync()`, `ResolveAddressAsync()`, `FindPlaceAsync()`, `ResolvePlaceAsync()`, `EmailValidationAsync()`, `PhoneNumberValidationAsync()`, `KeyAvailabilityAsync()`, `KeyDetailsAsync()`, `KeyUsageAsync()` and so on. Arguments: path parameters as strings, then a `<Operation>Body` for operations with a JSON body, then an optional `<Operation>Params` for query parameters, then a `CancellationToken`. Required fields are constructor arguments, so the search text of `EmailValidationParams`, `PhoneNumberValidationParams` and `AddressCleanseBody` goes in the constructor; everything else is an object initializer in PascalCase, as in `client.FindAddressAsync(new FindAddressParams { Query = "9 Malyons Road", Limit = 5 })`. Responses are classes with PascalCase properties (`line_1` is `Line1`).

## Scope

Every API operation has a method, including autocomplete (`FindAddressAsync()` then `ResolveAddressAsync()`), place search, configs, licensees, email and phone validation. `LookupAsync()` is the one convenience: it turns the 4040 postcode-not-found response into `Found`, `Addresses` and `Suggestions` instead of an exception. The guides cover the common tasks; `references/endpoints/` has one page per method.

## Shapes to know

- A result with more than one form is an interface: autocomplete hits (`UkAddressSuggestion` or `AddressSuggestion`), cleanse (`GbrCleanseMatch` or `GbrCleanseNoMatch`), email (`Email` or `UnknownEmail`), phone (`PhoneNumber` or `InvalidPhoneNumber`). Match with `is`. Fields every form shares, such as a hit's `Id` and `Suggestion`, are on the interface.
- `Address.Native` is the dataset's own record (`PafAddress`, `AbpAddress`, `UspsAddress`, ...), `UnknownNativeRecord` for a dataset the SDK does not know, or `null`.
- Fields with a fixed set of values are `string`, so new API values never throw. Unknown fields land in `AdditionalProperties`.
- `Scalar` holds a value that can be more than one JSON type; read it with `AsString()` or `TryGetInt64()`. In update bodies, a `Scalar?` left unset is not sent and `Scalar.Null` sends `null` to clear the setting.
- Boolean-like query flags are strings: `RemoveOrganisation = "true"`, `CurrentCarrier = "true"`.

## Authentication and errors

Pass the API key to the constructor. Key management (except `KeyAvailabilityAsync()`), licensee and config methods also need a Management Key (`uk_...`) as the second argument, or `IdealPostcodesOptions.ManagementKey`. The SDK sends credentials in the `Authorization` header; load the Management Key from configuration or a secret store and never ship it to a browser. An HTTP error throws `ApiException` with `StatusCode`, the API error `Code` (such as 4040), `Message` and the raw `Body`. A body the SDK cannot read throws `UnserializableResponseException`, and a Management Key operation without a key throws `MissingManagementKeyException` before any request; all derive from `IdealPostcodesException`. Network failures throw `HttpRequestException` and timeouts `TaskCanceledException`. The SDK never retries: a timed-out lookup may already be charged. See [error handling](./references/errors.md).

## ASP.NET Core

Register the options and a typed client, then inject `IIdealPostcodesClient` (also the type to mock in tests):

```csharp
builder.Services.AddSingleton(new IdealPostcodesOptions { ApiKey = builder.Configuration["IdealPostcodes:ApiKey"]! });
builder.Services.AddHttpClient<IIdealPostcodesClient, IdealPostcodesClient>();
```

Call the SDK from your server only; have the browser call an endpoint of yours, and pass `HttpContext.RequestAborted` as the cancellation token. See [setup](./references/setup.md).

## References

- [Setup](./references/setup.md): constructors, options, your own `HttpClient`, `IHttpClientFactory`, timeouts and cancellation
- [Postcode lookup](./references/postcode-lookup.md)
- [UPRN lookup](./references/uprn-lookup.md)
- [Autocomplete](./references/autocomplete.md)
- [Address cleanse](./references/address-cleanse.md)
- [Email validation](./references/email-validation.md)
- [Phone validation](./references/phone-validation.md)
- [API keys](./references/keys.md)
- [Licensees](./references/licensees.md)
- [Responses](./references/responses.md): interfaces and pattern matching, `Scalar`, `AdditionalProperties`, native records
- [Error handling](./references/errors.md)
- [Operations](./references/endpoints/index.md)
