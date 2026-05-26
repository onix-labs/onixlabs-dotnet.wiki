# OnixLabs.Core

[View on NuGet](https://www.nuget.org/packages/OnixLabs.Core)

Foundational primitives, patterns, and extensions that address common gaps in the .NET Base Class Library. This package provides the low-level building blocks used throughout the ONIXLabs ecosystem, and is equally useful as a standalone utility library in any .NET application.

## Installation

```bash
dotnet add package OnixLabs.Core
```

## Features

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

## API Reference

| Type | Description |
| --- | --- |
| [Enumeration&lt;T&gt;](OnixLabs.Core.Enumeration) | Base class for the smart enumeration pattern — a class-based alternative to `enum` whose entries carry data and behaviour. |

## Requirements

| Item | Supported |
| --- | --- |
| Target frameworks | .NET 8.0, .NET 9.0, .NET 10.0 |
| Language version | C# 14 |
| License | Apache-2.0 |

## See Also

- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
- [Source repository](https://github.com/onix-labs/onixlabs-dotnet)
</content>
