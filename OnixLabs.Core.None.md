# None&lt;T&gt; Class

Represents an **absent** optional value — the case of [`Optional<T>`](OnixLabs.Core.Optional) that holds no value.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Optional<T>` → `None<T>` |
| **Implements** | `IValueEquatable<Optional<T>>` (inherited from `Optional<T>`) |

## Definition

```csharp
public sealed class None<T> : Optional<T>
    where T : notnull
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. Constrained to `notnull`. |

## Remarks

`None<T>` is one of the two cases of [`Optional<T>`](OnixLabs.Core.Optional) and signifies that **no value is present**. Because `Optional<T>` is a `closed` class, a C# 15 `switch` over `Some<T>` and `None<T>` is exhaustive without a discard arm. It carries no data and exposes no public members of its own beyond those inherited from `Optional<T>`.

The constructor is `private`. A single shared instance is allocated per closed type `T` and is accessible through the static [`Optional<T>.None`](OnixLabs.Core.Optional#none) field. You should never need to reference `None<T>` by type directly — use the static field, the [`Of`](OnixLabs.Core.Optional#oft) factory, or an implicit `null` conversion to obtain an absent optional.

`None<T>` inherits all members of [`Optional<T>`](OnixLabs.Core.Optional). [`HasValue`](OnixLabs.Core.Optional#hasvalue) always returns `false` for a `None<T>`. [`GetValueOrThrow()`](OnixLabs.Core.Optional#getvalueorthrow) throws `InvalidOperationException`. [`GetValueOrDefault()`](OnixLabs.Core.Optional#getvalueordefault) returns `default(T)`. [`ToString()`](OnixLabs.Core.Optional#tostring) returns `"None"`.

Use [`Optional<T>.IsNone(Optional<T>)`](OnixLabs.Core.Optional#isnoneoptionalt), [`HasValue`](OnixLabs.Core.Optional#hasvalue), or a C# pattern match (`is None<T>`) to detect the absent case.

## Examples

```csharp
using OnixLabs.Core;

// Access the shared singleton.
Optional<int> none = Optional<int>.None;
Console.WriteLine(none.HasValue);          // False
Console.WriteLine(none.ToString());        // None

// Implicit null conversion also yields None.
Optional<string> implicitNone = null;
Console.WriteLine(implicitNone.HasValue);  // False

// Strip-default factory yields None for default values.
Optional<int> stripped = Optional<int>.Of(0);
Console.WriteLine(stripped.HasValue);      // False

// Pattern match to detect absence.
Optional<string> optional = Optional<string>.None;
if (optional is None<string>)
{
    Console.WriteLine("No value present.");
}

// GetValueOrDefault returns the specified fallback.
string result = Optional<string>.None.GetValueOrDefault("fallback"); // "fallback"
```

## See Also

- [Optional&lt;T&gt;](OnixLabs.Core.Optional)
- [Some&lt;T&gt;](OnixLabs.Core.Some)
- [OptionalEqualityComparer&lt;T&gt;](OnixLabs.Core.OptionalEqualityComparer)
- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
