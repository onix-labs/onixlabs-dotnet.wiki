# Value Semantics Interfaces

Two complementary interfaces — `IValueEquatable<T>` and `IValueComparable<T>` — that extend the standard .NET equality and comparison contracts with the operator overloads required for full **value semantics**.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |

## Remarks

A type has **value semantics** when two instances are considered equal because they hold the same data, rather than because they are the same reference. The .NET base class library models part of this through `IEquatable<T>` (typed equality) and `IComparable<T>` / `IComparable` (ordering), but neither of those interfaces requires a type to expose the corresponding operators — `==`, `!=`, `<`, `<=`, `>`, `>=`.

The interfaces in this namespace close that gap. By building on C# 11 [static abstract interface members](https://learn.microsoft.com/dotnet/csharp/whats-new/tutorials/static-virtual-interface-members), they make the operators part of the contract, so that any type declared to have value semantics is guaranteed to support the natural operator syntax in addition to the method-based API.

Both interfaces use the [curiously recurring template pattern (CRTP)](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern) self-constraint `where T : IValueEquatable<T>` (respectively `IValueComparable<T>`). This ties the static abstract operators to the concrete implementing type, so the operators accept and return the derived type rather than the interface.

> **Note**
> These interfaces declare the operator contract; they do **not** provide an implementation. An implementing type must still supply the operator bodies, override `Equals` and `GetHashCode`, and implement the inherited `IEquatable<T>` / `IComparable<T>` members. They are most commonly consumed indirectly — for example, [`Result<T>`](OnixLabs.Core.Result-T) and the cryptographic primitives in `OnixLabs.Security.Cryptography` implement them to guarantee a consistent equality and ordering surface across the library.

---

# IValueEquatable&lt;T&gt; Interface

Defines an extension to the default `IEquatable<T>` interface, adding the equality and inequality operators.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Implements** | `IEquatable<T>` |

## Definition

```csharp
public interface IValueEquatable<T> : IEquatable<T> where T : IValueEquatable<T>
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The underlying type of the objects to compare. The self-referential constraint `where T : IValueEquatable<T>` is the [curiously recurring template pattern](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern), which binds the static abstract operators to the concrete implementing type. |

## Remarks

`IValueEquatable<T>` augments `IEquatable<T>` with the `==` and `!=` operators, declared as **static abstract** members. Implementers must provide both operators along with the inherited `Equals(T?)` method. Conventionally, a type that implements this interface also overrides `object.Equals(object?)` and `object.GetHashCode()` so that equality is consistent across all usage paths.

Both operators accept nullable parameters, allowing `null` operands on either side; a correct implementation treats two `null` references as equal.

## Members

| Operator | Description |
| --- | --- |
| [`operator ==(T?, T?)`](#operator-t-t) | Performs an equality comparison between two object instances. |
| [`operator !=(T?, T?)`](#operator-t-t-1) | Performs an inequality comparison between two object instances. |

### operator ==(T?, T?)

```csharp
public static abstract bool operator ==(T? left, T? right);
```

Performs an equality comparison between two object instances.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `T?` | The left-hand instance to compare. |
| `right` | `T?` | The right-hand instance to compare. |

**Returns** — `true` if the `left` instance is equal to the `right` instance; otherwise, `false`.

### operator !=(T?, T?)

```csharp
public static abstract bool operator !=(T? left, T? right);
```

Performs an inequality comparison between two object instances.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `T?` | The left-hand instance to compare. |
| `right` | `T?` | The right-hand instance to compare. |

**Returns** — `true` if the `left` instance is not equal to the `right` instance; otherwise, `false`.

---

# IValueComparable&lt;T&gt; Interface

Defines an extension to the default `IComparable<T>` and `IComparable` interfaces, adding the equality, inequality, greater-than, greater-than-or-equal, less-than, and less-than-or-equal operators.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Implements** | `IComparable<T>`, `IComparable` |

## Definition

```csharp
public interface IValueComparable<in T> : IComparable<T>, IComparable where T : IValueComparable<T>
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The underlying type of the objects to compare. It is declared **contravariant** (`in T`) and constrained by the [curiously recurring template pattern](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern), `where T : IValueComparable<T>`, binding the static abstract operators to the concrete implementing type. |

## Remarks

`IValueComparable<T>` augments `IComparable<T>` and the non-generic `IComparable` with a full set of relational operators — `==`, `!=`, `>`, `>=`, `<`, `<=` — declared as **static abstract** members. Implementers must provide all six operators along with the inherited `CompareTo(T?)` and `CompareTo(object?)` methods.

Because ordering implies equality, a type that implements `IValueComparable<T>` typically also implements [`IValueEquatable<T>`](#ivalueequatablet-interface) (or otherwise overrides `Equals` and `GetHashCode`) so that the `==` and `!=` operators required by both interfaces remain consistent with `CompareTo` returning zero.

> **Note**
> Unlike the operators on [`IValueEquatable<T>`](#ivalueequatablet-interface), the relational operators here take non-nullable `T` parameters.

## Members

| Operator | Description |
| --- | --- |
| [`operator ==(T, T)`](#operator-t-t-2) | Performs an equality comparison between two object instances. |
| [`operator !=(T, T)`](#operator-t-t-3) | Performs an inequality comparison between two object instances. |
| [`operator >(T, T)`](#operator-t-t-4) | Performs a greater-than comparison between two object instances. |
| [`operator >=(T, T)`](#operator-t-t-5) | Performs a greater-than-or-equal comparison between two object instances. |
| [`operator <(T, T)`](#operator-t-t-6) | Performs a less-than comparison between two object instances. |
| [`operator <=(T, T)`](#operator-t-t-7) | Performs a less-than-or-equal comparison between two object instances. |

### operator ==(T, T)

```csharp
public static abstract bool operator ==(T left, T right);
```

Performs an equality comparison between two object instances.

**Returns** — `true` if `left` is equal to `right`; otherwise, `false`.

### operator !=(T, T)

```csharp
public static abstract bool operator !=(T left, T right);
```

Performs an inequality comparison between two object instances.

**Returns** — `true` if `left` is not equal to `right`; otherwise, `false`.

### operator >(T, T)

```csharp
public static abstract bool operator >(T left, T right);
```

Performs a greater-than comparison between two object instances.

**Returns** — `true` if `left` is greater than `right`; otherwise, `false`.

### operator >=(T, T)

```csharp
public static abstract bool operator >=(T left, T right);
```

Performs a greater-than-or-equal comparison between two object instances.

**Returns** — `true` if `left` is greater than or equal to `right`; otherwise, `false`.

### operator <(T, T)

```csharp
public static abstract bool operator <(T left, T right);
```

Performs a less-than comparison between two object instances.

**Returns** — `true` if `left` is less than `right`; otherwise, `false`.

### operator <=(T, T)

```csharp
public static abstract bool operator <=(T left, T right);
```

Performs a less-than-or-equal comparison between two object instances.

**Returns** — `true` if `left` is less than or equal to `right`; otherwise, `false`.

---

## Examples

### Implementing IValueEquatable&lt;T&gt;

The following value-semantic type compares solely by its data. It implements `Equals(T?)` from `IEquatable<T>`, overrides `Equals(object?)` and `GetHashCode`, and supplies the two operators required by `IValueEquatable<T>`.

```csharp
using System;
using OnixLabs.Core;

public sealed class Money : IValueEquatable<Money>
{
    public Money(decimal amount, string currency)
    {
        Amount = amount;
        Currency = currency;
    }

    public decimal Amount { get; }
    public string Currency { get; }

    public bool Equals(Money? other) =>
        other is not null && Amount == other.Amount && Currency == other.Currency;

    public override bool Equals(object? obj) => Equals(obj as Money);

    public override int GetHashCode() => HashCode.Combine(Amount, Currency);

    public static bool operator ==(Money? left, Money? right) =>
        Equals(left, right);

    public static bool operator !=(Money? left, Money? right) =>
        !Equals(left, right);
}

var a = new Money(10m, "GBP");
var b = new Money(10m, "GBP");

Console.WriteLine(a == b);       // True  (value equality)
Console.WriteLine(a.Equals(b));  // True
```

### Implementing IValueComparable&lt;T&gt;

A type that is also ordered implements `CompareTo` and provides the full set of relational operators. Implementing both [`IValueEquatable<T>`](#ivalueequatablet-interface) and `IValueComparable<T>` keeps equality and ordering consistent.

```csharp
using System;
using OnixLabs.Core;

public readonly struct Version : IValueEquatable<Version>, IValueComparable<Version>
{
    public Version(int major, int minor)
    {
        Major = major;
        Minor = minor;
    }

    public int Major { get; }
    public int Minor { get; }

    public bool Equals(Version other) => Major == other.Major && Minor == other.Minor;

    public override bool Equals(object? obj) => obj is Version other && Equals(other);

    public override int GetHashCode() => HashCode.Combine(Major, Minor);

    public int CompareTo(Version other)
    {
        int result = Major.CompareTo(other.Major);
        return result != 0 ? result : Minor.CompareTo(other.Minor);
    }

    public int CompareTo(object? obj)
    {
        if (obj is null) return 1;
        if (obj is Version other) return CompareTo(other);
        throw new ArgumentException($"Object must be of type {nameof(Version)}.", nameof(obj));
    }

    public static bool operator ==(Version left, Version right) => left.Equals(right);
    public static bool operator !=(Version left, Version right) => !left.Equals(right);
    public static bool operator >(Version left, Version right) => left.CompareTo(right) > 0;
    public static bool operator >=(Version left, Version right) => left.CompareTo(right) >= 0;
    public static bool operator <(Version left, Version right) => left.CompareTo(right) < 0;
    public static bool operator <=(Version left, Version right) => left.CompareTo(right) <= 0;
}

var v1 = new Version(1, 2);
var v2 = new Version(1, 5);

Console.WriteLine(v1 < v2);   // True
Console.WriteLine(v1 == v2);  // False
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [OnixLabs.Core.BinaryConvertible](OnixLabs.Core.BinaryConvertible)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
