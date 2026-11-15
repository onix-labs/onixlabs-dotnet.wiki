# Success&lt;T&gt; Class

Represents a successful generic result that carries the underlying value of type `T`.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Result<T>`](OnixLabs.Core.Result-T) → `Success<T>` |

## Definition

```csharp
public sealed class Success<T> : Result<T>
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of the underlying value carried by this successful result. |

`Success<T>` has no public constructor. Obtain an instance via [`Result<T>.Success(T)`](OnixLabs.Core.Result-T#successt) or the implicit conversion from `T` to `Result<T>`.

## Remarks

`Success<T>` is the success rail of the railway-oriented `Result<T>` pattern. It is one of exactly two sealed derivations of the closed base class [`Result<T>`](OnixLabs.Core.Result-T) (the other being [`Failure<T>`](OnixLabs.Core.Failure-T)), so a C# 15 `switch` over `Success<T>` and `Failure<T>` is exhaustive without a discard arm.

Key behaviours:

- **Construction.** The constructor is `internal`; instances can only be created by `Result<T>.Success(T value)` or the implicit conversion `T → Result<T>`.
- **Value access.** The [`Value`](#value) property exposes the carried value directly. For safe, fluent access use the base-class accessors such as [`GetValueOrDefault()`](OnixLabs.Core.Result-T#getvalueordefault) and [`GetValueOrThrow()`](OnixLabs.Core.Result-T#getvalueorthrow).
- **Disposal.** When [`Result<T>.Dispose()`](OnixLabs.Core.Result-T#dispose) or [`Result<T>.DisposeAsync()`](OnixLabs.Core.Result-T#disposeasync) is called on a `Success<T>`, disposal is forwarded to `Value` if it implements `IDisposable` or `IAsyncDisposable` respectively.
- **Equality.** Two `Success<T>` instances are equal when their `Value`s are equal under [`ResultEqualityComparer<T>`](OnixLabs.Core.ResultEqualityComparer). A `Success<T>` is never equal to a [`Failure<T>`](OnixLabs.Core.Failure-T).
- **ToString.** Returns `Value.ToString()`, or `string.Empty` when `Value` is `null`.
- **Pattern matching.** Use `if (result is Success<T> s)` or `result.Match(...)` to branch on success.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Value`](#value) | `T` | Gets the underlying value representing the successful result. |

### Value

```csharp
public T Value { get; }
```

Gets the underlying value representing the successful result. Set once at construction; always non-null when `T` is a non-nullable type.

## Inherited Members

`Success<T>` inherits all public members of [`Result<T>`](OnixLabs.Core.Result-T), including:

- Static factories: [`Of`](OnixLabs.Core.Result-T#offunct), [`OfAsync`](OnixLabs.Core.Result-T#ofasyncfunctaskt-cancellationtoken), [`Success`](OnixLabs.Core.Result-T#successt), [`Failure`](OnixLabs.Core.Result-T#failureexception)
- Properties: [`IsSuccess`](OnixLabs.Core.Result-T#issuccess) (always `true`), [`IsFailure`](OnixLabs.Core.Result-T#isfailure) (always `false`)
- Accessors: [`GetValueOrDefault()`](OnixLabs.Core.Result-T#getvalueordefault), [`GetValueOrThrow()`](OnixLabs.Core.Result-T#getvalueorthrow), [`GetValue(out T)`](OnixLabs.Core.Result-T#getvalueout-t)
- Exception accessors: [`GetExceptionOrDefault()`](OnixLabs.Core.Result-T#getexceptionordefault) (returns `null`), [`GetExceptionOrThrow()`](OnixLabs.Core.Result-T#getexceptionorthrow) (throws)
- Combinators: [`Match`](OnixLabs.Core.Result-T#matchactiont-actionexception), [`MatchAsync`](OnixLabs.Core.Result-T#matchasync-overloads), [`Select`](OnixLabs.Core.Result-T#selectactiont), [`SelectAsync`](OnixLabs.Core.Result-T#selectasync-overloads), [`SelectMany`](OnixLabs.Core.Result-T#selectmanyfunct-result), [`SelectManyAsync`](OnixLabs.Core.Result-T#selectmanyasync-overloads)
- Operators: `==`, `!=`, `implicit T → Result<T>`, `implicit Exception → Result<T>`, `explicit Result<T> → T`
- `Dispose()`, `DisposeAsync()`, `Throw()`, `Equals()`, `GetHashCode()`, `ToString()`

## Examples

### Creating and using a successful result

```csharp
using OnixLabs.Core;

// Via static factory
Result<int> a = Result<int>.Success(42);

// Via implicit conversion from T
Result<int> b = 42;

// Inspect the value
if (b is Success<int> s)
    Console.WriteLine(s.Value); // 42

// Use the combinator API
string text = b.Match(
    success: v => $"Got {v}",
    failure: _ => "failed");
// text = "Got 42"
```

### Disposal of a disposable value

```csharp
using (Result<FileStream> result = Result<FileStream>.Of(() => File.OpenRead(path)))
{
    // result is Success<FileStream> if the file opened successfully
    result.Match(
        success: stream => Process(stream),
        failure: ex => Log(ex));
} // FileStream is disposed here if result is Success<FileStream>
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [Failure&lt;T&gt;](OnixLabs.Core.Failure-T)
- [ResultEqualityComparer&lt;T&gt;](OnixLabs.Core.ResultEqualityComparer)
- [Result](OnixLabs.Core.Result)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
