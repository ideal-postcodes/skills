# Endpoints

Each API operation is one function. Operations are grouped by resource. Examples use the `ak_test` key and placeholder identifiers; replace them with your own before running.

## Address Search

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`findAddress`](./find-address.md) | `GET /autocomplete/addresses` | API key | Returns address suggestions for a partial address, ordered by relevance. |
| [`resolveAddress`](./resolve-address.md) | `GET /autocomplete/addresses/{address}/gbr` | API key | Returns the complete address for an autocomplete suggestion, identified by its address ID. |

## UK

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`postcodes`](./postcodes.md) | `GET /postcodes/{postcode}` | API key | Returns the complete list of addresses for a postcode. |
| [`addressCleanse`](./address-cleanse.md) | `POST /cleanse/addresses` | API key | Returns the closest match for a freeform address, with match levels for each element. |
| [`addresses`](./addresses.md) | `GET /addresses` | API key | Returns a list of UK addresses matching the query, ordered by relevance score. |

## Keys

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`keyAvailability`](./key-availability.md) | `GET /keys/{key}` | Key in path | Returns whether an API key can be used now, the search contexts it is licensed for and the context that best matches the caller's IP address. |
| [`keyDetails`](./key-details.md) | `GET /keys/{key}/details` | Management Key | Returns private data on a key: remaining lookups, licensed datasets, usage limits, notification settings and the search contexts the key can serve. |
| [`updateKeyDetails`](./update-key-details.md) | `PUT /keys/{key}/details` | Management Key | Updates a key's settings and returns its private details. |
| [`keyUsage`](./key-usage.md) | `GET /keys/{key}/usage` | Management Key | Reports the number of lookups a key consumed over a date range, as a total and a daily breakdown. |
| [`keyLogs`](./key-logs.md) | `GET /keys/{key}/lookups` | Management Key | Returns a CSV of the paid lookups made on a key, with the information recorded against each one. |

## Licensees

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`listLicensees`](./list-licensees.md) | `GET /keys/{key}/licensees` | Management Key | Returns a key's licensees, oldest first, up to 100 per request. |
| [`createLicensee`](./create-licensee.md) | `POST /keys/{key}/licensees` | Management Key | Creates a licensee on a key and returns it with its generated `sl_` key. |
| [`deleteLicensee`](./delete-licensee.md) | `DELETE /keys/{key}/licensees/{licensee}` | Management Key | Cancels a licensee. |
| [`retrieveLicensee`](./retrieve-licensee.md) | `GET /keys/{key}/licensees/{licensee}` | Management Key | Returns a licensee by its `sl_` key. |
| [`updateLicensee`](./update-licensee.md) | `POST /keys/{key}/licensees/{licensee}` | Management Key | Updates a licensee's address, postcode, allowed URLs and daily limit. |
| [`regenerateLicenseeKey`](./regenerate-licensee-key.md) | `POST /keys/{key}/licensees/{licensee}/regenerate-key` | Management Key | Regenerates a licensee's key and returns the licensee with the new key. |

## Configs

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`listConfigs`](./list-configs.md) | `GET /keys/{key}/configs` | Management Key | Returns every configuration stored against a key, oldest first. |
| [`createConfig`](./create-config.md) | `POST /keys/{key}/configs` | Management Key | Creates a named configuration on a key and returns it. |
| [`deleteConfig`](./delete-config.md) | `DELETE /keys/{key}/configs/{config}` | Management Key | Permanently deletes a configuration object. |
| [`retrieveConfig`](./retrieve-config.md) | `GET /keys/{key}/configs/{config}` | Key in path | Returns a configuration by name. |
| [`updateConfig`](./update-config.md) | `POST /keys/{key}/configs/{config}` | Management Key | Replaces a configuration's payload and returns the updated configuration. |

## Emails

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`emailValidation`](./email-validation.md) | `GET /emails` | API key | Validates an email address and reports whether it is deliverable. |

## Phone Numbers

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`phoneNumberValidation`](./phone-number-validation.md) | `GET /phone_numbers` | API key | Validates a phone number and returns its country, its national and international formats and the network it was originally assigned to. |

## Place Search

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`findPlace`](./find-place.md) | `GET /places` | API key | Returns place suggestions for a query, ranked by relevance. |
| [`resolvePlace`](./resolve-place.md) | `GET /places/{place}` | API key | Returns the full place for a place ID taken from a `/places` suggestion. |
