# Some&lt;T&gt; Class

Represents a **present** optional value — the case of [`Optional<T>`](OnixLabs.Core.Optional) that holds an underlying value.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Optional<T>` → `Some<T>` |
| **Implements** | `IValueEquatable<Optional<T>>` (inherited from `Optional<T>`) |

## Definition

```csharp
public sealed class Some<T> : Optional<T>
    where T : notnull
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. Constrained to `notnull`. |

## Remarks

`Some<T>` is one of the two cases of [`Optional<T>`](OnixLabs.Core.Optional) and signifies that a value is **present**. Because `Optional<T>` is a `closed` class, a C# 15 `switch` over `Some<T>` and `None<T>` is exhaustive without a discard arm. Instances are created through:

- [`Optional<T>.Some(T)`](OnixLabs.Core.Optional#somet) — wraps any non-`null` value, preserving value-type defaults such as `0`.
- [`Optional<T>.Of(T?)`](OnixLabs.Core.Optional#oft) — for non-`null`, non-default values only.
- The [implicit conversion](OnixLabs.Core.Optional#implicit-operator-optionaltt) from `T` — for any non-`null` value.

The constructor is `internal`, so `Some<T>` cannot be instantiated directly. The wrapped value is exposed through the [`Value`](#value) property.

`Some<T>` inherits all members of [`Optional<T>`](OnixLabs.Core.Optional), including [`HasValue`](OnixLabs.Core.Optional#hasvalue) (always `true` for a `Some<T>`), the transformation methods [`Match`](OnixLabs.Core.Optional#matchactiont-action), [`Select`](OnixLabs.Core.Optional#selecttresultfunct-tresult), [`SelectMany`](OnixLabs.Core.Optional#selectmanytresultfunct-optionaltresult), and the value-access methods [`GetValueOrDefault`](OnixLabs.Core.Optional#getvalueordefault), [`GetValueOrThrow`](OnixLabs.Core.Optional#getvalueorthrow).

## Examples

```csharp
using OnixLabs.Core;

// Create via the static factory method.
Some<int> some = Optional<int>.Some(42);
Console.WriteLine(some.Value);       // 42
Console.WriteLine(some.HasValue);    // True

// Value-type defaults are preserved as Some.
Optional<int> zero = Optional<int>.Some(0);
Console.WriteLine(zero.HasValue);    // True
Console.WriteLine(((Some<int>)zero).Value); // 0

// Pattern match to access the value.
Optional<string> optional = "hello";
if (optional is Some<string> s)
{
    Console.WriteLine(s.Value);      // hello
}
```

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

## See Also

- [Optional&lt;T&gt;](OnixLabs.Core.Optional)
- [None&lt;T&gt;](OnixLabs.Core.None)
- [OptionalEqualityComparer&lt;T&gt;](OnixLabs.Core.OptionalEqualityComparer)
- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
