# Endpoints

Each API operation is one method on the client, named from its operation ID and grouped here by API area. Examples use the `ak_test` key and placeholder identifiers; replace them with your own before running.

## Address Search

- [`FindAddressAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/find-address): Returns address suggestions for a partial address, ordered by relevance.
- [`ResolveAddressAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/resolve-address): Returns the complete address for an autocomplete suggestion, identified by its address ID.

## UK

- [`PostcodesAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/postcodes): Returns the complete list of addresses for a postcode.
- [`AddressCleanseAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/address-cleanse): Returns the closest matching address for a freeform address input, with Match Level indicators describing how closely each element of the suggested address matches the input.
- [`AddressesAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/addresses): Returns a list of UK addresses matching the query, ordered by relevance score.

## Keys

- [`KeyAvailabilityAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/key-availability): Returns public information on an API Key: whether it can be used right now (`available`), the search contexts the key is licensed for (`contexts`) and the context that best matches the caller's IP address (`context`).
- [`KeyDetailsAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/key-details): Returns private data on a key: remaining lookups, licensed datasets, usage limits, notification settings and the search contexts the key can serve.
- [`UpdateKeyDetailsAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/update-key-details): Updates a key's settings and returns its private details.
- [`KeyUsageAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/key-usage): Reports the number of lookups a key consumed over a date range, as a total and a daily breakdown.
- [`KeyLogsAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/key-logs): Returns a CSV of the paid lookups made on a key, with the information recorded against each one.

## Licensees

- [`ListLicenseesAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/list-licensees): Returns a key's licensees, oldest first, up to 100 per request.
- [`CreateLicenseeAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/create-licensee): Creates a licensee on a key and returns it with its generated `sl_` key.
- [`RetrieveLicenseeAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/retrieve-licensee): Returns a licensee by its `sl_` key.
- [`DeleteLicenseeAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/delete-licensee): Cancels a licensee.
- [`UpdateLicenseeAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/update-licensee): Updates a licensee's address, postcode, allowed URLs and daily limit.
- [`RegenerateLicenseeKeyAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/regenerate-licensee-key): Regenerates a licensee's key and returns the licensee with the new key.

## Configs

- [`ListConfigsAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/list-configs): Returns every configuration stored against a key, oldest first.
- [`CreateConfigAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/create-config): Creates a named configuration on a key and returns it.
- [`RetrieveConfigAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/retrieve-config): Returns a configuration by name.
- [`DeleteConfigAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/delete-config): Permanently deletes a configuration object.
- [`UpdateConfigAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/update-config): Replaces a configuration's payload and returns the updated configuration.

## Emails

- [`EmailValidationAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/email-validation): Validates an email address and reports whether it is deliverable.

## Phone Numbers

- [`PhoneNumberValidationAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/phone-number-validation): Validates a phone number and returns its country, its national and international formats, and the network it was originally assigned to.

## Place Search

- [`FindPlaceAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/find-place): Returns place suggestions for a query, ranked by relevance.
- [`ResolvePlaceAsync()`](https://docs.ideal-postcodes.co.uk/docs/sdks/dotnet/endpoints/resolve-place): Returns the full place for a place ID taken from a `/places` suggestion.
