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

The `OnixLabs.Core` package spans several namespaces. The reference is organised by namespace below.

### OnixLabs.Core

Foundational patterns, primitives, abstractions, and general-purpose extensions.

| Type | Description |
| --- | --- |
| [Enumeration&lt;T&gt;](OnixLabs.Core.Enumeration) | Base class for the smart enumeration pattern — a class-based alternative to `enum` whose entries carry data and behaviour. |
| [Optional&lt;T&gt;](OnixLabs.Core.Optional) | Functional optional/maybe type with `Some<T>` and `None<T>` cases, plus `OptionalEqualityComparer<T>`. |
| [Result](OnixLabs.Core.Result) | Functional error-handling result with `Success` and `Failure` cases (railway-oriented programming). |
| [Result&lt;T&gt;](OnixLabs.Core.Result-T) | Generic result carrying a value, with `Success<T>`, `Failure<T>`, and `ResultEqualityComparer<T>`. |
| [Specification&lt;T&gt;](OnixLabs.Core.Specification) | Composable specification pattern over LINQ expression trees, with `CriteriaSpecification<T>`. |
| [Preconditions](OnixLabs.Core.Preconditions) | Guard-clause helpers (`Check`, `Require`, `RequireNotNull`, and related). |
| [Value semantics](OnixLabs.Core.ValueSemantics) | `IValueEquatable<T>` and `IValueComparable<T>` — value-based equality and comparison contracts. |
| [Binary conversion](OnixLabs.Core.BinaryConvertible) | `IBinaryConvertible`, `ISpanBinaryConvertible`, and `IMemoryBinaryConvertible`. |
| [General extensions](OnixLabs.Core.Extensions) | Extensions for arrays, `DateTime`, comparables, parsing, objects, `Random`, sequences, and strings. |

### OnixLabs.Core.Collections

| Type | Description |
| --- | --- |
| [Collection](OnixLabs.Core.Collections.Collection) | Factory generators for empty or pre-populated mutable and immutable collections. |
| [IEqualityComparerExtensions](OnixLabs.Core.Collections.Generic.IEqualityComparerExtensions) | Resolves an optional `IEqualityComparer<T>` to a concrete comparer (in `OnixLabs.Core.Collections.Generic`). |

### OnixLabs.Core.Linq

| Type | Description |
| --- | --- |
| [ExpressionExtensions](OnixLabs.Core.Linq.ExpressionExtensions) | Combines and negates boolean predicate expressions. |
| [IEnumerableExtensions](OnixLabs.Core.Linq.IEnumerableExtensions) | LINQ-like helpers for `IEnumerable` and `IEnumerable<T>`. |
| [IQueryableExtensions](OnixLabs.Core.Linq.IQueryableExtensions) | Specification-based filtering for `IQueryable<T>`. |

### OnixLabs.Core.Reflection

| Type | Description |
| --- | --- |
| [TypeExtensions](OnixLabs.Core.Reflection.TypeExtensions) | `Type` extensions for rendering C# type-declaration strings. |
| [TypeDeclarationFlags](OnixLabs.Core.Reflection.TypeDeclarationFlags) | Flags enum configuring type-declaration formatting. |

### OnixLabs.Core.Text

| Type | Description |
| --- | --- |
| [Base16](OnixLabs.Core.Text.Base16) | Strongly typed Base-16 (hexadecimal) value. |
| [Base32](OnixLabs.Core.Text.Base32) | Strongly typed Base-32 value. |
| [Base58](OnixLabs.Core.Text.Base58) | Strongly typed Base-58 value. |
| [Base64](OnixLabs.Core.Text.Base64) | Strongly typed Base-64 value. |
| [Codecs and providers](OnixLabs.Core.Text.Codecs) | `IBaseCodec`, `IBaseValue`, the Base-N codecs, and their format providers. |
| [Text extensions](OnixLabs.Core.Text.Extensions) | Extensions for `Encoding`, `ReadOnlySpan<byte>`, and `StringBuilder`. |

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
