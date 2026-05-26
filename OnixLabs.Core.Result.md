# Result Class

Represents a non-generic result value that signifies either the successful completion of an operation or the exception thrown by a failed operation — the foundation of railway-oriented, exception-free error handling.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Result` |
| **Derived** | [`Success`](#success-class), [`Failure`](#failure-class) |
| **Implements** | `IValueEquatable<Result>` |

## Definition

```csharp
public abstract class Result : IValueEquatable<Result>
```

`Result` is an abstract base class with exactly two sealed derivations, [`Success`](#success-class) and [`Failure`](#failure-class). Its constructor is `internal`, so the only way to obtain a `Result` is through the static factory members described below or the implicit conversion from `Exception`.

For results that carry a value on success, see [Result&lt;T&gt;](OnixLabs.Core.Result-T).

## Remarks

`Result` models the outcome of an operation that either *succeeds* (carrying no value) or *fails* (carrying an `Exception`). It is the void-returning counterpart of [Result&lt;T&gt;](OnixLabs.Core.Result-T) and is intended to replace the `try`/`catch`/`throw` control-flow pattern with explicit, composable values.

This is the **railway-oriented programming** pattern. An operation is modelled as a track with two rails: a *success* rail and a *failure* rail. Combinators such as [`Select`](#selectaction) and [`SelectMany`](#selectmanyfuncresult) only execute their delegate when the current `Result` is on the success rail; once a `Result` becomes a [`Failure`](#failure-class), it short-circuits — every subsequent combinator passes the original failure through untouched, so the captured exception is never lost and never re-evaluated.

Key behaviours and gotchas:

- **Capture, don't throw.** The factory methods [`Of`](#ofaction) and [`OfAsync`](#ofasyncfunctask-cancellationtoken) invoke a delegate, returning [`Success`](#success-class) if it completes or wrapping any thrown `Exception` in a [`Failure`](#failure-class). The exception is captured as data rather than propagated.
- **Implicit conversion from `Exception`.** Any `Exception` converts implicitly to a `Failure`, which is why combinator `catch` blocks can simply `return exception;`.
- **Deferred re-throw.** [`Throw`](#throw) and [`GetExceptionOrThrow`](#getexceptionorthrow) let you leave the rails. [`Throw`](#throw) rethrows the captured exception while preserving its original stack trace via `ExceptionDispatchInfo`.
- **Value equality.** Two `Success` instances are always equal; two `Failure` instances are equal when their `Exception` references are equal. `Equals`, `GetHashCode`, and `ToString` are sealed.
- **`ToString` returns the failure message.** For a `Success` it returns `string.Empty`; for a `Failure` it returns `Exception.Message`.

Asynchronous, `Task`-aware overloads of the instance methods are provided as extension methods; see [Extension Methods (ResultExtensions)](#extension-methods-resultextensions).

## Examples

### Capturing an operation as a Result

```csharp
using OnixLabs.Core;

Result result = Result.Of(() => File.Delete("/tmp/scratch.txt"));

result.Match(
    success: () => Console.WriteLine("Deleted."),
    failure: exception => Console.WriteLine($"Failed: {exception.Message}"));
```

### Composing operations on the success rail

```csharp
Result pipeline = Result
    .Of(() => ValidateRequest(request))
    .SelectMany(() => Result.Of(() => PersistRequest(request)))
    .Select(() => Audit(request));

// If ValidateRequest throws, PersistRequest and Audit never run;
// the original exception flows straight through to the end.
if (pipeline.IsFailure)
    logger.LogError(pipeline.GetExceptionOrThrow(), "Pipeline failed.");
```

### Leaving the rails

```csharp
Result result = Result.Of(DoWork);
result.Throw(); // Rethrows the captured exception (with original stack trace) if failed; no-op if successful.
```

## Static Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Of(Action)`](#ofaction) | `Result` | Invokes an action, returning `Success` or a `Failure` wrapping any thrown exception. |
| [`OfAsync(Func<Task>, CancellationToken)`](#ofasyncfunctask-cancellationtoken) | `Task<Result>` | Asynchronously invokes a function, returning `Success` or a `Failure` wrapping any thrown exception. |
| [`OfAsync(Func<CancellationToken, Task>, CancellationToken)`](#ofasyncfunccancellationtoken-task-cancellationtoken) | `Task<Result>` | Asynchronously invokes a cancellable function, returning `Success` or a `Failure` wrapping any thrown exception. |
| [`Success()`](#success) | [`Success`](#success-class) | Creates a successful result. |
| [`Failure(Exception)`](#failureexception) | [`Failure`](#failure-class) | Creates a failed result wrapping the specified exception. |

### Of(Action)

```csharp
public static Result Of(Action action)
```

Invokes the specified action. If the action completes without throwing, a [`Success`](#success-class) is returned; otherwise the thrown `Exception` is captured and returned as a [`Failure`](#failure-class).

| Parameter | Type | Description |
| --- | --- | --- |
| `action` | `Action` | The action to invoke to obtain a successful or failed result. |

**Returns** — A [`Success`](#success-class) if `action` completes; otherwise a [`Failure`](#failure-class) wrapping the thrown exception.

### OfAsync(Func&lt;Task&gt;, CancellationToken)

```csharp
public static async Task<Result> OfAsync(Func<Task> func, CancellationToken token = default)
```

Asynchronously invokes the specified function. If it completes without throwing, a [`Success`](#success-class) is returned; otherwise the thrown `Exception` is captured and returned as a [`Failure`](#failure-class).

| Parameter | Type | Description |
| --- | --- | --- |
| `func` | `Func<Task>` | The function to invoke to obtain a successful or failed result. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A `Task<Result>` yielding a [`Success`](#success-class) if `func` completes; otherwise a [`Failure`](#failure-class) wrapping the thrown exception.

### OfAsync(Func&lt;CancellationToken, Task&gt;, CancellationToken)

```csharp
public static async Task<Result> OfAsync(Func<CancellationToken, Task> func, CancellationToken token = default)
```

Asynchronously invokes the specified cancellable function, passing `token` to it. If it completes without throwing, a [`Success`](#success-class) is returned; otherwise the thrown `Exception` is captured and returned as a [`Failure`](#failure-class).

| Parameter | Type | Description |
| --- | --- | --- |
| `func` | `Func<CancellationToken, Task>` | The function to invoke to obtain a successful or failed result. |
| `token` | `CancellationToken` | The cancellation token to pass to the invoked function. |

**Returns** — A `Task<Result>` yielding a [`Success`](#success-class) if `func` completes; otherwise a [`Failure`](#failure-class) wrapping the thrown exception.

### Success()

```csharp
public static Success Success()
```

Creates a result representing a successful outcome.

**Returns** — The singleton [`Success`](#success-class) instance.

### Failure(Exception)

```csharp
public static Failure Failure(Exception exception)
```

Creates a result representing a failed outcome wrapping the specified exception.

| Parameter | Type | Description |
| --- | --- | --- |
| `exception` | `Exception` | The underlying failed exception value. |

**Returns** — A new [`Failure`](#failure-class) wrapping `exception`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`IsSuccess`](#issuccess) | `bool` | Gets a value indicating whether the result is in a successful state. |
| [`IsFailure`](#isfailure) | `bool` | Gets a value indicating whether the result is in a failed state. |

### IsSuccess

```csharp
public bool IsSuccess { get; }
```

Gets a value indicating whether the current `Result` is in a successful state (that is, whether it is a [`Success`](#success-class)).

### IsFailure

```csharp
public bool IsFailure { get; }
```

Gets a value indicating whether the current `Result` is in a failed state (that is, whether it is a [`Failure`](#failure-class)).

## Instance Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`GetExceptionOrDefault()`](#getexceptionordefault) | `Exception?` | Gets the underlying exception, or `null` if successful. |
| [`GetExceptionOrDefault(Exception)`](#getexceptionordefaultexception) | `Exception` | Gets the underlying exception, or a specified default if successful. |
| [`GetExceptionOrNone()`](#getexceptionornone) | `Optional<Exception>` | Gets the underlying exception as an [`Optional<Exception>`](OnixLabs.Core.Optional). |
| [`GetExceptionOrThrow()`](#getexceptionorthrow) | `Exception` | Gets the underlying exception, or throws if successful. |
| [`Match(Action, Action<Exception>)`](#matchaction-actionexception) | `void` | Executes the action that matches the current state. |
| [`Match<TResult>(Func<TResult>, Func<Exception, TResult>)`](#matchtresultfunctresult-funcexception-tresult) | `TResult` | Executes the matching delegate and returns its result. |
| [`Select(Action)`](#selectaction) | `Result` | Applies a selector if successful, returning a `Result`. |
| [`Select<TResult>(Func<TResult>)`](#selecttresultfunctresult) | `Result<TResult>` | Applies a value-producing selector if successful, returning a `Result<TResult>`. |
| [`SelectMany(Func<Result>)`](#selectmanyfuncresult) | `Result` | Applies a `Result`-producing selector if successful. |
| [`SelectMany<TResult>(Func<Result<TResult>>)`](#selectmanytresultfuncresulttresult) | `Result<TResult>` | Applies a `Result<TResult>`-producing selector if successful. |
| [`Throw()`](#throw) | `void` | Rethrows the captured exception if failed; otherwise a no-op. |
| [`Equals(Result?)`](#equalsresult) | `bool` | Determines whether this result equals another. |
| [`Equals(object?)`](#equalsobject) | `bool` | Determines whether this result equals another object. |
| [`GetHashCode()`](#gethashcode) | `int` | Returns a hash code for this result. |
| [`ToString()`](#tostring) | `string` | Returns the failure message, or an empty string if successful. |

> **Note**
> `Match`, `Select`, `SelectMany` and `Throw` each have asynchronous overloads (`MatchAsync`, `SelectAsync`, `SelectManyAsync`) declared directly on the `Result` class, and further `Task<Result>`-receiver overloads supplied by [ResultExtensions](#extension-methods-resultextensions). They follow the same semantics as their synchronous siblings, with an additional `CancellationToken token = default` parameter.

---

### GetExceptionOrDefault()

```csharp
public Exception? GetExceptionOrDefault()
```

Gets the underlying exception if the current `Result` is a [`Failure`](#failure-class); otherwise `null`.

**Returns** — The captured `Exception`, or `null` when successful.

### GetExceptionOrDefault(Exception)

```csharp
public Exception GetExceptionOrDefault(Exception defaultException)
```

Gets the underlying exception if the current `Result` is a [`Failure`](#failure-class); otherwise returns `defaultException`.

| Parameter | Type | Description |
| --- | --- | --- |
| `defaultException` | `Exception` | The default exception to return when the result is successful. |

**Returns** — The captured `Exception`, or `defaultException` when successful.

### GetExceptionOrNone()

```csharp
public Optional<Exception> GetExceptionOrNone()
```

Gets the underlying exception as an [`Optional<Exception>`](OnixLabs.Core.Optional). Returns a `Some` wrapping the captured exception when failed, or `None` when successful.

**Returns** — An [`Optional<Exception>`](OnixLabs.Core.Optional) containing the captured exception, or `None`.

### GetExceptionOrThrow()

```csharp
public Exception GetExceptionOrThrow()
```

Gets the underlying exception if the current `Result` is a [`Failure`](#failure-class); otherwise throws.

**Returns** — The captured `Exception`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `InvalidOperationException` | The current result is in a success state, so there is no exception to retrieve. |

### Match(Action, Action&lt;Exception&gt;)

```csharp
public void Match(Action? success = null, Action<Exception>? failure = null)
```

Executes the delegate that matches the current state. If the result is a [`Failure`](#failure-class), `failure` is invoked with the captured exception; otherwise `success` is invoked. Both delegates are optional; a `null` delegate for the matching branch is simply not invoked.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Action?` | The delegate to execute when the result is successful. |
| `failure` | `Action<Exception>?` | The delegate to execute when the result is failed. |

### Match&lt;TResult&gt;(Func&lt;TResult&gt;, Func&lt;Exception, TResult&gt;)

```csharp
public TResult Match<TResult>(Func<TResult> success, Func<Exception, TResult> failure)
```

Executes the delegate that matches the current state and returns its result.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<TResult>` | The delegate to execute when the result is successful. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the result is failed. |

**Returns** — The result of `success` when successful; otherwise the result of `failure`.

### Select(Action)

```csharp
public Result Select(Action selector)
```

If the current `Result` is a [`Failure`](#failure-class), it is returned unchanged. Otherwise `selector` is invoked: a [`Success`](#success-class) is returned if it completes, or a [`Failure`](#failure-class) wrapping any thrown exception.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Action` | The delegate to apply to the current `Result`. |

**Returns** — A [`Success`](#success-class) if currently successful and `selector` completes; otherwise a [`Failure`](#failure-class).

### Select&lt;TResult&gt;(Func&lt;TResult&gt;)

```csharp
public Result<TResult> Select<TResult>(Func<TResult> selector)
```

If the current `Result` is a [`Failure`](#failure-class), a [`Failure<TResult>`](OnixLabs.Core.Result-T#failuret-class) carrying the same exception is returned. Otherwise `selector` is invoked: its value becomes a [`Success<TResult>`](OnixLabs.Core.Result-T#successt-class), or any thrown exception becomes a [`Failure<TResult>`](OnixLabs.Core.Result-T#failuret-class).

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<TResult>` | The value-producing delegate to apply to the current `Result`. |

**Returns** — A [Result&lt;TResult&gt;](OnixLabs.Core.Result-T) representing the outcome.

### SelectMany(Func&lt;Result&gt;)

```csharp
public Result SelectMany(Func<Result> selector)
```

If the current `Result` is a [`Failure`](#failure-class), it is returned unchanged. Otherwise `selector` is invoked and its `Result` is returned; any thrown exception is captured as a [`Failure`](#failure-class). Use this to chain operations that themselves return a `Result`, flattening the outcome rather than nesting it.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<Result>` | The `Result`-producing delegate to apply to the current `Result`. |

**Returns** — The `Result` produced by `selector`, the original failure, or a [`Failure`](#failure-class) wrapping a thrown exception.

### SelectMany&lt;TResult&gt;(Func&lt;Result&lt;TResult&gt;&gt;)

```csharp
public Result<TResult> SelectMany<TResult>(Func<Result<TResult>> selector)
```

If the current `Result` is a [`Failure`](#failure-class), a [`Failure<TResult>`](OnixLabs.Core.Result-T#failuret-class) carrying the same exception is returned. Otherwise `selector` is invoked and its [Result&lt;TResult&gt;](OnixLabs.Core.Result-T) is returned; any thrown exception is captured as a [`Failure<TResult>`](OnixLabs.Core.Result-T#failuret-class).

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<Result<TResult>>` | The `Result<TResult>`-producing delegate to apply to the current `Result`. |

**Returns** — A [Result&lt;TResult&gt;](OnixLabs.Core.Result-T) representing the outcome.

### Throw()

```csharp
public void Throw()
```

If the current `Result` is a [`Failure`](#failure-class), rethrows the captured exception; otherwise does nothing. The original stack trace is preserved via `ExceptionDispatchInfo`, and the rethrow point is recorded as a continuation.

**Exceptions**

| Exception | Condition |
| --- | --- |
| The captured `Exception` | The current result is in a failed state. |

### Equals(Result?)

```csharp
public bool Equals(Result? other)
```

Determines whether the current result equals another. Two [`Success`](#success-class) instances are always equal; two [`Failure`](#failure-class) instances are equal when their `Exception` references are equal.

**Returns** — `true` if the results are equal; otherwise, `false`.

### Equals(object?)

```csharp
public sealed override bool Equals(object? obj)
```

Determines whether the current result equals another object. Behaves as [`Equals(Result?)`](#equalsresult) when `obj` is a `Result`.

**Returns** — `true` if `obj` is an equal `Result`; otherwise, `false`.

### GetHashCode()

```csharp
public sealed override int GetHashCode()
```

Returns a hash code for the current result. A [`Failure`](#failure-class) returns the hash code of its `Exception`; a [`Success`](#success-class) returns `0`.

**Returns** — A 32-bit signed integer hash code.

### ToString()

```csharp
public sealed override string ToString()
```

Returns the message of the captured exception when failed, or `string.Empty` when successful.

**Returns** — `Exception.Message` for a [`Failure`](#failure-class); otherwise an empty string.

## Operators

| Operator | Description |
| --- | --- |
| [`implicit operator Result(Exception)`](#implicit-operator-resultexception) | Converts an exception to a failed result. |
| [`operator ==`](#operator-) | Determines whether two results are equal. |
| [`operator !=`](#operator--1) | Determines whether two results are not equal. |

### implicit operator Result(Exception)

```csharp
public static implicit operator Result(Exception exception)
```

Implicitly converts an `Exception` to a [`Failure`](#failure-class). This is what allows combinator `catch` blocks to `return exception;` directly.

### operator ==

```csharp
public static bool operator ==(Result? left, Result? right)
```

Determines whether two results are equal. Returns `true` if `left` equals `right`; two `null` references are considered equal.

### operator !=

```csharp
public static bool operator !=(Result? left, Result? right)
```

Determines whether two results are not equal. Returns `true` if `left` does not equal `right`.

---

# Success Class

Represents a successful, non-generic result.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Result`](#result-class) → `Success` |

## Definition

```csharp
public sealed class Success : Result
```

`Success` has no public constructor; obtain the shared instance via [`Result.Success()`](#success). All successful non-generic results share a single singleton instance.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToTypedResult<TResult>(TResult)`](#totypedresulttresulttresult) | [`Success<TResult>`](OnixLabs.Core.Result-T#successt-class) | Promotes this success to a typed success carrying the specified value. |

### ToTypedResult&lt;TResult&gt;(TResult)

```csharp
public Success<TResult> ToTypedResult<TResult>(TResult value)
```

Obtains a new [`Success<TResult>`](OnixLabs.Core.Result-T#successt-class) containing the specified value, promoting an untyped success to a typed one.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `TResult` | The underlying successful result value. |

**Returns** — A new [`Success<TResult>`](OnixLabs.Core.Result-T#successt-class) containing `value`.

---

# Failure Class

Represents a failed, non-generic result that carries the underlying exception.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Result`](#result-class) → `Failure` |

## Definition

```csharp
public sealed class Failure : Result
```

`Failure` has no public constructor; obtain an instance via [`Result.Failure(Exception)`](#failureexception) or the implicit conversion from `Exception`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Exception`](#exception) | `Exception` | Gets the underlying exception representing the failed result. |

### Exception

```csharp
public Exception Exception { get; }
```

Gets the underlying exception representing the failed result.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToTypedResult<TResult>()`](#totypedresulttresult) | [`Failure<TResult>`](OnixLabs.Core.Result-T#failuret-class) | Promotes this failure to a typed failure carrying the same exception. |

### ToTypedResult&lt;TResult&gt;()

```csharp
public Failure<TResult> ToTypedResult<TResult>()
```

Obtains a new [`Failure<TResult>`](OnixLabs.Core.Result-T#failuret-class) containing the current exception, promoting an untyped failure to a typed one.

**Returns** — A new [`Failure<TResult>`](OnixLabs.Core.Result-T#failuret-class) carrying [`Exception`](#exception).

---

## Extension Methods (ResultExtensions)

The static class `ResultExtensions` provides asynchronous, `Task`-aware extension methods over `Task<Result>` (and over `Task<Result<T>>`, documented on the [Result&lt;T&gt;](OnixLabs.Core.Result-T#extension-methods-resultextensions) page). They let you await a `Task<Result>` and apply a combinator in a single call, mirroring the instance API.

> **Note**
> `ResultExtensions` is decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, so its members are hidden from IntelliSense by default; they remain fully callable.

The following extensions apply to a `Task<Result>` receiver. Each accepts a trailing `CancellationToken token = default`.

| Method | Returns | Description |
| --- | --- | --- |
| `GetExceptionOrDefaultAsync(CancellationToken)` | `ValueTask<Exception?>` | Awaits the result and gets the underlying exception, or `null` if successful. |
| `GetExceptionOrDefaultAsync(Exception, CancellationToken)` | `ValueTask<Exception>` | Awaits the result and gets the underlying exception, or the specified default if successful. |
| `GetExceptionOrThrowAsync(CancellationToken)` | `ValueTask<Exception>` | Awaits the result and gets the underlying exception, or throws `InvalidOperationException` if successful. |
| `MatchAsync(...)` | `Task` / `Task<TResult>` | Awaits the result and executes the matching delegate. Overloads accept synchronous or asynchronous `success`/`failure` delegates (`Action`/`Func<Task>`/`Func<CancellationToken, Task>` and the `Func<TResult>`/`Func<Task<TResult>>` value-returning forms). |
| `SelectAsync(Action, CancellationToken)` | `Task<Result>` | Awaits the result and applies a synchronous selector. |
| `SelectAsync(Func<Task>, CancellationToken)` / `SelectAsync(Func<CancellationToken, Task>, CancellationToken)` | `Task<Result>` | Awaits the result and applies an asynchronous selector. |
| `SelectAsync<TResult>(Func<TResult>, CancellationToken)` and async forms | `Task<Result<TResult>>` | Awaits the result and applies a value-producing selector. |
| `SelectManyAsync(Func<Result>, CancellationToken)` and async forms | `Task<Result>` | Awaits the result and applies a `Result`-producing selector. |
| `SelectManyAsync<TResult>(Func<Result<TResult>>, CancellationToken)` and async forms | `Task<Result<TResult>>` | Awaits the result and applies a `Result<TResult>`-producing selector. |
| `ThrowAsync(CancellationToken)` | `ValueTask` | Awaits the result and rethrows the captured exception if failed. |

`ResultExtensions` also provides conversions from `Task<Failure>` and `Task<Failure<T>>`:

| Method | Returns | Description |
| --- | --- | --- |
| `ToTypedResultAsync<TResult>(this Task<Failure>, CancellationToken)` | `ValueTask<Failure<TResult>>` | Awaits a `Task<Failure>` and promotes it to a typed [`Failure<TResult>`](OnixLabs.Core.Result-T#failuret-class). |

### Example

```csharp
using OnixLabs.Core;

Task<Result> work = Result.OfAsync(() => SaveAsync(entity));

await work.MatchAsync(
    success: () => Console.WriteLine("Saved."),
    failure: exception => Console.WriteLine($"Failed: {exception.Message}"));
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [OnixLabs.Core.Optional](OnixLabs.Core.Optional)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
