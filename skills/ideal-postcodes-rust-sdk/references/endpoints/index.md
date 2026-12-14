# Endpoints

Each API operation is one method on the client, named from its operation ID and grouped here by API area. Examples use the `ak_test` key and placeholder identifiers; replace them with your own before running.

## Address Search

- [`find_address()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/find-address): Returns address suggestions for a partial address, ordered by relevance.
- [`resolve_address()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/resolve-address): Returns the complete address for an autocomplete suggestion, identified by its address ID.

## UK

- [`postcodes()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/postcodes): Returns the complete list of addresses for a postcode.
- [`address_cleanse()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/address-cleanse): Returns the closest matching address for a freeform address input, with Match Level indicators describing how closely each element of the suggested address matches the input.
- [`addresses()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/addresses): Returns a list of UK addresses matching the query, ordered by relevance score.

## Keys

- [`key_availability()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/key-availability): Returns public information on an API Key: whether it can be used right now (`available`), the search contexts the key is licensed for (`contexts`) and the context that best matches the caller's IP address (`context`).
- [`key_details()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/key-details): Returns private data on a key: remaining lookups, licensed datasets, usage limits, notification settings and the search contexts the key can serve.
- [`update_key_details()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/update-key-details): Updates a key's settings and returns its private details.
- [`key_usage()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/key-usage): Reports the number of lookups a key consumed over a date range, as a total and a daily breakdown.
- [`key_logs()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/key-logs): Returns a CSV of the paid lookups made on a key, with the information recorded against each one.

## Licensees

- [`list_licensees()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/list-licensees): Returns a key's licensees, oldest first, up to 100 per request.
- [`create_licensee()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/create-licensee): Creates a licensee on a key and returns it with its generated `sl_` key.
- [`retrieve_licensee()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/retrieve-licensee): Returns a licensee by its `sl_` key.
- [`delete_licensee()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/delete-licensee): Cancels a licensee.
- [`update_licensee()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/update-licensee): Updates a licensee's address, postcode, allowed URLs and daily limit.
- [`regenerate_licensee_key()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/regenerate-licensee-key): Regenerates a licensee's key and returns the licensee with the new key.

## Configs

- [`list_configs()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/list-configs): Returns every configuration stored against a key, oldest first.
- [`create_config()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/create-config): Creates a named configuration on a key and returns it.
- [`retrieve_config()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/retrieve-config): Returns a configuration by name.
- [`delete_config()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/delete-config): Permanently deletes a configuration object.
- [`update_config()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/update-config): Replaces a configuration's payload and returns the updated configuration.

## Emails

- [`email_validation()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/email-validation): Validates an email address and reports whether it is deliverable.

## Phone Numbers

- [`phone_number_validation()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/phone-number-validation): Validates a phone number and returns its country, its national and international formats, and the network it was originally assigned to.

## Place Search

- [`find_place()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/find-place): Returns place suggestions for a query, ranked by relevance.
- [`resolve_place()`](https://docs.ideal-postcodes.co.uk/docs/sdks/rust/endpoints/resolve-place): Returns the full place for a place ID taken from a `/places` suggestion.
