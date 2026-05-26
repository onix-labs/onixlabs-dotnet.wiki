# NumberInfo Struct

Represents component information about a rational number, decomposing it into its constituent parts: unscaled value, scale, significand, exponent, sign, and precision.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Numerics` |
| **Assembly** | OnixLabs.Numerics.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)) |
| **Inheritance** | `object` → [`ValueType`](https://learn.microsoft.com/en-us/dotnet/api/system.valuetype) → `NumberInfo` |
| **Implements** | `IValueEquatable<NumberInfo>`, `IValueComparable<NumberInfo>`, `ISpanParsable<NumberInfo>`, `IFormattable` |

## Definition

```csharp
public readonly partial struct NumberInfo :
    IValueEquatable<NumberInfo>,
    IValueComparable<NumberInfo>,
    ISpanParsable<NumberInfo>,
    IFormattable
```

## Remarks

`NumberInfo` captures the internal representation of a rational number as a pair of values: an **unscaled value** (a [`BigInteger`](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.biginteger) that includes all significant digits and any trailing zeros) and a **scale** (a non-negative integer indicating how many digits from the right of the unscaled value form the fractional part). From these two values all other properties — `Significand`, `Exponent`, `Precision`, and `Sign` — are derived on demand.

`NumberInfo` is the underlying representation used by [`BigDecimal`](OnixLabs.Numerics.BigDecimal). The `BigDecimal.ToNumberInfo()` method exposes this representation, and every numeric type in `OnixLabs.Numerics` provides a `ToNumberInfo()` extension method via [`NumericsExtensions`](OnixLabs.Numerics.NumericsExtensions).

### Strict vs Semantic equality

`NumberInfo` distinguishes two equality modes:

- **Strict equality** — two values are equal only when their `UnscaledValue` and `Scale` are both identical. For example, `1.20` and `1.2` are *not* strictly equal because their unscaled values differ (`120` vs `12`). This is the mode used by `Equals(NumberInfo)`, `Equals(object?)`, and `GetHashCode()`.
- **Semantic equality** — two values are equal when they represent the same mathematical quantity, regardless of trailing zeros or scale. `1.20` and `1.2` *are* semantically equal. This is the mode used by the `==` and `!=` operators.

Both modes are exposed through the [`NumberInfoEqualityComparer`](#numberinfoequalitycomparer-class) type.

> **Note**
> The static `Equals(NumberInfo, NumberInfo)` overload and the `Equals(NumberInfo, NumberInfoEqualityComparer)` family allow callers to choose the comparer explicitly.

## Examples

### Inspecting component parts

```csharp
using OnixLabs.Numerics;

NumberInfo info = NumberInfo.Parse("123.450");

Console.WriteLine(info.UnscaledValue); // 123450
Console.WriteLine(info.Scale);         // 3
Console.WriteLine(info.Significand);   // 12345
Console.WriteLine(info.Exponent);      // -2
Console.WriteLine(info.Precision);     // 6
Console.WriteLine(info.Sign);          // 1
```

### Strict vs semantic equality

```csharp
using OnixLabs.Numerics;

NumberInfo a = NumberInfo.Parse("1.20");
NumberInfo b = NumberInfo.Parse("1.2");

// Semantic equality: same numeric value, different scale
Console.WriteLine(a == b);                                                       // True
Console.WriteLine(NumberInfo.Equals(a, b, NumberInfoEqualityComparer.Semantic)); // True

// Strict equality: scale must also match
Console.WriteLine(a.Equals(b));                                                  // False
Console.WriteLine(NumberInfo.Equals(a, b, NumberInfoEqualityComparer.Strict));   // False
```

## Static Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Zero`](#zero) | `NumberInfo` | Gets a `NumberInfo` instance representing zero. |
| [`One`](#one) | `NumberInfo` | Gets a `NumberInfo` instance representing one. |
| [`NegativeOne`](#negativeone) | `NumberInfo` | Gets a `NumberInfo` instance representing negative one. |

### Zero

```csharp
public static NumberInfo Zero { get; }
```

Gets a `NumberInfo` instance representing zero (`UnscaledValue = 0`, `Scale = 0`).

### One

```csharp
public static NumberInfo One { get; }
```

Gets a `NumberInfo` instance representing one (`UnscaledValue = 1`, `Scale = 0`).

### NegativeOne

```csharp
public static NumberInfo NegativeOne { get; }
```

Gets a `NumberInfo` instance representing negative one (`UnscaledValue = -1`, `Scale = 0`).

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`UnscaledValue`](#unscaledvalue) | [`BigInteger`](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.biginteger) | Gets the unscaled value of the represented number, including any trailing zeros. |
| [`Scale`](#scale) | `int` | Gets the scale of the represented number. |
| [`Significand`](#significand) | [`BigInteger`](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.biginteger) | Gets the significand of the represented number, with trailing zeros stripped. |
| [`Exponent`](#exponent) | `int` | Gets the exponent of the represented number. |
| [`Precision`](#precision) | `int` | Gets the total number of significant digits in the represented number. |
| [`Sign`](#sign) | `int` | Gets the sign of the represented number. |

### UnscaledValue

```csharp
public BigInteger UnscaledValue { get; }
```

Gets the unscaled value of the represented number. The unscaled value is a signed [`BigInteger`](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.biginteger) that includes any trailing zeros. When the represented number has a fractional component, trailing zeros in the unscaled value are considered significant — for example, `1.20` has `UnscaledValue = 120` and `Scale = 2`.

### Scale

```csharp
public int Scale { get; }
```

Gets the scale of the represented number. The scale is a non-negative integer indicating how many digits from the right-hand side of `UnscaledValue` form the fractional component of the number. A scale of `0` means the number is an integer. For example, `123.45` has `Scale = 2`.

### Significand

```csharp
public BigInteger Significand { get; }
```

Gets the significand of the represented number. The significand is the signed `UnscaledValue` with all trailing zeros stripped. For example, `123.450` has `UnscaledValue = 123450` and `Significand = 12345`. When `UnscaledValue` is zero, `Significand` is also zero.

### Exponent

```csharp
public int Exponent { get; }
```

Gets the exponent of the represented number, expressed as a positive, negative, or zero integer. The exponent reflects the power of ten required to recover the original value from the `Significand`. For example, `123.450` has `Significand = 12345` and `Exponent = -2`, because `12345 × 10⁻² = 123.45`. When `UnscaledValue` is zero, `Exponent` is `0`.

### Precision

```csharp
public int Precision { get; }
```

Gets the total number of significant digits in the represented number. If `UnscaledValue` or `Significand` contain fewer digits than `Precision`, trailing zeros are considered significant. For example, `1.200` has `Precision = 4`.

### Sign

```csharp
public int Sign { get; }
```

Gets the sign of the represented number. Returns `-1` for negative numbers, `1` for positive numbers, and `0` for zero.

## Methods

### Static Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Compare(NumberInfo, NumberInfo)`](#comparenumberinfo-numberinfo) | `int` | Compares two `NumberInfo` values and returns an integer indicating their relative order. |
| [`Equals(NumberInfo, NumberInfo)`](#equalsnumberinfo-numberinfo) | `bool` | Determines whether two `NumberInfo` values are equal using the `Strict` comparer. |
| [`Equals(NumberInfo, NumberInfo, NumberInfoEqualityComparer)`](#equalsnumberinfo-numberinfo-numberinfoequalitycomparer) | `bool` | Determines whether two `NumberInfo` values are equal using the specified comparer. |
| [`Parse(string, IFormatProvider?)`](#parsestring-iformatprovider) | `NumberInfo` | Parses a `string` into a `NumberInfo` value. |
| [`Parse(string, NumberStyles, IFormatProvider?)`](#parsestring-numberstyles-iformatprovider) | `NumberInfo` | Parses a `string` with the specified styles into a `NumberInfo` value. |
| [`Parse(ReadOnlySpan&lt;char&gt;, IFormatProvider?)`](#parsereadonlyspanchar-iformatprovider) | `NumberInfo` | Parses a `ReadOnlySpan<char>` into a `NumberInfo` value. |
| [`Parse(ReadOnlySpan&lt;char&gt;, NumberStyles, IFormatProvider?)`](#parsereadonlyspanchar-numberstyles-iformatprovider) | `NumberInfo` | Parses a `ReadOnlySpan<char>` with the specified styles into a `NumberInfo` value. |
| [`TryParse(string?, out NumberInfo)`](#tryparsestring-out-numberinfo) | `bool` | Tries to parse a `string` into a `NumberInfo` value. |
| [`TryParse(string?, IFormatProvider?, out NumberInfo)`](#tryparsestring-iformatprovider-out-numberinfo) | `bool` | Tries to parse a `string` using the specified format provider. |
| [`TryParse(string?, NumberStyles, IFormatProvider?, out NumberInfo)`](#tryparsestring-numberstyles-iformatprovider-out-numberinfo) | `bool` | Tries to parse a `string` with the specified styles. |
| [`TryParse(ReadOnlySpan&lt;char&gt;, out NumberInfo)`](#tryparsereadonlyspanchar-out-numberinfo) | `bool` | Tries to parse a `ReadOnlySpan<char>` into a `NumberInfo` value. |
| [`TryParse(ReadOnlySpan&lt;char&gt;, IFormatProvider?, out NumberInfo)`](#tryparsereadonlyspanchar-iformatprovider-out-numberinfo) | `bool` | Tries to parse a `ReadOnlySpan<char>` using the specified format provider. |
| [`TryParse(ReadOnlySpan&lt;char&gt;, NumberStyles, IFormatProvider?, out NumberInfo)`](#tryparsereadonlyspanchar-numberstyles-iformatprovider-out-numberinfo) | `bool` | Tries to parse a `ReadOnlySpan<char>` with the specified styles. |

### Instance Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`CompareTo(NumberInfo)`](#comparetonumberinfo) | `int` | Compares this instance with another `NumberInfo` value. |
| [`CompareTo(object?)`](#comparetoobject) | `int` | Compares this instance with another object. |
| [`Equals(NumberInfo)`](#equalsnumberinfo) | `bool` | Determines whether this instance equals another `NumberInfo` value using the `Strict` comparer. |
| [`Equals(NumberInfo, NumberInfoEqualityComparer)`](#equalsnumberinfo-numberinfoequalitycomparer) | `bool` | Determines whether this instance equals another `NumberInfo` value using the specified comparer. |
| [`Equals(object?)`](#equalsobject) | `bool` | Determines whether this instance equals another object using the `Strict` comparer. |
| [`Equals(object?, NumberInfoEqualityComparer)`](#equalsobject-numberinfoequalitycomparer) | `bool` | Determines whether this instance equals another object using the specified comparer. |
| [`GetHashCode()`](#gethashcode) | `int` | Returns a hash code for this instance using the `Strict` comparer. |
| [`ToString()`](#tostring) | `string` | Returns a string representation using the default `"G"` format and the current culture. |
| [`ToString(string?, IFormatProvider?)`](#tostringstring-iformatprovider) | `string` | Returns a string representation using the specified format and format provider. |
| [`ToString(ReadOnlySpan&lt;char&gt;, IFormatProvider?)`](#tostringreadonlyspanchar-iformatprovider) | `string` | Returns a string representation using the specified span format and format provider. |

---

### Compare(NumberInfo, NumberInfo)

```csharp
public static int Compare(NumberInfo left, NumberInfo right)
```

Compares two `NumberInfo` values and returns an integer that indicates whether `left` is less than, equal to, or greater than `right`. Delegates to [`NumberInfoOrdinalityComparer.Default`](#default).

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `NumberInfo` | The left value to compare. |
| `right` | `NumberInfo` | The right value to compare. |

**Returns** — A signed integer: negative if `left` precedes `right`, zero if they are equal, positive if `left` follows `right`.

---

### Equals(NumberInfo, NumberInfo)

```csharp
public static bool Equals(NumberInfo left, NumberInfo right)
```

Determines whether two `NumberInfo` values are equal using the [`Strict`](#strict) comparer. Both `UnscaledValue` and `Scale` must match.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `NumberInfo` | The left value to compare. |
| `right` | `NumberInfo` | The right value to compare. |

**Returns** — `true` if the two values are strictly equal; otherwise, `false`.

---

### Equals(NumberInfo, NumberInfo, NumberInfoEqualityComparer)

```csharp
public static bool Equals(NumberInfo left, NumberInfo right, NumberInfoEqualityComparer comparer)
```

Determines whether two `NumberInfo` values are equal using the specified comparer.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `NumberInfo` | The left value to compare. |
| `right` | `NumberInfo` | The right value to compare. |
| `comparer` | `NumberInfoEqualityComparer` | The equality comparer to use. |

**Returns** — `true` if the two values are equal according to `comparer`; otherwise, `false`.

---

### Parse(string, IFormatProvider?)

```csharp
public static NumberInfo Parse(string value, IFormatProvider? provider = null)
```

Parses the specified `string` into a `NumberInfo` value using `NumberStyles.Any`. When `provider` is `null`, the current culture is used.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string` | The string to parse. |
| `provider` | `IFormatProvider?` | An object that provides culture-specific formatting information, or `null` to use the current culture. |

**Returns** — A new `NumberInfo` instance parsed from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| [`FormatException`](https://learn.microsoft.com/en-us/dotnet/api/system.formatexception) | `value` is not in a recognised format. |

---

### Parse(string, NumberStyles, IFormatProvider?)

```csharp
public static NumberInfo Parse(string value, NumberStyles style, IFormatProvider? provider = null)
```

Parses the specified `string` into a `NumberInfo` value using the given `NumberStyles`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string` | The string to parse. |
| `style` | [`NumberStyles`](https://learn.microsoft.com/en-us/dotnet/api/system.globalization.numberstyles) | A bitwise combination of styles that may appear in `value`. |
| `provider` | `IFormatProvider?` | An object that provides culture-specific formatting information, or `null` to use the current culture. |

**Returns** — A new `NumberInfo` instance parsed from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| [`FormatException`](https://learn.microsoft.com/en-us/dotnet/api/system.formatexception) | `value` is not in a recognised format. |

---

### Parse(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
public static NumberInfo Parse(ReadOnlySpan<char> value, IFormatProvider? provider = null)
```

Parses the specified `ReadOnlySpan<char>` into a `NumberInfo` value using `NumberStyles.Any`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | [`ReadOnlySpan<char>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlyspan-1) | The character span to parse. |
| `provider` | `IFormatProvider?` | An object that provides culture-specific formatting information, or `null` to use the current culture. |

**Returns** — A new `NumberInfo` instance parsed from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| [`FormatException`](https://learn.microsoft.com/en-us/dotnet/api/system.formatexception) | `value` is not in a recognised format. |

---

### Parse(ReadOnlySpan&lt;char&gt;, NumberStyles, IFormatProvider?)

```csharp
public static NumberInfo Parse(ReadOnlySpan<char> value, NumberStyles style, IFormatProvider? provider = null)
```

Parses the specified `ReadOnlySpan<char>` into a `NumberInfo` value using the given `NumberStyles`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | [`ReadOnlySpan<char>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlyspan-1) | The character span to parse. |
| `style` | [`NumberStyles`](https://learn.microsoft.com/en-us/dotnet/api/system.globalization.numberstyles) | A bitwise combination of styles that may appear in `value`. |
| `provider` | `IFormatProvider?` | An object that provides culture-specific formatting information, or `null` to use the current culture. |

**Returns** — A new `NumberInfo` instance parsed from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| [`FormatException`](https://learn.microsoft.com/en-us/dotnet/api/system.formatexception) | `value` is not in a recognised format. |

---

### TryParse(string?, out NumberInfo)

```csharp
public static bool TryParse(string? value, out NumberInfo result)
```

Tries to parse the specified `string` into a `NumberInfo` value using `NumberStyles.Any` and the current culture.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string?` | The string to parse. |
| `result` | `out NumberInfo` | On return, contains the parsed value, or the default if parsing failed. |

**Returns** — `true` if parsing succeeded; otherwise, `false`.

---

### TryParse(string?, IFormatProvider?, out NumberInfo)

```csharp
public static bool TryParse(string? value, IFormatProvider? provider, out NumberInfo result)
```

Tries to parse the specified `string` into a `NumberInfo` value using the given format provider and `NumberStyles.Any`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string?` | The string to parse. |
| `provider` | `IFormatProvider?` | An object that provides culture-specific formatting information, or `null` to use the current culture. |
| `result` | `out NumberInfo` | On return, contains the parsed value, or the default if parsing failed. |

**Returns** — `true` if parsing succeeded; otherwise, `false`.

---

### TryParse(string?, NumberStyles, IFormatProvider?, out NumberInfo)

```csharp
public static bool TryParse(string? value, NumberStyles style, IFormatProvider? provider, out NumberInfo result)
```

Tries to parse the specified `string` into a `NumberInfo` value using the given styles and format provider.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string?` | The string to parse. |
| `style` | [`NumberStyles`](https://learn.microsoft.com/en-us/dotnet/api/system.globalization.numberstyles) | A bitwise combination of styles that may appear in `value`. |
| `provider` | `IFormatProvider?` | An object that provides culture-specific formatting information, or `null` to use the current culture. |
| `result` | `out NumberInfo` | On return, contains the parsed value, or the default if parsing failed. |

**Returns** — `true` if parsing succeeded; otherwise, `false`.

---

### TryParse(ReadOnlySpan&lt;char&gt;, out NumberInfo)

```csharp
public static bool TryParse(ReadOnlySpan<char> value, out NumberInfo result)
```

Tries to parse the specified `ReadOnlySpan<char>` into a `NumberInfo` value using `NumberStyles.Any` and the current culture.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | [`ReadOnlySpan<char>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlyspan-1) | The character span to parse. |
| `result` | `out NumberInfo` | On return, contains the parsed value, or the default if parsing failed. |

**Returns** — `true` if parsing succeeded; otherwise, `false`.

---

### TryParse(ReadOnlySpan&lt;char&gt;, IFormatProvider?, out NumberInfo)

```csharp
public static bool TryParse(ReadOnlySpan<char> value, IFormatProvider? provider, out NumberInfo result)
```

Tries to parse the specified `ReadOnlySpan<char>` into a `NumberInfo` value using the given format provider and `NumberStyles.Any`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | [`ReadOnlySpan<char>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlyspan-1) | The character span to parse. |
| `provider` | `IFormatProvider?` | An object that provides culture-specific formatting information, or `null` to use the current culture. |
| `result` | `out NumberInfo` | On return, contains the parsed value, or the default if parsing failed. |

**Returns** — `true` if parsing succeeded; otherwise, `false`.

---

### TryParse(ReadOnlySpan&lt;char&gt;, NumberStyles, IFormatProvider?, out NumberInfo)

```csharp
public static bool TryParse(ReadOnlySpan<char> value, NumberStyles style, IFormatProvider? provider, out NumberInfo result)
```

Tries to parse the specified `ReadOnlySpan<char>` into a `NumberInfo` value using the given styles and format provider.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | [`ReadOnlySpan<char>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlyspan-1) | The character span to parse. |
| `style` | [`NumberStyles`](https://learn.microsoft.com/en-us/dotnet/api/system.globalization.numberstyles) | A bitwise combination of styles that may appear in `value`. |
| `provider` | `IFormatProvider?` | An object that provides culture-specific formatting information, or `null` to use the current culture. |
| `result` | `out NumberInfo` | On return, contains the parsed value, or the default if parsing failed. |

**Returns** — `true` if parsing succeeded; otherwise, `false`.

---

### CompareTo(NumberInfo)

```csharp
public int CompareTo(NumberInfo other)
```

Compares this instance with another `NumberInfo` value. Delegates to [`NumberInfoOrdinalityComparer.Default`](#default).

| Parameter | Type | Description |
| --- | --- | --- |
| `other` | `NumberInfo` | The value to compare with this instance. |

**Returns** — A signed integer indicating the relative order of this instance and `other`.

---

### CompareTo(object?)

```csharp
public int CompareTo(object? obj)
```

Compares this instance with another object. Delegates to [`NumberInfoOrdinalityComparer.Default`](#default).

| Parameter | Type | Description |
| --- | --- | --- |
| `obj` | `object?` | The object to compare with this instance. |

**Returns** — A signed integer indicating the relative order of this instance and `obj`.

---

### Equals(NumberInfo)

```csharp
public bool Equals(NumberInfo other)
```

Determines whether this instance is equal to another `NumberInfo` value using the [`Strict`](#strict) comparer. Both `UnscaledValue` and `Scale` must match.

| Parameter | Type | Description |
| --- | --- | --- |
| `other` | `NumberInfo` | The value to compare with this instance. |

**Returns** — `true` if this instance is strictly equal to `other`; otherwise, `false`.

---

### Equals(NumberInfo, NumberInfoEqualityComparer)

```csharp
public bool Equals(NumberInfo other, NumberInfoEqualityComparer comparer)
```

Determines whether this instance is equal to another `NumberInfo` value using the specified comparer.

| Parameter | Type | Description |
| --- | --- | --- |
| `other` | `NumberInfo` | The value to compare with this instance. |
| `comparer` | `NumberInfoEqualityComparer` | The equality comparer to use. |

**Returns** — `true` if this instance is equal to `other` according to `comparer`; otherwise, `false`.

---

### Equals(object?)

```csharp
public override bool Equals(object? obj)
```

Determines whether this instance is equal to another object using the [`Strict`](#strict) comparer.

| Parameter | Type | Description |
| --- | --- | --- |
| `obj` | `object?` | The object to compare with this instance. |

**Returns** — `true` if `obj` is a `NumberInfo` strictly equal to this instance; otherwise, `false`.

---

### Equals(object?, NumberInfoEqualityComparer)

```csharp
public bool Equals(object? obj, NumberInfoEqualityComparer comparer)
```

Determines whether this instance is equal to another object using the specified comparer.

| Parameter | Type | Description |
| --- | --- | --- |
| `obj` | `object?` | The object to compare with this instance. |
| `comparer` | `NumberInfoEqualityComparer` | The equality comparer to use. |

**Returns** — `true` if `obj` is a `NumberInfo` equal to this instance according to `comparer`; otherwise, `false`.

---

### GetHashCode()

```csharp
public override int GetHashCode()
```

Returns a hash code for this instance using the [`Strict`](#strict) comparer. The hash combines `UnscaledValue` and `Scale`.

**Returns** — A 32-bit signed integer hash code.

---

### ToString()

```csharp
public override string ToString()
```

Returns a string representation of this instance using the default `"G"` format and `CultureInfo.CurrentCulture`.

**Returns** — The formatted string representation of this instance.

---

### ToString(string?, IFormatProvider?)

```csharp
public string ToString(string? format, IFormatProvider? formatProvider = null)
```

Returns a string representation of this instance using the specified format and format provider. When `format` is `null`, the default `"G"` format is used. When `formatProvider` is `null`, the current culture is used.

Supported format specifiers: `C` (currency), `D` (decimal), `E` (exponential/scientific), `F` (fixed-point), `G` (general), `N` (number), `P` (percent), `R` (round-trip), `X` (hexadecimal).

| Parameter | Type | Description |
| --- | --- | --- |
| `format` | `string?` | The format specifier, or `null` for the default `"G"` format. |
| `formatProvider` | `IFormatProvider?` | An object that provides culture-specific formatting information, or `null` to use the current culture. |

**Returns** — The formatted string representation of this instance.

---

### ToString(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
public string ToString(ReadOnlySpan<char> format, IFormatProvider? formatProvider = null)
```

Returns a string representation of this instance using the specified span format and format provider.

| Parameter | Type | Description |
| --- | --- | --- |
| `format` | [`ReadOnlySpan<char>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlyspan-1) | The format specifier as a character span. |
| `formatProvider` | `IFormatProvider?` | An object that provides culture-specific formatting information, or `null` to use the current culture. |

**Returns** — The formatted string representation of this instance.

## Operators

| Operator | Description |
| --- | --- |
| [`operator ==`](#operator-) | Determines whether two `NumberInfo` values are semantically equal. |
| [`operator !=`](#operator--1) | Determines whether two `NumberInfo` values are not semantically equal. |
| [`operator >`](#operator--2) | Determines whether the left value is greater than the right value. |
| [`operator >=`](#operator--3) | Determines whether the left value is greater than or equal to the right value. |
| [`operator <`](#operator--4) | Determines whether the left value is less than the right value. |
| [`operator <=`](#operator--5) | Determines whether the left value is less than or equal to the right value. |

### operator ==

```csharp
public static bool operator ==(NumberInfo left, NumberInfo right)
```

Determines whether two `NumberInfo` values are semantically equal. Uses the [`Semantic`](#semantic) comparer; `1.20 == 1.2` evaluates to `true`.

### operator !=

```csharp
public static bool operator !=(NumberInfo left, NumberInfo right)
```

Determines whether two `NumberInfo` values are not semantically equal. Uses the [`Semantic`](#semantic) comparer; `1.20 != 1.200` evaluates to `false`.

### operator &gt;

```csharp
public static bool operator >(NumberInfo left, NumberInfo right)
```

Determines whether `left` is greater than `right`. Delegates to [`NumberInfoOrdinalityComparer.Default`](#default).

### operator &gt;=

```csharp
public static bool operator >=(NumberInfo left, NumberInfo right)
```

Determines whether `left` is greater than or equal to `right`. Delegates to [`NumberInfoOrdinalityComparer.Default`](#default).

### operator &lt;

```csharp
public static bool operator <(NumberInfo left, NumberInfo right)
```

Determines whether `left` is less than `right`. Delegates to [`NumberInfoOrdinalityComparer.Default`](#default).

### operator &lt;=

```csharp
public static bool operator <=(NumberInfo left, NumberInfo right)
```

Determines whether `left` is less than or equal to `right`. Delegates to [`NumberInfoOrdinalityComparer.Default`](#default).

---

## NumberInfoEqualityComparer Class

Represents an abstract base class for equality comparers that compare [`NumberInfo`](#numberinfo-struct) values.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Numerics` |
| **Assembly** | OnixLabs.Numerics.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)) |
| **Inheritance** | `object` → `NumberInfoEqualityComparer` |
| **Implements** | `IEqualityComparer<NumberInfo>`, `IEqualityComparer` |

```csharp
public abstract class NumberInfoEqualityComparer : IEqualityComparer<NumberInfo>, IEqualityComparer
```

### Remarks

`NumberInfoEqualityComparer` is the abstract base for the two built-in equality strategies. The constructor is private, so only the two pre-built instances (`Strict` and `Semantic`) are available; the class cannot be subclassed externally.

Pass an instance to `NumberInfo.Equals(NumberInfo, NumberInfoEqualityComparer)` or the static `NumberInfo.Equals(NumberInfo, NumberInfo, NumberInfoEqualityComparer)` to select the comparison strategy explicitly.

### Static Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Strict`](#strict) | `NumberInfoEqualityComparer` | An equality comparer that compares both `UnscaledValue` and `Scale`. |
| [`Semantic`](#semantic) | `NumberInfoEqualityComparer` | An equality comparer that treats numerically equivalent values as equal regardless of scale. |

#### Strict

```csharp
public static readonly NumberInfoEqualityComparer Strict
```

A `NumberInfoEqualityComparer` that strictly compares `NumberInfo` values, including their scale. Two values are equal only when both `UnscaledValue` and `Scale` are identical. The hash code combines `UnscaledValue` and `Scale`.

#### Semantic

```csharp
public static readonly NumberInfoEqualityComparer Semantic
```

A `NumberInfoEqualityComparer` that semantically compares `NumberInfo` values, treating numerically equivalent values as equal regardless of scale. Equality is determined by `NumberInfoOrdinalityComparer.Default`. The hash code combines `Significand` and `Exponent`.

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Equals(NumberInfo, NumberInfo)`](#equalsnumberinfo-numberinfo-1) | `bool` | Determines whether two `NumberInfo` values are equal (abstract). |
| [`GetHashCode(NumberInfo)`](#gethashcodenumberinfo) | `int` | Returns a hash code for a `NumberInfo` value (abstract). |
| [`Equals(object?, object?)`](#equalsobject-object) | `bool` | Determines whether two objects are equal `NumberInfo` values. |
| [`GetHashCode(object)`](#gethashcodeobject) | `int` | Returns a hash code for an object. |

#### Equals(NumberInfo, NumberInfo)

```csharp
public abstract bool Equals(NumberInfo x, NumberInfo y)
```

Determines whether two `NumberInfo` values are equal according to the concrete comparer's strategy.

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `NumberInfo` | The first value to compare. |
| `y` | `NumberInfo` | The second value to compare. |

**Returns** — `true` if `x` and `y` are equal; otherwise, `false`.

#### GetHashCode(NumberInfo)

```csharp
public abstract int GetHashCode(NumberInfo obj)
```

Returns a hash code for the specified `NumberInfo` value according to the concrete comparer's strategy.

| Parameter | Type | Description |
| --- | --- | --- |
| `obj` | `NumberInfo` | The value for which to compute a hash code. |

**Returns** — A 32-bit signed integer hash code.

#### Equals(object?, object?)

```csharp
public new bool Equals(object? x, object? y)
```

Determines whether two objects are equal. Returns `true` only when both `x` and `y` are `NumberInfo` values that are equal according to the concrete comparer's strategy.

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `object?` | The first object to compare. |
| `y` | `object?` | The second object to compare. |

**Returns** — `true` if both objects are `NumberInfo` values that are equal; otherwise, `false`.

#### GetHashCode(object)

```csharp
public int GetHashCode(object obj)
```

Returns a hash code for the specified object. When `obj` is a `NumberInfo` value, delegates to [`GetHashCode(NumberInfo)`](#gethashcodenumberinfo); otherwise falls back to [`object.GetHashCode()`](https://learn.microsoft.com/en-us/dotnet/api/system.object.gethashcode).

| Parameter | Type | Description |
| --- | --- | --- |
| `obj` | `object` | The object for which to compute a hash code. |

**Returns** — A 32-bit signed integer hash code.

---

## NumberInfoOrdinalityComparer Class

Represents a sealed comparer for ordering [`NumberInfo`](#numberinfo-struct) values by their numeric magnitude.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Numerics` |
| **Assembly** | OnixLabs.Numerics.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)) |
| **Inheritance** | `object` → `NumberInfoOrdinalityComparer` |
| **Implements** | `IComparer<NumberInfo>`, `IComparer` |

```csharp
public sealed class NumberInfoOrdinalityComparer : IComparer<NumberInfo>, IComparer
```

### Remarks

`NumberInfoOrdinalityComparer` compares `NumberInfo` values by their numeric value. When the two values have different signs, the sign difference determines the order outright. When they share the same sign, the values are aligned to a common scale by multiplying the value with the smaller scale by the appropriate power of ten, and their unscaled integers are then compared directly.

The constructor is private; the only available instance is `Default`.

### Static Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Default`](#default) | `NumberInfoOrdinalityComparer` | The default ordinal comparer for `NumberInfo` values. |

#### Default

```csharp
public static readonly NumberInfoOrdinalityComparer Default
```

The single pre-built instance of `NumberInfoOrdinalityComparer`. Used internally by `NumberInfo.CompareTo`, `NumberInfo.Compare`, and all comparison operators.

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Compare(NumberInfo, NumberInfo)`](#comparenumberinfo-numberinfo-1) | `int` | Compares two `NumberInfo` values and returns their relative order. |
| [`Compare(object?, object?)`](#compareobject-object) | `int` | Compares two objects as `NumberInfo` values. |
| [`IsEqual(NumberInfo, NumberInfo)`](#isequalnumberinfo-numberinfo) | `bool` | Determines whether two `NumberInfo` values are numerically equal. |
| [`IsGreaterThan(NumberInfo, NumberInfo)`](#isgreaterthannumberinfo-numberinfo) | `bool` | Determines whether the left value is greater than the right value. |
| [`IsGreaterThanOrEqual(NumberInfo, NumberInfo)`](#isgreaterthanorequalnumberinfo-numberinfo) | `bool` | Determines whether the left value is greater than or equal to the right value. |
| [`IsLessThan(NumberInfo, NumberInfo)`](#islessthannumberinfo-numberinfo) | `bool` | Determines whether the left value is less than the right value. |
| [`IsLessThanOrEqual(NumberInfo, NumberInfo)`](#islessthanorequalnumberinfo-numberinfo) | `bool` | Determines whether the left value is less than or equal to the right value. |

#### Compare(NumberInfo, NumberInfo)

```csharp
public int Compare(NumberInfo x, NumberInfo y)
```

Compares two `NumberInfo` values and returns a signed integer indicating their relative order.

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `NumberInfo` | The first value to compare. |
| `y` | `NumberInfo` | The second value to compare. |

**Returns** — A negative integer if `x` precedes `y`, zero if they are equal, or a positive integer if `x` follows `y`.

#### Compare(object?, object?)

```csharp
public int Compare(object? x, object? y)
```

Compares two objects as `NumberInfo` values.

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `object?` | The first object to compare. |
| `y` | `object?` | The second object to compare. |

**Returns** — A negative integer if `x` precedes `y`, zero if they are equal, or a positive integer if `x` follows `y`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| [`ArgumentException`](https://learn.microsoft.com/en-us/dotnet/api/system.argumentexception) | `x` or `y` is not of type `NumberInfo`. |

#### IsEqual(NumberInfo, NumberInfo)

```csharp
public bool IsEqual(NumberInfo left, NumberInfo right)
```

Determines whether `left` and `right` are numerically equal. Equivalent to `Compare(left, right) == 0`.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `NumberInfo` | The left value to compare. |
| `right` | `NumberInfo` | The right value to compare. |

**Returns** — `true` if the values are numerically equal; otherwise, `false`.

#### IsGreaterThan(NumberInfo, NumberInfo)

```csharp
public bool IsGreaterThan(NumberInfo left, NumberInfo right)
```

Determines whether `left` is numerically greater than `right`. Equivalent to `Compare(left, right) > 0`.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `NumberInfo` | The left value to compare. |
| `right` | `NumberInfo` | The right value to compare. |

**Returns** — `true` if `left` is greater than `right`; otherwise, `false`.

#### IsGreaterThanOrEqual(NumberInfo, NumberInfo)

```csharp
public bool IsGreaterThanOrEqual(NumberInfo left, NumberInfo right)
```

Determines whether `left` is numerically greater than or equal to `right`. Equivalent to `Compare(left, right) >= 0`.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `NumberInfo` | The left value to compare. |
| `right` | `NumberInfo` | The right value to compare. |

**Returns** — `true` if `left` is greater than or equal to `right`; otherwise, `false`.

#### IsLessThan(NumberInfo, NumberInfo)

```csharp
public bool IsLessThan(NumberInfo left, NumberInfo right)
```

Determines whether `left` is numerically less than `right`. Equivalent to `Compare(left, right) < 0`.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `NumberInfo` | The left value to compare. |
| `right` | `NumberInfo` | The right value to compare. |

**Returns** — `true` if `left` is less than `right`; otherwise, `false`.

#### IsLessThanOrEqual(NumberInfo, NumberInfo)

```csharp
public bool IsLessThanOrEqual(NumberInfo left, NumberInfo right)
```

Determines whether `left` is numerically less than or equal to `right`. Equivalent to `Compare(left, right) <= 0`.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `NumberInfo` | The left value to compare. |
| `right` | `NumberInfo` | The right value to compare. |

**Returns** — `true` if `left` is less than or equal to `right`; otherwise, `false`.

## See Also

- [OnixLabs.Numerics](OnixLabs.Numerics)
- [Home](Home)
- [OnixLabs.Numerics.BigDecimal](OnixLabs.Numerics.BigDecimal)
- [OnixLabs.Numerics.NumericsExtensions](OnixLabs.Numerics.NumericsExtensions)
- [OnixLabs.Core.ValueSemantics](OnixLabs.Core.ValueSemantics)
- [OnixLabs.Numerics on NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)
