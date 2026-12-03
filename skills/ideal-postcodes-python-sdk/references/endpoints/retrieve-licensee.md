# `retrieve_licensee`

Returns a licensee by its `sl_` key. A cancelled or unknown licensee returns `404`.

## Endpoint

`GET /keys/{key}/licensees/{licensee}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/retrieve-licensee) for this endpoint.

This operation needs a Management Key. Pass it as the required `user_token` keyword argument; the client sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/python/setup).

## Import

```python
from ideal_postcodes import IdealPostcodes
```

Call `retrieve_licensee` on the `IdealPostcodes` client. Path parameters are positional; query and body parameters are keyword-only.

## Path Parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `str` | yes | The API Key. Begins `ak_`. |
| `licensee` | `str` | yes | Uniquely identifies a licensee. |

## Query Parameters

_None._

## Response Type

```python
from ideal_postcodes.types import RetrieveLicenseeResult
```

`RetrieveLicenseeResult` is an alias of `Licensee`, from the same module.

## Errors

Unsuccessful HTTP responses raise `APIError` or a subclass, with the HTTP `status` and the API error `code` and `message`. Connection failures and timeouts raise `TransportError`. Unexpected responses raise `ProtocolError`. All derive from `ClientError`. A result that does not match the spec is returned unvalidated with a `ResponseValidationWarning`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/python/errors).

## Example

```python title="retrieve_licensee.py"
import os

from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    licensee = client.retrieve_licensee(
        "ak_test", "YOUR_LICENSEE_ID", user_token=os.environ["IDEAL_POSTCODES_MANAGEMENT_KEY"]
    )
```
