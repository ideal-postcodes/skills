# `regenerate_licensee_key`

Regenerates a licensee's key and returns the licensee with the new key. The previous key stops working immediately, so update any integration that uses it.

## Endpoint

`POST /keys/{key}/licensees/{licensee}/regenerate-key`

This operation needs a Management Key. Pass it as the required `user_token` keyword argument; the client sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/python/setup).

## Import

```python
from ideal_postcodes import IdealPostcodes
```

Call `regenerate_licensee_key` on the `IdealPostcodes` client. Path parameters are positional; query and body parameters are keyword-only.

## Path Parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `str` | yes | The API Key. Begins `ak_`. |
| `licensee` | `str` | yes | Uniquely identifies a licensee. |

## Query Parameters

_None._

## Response Type

```python
from ideal_postcodes.types import RegenerateLicenseeKeyResult
```

`RegenerateLicenseeKeyResult` is an alias of `Licensee`, from the same module.

## Errors

Unsuccessful HTTP responses raise `APIError` or a subclass, with the HTTP `status` and the API error `code` and `message`. Connection failures and timeouts raise `TransportError`. Unexpected responses raise `ProtocolError`. All derive from `ClientError`. A result that does not match the spec is returned unvalidated with a `ResponseValidationWarning`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/python/errors).

## Example

```python title="regenerate_licensee_key.py"
import os

from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    licensee = client.regenerate_licensee_key(
        "ak_test", "YOUR_LICENSEE_ID", user_token=os.environ["IDEAL_POSTCODES_MANAGEMENT_KEY"]
    )
```
