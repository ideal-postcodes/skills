# Canada Post Validated Address

A Canadian address matched against Canada Post address data, refreshed monthly.

Conventions:

- Returned only for a matched address. The record has no stable identifier.
- Values are upper case ASCII as Canada Post data spells them. Accents are not returned (`MONTREAL`), and French street types and directions come back in English form after the street name (`NOTRE-DAME ST E`).
- No field is null. A value not present is an empty string `""`.
- Validation corrects and assigns postal codes, but a matched address with a correct postal code can still carry the municipality as submitted.

**Schema name:** `SerpAddress`

## Fields

| Field | Required | Type | Description | Example |
|---|---|---|---|---|
| `dataset` | yes | `serp` | Identifies the address as validated against Canada Post data |  |
| `country` | yes | `Canada` | Full country names (ISO 3166) |  |
| `country_iso` | yes | `CAN` | 3-letter country code (ISO 3166-1) |  |
| `country_iso_2` | yes | `CA` | 2-letter country code (ISO 3166-1) |  |
| `address_line` | yes | string | Standardised delivery address line: civic number and street (`100 QUEEN ST W`). A unit number submitted on the first address line stays on this line. |  |
| `last_line` | yes | string | Standardised last line: municipality, province code and postal code (`TORONTO ON M5H 2N2`). |  |
| `municipality` | yes | string | Municipality. |  |
| `province_code` | yes | string | Two letter province or territory code (`ON`). |  |
| `postal_code` | yes | string | Postal code, with a space between the forward sortation area and the local delivery unit (`M5H 2N2`). |  |
| `civic_number` | yes | string | Civic number. |  |
| `unit_number` | yes | string | Unit or suite number. |  |
| `street_name` | yes | string | Street name. |  |
| `street_type` | yes | string | Street type (`ST`, `AVE`). |  |
| `street_direction` | yes | string | Street direction following the street name (`W`). |  |
| `codes` | yes | array<`postal_code_assigned` \| `postal_code_corrected` \| `municipality_changed` \| `province_changed` \| `street_corrected`> | What validation changed or added. Empty array `[]` when nothing changed. |  |

## Example

```json
{
  "dataset": "serp",
  "country": "Canada",
  "country_iso": "CAN",
  "country_iso_2": "CA",
  "address_line": "100 QUEEN ST W",
  "last_line": "TORONTO ON M5H 2N2",
  "municipality": "TORONTO",
  "province_code": "ON",
  "postal_code": "M5H 2N2",
  "civic_number": "100",
  "unit_number": "",
  "street_name": "QUEEN",
  "street_type": "ST",
  "street_direction": "W",
  "codes": [
    "postal_code_corrected"
  ]
}
```
