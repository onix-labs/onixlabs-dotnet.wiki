# Result&lt;T&gt; Class

Represents a generic result value that signifies either the successful production of a value of type `T` or the exception thrown by a failed operation — the value-carrying form of railway-oriented, exception-free error handling.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Result<T>` |
| **Derived** | [`Success<T>`](#successt-class), [`Failure<T>`](#failuret-class) |
| **Implements** | `IValueEquatable<Result<T>>`, `IDisposable`, `IAsyncDisposable` |

## Definition

```csharp
public abstract class Result<T> : IValueEquatable<Result<T>>, IDisposable, IAsyncDisposable
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of the underlying value carried by a successful result. There is no constraint on `T`; reference types, value types, and nullable types are all permitted. |

`Result<T>` is an abstract base class with exactly two sealed derivations, [`Success<T>`](#successt-class) and [`Failure<T>`](#failuret-class). Its constructor is `internal`, so the only way to obtain a `Result<T>` is through the static factory members below, the implicit conversions from `T` or `Exception`, or the combinators of [Result](OnixLabs.Core.Result).

For results that carry no value on success, see [Result](OnixLabs.Core.Result).

## Remarks

`Result<T>` models the outcome of an operation that either *succeeds* with a value of type `T` or *fails* with an `Exception`. It is the value-carrying counterpart of [Result](OnixLabs.Core.Result) and is intended to replace the `try`/`catch`/`throw` control-flow pattern with explicit, composable values.

This is the **railway-oriented programming** pattern. An operation is modelled as a track with two rails: a *success* rail carrying a value and a *failure* rail carrying an exception. Combinators such as [`Select`](#selecttresultfunct-tresult) and [`SelectMany`](#selectmanytresultfunct-resulttresult) only execute their delegate when the current result is a [`Success<T>`](#successt-class); once a result becomes a [`Failure<T>`](#failuret-class) it short-circuits, passing the original failure through every subsequent combinator. The captured exception is preserved and never re-evaluated.

Key behaviours and gotchas:

- **Capture, don't throw.** [`Of`](#offunct) and [`OfAsync`](#ofasyncfunctaskt-cancellationtoken) invoke a delegate, returning a [`Success<T>`](#successt-class) carrying the produced value, or wrapping any thrown `Exception` in a [`Failure<T>`](#failuret-class).
- **Implicit conversions.** A value of type `T` converts implicitly to a [`Success<T>`](#successt-class), and any `Exception` converts implicitly to a [`Failure<T>`](#failuret-class). An explicit conversion to `T` is also defined, equivalent to [`GetValueOrThrow`](#getvalueorthrow).
- **Deferred re-throw.** [`Throw`](#throw), [`GetValueOrThrow`](#getvalueorthrow), the explicit `T` conversion, and [`GetExceptionOrThrow`](#getexceptionorthrow) let you leave the rails. The captured exception is rethrown with its original stack trace preserved via `ExceptionDispatchInfo`.
- **`IDisposable` / `IAsyncDisposable`.** `Result<T>` is disposable. Disposing a result disposes its underlying value **only when** the result is a [`Success<T>`](#successt-class) and that value implements `IDisposable` (for `Dispose`) or `IAsyncDisposable` (for `DisposeAsync`). A [`Failure<T>`](#failuret-class), or a success whose value is not disposable, is unaffected. This lets a `Result<T>` of, for example, a `Stream` participate in a `using` statement.
- **Value equality.** Equality is delegated to [`ResultEqualityComparer<T>`](#resultequalitycomparert-class): two [`Failure<T>`](#failuret-class) instances are equal when their exceptions are equal; two [`Success<T>`](#successt-class) instances are equal when their values are equal under the comparer.
- **`ToString`.** Returns `Value.ToString()` (or `string.Empty` when the value is `null`) for a success, or `Exception.Message` for a failure. `Equals`, `GetHashCode`, and `ToString` are sealed.

Asynchronous, `Task`-aware overloads of the instance methods are provided as extension methods; see [Extension Methods (ResultExtensions)](#extension-methods-resultextensions).

## Examples

### Capturing a value-producing operation

```csharp
using OnixLabs.Core;

Result<int> result = Result<int>.Of(() => int.Parse(userInput));

int value = result.Match(
    success: parsed => parsed,
    failure: _ => -1);
```

### Composing a pipeline

```csharp
Result<Order> pipeline = Result<string>
    .Of(() => ReadRequestBody())
    .Select(Deserialize)                       // string -> Order
    .SelectMany(order => Validate(order))      // Order  -> Result<Order>
    .Select(order => Enrich(order));           // Order  -> Order

// Any thrown exception short-circuits the remaining steps.
Order order = pipeline.GetValueOrThrow();
```

### Disposing the underlying value

```csharp
using (Result<FileStream> result = Result<FileStream>.Of(() => File.OpenRead(path)))
{
    result.Match(
        success: stream => Process(stream),
        failure: exception => Log(exception));
} // If the result is a Success<FileStream>, the stream is disposed here.
```

## Static Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Of(Func<T>)`](#offunct) | `Result<T>` | Invokes a function, returning a `Success<T>` carrying its value or a `Failure<T>` wrapping any thrown exception. |
| [`OfAsync(Func<Task<T>>, CancellationToken)`](#ofasyncfunctaskt-cancellationtoken) | `Task<Result<T>>` | Asynchronously invokes a function, capturing its value or any thrown exception. |
| [`OfAsync(Func<CancellationToken, Task<T>>, CancellationToken)`](#ofasyncfunccancellationtoken-taskt-cancellationtoken) | `Task<Result<T>>` | Asynchronously invokes a cancellable function, capturing its value or any thrown exception. |
| [`Success(T)`](#successt) | [`Success<T>`](#successt-class) | Creates a successful result carrying the specified value. |
| [`Failure(Exception)`](#failureexception) | [`Failure<T>`](#failuret-class) | Creates a failed result wrapping the specified exception. |

### Of(Func&lt;T&gt;)

```csharp
public static Result<T> Of(Func<T> func)
```

Invokes the specified function. If it returns without throwing, a [`Success<T>`](#successt-class) carrying the returned value is produced; otherwise the thrown `Exception` is captured as a [`Failure<T>`](#failuret-class).

| Parameter | Type | Description |
| --- | --- | --- |
| `func` | `Func<T>` | The function to invoke to obtain a successful or failed result. |

**Returns** — A [`Success<T>`](#successt-class) carrying the produced value; otherwise a [`Failure<T>`](#failuret-class).

### OfAsync(Func&lt;Task&lt;T&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<T>> OfAsync(Func<Task<T>> func, CancellationToken token = default)
```

Asynchronously invokes the specified function, capturing its produced value as a [`Success<T>`](#successt-class) or any thrown `Exception` as a [`Failure<T>`](#failuret-class).

| Parameter | Type | Description |
| --- | --- | --- |
| `func` | `Func<Task<T>>` | The function to invoke to obtain a successful or failed result. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A `Task<Result<T>>` yielding a [`Success<T>`](#successt-class) or [`Failure<T>`](#failuret-class).

### OfAsync(Func&lt;CancellationToken, Task&lt;T&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<T>> OfAsync(Func<CancellationToken, Task<T>> func, CancellationToken token = default)
```

Asynchronously invokes the specified cancellable function, passing `token` to it, capturing its produced value or any thrown exception.

| Parameter | Type | Description |
| --- | --- | --- |
| `func` | `Func<CancellationToken, Task<T>>` | The function to invoke to obtain a successful or failed result. |
| `token` | `CancellationToken` | The cancellation token to pass to the invoked function. |

**Returns** — A `Task<Result<T>>` yielding a [`Success<T>`](#successt-class) or [`Failure<T>`](#failuret-class).

### Success(T)

```csharp
public static Success<T> Success(T value)
```

Creates a result representing a successful outcome carrying the specified value.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The underlying successful result value. |

**Returns** — A new [`Success<T>`](#successt-class) carrying `value`.

### Failure(Exception)

```csharp
public static Failure<T> Failure(Exception exception)
```

Creates a result representing a failed outcome wrapping the specified exception.

| Parameter | Type | Description |
| --- | --- | --- |
| `exception` | `Exception` | The underlying failed exception value. |

**Returns** — A new [`Failure<T>`](#failuret-class) wrapping `exception`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`IsSuccess`](#issuccess) | `bool` | Gets a value indicating whether the result is in a successful state. |
| [`IsFailure`](#isfailure) | `bool` | Gets a value indicating whether the result is in a failed state. |

### IsSuccess

```csharp
public bool IsSuccess { get; }
```

Gets a value indicating whether the current `Result<T>` is in a successful state (that is, whether it is a [`Success<T>`](#successt-class)).

### IsFailure

```csharp
public bool IsFailure { get; }
```

Gets a value indicating whether the current `Result<T>` is in a failed state (that is, whether it is a [`Failure<T>`](#failuret-class)).

## Instance Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Dispose()`](#dispose) | `void` | Disposes the underlying value if the result is a success and the value is `IDisposable`. |
| [`DisposeAsync()`](#disposeasync) | `ValueTask` | Asynchronously disposes the underlying value if the result is a success and the value is `IAsyncDisposable`. |
| [`GetExceptionOrDefault()`](#getexceptionordefault) | `Exception?` | Gets the underlying exception, or `null` if successful. |
| [`GetExceptionOrDefault(Exception)`](#getexceptionordefaultexception) | `Exception` | Gets the underlying exception, or a specified default if successful. |
| [`GetExceptionOrNone()`](#getexceptionornone) | `Optional<Exception>` | Gets the underlying exception as an [`Optional<Exception>`](OnixLabs.Core.Optional). |
| [`GetExceptionOrThrow()`](#getexceptionorthrow) | `Exception` | Gets the underlying exception, or throws if successful. |
| [`GetValueOrDefault()`](#getvalueordefault) | `T?` | Gets the underlying value, or `default` if failed. |
| [`GetValueOrDefault(T)`](#getvalueordefaultt) | `T` | Gets the underlying value, or a specified default if failed. |
| [`GetValueOrThrow()`](#getvalueorthrow) | `T` | Gets the underlying value, or rethrows the captured exception if failed. |
| [`GetValue(out T)`](#getvalueout-t) | `Result<T>` | Gets the underlying value as an `out` parameter and returns the result for chaining. |
| [`Match(Action<T>, Action<Exception>)`](#matchactiont-actionexception) | `void` | Executes the delegate that matches the current state. |
| [`Match<TResult>(Func<T, TResult>, Func<Exception, TResult>)`](#matchtresultfunct-tresult-funcexception-tresult) | `TResult` | Executes the matching delegate and returns its result. |
| [`Select(Action<T>)`](#selectactiont) | `Result` | Applies a selector to the value if successful, returning a `Result`. |
| [`Select<TResult>(Func<T, TResult>)`](#selecttresultfunct-tresult) | `Result<TResult>` | Applies a value-producing selector if successful. |
| [`SelectMany(Func<T, Result>)`](#selectmanyfunct-result) | `Result` | Applies a `Result`-producing selector if successful. |
| [`SelectMany<TResult>(Func<T, Result<TResult>>)`](#selectmanytresultfunct-resulttresult) | `Result<TResult>` | Applies a `Result<TResult>`-producing selector if successful. |
| [`Throw()`](#throw) | `void` | Rethrows the captured exception if failed; otherwise a no-op. |
| [`Equals(Result<T>?)`](#equalsresultt) | `bool` | Determines whether this result equals another. |
| [`Equals(object?)`](#equalsobject) | `bool` | Determines whether this result equals another object. |
| [`GetHashCode()`](#gethashcode) | `int` | Returns a hash code for this result. |
| [`ToString()`](#tostring) | `string` | Returns the value's string, or the failure message. |

> **Note**
> `Match`, `Select`, and `SelectMany` each have asynchronous overloads (`MatchAsync`, `SelectAsync`, `SelectManyAsync`) declared directly on the `Result<T>` class, and further `Task<Result<T>>`-receiver overloads supplied by [ResultExtensions](#extension-methods-resultextensions). They follow the same semantics as their synchronous siblings, with an additional `CancellationToken token = default` parameter, and accept synchronous or asynchronous `success`/`failure`/`selector` delegates.

---

### Dispose()

```csharp
public void Dispose()
```

Disposes the underlying value when the current result is a [`Success<T>`](#successt-class) whose `Value` implements `IDisposable`. Otherwise no disposal occurs. Suppresses finalization on completion.

### DisposeAsync()

```csharp
public async ValueTask DisposeAsync()
```

Asynchronously disposes the underlying value when the current result is a [`Success<T>`](#successt-class) whose `Value` implements `IAsyncDisposable`. Otherwise no disposal occurs. Suppresses finalization on completion.

**Returns** — A `ValueTask` representing the asynchronous dispose operation.

### GetExceptionOrDefault()

```csharp
public Exception? GetExceptionOrDefault()
```

Gets the underlying exception if the current `Result<T>` is a [`Failure<T>`](#failuret-class); otherwise `null`.

**Returns** — The captured `Exception`, or `null` when successful.

### GetExceptionOrDefault(Exception)

```csharp
public Exception GetExceptionOrDefault(Exception defaultException)
```

Gets the underlying exception if the current `Result<T>` is a [`Failure<T>`](#failuret-class); otherwise returns `defaultException`.

| Parameter | Type | Description |
| --- | --- | --- |
| `defaultException` | `Exception` | The default exception to return when the result is successful. |

**Returns** — The captured `Exception`, or `defaultException` when successful.

### GetExceptionOrNone()

```csharp
public Optional<Exception> GetExceptionOrNone()
```

Gets the underlying exception as an [`Optional<Exception>`](OnixLabs.Core.Optional). Returns a `Some` when failed, or `None` when successful.

**Returns** — An [`Optional<Exception>`](OnixLabs.Core.Optional) containing the captured exception, or `None`.

### GetExceptionOrThrow()

```csharp
public Exception GetExceptionOrThrow()
```

Gets the underlying exception if the current `Result<T>` is a [`Failure<T>`](#failuret-class); otherwise throws.

**Returns** — The captured `Exception`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `InvalidOperationException` | The current result is in a success state, so there is no exception to retrieve. |

### GetValueOrDefault()

```csharp
public T? GetValueOrDefault()
```

Gets the underlying value if the current `Result<T>` is a [`Success<T>`](#successt-class); otherwise the default value of `T`.

**Returns** — The underlying value, or `default(T)` when failed.

### GetValueOrDefault(T)

```csharp
public T GetValueOrDefault(T defaultValue)
```

Gets the underlying value if the current `Result<T>` is a [`Success<T>`](#successt-class); otherwise returns `defaultValue`.

| Parameter | Type | Description |
| --- | --- | --- |
| `defaultValue` | `T` | The default value to return when the underlying value is absent. |

**Returns** — The underlying value, or `defaultValue` when failed.

### GetValueOrThrow()

```csharp
public T GetValueOrThrow()
```

Gets the underlying value if the current `Result<T>` is a [`Success<T>`](#successt-class); otherwise rethrows the captured exception, preserving its original stack trace via `ExceptionDispatchInfo`.

**Returns** — The underlying value.

**Exceptions**

| Exception | Condition |
| --- | --- |
| The captured `Exception` | The current result is in a failed state. |

### GetValue(out T)

```csharp
public Result<T> GetValue(out T value)
```

Sets `value` to the underlying value when successful, or `default!` when failed, and returns the current result so calls can be chained.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `out T` | Receives the underlying value, or `default` when failed. |

**Returns** — The current `Result<T>` instance.

### Match(Action&lt;T&gt;, Action&lt;Exception&gt;)

```csharp
public void Match(Action<T>? success = null, Action<Exception>? failure = null)
```

Executes the delegate that matches the current state. If the result is a [`Success<T>`](#successt-class), `success` is invoked with the value; if a [`Failure<T>`](#failuret-class), `failure` is invoked with the exception. Both delegates are optional.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Action<T>?` | The delegate to execute when the result is successful. |
| `failure` | `Action<Exception>?` | The delegate to execute when the result is failed. |

### Match&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;Exception, TResult&gt;)

```csharp
public TResult Match<TResult>(Func<T, TResult> success, Func<Exception, TResult> failure)
```

Executes the delegate that matches the current state and returns its result.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<T, TResult>` | The delegate to execute when the result is successful. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the result is failed. |

**Returns** — The result of `success` applied to the value when successful; otherwise the result of `failure` applied to the exception.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `InvalidOperationException` | The result is neither a `Success<T>` nor a `Failure<T>` (an unrecognised result type). |

### Select(Action&lt;T&gt;)

```csharp
public Result Select(Action<T> selector)
```

If the current result is not a [`Success<T>`](#successt-class), the captured exception is returned as an untyped [`Failure`](OnixLabs.Core.Result#failure-class). Otherwise `selector` is invoked with the value: a [`Success`](OnixLabs.Core.Result#success-class) is returned if it completes, or a [`Failure`](OnixLabs.Core.Result#failure-class) wrapping any thrown exception.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Action<T>` | The delegate to apply to the value of the current result. |

**Returns** — An untyped [Result](OnixLabs.Core.Result) representing the outcome.

### Select&lt;TResult&gt;(Func&lt;T, TResult&gt;)

```csharp
public Result<TResult> Select<TResult>(Func<T, TResult> selector)
```

If the current result is not a [`Success<T>`](#successt-class), the captured exception is returned as a [`Failure<TResult>`](#failuret-class). Otherwise `selector` is invoked with the value: its return value becomes a [`Success<TResult>`](#successt-class), or any thrown exception becomes a [`Failure<TResult>`](#failuret-class).

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, TResult>` | The value-producing delegate to apply to the value of the current result. |

**Returns** — A `Result<TResult>` representing the outcome.

### SelectMany(Func&lt;T, Result&gt;)

```csharp
public Result SelectMany(Func<T, Result> selector)
```

If the current result is not a [`Success<T>`](#successt-class), the captured exception is returned as an untyped [`Failure`](OnixLabs.Core.Result#failure-class). Otherwise `selector` is invoked with the value and its [Result](OnixLabs.Core.Result) is returned; any thrown exception is captured as a [`Failure`](OnixLabs.Core.Result#failure-class).

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, Result>` | The `Result`-producing delegate to apply to the value of the current result. |

**Returns** — An untyped [Result](OnixLabs.Core.Result) representing the outcome.

### SelectMany&lt;TResult&gt;(Func&lt;T, Result&lt;TResult&gt;&gt;)

```csharp
public Result<TResult> SelectMany<TResult>(Func<T, Result<TResult>> selector)
```

If the current result is not a [`Success<T>`](#successt-class), the captured exception is returned as a [`Failure<TResult>`](#failuret-class). Otherwise `selector` is invoked with the value and its `Result<TResult>` is returned; any thrown exception is captured as a [`Failure<TResult>`](#failuret-class).

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, Result<TResult>>` | The `Result<TResult>`-producing delegate to apply to the value of the current result. |

**Returns** — A `Result<TResult>` representing the outcome.

### Throw()

```csharp
public void Throw()
```

If the current result is a [`Failure<T>`](#failuret-class), rethrows the captured exception with its original stack trace preserved via `ExceptionDispatchInfo`; otherwise does nothing.

**Exceptions**

| Exception | Condition |
| --- | --- |
| The captured `Exception` | The current result is in a failed state. |

### Equals(Result&lt;T&gt;?)

```csharp
public bool Equals(Result<T>? other)
```

Determines whether the current result equals another, delegating to [`ResultEqualityComparer<T>.Default`](#resultequalitycomparert-class). Two failures are equal when their exceptions are equal; two successes are equal when their values are equal.

**Returns** — `true` if the results are equal; otherwise, `false`.

### Equals(object?)

```csharp
public sealed override bool Equals(object? obj)
```

Determines whether the current result equals another object. Behaves as [`Equals(Result<T>?)`](#equalsresultt) when `obj` is a `Result<T>`.

**Returns** — `true` if `obj` is an equal `Result<T>`; otherwise, `false`.

### GetHashCode()

```csharp
public sealed override int GetHashCode()
```

Returns a hash code for the current result. A [`Success<T>`](#successt-class) returns the hash code of its value (or `0` when the value is `null`); a [`Failure<T>`](#failuret-class) returns the hash code of its exception.

**Returns** — A 32-bit signed integer hash code.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `InvalidOperationException` | The result is neither a `Success<T>` nor a `Failure<T>` (an unrecognised result type). |

### ToString()

```csharp
public sealed override string ToString()
```

Returns the string representation of the underlying value (or `string.Empty` when the value is `null`) for a [`Success<T>`](#successt-class), or the message of the captured exception for a [`Failure<T>`](#failuret-class).

**Returns** — `Value.ToString()`/empty string when successful; otherwise `Exception.Message`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `InvalidOperationException` | The result is neither a `Success<T>` nor a `Failure<T>` (an unrecognised result type). |

## Operators

| Operator | Description |
| --- | --- |
| [`implicit operator Result<T>(T)`](#implicit-operator-resulttt) | Converts a value to a successful result. |
| [`implicit operator Result<T>(Exception)`](#implicit-operator-resulttexception) | Converts an exception to a failed result. |
| [`explicit operator T(Result<T>)`](#explicit-operator-tresultt) | Extracts the underlying value, or rethrows the captured exception. |
| [`operator ==`](#operator-) | Determines whether two results are equal. |
| [`operator !=`](#operator--1) | Determines whether two results are not equal. |

### implicit operator Result&lt;T&gt;(T)

```csharp
public static implicit operator Result<T>(T value)
```

Implicitly converts a value of type `T` to a [`Success<T>`](#successt-class).

### implicit operator Result&lt;T&gt;(Exception)

```csharp
public static implicit operator Result<T>(Exception exception)
```

Implicitly converts an `Exception` to a [`Failure<T>`](#failuret-class). This is what allows combinator `catch` blocks to `return exception;` directly.

### explicit operator T(Result&lt;T&gt;)

```csharp
public static explicit operator T(Result<T> value)
```

Extracts the underlying value of the result. Equivalent to [`GetValueOrThrow`](#getvalueorthrow): rethrows the captured exception (preserving its stack trace) when the result is failed.

**Exceptions**

| Exception | Condition |
| --- | --- |
| The captured `Exception` | The result is in a failed state. |

### operator ==

```csharp
public static bool operator ==(Result<T>? left, Result<T>? right)
```

Determines whether two results are equal. Returns `true` if `left` equals `right`; two `null` references are considered equal.

### operator !=

```csharp
public static bool operator !=(Result<T>? left, Result<T>? right)
```

Determines whether two results are not equal. Returns `true` if `left` does not equal `right`.

---

# Success&lt;T&gt; Class

Represents a successful generic result that carries the underlying value.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Result<T>`](#resultt-class) → `Success<T>` |

## Definition

```csharp
public sealed class Success<T> : Result<T>
```

`Success<T>` has no public constructor; obtain an instance via [`Result<T>.Success(T)`](#successt) or the implicit conversion from `T`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Value`](#value) | `T` | Gets the underlying value representing the successful result. |

### Value

```csharp
public T Value { get; }
```

Gets the underlying value representing the successful result.

---

# Failure&lt;T&gt; Class

Represents a failed generic result that carries the underlying exception.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Result<T>`](#resultt-class) → `Failure<T>` |

## Definition

```csharp
public sealed class Failure<T> : Result<T>
```

`Failure<T>` has no public constructor; obtain an instance via [`Result<T>.Failure(Exception)`](#failureexception) or the implicit conversion from `Exception`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Exception`](#exception-1) | `Exception` | Gets the underlying exception representing the failed result. |

### Exception

```csharp
public Exception Exception { get; }
```

Gets the underlying exception representing the failed result.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToTypedResult<TResult>()`](#totypedresulttresult) | `Failure<TResult>` | Re-types this failure to carry the same exception under a different result type. |
| [`ToUntypedResult()`](#tountypedresult) | [`Failure`](OnixLabs.Core.Result#failure-class) | Converts this failure to a non-generic [`Failure`](OnixLabs.Core.Result#failure-class) carrying the same exception. |

### ToTypedResult&lt;TResult&gt;()

```csharp
public Failure<TResult> ToTypedResult<TResult>()
```

Obtains a new `Failure<TResult>` containing the current exception, re-typing a failure from one value type to another.

**Returns** — A new `Failure<TResult>` carrying [`Exception`](#exception-1).

### ToUntypedResult()

```csharp
public Failure ToUntypedResult()
```

Obtains a new non-generic [`Failure`](OnixLabs.Core.Result#failure-class) containing the current exception.

**Returns** — A new [`Failure`](OnixLabs.Core.Result#failure-class) carrying [`Exception`](#exception-1).

---

# ResultEqualityComparer&lt;T&gt; Class

Represents an equality comparer for comparing [`Result<T>`](#resultt-class) instances.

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
| `T` | The underlying type of the [`Result<T>`](#resultt-class) instances being compared. |

### Constructor

```csharp
public ResultEqualityComparer(EqualityComparer<T>? valueComparer = null)
```

Initializes a new comparer. When `valueComparer` is `null`, the comparer falls back to the default equality comparer for `T` when comparing the values of two successful results.

| Parameter | Type | Description |
| --- | --- | --- |
| `valueComparer` | `EqualityComparer<T>?` | The comparer used to compare the underlying values of two [`Success<T>`](#successt-class) instances. Optional. |

## Remarks

This comparer is used internally by [`Result<T>.Equals(Result<T>?)`](#equalsresultt) via the [`Default`](#default) instance. The comparison rules are:

- Reference-equal instances (including two `null` references) are equal.
- A single `null` is never equal to a non-`null` instance.
- Two [`Failure<T>`](#failuret-class) instances are equal when their `Exception` values are equal.
- Two [`Success<T>`](#successt-class) instances are equal when their `Value`s are equal under the value comparer.
- A success is never equal to a failure.

## Fields

| Field | Type | Description |
| --- | --- | --- |
| [`Default`](#default) | `ResultEqualityComparer<T>` | The default comparer instance, using the default value comparer for `T`. |

### Default

```csharp
public static readonly ResultEqualityComparer<T> Default
```

The default `ResultEqualityComparer<T>` instance, constructed with no explicit value comparer.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Equals(Result<T>?, Result<T>?)`](#equalsresultt-resultt) | `bool` | Determines whether two results are equal. |
| [`GetHashCode(Result<T>)`](#gethashcoderesultt) | `int` | Returns a hash code for a result. |

### Equals(Result&lt;T&gt;?, Result&lt;T&gt;?)

```csharp
public bool Equals(Result<T>? x, Result<T>? y)
```

Determines whether the two specified results are equal, applying the rules described in [Remarks](#remarks-2).

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `Result<T>?` | The first result to compare. |
| `y` | `Result<T>?` | The second result to compare. |

**Returns** — `true` if the results are equal; otherwise, `false`.

### GetHashCode(Result&lt;T&gt;)

```csharp
public int GetHashCode(Result<T> obj)
```

Returns a hash code for the specified result. For a [`Success<T>`](#successt-class) the value's hash code under the value comparer is used (or `0` when the value is `null`); otherwise the result's own `GetHashCode` is used.

| Parameter | Type | Description |
| --- | --- | --- |
| `obj` | `Result<T>` | The result for which to obtain a hash code. |

**Returns** — A 32-bit signed integer hash code.

---

## Extension Methods (ResultExtensions)

The static class `ResultExtensions` provides asynchronous, `Task`-aware extension methods over `Task<Result<T>>` (and over `Task<Result>`, documented on the [Result](OnixLabs.Core.Result#extension-methods-resultextensions) page), plus a set of `Optional`-bridging helpers. They let you await a `Task<Result<T>>` and apply a combinator in a single call, mirroring the instance API.

> **Note**
> `ResultExtensions` is decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, so its members are hidden from IntelliSense by default; they remain fully callable.

### Async combinators over `Task<Result<T>>`

Each accepts a trailing `CancellationToken token = default`.

| Method | Returns | Description |
| --- | --- | --- |
| `GetExceptionOrDefaultAsync(CancellationToken)` | `ValueTask<Exception?>` | Awaits the result and gets the underlying exception, or `null` if successful. |
| `GetExceptionOrDefaultAsync(Exception, CancellationToken)` | `ValueTask<Exception>` | Awaits the result and gets the underlying exception, or the specified default if successful. |
| `GetExceptionOrThrowAsync(CancellationToken)` | `ValueTask<Exception>` | Awaits the result and gets the underlying exception, or throws if successful. |
| `GetValueOrDefaultAsync(CancellationToken)` | `ValueTask<T?>` | Awaits the result and gets the underlying value, or `default` if failed. |
| `GetValueOrDefaultAsync(T, CancellationToken)` | `ValueTask<T>` | Awaits the result and gets the underlying value, or the specified default if failed. |
| `GetValueOrThrowAsync(CancellationToken)` | `ValueTask<T>` | Awaits the result and gets the underlying value, or rethrows the captured exception if failed. |
| `MatchAsync(...)` | `Task` / `Task<TResult>` | Awaits the result and executes the matching delegate. Overloads accept synchronous or asynchronous `success`/`failure` delegates. |
| `SelectAsync(Action<T>, CancellationToken)` and async forms | `Task<Result>` | Awaits the result and applies a selector, returning a `Result`. |
| `SelectAsync<TResult>(Func<T, TResult>, CancellationToken)` and async forms | `Task<Result<TResult>>` | Awaits the result and applies a value-producing selector. |
| `SelectManyAsync(Func<T, Result>, CancellationToken)` and async forms | `Task<Result>` | Awaits the result and applies a `Result`-producing selector. |
| `SelectManyAsync<TResult>(Func<T, Result<TResult>>, CancellationToken)` and async forms | `Task<Result<TResult>>` | Awaits the result and applies a `Result<TResult>`-producing selector. |
| `ThrowAsync(CancellationToken)` | `ValueTask` | Awaits the result and rethrows the captured exception if failed. |

### Optional-bridging and conversion helpers

| Method | Returns | Description |
| --- | --- | --- |
| `GetValueOrNone<T>(this Result<T>)` where `T : notnull` | `Optional<T>` | Gets the value as an [`Optional<T>`](OnixLabs.Core.Optional), or `None` if failed. |
| `GetValueOrNone<T>(this Result<Optional<T>>)` where `T : notnull` | `Optional<T>` | Gets the inner [`Optional<T>`](OnixLabs.Core.Optional), or `None` if failed. |
| `GetValueOrNoneAsync<T>(this Task<Result<T>>, CancellationToken)` where `T : notnull` | `ValueTask<Optional<T>>` | Awaits and gets the value as an [`Optional<T>`](OnixLabs.Core.Optional). |
| `GetValueOrNoneAsync<T>(this Task<Result<Optional<T>>>, CancellationToken)` where `T : notnull` | `ValueTask<Optional<T>>` | Awaits and gets the inner [`Optional<T>`](OnixLabs.Core.Optional). |
| `GetOptionalValueOrThrow<T>(this Result<Optional<T>>)` where `T : notnull` | `T` | Gets the inner value, or throws if failed or the optional is `None`. |
| `GetOptionalValueOrThrowAsync<T>(this Task<Result<Optional<T>>>, CancellationToken)` where `T : notnull` | `ValueTask<T>` | Awaits and gets the inner value, or throws if failed or `None`. |
| `GetOptionalValueOrDefault<T>(this Result<Optional<T>>, T)` where `T : notnull` | `T` | Gets the inner value, or the specified default if failed or `None`. |
| `GetOptionalValueOrDefaultAsync<T>(this Task<Result<Optional<T>>>, T, CancellationToken)` where `T : notnull` | `ValueTask<T>` | Awaits and gets the inner value, or the specified default if failed or `None`. |
| `ToTypedResultAsync<TResult>(this Task<Failure>, CancellationToken)` | `ValueTask<Failure<TResult>>` | Awaits a `Task<Failure>` and promotes it to a typed `Failure<TResult>`. |
| `ToTypedResultAsync<T, TResult>(this Task<Failure<T>>, CancellationToken)` | `ValueTask<Failure<TResult>>` | Awaits a `Task<Failure<T>>` and re-types it to a `Failure<TResult>`. |
| `ToUntypedResultAsync<T>(this Task<Failure<T>>, CancellationToken)` | `ValueTask<Failure>` | Awaits a `Task<Failure<T>>` and converts it to a non-generic [`Failure`](OnixLabs.Core.Result#failure-class). |

### Example

```csharp
using OnixLabs.Core;

Task<Result<User>> fetch = Result<User>.OfAsync(token => FetchUserAsync(id, token), token);

string name = await fetch.MatchAsync(
    success: user => user.Name,
    failure: _ => "(unknown)");

Optional<User> maybeUser = await fetch.GetValueOrNoneAsync();
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [Result](OnixLabs.Core.Result)
- [OnixLabs.Core.Optional](OnixLabs.Core.Optional)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
