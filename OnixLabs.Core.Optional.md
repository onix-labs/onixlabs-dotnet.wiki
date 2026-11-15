# Optional&lt;T&gt; Class

Represents an **optional value** — a functional *Optional* (also known as *Maybe* or *Option*) type that makes the presence or absence of a value explicit in the type system, as an alternative to using `null`.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Optional<T>` |
| **Implements** | `IValueEquatable<Optional<T>>` (and therefore `IEquatable<Optional<T>>`) |
| **Derived** | [`Some<T>`](OnixLabs.Core.Some), [`None<T>`](OnixLabs.Core.None) |

## Definition

```csharp
public closed class Optional<T> : IValueEquatable<Optional<T>>
    where T : notnull
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. Constrained to `notnull`, so `Optional<T>` always describes a value type or a non-nullable reference type. |

## Remarks

`Optional<T>` models the **Optional / Maybe pattern** as a closed (discriminated) hierarchy with exactly two cases:

- [`Some<T>`](OnixLabs.Core.Some) — a *present* value, holding the underlying `T` in its `Value` property.
- [`None<T>`](OnixLabs.Core.None) — an *absent* value, carrying no data.

`Optional<T>` is a C# 15 `closed` class: it cannot be instantiated directly, its constructor is `private protected`, and both cases are `sealed`, so the only instances that can exist are `Some<T>` and `None<T>`. This lets you pattern-match exhaustively over the two cases, or use the [`Match`](#matchactiont-action), [`Select`](#selecttresultfunct-tresult), and [`SelectMany`](#selectmanytresultfunct-optionaltresult) methods to operate on the value without ever touching `null`.

Because the hierarchy is closed, the compiler knows that `Some<T>` and `None<T>` are the only cases. With C# 15, a `switch` over them is exhaustive without a discard arm:

```csharp
string message = optional switch
{
    Some<int> some => $"Value: {some.Value}",
    None<int> => "No value"
};
```

This works on every target framework, including .NET 8.0. Consumers compiling with an earlier language version see no change and can keep their existing discard arms.

There are several ways to construct an `Optional<T>`, and they differ in how they treat default values:

- [`Some(T)`](#somet) wraps any non-`null` value, **including value-type defaults** such as `0` or `Guid.Empty`. Passing `null` throws.
- The [implicit conversion](#implicit-operator-optionaltt) from `T` behaves like `Some` for non-`null` values and yields [`None`](#none) for `null`. Value-type defaults are preserved as `Some`.
- [`Of(T?)`](#oft) performs **strip-default wrapping**: any `null` *or* `default` value collapses to [`None`](#none), so `Of(0)`, `Of(Guid.Empty)`, and `Of(default)` all return `None`.
- [`Of<TStruct>(TStruct?)`](#oftstructtstruct) lifts a `Nullable<TStruct>` into an `Optional<TStruct>`, mapping `null` to `None` and a present value to `Some`.

> **Note**
> Choose the construction style by intent. Prefer [`Of(T?)`](#oft) when value-type defaults should be treated as absent (for example, dictionary-lookup or struct-default APIs). Prefer [`Some`](#somet) or the implicit conversion when only `null` should be treated as absent.

Equality is **value-based** and delegates to [`OptionalEqualityComparer<T>`](OnixLabs.Core.OptionalEqualityComparer): two `None` instances are equal, a `Some` is never equal to a `None`, and two `Some` instances are equal when their underlying values are equal. [`GetHashCode()`](#gethashcode) returns the hash of the underlying value for `Some`, and `0` for `None`. [`ToString()`](#tostring) returns the underlying value's string representation for `Some`, and `"None"` for `None`.

Asynchronous counterparts of `Match`, `Select`, and `SelectMany` are declared directly on `Optional<T>`: [`MatchAsync`](#matchasync-overloads), [`SelectAsync`](#selectasync-overloads), and [`SelectManyAsync`](#selectmanyasync-overloads). Each accepts `Task`-returning or `ValueTask`-returning delegates (with or without a `CancellationToken` parameter) and a trailing `CancellationToken cancellationToken = default`; overloads taking `ValueTask`-returning delegates return `ValueTask`/`ValueTask<…>`. Further overloads over `Task<Optional<T>>` and `ValueTask<Optional<T>>` receivers are provided by [OptionalExtensions](OnixLabs.Core.OptionalExtensions).

> **Overload resolution note**
> `MatchAsync`, `SelectAsync`, and `SelectManyAsync` have both `Task`-returning and `ValueTask`-returning delegate overloads. An `async` lambda (or a lambda whose body is only a `throw` expression) is convertible to both delegate types, so such a call is ambiguous and fails with compiler error CS0121. Give the lambda an explicit return type to select an overload, for example `async Task<Optional<User>> (id) => ...` or `async ValueTask (value) => ...`.

The concrete cases are documented on their own pages:

- [`Some<T>`](OnixLabs.Core.Some) — the present case.
- [`None<T>`](OnixLabs.Core.None) — the absent case.
- [`OptionalEqualityComparer<T>`](OnixLabs.Core.OptionalEqualityComparer) — the equality comparer used by `Optional<T>.Equals` and the equality operators.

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

The shared [`None<T>`](OnixLabs.Core.None) singleton instance representing an absent optional value for the type `T`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`HasValue`](#hasvalue) | `bool` | Gets a value indicating whether the underlying value is present. |

### HasValue

```csharp
public bool HasValue { get; }
```

Gets a value indicating whether the underlying value of the current `Optional<T>` instance is present.

**Returns** — `true` if the current instance is a [`Some<T>`](OnixLabs.Core.Some); otherwise, `false`.

## Methods

### Static Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`IsNone(Optional<T>)`](#isnoneoptionalt) | `bool` | Determines whether the specified instance is [`None<T>`](OnixLabs.Core.None). |
| [`IsSome(Optional<T>)`](#issomeoptionalt) | `bool` | Determines whether the specified instance is [`Some<T>`](OnixLabs.Core.Some). |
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
| [`MatchAsync(...)`](#matchasync-overloads) | `Task` / `Task<TResult>` / `ValueTask` / `ValueTask<TResult>` | Asynchronously executes the delegate matching the present/absent case. Overloads accept synchronous, `Task`-returning, or `ValueTask`-returning `some`/`none` delegates. |
| [`Select<TResult>(Func<T, TResult>)`](#selecttresultfunct-tresult) | `Optional<TResult>` | Projects the underlying value into a new optional value. |
| [`SelectAsync(...)`](#selectasync-overloads) | `Task<Optional<TResult>>` / `ValueTask<Optional<TResult>>` | Asynchronously projects the underlying value into a new optional value. |
| [`SelectMany<TResult>(Func<T, Optional<TResult>>)`](#selectmanytresultfunct-optionaltresult) | `Optional<TResult>` | Projects and flattens the underlying value into a new optional value. |
| [`SelectManyAsync(...)`](#selectmanyasync-overloads) | `Task<Optional<TResult>>` / `ValueTask<Optional<TResult>>` | Asynchronously projects and flattens the underlying value into a new optional value. |
| [`ToResult()`](#toresult) | `Result<Optional<T>>` | Wraps this instance into a successful result. |
| [`ToString()`](#tostring) | `string` | Returns the string representation of the underlying value, or `"None"`. |

---

### IsNone(Optional&lt;T&gt;)

```csharp
public static bool IsNone(Optional<T> value)
```

Determines whether the specified `Optional<T>` instance is [`None<T>`](OnixLabs.Core.None).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `Optional<T>` | The optional value to check. |

**Returns** — `true` if `value` is a [`None<T>`](OnixLabs.Core.None); otherwise, `false`.

### IsSome(Optional&lt;T&gt;)

```csharp
public static bool IsSome(Optional<T> value)
```

Determines whether the specified `Optional<T>` instance is [`Some<T>`](OnixLabs.Core.Some).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `Optional<T>` | The optional value to check. |

**Returns** — `true` if `value` is a [`Some<T>`](OnixLabs.Core.Some); otherwise, `false`.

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

Creates a new [`Some<T>`](OnixLabs.Core.Some) instance wrapping the specified non-`null` value. Unlike [`Of(T?)`](#oft), value-type defaults (for example `0`) are preserved as `Some`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The underlying optional value. Must not be `null`. |

**Returns** — A [`Some<T>`](OnixLabs.Core.Some) instance holding `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | `value` is `null`. |

### Equals(Optional&lt;T&gt;?)

```csharp
public bool Equals(Optional<T>? other)
```

Determines whether the current instance is equal to another `Optional<T>` instance, delegating to [`OptionalEqualityComparer<T>.Default`](OnixLabs.Core.OptionalEqualityComparer#default). Two `None` instances are equal; a `Some` and a `None` are not equal; two `Some` instances are equal when their underlying values are equal.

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

Returns a hash code for the current instance. For a [`Some<T>`](OnixLabs.Core.Some), returns the hash code of the underlying value; for a [`None<T>`](OnixLabs.Core.None), returns `0`.

**Returns** — A 32-bit signed integer hash code.

### GetValueOrDefault()

```csharp
public T? GetValueOrDefault()
```

Gets the underlying value if present; otherwise returns the default value of `T`.

**Returns** — The underlying value if the current instance is a [`Some<T>`](OnixLabs.Core.Some); otherwise `default(T)`.

### GetValueOrDefault(T)

```csharp
public T GetValueOrDefault(T defaultValue)
```

Gets the underlying value if present; otherwise returns the specified default value.

| Parameter | Type | Description |
| --- | --- | --- |
| `defaultValue` | `T` | The default value to return when the underlying value is absent. |

**Returns** — The underlying value if the current instance is a [`Some<T>`](OnixLabs.Core.Some); otherwise `defaultValue`.

### GetValueOrThrow()

```csharp
public T GetValueOrThrow()
```

Gets the underlying value if present; otherwise throws.

**Returns** — The underlying value held by the current [`Some<T>`](OnixLabs.Core.Some).

**Exceptions**

| Exception | Condition |
| --- | --- |
| `InvalidOperationException` | The underlying value is absent (the current instance is a [`None<T>`](OnixLabs.Core.None)). |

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

### MatchAsync Overloads

Asynchronously executes the delegate that matches the current `Optional<T>`: `some` receives the underlying value when present; otherwise `none` is invoked. Overloads cover combinations of synchronous, `Task`-returning, and `ValueTask`-returning `some`/`none` delegates (at least one asynchronous), with and without a `CancellationToken` parameter, for both the `void` and value-returning (`<TResult>`) forms. Both delegates are optional in the `void` forms.

| Overload | Returns | Delegates |
| --- | --- | --- |
| `MatchAsync(Func<T, Task>?, Action?, CancellationToken)` | `Task` | `some`: `Task`-returning; `none`: synchronous |
| `MatchAsync(Func<T, ValueTask>?, Action?, CancellationToken)` | `ValueTask` | `some`: `ValueTask`-returning; `none`: synchronous |
| `MatchAsync(Func<T, CancellationToken, Task>?, Action?, CancellationToken)` | `Task` | `some`: `Task`-returning (cancellable); `none`: synchronous |
| `MatchAsync(Func<T, CancellationToken, ValueTask>?, Action?, CancellationToken)` | `ValueTask` | `some`: `ValueTask`-returning (cancellable); `none`: synchronous |
| `MatchAsync(Action<T>?, Func<Task>?, CancellationToken)` | `Task` | `some`: synchronous; `none`: `Task`-returning |
| `MatchAsync(Action<T>?, Func<ValueTask>?, CancellationToken)` | `ValueTask` | `some`: synchronous; `none`: `ValueTask`-returning |
| `MatchAsync(Action<T>?, Func<CancellationToken, Task>?, CancellationToken)` | `Task` | `some`: synchronous; `none`: `Task`-returning (cancellable) |
| `MatchAsync(Action<T>?, Func<CancellationToken, ValueTask>?, CancellationToken)` | `ValueTask` | `some`: synchronous; `none`: `ValueTask`-returning (cancellable) |
| `MatchAsync(Func<T, Task>?, Func<Task>?, CancellationToken)` | `Task` | `some`: `Task`-returning; `none`: `Task`-returning |
| `MatchAsync(Func<T, ValueTask>?, Func<ValueTask>?, CancellationToken)` | `ValueTask` | `some`: `ValueTask`-returning; `none`: `ValueTask`-returning |
| `MatchAsync(Func<T, CancellationToken, Task>?, Func<CancellationToken, Task>?, CancellationToken)` | `Task` | `some`: `Task`-returning (cancellable); `none`: `Task`-returning (cancellable) |
| `MatchAsync(Func<T, CancellationToken, ValueTask>?, Func<CancellationToken, ValueTask>?, CancellationToken)` | `ValueTask` | `some`: `ValueTask`-returning (cancellable); `none`: `ValueTask`-returning (cancellable) |
| `MatchAsync<TResult>(Func<T, Task<TResult>>, Func<TResult>, CancellationToken)` | `Task<TResult>` | `some`: `Task`-returning; `none`: synchronous |
| `MatchAsync<TResult>(Func<T, ValueTask<TResult>>, Func<TResult>, CancellationToken)` | `ValueTask<TResult>` | `some`: `ValueTask`-returning; `none`: synchronous |
| `MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, Func<TResult>, CancellationToken)` | `Task<TResult>` | `some`: `Task`-returning (cancellable); `none`: synchronous |
| `MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, Func<TResult>, CancellationToken)` | `ValueTask<TResult>` | `some`: `ValueTask`-returning (cancellable); `none`: synchronous |
| `MatchAsync<TResult>(Func<T, TResult>, Func<Task<TResult>>, CancellationToken)` | `Task<TResult>` | `some`: synchronous; `none`: `Task`-returning |
| `MatchAsync<TResult>(Func<T, TResult>, Func<ValueTask<TResult>>, CancellationToken)` | `ValueTask<TResult>` | `some`: synchronous; `none`: `ValueTask`-returning |
| `MatchAsync<TResult>(Func<T, TResult>, Func<CancellationToken, Task<TResult>>, CancellationToken)` | `Task<TResult>` | `some`: synchronous; `none`: `Task`-returning (cancellable) |
| `MatchAsync<TResult>(Func<T, TResult>, Func<CancellationToken, ValueTask<TResult>>, CancellationToken)` | `ValueTask<TResult>` | `some`: synchronous; `none`: `ValueTask`-returning (cancellable) |
| `MatchAsync<TResult>(Func<T, Task<TResult>>, Func<Task<TResult>>, CancellationToken)` | `Task<TResult>` | `some`: `Task`-returning; `none`: `Task`-returning |
| `MatchAsync<TResult>(Func<T, ValueTask<TResult>>, Func<ValueTask<TResult>>, CancellationToken)` | `ValueTask<TResult>` | `some`: `ValueTask`-returning; `none`: `ValueTask`-returning |
| `MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, Func<CancellationToken, Task<TResult>>, CancellationToken)` | `Task<TResult>` | `some`: `Task`-returning (cancellable); `none`: `Task`-returning (cancellable) |
| `MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, Func<CancellationToken, ValueTask<TResult>>, CancellationToken)` | `ValueTask<TResult>` | `some`: `ValueTask`-returning (cancellable); `none`: `ValueTask`-returning (cancellable) |

```csharp
public async Task MatchAsync(Func<T, Task>? some = null, Action? none = null, CancellationToken cancellationToken = default)
public async ValueTask MatchAsync(Func<T, ValueTask>? some = null, Action? none = null, CancellationToken cancellationToken = default)
public async Task MatchAsync(Func<T, CancellationToken, Task>? some = null, Action? none = null, CancellationToken cancellationToken = default)
public async ValueTask MatchAsync(Func<T, CancellationToken, ValueTask>? some = null, Action? none = null, CancellationToken cancellationToken = default)
public async Task MatchAsync(Action<T>? some = null, Func<Task>? none = null, CancellationToken cancellationToken = default)
public async ValueTask MatchAsync(Action<T>? some = null, Func<ValueTask>? none = null, CancellationToken cancellationToken = default)
public async Task MatchAsync(Action<T>? some = null, Func<CancellationToken, Task>? none = null, CancellationToken cancellationToken = default)
public async ValueTask MatchAsync(Action<T>? some = null, Func<CancellationToken, ValueTask>? none = null, CancellationToken cancellationToken = default)
public async Task MatchAsync(Func<T, Task>? some = null, Func<Task>? none = null, CancellationToken cancellationToken = default)
public async ValueTask MatchAsync(Func<T, ValueTask>? some = null, Func<ValueTask>? none = null, CancellationToken cancellationToken = default)
public async Task MatchAsync(Func<T, CancellationToken, Task>? some = null, Func<CancellationToken, Task>? none = null, CancellationToken cancellationToken = default)
public async ValueTask MatchAsync(Func<T, CancellationToken, ValueTask>? some = null, Func<CancellationToken, ValueTask>? none = null, CancellationToken cancellationToken = default)
public async Task<TResult> MatchAsync<TResult>(Func<T, Task<TResult>> some, Func<TResult> none, CancellationToken cancellationToken = default)
public async ValueTask<TResult> MatchAsync<TResult>(Func<T, ValueTask<TResult>> some, Func<TResult> none, CancellationToken cancellationToken = default)
public async Task<TResult> MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>> some, Func<TResult> none, CancellationToken cancellationToken = default)
public async ValueTask<TResult> MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>> some, Func<TResult> none, CancellationToken cancellationToken = default)
public async Task<TResult> MatchAsync<TResult>(Func<T, TResult> some, Func<Task<TResult>> none, CancellationToken cancellationToken = default)
public async ValueTask<TResult> MatchAsync<TResult>(Func<T, TResult> some, Func<ValueTask<TResult>> none, CancellationToken cancellationToken = default)
public async Task<TResult> MatchAsync<TResult>(Func<T, TResult> some, Func<CancellationToken, Task<TResult>> none, CancellationToken cancellationToken = default)
public async ValueTask<TResult> MatchAsync<TResult>(Func<T, TResult> some, Func<CancellationToken, ValueTask<TResult>> none, CancellationToken cancellationToken = default)
public async Task<TResult> MatchAsync<TResult>(Func<T, Task<TResult>> some, Func<Task<TResult>> none, CancellationToken cancellationToken = default)
public async ValueTask<TResult> MatchAsync<TResult>(Func<T, ValueTask<TResult>> some, Func<ValueTask<TResult>> none, CancellationToken cancellationToken = default)
public async Task<TResult> MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>> some, Func<CancellationToken, Task<TResult>> none, CancellationToken cancellationToken = default)
public async ValueTask<TResult> MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>> some, Func<CancellationToken, ValueTask<TResult>> none, CancellationToken cancellationToken = default)
```

**Parameters**

| Parameter | Description |
| --- | --- |
| `some` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | The token to monitor for cancellation requests. |

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Returns**

- `Task` / `ValueTask` — A `Task` or `ValueTask` (matching the overload) that represents the asynchronous operation.
- `Task<TResult>` / `ValueTask<TResult>` — The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

Every overload that takes a `Task`-returning delegate has a twin that takes the equivalent `ValueTask`-returning delegate and returns `ValueTask` or `ValueTask<…>` instead of `Task` or `Task<…>`. See the overload resolution note under [Remarks](#remarks).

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

### SelectAsync Overloads

Asynchronously projects the underlying value into a new `Optional<TResult>` when present; otherwise returns `Optional<TResult>.None`. Overloads accept `Task`-returning or `ValueTask`-returning selectors, with and without a `CancellationToken` parameter.

| Overload | Returns | Delegates |
| --- | --- | --- |
| `SelectAsync<TResult>(Func<T, Task<TResult>>, CancellationToken)` | `Task<Optional<TResult>>` | `selector`: `Task`-returning |
| `SelectAsync<TResult>(Func<T, ValueTask<TResult>>, CancellationToken)` | `ValueTask<Optional<TResult>>` | `selector`: `ValueTask`-returning |
| `SelectAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, CancellationToken)` | `Task<Optional<TResult>>` | `selector`: `Task`-returning (cancellable) |
| `SelectAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, CancellationToken)` | `ValueTask<Optional<TResult>>` | `selector`: `ValueTask`-returning (cancellable) |

```csharp
public async Task<Optional<TResult>> SelectAsync<TResult>(Func<T, Task<TResult>> selector, CancellationToken cancellationToken = default) where TResult : notnull
public async ValueTask<Optional<TResult>> SelectAsync<TResult>(Func<T, ValueTask<TResult>> selector, CancellationToken cancellationToken = default) where TResult : notnull
public async Task<Optional<TResult>> SelectAsync<TResult>(Func<T, CancellationToken, Task<TResult>> selector, CancellationToken cancellationToken = default) where TResult : notnull
public async ValueTask<Optional<TResult>> SelectAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>> selector, CancellationToken cancellationToken = default) where TResult : notnull
```

**Parameters**

| Parameter | Description |
| --- | --- |
| `selector` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | The token to monitor for cancellation requests. |

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Returns**

- `Task<Optional<TResult>>` / `ValueTask<Optional<TResult>>` — A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

Every overload that takes a `Task`-returning delegate has a twin that takes the equivalent `ValueTask`-returning delegate and returns `ValueTask` or `ValueTask<…>` instead of `Task` or `Task<…>`. See the overload resolution note under [Remarks](#remarks).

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

### SelectManyAsync Overloads

Asynchronously projects the underlying value into a new `Optional<TResult>` using an optional-producing selector when present, flattening the outcome; otherwise returns `Optional<TResult>.None`. Overloads accept `Task`-returning or `ValueTask`-returning selectors, with and without a `CancellationToken` parameter.

| Overload | Returns | Delegates |
| --- | --- | --- |
| `SelectManyAsync<TResult>(Func<T, Task<Optional<TResult>>>, CancellationToken)` | `Task<Optional<TResult>>` | `selector`: `Task`-returning |
| `SelectManyAsync<TResult>(Func<T, ValueTask<Optional<TResult>>>, CancellationToken)` | `ValueTask<Optional<TResult>>` | `selector`: `ValueTask`-returning |
| `SelectManyAsync<TResult>(Func<T, CancellationToken, Task<Optional<TResult>>>, CancellationToken)` | `Task<Optional<TResult>>` | `selector`: `Task`-returning (cancellable) |
| `SelectManyAsync<TResult>(Func<T, CancellationToken, ValueTask<Optional<TResult>>>, CancellationToken)` | `ValueTask<Optional<TResult>>` | `selector`: `ValueTask`-returning (cancellable) |

```csharp
public async Task<Optional<TResult>> SelectManyAsync<TResult>(Func<T, Task<Optional<TResult>>> selector, CancellationToken cancellationToken = default) where TResult : notnull
public async ValueTask<Optional<TResult>> SelectManyAsync<TResult>(Func<T, ValueTask<Optional<TResult>>> selector, CancellationToken cancellationToken = default) where TResult : notnull
public async Task<Optional<TResult>> SelectManyAsync<TResult>(Func<T, CancellationToken, Task<Optional<TResult>>> selector, CancellationToken cancellationToken = default) where TResult : notnull
public async ValueTask<Optional<TResult>> SelectManyAsync<TResult>(Func<T, CancellationToken, ValueTask<Optional<TResult>>> selector, CancellationToken cancellationToken = default) where TResult : notnull
```

**Parameters**

| Parameter | Description |
| --- | --- |
| `selector` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | The token to monitor for cancellation requests. |

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Returns**

- `Task<Optional<TResult>>` / `ValueTask<Optional<TResult>>` — A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

Every overload that takes a `Task`-returning delegate has a twin that takes the equivalent `ValueTask`-returning delegate and returns `ValueTask` or `ValueTask<…>` instead of `Task` or `Task<…>`. See the overload resolution note under [Remarks](#remarks).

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

Returns the string representation of the current instance. For a [`Some<T>`](OnixLabs.Core.Some), returns the underlying value's `ToString()` (or `string.Empty` if that returns `null`); for a [`None<T>`](OnixLabs.Core.None), returns `"None"`.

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

## See Also

- [Some&lt;T&gt;](OnixLabs.Core.Some)
- [None&lt;T&gt;](OnixLabs.Core.None)
- [OptionalEqualityComparer&lt;T&gt;](OnixLabs.Core.OptionalEqualityComparer)
- [OptionalExtensions](OnixLabs.Core.OptionalExtensions)
- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.Result](OnixLabs.Core.Result)
- [Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
