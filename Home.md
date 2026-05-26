# ONIXLabs .NET Library

The **ONIXLabs .NET Library** is a suite of general-purpose, production-ready libraries for modern .NET application development, with a strong emphasis on **correctness**, **composability**, and **value semantics**. The libraries integrate cleanly into both small utilities and large-scale systems without imposing architectural constraints or framework lock-in.

This wiki is the conceptual and reference documentation for the library. Use the sections below to find an overview of each package, the types it contributes, and the runtimes it supports.

## In This Section

| Package | Description |
| --- | --- |
| [OnixLabs.Core](#onixlabscore) | Foundational primitives, patterns, and extensions that fill gaps in the Base Class Library. |
| [OnixLabs.DependencyInjection](#onixlabsdependencyinjection) | Configuration-driven service registration for Microsoft's DI abstractions. |
| [OnixLabs.Numerics](#onixlabsnumerics) | Arbitrary-precision numbers, extended-width integers, and generic math utilities. |
| [OnixLabs.Security](#onixlabssecurity) | Non-cryptographic security utilities for safe generation of security values. |
| [OnixLabs.Security.Cryptography](#onixlabssecuritycryptography) | Strongly typed cryptographic primitives and structures with value semantics. |

## Overview

At a high level, the library provides:

- Foundational primitives and patterns missing or underrepresented in the BCL.
- Functional and value-oriented abstractions for safer code.
- High-precision numeric and generic math utilities.
- Security and cryptography APIs with strong typing and value semantics.
- Infrastructure helpers that reduce boilerplate while preserving clarity.

### Design Philosophy

| Principle | Description |
| --- | --- |
| **Correctness** | APIs are designed to make invalid states unrepresentable and to surface failure explicitly rather than silently. |
| **Composability** | Types are small, orthogonal, and intended to combine cleanly without coupling to a particular framework. |
| **Value semantics** | Equality and comparison are based on value, not reference, through interfaces such as `IValueEquatable<T>` and `IValueComparable<T>`. |
| **No lock-in** | The libraries add capability without dictating application architecture. |

## Requirements

| Item | Supported |
| --- | --- |
| Target frameworks | .NET 8.0, .NET 9.0, .NET 10.0 |
| Language version | C# 14 |
| Nullable reference types | Enabled |
| License | Apache-2.0 |

All packages are published to [NuGet](https://www.nuget.org/packages?q=onixlabs).

## Installation

Install the packages you need with the .NET CLI:

```bash
dotnet add package OnixLabs.Core
dotnet add package OnixLabs.DependencyInjection
dotnet add package OnixLabs.Numerics
dotnet add package OnixLabs.Security
dotnet add package OnixLabs.Security.Cryptography
```

## Packages

### OnixLabs.Core

[View on NuGet](https://www.nuget.org/packages/OnixLabs.Core)

Foundational primitives, patterns, and extensions that address common gaps in the .NET Base Class Library. This package provides the low-level building blocks used throughout the ONIXLabs ecosystem, and is equally useful as a standalone utility library in any .NET application.

- Strongly typed enumeration pattern (`Enumeration<T>`).
- Functional patterns (`Optional<T>`, `Result`, `Result<T>`).
- Preconditions and guard clause utilities.
- Specification pattern with LINQ-compatible expressions (`Specification<T>`).
- Value semantics interfaces (`IValueEquatable<T>`, `IValueComparable<T>`).
- Binary conversion abstractions (`IBinaryConvertible`, span- and memory-based variants).
- Collection generators with LINQ-style query support.
- Extension methods for arrays, objects, strings, comparables, random, and more.
- Extensions for `IEnumerable`, `IEnumerable<T>`, and `IQueryable<T>`.
- Reflection helpers for `Type`.
- Strongly typed `Base16`, `Base32`, `Base58`, and `Base64` text types.
- Extensions for `StringBuilder` and `Encoding`.

### OnixLabs.DependencyInjection

[View on NuGet](https://www.nuget.org/packages/OnixLabs.DependencyInjection)

Lightweight extensions for Microsoft's dependency injection abstractions, focused on reducing boilerplate and improving the configurability of service registration.

- `IServiceCollection` extensions.
- Configuration-driven service lifetime selection.
- Cleaner, more consistent registration APIs.

### OnixLabs.Numerics

[View on NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)

High-precision numeric types and generic math utilities for scenarios where the built-in numeric types are insufficient. This package emphasizes correctness, precision, and introspection of numeric values.

- Arbitrary-precision `BigDecimal` built on generic math (`IFloatingPoint<T>`).
- Extended-width integer types (`Int256`, `UInt256`, `Int512`, `UInt512`).
- Extended-precision floating-point types (`Float128`, `Float256`).
- `NumberInfo` for dissecting rational numbers into their constituent parts.
- Generic numeric abstractions (`IBaseNumber<T>`, `INumber<T>`).
- Extension methods for `Decimal`, `BigDecimal`, `BigInteger`, and other numeric types.

### OnixLabs.Security

[View on NuGet](https://www.nuget.org/packages/OnixLabs.Security)

Non-cryptographic security utilities focused on the safe generation and handling of security-related values.

- `SecurityToken` generation.
- Support for pseudo-random and cryptographically secure RNGs.
- Configurable token alphabets (upper, lower, numeric, special characters).

### OnixLabs.Security.Cryptography

[View on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)

Strongly typed cryptographic primitives and structures with value semantics, designed to make cryptographic operations safer and more explicit.

- Public and private key abstractions (`PublicKey`, `PrivateKey`).
- ECDH, ECDSA, and RSA key implementations.
- Digital signature types (`DigitalSignature`, `DigitalSignatureAndPublicKey`).
- Cryptographic hash value types (`Hash`, `NamedHash`).
- Extensions for `HashAlgorithm`.
- Fully managed FIPS-202 SHA-3 implementation (SHA3-224/256/384/512, SHAKE128/256).
- Merkle tree implementations (`MerkleTree`, `MerkleTree<T>`).
- Cryptographic salt value type (`Salt`).
- Encrypted-in-memory secret handling (`Secret`).
- Common cryptographic primitive abstraction (`ICryptoPrimitive`).

## See Also

- [Source repository](https://github.com/onix-labs/onixlabs-dotnet)
- [All packages on NuGet](https://www.nuget.org/packages?q=onixlabs)
- [Apache License 2.0](https://github.com/onix-labs/onixlabs-dotnet/blob/main/LICENSE)
</content>
</invoke>
