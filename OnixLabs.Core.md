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
| [Enumeration&lt;T&gt;](OnixLabs.Core.Enumeration) | Base class for the smart enumeration pattern. |
| [Optional&lt;T&gt;](OnixLabs.Core.Optional) | Functional optional/maybe base type. |
| [Some&lt;T&gt;](OnixLabs.Core.Some) | The `Optional<T>` case representing a present value. |
| [None&lt;T&gt;](OnixLabs.Core.None) | The `Optional<T>` case representing an absent value. |
| [OptionalEqualityComparer&lt;T&gt;](OnixLabs.Core.OptionalEqualityComparer) | Equality comparer for `Optional<T>` values. |
| [OptionalExtensions](OnixLabs.Core.OptionalExtensions) | Async extension methods over `Task<Optional<T>>`/`ValueTask<Optional<T>>`. |
| [Result](OnixLabs.Core.Result) | Functional error-handling result (railway-oriented programming). |
| [Success](OnixLabs.Core.Success) | The successful `Result` case. |
| [Failure](OnixLabs.Core.Failure) | The failed `Result` case, carrying an `Exception`. |
| [Result&lt;T&gt;](OnixLabs.Core.Result-T) | Generic result carrying a value. |
| [Success&lt;T&gt;](OnixLabs.Core.Success-T) | The successful `Result<T>` case. |
| [Failure&lt;T&gt;](OnixLabs.Core.Failure-T) | The failed `Result<T>` case. |
| [ResultEqualityComparer&lt;T&gt;](OnixLabs.Core.ResultEqualityComparer) | Equality comparer for `Result<T>` values. |
| [ResultExtensions](OnixLabs.Core.ResultExtensions) | Extension methods over `Result`/`Result<T>`, including async combinators over `Task`/`ValueTask` receivers. |
| [Specification&lt;T&gt;](OnixLabs.Core.Specification) | Composable specification pattern over LINQ expression trees. |
| [CriteriaSpecification&lt;T&gt;](OnixLabs.Core.CriteriaSpecification) | Concrete criteria-based specification. |
| [Preconditions](OnixLabs.Core.Preconditions) | Guard-clause helpers (`Check`, `Require`, `RequireNotNull`). |
| [PreconditionInterpolatedStringHandler](OnixLabs.Core.PreconditionInterpolatedStringHandler) | Interpolated string handler that formats precondition messages only when the precondition fails. |
| [IValueEquatable&lt;T&gt;](OnixLabs.Core.IValueEquatable) | Value-based equality contract. |
| [IValueComparable&lt;T&gt;](OnixLabs.Core.IValueComparable) | Value-based comparison contract. |
| [IBinaryConvertible](OnixLabs.Core.IBinaryConvertible) | Conversion to a `byte[]`. |
| [ISpanBinaryConvertible](OnixLabs.Core.ISpanBinaryConvertible) | Conversion to a `ReadOnlySpan<byte>`. |
| [IMemoryBinaryConvertible](OnixLabs.Core.IMemoryBinaryConvertible) | Conversion to a `ReadOnlyMemory<byte>`. |
| [ArrayExtensions](OnixLabs.Core.ArrayExtensions) | Extensions for arrays. |
| [ComparableExtensions](OnixLabs.Core.ComparableExtensions) | Extensions for `IComparable<T>`. |
| [DateTimeExtensions](OnixLabs.Core.DateTimeExtensions) | Extensions for `DateTime`. |
| [ISpanParsableExtensions](OnixLabs.Core.ISpanParsableExtensions) | Throwing parse helper for `ISpanParsable<T>`. |
| [ObjectExtensions](OnixLabs.Core.ObjectExtensions) | Functional and conversion helpers for `object`. |
| [RandomExtensions](OnixLabs.Core.RandomExtensions) | Extensions for `Random`. |
| [ReadOnlySequenceExtensions](OnixLabs.Core.ReadOnlySequenceExtensions) | Extensions for `ReadOnlySequence<T>`. |
| [ReadOnlySpanExtensions](OnixLabs.Core.ReadOnlySpanExtensions) | Content hash codes for `ReadOnlySpan<byte>` and `ReadOnlySpan<char>`. |
| [StringExtensions](OnixLabs.Core.StringExtensions) | Extensions for `string`. |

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
| [IBaseCodec](OnixLabs.Core.Text.IBaseCodec) | Base-N codec contract (encode/decode). |
| [IBaseValue](OnixLabs.Core.Text.IBaseValue) | Non-generic Base-N value contract. |
| [IBaseValue&lt;T&gt;](OnixLabs.Core.Text.IBaseValue-T) | Generic Base-N value contract. |
| [Base16Codec](OnixLabs.Core.Text.Base16Codec) | Base-16 codec. |
| [Base32Codec](OnixLabs.Core.Text.Base32Codec) | Base-32 codec. |
| [Base58Codec](OnixLabs.Core.Text.Base58Codec) | Base-58 codec. |
| [Base64Codec](OnixLabs.Core.Text.Base64Codec) | Base-64 codec. |
| [Base16FormatProvider](OnixLabs.Core.Text.Base16FormatProvider) | Base-16 format provider. |
| [Base32FormatProvider](OnixLabs.Core.Text.Base32FormatProvider) | Base-32 format provider. |
| [Base58FormatProvider](OnixLabs.Core.Text.Base58FormatProvider) | Base-58 format provider. |
| [Base64FormatProvider](OnixLabs.Core.Text.Base64FormatProvider) | Base-64 format provider. |
| [EncodingExtensions](OnixLabs.Core.Text.EncodingExtensions) | Extensions for `Encoding`. |
| [ReadOnlySpanExtensions](OnixLabs.Core.Text.ReadOnlySpanExtensions) | Base-N conversion extensions for `ReadOnlySpan<byte>`. |
| [StringBuilderExtensions](OnixLabs.Core.Text.StringBuilderExtensions) | Extensions for `StringBuilder`. |

## Requirements

| Item | Supported |
| --- | --- |
| Target frameworks | .NET 8.0, .NET 9.0, .NET 10.0, .NET 11.0 |
| Language version | C# 15 |
| License | Apache-2.0 |

## See Also

- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
- [Source repository](https://github.com/onix-labs/onixlabs-dotnet)
