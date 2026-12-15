# Canada Validation Code

What validation changed or added when it matched a Canadian address against Canada Post data. An address can carry several codes, or none.

| Code | Meaning |
| --- | --- |
| `postal_code_assigned` | No postal code was submitted. The returned postal code was assigned from Canada Post data. |
| `postal_code_corrected` | The submitted postal code was wrong and has been replaced. |
| `municipality_changed` | The returned municipality differs from the one submitted. |
| `province_changed` | The returned province or territory differs from the one submitted. |
| `street_corrected` | The street did not match as submitted and has been standardised to the Canada Post form, for example a direction or street type moved or spelled out differently. |

A submitted value is compared without case, accents or spacing, so `Montréal` and `MONTREAL` are the same municipality. Values not submitted are never reported as changed, except the postal code, which is reported as assigned.

More codes may be added. Ignore codes you do not recognise.

**Schema name:** `SerpCode`
