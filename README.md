# Ideal Postcodes Skills

A collection of skills for AI coding agents (Claude Code, Cursor, Codex) providing guidance for integrating Ideal Postcodes APIs, widgets, and CLI.

## Install

```bash
npx skills add ideal-postcodes/skills
```

Or configure a plugin manually in your Claude Code settings.

## Available Skills

| Skill | Description |
|---|---|
| [`ideal-postcodes-address-finder`](./skills/ideal-postcodes-address-finder) | Address autocomplete widget — suggestions as the user types, populates form fields on selection (`@ideal-postcodes/address-finder`) |
| [`ideal-postcodes-postcode-lookup`](./skills/ideal-postcodes-postcode-lookup) | Postcode search widget — postcode in, address dropdown out, fills the form (`@ideal-postcodes/postcode-lookup`) |
| [`ideal-postcodes-react`](./skills/ideal-postcodes-react) | React address autocomplete component — `<AddressFinder>` for React/Next.js, auto-populates fields on selection (`@ideal-postcodes/react`) |
| [`ideal-postcodes-api-integration`](./skills/ideal-postcodes-api-integration) | Direct API integration - auth, `/postcodes`, `/autocomplete` find and resolve, `/cleanse`, `/places`, key admin, the `Address` model and its `native` dataset records, error handling |
| [`ideal-postcodes-js-sdk`](./skills/ideal-postcodes-js-sdk) | Fetch-based TypeScript SDK - typed API calls, autocomplete, error handling and React or Preact Query adapters (`@ideal-postcodes/sdk`) |
| [`ideal-postcodes-python-sdk`](./skills/ideal-postcodes-python-sdk) | Python SDK - typed methods and Pydantic models for every API operation: postcode and UPRN lookup, cleanse, email and phone validation, keys and licensees (`ideal-postcodes` on PyPI) |
| [`ideal-postcodes-php-sdk`](./skills/ideal-postcodes-php-sdk) | PHP SDK - typed resource methods and read-only models for every API operation: postcode and UPRN lookup, autocomplete, cleanse, email and phone validation, keys and licensees, with a Symfony bundle and a Laravel package (`ideal-postcodes/sdk` on Packagist) |
| [`ideal-postcodes-go-sdk`](./skills/ideal-postcodes-go-sdk) | Go SDK - typed methods and structs for every API operation on the standard library alone: postcode and UPRN lookup, autocomplete, cleanse, email and phone validation, keys and licensees (`go.ideal-postcodes.co.uk/sdk`) |
| [`ideal-postcodes-ruby-sdk`](./skills/ideal-postcodes-ruby-sdk) | Ruby SDK - one method per API operation with keyword arguments, response objects with readers and RBS signatures: postcode and UPRN lookup, autocomplete, cleanse, email and phone validation, keys and licensees (`ideal_postcodes` on RubyGems) |
| [`ideal-postcodes-dotnet-sdk`](./skills/ideal-postcodes-dotnet-sdk) | .NET SDK - typed `…Async` methods and response classes for every API operation: postcode and UPRN lookup, autocomplete, cleanse, email and phone validation, keys and licensees, with `IHttpClientFactory` support (`IdealPostcodes` on NuGet) |
| [`ideal-postcodes-rust-sdk`](./skills/ideal-postcodes-rust-sdk) | Rust SDK - a typed method and request type for every API operation, async on tokio or blocking, with responses that never fail on shape: postcode and UPRN lookup, autocomplete, cleanse, email and phone validation, keys and licensees (`ideal-postcodes` on crates.io) |
| [`ideal-postcodes-cli`](./skills/ideal-postcodes-cli) | Drive the API from the terminal — manage keys, cleanse addresses, resolve from partial queries via the `idpc` CLI |

Each skill includes quickstarts, critical gotchas, and reference documentation tailored for agents. For comprehensive API reference, see [docs.ideal-postcodes.co.uk](https://docs.ideal-postcodes.co.uk).

## Source

This repo is a read-only mirror. Skills are maintained upstream and published here on each release. To contribute:

1. **Report issues** here on GitHub
2. **Submit PRs** here; maintainers apply accepted changes upstream and they arrive here in the next release
3. **Reach out** at support@ideal-postcodes.co.uk if you have questions

## License

SEE LICENSE IN LICENSE
