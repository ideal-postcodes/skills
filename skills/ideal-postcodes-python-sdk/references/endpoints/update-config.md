# `update_config`

Replaces a configuration's payload and returns the updated configuration. The name is fixed at creation.

## Endpoint

`POST /keys/{key}/configs/{config}`

See the [API reference](https://docs.ideal-postcodes.co.uk/docs/api/update-config) for this endpoint.

This operation needs a Management Key. Pass it as the required `user_token` keyword argument; the client sends it in the `Authorization` header. See [setup](https://docs.ideal-postcodes.co.uk/docs/sdks/python/setup).

## Import

```python
from ideal_postcodes import IdealPostcodes
```

Call `update_config` on the `IdealPostcodes` client. Path parameters are positional; query and body parameters are keyword-only.

## Path Parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `str` | yes | The API Key. Begins `ak_`. |
| `config` | `str` | yes | User-provided configuration object name. |

## Query Parameters

_None._

## Request Body

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `payload` | `str` | no | A serialised payload of up to `65536` characters |

## Response Type

```python
from ideal_postcodes.types import UpdateConfigResult
```

`UpdateConfigResult` is an alias of `Config`, from the same module.

## Errors

Unsuccessful HTTP responses raise `APIError` or a subclass, with the HTTP `status` and the API error `code` and `message`. Connection failures and timeouts raise `TransportError`. Unexpected responses raise `ProtocolError`. All derive from `ClientError`. A result that does not match the spec is returned unvalidated with a `ResponseValidationWarning`. See [error handling](https://docs.ideal-postcodes.co.uk/docs/sdks/python/errors).

## Example

```python title="update_config.py"
import json
import os

from ideal_postcodes import IdealPostcodes

with IdealPostcodes("ak_test") as client:
    config = client.update_config(
        "ak_test",
        "checkout",
        user_token=os.environ["IDEAL_POSTCODES_MANAGEMENT_KEY"],
        payload=json.dumps({"enabled": False}),
    )
```
