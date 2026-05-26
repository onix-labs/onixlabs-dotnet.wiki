# NumericsExtensions

Extension methods for numeric types, covering decimal scale manipulation, range testing, and conversions to [`BigDecimal`](OnixLabs.Numerics.BigDecimal), [`BigInteger`](https://learn.microsoft.com/dotnet/api/system.numerics.biginteger), [`decimal`](https://learn.microsoft.com/dotnet/api/system.decimal), and [`NumberInfo`](OnixLabs.Numerics.NumberInfo).

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Numerics` |
| **Assembly** | OnixLabs.Numerics.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)) |

## Remarks

`NumericsExtensions` is a `public static` extension container decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, which keeps the class itself out of IntelliSense lists while its extension methods remain fully usable on their receiver types. Bring them into scope with `using OnixLabs.Numerics;`.

The methods are grouped below by the receiver type they extend.

---

## decimal extensions

Extension methods that operate on [`decimal`](https://learn.microsoft.com/dotnet/api/system.decimal) values, including direct access to the unscaled significand and scale adjustment.

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class NumericsExtensions
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`GetUnscaledValue(this decimal)`](#getunscaledvaluethis-decimal) | [`BigInteger`](https://learn.microsoft.com/dotnet/api/system.numerics.biginteger) | Gets the unscaled integer significand of a `decimal`. |
| [`SetScale(this decimal, int)`](#setscalethis-decimal-int) | [`decimal`](https://learn.microsoft.com/dotnet/api/system.decimal) | Sets the scale of a `decimal`, throwing if precision would be lost. |
| [`SetScale(this decimal, int, MidpointRounding)`](#setscalethis-decimal-int-midpointrounding) | [`decimal`](https://learn.microsoft.com/dotnet/api/system.decimal) | Sets the scale of a `decimal`, rounding away any precision loss. |
| [`ToBigDecimal(this decimal)`](#tobigdecimalthis-decimal) | [`BigDecimal`](OnixLabs.Numerics.BigDecimal) | Converts a `decimal` to a `BigDecimal`. |
| [`ToNumberInfo(this decimal)`](#tonumberinfothis-decimal) | [`NumberInfo`](OnixLabs.Numerics.NumberInfo) | Converts a `decimal` to a `NumberInfo`. |

### GetUnscaledValue(this decimal)

```csharp
public static BigInteger GetUnscaledValue(this decimal value)
```

Gets the unscaled integer significand of the current [`decimal`](https://learn.microsoft.com/dotnet/api/system.decimal) value. The result is the 96-bit significand extracted from the decimal's binary representation, negated when the decimal is negative.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `decimal` | The `decimal` from which to obtain the unscaled value. |

**Returns** — The unscaled significand of `value` as a [`BigInteger`](https://learn.microsoft.com/dotnet/api/system.numerics.biginteger). For example, the unscaled value of `1.23m` is `123`.

### SetScale(this decimal, int)

```csharp
public static decimal SetScale(this decimal value, int scale)
```

Sets the scale (number of digits after the decimal point) of the current [`decimal`](https://learn.microsoft.com/dotnet/api/system.decimal) value.

If the current scale is less than `scale`, the significand is padded with trailing zeros. If the current scale is greater than `scale`, the trailing digits are dropped — but only when no precision is lost; otherwise an `InvalidOperationException` is thrown. Use the [`SetScale(this decimal, int, MidpointRounding)`](#setscalethis-decimal-int-midpointrounding) overload when rounding is acceptable.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `decimal` | The decimal value to adjust. |
| `scale` | `int` | The desired scale. Must be in the inclusive range 0 to 28. |

**Returns** — A new [`decimal`](https://learn.microsoft.com/dotnet/api/system.decimal) with exactly the specified scale.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentOutOfRangeException` | `scale` is outside the inclusive range 0 to 28. |
| `ArgumentException` | The required scale exceeds the maximum representable scale for the value's 96-bit significand. |
| `InvalidOperationException` | Reducing the scale would drop non-zero digits, causing a loss of precision. |

### SetScale(this decimal, int, MidpointRounding)

```csharp
public static decimal SetScale(this decimal value, int scale, MidpointRounding mode)
```

Sets the scale (number of digits after the decimal point) of the current [`decimal`](https://learn.microsoft.com/dotnet/api/system.decimal) value, rounding away any precision loss using the specified [`MidpointRounding`](https://learn.microsoft.com/dotnet/api/system.midpointrounding) strategy.

If the current scale is less than `scale`, the significand is padded with trailing zeros. If the current scale is greater than `scale` and the dropped digits are non-zero, `decimal.Round` is applied with `mode`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `decimal` | The decimal value to adjust. |
| `scale` | `int` | The desired scale. Must be in the inclusive range 0 to 28. |
| `mode` | [`MidpointRounding`](https://learn.microsoft.com/dotnet/api/system.midpointrounding) | The rounding strategy to apply when reducing the scale causes precision loss. |

**Returns** — A new [`decimal`](https://learn.microsoft.com/dotnet/api/system.decimal) with exactly the specified scale.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentOutOfRangeException` | `scale` is outside the inclusive range 0 to 28. |
| `ArgumentException` | The required scale exceeds the maximum representable scale for the value's 96-bit significand. |

### ToBigDecimal(this decimal)

```csharp
public static BigDecimal ToBigDecimal(this decimal value)
```

Converts the current [`decimal`](https://learn.microsoft.com/dotnet/api/system.decimal) value to a [`BigDecimal`](OnixLabs.Numerics.BigDecimal).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `decimal` | The `decimal` value to convert. |

**Returns** — A new [`BigDecimal`](OnixLabs.Numerics.BigDecimal) representing `value`.

### ToNumberInfo(this decimal)

```csharp
public static NumberInfo ToNumberInfo(this decimal value)
```

Converts the current [`decimal`](https://learn.microsoft.com/dotnet/api/system.decimal) value to a [`NumberInfo`](OnixLabs.Numerics.NumberInfo) value. The unscaled significand and scale are read directly from the decimal's binary representation.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `decimal` | The `decimal` value to convert. |

**Returns** — A new [`NumberInfo`](OnixLabs.Numerics.NumberInfo) representing `value`.

---

## IBinaryInteger&lt;T&gt; extensions

Extension methods that operate on any type implementing [`IBinaryInteger<TSelf>`](https://learn.microsoft.com/dotnet/api/system.numerics.ibinaryinteger-1), such as `int`, `long`, `BigInteger`, and user-defined integer types.

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToBigDecimal<T>(this T, int, ScaleMode)`](#tobigdecimaltthis-t-int-scalemode) | [`BigDecimal`](OnixLabs.Numerics.BigDecimal) | Converts an integer value to a `BigDecimal` with the specified scale. |
| [`ToBigInteger<T>(this T)`](#tobigintegertthis-t) | [`BigInteger`](https://learn.microsoft.com/dotnet/api/system.numerics.biginteger) | Converts an integer value to a `BigInteger`. |
| [`ToDecimal<T>(this T, int, ScaleMode)`](#todecimaltthis-t-int-scalemode) | [`decimal`](https://learn.microsoft.com/dotnet/api/system.decimal) | Converts an integer value to a `decimal` with the specified scale. |
| [`ToNumberInfo<T>(this T, int, ScaleMode)`](#tonumberinfotthis-t-int-scalemode) | [`NumberInfo`](OnixLabs.Numerics.NumberInfo) | Converts an integer value to a `NumberInfo` with the specified scale. |

### ToBigDecimal&lt;T&gt;(this T, int, ScaleMode)

```csharp
public static BigDecimal ToBigDecimal<T>(this T value, int scale = 0, ScaleMode mode = ScaleMode.Integral)
    where T : IBinaryInteger<T>
```

Converts the current [`IBinaryInteger<TSelf>`](https://learn.microsoft.com/dotnet/api/system.numerics.ibinaryinteger-1) value to a [`BigDecimal`](OnixLabs.Numerics.BigDecimal) with the specified scale, using the specified [`ScaleMode`](OnixLabs.Numerics.ScaleMode) to determine how the scale is applied.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The integer value to convert. |
| `scale` | `int` | The scale of the resulting `BigDecimal`. Defaults to `0`. |
| `mode` | [`ScaleMode`](OnixLabs.Numerics.ScaleMode) | The scale mode that determines how `value` is scaled. Defaults to `ScaleMode.Integral`. |

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying [`IBinaryInteger<TSelf>`](https://learn.microsoft.com/dotnet/api/system.numerics.ibinaryinteger-1) type. |

**Returns** — A new [`BigDecimal`](OnixLabs.Numerics.BigDecimal) representing `value`.

### ToBigInteger&lt;T&gt;(this T)

```csharp
public static BigInteger ToBigInteger<T>(this T value) where T : IBinaryInteger<T>
```

Converts the current [`IBinaryInteger<TSelf>`](https://learn.microsoft.com/dotnet/api/system.numerics.ibinaryinteger-1) value to a [`BigInteger`](https://learn.microsoft.com/dotnet/api/system.numerics.biginteger) via `BigInteger.CreateChecked`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The integer value to convert. |

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying [`IBinaryInteger<TSelf>`](https://learn.microsoft.com/dotnet/api/system.numerics.ibinaryinteger-1) type. |

**Returns** — A [`BigInteger`](https://learn.microsoft.com/dotnet/api/system.numerics.biginteger) representing `value`.

### ToDecimal&lt;T&gt;(this T, int, ScaleMode)

```csharp
public static decimal ToDecimal<T>(this T value, int scale = 0, ScaleMode mode = default)
    where T : IBinaryInteger<T>
```

Converts the current [`IBinaryInteger<TSelf>`](https://learn.microsoft.com/dotnet/api/system.numerics.ibinaryinteger-1) value to a [`decimal`](https://learn.microsoft.com/dotnet/api/system.decimal) with the specified scale, applying the specified [`ScaleMode`](OnixLabs.Numerics.ScaleMode).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The integer value to convert. |
| `scale` | `int` | The scale of the resulting `decimal`. Must be in the inclusive range 0 to 28. Defaults to `0`. |
| `mode` | [`ScaleMode`](OnixLabs.Numerics.ScaleMode) | The scale mode that determines how `value` is scaled. Defaults to `ScaleMode.Fractional`. |

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying [`IBinaryInteger<TSelf>`](https://learn.microsoft.com/dotnet/api/system.numerics.ibinaryinteger-1) type. |

**Returns** — A new [`decimal`](https://learn.microsoft.com/dotnet/api/system.decimal) representing `value` at the specified scale.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentException` | `scale` is outside the inclusive range 0 to 28. |
| `ArgumentOutOfRangeException` | `mode` is not a defined [`ScaleMode`](OnixLabs.Numerics.ScaleMode) value. |
| `InvalidOperationException` | The scaled value falls outside the representable range of `decimal`. |

### ToNumberInfo&lt;T&gt;(this T, int, ScaleMode)

```csharp
public static NumberInfo ToNumberInfo<T>(this T value, int scale = 0, ScaleMode mode = default)
    where T : IBinaryInteger<T>
```

Converts the current [`IBinaryInteger<TSelf>`](https://learn.microsoft.com/dotnet/api/system.numerics.ibinaryinteger-1) value to a [`NumberInfo`](OnixLabs.Numerics.NumberInfo) value with the specified scale, applying the specified [`ScaleMode`](OnixLabs.Numerics.ScaleMode).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The integer value to convert. |
| `scale` | `int` | The desired scale of the result. Must be greater than or equal to zero. Defaults to `0`. |
| `mode` | [`ScaleMode`](OnixLabs.Numerics.ScaleMode) | The scale mode that determines how `value` is scaled. Defaults to `ScaleMode.Fractional`. |

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying [`IBinaryInteger<TSelf>`](https://learn.microsoft.com/dotnet/api/system.numerics.ibinaryinteger-1) type. |

**Returns** — A new [`NumberInfo`](OnixLabs.Numerics.NumberInfo) representing `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentException` | `scale` is less than zero. |
| `ArgumentOutOfRangeException` | `mode` is not a defined [`ScaleMode`](OnixLabs.Numerics.ScaleMode) value. |

---

## INumber&lt;T&gt; extensions

Extension methods that operate on any type implementing [`INumber<TSelf>`](https://learn.microsoft.com/dotnet/api/system.numerics.inumber-1).

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`IsBetween<T>(this T, T, T)`](#isbetweentthis-t-t-t) | `bool` | Determines whether a value falls inclusively between a minimum and maximum. |

### IsBetween&lt;T&gt;(this T, T, T)

```csharp
public static bool IsBetween<T>(this T value, T minimum, T maximum) where T : INumber<T>
```

Determines whether the current value is inclusively between the specified `minimum` and `maximum` values.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The value to check. |
| `minimum` | `T` | The inclusive minimum value. |
| `maximum` | `T` | The inclusive maximum value. |

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying [`INumber<TSelf>`](https://learn.microsoft.com/dotnet/api/system.numerics.inumber-1) type. |

**Returns** — `true` if `value` is greater than or equal to `minimum` and less than or equal to `maximum`; otherwise, `false`.

---

## float and double extensions

Extension methods that convert IEEE 754 binary floating-point values to [`BigDecimal`](OnixLabs.Numerics.BigDecimal) or [`NumberInfo`](OnixLabs.Numerics.NumberInfo), controlled by a [`ConversionMode`](OnixLabs.Numerics.ConversionMode).

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToBigDecimal(this float, ConversionMode)`](#tobigdecimalthis-float-conversionmode) | [`BigDecimal`](OnixLabs.Numerics.BigDecimal) | Converts a `float` to a `BigDecimal`. |
| [`ToBigDecimal(this double, ConversionMode)`](#tobigdecimalthis-double-conversionmode) | [`BigDecimal`](OnixLabs.Numerics.BigDecimal) | Converts a `double` to a `BigDecimal`. |
| [`ToNumberInfo(this float, ConversionMode)`](#tonumberinfothis-float-conversionmode) | [`NumberInfo`](OnixLabs.Numerics.NumberInfo) | Converts a `float` to a `NumberInfo`. |
| [`ToNumberInfo(this double, ConversionMode)`](#tonumberinfothis-double-conversionmode) | [`NumberInfo`](OnixLabs.Numerics.NumberInfo) | Converts a `double` to a `NumberInfo`. |

### ToBigDecimal(this float, ConversionMode)

```csharp
public static BigDecimal ToBigDecimal(this float value, ConversionMode mode = default)
```

Converts the current `float` value to a [`BigDecimal`](OnixLabs.Numerics.BigDecimal) using the specified [`ConversionMode`](OnixLabs.Numerics.ConversionMode).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `float` | The `float` value to convert. |
| `mode` | [`ConversionMode`](OnixLabs.Numerics.ConversionMode) | Specifies whether to convert from the decimal or binary representation of `value`. Defaults to `ConversionMode.Decimal`. |

**Returns** — A new [`BigDecimal`](OnixLabs.Numerics.BigDecimal) representing `value`.

### ToBigDecimal(this double, ConversionMode)

```csharp
public static BigDecimal ToBigDecimal(this double value, ConversionMode mode = default)
```

Converts the current `double` value to a [`BigDecimal`](OnixLabs.Numerics.BigDecimal) using the specified [`ConversionMode`](OnixLabs.Numerics.ConversionMode).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `double` | The `double` value to convert. |
| `mode` | [`ConversionMode`](OnixLabs.Numerics.ConversionMode) | Specifies whether to convert from the decimal or binary representation of `value`. Defaults to `ConversionMode.Decimal`. |

**Returns** — A new [`BigDecimal`](OnixLabs.Numerics.BigDecimal) representing `value`.

### ToNumberInfo(this float, ConversionMode)

```csharp
public static NumberInfo ToNumberInfo(this float value, ConversionMode mode = default)
```

Converts the current `float` value to a [`NumberInfo`](OnixLabs.Numerics.NumberInfo) using the specified [`ConversionMode`](OnixLabs.Numerics.ConversionMode).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `float` | The `float` value to convert. |
| `mode` | [`ConversionMode`](OnixLabs.Numerics.ConversionMode) | Specifies whether to convert from the decimal or binary representation of `value`. Defaults to `ConversionMode.Decimal`. |

**Returns** — A new [`NumberInfo`](OnixLabs.Numerics.NumberInfo) representing `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentOutOfRangeException` | `mode` is not a defined [`ConversionMode`](OnixLabs.Numerics.ConversionMode) value. |

### ToNumberInfo(this double, ConversionMode)

```csharp
public static NumberInfo ToNumberInfo(this double value, ConversionMode mode = default)
```

Converts the current `double` value to a [`NumberInfo`](OnixLabs.Numerics.NumberInfo) using the specified [`ConversionMode`](OnixLabs.Numerics.ConversionMode).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `double` | The `double` value to convert. |
| `mode` | [`ConversionMode`](OnixLabs.Numerics.ConversionMode) | Specifies whether to convert from the decimal or binary representation of `value`. Defaults to `ConversionMode.Decimal`. |

**Returns** — A new [`NumberInfo`](OnixLabs.Numerics.NumberInfo) representing `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentOutOfRangeException` | `mode` is not a defined [`ConversionMode`](OnixLabs.Numerics.ConversionMode) value. |

---

## Float128 and Float256 extensions

Extension methods that convert [`Float128`](OnixLabs.Numerics.Float128) and [`Float256`](OnixLabs.Numerics.Float256) values to [`NumberInfo`](OnixLabs.Numerics.NumberInfo), controlled by a [`ConversionMode`](OnixLabs.Numerics.ConversionMode).

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToNumberInfo(this Float128, ConversionMode)`](#tonumberinfothis-float128-conversionmode) | [`NumberInfo`](OnixLabs.Numerics.NumberInfo) | Converts a `Float128` to a `NumberInfo`. |
| [`ToNumberInfo(this Float256, ConversionMode)`](#tonumberinfothis-float256-conversionmode) | [`NumberInfo`](OnixLabs.Numerics.NumberInfo) | Converts a `Float256` to a `NumberInfo`. |

### ToNumberInfo(this Float128, ConversionMode)

```csharp
public static NumberInfo ToNumberInfo(this Float128 value, ConversionMode mode = default)
```

Converts the current [`Float128`](OnixLabs.Numerics.Float128) value to a [`NumberInfo`](OnixLabs.Numerics.NumberInfo) using the specified [`ConversionMode`](OnixLabs.Numerics.ConversionMode).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | [`Float128`](OnixLabs.Numerics.Float128) | The `Float128` value to convert. |
| `mode` | [`ConversionMode`](OnixLabs.Numerics.ConversionMode) | Specifies whether to convert from the decimal or binary representation of `value`. Defaults to `ConversionMode.Decimal`. |

**Returns** — A new [`NumberInfo`](OnixLabs.Numerics.NumberInfo) representing `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentOutOfRangeException` | `mode` is not a defined [`ConversionMode`](OnixLabs.Numerics.ConversionMode) value. |

### ToNumberInfo(this Float256, ConversionMode)

```csharp
public static NumberInfo ToNumberInfo(this Float256 value, ConversionMode mode = default)
```

Converts the current [`Float256`](OnixLabs.Numerics.Float256) value to a [`NumberInfo`](OnixLabs.Numerics.NumberInfo) using the specified [`ConversionMode`](OnixLabs.Numerics.ConversionMode).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | [`Float256`](OnixLabs.Numerics.Float256) | The `Float256` value to convert. |
| `mode` | [`ConversionMode`](OnixLabs.Numerics.ConversionMode) | Specifies whether to convert from the decimal or binary representation of `value`. Defaults to `ConversionMode.Decimal`. |

**Returns** — A new [`NumberInfo`](OnixLabs.Numerics.NumberInfo) representing `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentOutOfRangeException` | `mode` is not a defined [`ConversionMode`](OnixLabs.Numerics.ConversionMode) value. |

## See Also

- [OnixLabs.Numerics](OnixLabs.Numerics)
- [Home](Home)
- [OnixLabs.Numerics.BigDecimal](OnixLabs.Numerics.BigDecimal)
- [OnixLabs.Numerics.NumberInfo](OnixLabs.Numerics.NumberInfo)
- [OnixLabs.Numerics.Float128](OnixLabs.Numerics.Float128)
- [OnixLabs.Numerics.Float256](OnixLabs.Numerics.Float256)
- [OnixLabs.Numerics.ConversionMode](OnixLabs.Numerics.ConversionMode)
- [OnixLabs.Numerics.ScaleMode](OnixLabs.Numerics.ScaleMode)
- [OnixLabs.Numerics.GenericMath](OnixLabs.Numerics.GenericMath)
- [OnixLabs.Numerics on NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)
