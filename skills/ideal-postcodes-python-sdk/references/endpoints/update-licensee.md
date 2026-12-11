# `update_licensee`

Updates a licensee's address, postcode, allowed URLs and daily limit. Returns the updated licensee. The name is fixed at creation.

## Endpoint

`POST /keys/{key}/licensees/{licensee}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/update-licensee) for this endpoint.

This operation needs a Management Key. Pass it as the required `user_token` keyword argument; the client sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/python/setup).

## Import

```python
from ideal_postcodes import IdealPostcodes
```

Call `update_licensee` on the `IdealPostcodes` client. Path parameters are positional; query and body parameters are keyword-only.

## Path parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `str` | yes | The API Key. Begins `ak_`. |
| `licensee` | `str` | yes | Uniquely identifies a licensee. |

## Query parameters

_None._

## Request body

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `name` | `str` | no | Licensee individual or organisation name |
| `address` | `str` | no | Licensee's first, second and third line address as well as post town concatenated by commas |
| `postcode` | `str` | no | Licensee's postcode |
| `whitelist` | `list[str]` | no | A list of allowed URLs. An empty list disables the check. A request is allowed when its `Origin` or `Referer` header matches an entry. Use one of these formats: - `https://www.example.com` allows one site. Scheme and host must match - `*.example.com` allows the domain and all its subdomains |
| `daily` | `requests.UpdateLicenseeDaily` | no |  |

Nested settings are typed dictionaries from `ideal_postcodes.requests`.

```python
class UpdateLicenseeDaily(TypedDict):
    limit: NotRequired[float | None]
```

## Response type

```python
from ideal_postcodes.types import UpdateLicenseeResult
```

`UpdateLicenseeResult` is an alias of `Licensee`, from the same module.

## Errors

Unsuccessful HTTP responses raise `APIError` or a subclass, with the HTTP `status` and the API error `code` and `message`. Connection failures and timeouts raise `TransportError`. Unexpected responses raise `ProtocolError`. All derive from `ClientError`. A result that does not match the spec is returned unvalidated with a `ResponseValidationWarning`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/python/errors).

## Example

```python title="update_licensee.py"
import os

from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    licensee = client.update_licensee(
        "ak_test",
        "YOUR_LICENSEE_KEY",
        user_token=os.environ["IDPC_MANAGEMENT_KEY"],
        whitelist=["https://www.example.com"],
    )
```
