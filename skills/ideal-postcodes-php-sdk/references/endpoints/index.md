# Endpoints

Each API operation is one method on the client, named from its operation ID and grouped here by API area. Examples use the `ak_test` key and placeholder identifiers; replace them with your own before running.

## Address Search

- [`findAddress()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/find-address): Returns address suggestions for a partial address, ordered by relevance.
- [`resolveAddress()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/resolve-address): Returns the complete address for an autocomplete suggestion, identified by its address ID.

## UK

- [`postcodes()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/postcodes): Returns the complete list of addresses for a postcode.
- [`addressCleanse()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/address-cleanse): Returns the closest matching address for a freeform address input, with Match Level indicators describing how closely each element of the suggested address matches the input.
- [`addresses()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/addresses): Returns a list of UK addresses matching the query, ordered by relevance score.

## Keys

- [`keyAvailability()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/key-availability): Returns public information on an API Key: whether it can be used right now (`available`), the search contexts the key is licensed for (`contexts`) and the context that best matches the caller's IP address (`context`).
- [`keyDetails()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/key-details): Returns private data on a key: remaining lookups, licensed datasets, usage limits, notification settings and the search contexts the key can serve.
- [`updateKeyDetails()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/update-key-details): Updates a key's settings and returns its private details.
- [`keyUsage()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/key-usage): Reports the number of lookups a key consumed over a date range, as a total and a daily breakdown.
- [`keyLogs()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/key-logs): Returns a CSV of the paid lookups made on a key, with the information recorded against each one.

## Licensees

- [`listLicensees()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/list-licensees): Returns a key's licensees, oldest first, up to 100 per request.
- [`createLicensee()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/create-licensee): Creates a licensee on a key and returns it with its generated `sl_` key.
- [`retrieveLicensee()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/retrieve-licensee): Returns a licensee by its `sl_` key.
- [`deleteLicensee()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/delete-licensee): Cancels a licensee.
- [`updateLicensee()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/update-licensee): Updates a licensee's address, postcode, allowed URLs and daily limit.
- [`regenerateLicenseeKey()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/regenerate-licensee-key): Regenerates a licensee's key and returns the licensee with the new key.

## Configs

- [`listConfigs()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/list-configs): Returns every configuration stored against a key, oldest first.
- [`createConfig()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/create-config): Creates a named configuration on a key and returns it.
- [`retrieveConfig()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/retrieve-config): Returns a configuration by name.
- [`deleteConfig()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/delete-config): Permanently deletes a configuration object.
- [`updateConfig()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/update-config): Replaces a configuration's payload and returns the updated configuration.

## Emails

- [`emailValidation()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/email-validation): Validates an email address and reports whether it is deliverable.

## Phone Numbers

- [`phoneNumberValidation()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/phone-number-validation): Validates a phone number and returns its country, its national and international formats, and the network it was originally assigned to.

## Place Search

- [`findPlace()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/find-place): Returns place suggestions for a query, ranked by relevance.
- [`resolvePlace()`](https://docs.ideal-postcodes.co.uk/docs/sdks/php/endpoints/resolve-place): Returns the full place for a place ID taken from a `/places` suggestion.
