# Optional&lt;T&gt; Class

Represents an **optional value** — a functional *Optional* (also known as *Maybe* or *Option*) type that makes the presence or absence of a value explicit in the type system, as an alternative to using `null`.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Optional<T>` |
| **Implements** | `IValueEquatable<Optional<T>>` (and therefore `IEquatable<Optional<T>>`) |
| **Derived** | [`Some<T>`](#somet-class), [`None<T>`](#nonet-class) |

## Definition

```csharp
public abstract class Optional<T> : IValueEquatable<Optional<T>>
    where T : notnull
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. Constrained to `notnull`, so `Optional<T>` always describes a value type or a non-nullable reference type. |

## Remarks

`Optional<T>` models the **Optional / Maybe pattern** as a closed (discriminated) hierarchy with exactly two cases:

- [`Some<T>`](#somet-class) — a *present* value, holding the underlying `T` in its [`Value`](#value) property.
- [`None<T>`](#nonet-class) — an *absent* value, carrying no data.

The base constructor is `internal`, and both cases are `sealed`, so the only instances that can exist are `Some<T>` and `None<T>`. This lets you pattern-match exhaustively over the two cases, or use the [`Match`](#matchactiont-action), [`Select`](#selecttresultfunct-tresult), and [`SelectMany`](#selectmanytresultfunct-optionaltresult) methods to operate on the value without ever touching `null`.

There are several ways to construct an `Optional<T>`, and they differ in how they treat default values:

- [`Some(T)`](#somet) wraps any non-`null` value, **including value-type defaults** such as `0` or `Guid.Empty`. Passing `null` throws.
- The [implicit conversion](#implicit-operator-optionaltt) from `T` behaves like `Some` for non-`null` values and yields [`None`](#none) for `null`. Value-type defaults are preserved as `Some`.
- [`Of(T?)`](#oft) performs **strip-default wrapping**: any `null` *or* `default` value collapses to [`None`](#none), so `Of(0)`, `Of(Guid.Empty)`, and `Of(default)` all return `None`.
- [`Of<TStruct>(TStruct?)`](#oftstructtstruct) lifts a `Nullable<TStruct>` into an `Optional<TStruct>`, mapping `null` to `None` and a present value to `Some`.

> **Note**
> Choose the construction style by intent. Prefer [`Of(T?)`](#oft) when value-type defaults should be treated as absent (for example, dictionary-lookup or struct-default APIs). Prefer [`Some`](#somet) or the implicit conversion when only `null` should be treated as absent.

Equality is **value-based** and delegates to [`OptionalEqualityComparer<T>`](#optionalequalitycomparert-class): two `None` instances are equal, a `Some` is never equal to a `None`, and two `Some` instances are equal when their underlying values are equal. [`GetHashCode()`](#gethashcode) returns the hash of the underlying value for `Some`, and `0` for `None`. [`ToString()`](#tostring) returns the underlying value's string representation for `Some`, and `"None"` for `None`.

## Examples

### Creating optional values

```csharp
using OnixLabs.Core;

Optional<int> some = Optional<int>.Some(42);   // Some(42)
Optional<int> none = Optional<int>.None;       // None

Optional<string> implicitSome = "hello";       // Some("hello") via implicit conversion
Optional<string> implicitNone = null;          // None via implicit conversion

// Strip-default wrapping: value-type defaults collapse to None.
Optional<int> stripped = Optional<int>.Of(0);  // None
Optional<int> kept = 0;                         // Some(0) via implicit conversion

// Lifting a Nullable<T>.
int? maybe = 10;
Optional<int> lifted = Optional<int>.Of(maybe); // Some(10)
```

### Matching and transforming

```csharp
Optional<int> optional = Optional<int>.Some(21);

// Branch on presence/absence and produce a result.
string message = optional.Match(
    some: value => $"The value is {value}.",
    none: () => "There is no value.");

// Transform the underlying value, propagating None unchanged.
Optional<string> mapped = optional.Select(value => (value * 2).ToString()); // Some("42")

// Chain operations that themselves return Optional<T>.
Optional<int> chained = optional.SelectMany(value => Optional<int>.Of(value - 21)); // None (Of(0) is None)
```

### Reading the value safely

```csharp
Optional<string> optional = "value";

if (optional.HasValue)
{
    string value = optional.GetValueOrThrow();
}

string orDefault = Optional<string>.None.GetValueOrDefault("fallback"); // "fallback"
```

## Fields

| Field | Type | Description |
| --- | --- | --- |
| [`None`](#none) | `None<T>` | The shared singleton representing an absent optional value. |

### None

```csharp
public static readonly None<T> None
```

The shared [`None<T>`](#nonet-class) singleton instance representing an absent optional value for the type `T`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`HasValue`](#hasvalue) | `bool` | Gets a value indicating whether the underlying value is present. |

### HasValue

```csharp
public bool HasValue { get; }
```

Gets a value indicating whether the underlying value of the current `Optional<T>` instance is present.

**Returns** — `true` if the current instance is a [`Some<T>`](#somet-class); otherwise, `false`.

## Methods

### Static Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`IsNone(Optional<T>)`](#isnoneoptionalt) | `bool` | Determines whether the specified instance is [`None<T>`](#nonet-class). |
| [`IsSome(Optional<T>)`](#issomeoptionalt) | `bool` | Determines whether the specified instance is [`Some<T>`](#somet-class). |
| [`Of(T?)`](#oft) | `Optional<T>` | Creates an optional value, treating `null`/`default` as absent. |
| [`Of<TStruct>(TStruct?)`](#oftstructtstruct) | `Optional<TStruct>` | Lifts a `Nullable<TStruct>` into an optional value. |
| [`Some(T)`](#somet) | `Some<T>` | Creates a present optional value from a non-`null` value. |

### Instance Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Equals(Optional<T>?)`](#equalsoptionalt) | `bool` | Determines whether this instance equals another optional value. |
| [`Equals(object?)`](#equalsobject) | `bool` | Determines whether this instance equals another object. |
| [`GetHashCode()`](#gethashcode) | `int` | Returns a hash code derived from the underlying value. |
| [`GetValueOrDefault()`](#getvalueordefault) | `T?` | Gets the underlying value, or the default of `T` if absent. |
| [`GetValueOrDefault(T)`](#getvalueordefaultt) | `T` | Gets the underlying value, or a specified default if absent. |
| [`GetValueOrThrow()`](#getvalueorthrow) | `T` | Gets the underlying value, or throws if absent. |
| [`Match(Action<T>, Action)`](#matchactiont-action) | `void` | Executes the action matching the present/absent case. |
| [`Match<TResult>(Func<T, TResult>, Func<TResult>)`](#matchtresultfunct-tresult-functresult) | `TResult` | Executes the function matching the case and returns its result. |
| [`Select<TResult>(Func<T, TResult>)`](#selecttresultfunct-tresult) | `Optional<TResult>` | Projects the underlying value into a new optional value. |
| [`SelectMany<TResult>(Func<T, Optional<TResult>>)`](#selectmanytresultfunct-optionaltresult) | `Optional<TResult>` | Projects and flattens the underlying value into a new optional value. |
| [`ToResult()`](#toresult) | `Result<Optional<T>>` | Wraps this instance into a successful result. |
| [`ToString()`](#tostring) | `string` | Returns the string representation of the underlying value, or `"None"`. |

---

### IsNone(Optional&lt;T&gt;)

```csharp
public static bool IsNone(Optional<T> value)
```

Determines whether the specified `Optional<T>` instance is [`None<T>`](#nonet-class).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `Optional<T>` | The optional value to check. |

**Returns** — `true` if `value` is a [`None<T>`](#nonet-class); otherwise, `false`.

### IsSome(Optional&lt;T&gt;)

```csharp
public static bool IsSome(Optional<T> value)
```

Determines whether the specified `Optional<T>` instance is [`Some<T>`](#somet-class).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `Optional<T>` | The optional value to check. |

**Returns** — `true` if `value` is a [`Some<T>`](#somet-class); otherwise, `false`.

### Of(T?)

```csharp
public static Optional<T> Of(T? value)
```

Creates a new `Optional<T>` instance using **strip-default wrapping**: the underlying value is present only if `value` is neither `null` nor equal to `default(T)` (compared with `EqualityComparer<T>.Default`); otherwise the result is [`None`](#none).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T?` | The underlying optional value. |

**Returns** — [`Some`](#somet) wrapping `value` if it is non-`null` and not the default of `T`; otherwise [`None`](#none).

### Of&lt;TStruct&gt;(TStruct?)

```csharp
public static Optional<TStruct> Of<TStruct>(TStruct? value)
    where TStruct : struct
```

Creates a new `Optional<TStruct>` instance from a `Nullable<TStruct>`, where the underlying value is present if `value` is not `null`; otherwise the result is `None`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `TStruct?` | The nullable value type to lift into an optional value. |

| Type Parameter | Description |
| --- | --- |
| `TStruct` | The underlying value type of the optional value. Constrained to `struct`. |

**Returns** — `Optional<TStruct>.Some(value.Value)` if `value` has a value; otherwise `Optional<TStruct>.None`.

### Some(T)

```csharp
public static Some<T> Some(T value)
```

Creates a new [`Some<T>`](#somet-class) instance wrapping the specified non-`null` value. Unlike [`Of(T?)`](#oft), value-type defaults (for example `0`) are preserved as `Some`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The underlying optional value. Must not be `null`. |

**Returns** — A [`Some<T>`](#somet-class) instance holding `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | `value` is `null`. |

### Equals(Optional&lt;T&gt;?)

```csharp
public bool Equals(Optional<T>? other)
```

Determines whether the current instance is equal to another `Optional<T>` instance, delegating to [`OptionalEqualityComparer<T>.Default`](#default). Two `None` instances are equal; a `Some` and a `None` are not equal; two `Some` instances are equal when their underlying values are equal.

**Returns** — `true` if the instances are equal; otherwise, `false`.

### Equals(object?)

```csharp
public sealed override bool Equals(object? obj)
```

Determines whether the current instance is equal to another object. Behaves as [`Equals(Optional<T>?)`](#equalsoptionalt) when `obj` is an `Optional<T>`.

**Returns** — `true` if `obj` is an equal `Optional<T>`; otherwise, `false`.

### GetHashCode()

```csharp
public sealed override int GetHashCode()
```

Returns a hash code for the current instance. For a [`Some<T>`](#somet-class), returns the hash code of the underlying value; for a [`None<T>`](#nonet-class), returns `0`.

**Returns** — A 32-bit signed integer hash code.

### GetValueOrDefault()

```csharp
public T? GetValueOrDefault()
```

Gets the underlying value if present; otherwise returns the default value of `T`.

**Returns** — The underlying value if the current instance is a [`Some<T>`](#somet-class); otherwise `default(T)`.

### GetValueOrDefault(T)

```csharp
public T GetValueOrDefault(T defaultValue)
```

Gets the underlying value if present; otherwise returns the specified default value.

| Parameter | Type | Description |
| --- | --- | --- |
| `defaultValue` | `T` | The default value to return when the underlying value is absent. |

**Returns** — The underlying value if the current instance is a [`Some<T>`](#somet-class); otherwise `defaultValue`.

### GetValueOrThrow()

```csharp
public T GetValueOrThrow()
```

Gets the underlying value if present; otherwise throws.

**Returns** — The underlying value held by the current [`Some<T>`](#somet-class).

**Exceptions**

| Exception | Condition |
| --- | --- |
| `InvalidOperationException` | The underlying value is absent (the current instance is a [`None<T>`](#nonet-class)). |

### Match(Action&lt;T&gt;, Action)

```csharp
public void Match(Action<T>? some = null, Action? none = null)
```

Executes the action that matches the current case. If the value is present and `some` is non-`null`, `some` is invoked with the underlying value; otherwise, if `none` is non-`null`, `none` is invoked.

| Parameter | Type | Description |
| --- | --- | --- |
| `some` | `Action<T>?` | The action to execute when the underlying value is present. Optional. |
| `none` | `Action?` | The action to execute when the underlying value is absent. Optional. |

### Match&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;TResult&gt;)

```csharp
public TResult Match<TResult>(Func<T, TResult> some, Func<TResult> none)
```

Executes the function that matches the current case and returns its result.

| Parameter | Type | Description |
| --- | --- | --- |
| `some` | `Func<T, TResult>` | The function to execute when the underlying value is present. |
| `none` | `Func<TResult>` | The function to execute when the underlying value is absent. |

| Type Parameter | Description |
| --- | --- |
| `TResult` | The type of the result produced by the matching function. |

**Returns** — The result of `some` if the value is present; otherwise the result of `none`.

### Select&lt;TResult&gt;(Func&lt;T, TResult&gt;)

```csharp
public Optional<TResult> Select<TResult>(Func<T, TResult> selector)
    where TResult : notnull
```

Projects the underlying value through `selector`, returning a new optional value. If the current instance is absent, the result is `Optional<TResult>.None` and `selector` is not invoked.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, TResult>` | The function to apply to the underlying value. |

| Type Parameter | Description |
| --- | --- |
| `TResult` | The type of the result produced by the selector. Constrained to `notnull`. |

**Returns** — An `Optional<TResult>` containing the result of `selector` if the current value is present; otherwise `Optional<TResult>.None`.

### SelectMany&lt;TResult&gt;(Func&lt;T, Optional&lt;TResult&gt;&gt;)

```csharp
public Optional<TResult> SelectMany<TResult>(Func<T, Optional<TResult>> selector)
    where TResult : notnull
```

Projects the underlying value through `selector` and flattens the result, returning a new optional value. If the current instance is absent, the result is `Optional<TResult>.None` and `selector` is not invoked.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, Optional<TResult>>` | The function to apply to the underlying value. |

| Type Parameter | Description |
| --- | --- |
| `TResult` | The type of the result produced by the selector. Constrained to `notnull`. |

**Returns** — The `Optional<TResult>` produced by `selector` if the current value is present; otherwise `Optional<TResult>.None`.

### ToResult()

```csharp
public Result<Optional<T>> ToResult()
```

Wraps the current instance into a new, successful [`Result<T>`](OnixLabs.Core.Result-T).

**Returns** — A successful `Result<Optional<T>>` containing the current `Optional<T>` instance.

### ToString()

```csharp
public sealed override string ToString()
```

Returns the string representation of the current instance. For a [`Some<T>`](#somet-class), returns the underlying value's `ToString()` (or `string.Empty` if that returns `null`); for a [`None<T>`](#nonet-class), returns `"None"`.

**Returns** — The string representation of the underlying value, or `"None"`.

## Operators

| Operator | Description |
| --- | --- |
| [`implicit operator Optional<T>(T?)`](#implicit-operator-optionaltt) | Converts a value of type `T` into an optional value. |
| [`explicit operator T(Optional<T>)`](#explicit-operator-toptionalt) | Extracts the underlying value, throwing if absent. |
| [`operator ==`](#operator-) | Determines whether two instances are equal. |
| [`operator !=`](#operator--1) | Determines whether two instances are not equal. |

### implicit operator Optional&lt;T&gt;(T?)

```csharp
public static implicit operator Optional<T>(T? value)
```

Implicitly converts `value` into an `Optional<T>`. A `null` value becomes [`None`](#none); any non-`null` value (including value-type defaults such as `0`) becomes [`Some`](#somet).

**Returns** — [`Some`](#somet) wrapping `value` if it is non-`null`; otherwise [`None`](#none).

### explicit operator T(Optional&lt;T&gt;)

```csharp
public static explicit operator T(Optional<T> value)
```

Explicitly extracts the underlying value of `value` by calling [`GetValueOrThrow()`](#getvalueorthrow).

**Returns** — The underlying value of `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `InvalidOperationException` | The underlying value of `value` is absent. |

### operator ==

```csharp
public static bool operator ==(Optional<T>? left, Optional<T>? right)
```

Performs an equality comparison between two instances. Returns `true` if `left` is equal to `right`; otherwise, `false`. Two `null` references are considered equal.

### operator !=

```csharp
public static bool operator !=(Optional<T>? left, Optional<T>? right)
```

Performs an inequality comparison between two instances. Returns `true` if `left` is not equal to `right`; otherwise, `false`.

---

# Some&lt;T&gt; Class

Represents a **present** optional value — the case of [`Optional<T>`](#optionalt-class) that holds an underlying value.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Optional<T>` → `Some<T>` |

## Definition

```csharp
public sealed class Some<T> : Optional<T>
    where T : notnull
```

## Remarks

`Some<T>` is one of the two cases of [`Optional<T>`](#optionalt-class) and signifies that a value is present. Instances are created through [`Optional<T>.Some(T)`](#somet), [`Optional<T>.Of(T?)`](#oft) (for non-default values), or the [implicit conversion](#implicit-operator-optionaltt) — the constructor is `internal`, so `Some<T>` cannot be instantiated directly. The wrapped value is exposed through the [`Value`](#value) property.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Value`](#value) | `T` | Gets the underlying optional value held by this instance. |

### Value

```csharp
public T Value { get; }
```

Gets the underlying value held by the current `Some<T>` instance. This value is guaranteed to be non-`null`.

**Returns** — The underlying optional value.

---

# None&lt;T&gt; Class

Represents an **absent** optional value — the case of [`Optional<T>`](#optionalt-class) that holds no value.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Optional<T>` → `None<T>` |

## Definition

```csharp
public sealed class None<T> : Optional<T>
    where T : notnull
```

## Remarks

`None<T>` is one of the two cases of [`Optional<T>`](#optionalt-class) and signifies that no value is present. It carries no data and exposes no public members of its own. Its constructor is `private`, and a single shared instance is reused for each `T`, accessible through the static [`Optional<T>.None`](#none) field. Use `IsNone`, `HasValue`, or pattern matching to detect the absent case.

---

# OptionalEqualityComparer&lt;T&gt; Class

Represents an equality comparer for comparing [`Optional<T>`](#optionalt-class) instances by value.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `OptionalEqualityComparer<T>` |
| **Implements** | `IEqualityComparer<Optional<T>>` |

## Definition

```csharp
public sealed class OptionalEqualityComparer<T>(EqualityComparer<T>? valueEqualityComparer = null)
    : IEqualityComparer<Optional<T>>
    where T : notnull
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The underlying type of the `Optional<T>` instances being compared. Constrained to `notnull`. |

## Remarks

`OptionalEqualityComparer<T>` defines the value-equality semantics used by [`Optional<T>.Equals`](#equalsoptionalt) and the equality operators. It compares two optional values by case and then by underlying value:

- Two `null` references, or the same reference, are equal.
- Two [`None<T>`](#nonet-class) instances are equal.
- A [`Some<T>`](#somet-class) and a [`None<T>`](#nonet-class) are never equal.
- Two [`Some<T>`](#somet-class) instances are equal when their underlying values are equal, as determined by the supplied `valueEqualityComparer`, or `EqualityComparer<T>.Default` if none was supplied.

The primary constructor accepts an optional `EqualityComparer<T>` used to compare the underlying values; pass a custom comparer to override the default value-equality behaviour. The [`Default`](#default) static field exposes a shared instance that uses `EqualityComparer<T>.Default`.

## Examples

```csharp
using OnixLabs.Core;
using System;
using System.Collections.Generic;

// Case-insensitive comparison of the underlying string values.
var comparer = new OptionalEqualityComparer<string>(
    EqualityComparer<string>.Create((x, y) => string.Equals(x, y, StringComparison.OrdinalIgnoreCase)));

Optional<string> a = "HELLO";
Optional<string> b = "hello";

bool equal = comparer.Equals(a, b); // true

// The default comparer is used by Optional<T> equality.
bool defaultEqual = OptionalEqualityComparer<int>.Default.Equals(
    Optional<int>.Some(1),
    Optional<int>.Some(1)); // true
```

## Fields

| Field | Type | Description |
| --- | --- | --- |
| [`Default`](#default) | `OptionalEqualityComparer<T>` | The default comparer instance. |

### Default

```csharp
public static readonly OptionalEqualityComparer<T> Default
```

The default `OptionalEqualityComparer<T>` instance, which compares underlying values using `EqualityComparer<T>.Default`. This is the comparer used by [`Optional<T>.Equals`](#equalsoptionalt).

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Equals(Optional<T>?, Optional<T>?)`](#equalsoptionalt-optionalt) | `bool` | Determines whether two optional values are equal. |
| [`GetHashCode(Optional<T>)`](#gethashcodeoptionalt) | `int` | Returns a hash code for the specified optional value. |

### Equals(Optional&lt;T&gt;?, Optional&lt;T&gt;?)

```csharp
public bool Equals(Optional<T>? x, Optional<T>? y)
```

Determines whether two `Optional<T>` instances are equal, following the case-and-value semantics described in the [Remarks](#remarks-3).

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `Optional<T>?` | The first optional value to compare. |
| `y` | `Optional<T>?` | The second optional value to compare. |

**Returns** — `true` if `x` and `y` are equal; otherwise, `false`.

### GetHashCode(Optional&lt;T&gt;)

```csharp
public int GetHashCode(Optional<T> obj)
```

Returns a hash code for the specified `Optional<T>` instance. For a [`Some<T>`](#somet-class), returns the hash code of its underlying value (computed using the configured value comparer or `EqualityComparer<T>.Default`); for a [`None<T>`](#nonet-class), returns `0`.

| Parameter | Type | Description |
| --- | --- | --- |
| `obj` | `Optional<T>` | The optional value for which to obtain a hash code. |

**Returns** — A 32-bit signed integer hash code.

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.Result](OnixLabs.Core.Result)
- [Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [OnixLabs.Core.ValueSemantics](OnixLabs.Core.ValueSemantics)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
</content>
</invoke>
