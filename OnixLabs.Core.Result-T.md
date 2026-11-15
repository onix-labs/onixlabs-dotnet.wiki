# Result&lt;T&gt; Class

Represents a generic result value that signifies either the successful production of a value of type `T` or the exception thrown by a failed operation — the value-carrying form of railway-oriented, exception-free error handling.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Result<T>` |
| **Derived** | [`Success<T>`](OnixLabs.Core.Success-T), [`Failure<T>`](OnixLabs.Core.Failure-T) |
| **Implements** | `IValueEquatable<Result<T>>`, `IDisposable`, `IAsyncDisposable` |

## Definition

```csharp
public closed class Result<T> : IValueEquatable<Result<T>>, IDisposable, IAsyncDisposable
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of the underlying value carried by a successful result. There is no constraint on `T`; reference types, value types, and nullable types are all permitted. |

`Result<T>` is a C# 15 `closed` class with exactly two sealed derivations, [`Success<T>`](OnixLabs.Core.Success-T) and [`Failure<T>`](OnixLabs.Core.Failure-T). It cannot be instantiated directly, and its constructor is `private protected`, so no other assembly can derive from it; the only way to obtain a `Result<T>` is through the static factory members below, the implicit conversions from `T` or `Exception`, or the combinators of [Result](OnixLabs.Core.Result).

Because the hierarchy is closed, the compiler knows that `Success<T>` and `Failure<T>` are the only cases. With C# 15, a `switch` over them is exhaustive without a discard arm:

```csharp
string message = result switch
{
    Success<int> success => $"Value: {success.Value}",
    Failure<int> failure => $"Error: {failure.Exception.Message}"
};
```

This works on every target framework, including .NET 8.0. Consumers compiling with an earlier language version see no change and can keep their existing discard arms.

For results that carry no value on success, see [Result](OnixLabs.Core.Result).

## Remarks

`Result<T>` models the outcome of an operation that either *succeeds* with a value of type `T` or *fails* with an `Exception`. It is the value-carrying counterpart of [Result](OnixLabs.Core.Result) and is intended to replace the `try`/`catch`/`throw` control-flow pattern with explicit, composable values.

This is the **railway-oriented programming** pattern. An operation is modelled as a track with two rails: a *success* rail carrying a value and a *failure* rail carrying an exception. Combinators such as [`Select<TResult>(Func<T, TResult>)`](#selecttresultfunct-tresult) and [`SelectMany<TResult>(Func<T, Result<TResult>>)`](#selectmanytresultfunct-resulttresult) only execute their delegate when the current result is a [`Success<T>`](OnixLabs.Core.Success-T); once a result becomes a [`Failure<T>`](OnixLabs.Core.Failure-T) it short-circuits, passing the original failure through every subsequent combinator. The captured exception is preserved and never re-evaluated.

Key behaviours and gotchas:

- **Capture, don't throw.** [`Of(Func<T>)`](#offunct) and [`OfAsync`](#ofasyncfunctaskt-cancellationtoken) invoke a delegate, returning a [`Success<T>`](OnixLabs.Core.Success-T) carrying the produced value, or wrapping any thrown `Exception` in a [`Failure<T>`](OnixLabs.Core.Failure-T).
- **Implicit conversions.** A value of type `T` converts implicitly to a [`Success<T>`](OnixLabs.Core.Success-T), and any `Exception` converts implicitly to a [`Failure<T>`](OnixLabs.Core.Failure-T). An explicit conversion to `T` is also defined, equivalent to [`GetValueOrThrow()`](#getvalueorthrow).
- **Deferred re-throw.** [`Throw()`](#throw), [`GetValueOrThrow()`](#getvalueorthrow), the explicit `T` conversion, and [`GetExceptionOrThrow()`](#getexceptionorthrow) let you leave the rails. The captured exception is rethrown with its original stack trace preserved via `ExceptionDispatchInfo`.
- **`IDisposable` / `IAsyncDisposable`.** `Result<T>` is disposable. Disposing a result disposes its underlying value **only when** the result is a [`Success<T>`](OnixLabs.Core.Success-T) and that value implements `IDisposable` (for `Dispose`) or `IAsyncDisposable` (for `DisposeAsync`). A [`Failure<T>`](OnixLabs.Core.Failure-T), or a success whose value is not disposable, is unaffected. This lets a `Result<T>` of, for example, a `Stream` participate in a `using` statement.
- **Value equality.** Equality is delegated to [`ResultEqualityComparer<T>`](OnixLabs.Core.ResultEqualityComparer): two [`Failure<T>`](OnixLabs.Core.Failure-T) instances are equal when their exceptions are equal; two [`Success<T>`](OnixLabs.Core.Success-T) instances are equal when their values are equal under the comparer.
- **`ToString`.** Returns `Value.ToString()` (or `string.Empty` when the value is `null`) for a success, or `Exception.Message` for a failure. `Equals`, `GetHashCode`, and `ToString` are sealed.
- **Async instance methods.** `Match`, `Select`, and `SelectMany` each have async overloads (`MatchAsync`, `SelectAsync`, `SelectManyAsync`) declared directly on `Result<T>`. They accept synchronous, `Task`-returning, or `ValueTask`-returning `success`/`failure`/`selector` delegates and a trailing `CancellationToken cancellationToken = default`; overloads taking `ValueTask`-returning delegates return `ValueTask`/`ValueTask<TResult>`. Further overloads over `Task<Result<T>>` and `ValueTask<Result<T>>` receivers are supplied by [ResultExtensions](OnixLabs.Core.ResultExtensions).

> **Overload resolution note**
> `MatchAsync`, `SelectAsync`, and `SelectManyAsync` have both `Task`-returning and `ValueTask`-returning delegate overloads. An `async` lambda (or a lambda whose body is only a `throw` expression) is convertible to both delegate types, so such a call is ambiguous and fails with compiler error CS0121. Give the lambda an explicit return type to select an overload, for example `async Task<Result> (_) => ...` or `async ValueTask (value) => ...`.

The related types [`Success<T>`](OnixLabs.Core.Success-T), [`Failure<T>`](OnixLabs.Core.Failure-T), and [`ResultEqualityComparer<T>`](OnixLabs.Core.ResultEqualityComparer) are documented on their own pages.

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
| [`Success(T)`](#successt) | [`Success<T>`](OnixLabs.Core.Success-T) | Creates a successful result carrying the specified value. |
| [`Failure(Exception)`](#failureexception) | [`Failure<T>`](OnixLabs.Core.Failure-T) | Creates a failed result wrapping the specified exception. |

### Of(Func&lt;T&gt;)

```csharp
public static Result<T> Of(Func<T> func)
```

Invokes the specified function. If it returns without throwing, a [`Success<T>`](OnixLabs.Core.Success-T) carrying the returned value is produced; otherwise the thrown `Exception` is captured as a [`Failure<T>`](OnixLabs.Core.Failure-T).

| Parameter | Type | Description |
| --- | --- | --- |
| `func` | `Func<T>` | The function to invoke to obtain a successful or failed result. |

**Returns** — A [`Success<T>`](OnixLabs.Core.Success-T) carrying the produced value; otherwise a [`Failure<T>`](OnixLabs.Core.Failure-T).

### OfAsync(Func&lt;Task&lt;T&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<T>> OfAsync(Func<Task<T>> func, CancellationToken cancellationToken = default)
```

Asynchronously invokes the specified function, capturing its produced value as a [`Success<T>`](OnixLabs.Core.Success-T) or any thrown `Exception` as a [`Failure<T>`](OnixLabs.Core.Failure-T).

| Parameter | Type | Description |
| --- | --- | --- |
| `func` | `Func<Task<T>>` | The function to invoke to obtain a successful or failed result. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — A `Task<Result<T>>` yielding a [`Success<T>`](OnixLabs.Core.Success-T) or [`Failure<T>`](OnixLabs.Core.Failure-T).

### OfAsync(Func&lt;CancellationToken, Task&lt;T&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<T>> OfAsync(Func<CancellationToken, Task<T>> func, CancellationToken cancellationToken = default)
```

Asynchronously invokes the specified cancellable function, passing `cancellationToken` to it, capturing its produced value or any thrown exception.

| Parameter | Type | Description |
| --- | --- | --- |
| `func` | `Func<CancellationToken, Task<T>>` | The function to invoke to obtain a successful or failed result. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests, which is passed to the invoked function. |

**Returns** — A `Task<Result<T>>` yielding a [`Success<T>`](OnixLabs.Core.Success-T) or [`Failure<T>`](OnixLabs.Core.Failure-T).

### Success(T)

```csharp
public static Success<T> Success(T value)
```

Creates a result representing a successful outcome carrying the specified value.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The underlying successful result value. |

**Returns** — A new [`Success<T>`](OnixLabs.Core.Success-T) carrying `value`.

### Failure(Exception)

```csharp
public static Failure<T> Failure(Exception exception)
```

Creates a result representing a failed outcome wrapping the specified exception.

| Parameter | Type | Description |
| --- | --- | --- |
| `exception` | `Exception` | The underlying failed exception value. |

**Returns** — A new [`Failure<T>`](OnixLabs.Core.Failure-T) wrapping `exception`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`IsSuccess`](#issuccess) | `bool` | Gets a value indicating whether the result is in a successful state. |
| [`IsFailure`](#isfailure) | `bool` | Gets a value indicating whether the result is in a failed state. |

### IsSuccess

```csharp
public bool IsSuccess { get; }
```

Gets a value indicating whether the current `Result<T>` is in a successful state (that is, whether it is a [`Success<T>`](OnixLabs.Core.Success-T)).

### IsFailure

```csharp
public bool IsFailure { get; }
```

Gets a value indicating whether the current `Result<T>` is in a failed state (that is, whether it is a [`Failure<T>`](OnixLabs.Core.Failure-T)).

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
| [`MatchAsync(...)`](#matchasync-overloads) | `Task` / `Task<TResult>` / `ValueTask` / `ValueTask<TResult>` | Asynchronously executes the matching delegate. Overloads accept synchronous, `Task`-returning, or `ValueTask`-returning `success`/`failure` delegates. |
| [`Select(Action<T>)`](#selectactiont) | `Result` | Applies a selector to the value if successful, returning a `Result`. |
| [`Select<TResult>(Func<T, TResult>)`](#selecttresultfunct-tresult) | `Result<TResult>` | Applies a value-producing selector if successful. |
| [`SelectAsync(...)`](#selectasync-overloads) | `Task<Result>` / `Task<Result<TResult>>` / `ValueTask<Result>` / `ValueTask<Result<TResult>>` | Asynchronously applies a selector if successful. Overloads accept `Task`-returning or `ValueTask`-returning selectors. |
| [`SelectMany(Func<T, Result>)`](#selectmanyfunct-result) | `Result` | Applies a `Result`-producing selector if successful. |
| [`SelectMany<TResult>(Func<T, Result<TResult>>)`](#selectmanytresultfunct-resulttresult) | `Result<TResult>` | Applies a `Result<TResult>`-producing selector if successful. |
| [`SelectManyAsync(...)`](#selectmanyasync-overloads) | `Task<Result>` / `Task<Result<TResult>>` / `ValueTask<Result>` / `ValueTask<Result<TResult>>` | Asynchronously applies a `Result`-producing selector if successful. |
| [`Throw()`](#throw) | `void` | Rethrows the captured exception if failed; otherwise a no-op. |
| [`Equals(Result<T>?)`](#equalsresultt) | `bool` | Determines whether this result equals another. |
| [`Equals(object?)`](#equalsobject) | `bool` | Determines whether this result equals another object. |
| [`GetHashCode()`](#gethashcode) | `int` | Returns a hash code for this result. |
| [`ToString()`](#tostring) | `string` | Returns the value's string, or the failure message. |

---

### Dispose()

```csharp
public void Dispose()
```

Disposes the underlying value when the current result is a [`Success<T>`](OnixLabs.Core.Success-T) whose `Value` implements `IDisposable`. Otherwise no disposal occurs. Suppresses finalization on completion.

### DisposeAsync()

```csharp
public async ValueTask DisposeAsync()
```

Asynchronously disposes the underlying value when the current result is a [`Success<T>`](OnixLabs.Core.Success-T) whose `Value` implements `IAsyncDisposable`. Otherwise no disposal occurs. Suppresses finalization on completion.

**Returns** — A `ValueTask` representing the asynchronous dispose operation.

### GetExceptionOrDefault()

```csharp
public Exception? GetExceptionOrDefault()
```

Gets the underlying exception if the current `Result<T>` is a [`Failure<T>`](OnixLabs.Core.Failure-T); otherwise `null`.

**Returns** — The captured `Exception`, or `null` when successful.

### GetExceptionOrDefault(Exception)

```csharp
public Exception GetExceptionOrDefault(Exception defaultException)
```

Gets the underlying exception if the current `Result<T>` is a [`Failure<T>`](OnixLabs.Core.Failure-T); otherwise returns `defaultException`.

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

Gets the underlying exception if the current `Result<T>` is a [`Failure<T>`](OnixLabs.Core.Failure-T); otherwise throws.

**Returns** — The captured `Exception`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `InvalidOperationException` | The current result is in a success state, so there is no exception to retrieve. |

### GetValueOrDefault()

```csharp
public T? GetValueOrDefault()
```

Gets the underlying value if the current `Result<T>` is a [`Success<T>`](OnixLabs.Core.Success-T); otherwise the default value of `T`.

**Returns** — The underlying value, or `default(T)` when failed.

### GetValueOrDefault(T)

```csharp
public T GetValueOrDefault(T defaultValue)
```

Gets the underlying value if the current `Result<T>` is a [`Success<T>`](OnixLabs.Core.Success-T); otherwise returns `defaultValue`.

| Parameter | Type | Description |
| --- | --- | --- |
| `defaultValue` | `T` | The default value to return when the underlying value is absent. |

**Returns** — The underlying value, or `defaultValue` when failed.

### GetValueOrThrow()

```csharp
public T GetValueOrThrow()
```

Gets the underlying value if the current `Result<T>` is a [`Success<T>`](OnixLabs.Core.Success-T); otherwise rethrows the captured exception, preserving its original stack trace via `ExceptionDispatchInfo`.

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

Executes the delegate that matches the current state. If the result is a [`Success<T>`](OnixLabs.Core.Success-T), `success` is invoked with the value; if a [`Failure<T>`](OnixLabs.Core.Failure-T), `failure` is invoked with the exception. Both delegates are optional.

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

### MatchAsync Overloads

Asynchronously executes the delegate that matches the state of the current `Result<T>`. Overloads cover combinations of synchronous, `Task`-returning, and `ValueTask`-returning `success`/`failure` delegates (at least one asynchronous), with and without a `CancellationToken` parameter, for both the `void` and value-returning (`<TResult>`) forms. Both delegates are optional in the `void` forms.

| Overload | Returns | Delegates |
| --- | --- | --- |
| `MatchAsync(Func<T, Task>?, Action<Exception>?, CancellationToken)` | `Task` | `success`: `Task`-returning; `failure`: synchronous |
| `MatchAsync(Func<T, ValueTask>?, Action<Exception>?, CancellationToken)` | `ValueTask` | `success`: `ValueTask`-returning; `failure`: synchronous |
| `MatchAsync(Func<T, CancellationToken, Task>?, Action<Exception>?, CancellationToken)` | `Task` | `success`: `Task`-returning (cancellable); `failure`: synchronous |
| `MatchAsync(Func<T, CancellationToken, ValueTask>?, Action<Exception>?, CancellationToken)` | `ValueTask` | `success`: `ValueTask`-returning (cancellable); `failure`: synchronous |
| `MatchAsync(Action<T>?, Func<Exception, Task>?, CancellationToken)` | `Task` | `success`: synchronous; `failure`: `Task`-returning |
| `MatchAsync(Action<T>?, Func<Exception, ValueTask>?, CancellationToken)` | `ValueTask` | `success`: synchronous; `failure`: `ValueTask`-returning |
| `MatchAsync(Action<T>?, Func<Exception, CancellationToken, Task>?, CancellationToken)` | `Task` | `success`: synchronous; `failure`: `Task`-returning (cancellable) |
| `MatchAsync(Action<T>?, Func<Exception, CancellationToken, ValueTask>?, CancellationToken)` | `ValueTask` | `success`: synchronous; `failure`: `ValueTask`-returning (cancellable) |
| `MatchAsync(Func<T, Task>?, Func<Exception, Task>?, CancellationToken)` | `Task` | `success`: `Task`-returning; `failure`: `Task`-returning |
| `MatchAsync(Func<T, ValueTask>?, Func<Exception, ValueTask>?, CancellationToken)` | `ValueTask` | `success`: `ValueTask`-returning; `failure`: `ValueTask`-returning |
| `MatchAsync(Func<T, CancellationToken, Task>?, Func<Exception, CancellationToken, Task>?, CancellationToken)` | `Task` | `success`: `Task`-returning (cancellable); `failure`: `Task`-returning (cancellable) |
| `MatchAsync(Func<T, CancellationToken, ValueTask>?, Func<Exception, CancellationToken, ValueTask>?, CancellationToken)` | `ValueTask` | `success`: `ValueTask`-returning (cancellable); `failure`: `ValueTask`-returning (cancellable) |
| `MatchAsync<TResult>(Func<T, Task<TResult>>, Func<Exception, TResult>, CancellationToken)` | `Task<TResult>` | `success`: `Task`-returning; `failure`: synchronous |
| `MatchAsync<TResult>(Func<T, ValueTask<TResult>>, Func<Exception, TResult>, CancellationToken)` | `ValueTask<TResult>` | `success`: `ValueTask`-returning; `failure`: synchronous |
| `MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, Func<Exception, TResult>, CancellationToken)` | `Task<TResult>` | `success`: `Task`-returning (cancellable); `failure`: synchronous |
| `MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, Func<Exception, TResult>, CancellationToken)` | `ValueTask<TResult>` | `success`: `ValueTask`-returning (cancellable); `failure`: synchronous |
| `MatchAsync<TResult>(Func<T, TResult>, Func<Exception, Task<TResult>>, CancellationToken)` | `Task<TResult>` | `success`: synchronous; `failure`: `Task`-returning |
| `MatchAsync<TResult>(Func<T, TResult>, Func<Exception, ValueTask<TResult>>, CancellationToken)` | `ValueTask<TResult>` | `success`: synchronous; `failure`: `ValueTask`-returning |
| `MatchAsync<TResult>(Func<T, TResult>, Func<Exception, CancellationToken, Task<TResult>>, CancellationToken)` | `Task<TResult>` | `success`: synchronous; `failure`: `Task`-returning (cancellable) |
| `MatchAsync<TResult>(Func<T, TResult>, Func<Exception, CancellationToken, ValueTask<TResult>>, CancellationToken)` | `ValueTask<TResult>` | `success`: synchronous; `failure`: `ValueTask`-returning (cancellable) |
| `MatchAsync<TResult>(Func<T, Task<TResult>>, Func<Exception, Task<TResult>>, CancellationToken)` | `Task<TResult>` | `success`: `Task`-returning; `failure`: `Task`-returning |
| `MatchAsync<TResult>(Func<T, ValueTask<TResult>>, Func<Exception, ValueTask<TResult>>, CancellationToken)` | `ValueTask<TResult>` | `success`: `ValueTask`-returning; `failure`: `ValueTask`-returning |
| `MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, Func<Exception, CancellationToken, Task<TResult>>, CancellationToken)` | `Task<TResult>` | `success`: `Task`-returning (cancellable); `failure`: `Task`-returning (cancellable) |
| `MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, Func<Exception, CancellationToken, ValueTask<TResult>>, CancellationToken)` | `ValueTask<TResult>` | `success`: `ValueTask`-returning (cancellable); `failure`: `ValueTask`-returning (cancellable) |

```csharp
public async Task MatchAsync(Func<T, Task>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
public async ValueTask MatchAsync(Func<T, ValueTask>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
public async Task MatchAsync(Func<T, CancellationToken, Task>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
public async ValueTask MatchAsync(Func<T, CancellationToken, ValueTask>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
public async Task MatchAsync(Action<T>? success = null, Func<Exception, Task>? failure = null, CancellationToken cancellationToken = default)
public async ValueTask MatchAsync(Action<T>? success = null, Func<Exception, ValueTask>? failure = null, CancellationToken cancellationToken = default)
public async Task MatchAsync(Action<T>? success = null, Func<Exception, CancellationToken, Task>? failure = null, CancellationToken cancellationToken = default)
public async ValueTask MatchAsync(Action<T>? success = null, Func<Exception, CancellationToken, ValueTask>? failure = null, CancellationToken cancellationToken = default)
public async Task MatchAsync(Func<T, Task>? success = null, Func<Exception, Task>? failure = null, CancellationToken cancellationToken = default)
public async ValueTask MatchAsync(Func<T, ValueTask>? success = null, Func<Exception, ValueTask>? failure = null, CancellationToken cancellationToken = default)
public async Task MatchAsync(Func<T, CancellationToken, Task>? success = null, Func<Exception, CancellationToken, Task>? failure = null, CancellationToken cancellationToken = default)
public async ValueTask MatchAsync(Func<T, CancellationToken, ValueTask>? success = null, Func<Exception, CancellationToken, ValueTask>? failure = null, CancellationToken cancellationToken = default)
public async Task<TResult> MatchAsync<TResult>(Func<T, Task<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
public async ValueTask<TResult> MatchAsync<TResult>(Func<T, ValueTask<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
public async Task<TResult> MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
public async ValueTask<TResult> MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
public async Task<TResult> MatchAsync<TResult>(Func<T, TResult> success, Func<Exception, Task<TResult>> failure, CancellationToken cancellationToken = default)
public async ValueTask<TResult> MatchAsync<TResult>(Func<T, TResult> success, Func<Exception, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
public async Task<TResult> MatchAsync<TResult>(Func<T, TResult> success, Func<Exception, CancellationToken, Task<TResult>> failure, CancellationToken cancellationToken = default)
public async ValueTask<TResult> MatchAsync<TResult>(Func<T, TResult> success, Func<Exception, CancellationToken, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
public async Task<TResult> MatchAsync<TResult>(Func<T, Task<TResult>> success, Func<Exception, Task<TResult>> failure, CancellationToken cancellationToken = default)
public async ValueTask<TResult> MatchAsync<TResult>(Func<T, ValueTask<TResult>> success, Func<Exception, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
public async Task<TResult> MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>> success, Func<Exception, CancellationToken, Task<TResult>> failure, CancellationToken cancellationToken = default)
public async ValueTask<TResult> MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>> success, Func<Exception, CancellationToken, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

**Parameters**

| Parameter | Description |
| --- | --- |
| `success` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | The token to monitor for cancellation requests. |

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Returns**

- `Task` / `ValueTask` — A `Task` or `ValueTask` (matching the overload) that represents the asynchronous operation.
- `Task<TResult>` / `ValueTask<TResult>` — The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

Every overload that takes a `Task`-returning delegate has a twin that takes the equivalent `ValueTask`-returning delegate and returns `ValueTask` or `ValueTask<…>` instead of `Task` or `Task<…>`. See the overload resolution note under [Remarks](#remarks).

### Select(Action&lt;T&gt;)

```csharp
public Result Select(Action<T> selector)
```

If the current result is not a [`Success<T>`](OnixLabs.Core.Success-T), the captured exception is returned as an untyped [`Failure`](OnixLabs.Core.Failure). Otherwise `selector` is invoked with the value: a [`Success`](OnixLabs.Core.Success) is returned if it completes, or a [`Failure`](OnixLabs.Core.Failure) wrapping any thrown exception.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Action<T>` | The delegate to apply to the value of the current result. |

**Returns** — An untyped [Result](OnixLabs.Core.Result) representing the outcome.

### Select&lt;TResult&gt;(Func&lt;T, TResult&gt;)

```csharp
public Result<TResult> Select<TResult>(Func<T, TResult> selector)
```

If the current result is not a [`Success<T>`](OnixLabs.Core.Success-T), the captured exception is returned as a [`Failure<TResult>`](OnixLabs.Core.Failure-T). Otherwise `selector` is invoked with the value: its return value becomes a [`Success<TResult>`](OnixLabs.Core.Success-T), or any thrown exception becomes a [`Failure<TResult>`](OnixLabs.Core.Failure-T).

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, TResult>` | The value-producing delegate to apply to the value of the current result. |

**Returns** — A `Result<TResult>` representing the outcome.

### SelectAsync Overloads

Asynchronously applies the selector delegate to the underlying value if the current `Result<T>` is successful; otherwise the failure is propagated. Overloads accept `Task`-returning or `ValueTask`-returning selectors, with and without a `CancellationToken` parameter, producing either a `Result` or a `Result<TResult>`. Any exception thrown by the selector is captured as a failure.

| Overload | Returns | Delegates |
| --- | --- | --- |
| `SelectAsync(Func<T, Task>, CancellationToken)` | `Task<Result>` | `selector`: `Task`-returning |
| `SelectAsync(Func<T, ValueTask>, CancellationToken)` | `ValueTask<Result>` | `selector`: `ValueTask`-returning |
| `SelectAsync(Func<T, CancellationToken, Task>, CancellationToken)` | `Task<Result>` | `selector`: `Task`-returning (cancellable) |
| `SelectAsync(Func<T, CancellationToken, ValueTask>, CancellationToken)` | `ValueTask<Result>` | `selector`: `ValueTask`-returning (cancellable) |
| `SelectAsync<TResult>(Func<T, Task<TResult>>, CancellationToken)` | `Task<Result<TResult>>` | `selector`: `Task`-returning |
| `SelectAsync<TResult>(Func<T, ValueTask<TResult>>, CancellationToken)` | `ValueTask<Result<TResult>>` | `selector`: `ValueTask`-returning |
| `SelectAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, CancellationToken)` | `Task<Result<TResult>>` | `selector`: `Task`-returning (cancellable) |
| `SelectAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, CancellationToken)` | `ValueTask<Result<TResult>>` | `selector`: `ValueTask`-returning (cancellable) |

```csharp
public async Task<Result> SelectAsync(Func<T, Task> selector, CancellationToken cancellationToken = default)
public async ValueTask<Result> SelectAsync(Func<T, ValueTask> selector, CancellationToken cancellationToken = default)
public async Task<Result> SelectAsync(Func<T, CancellationToken, Task> selector, CancellationToken cancellationToken = default)
public async ValueTask<Result> SelectAsync(Func<T, CancellationToken, ValueTask> selector, CancellationToken cancellationToken = default)
public async Task<Result<TResult>> SelectAsync<TResult>(Func<T, Task<TResult>> selector, CancellationToken cancellationToken = default)
public async ValueTask<Result<TResult>> SelectAsync<TResult>(Func<T, ValueTask<TResult>> selector, CancellationToken cancellationToken = default)
public async Task<Result<TResult>> SelectAsync<TResult>(Func<T, CancellationToken, Task<TResult>> selector, CancellationToken cancellationToken = default)
public async ValueTask<Result<TResult>> SelectAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>> selector, CancellationToken cancellationToken = default)
```

**Parameters**

| Parameter | Description |
| --- | --- |
| `selector` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | The token to monitor for cancellation requests. |

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Returns**

- `Task<Result>` / `ValueTask<Result>` — [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).
- `Task<Result<TResult>>` / `ValueTask<Result<TResult>>` — [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

Every overload that takes a `Task`-returning delegate has a twin that takes the equivalent `ValueTask`-returning delegate and returns `ValueTask` or `ValueTask<…>` instead of `Task` or `Task<…>`. See the overload resolution note under [Remarks](#remarks).

### SelectMany(Func&lt;T, Result&gt;)

```csharp
public Result SelectMany(Func<T, Result> selector)
```

If the current result is not a [`Success<T>`](OnixLabs.Core.Success-T), the captured exception is returned as an untyped [`Failure`](OnixLabs.Core.Failure). Otherwise `selector` is invoked with the value and its [Result](OnixLabs.Core.Result) is returned; any thrown exception is captured as a [`Failure`](OnixLabs.Core.Failure).

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, Result>` | The `Result`-producing delegate to apply to the value of the current result. |

**Returns** — An untyped [Result](OnixLabs.Core.Result) representing the outcome.

### SelectMany&lt;TResult&gt;(Func&lt;T, Result&lt;TResult&gt;&gt;)

```csharp
public Result<TResult> SelectMany<TResult>(Func<T, Result<TResult>> selector)
```

If the current result is not a [`Success<T>`](OnixLabs.Core.Success-T), the captured exception is returned as a [`Failure<TResult>`](OnixLabs.Core.Failure-T). Otherwise `selector` is invoked with the value and its `Result<TResult>` is returned; any thrown exception is captured as a [`Failure<TResult>`](OnixLabs.Core.Failure-T).

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, Result<TResult>>` | The `Result<TResult>`-producing delegate to apply to the value of the current result. |

**Returns** — A `Result<TResult>` representing the outcome.

### SelectManyAsync Overloads

Asynchronously applies a `Result`-producing selector to the underlying value if the current `Result<T>` is successful, flattening the outcome; otherwise the failure is propagated. Overloads accept `Task`-returning or `ValueTask`-returning selectors, with and without a `CancellationToken` parameter. Any exception thrown by the selector is captured as a failure.

| Overload | Returns | Delegates |
| --- | --- | --- |
| `SelectManyAsync(Func<T, Task<Result>>, CancellationToken)` | `Task<Result>` | `selector`: `Task`-returning |
| `SelectManyAsync(Func<T, ValueTask<Result>>, CancellationToken)` | `ValueTask<Result>` | `selector`: `ValueTask`-returning |
| `SelectManyAsync(Func<T, CancellationToken, Task<Result>>, CancellationToken)` | `Task<Result>` | `selector`: `Task`-returning (cancellable) |
| `SelectManyAsync(Func<T, CancellationToken, ValueTask<Result>>, CancellationToken)` | `ValueTask<Result>` | `selector`: `ValueTask`-returning (cancellable) |
| `SelectManyAsync<TResult>(Func<T, Task<Result<TResult>>>, CancellationToken)` | `Task<Result<TResult>>` | `selector`: `Task`-returning |
| `SelectManyAsync<TResult>(Func<T, ValueTask<Result<TResult>>>, CancellationToken)` | `ValueTask<Result<TResult>>` | `selector`: `ValueTask`-returning |
| `SelectManyAsync<TResult>(Func<T, CancellationToken, Task<Result<TResult>>>, CancellationToken)` | `Task<Result<TResult>>` | `selector`: `Task`-returning (cancellable) |
| `SelectManyAsync<TResult>(Func<T, CancellationToken, ValueTask<Result<TResult>>>, CancellationToken)` | `ValueTask<Result<TResult>>` | `selector`: `ValueTask`-returning (cancellable) |

```csharp
public async Task<Result> SelectManyAsync(Func<T, Task<Result>> selector, CancellationToken cancellationToken = default)
public async ValueTask<Result> SelectManyAsync(Func<T, ValueTask<Result>> selector, CancellationToken cancellationToken = default)
public async Task<Result> SelectManyAsync(Func<T, CancellationToken, Task<Result>> selector, CancellationToken cancellationToken = default)
public async ValueTask<Result> SelectManyAsync(Func<T, CancellationToken, ValueTask<Result>> selector, CancellationToken cancellationToken = default)
public async Task<Result<TResult>> SelectManyAsync<TResult>(Func<T, Task<Result<TResult>>> selector, CancellationToken cancellationToken = default)
public async ValueTask<Result<TResult>> SelectManyAsync<TResult>(Func<T, ValueTask<Result<TResult>>> selector, CancellationToken cancellationToken = default)
public async Task<Result<TResult>> SelectManyAsync<TResult>(Func<T, CancellationToken, Task<Result<TResult>>> selector, CancellationToken cancellationToken = default)
public async ValueTask<Result<TResult>> SelectManyAsync<TResult>(Func<T, CancellationToken, ValueTask<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

**Parameters**

| Parameter | Description |
| --- | --- |
| `selector` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | The token to monitor for cancellation requests. |

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Returns**

- `Task<Result>` / `ValueTask<Result>` — [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).
- `Task<Result<TResult>>` / `ValueTask<Result<TResult>>` — [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

Every overload that takes a `Task`-returning delegate has a twin that takes the equivalent `ValueTask`-returning delegate and returns `ValueTask` or `ValueTask<…>` instead of `Task` or `Task<…>`. See the overload resolution note under [Remarks](#remarks).

### Throw()

```csharp
public void Throw()
```

If the current result is a [`Failure<T>`](OnixLabs.Core.Failure-T), rethrows the captured exception with its original stack trace preserved via `ExceptionDispatchInfo`; otherwise does nothing.

**Exceptions**

| Exception | Condition |
| --- | --- |
| The captured `Exception` | The current result is in a failed state. |

### Equals(Result&lt;T&gt;?)

```csharp
public bool Equals(Result<T>? other)
```

Determines whether the current result equals another, delegating to [`ResultEqualityComparer<T>.Default`](OnixLabs.Core.ResultEqualityComparer#default). Two failures are equal when their exceptions are equal; two successes are equal when their values are equal.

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

Returns a hash code for the current result. A [`Success<T>`](OnixLabs.Core.Success-T) returns the hash code of its value (or `0` when the value is `null`); a [`Failure<T>`](OnixLabs.Core.Failure-T) returns the hash code of its exception.

**Returns** — A 32-bit signed integer hash code.

### ToString()

```csharp
public sealed override string ToString()
```

Returns the string representation of the underlying value (or `string.Empty` when the value is `null`) for a [`Success<T>`](OnixLabs.Core.Success-T), or the message of the captured exception for a [`Failure<T>`](OnixLabs.Core.Failure-T).

**Returns** — `Value.ToString()`/empty string when successful; otherwise `Exception.Message`.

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

Implicitly converts a value of type `T` to a [`Success<T>`](OnixLabs.Core.Success-T).

### implicit operator Result&lt;T&gt;(Exception)

```csharp
public static implicit operator Result<T>(Exception exception)
```

Implicitly converts an `Exception` to a [`Failure<T>`](OnixLabs.Core.Failure-T). This is what allows combinator `catch` blocks to `return exception;` directly.

### explicit operator T(Result&lt;T&gt;)

```csharp
public static explicit operator T(Result<T> value)
```

Extracts the underlying value of the result. Equivalent to [`GetValueOrThrow()`](#getvalueorthrow): rethrows the captured exception (preserving its stack trace) when the result is failed.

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

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [Result](OnixLabs.Core.Result)
- [Success&lt;T&gt;](OnixLabs.Core.Success-T)
- [Failure&lt;T&gt;](OnixLabs.Core.Failure-T)
- [ResultEqualityComparer&lt;T&gt;](OnixLabs.Core.ResultEqualityComparer)
- [Optional](OnixLabs.Core.Optional)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
