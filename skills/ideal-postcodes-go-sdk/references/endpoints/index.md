# Endpoints

Each API operation is one method on the client, named from its operation ID and grouped here by API area. Examples use the `ak_test` key and placeholder identifiers; replace them with your own before running.

## Address Search

- [`FindAddress()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/find-address): Returns address suggestions for a partial address, ordered by relevance.
- [`ResolveAddress()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/resolve-address): Returns the complete address for an autocomplete suggestion, identified by its address ID.

## UK

- [`Postcodes()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/postcodes): Returns the complete list of addresses for a postcode.
- [`AddressCleanse()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/address-cleanse): Returns the closest matching address for a freeform address input, with Match Level indicators describing how closely each element of the suggested address matches the input.
- [`Addresses()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/addresses): Returns a list of UK addresses matching the query, ordered by relevance score.

## Keys

- [`KeyAvailability()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/key-availability): Returns public information on an API Key: whether it can be used right now (`available`), the search contexts the key is licensed for (`contexts`) and the context that best matches the caller's IP address (`context`).
- [`KeyDetails()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/key-details): Returns private data on a key: remaining lookups, licensed datasets, usage limits, notification settings and the search contexts the key can serve.
- [`UpdateKeyDetails()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/update-key-details): Updates a key's settings and returns its private details.
- [`KeyUsage()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/key-usage): Reports the number of lookups a key consumed over a date range, as a total and a daily breakdown.
- [`KeyLogs()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/key-logs): Returns a CSV of the paid lookups made on a key, with the information recorded against each one.

## Licensees

- [`ListLicensees()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/list-licensees): Returns a key's licensees, oldest first, up to 100 per request.
- [`CreateLicensee()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/create-licensee): Creates a licensee on a key and returns it with its generated `sl_` key.
- [`RetrieveLicensee()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/retrieve-licensee): Returns a licensee by its `sl_` key.
- [`DeleteLicensee()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/delete-licensee): Cancels a licensee.
- [`UpdateLicensee()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/update-licensee): Updates a licensee's address, postcode, allowed URLs and daily limit.
- [`RegenerateLicenseeKey()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/regenerate-licensee-key): Regenerates a licensee's key and returns the licensee with the new key.

## Configs

- [`ListConfigs()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/list-configs): Returns every configuration stored against a key, oldest first.
- [`CreateConfig()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/create-config): Creates a named configuration on a key and returns it.
- [`RetrieveConfig()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/retrieve-config): Returns a configuration by name.
- [`DeleteConfig()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/delete-config): Permanently deletes a configuration object.
- [`UpdateConfig()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/update-config): Replaces a configuration's payload and returns the updated configuration.

## Emails

- [`EmailValidation()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/email-validation): Validates an email address and reports whether it is deliverable.

## Phone Numbers

- [`PhoneNumberValidation()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/phone-number-validation): Validates a phone number and returns its country, its national and international formats, and the network it was originally assigned to.

## Place Search

- [`FindPlace()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/find-place): Returns place suggestions for a query, ranked by relevance.
- [`ResolvePlace()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/resolve-place): Returns the full place for a place ID taken from a `/places` suggestion.
