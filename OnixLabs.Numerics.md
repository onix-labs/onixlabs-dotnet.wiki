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
- Generic math helpers (`GenericMath`) over the BCL numeric interfaces (`INumber<T>`, `IBinaryInteger<T>`).
- Extension methods for `Decimal`, `BigDecimal`, `BigInteger`, and other numeric types.

## API Reference

All types are in the `OnixLabs.Numerics` namespace.

### High-precision numerics

| Type | Description |
| --- | --- |
| [BigDecimal](OnixLabs.Numerics.BigDecimal) | Arbitrary-precision decimal built on generic math, with strict and semantic equality. |
| [BigDecimalEqualityComparer](OnixLabs.Numerics.BigDecimalEqualityComparer) | Strict/semantic equality comparer for `BigDecimal`. |
| [BigDecimalOrdinalityComparer](OnixLabs.Numerics.BigDecimalOrdinalityComparer) | Ordinal comparer for `BigDecimal`. |
| [NumberInfo](OnixLabs.Numerics.NumberInfo) | Dissects a rational number into its constituent parts (unscaled value, scale, significand, exponent, sign, precision). |
| [NumberInfoEqualityComparer](OnixLabs.Numerics.NumberInfoEqualityComparer) | Strict/semantic equality comparer for `NumberInfo`. |
| [NumberInfoOrdinalityComparer](OnixLabs.Numerics.NumberInfoOrdinalityComparer) | Ordinal comparer for `NumberInfo`. |

### Extended-width integers

| Type | Description |
| --- | --- |
| [Int256](OnixLabs.Numerics.Int256) | 256-bit signed integer with full `IBinaryInteger<T>` / `ISignedNumber<T>` generic-math support. |
| [Int512](OnixLabs.Numerics.Int512) | 512-bit signed integer. |
| [UInt256](OnixLabs.Numerics.UInt256) | 256-bit unsigned integer (`IUnsignedNumber<T>`). |
| [UInt512](OnixLabs.Numerics.UInt512) | 512-bit unsigned integer. |

### Extended-precision floating-point

| Type | Description |
| --- | --- |
| [Float128](OnixLabs.Numerics.Float128) | 128-bit IEEE-754 binary floating-point (quad precision), `IBinaryFloatingPointIeee754<T>`. |
| [Float256](OnixLabs.Numerics.Float256) | 256-bit IEEE-754 binary floating-point (octuple precision). |

### Utilities and enumerations

| Type | Description |
| --- | --- |
| [GenericMath](OnixLabs.Numerics.GenericMath) | Generic mathematical helpers (`Delta`, `Factorial`, `IntegerLength`, `MinMax`, `Pow`, `Pow10`) over `INumber<T>` / `IBinaryInteger<T>`. |
| [NumericsExtensions](OnixLabs.Numerics.NumericsExtensions) | Extension methods converting `decimal`, `BigInteger`, and other numeric types to `BigDecimal`, `NumberInfo`, and scaled values. |
| [ConversionMode](OnixLabs.Numerics.ConversionMode) | Selects decimal vs binary interpretation when converting IEEE-754 values. |
| [ScaleMode](OnixLabs.Numerics.ScaleMode) | Selects fractional vs integral scaling behaviour. |

## Requirements

| Item | Supported |
| --- | --- |
| Target frameworks | .NET 8.0, .NET 9.0, .NET 10.0, .NET 11.0 |
| Language version | C# 15 |
| License | Apache-2.0 |

## See Also

- [Home](Home)
- [OnixLabs.Numerics on NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)
- [Source repository](https://github.com/onix-labs/onixlabs-dotnet)
