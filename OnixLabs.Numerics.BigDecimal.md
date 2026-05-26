# BigDecimal Struct

Represents an arbitrarily large signed decimal number with an arbitrary-precision significand and a fixed non-negative scale, integrating fully with .NET's generic-math infrastructure.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Numerics` |
| **Assembly** | OnixLabs.Numerics.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)) |
| **Inheritance** | `object` → `ValueType` → `BigDecimal` |
| **Implements** | `IFloatingPoint<BigDecimal>`, `IValueEquatable<BigDecimal>`, `IValueComparable<BigDecimal>`, `IConvertible` |

## Definition

```csharp
public readonly partial struct BigDecimal :
    IFloatingPoint<BigDecimal>,
    IValueEquatable<BigDecimal>,
    IValueComparable<BigDecimal>,
    IConvertible
```

## Remarks

`BigDecimal` is an arbitrary-precision signed decimal built on top of [`BigInteger`](https://learn.microsoft.com/dotnet/api/system.numerics.biginteger). Every value is stored as an **unscaled integer** (`UnscaledValue`) together with a non-negative **scale** that records the number of decimal digits to the right of the decimal point. For example, the value `1.23` is represented as `UnscaledValue = 123, Scale = 2`. Because neither component has a fixed bit-width there is no minimum or maximum representable value.

**Equality — strict versus semantic.** Two equality modes are available through [`BigDecimalEqualityComparer`](#bigdecimalequalitycomparer-class):

- **Strict** equality — used by [`Equals(BigDecimal)`](#equalsbigdecimal), [`Equals(BigDecimal, BigDecimalEqualityComparer)`](#equalsbigdecimal-bigdecimalequalitycomparer), [`GetHashCode()`](#gethashcode), and [`Equals(BigDecimal, BigDecimal)`](#equalsbigdecimal-bigdecimal) — requires the same `UnscaledValue` **and** the same `Scale`. For example, `1.20 ≠ 1.2` under strict equality.
- **Semantic** equality — used by `operator ==` and `operator !=` — compares the numeric values, treating `1.20` and `1.2` as equal.

**Ordering** is always semantic (by numeric value) and is delegated to [`BigDecimalOrdinalityComparer.Default`](#bigdecimalordinalitycomparer-class).

**Constructors and conversions.** `BigDecimal` can be constructed directly from a [`BigInteger`](https://learn.microsoft.com/dotnet/api/system.numerics.biginteger) significand and scale, or from any built-in floating-point or integer type. Implicit conversion operators are provided for all standard integer types (`sbyte` through `ulong`, `Int128`, `UInt128`, `BigInteger`), `float`, `double`, and `decimal`. Explicit conversion operators narrow a `BigDecimal` back to any of those types; integer conversions truncate the fractional part and throw `OverflowException` if the integral component is out of range.

**Formatting and parsing.** `ToString` accepts the standard .NET numeric format strings `C`, `D`, `E`, `F`, `G`, `N`, `P`, `R`, and `X` and honours the supplied `IFormatProvider`. Symmetric `Parse` and `TryParse` overloads accept both `string` and `ReadOnlySpan<char>` with optional `NumberStyles` and `IFormatProvider` control. The constants `E`, `Pi`, and `Tau` are pre-parsed using `CultureInfo.InvariantCulture` and are accurate to 1001 decimal digits.

**Relationship to `NumberInfo`.** Internally each `BigDecimal` wraps a [`NumberInfo`](OnixLabs.Numerics.NumberInfo) value. The [`ToNumberInfo()`](#tonumberinfo) method exposes this directly, enabling interoperability with the rest of the `OnixLabs.Numerics` formatting and parsing pipeline.

**Generic-math interface contract.** Because `BigDecimal` has no NaN, infinity, or subnormal states, the corresponding `INumberBase<BigDecimal>` predicate members (`IsNaN`, `IsInfinity`, `IsFinite`, `IsNormal`, `IsSubnormal`, `IsComplexNumber`, `IsImaginaryNumber`, `IsRealNumber`, `IsCanonical`) are implemented explicitly on the interface and always return the appropriate constant: `IsFinite`, `IsCanonical`, `IsRealNumber` always return `true`; `IsNaN`, `IsInfinity`, `IsNegativeInfinity`, `IsPositiveInfinity`, `IsComplexNumber`, `IsImaginaryNumber`, `IsSubnormal` always return `false`; `IsNormal` returns `true` for non-zero values. The `IConvertible` interface is also implemented explicitly; prefer the strongly typed explicit-cast operators or `Convert.ChangeType` when converting to primitive types.

## Examples

### Construction and basic arithmetic

```csharp
using OnixLabs.Numerics;

// From a BigInteger unscaled value + scale
BigDecimal price = new BigDecimal(12345, scale: 2);   // 123.45
BigDecimal tax   = new BigDecimal(1000,  scale: 3);   // 1.000

// Implicit conversions from primitive types
BigDecimal a = 42;          // from int
BigDecimal b = 3.14;        // from double (binary representation by default)
BigDecimal c = 3.14m;       // from decimal (exact)

// Arithmetic preserves scale
BigDecimal sum  = price + tax;              // 124.450
BigDecimal diff = price - tax;             // 122.450
BigDecimal prod = price * new BigDecimal(2, 0);  // 246.90
BigDecimal quot = BigDecimal.Divide(price, new BigDecimal(3, 0));  // 41.15 (rounded, scale 2)

Console.WriteLine(sum);    // 124.450
Console.WriteLine(prod);   // 246.90
```

### Rounding and scale management

```csharp
using OnixLabs.Numerics;

BigDecimal value = BigDecimal.Parse("3.14159265358979");

// Round to 4 decimal places using banker's rounding (default)
BigDecimal rounded = BigDecimal.Round(value, scale: 4);  // 3.1416

// Expand the scale (adds trailing zeros)
BigDecimal expanded = BigDecimal.SetScale(value, 20);

// Remove trailing zeros
BigDecimal trimmed  = BigDecimal.TrimTrailingZeros(new BigDecimal(12500, 3));  // 12.5

Console.WriteLine(BigDecimal.Floor(value));    // 3
Console.WriteLine(BigDecimal.Ceiling(value));  // 4
Console.WriteLine(BigDecimal.Truncate(value)); // 3
```

### Equality modes and comparers

```csharp
using OnixLabs.Numerics;

BigDecimal x = new BigDecimal(120, 2);  // 1.20
BigDecimal y = new BigDecimal(12,  1);  // 1.2

// operator == uses semantic equality
Console.WriteLine(x == y);   // True

// Equals() / GetHashCode() use strict equality
Console.WriteLine(x.Equals(y));  // False (different scale)

// Explicit semantic comparison
Console.WriteLine(BigDecimal.Equals(x, y, BigDecimalEqualityComparer.Semantic));  // True

// Ordering
Console.WriteLine(BigDecimal.Compare(x, y));  // 0  (semantically equal)
```

## Constructors

| Constructor | Description |
| --- | --- |
| [`BigDecimal(BigInteger, int, ScaleMode)`](#bigdecimalbiginteger-int-scalemode) | Initializes a new instance from an unscaled integer value, a scale, and a scale mode. |
| [`BigDecimal(float, ConversionMode)`](#bigdecimalfloat-conversionmode) | Initializes a new instance from a single-precision floating-point value. |
| [`BigDecimal(double, ConversionMode)`](#bigdecimaldouble-conversionmode) | Initializes a new instance from a double-precision floating-point value. |
| [`BigDecimal(Float128, ConversionMode)`](#bigdecimalfloat128-conversionmode) | Initializes a new instance from a `Float128` value. |
| [`BigDecimal(Float256, ConversionMode)`](#bigdecimalfloat256-conversionmode) | Initializes a new instance from a `Float256` value. |
| [`BigDecimal(decimal)`](#bigdecimaldecimal) | Initializes a new instance from a `decimal` value. |

---

### BigDecimal(BigInteger, int, ScaleMode)

```csharp
public BigDecimal(BigInteger value, int scale = 0, ScaleMode mode = default)
```

Initializes a new instance of the `BigDecimal` struct from the specified unscaled integer value, scale, and scale mode.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | [`BigInteger`](https://learn.microsoft.com/dotnet/api/system.numerics.biginteger) | The unscaled integer value. |
| `scale` | `int` | The number of decimal digits to the right of the decimal point. Defaults to `0`. |
| `mode` | [`ScaleMode`](OnixLabs.Numerics.ScaleMode) | Determines how the value is scaled. Defaults to the default `ScaleMode` value. |

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentException` | `scale` is less than zero. |
| `ArgumentOutOfRangeException` | `mode` is not a defined `ScaleMode` value. |

### BigDecimal(float, ConversionMode)

```csharp
public BigDecimal(float value, ConversionMode mode = default)
```

Initializes a new instance of the `BigDecimal` struct from a `float` value.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `float` | The single-precision floating-point value to convert. |
| `mode` | [`ConversionMode`](OnixLabs.Numerics.ConversionMode) | Determines whether the value is converted from its binary or decimal representation. Defaults to the default `ConversionMode` value. |

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentOutOfRangeException` | `mode` is not a defined `ConversionMode` value. |

### BigDecimal(double, ConversionMode)

```csharp
public BigDecimal(double value, ConversionMode mode = default)
```

Initializes a new instance of the `BigDecimal` struct from a `double` value.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `double` | The double-precision floating-point value to convert. |
| `mode` | [`ConversionMode`](OnixLabs.Numerics.ConversionMode) | Determines whether the value is converted from its binary or decimal representation. Defaults to the default `ConversionMode` value. |

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentOutOfRangeException` | `mode` is not a defined `ConversionMode` value. |

### BigDecimal(Float128, ConversionMode)

```csharp
public BigDecimal(Float128 value, ConversionMode mode = default)
```

Initializes a new instance of the `BigDecimal` struct from a `Float128` value.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `Float128` | The 128-bit floating-point value to convert. |
| `mode` | [`ConversionMode`](OnixLabs.Numerics.ConversionMode) | Determines whether the value is converted from its binary or decimal representation. Defaults to the default `ConversionMode` value. |

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentOutOfRangeException` | `mode` is not a defined `ConversionMode` value. |

### BigDecimal(Float256, ConversionMode)

```csharp
public BigDecimal(Float256 value, ConversionMode mode = default)
```

Initializes a new instance of the `BigDecimal` struct from a `Float256` value.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `Float256` | The 256-bit floating-point value to convert. |
| `mode` | [`ConversionMode`](OnixLabs.Numerics.ConversionMode) | Determines whether the value is converted from its binary or decimal representation. Defaults to the default `ConversionMode` value. |

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentOutOfRangeException` | `mode` is not a defined `ConversionMode` value. |

### BigDecimal(decimal)

```csharp
public BigDecimal(decimal value)
```

Initializes a new instance of the `BigDecimal` struct from a `decimal` value. The conversion is exact.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `decimal` | The decimal value to convert. |

## Fields and Static Properties

| Member | Type | Description |
| --- | --- | --- |
| [`NegativeOne`](#negativeone) | `BigDecimal` | Gets the `BigDecimal` value representing negative one (`-1`). |
| [`Zero`](#zero) | `BigDecimal` | Gets the `BigDecimal` value representing zero (`0`). |
| [`One`](#one) | `BigDecimal` | Gets the `BigDecimal` value representing one (`1`). |
| [`Two`](#two) | `BigDecimal` | Gets the `BigDecimal` value representing two (`2`). |
| [`Ten`](#ten) | `BigDecimal` | Gets the `BigDecimal` value representing ten (`10`). |
| [`E`](#e) | `BigDecimal` | Gets the natural logarithmic base e, accurate to 1001 decimal digits. |
| [`Pi`](#pi) | `BigDecimal` | Gets the ratio π of a circle's circumference to its diameter, accurate to 1001 decimal digits. |
| [`Tau`](#tau) | `BigDecimal` | Gets the number of radians in one turn τ, accurate to 1001 decimal digits. |

---

### NegativeOne

```csharp
public static BigDecimal NegativeOne { get; }
```

Gets the `BigDecimal` value representing negative one (`-1`).

### Zero

```csharp
public static BigDecimal Zero { get; }
```

Gets the `BigDecimal` value representing zero (`0`).

### One

```csharp
public static BigDecimal One { get; }
```

Gets the `BigDecimal` value representing one (`1`).

### Two

```csharp
public static BigDecimal Two { get; }
```

Gets the `BigDecimal` value representing two (`2`).

### Ten

```csharp
public static BigDecimal Ten { get; }
```

Gets the `BigDecimal` value representing ten (`10`).

### E

```csharp
public static BigDecimal E { get; }
```

Gets Euler's number e. This value is accurate to a precision of 1001 decimal digits and is initialised once at type load using `CultureInfo.InvariantCulture`.

### Pi

```csharp
public static BigDecimal Pi { get; }
```

Gets the mathematical constant π (pi). This value is accurate to a precision of 1001 decimal digits and is initialised once at type load using `CultureInfo.InvariantCulture`.

### Tau

```csharp
public static BigDecimal Tau { get; }
```

Gets the mathematical constant τ (tau, equal to 2π). This value is accurate to a precision of 1001 decimal digits and is initialised once at type load using `CultureInfo.InvariantCulture`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`UnscaledValue`](#unscaledvalue) | [`BigInteger`](https://learn.microsoft.com/dotnet/api/system.numerics.biginteger) | Gets the unscaled integer significand of the current value. |
| [`Scale`](#scale) | `int` | Gets the number of decimal digits to the right of the decimal point. |

---

### UnscaledValue

```csharp
public BigInteger UnscaledValue { get; }
```

Gets the unscaled integer significand. The numeric value is `UnscaledValue / 10^Scale`.

### Scale

```csharp
public int Scale { get; }
```

Gets the number of decimal digits to the right of the decimal point. Always non-negative.

## Methods

### Static Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Abs(BigDecimal)`](#absbigdecimal) | `BigDecimal` | Returns the absolute value. |
| [`Add(BigDecimal, BigDecimal)`](#addbigdecimal-bigdecimal) | `BigDecimal` | Computes the sum of two values. |
| [`Subtract(BigDecimal, BigDecimal)`](#subtractbigdecimal-bigdecimal) | `BigDecimal` | Computes the difference between two values. |
| [`Multiply(BigDecimal, BigDecimal)`](#multiplybigdecimal-bigdecimal) | `BigDecimal` | Computes the product of two values. |
| [`Divide(BigDecimal, BigDecimal, MidpointRounding)`](#dividebigdecimal-bigdecimal-midpointrounding) | `BigDecimal` | Computes the quotient of two values with optional rounding. |
| [`Mod(BigDecimal, BigDecimal)`](#modbigdecimal-bigdecimal) | `BigDecimal` | Computes the remainder (modulus) of dividing one value by another. |
| [`Pow(BigDecimal, int, MidpointRounding)`](#powbigdecimal-int-midpointrounding) | `BigDecimal` | Raises a value to an integer power. |
| [`UnaryAdd(BigDecimal)`](#unaryaddbigdecimal) | `BigDecimal` | Returns the unary plus of a value (identity). |
| [`UnarySubtract(BigDecimal)`](#unarysubtractbigdecimal) | `BigDecimal` | Returns the unary negation of a value. |
| [`Increment(BigDecimal)`](#incrementbigdecimal) | `BigDecimal` | Increments the integral component by one. |
| [`IncrementFraction(BigDecimal)`](#incrementfractionbigdecimal) | `BigDecimal` | Increments the fractional component by one unit in the last place. |
| [`Decrement(BigDecimal)`](#decrementbigdecimal) | `BigDecimal` | Decrements the integral component by one. |
| [`DecrementFraction(BigDecimal)`](#decrementfractionbigdecimal) | `BigDecimal` | Decrements the fractional component by one unit in the last place. |
| [`Round(BigDecimal, int, MidpointRounding)`](#roundbigdecimal-int-midpointrounding) | `BigDecimal` | Rounds a value to the specified scale. |
| [`Ceiling(BigDecimal)`](#ceilingbigdecimal) | `BigDecimal` | Returns the smallest integral value greater than or equal to the specified value. |
| [`Floor(BigDecimal)`](#floorbigdecimal) | `BigDecimal` | Returns the largest integral value less than or equal to the specified value. |
| [`Truncate(BigDecimal)`](#truncatebigdecimal) | `BigDecimal` | Removes the fractional component, returning only the integral part. |
| [`TrimTrailingZeros(BigDecimal)`](#trimtrailingzerosbigdecimal) | `BigDecimal` | Removes trailing fractional zeros without changing the numeric value. |
| [`SetScale(BigDecimal, int, MidpointRounding)`](#setscalebigdecimal-int-midpointrounding) | `BigDecimal` | Returns a copy of the value with the specified scale. |
| [`NormalizeUnscaledValues(BigDecimal, BigDecimal)`](#normalizeunscaledvaluesbigdecimal-bigdecimal) | `(BigInteger Left, BigInteger Right)` | Returns the two unscaled values aligned to the same scale. |
| [`Compare(BigDecimal, BigDecimal)`](#comparebigdecimal-bigdecimal) | `int` | Compares two values and returns a signed integer indicating their relative order. |
| [`Min(BigDecimal, BigDecimal)`](#minbigdecimal-bigdecimal) | `BigDecimal` | Returns the lesser of two values. |
| [`Max(BigDecimal, BigDecimal)`](#maxbigdecimal-bigdecimal) | `BigDecimal` | Returns the greater of two values. |
| [`MinMax(BigDecimal, BigDecimal)`](#minmaxbigdecimal-bigdecimal) | `(BigDecimal Min, BigDecimal Max)` | Returns the lesser and greater of two values as a tuple. |
| [`MinMagnitude(BigDecimal, BigDecimal)`](#minmagnitudebigdecimal-bigdecimal) | `BigDecimal` | Returns the value with the smaller absolute magnitude. |
| [`MaxMagnitude(BigDecimal, BigDecimal)`](#maxmagnitudebigdecimal-bigdecimal) | `BigDecimal` | Returns the value with the larger absolute magnitude. |
| [`MinMaxMagnitude(BigDecimal, BigDecimal)`](#minmaxmagnitudebigdecimal-bigdecimal) | `(BigDecimal MinMagnitude, BigDecimal MaxMagnitude)` | Returns both values ordered by absolute magnitude. |
| [`MinScale(BigDecimal, BigDecimal)`](#minscalebigdecimal-bigdecimal) | `int` | Returns the smaller of the two scales. |
| [`MaxScale(BigDecimal, BigDecimal)`](#maxscalebigdecimal-bigdecimal) | `int` | Returns the larger of the two scales. |
| [`MinMaxScale(BigDecimal, BigDecimal)`](#minmaxscalebigdecimal-bigdecimal) | `(int Min, int Max)` | Returns both scales ordered from smallest to largest. |
| [`IsInteger(BigDecimal)`](#isintegerbigdecimal) | `bool` | Returns `true` if the value has no fractional part. |
| [`IsEvenInteger(BigDecimal)`](#isevenintegerbigdecimal) | `bool` | Returns `true` if the value is an even integer. |
| [`IsOddInteger(BigDecimal)`](#isoddintegerbigdecimal) | `bool` | Returns `true` if the value is an odd integer. |
| [`IsNegative(BigDecimal)`](#isnegativebigdecimal) | `bool` | Returns `true` if the value is negative. |
| [`IsPositive(BigDecimal)`](#ispositivebigdecimal) | `bool` | Returns `true` if the value is positive. |
| [`IsZero(BigDecimal)`](#iszerobigdecimal) | `bool` | Returns `true` if the value is zero. |
| [`Equals(BigDecimal, BigDecimal)`](#equalsbigdecimal-bigdecimal-1) | `bool` | Compares two values for strict equality (same `UnscaledValue` and `Scale`). |
| [`Equals(BigDecimal, BigDecimal, BigDecimalEqualityComparer)`](#equalsbigdecimal-bigdecimal-bigdecimalequalitycomparer) | `bool` | Compares two values using the specified equality comparer. |
| [`Parse(string, IFormatProvider?)`](#parsestring-iformatprovider) | `BigDecimal` | Parses a `string` into a `BigDecimal`. |
| [`Parse(string, NumberStyles, IFormatProvider?)`](#parsestring-numberstyles-iformatprovider) | `BigDecimal` | Parses a `string` into a `BigDecimal` using the specified number styles. |
| [`Parse(ReadOnlySpan&lt;char&gt;, IFormatProvider?)`](#parsereadonlyspanchar-iformatprovider) | `BigDecimal` | Parses a `ReadOnlySpan<char>` into a `BigDecimal`. |
| [`Parse(ReadOnlySpan&lt;char&gt;, NumberStyles, IFormatProvider?)`](#parsereadonlyspanchar-numberstyles-iformatprovider) | `BigDecimal` | Parses a `ReadOnlySpan<char>` into a `BigDecimal` using the specified number styles. |
| [`TryParse(string?, out BigDecimal)`](#tryparsestring-out-bigdecimal) | `bool` | Attempts to parse a `string` into a `BigDecimal`. |
| [`TryParse(string?, IFormatProvider?, out BigDecimal)`](#tryparsestring-iformatprovider-out-bigdecimal) | `bool` | Attempts to parse a `string` into a `BigDecimal` with a format provider. |
| [`TryParse(string?, NumberStyles, IFormatProvider?, out BigDecimal)`](#tryparsestring-numberstyles-iformatprovider-out-bigdecimal) | `bool` | Attempts to parse a `string` with number styles. |
| [`TryParse(ReadOnlySpan&lt;char&gt;, out BigDecimal)`](#tryparsereadonlyspanchar-out-bigdecimal) | `bool` | Attempts to parse a `ReadOnlySpan<char>` into a `BigDecimal`. |
| [`TryParse(ReadOnlySpan&lt;char&gt;, IFormatProvider?, out BigDecimal)`](#tryparsereadonlyspanchar-iformatprovider-out-bigdecimal) | `bool` | Attempts to parse a `ReadOnlySpan<char>` with a format provider. |
| [`TryParse(ReadOnlySpan&lt;char&gt;, NumberStyles, IFormatProvider?, out BigDecimal)`](#tryparsereadonlyspanchar-numberstyles-iformatprovider-out-bigdecimal) | `bool` | Attempts to parse a `ReadOnlySpan<char>` with number styles. |

### Instance Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`CompareTo(BigDecimal)`](#comparetobigdecimal) | `int` | Compares this instance with another `BigDecimal` value. |
| [`CompareTo(object?)`](#comparetoobject) | `int` | Compares this instance with another object. |
| [`Equals(BigDecimal)`](#equalsbigdecimal) | `bool` | Determines whether this instance is strictly equal to another `BigDecimal`. |
| [`Equals(BigDecimal, BigDecimalEqualityComparer)`](#equalsbigdecimal-bigdecimalequalitycomparer) | `bool` | Determines whether this instance is equal to another `BigDecimal` using the specified comparer. |
| [`Equals(object?)`](#equalsobject) | `bool` | Determines whether this instance is strictly equal to another object. |
| [`Equals(object?, BigDecimalEqualityComparer)`](#equalsobject-bigdecimalequalitycomparer) | `bool` | Determines whether this instance is equal to another object using the specified comparer. |
| [`GetHashCode()`](#gethashcode) | `int` | Returns a hash code based on strict equality (`UnscaledValue` and `Scale`). |
| [`Round(int, MidpointRounding)`](#roundint-midpointrounding) | `BigDecimal` | Rounds this instance to the specified scale. |
| [`Ceiling()`](#ceiling) | `BigDecimal` | Returns the smallest integral value greater than or equal to this instance. |
| [`Floor()`](#floor) | `BigDecimal` | Returns the largest integral value less than or equal to this instance. |
| [`Truncate()`](#truncate) | `BigDecimal` | Returns the integral component of this instance. |
| [`TrimTrailingZeros()`](#trimtrailingzeros) | `BigDecimal` | Returns a copy of this instance with trailing fractional zeros removed. |
| [`SetScale(int, MidpointRounding)`](#setscaleint-midpointrounding) | `BigDecimal` | Returns a copy of this instance with the specified scale. |
| [`ToNumberInfo()`](#tonumberinfo) | [`NumberInfo`](OnixLabs.Numerics.NumberInfo) | Returns the underlying `NumberInfo` representation. |
| [`ToString()`](#tostring) | `string` | Formats this instance using the default `"G"` format and the current culture. |
| [`ToString(string?, IFormatProvider?)`](#tostringstring-iformatprovider) | `string` | Formats this instance using the specified format string and format provider. |
| [`ToString(ReadOnlySpan&lt;char&gt;, IFormatProvider?)`](#tostringreadonlyspanchar-iformatprovider) | `string` | Formats this instance using the specified format span and format provider. |

---

### Abs(BigDecimal)

```csharp
public static BigDecimal Abs(BigDecimal value)
```

Returns the absolute value of the specified `BigDecimal`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `BigDecimal` | The value from which to obtain an absolute value. |

**Returns** — A `BigDecimal` with the same `Scale` and non-negative `UnscaledValue`.

---

### Add(BigDecimal, BigDecimal)

```csharp
public static BigDecimal Add(BigDecimal left, BigDecimal right)
```

Computes the sum of two `BigDecimal` values. The result scale is the maximum of the two operand scales.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `BigDecimal` | The augend. |
| `right` | `BigDecimal` | The addend. |

**Returns** — The sum of `left` and `right`.

---

### Subtract(BigDecimal, BigDecimal)

```csharp
public static BigDecimal Subtract(BigDecimal left, BigDecimal right)
```

Computes the difference between two `BigDecimal` values. The result scale is the maximum of the two operand scales.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `BigDecimal` | The minuend. |
| `right` | `BigDecimal` | The subtrahend. |

**Returns** — The difference between `left` and `right`.

---

### Multiply(BigDecimal, BigDecimal)

```csharp
public static BigDecimal Multiply(BigDecimal left, BigDecimal right)
```

Computes the product of two `BigDecimal` values. The result scale is the sum of the two operand scales.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `BigDecimal` | The multiplicand. |
| `right` | `BigDecimal` | The multiplier. |

**Returns** — The product of `left` and `right`.

---

### Divide(BigDecimal, BigDecimal, MidpointRounding)

```csharp
public static BigDecimal Divide(BigDecimal left, BigDecimal right, MidpointRounding mode = default)
```

Computes the quotient of two `BigDecimal` values. The result has the same scale as `left`. The remainder is rounded using the specified `MidpointRounding` mode.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `BigDecimal` | The dividend. |
| `right` | `BigDecimal` | The divisor. |
| `mode` | `MidpointRounding` | The rounding strategy to apply to the remainder. Defaults to `MidpointRounding.ToEven`. |

**Returns** — The quotient of `left` divided by `right`, rounded using `mode`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `DivideByZeroException` | `right` is zero. |
| `ArgumentOutOfRangeException` | `mode` is not a defined `MidpointRounding` value. |

---

### Mod(BigDecimal, BigDecimal)

```csharp
public static BigDecimal Mod(BigDecimal left, BigDecimal right)
```

Returns the remainder after dividing `left` by `right`. The result scale is the maximum of the two operand scales.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `BigDecimal` | The dividend. |
| `right` | `BigDecimal` | The divisor. |

**Returns** — The remainder of `left` divided by `right`.

---

### Pow(BigDecimal, int, MidpointRounding)

```csharp
public static BigDecimal Pow(BigDecimal value, int exponent, MidpointRounding mode = default)
```

Raises a `BigDecimal` value to an integer power. Negative exponents produce fractional results obtained by dividing `1` by the positive-exponent result, rounded using `mode`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `BigDecimal` | The base. |
| `exponent` | `int` | The exponent. May be negative. |
| `mode` | `MidpointRounding` | The rounding strategy to use when `exponent` is negative. Defaults to `MidpointRounding.ToEven`. |

**Returns** — `value` raised to the power of `exponent`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `DivideByZeroException` | `value` is zero and `exponent` is negative. |

---

### UnaryAdd(BigDecimal)

```csharp
public static BigDecimal UnaryAdd(BigDecimal value)
```

Returns the unary plus of the specified value (identity operation).

**Returns** — `value` unchanged.

---

### UnarySubtract(BigDecimal)

```csharp
public static BigDecimal UnarySubtract(BigDecimal value)
```

Returns the unary negation of the specified value. Preserves the scale.

**Returns** — A `BigDecimal` with the same `Scale` and negated `UnscaledValue`.

---

### Increment(BigDecimal)

```csharp
public static BigDecimal Increment(BigDecimal value)
```

Increments the integral component of `value` by one, preserving the scale.

**Returns** — A new `BigDecimal` incremented by one integral unit.

---

### IncrementFraction(BigDecimal)

```csharp
public static BigDecimal IncrementFraction(BigDecimal value)
```

Increments the fractional component of `value` by one unit in the last place (i.e., adds `10^-Scale`).

**Returns** — A new `BigDecimal` incremented by one unit in the last fractional place.

---

### Decrement(BigDecimal)

```csharp
public static BigDecimal Decrement(BigDecimal value)
```

Decrements the integral component of `value` by one, preserving the scale.

**Returns** — A new `BigDecimal` decremented by one integral unit.

---

### DecrementFraction(BigDecimal)

```csharp
public static BigDecimal DecrementFraction(BigDecimal value)
```

Decrements the fractional component of `value` by one unit in the last place (i.e., subtracts `10^-Scale`).

**Returns** — A new `BigDecimal` decremented by one unit in the last fractional place.

---

### Round(BigDecimal, int, MidpointRounding)

```csharp
public static BigDecimal Round(BigDecimal value, int scale = 0, MidpointRounding mode = default)
```

Rounds `value` to the specified number of fractional digits using the specified midpoint-rounding strategy.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `BigDecimal` | The value to round. |
| `scale` | `int` | The number of decimal places to retain. Defaults to `0`. |
| `mode` | `MidpointRounding` | The rounding strategy. Defaults to `MidpointRounding.ToEven`. |

**Returns** — A `BigDecimal` rounded to `scale` decimal places.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentException` | `scale` is negative. |
| `ArgumentOutOfRangeException` | `mode` is not a defined `MidpointRounding` value. |

---

### Ceiling(BigDecimal)

```csharp
public static BigDecimal Ceiling(BigDecimal value)
```

Returns the smallest integral value greater than or equal to `value` (rounds towards positive infinity).

**Returns** — The ceiling of `value`.

---

### Floor(BigDecimal)

```csharp
public static BigDecimal Floor(BigDecimal value)
```

Returns the largest integral value less than or equal to `value` (rounds towards negative infinity).

**Returns** — The floor of `value`.

---

### Truncate(BigDecimal)

```csharp
public static BigDecimal Truncate(BigDecimal value)
```

Removes the fractional component of `value`, returning only the integer part (rounds towards zero).

**Returns** — The integral component of `value` as a `BigDecimal`.

---

### TrimTrailingZeros(BigDecimal)

```csharp
public static BigDecimal TrimTrailingZeros(BigDecimal value)
```

Removes trailing zeros from the fractional part of `value` without changing the numeric value. The integral part is never affected. Returns `Zero` when `value` is zero.

**Returns** — A `BigDecimal` with no unnecessary trailing fractional zeros.

---

### SetScale(BigDecimal, int, MidpointRounding)

```csharp
public static BigDecimal SetScale(BigDecimal value, int scale, MidpointRounding mode = default)
```

Returns a copy of `value` with the specified scale. If the new scale is larger, trailing zeros are appended. If the new scale is smaller, the value is rounded using `mode`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `BigDecimal` | The value to rescale. |
| `scale` | `int` | The target scale. Must be non-negative. |
| `mode` | `MidpointRounding` | The rounding strategy used when reducing the scale. Defaults to `MidpointRounding.ToEven`. |

**Returns** — A `BigDecimal` with the specified scale.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentException` | `scale` is negative. |
| `ArgumentOutOfRangeException` | `mode` is not a defined `MidpointRounding` value. |

---

### NormalizeUnscaledValues(BigDecimal, BigDecimal)

```csharp
public static (BigInteger Left, BigInteger Right) NormalizeUnscaledValues(BigDecimal left, BigDecimal right)
```

Returns the unscaled values of `left` and `right` both aligned to the larger of the two scales by multiplying the value with the smaller scale by the appropriate power of ten. Useful when implementing arithmetic that requires the two operands to share the same scale.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `BigDecimal` | The left operand. |
| `right` | `BigDecimal` | The right operand. |

**Returns** — A tuple `(BigInteger Left, BigInteger Right)` where both values are expressed at `MaxScale(left, right)`.

---

### Compare(BigDecimal, BigDecimal)

```csharp
public static int Compare(BigDecimal left, BigDecimal right)
```

Compares two `BigDecimal` values and returns a signed integer indicating their relative order. Comparison is purely by numeric value, regardless of scale.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `BigDecimal` | The left operand. |
| `right` | `BigDecimal` | The right operand. |

**Returns** — A negative integer if `left < right`, zero if `left == right`, or a positive integer if `left > right`.

---

### Min(BigDecimal, BigDecimal)

```csharp
public static BigDecimal Min(BigDecimal left, BigDecimal right)
```

**Returns** — The lesser of `left` and `right`.

---

### Max(BigDecimal, BigDecimal)

```csharp
public static BigDecimal Max(BigDecimal left, BigDecimal right)
```

**Returns** — The greater of `left` and `right`.

---

### MinMax(BigDecimal, BigDecimal)

```csharp
public static (BigDecimal Min, BigDecimal Max) MinMax(BigDecimal left, BigDecimal right)
```

**Returns** — A tuple `(Min, Max)` containing the lesser and greater of `left` and `right`.

---

### MinMagnitude(BigDecimal, BigDecimal)

```csharp
public static BigDecimal MinMagnitude(BigDecimal x, BigDecimal y)
```

Returns the operand with the smaller absolute value. When the magnitudes are equal, `x` is returned if `x` is negative; otherwise `y` is returned.

**Returns** — The value with the smaller absolute magnitude.

---

### MaxMagnitude(BigDecimal, BigDecimal)

```csharp
public static BigDecimal MaxMagnitude(BigDecimal x, BigDecimal y)
```

Returns the operand with the larger absolute value. When the magnitudes are equal, `x` is returned if `x` is positive; otherwise `y` is returned.

**Returns** — The value with the larger absolute magnitude.

---

### MinMaxMagnitude(BigDecimal, BigDecimal)

```csharp
public static (BigDecimal MinMagnitude, BigDecimal MaxMagnitude) MinMaxMagnitude(BigDecimal left, BigDecimal right)
```

**Returns** — A tuple `(MinMagnitude, MaxMagnitude)` containing the values ordered by absolute magnitude.

---

### MinScale(BigDecimal, BigDecimal)

```csharp
public static int MinScale(BigDecimal left, BigDecimal right)
```

**Returns** — The smaller of `left.Scale` and `right.Scale`.

---

### MaxScale(BigDecimal, BigDecimal)

```csharp
public static int MaxScale(BigDecimal left, BigDecimal right)
```

**Returns** — The larger of `left.Scale` and `right.Scale`.

---

### MinMaxScale(BigDecimal, BigDecimal)

```csharp
public static (int Min, int Max) MinMaxScale(BigDecimal left, BigDecimal right)
```

**Returns** — A tuple `(Min, Max)` containing the smaller and larger scales of the two operands.

---

### IsInteger(BigDecimal)

```csharp
public static bool IsInteger(BigDecimal value)
```

**Returns** — `true` if `value` has no fractional component; otherwise, `false`.

---

### IsEvenInteger(BigDecimal)

```csharp
public static bool IsEvenInteger(BigDecimal value)
```

**Returns** — `true` if `value` is an integer and its integral part is even; otherwise, `false`.

---

### IsOddInteger(BigDecimal)

```csharp
public static bool IsOddInteger(BigDecimal value)
```

**Returns** — `true` if `value` is an integer and its integral part is odd; otherwise, `false`.

---

### IsNegative(BigDecimal)

```csharp
public static bool IsNegative(BigDecimal value)
```

**Returns** — `true` if `value` is negative; otherwise, `false`.

---

### IsPositive(BigDecimal)

```csharp
public static bool IsPositive(BigDecimal value)
```

**Returns** — `true` if `value` is positive (including zero); otherwise, `false`.

---

### IsZero(BigDecimal)

```csharp
public static bool IsZero(BigDecimal value)
```

**Returns** — `true` if `value` is zero; otherwise, `false`.

---

### Equals(BigDecimal, BigDecimal)

```csharp
public static bool Equals(BigDecimal left, BigDecimal right)
```

Compares two `BigDecimal` values using [`BigDecimalEqualityComparer.Strict`](#bigdecimalequalitycomparer-class). Both the `UnscaledValue` and `Scale` must be identical.

**Returns** — `true` if the values are strictly equal; otherwise, `false`.

---

### Equals(BigDecimal, BigDecimal, BigDecimalEqualityComparer)

```csharp
public static bool Equals(BigDecimal left, BigDecimal right, BigDecimalEqualityComparer comparer)
```

Compares two `BigDecimal` values using the specified equality comparer.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `BigDecimal` | The left operand. |
| `right` | `BigDecimal` | The right operand. |
| `comparer` | `BigDecimalEqualityComparer` | The equality comparer to use. |

**Returns** — `true` if the values are equal under `comparer`; otherwise, `false`.

---

### Parse(string, IFormatProvider?)

```csharp
public static BigDecimal Parse(string value, IFormatProvider? provider = null)
```

Parses the string representation of a decimal number.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string` | The string to parse. |
| `provider` | `IFormatProvider?` | Culture-specific formatting information. Defaults to `CultureInfo.CurrentCulture` when `null`. |

**Returns** — A `BigDecimal` parsed from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` is not in a recognisable decimal format. |

---

### Parse(string, NumberStyles, IFormatProvider?)

```csharp
public static BigDecimal Parse(string value, NumberStyles style, IFormatProvider? provider = null)
```

Parses the string representation of a decimal number using the specified number styles.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string` | The string to parse. |
| `style` | `NumberStyles` | A bitwise combination of number styles allowed in `value`. |
| `provider` | `IFormatProvider?` | Culture-specific formatting information. |

**Returns** — A `BigDecimal` parsed from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` is not in a recognisable format under `style`. |

---

### Parse(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
public static BigDecimal Parse(ReadOnlySpan<char> value, IFormatProvider? provider = null)
```

Parses a `ReadOnlySpan<char>` representation of a decimal number.

**Returns** — A `BigDecimal` parsed from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` is not in a recognisable decimal format. |

---

### Parse(ReadOnlySpan&lt;char&gt;, NumberStyles, IFormatProvider?)

```csharp
public static BigDecimal Parse(ReadOnlySpan<char> value, NumberStyles style, IFormatProvider? provider = null)
```

Parses a `ReadOnlySpan<char>` using the specified number styles.

**Returns** — A `BigDecimal` parsed from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` is not in a recognisable format under `style`. |

---

### TryParse(string?, out BigDecimal)

```csharp
public static bool TryParse(string? value, out BigDecimal result)
```

Attempts to parse `value` using `CultureInfo.CurrentCulture`.

**Returns** — `true` if parsing succeeded; otherwise, `false`. When `false`, `result` is `default`.

---

### TryParse(string?, IFormatProvider?, out BigDecimal)

```csharp
public static bool TryParse(string? value, IFormatProvider? provider, out BigDecimal result)
```

Attempts to parse `value` using the specified format provider.

**Returns** — `true` if parsing succeeded; otherwise, `false`.

---

### TryParse(string?, NumberStyles, IFormatProvider?, out BigDecimal)

```csharp
public static bool TryParse(string? value, NumberStyles style, IFormatProvider? provider, out BigDecimal result)
```

Attempts to parse `value` using the specified number styles and format provider.

**Returns** — `true` if parsing succeeded; otherwise, `false`.

---

### TryParse(ReadOnlySpan&lt;char&gt;, out BigDecimal)

```csharp
public static bool TryParse(ReadOnlySpan<char> value, out BigDecimal result)
```

Attempts to parse a `ReadOnlySpan<char>` using `CultureInfo.CurrentCulture`.

**Returns** — `true` if parsing succeeded; otherwise, `false`.

---

### TryParse(ReadOnlySpan&lt;char&gt;, IFormatProvider?, out BigDecimal)

```csharp
public static bool TryParse(ReadOnlySpan<char> value, IFormatProvider? provider, out BigDecimal result)
```

Attempts to parse a `ReadOnlySpan<char>` using the specified format provider.

**Returns** — `true` if parsing succeeded; otherwise, `false`.

---

### TryParse(ReadOnlySpan&lt;char&gt;, NumberStyles, IFormatProvider?, out BigDecimal)

```csharp
public static bool TryParse(ReadOnlySpan<char> value, NumberStyles style, IFormatProvider? provider, out BigDecimal result)
```

Attempts to parse a `ReadOnlySpan<char>` using the specified number styles and format provider.

**Returns** — `true` if parsing succeeded; otherwise, `false`.

---

### CompareTo(BigDecimal)

```csharp
public int CompareTo(BigDecimal other)
```

Compares the current instance with another `BigDecimal` value. Delegates to [`BigDecimalOrdinalityComparer.Default`](#bigdecimalordinalitycomparer-class).

**Returns** — A negative integer if this instance precedes `other`, zero if they are equal in value, or a positive integer if this instance follows `other`.

---

### CompareTo(object?)

```csharp
public int CompareTo(object? obj)
```

Compares the current instance with another object. Behaves as [`CompareTo(BigDecimal)`](#comparetobigdecimal) when `obj` is a `BigDecimal`.

**Returns** — A signed integer indicating the relative order of the instances.

---

### Equals(BigDecimal)

```csharp
public bool Equals(BigDecimal other)
```

Compares this instance with `other` using [`BigDecimalEqualityComparer.Strict`](#bigdecimalequalitycomparer-class). Both `UnscaledValue` and `Scale` must match.

**Returns** — `true` if strictly equal; otherwise, `false`.

---

### Equals(BigDecimal, BigDecimalEqualityComparer)

```csharp
public bool Equals(BigDecimal other, BigDecimalEqualityComparer comparer)
```

Compares this instance with `other` using the specified equality comparer.

**Returns** — `true` if equal under `comparer`; otherwise, `false`.

---

### Equals(object?)

```csharp
public override bool Equals(object? obj)
```

Determines whether this instance is strictly equal to another object. Returns `true` only when `obj` is a `BigDecimal` with the same `UnscaledValue` and `Scale`.

**Returns** — `true` if `obj` is an equal `BigDecimal`; otherwise, `false`.

---

### Equals(object?, BigDecimalEqualityComparer)

```csharp
public bool Equals(object? obj, BigDecimalEqualityComparer comparer)
```

Determines whether this instance is equal to another object using the specified equality comparer.

**Returns** — `true` if `obj` is a `BigDecimal` that is equal to this instance under `comparer`; otherwise, `false`.

---

### GetHashCode()

```csharp
public override int GetHashCode()
```

Returns a hash code for the current instance. The hash is computed using [`BigDecimalEqualityComparer.Strict`](#bigdecimalequalitycomparer-class), incorporating both `UnscaledValue` and `Scale`.

**Returns** — A 32-bit signed integer hash code.

---

### Round(int, MidpointRounding)

```csharp
public BigDecimal Round(int scale = 0, MidpointRounding mode = default)
```

Rounds this instance to the specified scale. Delegates to [`Round(BigDecimal, int, MidpointRounding)`](#roundbigdecimal-int-midpointrounding).

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentException` | `scale` is negative. |
| `ArgumentOutOfRangeException` | `mode` is not a defined `MidpointRounding` value. |

---

### Ceiling()

```csharp
public BigDecimal Ceiling()
```

Returns the smallest integral value greater than or equal to this instance.

**Returns** — The ceiling of this instance.

---

### Floor()

```csharp
public BigDecimal Floor()
```

Returns the largest integral value less than or equal to this instance.

**Returns** — The floor of this instance.

---

### Truncate()

```csharp
public BigDecimal Truncate()
```

Removes the fractional component, returning only the integral part.

**Returns** — The integral component of this instance.

---

### TrimTrailingZeros()

```csharp
public BigDecimal TrimTrailingZeros()
```

Removes trailing zeros from the fractional part of this instance.

**Returns** — A `BigDecimal` with no unnecessary trailing fractional zeros.

---

### SetScale(int, MidpointRounding)

```csharp
public BigDecimal SetScale(int scale, MidpointRounding mode = default)
```

Returns a copy of this instance with the specified scale. Delegates to [`SetScale(BigDecimal, int, MidpointRounding)`](#setscalebigdecimal-int-midpointrounding).

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentException` | `scale` is negative. |
| `ArgumentOutOfRangeException` | `mode` is not a defined `MidpointRounding` value. |

---

### ToNumberInfo()

```csharp
public NumberInfo ToNumberInfo()
```

Returns the underlying [`NumberInfo`](OnixLabs.Numerics.NumberInfo) value that backs this `BigDecimal` instance.

**Returns** — A `NumberInfo` representing the current value.

---

### ToString()

```csharp
public override string ToString()
```

Formats this instance using the `"G"` format string and `CultureInfo.CurrentCulture`.

**Returns** — A string representation of this value in general format.

---

### ToString(string?, IFormatProvider?)

```csharp
public string ToString(string? format, IFormatProvider? formatProvider = null)
```

Formats this instance using the specified format string and format provider. Supported format specifiers are `C`, `D`, `E`, `F`, `G`, `N`, `P`, `R`, and `X`.

| Parameter | Type | Description |
| --- | --- | --- |
| `format` | `string?` | A standard numeric format string, or `null` to use `"G"`. |
| `formatProvider` | `IFormatProvider?` | Culture-specific formatting information. Defaults to `CultureInfo.CurrentCulture` when `null`. |

**Returns** — A formatted string representation of this value.

---

### ToString(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
public string ToString(ReadOnlySpan<char> format, IFormatProvider? formatProvider = null)
```

Formats this instance using the specified format span and format provider. Supported format specifiers are `C`, `D`, `E`, `F`, `G`, `N`, `P`, `R`, and `X`.

| Parameter | Type | Description |
| --- | --- | --- |
| `format` | `ReadOnlySpan<char>` | A standard numeric format span. |
| `formatProvider` | `IFormatProvider?` | Culture-specific formatting information. Defaults to `CultureInfo.CurrentCulture` when `null`. |

**Returns** — A formatted string representation of this value.

## Operators

| Operator | Description |
| --- | --- |
| [`operator +(BigDecimal, BigDecimal)`](#operator-bigdecimal-bigdecimal) | Computes the sum (delegates to `Add`). |
| [`operator -(BigDecimal, BigDecimal)`](#operator--bigdecimal-bigdecimal) | Computes the difference (delegates to `Subtract`). |
| [`operator *(BigDecimal, BigDecimal)`](#operator-bigdecimal-bigdecimal-1) | Computes the product (delegates to `Multiply`). |
| [`operator /(BigDecimal, BigDecimal)`](#operator-bigdecimal-bigdecimal-2) | Computes the quotient (delegates to `Divide` with `MidpointRounding.ToEven`). |
| [`operator %(BigDecimal, BigDecimal)`](#operator-bigdecimal-bigdecimal-3) | Computes the remainder (delegates to `Mod`). |
| [`operator +(BigDecimal)`](#operator-bigdecimal) | Unary plus (delegates to `UnaryAdd`). |
| [`operator -(BigDecimal)`](#operator--bigdecimal) | Unary negation (delegates to `UnarySubtract`). |
| [`operator ++(BigDecimal)`](#operator-bigdecimal-1) | Increments the integral component (delegates to `Increment`). |
| [`operator --(BigDecimal)`](#operator---bigdecimal) | Decrements the integral component (delegates to `Decrement`). |
| [`operator ==(BigDecimal, BigDecimal)`](#operator-bigdecimal-bigdecimal-4) | Semantic equality (delegates to `Equals` with `BigDecimalEqualityComparer.Semantic`). |
| [`operator !=(BigDecimal, BigDecimal)`](#operator-bigdecimal-bigdecimal-5) | Semantic inequality. |
| [`operator <(BigDecimal, BigDecimal)`](#operator-bigdecimal-bigdecimal-6) | Returns `true` if `left` is less than `right`. |
| [`operator <=(BigDecimal, BigDecimal)`](#operator-bigdecimal-bigdecimal-7) | Returns `true` if `left` is less than or equal to `right`. |
| [`operator >(BigDecimal, BigDecimal)`](#operator-bigdecimal-bigdecimal-8) | Returns `true` if `left` is greater than `right`. |
| [`operator >=(BigDecimal, BigDecimal)`](#operator-bigdecimal-bigdecimal-9) | Returns `true` if `left` is greater than or equal to `right`. |
| [`implicit operator BigDecimal(BigInteger)`](#implicit-operator-bigdecimalbiginteger) | Widens a `BigInteger` to `BigDecimal`. |
| [`implicit operator BigDecimal(sbyte)`](#implicit-operator-bigdecimalsbyte) | Widens an `sbyte` to `BigDecimal`. |
| [`implicit operator BigDecimal(byte)`](#implicit-operator-bigdecimalbyte) | Widens a `byte` to `BigDecimal`. |
| [`implicit operator BigDecimal(short)`](#implicit-operator-bigdecimalshort) | Widens a `short` to `BigDecimal`. |
| [`implicit operator BigDecimal(ushort)`](#implicit-operator-bigdecimalushort) | Widens a `ushort` to `BigDecimal`. |
| [`implicit operator BigDecimal(int)`](#implicit-operator-bigdecimalint) | Widens an `int` to `BigDecimal`. |
| [`implicit operator BigDecimal(uint)`](#implicit-operator-bigdecimaluint) | Widens a `uint` to `BigDecimal`. |
| [`implicit operator BigDecimal(long)`](#implicit-operator-bigdecimallong) | Widens a `long` to `BigDecimal`. |
| [`implicit operator BigDecimal(ulong)`](#implicit-operator-bigdecimalulong) | Widens a `ulong` to `BigDecimal`. |
| [`implicit operator BigDecimal(Int128)`](#implicit-operator-bigdecimalint128) | Widens an `Int128` to `BigDecimal`. |
| [`implicit operator BigDecimal(UInt128)`](#implicit-operator-bigdecimaluint128) | Widens a `UInt128` to `BigDecimal`. |
| [`implicit operator BigDecimal(float)`](#implicit-operator-bigdecimalfloat) | Converts a `float` to `BigDecimal` (default `ConversionMode`). |
| [`implicit operator BigDecimal(double)`](#implicit-operator-bigdecimaldouble) | Converts a `double` to `BigDecimal` (default `ConversionMode`). |
| [`implicit operator BigDecimal(decimal)`](#implicit-operator-bigdecimaldecimal) | Converts a `decimal` to `BigDecimal` (exact). |
| [`explicit operator BigInteger(BigDecimal)`](#explicit-operator-bigintegerbigdecimal) | Extracts the integral part as a `BigInteger`. |
| [`explicit operator sbyte(BigDecimal)`](#explicit-operator-sbytebigdecimal) | Truncates to `sbyte`; throws `OverflowException` on range violation. |
| [`explicit operator byte(BigDecimal)`](#explicit-operator-bytebigdecimal) | Truncates to `byte`; throws `OverflowException` on range violation. |
| [`explicit operator short(BigDecimal)`](#explicit-operator-shortbigdecimal) | Truncates to `short`; throws `OverflowException` on range violation. |
| [`explicit operator ushort(BigDecimal)`](#explicit-operator-ushortbigdecimal) | Truncates to `ushort`; throws `OverflowException` on range violation. |
| [`explicit operator int(BigDecimal)`](#explicit-operator-intbigdecimal) | Truncates to `int`; throws `OverflowException` on range violation. |
| [`explicit operator uint(BigDecimal)`](#explicit-operator-uintbigdecimal) | Truncates to `uint`; throws `OverflowException` on range violation. |
| [`explicit operator long(BigDecimal)`](#explicit-operator-longbigdecimal) | Truncates to `long`; throws `OverflowException` on range violation. |
| [`explicit operator ulong(BigDecimal)`](#explicit-operator-ulongbigdecimal) | Truncates to `ulong`; throws `OverflowException` on range violation. |
| [`explicit operator Int128(BigDecimal)`](#explicit-operator-int128bigdecimal) | Truncates to `Int128`; throws `OverflowException` on range violation. |
| [`explicit operator UInt128(BigDecimal)`](#explicit-operator-uint128bigdecimal) | Truncates to `UInt128`; throws `OverflowException` on range violation. |
| [`explicit operator float(BigDecimal)`](#explicit-operator-floatbigdecimal) | Converts to `float`; throws `OverflowException` on range violation. |
| [`explicit operator double(BigDecimal)`](#explicit-operator-doublebigdecimal) | Converts to `double`; throws `OverflowException` on range violation. |
| [`explicit operator decimal(BigDecimal)`](#explicit-operator-decimalbigdecimal) | Converts to `decimal`; throws `OverflowException` on range violation. |

---

### operator +(BigDecimal, BigDecimal)

```csharp
public static BigDecimal operator +(BigDecimal left, BigDecimal right)
```

Computes the sum of `left` and `right`. Delegates to [`Add`](#addbigdecimal-bigdecimal).

---

### operator -(BigDecimal, BigDecimal)

```csharp
public static BigDecimal operator -(BigDecimal left, BigDecimal right)
```

Computes the difference of `left` minus `right`. Delegates to [`Subtract`](#subtractbigdecimal-bigdecimal).

---

### operator *(BigDecimal, BigDecimal)

```csharp
public static BigDecimal operator *(BigDecimal left, BigDecimal right)
```

Computes the product of `left` and `right`. Delegates to [`Multiply`](#multiplybigdecimal-bigdecimal).

---

### operator /(BigDecimal, BigDecimal)

```csharp
public static BigDecimal operator /(BigDecimal left, BigDecimal right)
```

Computes the quotient of `left` divided by `right` using `MidpointRounding.ToEven`. Delegates to [`Divide`](#dividebigdecimal-bigdecimal-midpointrounding).

---

### operator %(BigDecimal, BigDecimal)

```csharp
public static BigDecimal operator %(BigDecimal left, BigDecimal right)
```

Computes the remainder of `left` divided by `right`. Delegates to [`Mod`](#modbigdecimal-bigdecimal).

---

### operator +(BigDecimal)

```csharp
public static BigDecimal operator +(BigDecimal value)
```

Unary plus. Returns `value` unchanged. Delegates to [`UnaryAdd`](#unaryaddbigdecimal).

---

### operator -(BigDecimal)

```csharp
public static BigDecimal operator -(BigDecimal value)
```

Unary negation. Delegates to [`UnarySubtract`](#unarysubtractbigdecimal).

---

### operator ++(BigDecimal)

```csharp
public static BigDecimal operator ++(BigDecimal value)
```

Increments the integral component by one. Delegates to [`Increment`](#incrementbigdecimal).

---

### operator --(BigDecimal)

```csharp
public static BigDecimal operator --(BigDecimal value)
```

Decrements the integral component by one. Delegates to [`Decrement`](#decrementbigdecimal).

---

### operator ==(BigDecimal, BigDecimal)

```csharp
public static bool operator ==(BigDecimal left, BigDecimal right)
```

Determines whether `left` and `right` are semantically equal (same numeric value, regardless of scale). Delegates to `Equals(left, right, BigDecimalEqualityComparer.Semantic)`.

---

### operator !=(BigDecimal, BigDecimal)

```csharp
public static bool operator !=(BigDecimal left, BigDecimal right)
```

Determines whether `left` and `right` are not semantically equal.

---

### operator &lt;(BigDecimal, BigDecimal)

```csharp
public static bool operator <(BigDecimal left, BigDecimal right)
```

Returns `true` if `left` is less than `right`.

---

### operator &lt;=(BigDecimal, BigDecimal)

```csharp
public static bool operator <=(BigDecimal left, BigDecimal right)
```

Returns `true` if `left` is less than or equal to `right`.

---

### operator &gt;(BigDecimal, BigDecimal)

```csharp
public static bool operator >(BigDecimal left, BigDecimal right)
```

Returns `true` if `left` is greater than `right`.

---

### operator &gt;=(BigDecimal, BigDecimal)

```csharp
public static bool operator >=(BigDecimal left, BigDecimal right)
```

Returns `true` if `left` is greater than or equal to `right`.

---

### implicit operator BigDecimal(BigInteger)

```csharp
public static implicit operator BigDecimal(BigInteger value)
```

Widens a [`BigInteger`](https://learn.microsoft.com/dotnet/api/system.numerics.biginteger) to a `BigDecimal` with scale `0`.

---

### implicit operator BigDecimal(sbyte)

```csharp
public static implicit operator BigDecimal(sbyte value)
```

Widens an `sbyte` to a `BigDecimal` with scale `0`.

---

### implicit operator BigDecimal(byte)

```csharp
public static implicit operator BigDecimal(byte value)
```

Widens a `byte` to a `BigDecimal` with scale `0`.

---

### implicit operator BigDecimal(short)

```csharp
public static implicit operator BigDecimal(short value)
```

Widens a `short` to a `BigDecimal` with scale `0`.

---

### implicit operator BigDecimal(ushort)

```csharp
public static implicit operator BigDecimal(ushort value)
```

Widens a `ushort` to a `BigDecimal` with scale `0`.

---

### implicit operator BigDecimal(int)

```csharp
public static implicit operator BigDecimal(int value)
```

Widens an `int` to a `BigDecimal` with scale `0`.

---

### implicit operator BigDecimal(uint)

```csharp
public static implicit operator BigDecimal(uint value)
```

Widens a `uint` to a `BigDecimal` with scale `0`.

---

### implicit operator BigDecimal(long)

```csharp
public static implicit operator BigDecimal(long value)
```

Widens a `long` to a `BigDecimal` with scale `0`.

---

### implicit operator BigDecimal(ulong)

```csharp
public static implicit operator BigDecimal(ulong value)
```

Widens a `ulong` to a `BigDecimal` with scale `0`.

---

### implicit operator BigDecimal(Int128)

```csharp
public static implicit operator BigDecimal(Int128 value)
```

Widens an `Int128` to a `BigDecimal` with scale `0`.

---

### implicit operator BigDecimal(UInt128)

```csharp
public static implicit operator BigDecimal(UInt128 value)
```

Widens a `UInt128` to a `BigDecimal` with scale `0`.

---

### implicit operator BigDecimal(float)

```csharp
public static implicit operator BigDecimal(float value)
```

Converts a `float` to a `BigDecimal` using the default `ConversionMode`.

---

### implicit operator BigDecimal(double)

```csharp
public static implicit operator BigDecimal(double value)
```

Converts a `double` to a `BigDecimal` using the default `ConversionMode`.

---

### implicit operator BigDecimal(decimal)

```csharp
public static implicit operator BigDecimal(decimal value)
```

Converts a `decimal` to a `BigDecimal` exactly.

---

### explicit operator BigInteger(BigDecimal)

```csharp
public static explicit operator BigInteger(BigDecimal value)
```

Extracts the integral part of `value` as a [`BigInteger`](https://learn.microsoft.com/dotnet/api/system.numerics.biginteger). The fractional component is discarded. This conversion never throws.

---

### explicit operator sbyte(BigDecimal)

```csharp
public static explicit operator sbyte(BigDecimal value)
```

Truncates the fractional part and converts the integral component to `sbyte`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `OverflowException` | The integral component is outside the range of `sbyte`. |

---

### explicit operator byte(BigDecimal)

```csharp
public static explicit operator byte(BigDecimal value)
```

Truncates and converts to `byte`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `OverflowException` | The integral component is outside the range of `byte`. |

---

### explicit operator short(BigDecimal)

```csharp
public static explicit operator short(BigDecimal value)
```

Truncates and converts to `short`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `OverflowException` | The integral component is outside the range of `short`. |

---

### explicit operator ushort(BigDecimal)

```csharp
public static explicit operator ushort(BigDecimal value)
```

Truncates and converts to `ushort`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `OverflowException` | The integral component is outside the range of `ushort`. |

---

### explicit operator int(BigDecimal)

```csharp
public static explicit operator int(BigDecimal value)
```

Truncates and converts to `int`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `OverflowException` | The integral component is outside the range of `int`. |

---

### explicit operator uint(BigDecimal)

```csharp
public static explicit operator uint(BigDecimal value)
```

Truncates and converts to `uint`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `OverflowException` | The integral component is outside the range of `uint`. |

---

### explicit operator long(BigDecimal)

```csharp
public static explicit operator long(BigDecimal value)
```

Truncates and converts to `long`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `OverflowException` | The integral component is outside the range of `long`. |

---

### explicit operator ulong(BigDecimal)

```csharp
public static explicit operator ulong(BigDecimal value)
```

Truncates and converts to `ulong`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `OverflowException` | The integral component is outside the range of `ulong`. |

---

### explicit operator Int128(BigDecimal)

```csharp
public static explicit operator Int128(BigDecimal value)
```

Truncates and converts to `Int128`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `OverflowException` | The integral component is outside the range of `Int128`. |

---

### explicit operator UInt128(BigDecimal)

```csharp
public static explicit operator UInt128(BigDecimal value)
```

Truncates and converts to `UInt128`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `OverflowException` | The integral component is outside the range of `UInt128`. |

---

### explicit operator float(BigDecimal)

```csharp
public static explicit operator float(BigDecimal value)
```

Converts a `BigDecimal` to `float` via a round-trip through `"E"` format with `CultureInfo.InvariantCulture`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `OverflowException` | The value is outside the range of `float`. |

---

### explicit operator double(BigDecimal)

```csharp
public static explicit operator double(BigDecimal value)
```

Converts a `BigDecimal` to `double` via a round-trip through `"E"` format with `CultureInfo.InvariantCulture`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `OverflowException` | The value is outside the range of `double`. |

---

### explicit operator decimal(BigDecimal)

```csharp
public static explicit operator decimal(BigDecimal value)
```

Converts a `BigDecimal` to `decimal` via a round-trip through `"E"` format with `CultureInfo.InvariantCulture`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `OverflowException` | The value is outside the range of `decimal`. |

---

## BigDecimalEqualityComparer Class

Provides equality comparison for `BigDecimal` values. Two concrete strategies are available as static fields: [`Strict`](#strict) and [`Semantic`](#semantic). The class is `abstract` with a private constructor; the only instances are the two pre-built fields, and all user-defined strategies are served through the `comparer` parameter overloads on `BigDecimal`.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Numerics` |
| **Assembly** | OnixLabs.Numerics.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)) |
| **Implements** | `IEqualityComparer<BigDecimal>`, `IEqualityComparer` |

### Definition

```csharp
public abstract class BigDecimalEqualityComparer : IEqualityComparer<BigDecimal>, IEqualityComparer
```

### Fields

| Member | Type | Description |
| --- | --- | --- |
| [`Strict`](#strict) | `BigDecimalEqualityComparer` | Compares both `UnscaledValue` and `Scale`; `1.20 ≠ 1.2`. |
| [`Semantic`](#semantic) | `BigDecimalEqualityComparer` | Compares by numeric value only; `1.20 == 1.2`. |

---

#### Strict

```csharp
public static readonly BigDecimalEqualityComparer Strict;
```

An equality comparer that requires both `UnscaledValue` and `Scale` to be identical. Used by `BigDecimal.Equals(BigDecimal)`, `BigDecimal.GetHashCode()`, and `BigDecimal.Equals(BigDecimal, BigDecimal)`.

---

#### Semantic

```csharp
public static readonly BigDecimalEqualityComparer Semantic;
```

An equality comparer that considers two `BigDecimal` values equal when they represent the same numeric value, regardless of scale. Used by `operator ==` and `operator !=`.

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Equals(BigDecimal, BigDecimal)`](#equalsbigdecimal-bigdecimal-1) | `bool` | Determines whether two `BigDecimal` values are equal. |
| [`GetHashCode(BigDecimal)`](#gethashcodebigdecimal) | `int` | Returns a hash code for the specified `BigDecimal` value. |
| [`Equals(object?, object?)`](#equalsobject-object) | `bool` | Determines whether two objects are equal. |
| [`GetHashCode(object)`](#gethashcodeobject) | `int` | Returns a hash code for the specified object. |

---

#### Equals(BigDecimal, BigDecimal)

```csharp
public abstract bool Equals(BigDecimal x, BigDecimal y)
```

Determines whether the two specified `BigDecimal` values are equal according to the comparer's strategy.

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `BigDecimal` | The first value to compare. |
| `y` | `BigDecimal` | The second value to compare. |

**Returns** — `true` if the values are equal; otherwise, `false`.

---

#### GetHashCode(BigDecimal)

```csharp
public abstract int GetHashCode(BigDecimal obj)
```

Returns a hash code for the specified `BigDecimal` value, consistent with the comparer's equality strategy.

| Parameter | Type | Description |
| --- | --- | --- |
| `obj` | `BigDecimal` | The value for which to compute a hash code. |

**Returns** — A 32-bit signed integer hash code.

---

#### Equals(object?, object?)

```csharp
public new bool Equals(object? x, object? y)
```

Determines whether the two specified objects are equal. Returns `true` only when both `x` and `y` are `BigDecimal` values that are equal under this comparer's strategy.

**Returns** — `true` if both are equal `BigDecimal` values; otherwise, `false`.

---

#### GetHashCode(object)

```csharp
public int GetHashCode(object obj)
```

Returns a hash code for the specified object. Delegates to [`GetHashCode(BigDecimal)`](#gethashcodebigdecimal) when `obj` is a `BigDecimal`; otherwise delegates to `object.GetHashCode()`.

**Returns** — A 32-bit signed integer hash code.

---

## BigDecimalOrdinalityComparer Class

Provides ordinal (ordering) comparison for `BigDecimal` values. The single instance is available via the [`Default`](#default) field. Ordering is always semantic, comparing the underlying numeric values regardless of scale.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Numerics` |
| **Assembly** | OnixLabs.Numerics.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)) |
| **Implements** | `IComparer<BigDecimal>`, `IComparer` |

### Definition

```csharp
public sealed class BigDecimalOrdinalityComparer : IComparer<BigDecimal>, IComparer
```

### Fields

| Member | Type | Description |
| --- | --- | --- |
| [`Default`](#default) | `BigDecimalOrdinalityComparer` | The single shared instance of the ordinal comparer. |

---

#### Default

```csharp
public static readonly BigDecimalOrdinalityComparer Default;
```

The default ordinal comparer for `BigDecimal` values. This is the only publicly accessible instance; the constructor is private.

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Compare(BigDecimal, BigDecimal)`](#comparebigdecimal-bigdecimal-1) | `int` | Compares two `BigDecimal` values by numeric value. |
| [`Compare(object?, object?)`](#compareobject-object) | `int` | Compares two objects assumed to be `BigDecimal` values. |
| [`IsEqual(BigDecimal, BigDecimal)`](#isequalbigdecimal-bigdecimal) | `bool` | Returns `true` if the two values are numerically equal. |
| [`IsGreaterThan(BigDecimal, BigDecimal)`](#isgreaterthanbigdecimal-bigdecimal) | `bool` | Returns `true` if `left` is greater than `right`. |
| [`IsGreaterThanOrEqual(BigDecimal, BigDecimal)`](#isgreaterthanorequalbigdecimal-bigdecimal) | `bool` | Returns `true` if `left` is greater than or equal to `right`. |
| [`IsLessThan(BigDecimal, BigDecimal)`](#islessthanbigdecimal-bigdecimal) | `bool` | Returns `true` if `left` is less than `right`. |
| [`IsLessThanOrEqual(BigDecimal, BigDecimal)`](#islessthanorequalbigdecimal-bigdecimal) | `bool` | Returns `true` if `left` is less than or equal to `right`. |

---

#### Compare(BigDecimal, BigDecimal)

```csharp
public int Compare(BigDecimal x, BigDecimal y)
```

Compares two `BigDecimal` values and returns a signed integer indicating their relative order. Delegates to `NumberInfoOrdinalityComparer.Default`.

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `BigDecimal` | The first value to compare. |
| `y` | `BigDecimal` | The second value to compare. |

**Returns** — A negative integer if `x < y`, zero if `x == y`, or a positive integer if `x > y`.

---

#### Compare(object?, object?)

```csharp
public int Compare(object? x, object? y)
```

Compares two objects. Both must be `BigDecimal` values.

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `object?` | The first value to compare. |
| `y` | `object?` | The second value to compare. |

**Returns** — A signed integer indicating the relative order of the two values.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentException` | `x` or `y` is not of type `BigDecimal`. |

---

#### IsEqual(BigDecimal, BigDecimal)

```csharp
public bool IsEqual(BigDecimal left, BigDecimal right)
```

**Returns** — `true` if `left` and `right` are numerically equal; otherwise, `false`.

---

#### IsGreaterThan(BigDecimal, BigDecimal)

```csharp
public bool IsGreaterThan(BigDecimal left, BigDecimal right)
```

**Returns** — `true` if `left` is greater than `right`; otherwise, `false`.

---

#### IsGreaterThanOrEqual(BigDecimal, BigDecimal)

```csharp
public bool IsGreaterThanOrEqual(BigDecimal left, BigDecimal right)
```

**Returns** — `true` if `left` is greater than or equal to `right`; otherwise, `false`.

---

#### IsLessThan(BigDecimal, BigDecimal)

```csharp
public bool IsLessThan(BigDecimal left, BigDecimal right)
```

**Returns** — `true` if `left` is less than `right`; otherwise, `false`.

---

#### IsLessThanOrEqual(BigDecimal, BigDecimal)

```csharp
public bool IsLessThanOrEqual(BigDecimal left, BigDecimal right)
```

**Returns** — `true` if `left` is less than or equal to `right`; otherwise, `false`.

---

## See Also

- [OnixLabs.Numerics](OnixLabs.Numerics)
- [Home](Home)
- [OnixLabs.Numerics.NumberInfo](OnixLabs.Numerics.NumberInfo)
- [OnixLabs.Numerics.NumericsExtensions](OnixLabs.Numerics.NumericsExtensions)
- [OnixLabs.Core.ValueSemantics](OnixLabs.Core.ValueSemantics)
- [OnixLabs.Numerics on NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)
