# NumberInfoEqualityComparer Class

Represents an abstract base class for equality comparers that compare `NumberInfo` values. Two concrete strategies are available as static fields: `Strict` and `Semantic`. The class is `abstract` with a private constructor; the only instances are the two pre-built fields.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Numerics` |
| **Assembly** | OnixLabs.Numerics.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)) |
| **Inheritance** | `object` → `NumberInfoEqualityComparer` |
| **Implements** | `IEqualityComparer<NumberInfo>`, `IEqualityComparer` |

## Definition

```csharp
public abstract class NumberInfoEqualityComparer : IEqualityComparer<NumberInfo>, IEqualityComparer
```

## Remarks

`NumberInfoEqualityComparer` is the abstract base for the two built-in equality strategies. The constructor is private, so only the two pre-built instances (`Strict` and `Semantic`) are available; the class cannot be subclassed externally.

Pass an instance to `NumberInfo.Equals(NumberInfo, NumberInfoEqualityComparer)` or the static `NumberInfo.Equals(NumberInfo, NumberInfo, NumberInfoEqualityComparer)` to select the comparison strategy explicitly.

- **Strict** — two values are equal only when both `UnscaledValue` and `Scale` are identical. The hash code combines `UnscaledValue` and `Scale`.
- **Semantic** — two values are equal when they represent the same mathematical quantity, regardless of trailing zeros or scale. Equality is delegated to [`NumberInfoOrdinalityComparer.Default`](OnixLabs.Numerics.NumberInfoOrdinalityComparer). The hash code combines `Significand` and `Exponent`.

## Fields

| Member | Type | Description |
| --- | --- | --- |
| [`Strict`](#strict) | `NumberInfoEqualityComparer` | An equality comparer that compares both `UnscaledValue` and `Scale`. |
| [`Semantic`](#semantic) | `NumberInfoEqualityComparer` | An equality comparer that treats numerically equivalent values as equal regardless of scale. |

---

### Strict

```csharp
public static readonly NumberInfoEqualityComparer Strict;
```

A `NumberInfoEqualityComparer` that strictly compares `NumberInfo` values, including their scale. Two values are equal only when both `UnscaledValue` and `Scale` are identical. The hash code combines `UnscaledValue` and `Scale`.

---

### Semantic

```csharp
public static readonly NumberInfoEqualityComparer Semantic;
```

A `NumberInfoEqualityComparer` that semantically compares `NumberInfo` values, treating numerically equivalent values as equal regardless of scale. Equality is determined by `NumberInfoOrdinalityComparer.Default`. The hash code combines `Significand` and `Exponent`.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Equals(NumberInfo, NumberInfo)`](#equalsnumberinfo-numberinfo) | `bool` | Determines whether two `NumberInfo` values are equal (abstract). |
| [`GetHashCode(NumberInfo)`](#gethashcodenumberinfo) | `int` | Returns a hash code for a `NumberInfo` value (abstract). |
| [`Equals(object?, object?)`](#equalsobject-object) | `bool` | Determines whether two objects are equal `NumberInfo` values. |
| [`GetHashCode(object)`](#gethashcodeobject) | `int` | Returns a hash code for an object. |

---

### Equals(NumberInfo, NumberInfo)

```csharp
public abstract bool Equals(NumberInfo x, NumberInfo y)
```

Determines whether two `NumberInfo` values are equal according to the concrete comparer's strategy.

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `NumberInfo` | The first value to compare. |
| `y` | `NumberInfo` | The second value to compare. |

**Returns** — `true` if `x` and `y` are equal; otherwise, `false`.

---

### GetHashCode(NumberInfo)

```csharp
public abstract int GetHashCode(NumberInfo obj)
```

Returns a hash code for the specified `NumberInfo` value according to the concrete comparer's strategy.

| Parameter | Type | Description |
| --- | --- | --- |
| `obj` | `NumberInfo` | The value for which to compute a hash code. |

**Returns** — A 32-bit signed integer hash code.

---

### Equals(object?, object?)

```csharp
public new bool Equals(object? x, object? y)
```

Determines whether two objects are equal. Returns `true` only when both `x` and `y` are `NumberInfo` values that are equal according to the concrete comparer's strategy.

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `object?` | The first object to compare. |
| `y` | `object?` | The second object to compare. |

**Returns** — `true` if both objects are `NumberInfo` values that are equal; otherwise, `false`.

---

### GetHashCode(object)

```csharp
public int GetHashCode(object obj)
```

Returns a hash code for the specified object. When `obj` is a `NumberInfo` value, delegates to [`GetHashCode(NumberInfo)`](#gethashcodenumberinfo); otherwise falls back to [`object.GetHashCode()`](https://learn.microsoft.com/en-us/dotnet/api/system.object.gethashcode).

| Parameter | Type | Description |
| --- | --- | --- |
| `obj` | `object` | The object for which to compute a hash code. |

**Returns** — A 32-bit signed integer hash code.

## See Also

- [NumberInfo](OnixLabs.Numerics.NumberInfo)
- [NumberInfoOrdinalityComparer](OnixLabs.Numerics.NumberInfoOrdinalityComparer)
- [OnixLabs.Numerics](OnixLabs.Numerics)
- [Home](Home)
- [OnixLabs.Numerics on NuGet](https://www.nuget.org/packages/OnixLabs.Numerics)
