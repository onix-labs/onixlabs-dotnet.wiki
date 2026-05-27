# ResultEqualityComparer&lt;T&gt; Class

Represents an equality comparer for comparing [`Result<T>`](OnixLabs.Core.Result-T) instances.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `ResultEqualityComparer<T>` |
| **Implements** | `IEqualityComparer<Result<T>>` |

## Definition

```csharp
public sealed class ResultEqualityComparer<T>(EqualityComparer<T>? valueComparer = null) : IEqualityComparer<Result<T>>
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The underlying type of the [`Result<T>`](OnixLabs.Core.Result-T) instances being compared. |

## Constructors

| Constructor | Description |
| --- | --- |
| [`ResultEqualityComparer(EqualityComparer<T>?)`](#resultequalitycomparerequalitycomparert) | Initializes a new comparer with an optional value comparer. |

### ResultEqualityComparer(EqualityComparer&lt;T&gt;?)

```csharp
public ResultEqualityComparer(EqualityComparer<T>? valueComparer = null)
```

Initializes a new `ResultEqualityComparer<T>`. When `valueComparer` is `null`, the comparer falls back to the default equality comparer for `T` when comparing the values of two successful results.

| Parameter | Type | Description |
| --- | --- | --- |
| `valueComparer` | `EqualityComparer<T>?` | The comparer used to compare the underlying values of two [`Success<T>`](OnixLabs.Core.Success-T) instances. Pass `null` to use `EqualityComparer<T>.Default`. |

## Remarks

`ResultEqualityComparer<T>` is used internally by [`Result<T>.Equals(Result<T>?)`](OnixLabs.Core.Result-T#equalsresultt) via the [`Default`](#default) instance. The comparison rules are:

- Reference-equal instances (including two `null` references) are equal.
- A single `null` is never equal to a non-`null` instance.
- Two [`Failure<T>`](OnixLabs.Core.Failure-T) instances are equal when their `Exception` values are equal (via `object.Equals`).
- Two [`Success<T>`](OnixLabs.Core.Success-T) instances are equal when their `Value`s are equal under the value comparer.
- A [`Success<T>`](OnixLabs.Core.Success-T) is never equal to a [`Failure<T>`](OnixLabs.Core.Failure-T).

Pass a custom `EqualityComparer<T>` to the constructor to control how the values of two successful results are compared; for example, to use case-insensitive comparison for `Result<string>`.

## Fields

| Field | Type | Description |
| --- | --- | --- |
| [`Default`](#default) | `ResultEqualityComparer<T>` | The default comparer instance, using the default value comparer for `T`. |

### Default

```csharp
public static readonly ResultEqualityComparer<T> Default
```

The default `ResultEqualityComparer<T>` instance, constructed with no explicit value comparer (equivalent to passing `EqualityComparer<T>.Default`).

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Equals(Result<T>?, Result<T>?)`](#equalsresultt-resultt) | `bool` | Determines whether two results are equal. |
| [`GetHashCode(Result<T>)`](#gethashcoderesultt) | `int` | Returns a hash code for a result. |

### Equals(Result&lt;T&gt;?, Result&lt;T&gt;?)

```csharp
public bool Equals(Result<T>? x, Result<T>? y)
```

Determines whether the two specified results are equal, applying the rules described in [Remarks](#remarks).

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `Result<T>?` | The first result to compare. |
| `y` | `Result<T>?` | The second result to compare. |

**Returns** — `true` if the results are equal; otherwise, `false`.

### GetHashCode(Result&lt;T&gt;)

```csharp
public int GetHashCode(Result<T> obj)
```

Returns a hash code for the specified result. For a [`Success<T>`](OnixLabs.Core.Success-T) the value's hash code under the value comparer is used (or `0` when the value is `null`); for a [`Failure<T>`](OnixLabs.Core.Failure-T) (or any other result type) the result's own `GetHashCode()` is used.

| Parameter | Type | Description |
| --- | --- | --- |
| `obj` | `Result<T>` | The result for which to obtain a hash code. |

**Returns** — A 32-bit signed integer hash code.

## Examples

### Using the default comparer

```csharp
using OnixLabs.Core;

Result<int> a = Result<int>.Success(42);
Result<int> b = Result<int>.Success(42);
Result<int> c = Result<int>.Success(99);

bool eq = ResultEqualityComparer<int>.Default.Equals(a, b); // true
bool ne = ResultEqualityComparer<int>.Default.Equals(a, c); // false
```

### Using a custom value comparer

```csharp
using OnixLabs.Core;

// Case-insensitive comparison of string results
var comparer = new ResultEqualityComparer<string>(StringComparer.OrdinalIgnoreCase as EqualityComparer<string>);

Result<string> x = Result<string>.Success("Hello");
Result<string> y = Result<string>.Success("hello");

bool eq = comparer.Equals(x, y); // true
```

### Using as an IEqualityComparer in a dictionary or LINQ

```csharp
using OnixLabs.Core;

var results = new[]
{
    Result<int>.Success(1),
    Result<int>.Success(2),
    Result<int>.Success(1),
};

var distinct = results.Distinct(ResultEqualityComparer<int>.Default).ToList();
// distinct contains Success(1) and Success(2)
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [Success&lt;T&gt;](OnixLabs.Core.Success-T)
- [Failure&lt;T&gt;](OnixLabs.Core.Failure-T)
- [Result](OnixLabs.Core.Result)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
