# OnixLabs.Numerics

[View on NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)

High-precision numeric types and generic math utilities for scenarios where the built-in numeric types are insufficient. This package emphasizes correctness, precision, and introspection of numeric values.

## Installation

```bash
dotnet add package OnixLabs.Numerics
```

## Features

- Arbitrary-precision `BigDecimal` built on generic math (`IFloatingPoint<T>`).
- Extended-width integer types (`Int256`, `UInt256`, `Int512`, `UInt512`).
- Extended-precision floating-point types (`Float128`, `Float256`).
- `NumberInfo` for dissecting rational numbers into their constituent parts.
- Generic numeric abstractions (`IBaseNumber<T>`, `INumber<T>`).
- Extension methods for `Decimal`, `BigDecimal`, `BigInteger`, and other numeric types.

## Requirements

| Item | Supported |
| --- | --- |
| Target frameworks | .NET 8.0, .NET 9.0, .NET 10.0 |
| Language version | C# 14 |
| License | Apache-2.0 |

## See Also

- [Home](Home)
- [OnixLabs.Numerics on NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)
- [Source repository](https://github.com/onix-labs/onixlabs-dotnet)
</content>
