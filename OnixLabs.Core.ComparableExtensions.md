# ComparableExtensions Class

Extension methods for [`IComparable<T>`](https://learn.microsoft.com/dotnet/api/system.icomparable-1) instances, providing a non-generic `CompareTo(object)` bridge and inclusive/exclusive range tests.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `ComparableExtensions` |

## Definition

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class ComparableExtensions
```

> **Note**
> This class is decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, which keeps the container class itself out of IntelliSense lists while its extension methods remain fully usable on the receiver types. Bring the methods into scope with `using OnixLabs.Core;`.

## Remarks

`ComparableExtensions` provides two paths for implementing the non-generic `IComparable.CompareTo(object)` contract on top of a generic `IComparable<T>` implementation, plus inclusive and exclusive range-check helpers for any self-comparable type.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`CompareToObject<T>(this IComparable<T>, object?)`](#comparetoobjecttthis-icomparablet-object) | `int` | Implements the non-generic `CompareTo(object)` contract for a type where the implementer differs from the comparable parameter `T` (the F-bounded/CRTP path). |
| [`CompareToObject<T>(this T, object?)`](#comparetoobjecttthis-t-object) | `int` | Implements the non-generic `CompareTo(object)` contract for a self-comparable type (`T : IComparable<T>`). |
| [`IsWithinRangeInclusive<T>(this T, T, T)`](#iswithinrangeinclusivetthis-t-t-t) | `bool` | Determines whether the value falls within an inclusive range. |
| [`IsWithinRangeExclusive<T>(this T, T, T)`](#iswithinrangeexclusivetthis-t-t-t) | `bool` | Determines whether the value falls within an exclusive range. |

### CompareToObject&lt;T&gt;(this IComparable&lt;T&gt;, object?)

```csharp
public static int CompareToObject<T>(this IComparable<T> left, object? right)
```

Implements the non-generic `IComparable.CompareTo(object)` contract on top of a generic `IComparable<T>` implementation, where the implementing type differs from the comparable parameter `T`. This is the F-bounded / CRTP path — for example, `Enumeration<T> : IComparable<T>` where `T : Enumeration<T>`.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `IComparable<T>` | The current `IComparable<T>` instance. |
| `right` | `object?` | The object to compare against. May be `null`. |

**Returns** — A positive value (`1`) when `right` is `null`; otherwise the signed comparison result from `IComparable<T>.CompareTo(T)`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentException` | `right` is not `null` and is not of type `T`. |

### CompareToObject&lt;T&gt;(this T, object?)

```csharp
public static int CompareToObject<T>(this T left, object? right) where T : IComparable<T>
```

Implements the non-generic `IComparable.CompareTo(object)` contract on top of a generic `IComparable<T>` implementation, where the implementing type is itself `T`. This is the self-comparable path — for example, `Hash : IComparable<Hash>`. It avoids boxing when `T` is a value type.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `T` | The current `T` instance. |
| `right` | `object?` | The object to compare against. May be `null`. |

**Returns** — A positive value (`1`) when `right` is `null`; otherwise the signed comparison result from `IComparable<T>.CompareTo(T)`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentException` | `right` is not `null` and is not of type `T`. |

```csharp
public readonly struct Version : IComparable<Version>, IComparable
{
    private readonly int value;
    public Version(int value) => this.value = value;
    public int CompareTo(Version other) => value.CompareTo(other.value);
    public int CompareTo(object? obj) => this.CompareToObject(obj);
}
```

### IsWithinRangeInclusive&lt;T&gt;(this T, T, T)

```csharp
public static bool IsWithinRangeInclusive<T>(this T left, T minimum, T maximum) where T : IComparable<T>
```

Determines whether the current value falls within range, inclusive of the specified minimum and maximum values.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `T` | The current `T` instance. |
| `minimum` | `T` | The inclusive minimum value. |
| `maximum` | `T` | The inclusive maximum value. |

**Returns** — `true` if the value falls within range, inclusive of `minimum` and `maximum`; otherwise, `false`.

```csharp
bool valid = 5.IsWithinRangeInclusive(1, 5); // True
```

### IsWithinRangeExclusive&lt;T&gt;(this T, T, T)

```csharp
public static bool IsWithinRangeExclusive<T>(this T left, T minimum, T maximum) where T : IComparable<T>
```

Determines whether the current value falls within range, exclusive of the specified minimum and maximum values.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `T` | The current `T` instance. |
| `minimum` | `T` | The exclusive minimum value. |
| `maximum` | `T` | The exclusive maximum value. |

**Returns** — `true` if the value falls within range, exclusive of `minimum` and `maximum`; otherwise, `false`.

```csharp
bool valid = 5.IsWithinRangeExclusive(1, 5); // False (5 is excluded)
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.ArrayExtensions](OnixLabs.Core.ArrayExtensions)
- [OnixLabs.Core.DateTimeExtensions](OnixLabs.Core.DateTimeExtensions)
- [OnixLabs.Core.ISpanParsableExtensions](OnixLabs.Core.ISpanParsableExtensions)
- [OnixLabs.Core.ObjectExtensions](OnixLabs.Core.ObjectExtensions)
- [OnixLabs.Core.RandomExtensions](OnixLabs.Core.RandomExtensions)
- [OnixLabs.Core.ReadOnlySequenceExtensions](OnixLabs.Core.ReadOnlySequenceExtensions)
- [OnixLabs.Core.ReadOnlySpanExtensions](OnixLabs.Core.ReadOnlySpanExtensions)
- [OnixLabs.Core.StringExtensions](OnixLabs.Core.StringExtensions)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
