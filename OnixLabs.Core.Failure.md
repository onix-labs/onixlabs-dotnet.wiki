# Failure Class

Represents a failed, non-generic result that carries the underlying exception.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Result`](OnixLabs.Core.Result) → `Failure` |
| **Implements** | `IValueEquatable<Result>` |

## Definition

```csharp
public sealed class Failure : Result
```

`Failure` has no public constructor; obtain an instance via [`Result.Failure(Exception)`](OnixLabs.Core.Result#failureexception) or the implicit conversion from `Exception`.

`Failure` is one of exactly two sealed derivations of [`Result`](OnixLabs.Core.Result). The other is [`Success`](OnixLabs.Core.Success). Because [`Result`](OnixLabs.Core.Result) is a `closed` class, a C# 15 `switch` over `Success` and `Failure` is exhaustive without a discard arm.

## Remarks

`Failure` represents the outcome of an operation that threw an exception. Rather than propagating the exception up the call stack, [`Result.Of`](OnixLabs.Core.Result#ofaction) and [`Result.OfAsync`](OnixLabs.Core.Result#ofasyncfunctask-cancellationtoken) catch it and wrap it in a `Failure`, making the error an explicit, inspectable value.

Key behaviours:

- **Short-circuiting.** Once a `Result` is a `Failure`, every combinator — [`Select`](OnixLabs.Core.Result#selectaction), [`SelectMany`](OnixLabs.Core.Result#selectmanyfuncresult), and their async variants — passes the `Failure` through without executing its delegate. The captured exception is never lost or re-evaluated.
- **Equality.** Two `Failure` instances are equal when their [`Exception`](#exception) references are the same object. [`Result.GetHashCode`](OnixLabs.Core.Result#gethashcode) returns `Exception.GetHashCode()`.
- **`ToString`.** [`Result.ToString`](OnixLabs.Core.Result#tostring) returns `Exception.Message` for a `Failure`.
- **Implicit conversion from `Exception`.** Any `Exception` is implicitly convertible to a `Failure` via [`implicit operator Result(Exception)`](OnixLabs.Core.Result#implicit-operator-resultexception), which is why combinator `catch` blocks can write `return exception;`.
- **Re-throwing.** [`Result.Throw`](OnixLabs.Core.Result#throw) rethrows the captured exception with its original stack trace preserved via `ExceptionDispatchInfo`.

`Failure` inherits the full combinator and exception-accessor API from [`Result`](OnixLabs.Core.Result). See the [`Result`](OnixLabs.Core.Result) page for the complete inherited member list.

To promote an untyped `Failure` to a typed `Failure<TResult>`, use [`ToTypedResult<TResult>()`](#totypedresulttresult).

## Examples

### Obtaining a Failure

```csharp
using OnixLabs.Core;

// Via the factory method.
Failure failure = Result.Failure(new InvalidOperationException("Something went wrong."));

// Via Result.Of — returns Failure when the action throws.
Result result = Result.Of(() => throw new IOException("Disk full."));
Console.WriteLine(result.IsFailure); // True

// Via implicit conversion from Exception.
Result implicit = new ArgumentNullException(nameof(implicit));
Console.WriteLine(implicit.IsFailure); // True
```

### Inspecting the captured exception

```csharp
using OnixLabs.Core;

Result result = Result.Of(() => throw new TimeoutException("Timed out."));

if (result is Failure f)
    Console.WriteLine(f.Exception.Message); // Timed out.

// Or via the base-class accessor:
Exception? ex = result.GetExceptionOrDefault();
Console.WriteLine(ex?.Message); // Timed out.
```

### Promoting to a typed Failure

```csharp
using OnixLabs.Core;

Failure untyped = Result.Failure(new Exception("Oops."));
Failure<int> typed = untyped.ToTypedResult<int>();
Console.WriteLine(typed.IsFailure); // True
Console.WriteLine(typed.Exception.Message); // Oops.
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Exception`](#exception) | `Exception` | Gets the underlying exception representing the failed result. |

### Exception

```csharp
public Exception Exception { get; }
```

Gets the underlying exception that was captured when this `Failure` was created. This is the same `Exception` reference that [`Result.GetExceptionOrDefault()`](OnixLabs.Core.Result#getexceptionordefault), [`Result.GetExceptionOrThrow()`](OnixLabs.Core.Result#getexceptionorthrow), and [`Result.Throw()`](OnixLabs.Core.Result#throw) operate on.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToTypedResult<TResult>()`](#totypedresulttresult) | `Failure<TResult>` | Promotes this failure to a typed failure carrying the same exception. |

### ToTypedResult&lt;TResult&gt;()

```csharp
public Failure<TResult> ToTypedResult<TResult>()
```

Obtains a new `Failure<TResult>` containing the current [`Exception`](#exception), promoting an untyped failure to a typed one. This is the bridge from the non-generic result model to the generic [Result&lt;T&gt;](OnixLabs.Core.Result-T) model.

**Returns** — A new `Failure<TResult>` carrying [`Exception`](#exception).

## See Also

- [Result](OnixLabs.Core.Result)
- [Success](OnixLabs.Core.Success)
- [Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [ResultExtensions](OnixLabs.Core.ResultExtensions)
- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
