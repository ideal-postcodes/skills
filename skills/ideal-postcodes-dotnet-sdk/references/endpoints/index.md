# Endpoints

Each API operation is one method on the client, named from its operation ID and grouped here by API area. Examples use the `ak_test` key and placeholder identifiers; replace them with your own before running.

## Address Search

- [`FindAddressAsync()`](./find-address.md): Returns address suggestions for a partial address, ordered by relevance.
- [`ResolveAddressAsync()`](./resolve-address.md): Returns the complete address for an autocomplete suggestion, identified by its address ID.

## UK

- [`PostcodesAsync()`](./postcodes.md): Returns the complete list of addresses for a postcode.
- [`AddressCleanseAsync()`](./address-cleanse.md): Returns the closest match for a freeform address, with match levels for each element.
- [`AddressesAsync()`](./addresses.md): Returns a list of UK addresses matching the query, ordered by relevance score.

## Keys

- [`KeyAvailabilityAsync()`](./key-availability.md): Returns whether an API key can be used now, the search contexts it is licensed for and the context that best matches the caller's IP address.
- [`KeyDetailsAsync()`](./key-details.md): Returns private data on a key: remaining lookups, licensed datasets, usage limits, notification settings and the search contexts the key can serve.
- [`UpdateKeyDetailsAsync()`](./update-key-details.md): Updates a key's settings and returns its private details.
- [`KeyUsageAsync()`](./key-usage.md): Reports the number of lookups a key consumed over a date range, as a total and a daily breakdown.
- [`KeyLogsAsync()`](./key-logs.md): Returns a CSV of the paid lookups made on a key, with the information recorded against each one.

## Licensees

- [`ListLicenseesAsync()`](./list-licensees.md): Returns a key's licensees, oldest first, up to 100 per request.
- [`CreateLicenseeAsync()`](./create-licensee.md): Creates a licensee on a key and returns it with its generated `sl_` key.
- [`RetrieveLicenseeAsync()`](./retrieve-licensee.md): Returns a licensee by its `sl_` key.
- [`DeleteLicenseeAsync()`](./delete-licensee.md): Cancels a licensee.
- [`UpdateLicenseeAsync()`](./update-licensee.md): Updates a licensee's address, postcode, allowed URLs and daily limit.
- [`RegenerateLicenseeKeyAsync()`](./regenerate-licensee-key.md): Regenerates a licensee's key and returns the licensee with the new key.

## Configs

- [`ListConfigsAsync()`](./list-configs.md): Returns every configuration stored against a key, oldest first.
- [`CreateConfigAsync()`](./create-config.md): Creates a named configuration on a key and returns it.
- [`RetrieveConfigAsync()`](./retrieve-config.md): Returns a configuration by name.
- [`DeleteConfigAsync()`](./delete-config.md): Permanently deletes a configuration object.
- [`UpdateConfigAsync()`](./update-config.md): Replaces a configuration's payload and returns the updated configuration.

## Emails

- [`EmailValidationAsync()`](./email-validation.md): Validates an email address and reports whether it is deliverable.

## Phone Numbers

- [`PhoneNumberValidationAsync()`](./phone-number-validation.md): Validates a phone number and returns its country, its national and international formats and the network it was originally assigned to.

## Place Search

- [`FindPlaceAsync()`](./find-place.md): Returns place suggestions for a query, ranked by relevance.
- [`ResolvePlaceAsync()`](./resolve-place.md): Returns the full place for a place ID taken from a `/places` suggestion.
