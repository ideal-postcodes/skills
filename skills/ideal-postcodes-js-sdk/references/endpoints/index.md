# Endpoints

Each API operation is one function. Operations are grouped by resource. Examples use the `ak_test` key and placeholder identifiers; replace them with your own before running.

## Address Search

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`findAddress`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/find-address) | `GET /autocomplete/addresses` | API key | Returns address suggestions for a partial address, ordered by relevance. |
| [`resolveAddress`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/resolve-address) | `GET /autocomplete/addresses/{address}/gbr` | API key | Returns the complete address for an autocomplete suggestion, identified by its address ID. |

## UK

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`postcodes`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/postcodes) | `GET /postcodes/{postcode}` | API key | Returns the complete list of addresses for a postcode. |
| [`addressCleanse`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/address-cleanse) | `POST /cleanse/addresses` | API key | Returns the closest matching address for a freeform address input, with Match Level indicators describing how closely each element of the suggested address matches the input. |
| [`addresses`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/addresses) | `GET /addresses` | API key | Returns a list of UK addresses matching the query, ordered by relevance score. |

## Keys

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`keyAvailability`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/key-availability) | `GET /keys/{key}` | Key in path | Returns public information on an API Key: whether it can be used right now (`available`), the search contexts the key is licensed for (`contexts`) and the context that best matches the caller's IP address (`context`). |
| [`keyDetails`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/key-details) | `GET /keys/{key}/details` | Management Key | Returns private data on a key: remaining lookups, licensed datasets, usage limits, notification settings and the search contexts the key can serve. |
| [`updateKeyDetails`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/update-key-details) | `PUT /keys/{key}/details` | Management Key | Updates a key's settings and returns its private details. |
| [`keyUsage`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/key-usage) | `GET /keys/{key}/usage` | Management Key | Reports the number of lookups a key consumed over a date range, as a total and a daily breakdown. |
| [`keyLogs`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/key-logs) | `GET /keys/{key}/lookups` | Management Key | Returns a CSV of the paid lookups made on a key, with the information recorded against each one. |

## Licensees

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`listLicensees`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/list-licensees) | `GET /keys/{key}/licensees` | Management Key | Returns a key's licensees, oldest first, up to 100 per request. |
| [`createLicensee`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/create-licensee) | `POST /keys/{key}/licensees` | Management Key | Creates a licensee on a key and returns it with its generated `sl_` key. |
| [`deleteLicensee`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/delete-licensee) | `DELETE /keys/{key}/licensees/{licensee}` | Management Key | Cancels a licensee. |
| [`retrieveLicensee`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/retrieve-licensee) | `GET /keys/{key}/licensees/{licensee}` | Management Key | Returns a licensee by its `sl_` key. |
| [`updateLicensee`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/update-licensee) | `POST /keys/{key}/licensees/{licensee}` | Management Key | Updates a licensee's address, postcode, allowed URLs and daily limit. |
| [`regenerateLicenseeKey`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/regenerate-licensee-key) | `POST /keys/{key}/licensees/{licensee}/regenerate-key` | Management Key | Regenerates a licensee's key and returns the licensee with the new key. |

## Configs

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`listConfigs`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/list-configs) | `GET /keys/{key}/configs` | Management Key | Returns every configuration stored against a key, oldest first. |
| [`createConfig`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/create-config) | `POST /keys/{key}/configs` | Management Key | Creates a named configuration on a key and returns it. |
| [`deleteConfig`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/delete-config) | `DELETE /keys/{key}/configs/{config}` | Management Key | Permanently deletes a configuration object. |
| [`retrieveConfig`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/retrieve-config) | `GET /keys/{key}/configs/{config}` | Key in path | Returns a configuration by name. |
| [`updateConfig`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/update-config) | `POST /keys/{key}/configs/{config}` | Management Key | Replaces a configuration's payload and returns the updated configuration. |

## Emails

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`emailValidation`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/email-validation) | `GET /emails` | API key | Validates an email address and reports whether it is deliverable. |

## Phone Numbers

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`phoneNumberValidation`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/phone-number-validation) | `GET /phone_numbers` | API key | Validates a phone number and returns its country, its national and international formats, and the network it was originally assigned to. |

## Place Search

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`findPlace`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/find-place) | `GET /places` | API key | Returns place suggestions for a query, ranked by relevance. |
| [`resolvePlace`](https://docs.ideal-postcodes.co.uk/docs/sdks/typescript/endpoints/resolve-place) | `GET /places/{place}` | API key | Returns the full place for a place ID taken from a `/places` suggestion. |
