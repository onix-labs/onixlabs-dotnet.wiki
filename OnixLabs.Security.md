# OnixLabs.Security

[View on NuGet](https://www.nuget.org/packages/OnixLabs.Security)

Non-cryptographic security utilities focused on the safe generation and handling of security-related values.

## Installation

```bash
dotnet add package OnixLabs.Security
```

## Features

- `SecurityToken` generation.
- Support for pseudo-random and cryptographically secure RNGs.
- Configurable token alphabets (upper, lower, numeric, special characters).

## API Reference

All types are in the `OnixLabs.Security` namespace.

| Type | Description |
| --- | --- |
| [SecurityToken](OnixLabs.Security.SecurityToken) | An immutable, opaque security token with content-based value equality. |
| [SecurityTokenBuilder](OnixLabs.Security.SecurityTokenBuilder) | A fluent builder that generates a `SecurityToken` from a configurable character set using a pseudo-random or cryptographically secure random source. |

## Requirements

| Item | Supported |
| --- | --- |
| Target frameworks | .NET 8.0, .NET 9.0, .NET 10.0 |
| Language version | C# 14 |
| License | Apache-2.0 |

## See Also

- [Home](Home)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [OnixLabs.Security on NuGet](https://www.nuget.org/packages/OnixLabs.Security)
- [Source repository](https://github.com/onix-labs/onixlabs-dotnet)
</content>
