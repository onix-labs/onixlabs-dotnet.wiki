# Failure&lt;T&gt; Class

Represents a failed generic result that carries the underlying exception.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Result<T>`](OnixLabs.Core.Result-T) → `Failure<T>` |

## Definition

```csharp
public sealed class Failure<T> : Result<T>
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of the value that would have been carried had the operation succeeded. |

`Failure<T>` has no public constructor. Obtain an instance via [`Result<T>.Failure(Exception)`](OnixLabs.Core.Result-T#failureexception) or the implicit conversion from `Exception` to `Result<T>`.

## Remarks

`Failure<T>` is the failure rail of the railway-oriented `Result<T>` pattern. It is one of exactly two sealed derivations of the closed base class [`Result<T>`](OnixLabs.Core.Result-T) (the other being [`Success<T>`](OnixLabs.Core.Success-T)), so a C# 15 `switch` over `Success<T>` and `Failure<T>` is exhaustive without a discard arm.

Key behaviours:

- **Construction.** The constructor is `internal`; instances can only be created by `Result<T>.Failure(Exception exception)` or the implicit conversion `Exception → Result<T>`.
- **Exception access.** The [`Exception`](#exception) property exposes the captured exception directly. For safe, fluent access use base-class accessors such as [`GetExceptionOrDefault()`](OnixLabs.Core.Result-T#getexceptionordefault) and [`GetExceptionOrThrow()`](OnixLabs.Core.Result-T#getexceptionorthrow).
- **Re-typing.** [`ToTypedResult<TResult>()`](#totypedresulttresult) re-wraps the same exception in a `Failure<TResult>`, and [`ToUntypedResult()`](#tountypedresult) converts it to the non-generic [`Failure`](OnixLabs.Core.Failure). Both are useful when propagating failures across type boundaries inside combinators.
- **Short-circuit.** Every combinator on [`Result<T>`](OnixLabs.Core.Result-T) (`Select`, `SelectMany`, `Match`, and their async variants) short-circuits immediately when the instance is a `Failure<T>`, passing the original failure through without re-evaluating any delegate.
- **Disposal.** `Dispose()` and `DisposeAsync()` are no-ops for a `Failure<T>`; there is no value to dispose.
- **Equality.** Two `Failure<T>` instances are equal when their `Exception` references are equal (reference equality via `object.Equals`). A `Failure<T>` is never equal to a [`Success<T>`](OnixLabs.Core.Success-T).
- **ToString.** Returns `Exception.Message`.
- **Rethrow.** Call [`Throw()`](OnixLabs.Core.Result-T#throw) or [`GetValueOrThrow()`](OnixLabs.Core.Result-T#getvalueorthrow) to leave the railway and rethrow the captured exception with its original stack trace preserved via `ExceptionDispatchInfo`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Exception`](#exception) | `Exception` | Gets the underlying exception representing the failed result. |

### Exception

```csharp
public Exception Exception { get; }
```

Gets the underlying exception representing the failed result. Set once at construction and never `null`.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToTypedResult<TResult>()`](#totypedresulttresult) | `Failure<TResult>` | Re-types this failure to carry the same exception under a different result type. |
| [`ToUntypedResult()`](#tountypedresult) | [`Failure`](OnixLabs.Core.Failure) | Converts this failure to a non-generic [`Failure`](OnixLabs.Core.Failure) carrying the same exception. |

### ToTypedResult&lt;TResult&gt;()

```csharp
public Failure<TResult> ToTypedResult<TResult>()
```

Obtains a new `Failure<TResult>` containing the current [`Exception`](#exception), re-typing a failure from one value type to another without wrapping or re-throwing.

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the new `Failure<TResult>`. |

**Returns** — A new `Failure<TResult>` carrying [`Exception`](#exception).

### ToUntypedResult()

```csharp
public Failure ToUntypedResult()
```

Obtains a new non-generic [`Failure`](OnixLabs.Core.Failure) containing the current [`Exception`](#exception).

**Returns** — A new [`Failure`](OnixLabs.Core.Failure) carrying [`Exception`](#exception).

## Inherited Members

`Failure<T>` inherits all public members of [`Result<T>`](OnixLabs.Core.Result-T), including:

- Static factories: [`Of`](OnixLabs.Core.Result-T#offunct), [`OfAsync`](OnixLabs.Core.Result-T#ofasyncfunctaskt-cancellationtoken), [`Success`](OnixLabs.Core.Result-T#successt), [`Failure`](OnixLabs.Core.Result-T#failureexception)
- Properties: [`IsSuccess`](OnixLabs.Core.Result-T#issuccess) (always `false`), [`IsFailure`](OnixLabs.Core.Result-T#isfailure) (always `true`)
- Exception accessors: [`GetExceptionOrDefault()`](OnixLabs.Core.Result-T#getexceptionordefault), [`GetExceptionOrNone()`](OnixLabs.Core.Result-T#getexceptionornone), [`GetExceptionOrThrow()`](OnixLabs.Core.Result-T#getexceptionorthrow)
- Value accessors: [`GetValueOrDefault()`](OnixLabs.Core.Result-T#getvalueordefault) (returns `default`), [`GetValueOrThrow()`](OnixLabs.Core.Result-T#getvalueorthrow) (rethrows)
- Combinators: [`Match`](OnixLabs.Core.Result-T#matchactiont-actionexception), [`MatchAsync`](OnixLabs.Core.Result-T#matchasync-overloads), [`Select`](OnixLabs.Core.Result-T#selectactiont), [`SelectAsync`](OnixLabs.Core.Result-T#selectasync-overloads), [`SelectMany`](OnixLabs.Core.Result-T#selectmanyfunct-result), [`SelectManyAsync`](OnixLabs.Core.Result-T#selectmanyasync-overloads)
- Operators: `==`, `!=`, `implicit T → Result<T>`, `implicit Exception → Result<T>`, `explicit Result<T> → T`
- `Dispose()`, `DisposeAsync()`, `Throw()`, `Equals()`, `GetHashCode()`, `ToString()`

## Examples

### Creating and using a failed result

```csharp
using OnixLabs.Core;

// Via static factory
Result<int> a = Result<int>.Failure(new InvalidOperationException("oops"));

// Via implicit conversion from Exception
Exception ex = new FormatException("bad input");
Result<int> b = ex;

// Inspect the failure
if (b is Failure<int> f)
    Console.WriteLine(f.Exception.Message); // "bad input"

// Combinators short-circuit on failure
Result<string> c = b.Select(v => v.ToString()); // still a Failure<string>
```

### Re-typing a failure across type boundaries

```csharp
// Inside a combinator that needs to propagate a failure as a different type:
Failure<Order> orderFailure = someFailure.ToTypedResult<Order>();

// Or discard the type parameter altogether:
Failure untypedFailure = someFailure.ToUntypedResult();
```

### Rethrowing the captured exception

```csharp
Result<int> result = Result<int>.Of(() => int.Parse("abc"));

// Option 1 — leave the railway explicitly
result.Throw();

// Option 2 — extract the value (throws on failure)
int value = result.GetValueOrThrow();

// Option 3 — explicit cast (equivalent to GetValueOrThrow)
int value2 = (int)result;
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [Success&lt;T&gt;](OnixLabs.Core.Success-T)
- [ResultEqualityComparer&lt;T&gt;](OnixLabs.Core.ResultEqualityComparer)
- [Result](OnixLabs.Core.Result)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
