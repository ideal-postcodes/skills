# Endpoints

One reference per API operation.

- [Lookup Postcode](./postcodes.md) - `GET /postcodes/{postcode}`
- [Availability](./key-availability.md) - `GET /keys/{key}`
- [Details](./key-details.md) - `GET /keys/{key}/details`
- [Update Details](./update-key-details.md) - `PUT /keys/{key}/details`
- [Usage Stats](./key-usage.md) - `GET /keys/{key}/usage`
- [Logs (CSV)](./key-logs.md) - `GET /keys/{key}/lookups`
- [Cleanse Address](./address-cleanse.md) - `POST /cleanse/addresses`
- [Find Address](./find-address.md) - `GET /autocomplete/addresses`
- [Resolve Address](./resolve-address.md) - `GET /autocomplete/addresses/{address}/gbr`
- [Find Place](./find-place.md) - `GET /places`
- [Resolve Place](./resolve-place.md) - `GET /places/{place}`
- [List Licensee](./list-licensees.md) - `GET /keys/{key}/licensees`
- [Create Licensee](./create-licensee.md) - `POST /keys/{key}/licensees`
- [Retrieve Licensee](./retrieve-licensee.md) - `GET /keys/{key}/licensees/{licensee}`
- [Update Licensee](./update-licensee.md) - `POST /keys/{key}/licensees/{licensee}`
- [Cancel Licensee](./delete-licensee.md) - `DELETE /keys/{key}/licensees/{licensee}`
- [List Config](./list-configs.md) - `GET /keys/{key}/configs`
- [Create Config](./create-config.md) - `POST /keys/{key}/configs`
- [Retrieve Config](./retrieve-config.md) - `GET /keys/{key}/configs/{config}`
- [Update Config](./update-config.md) - `POST /keys/{key}/configs/{config}`
- [Delete Config](./delete-config.md) - `DELETE /keys/{key}/configs/{config}`
- [Email Validation](./email-validation.md) - `GET /emails`
- [Phone Number Validation](./phone-number-validation.md) - `GET /phone_numbers`
