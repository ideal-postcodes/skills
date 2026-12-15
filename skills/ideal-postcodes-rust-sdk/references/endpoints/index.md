# Endpoints

Each API operation is one method on the client, named from its operation ID and grouped here by API area. Examples use the `ak_test` key and placeholder identifiers; replace them with your own before running.

## Address Search

- [`find_address()`](./find-address.md): Returns address suggestions for a partial address, ordered by relevance.
- [`resolve_address()`](./resolve-address.md): Returns the complete address for an autocomplete suggestion, identified by its address ID.

## UK

- [`postcodes()`](./postcodes.md): Returns the complete list of addresses for a postcode.
- [`address_cleanse()`](./address-cleanse.md): Returns the closest match for a freeform address, with match levels for each element.
- [`addresses()`](./addresses.md): Returns a list of UK addresses matching the query, ordered by relevance score.

## Keys

- [`key_availability()`](./key-availability.md): Returns whether an API key can be used now, the search contexts it is licensed for and the context that best matches the caller's IP address.
- [`key_details()`](./key-details.md): Returns private data on a key: remaining lookups, licensed datasets, usage limits, notification settings and the search contexts the key can serve.
- [`update_key_details()`](./update-key-details.md): Updates a key's settings and returns its private details.
- [`key_usage()`](./key-usage.md): Reports the number of lookups a key consumed over a date range, as a total and a daily breakdown.
- [`key_logs()`](./key-logs.md): Returns a CSV of the paid lookups made on a key, with the information recorded against each one.

## Licensees

- [`list_licensees()`](./list-licensees.md): Returns a key's licensees, oldest first, up to 100 per request.
- [`create_licensee()`](./create-licensee.md): Creates a licensee on a key and returns it with its generated `sl_` key.
- [`retrieve_licensee()`](./retrieve-licensee.md): Returns a licensee by its `sl_` key.
- [`delete_licensee()`](./delete-licensee.md): Cancels a licensee.
- [`update_licensee()`](./update-licensee.md): Updates a licensee's address, postcode, allowed URLs and daily limit.
- [`regenerate_licensee_key()`](./regenerate-licensee-key.md): Regenerates a licensee's key and returns the licensee with the new key.

## Configs

- [`list_configs()`](./list-configs.md): Returns every configuration stored against a key, oldest first.
- [`create_config()`](./create-config.md): Creates a named configuration on a key and returns it.
- [`retrieve_config()`](./retrieve-config.md): Returns a configuration by name.
- [`delete_config()`](./delete-config.md): Permanently deletes a configuration object.
- [`update_config()`](./update-config.md): Replaces a configuration's payload and returns the updated configuration.

## Emails

- [`email_validation()`](./email-validation.md): Validates an email address and reports whether it is deliverable.

## Phone Numbers

- [`phone_number_validation()`](./phone-number-validation.md): Validates a phone number and returns its country, its national and international formats and the network it was originally assigned to.

## Place Search

- [`find_place()`](./find-place.md): Returns place suggestions for a query, ranked by relevance.
- [`resolve_place()`](./resolve-place.md): Returns the full place for a place ID taken from a `/places` suggestion.
