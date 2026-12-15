# Error handling

An HTTP error raises `IdealPostcodes::ApiError`. A failed connection raises `IdealPostcodes::TransportError`. Every error the SDK raises inherits from `IdealPostcodes::Error`.

## ApiError

`ApiError` carries the HTTP status, the API error code and the decoded body.

| Reader | Contents |
| --- | --- |
| `status` | HTTP status, such as `404` |
| `code` | API error code, such as `4040`. `nil` when the body carries none |
| `message` | API error message, or `HTTP <status>` when the body carries none |
| `body` | Decoded JSON body as a hash, or the raw text when it is not JSON |

```ruby title="errors.rb"
require "ideal_postcodes"

client = IdealPostcodes::Client.new(api_key: "ak_test")

begin
  response = client.postcodes("BR8 7RV")
  response.result.each { |address| puts address.line_1 }
rescue IdealPostcodes::ApiError => e
  if e.code == 4040
    puts "Postcode not found. Try: #{e.body['suggestions'].join(', ')}"
  else
    puts "#{e.status} #{e.code} #{e.message}"
  end
end
```

The message and body can echo the address or postcode you sent, so treat them as personal data when you log them. The [error codes guide](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes) lists each code and how to fix it. For postcode lookups, `lookup` handles the `4040` case for you and returns the suggestions instead of raising. See [postcode lookup](./postcode-lookup.md).

## Other errors

| Error | When |
| --- | --- |
| `TransportError` | No response arrived: DNS, connection, TLS or timeout failure. The original exception is `cause` |
| `UnserializableResponseError` | A success response whose body is not a JSON object. `response` holds it |
| `MissingManagementKeyError` | A key, licensee or configuration operation on a client with no Management Key. Raised before any request is sent |

A keyword the method does not take raises Ruby's own `ArgumentError`, before any request.

## Catch every SDK error

Rescue `IdealPostcodes::Error`. Every SDK error inherits from it, so one `rescue` covers API errors, transport failures and configuration mistakes.

```ruby title="catch_all.rb"
begin
  client.find_address(query: "9 Malyons Road")
rescue IdealPostcodes::Error => e
  warn e.message
end
```

## Retries

The SDK adds no retries of its own, but Net::HTTP, which sends its requests, re-sends an idempotent request (`GET`, `PUT` or `DELETE`) once after a connection or read failure, including a read timeout. Billable lookups such as `lookup` and `resolve_address` are `GET` requests, so one that timed out after the server processed it can be sent, and charged, twice. `POST` requests such as `address_cleanse` are never re-sent.

Any further retry is yours. Decide from the `ApiError`'s `status` and `code`:

| Status | `code` | Cause | Retry |
| --- | --- | --- | --- |
| `429` | `4292` | Too many requests from your IP address | Yes, after its `Retry-After` delay (1 second) |
| `429` | `4290` | Address cleanse or phone validation ran past its time limit | Once, after a short pause |
| `429` | `4291` | A key under two days old was flagged as high risk | Never. See [4291](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes#4291) |
| `5xx` | any | Server or gateway error | Yes, a bounded number of times |

Retry a `TransportError` like a `5xx`. The [error codes guide](https://docs.ideal-postcodes.co.uk/docs/guides/error-codes#4292) explains each code.

To turn the Net::HTTP retry off, pass a [transport](./setup.md#custom-transport) that sets `max_retries: 0`:

```ruby title="no_retry.rb"
require "ideal_postcodes"

transport = lambda do |request|
  uri = URI(request.url)
  response = Net::HTTP.start(uri.host, uri.port, use_ssl: uri.scheme == "https",
                                                 max_retries: 0) do |http|
    http.send_request(request.http_method, uri.request_uri, request.body, request.headers)
  end
  IdealPostcodes::Response.new(status: response.code.to_i, headers: response.each_header.to_h,
                               body: response.body.to_s)
end

client = IdealPostcodes::Client.new(api_key: "ak_test", transport: transport)
```

This transport raises Net::HTTP's own errors, such as `Net::ReadTimeout`, rather than `TransportError`, and uses Net::HTTP's default timeouts rather than `timeout:`.

## Timeouts and connection failures

Both raise `TransportError`. Check its `cause`: a timeout is a `Net::OpenTimeout` or `Net::ReadTimeout`, and a refused connection an `Errno::ECONNREFUSED`.
