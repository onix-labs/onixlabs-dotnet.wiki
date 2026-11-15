![ONIX Labs](https://raw.githubusercontent.com/onix-labs/onixlabs-website/refs/heads/main/OnixLabs.Web/wwwroot/onixlabs/images/logo/logo-full-light.svg)

# ONIXLabs .NET Library

[![.NET](https://github.com/onix-labs/onixlabs-dotnet/actions/workflows/dotnet.yml/badge.svg)](https://github.com/onix-labs/onixlabs-dotnet/actions/workflows/dotnet.yml) [![NuGet](https://img.shields.io/nuget/v/OnixLabs.Core?label=NuGet&logo=nuget)](https://www.nuget.org/packages?q=onixlabs) [![Downloads (Core)](https://img.shields.io/nuget/dt/OnixLabs.Core?label=Downloads%20%28Core%29&logo=nuget)](https://www.nuget.org/packages/OnixLabs.Core) [![.NET 8.0 | 9.0 | 10.0 | 11.0](https://img.shields.io/badge/.NET-8.0%20%7C%209.0%20%7C%2010.0%20%7C%2011.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/download/dotnet) [![C# 15](https://img.shields.io/badge/C%23-15-239120)](https://learn.microsoft.com/dotnet/csharp/whats-new/) [![License](https://img.shields.io/github/license/onix-labs/onixlabs-dotnet?label=License)](https://github.com/onix-labs/onixlabs-dotnet/blob/main/LICENSE)

The **ONIXLabs .NET Library** is a suite of general-purpose, production-ready libraries for modern .NET application development, with a strong emphasis on **correctness**, **composability**, and **value semantics**. The libraries integrate cleanly into both small utilities and large-scale systems without imposing architectural constraints or framework lock-in.

This wiki is the conceptual and reference documentation for the library. Use the sections below to find an overview of each package, the types it contributes, and the runtimes it supports.

## In This Section

| Package | Description |
| --- | --- |
| [OnixLabs.Core](OnixLabs.Core) | Foundational primitives, patterns, and extensions that fill gaps in the Base Class Library. |
| [OnixLabs.DependencyInjection](OnixLabs.DependencyInjection) | Configuration-driven service registration for Microsoft's DI abstractions. |
| [OnixLabs.Numerics](OnixLabs.Numerics) | Arbitrary-precision numbers, extended-width integers, and generic math utilities. |
| [OnixLabs.Security](OnixLabs.Security) | Non-cryptographic security utilities for safe generation of security values. |
| [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography) | Strongly typed cryptographic primitives and structures with value semantics. |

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
| Target frameworks | .NET 8.0, .NET 9.0, .NET 10.0, .NET 11.0 |
| Language version | C# 15 |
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

## See Also

- [Source repository](https://github.com/onix-labs/onixlabs-dotnet)
- [All packages on NuGet](https://www.nuget.org/packages?q=onixlabs)
- [Apache License 2.0](https://github.com/onix-labs/onixlabs-dotnet/blob/main/LICENSE)
