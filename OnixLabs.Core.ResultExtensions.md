# ResultExtensions Class

Provides asynchronous, `Task`-aware extension methods over `Task<Result>`, `Task<Result<T>>`, and related failure types, mirroring the synchronous combinator API of [`Result`](OnixLabs.Core.Result) and [`Result<T>`](OnixLabs.Core.Result-T).

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `ResultExtensions` |

## Definition

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class ResultExtensions
```

> **Note**
> `ResultExtensions` is decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, so the class itself is hidden from IntelliSense completion lists. Its extension methods are fully callable; they appear on their receiver types at the call site as normal.

## Remarks

`ResultExtensions` provides two categories of members:

1. **Async combinators** — extension blocks over `Task<Result>` and `Task<Result<T>>` that let you await a task and apply a combinator in a single call, matching the shape of the synchronous instance API. Every combinator in this category accepts a trailing `CancellationToken token = default` parameter.

2. **`Optional`-bridging and failure-conversion helpers** — classic `this`-parameter extension methods on `Result<T>`, `Result<Optional<T>>`, `Task<Result<T>>`, `Task<Result<Optional<T>>>`, `Task<Failure>`, and `Task<Failure<T>>`.

The file uses C# 14 *extension blocks* for the `Task<Result>` and `Task<Result<T>>` receivers. The call-site signatures shown below are as consumed by user code.

## Methods

The methods are grouped by their receiver type.

---

### Extensions on `Task<Result>`

The following methods extend a `Task<Result>` receiver. Each awaits the task (respecting `token`) before delegating to the corresponding synchronous method on [`Result`](OnixLabs.Core.Result).

#### GetExceptionOrDefaultAsync — Task&lt;Result&gt; receiver

| Overload | Returns | Description |
| --- | --- | --- |
| [`GetExceptionOrDefaultAsync(CancellationToken)`](#getexceptionordefaultasync-taskresult-cancellationtoken) | `ValueTask<Exception?>` | Awaits the result and returns the underlying exception, or `null` if successful. |
| [`GetExceptionOrDefaultAsync(Exception, CancellationToken)`](#getexceptionordefaultasync-taskresult-exception-cancellationtoken) | `ValueTask<Exception>` | Awaits the result and returns the underlying exception, or the specified default if successful. |

#### GetExceptionOrThrowAsync — Task&lt;Result&gt; receiver

| Overload | Returns | Description |
| --- | --- | --- |
| [`GetExceptionOrThrowAsync(CancellationToken)`](#getexceptionorthrowasync-taskresult-cancellationtoken) | `ValueTask<Exception>` | Awaits the result and returns the underlying exception, or throws `InvalidOperationException` if successful. |

#### MatchAsync — Task&lt;Result&gt; receiver (void)

| Overload | Returns | Description |
| --- | --- | --- |
| [`MatchAsync(Action?, Action<Exception>?, CancellationToken)`](#matchasync-taskresult-action-actionexception-cancellationtoken) | `Task` | Awaits and executes the matching synchronous delegate. |
| [`MatchAsync(Func<Task>?, Action<Exception>?, CancellationToken)`](#matchasync-taskresult-functask-actionexception-cancellationtoken) | `Task` | Awaits and executes an async success / sync failure delegate. |
| [`MatchAsync(Func<CancellationToken, Task>?, Action<Exception>?, CancellationToken)`](#matchasync-taskresult-action-actionexception-cancellationtoken) | `Task` | Awaits and executes a cancellable async success / sync failure delegate. |
| [`MatchAsync(Action?, Func<Exception, Task>?, CancellationToken)`](#matchasync-taskresult-functask-actionexception-cancellationtoken) | `Task` | Awaits and executes a sync success / async failure delegate. |
| [`MatchAsync(Action?, Func<Exception, CancellationToken, Task>?, CancellationToken)`](#matchasync-taskresult-funccancellationtoken-task-actionexception-cancellationtoken) | `Task` | Awaits and executes a sync success / cancellable async failure delegate. |
| [`MatchAsync(Func<Task>?, Func<Exception, Task>?, CancellationToken)`](#matchasync-taskresult-action-funcexception-task-cancellationtoken) | `Task` | Awaits and executes async success / async failure delegates. |
| [`MatchAsync(Func<CancellationToken, Task>?, Func<Exception, CancellationToken, Task>?, CancellationToken)`](#matchasync-taskresult-action-funcexception-cancellationtoken-task-cancellationtoken) | `Task` | Awaits and executes cancellable async success / cancellable async failure delegates. |

#### MatchAsync&lt;TResult&gt; — Task&lt;Result&gt; receiver (value-returning)

| Overload | Returns | Description |
| --- | --- | --- |
| [`MatchAsync<TResult>(Func<TResult>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresult-taskresult-functresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Awaits and executes sync success / sync failure, returning `TResult`. |
| [`MatchAsync<TResult>(Func<Task<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresult-taskresult-functasktresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Awaits and executes async success / sync failure, returning `TResult`. |
| [`MatchAsync<TResult>(Func<CancellationToken, Task<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresult-taskresult-funccancellationtoken-tasktresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Awaits and executes cancellable async success / sync failure, returning `TResult`. |
| [`MatchAsync<TResult>(Func<TResult>, Func<Exception, Task<TResult>>, CancellationToken)`](#matchasynctresult-taskresult-functresult-funcexception-tasktresult-cancellationtoken) | `Task<TResult>` | Awaits and executes sync success / async failure, returning `TResult`. |
| [`MatchAsync<TResult>(Func<TResult>, Func<Exception, CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresult-taskresult-functresult-funcexception-cancellationtoken-tasktresult-cancellationtoken) | `Task<TResult>` | Awaits and executes sync success / cancellable async failure, returning `TResult`. |
| [`MatchAsync<TResult>(Func<Task<TResult>>, Func<Exception, Task<TResult>>, CancellationToken)`](#matchasynctresult-taskresult-functasktresult-funcexception-tasktresult-cancellationtoken) | `Task<TResult>` | Awaits and executes async success / async failure, returning `TResult`. |
| [`MatchAsync<TResult>(Func<CancellationToken, Task<TResult>>, Func<Exception, CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresult-taskresult-funccancellationtoken-tasktresult-funcexception-cancellationtoken-tasktresult-cancellationtoken) | `Task<TResult>` | Awaits and executes cancellable async success / cancellable async failure, returning `TResult`. |

#### SelectAsync — Task&lt;Result&gt; receiver

| Overload | Returns | Description |
| --- | --- | --- |
| [`SelectAsync(Action, CancellationToken)`](#selectasync-taskresult-action-cancellationtoken) | `Task<Result>` | Awaits and applies a synchronous selector. |
| [`SelectAsync(Func<Task>, CancellationToken)`](#selectasync-taskresult-functask-cancellationtoken) | `Task<Result>` | Awaits and applies an async selector. |
| [`SelectAsync(Func<CancellationToken, Task>, CancellationToken)`](#selectasync-taskresult-action-cancellationtoken) | `Task<Result>` | Awaits and applies a cancellable async selector. |
| [`SelectAsync<TResult>(Func<TResult>, CancellationToken)`](#selectasynctresult-taskresult-functresult-cancellationtoken) | `Task<Result<TResult>>` | Awaits and applies a value-producing synchronous selector. |
| [`SelectAsync<TResult>(Func<Task<TResult>>, CancellationToken)`](#selectasynctresult-taskresult-functasktresult-cancellationtoken) | `Task<Result<TResult>>` | Awaits and applies a value-producing async selector. |
| [`SelectAsync<TResult>(Func<CancellationToken, Task<TResult>>, CancellationToken)`](#selectasynctresult-taskresult-functresult-cancellationtoken) | `Task<Result<TResult>>` | Awaits and applies a value-producing cancellable async selector. |

#### SelectManyAsync — Task&lt;Result&gt; receiver

| Overload | Returns | Description |
| --- | --- | --- |
| [`SelectManyAsync(Func<Result>, CancellationToken)`](#selectmanyasync-taskresult-funcresult-cancellationtoken) | `Task<Result>` | Awaits and applies a `Result`-producing synchronous selector. |
| [`SelectManyAsync(Func<Task<Result>>, CancellationToken)`](#selectmanyasync-taskresult-functaskresult-cancellationtoken) | `Task<Result>` | Awaits and applies a `Result`-producing async selector. |
| [`SelectManyAsync(Func<CancellationToken, Task<Result>>, CancellationToken)`](#selectmanyasync-taskresult-funcresult-cancellationtoken) | `Task<Result>` | Awaits and applies a `Result`-producing cancellable async selector. |
| [`SelectManyAsync<TResult>(Func<Result<TResult>>, CancellationToken)`](#selectmanyasynctresult-taskresult-funcresulttresult-cancellationtoken) | `Task<Result<TResult>>` | Awaits and applies a `Result<TResult>`-producing synchronous selector. |
| [`SelectManyAsync<TResult>(Func<Task<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresult-taskresult-functaskresulttresult-cancellationtoken) | `Task<Result<TResult>>` | Awaits and applies a `Result<TResult>`-producing async selector. |
| [`SelectManyAsync<TResult>(Func<CancellationToken, Task<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresult-taskresult-funcresulttresult-cancellationtoken) | `Task<Result<TResult>>` | Awaits and applies a `Result<TResult>`-producing cancellable async selector. |

#### ThrowAsync — Task&lt;Result&gt; receiver

| Overload | Returns | Description |
| --- | --- | --- |
| [`ThrowAsync(CancellationToken)`](#throwasync-taskresult-cancellationtoken) | `ValueTask` | Awaits the result and rethrows the captured exception if failed; otherwise a no-op. |

---

### Extensions on `Task<Result<T>>`

The following methods extend a `Task<Result<T>>` receiver. Each awaits the task (respecting `token`) before delegating to the corresponding synchronous method on [`Result<T>`](OnixLabs.Core.Result-T).

#### GetExceptionOrDefaultAsync — Task&lt;Result&lt;T&gt;&gt; receiver

| Overload | Returns | Description |
| --- | --- | --- |
| [`GetExceptionOrDefaultAsync(CancellationToken)`](#getexceptionordefaultasync-taskresultt-cancellationtoken) | `ValueTask<Exception?>` | Awaits and returns the underlying exception, or `null` if successful. |
| [`GetExceptionOrDefaultAsync(Exception, CancellationToken)`](#getexceptionordefaultasync-taskresultt-exception-cancellationtoken) | `ValueTask<Exception>` | Awaits and returns the underlying exception, or the specified default if successful. |

#### GetExceptionOrThrowAsync — Task&lt;Result&lt;T&gt;&gt; receiver

| Overload | Returns | Description |
| --- | --- | --- |
| [`GetExceptionOrThrowAsync(CancellationToken)`](#getexceptionorthrowasync-taskresultt-cancellationtoken) | `ValueTask<Exception>` | Awaits and returns the underlying exception, or throws `InvalidOperationException` if successful. |

#### GetValueOrDefaultAsync — Task&lt;Result&lt;T&gt;&gt; receiver

| Overload | Returns | Description |
| --- | --- | --- |
| [`GetValueOrDefaultAsync(CancellationToken)`](#getvalueordefaultasync-cancellationtoken) | `ValueTask<T?>` | Awaits and returns the underlying value, or `default` if failed. |
| [`GetValueOrDefaultAsync(T, CancellationToken)`](#getvalueordefaultasync-t-cancellationtoken) | `ValueTask<T>` | Awaits and returns the underlying value, or the specified default if failed. |

#### GetValueOrThrowAsync — Task&lt;Result&lt;T&gt;&gt; receiver

| Overload | Returns | Description |
| --- | --- | --- |
| [`GetValueOrThrowAsync(CancellationToken)`](#getvalueorthrowasync-cancellationtoken) | `ValueTask<T>` | Awaits and returns the underlying value, or rethrows the captured exception if failed. |

#### MatchAsync — Task&lt;Result&lt;T&gt;&gt; receiver (void)

| Overload | Returns | Description |
| --- | --- | --- |
| [`MatchAsync(Action<T>?, Action<Exception>?, CancellationToken)`](#matchasync-taskresultt-actiont-actionexception-cancellationtoken) | `Task` | Awaits and executes the matching synchronous delegate. |
| [`MatchAsync(Func<T, Task>?, Action<Exception>?, CancellationToken)`](#matchasync-taskresult-functask-funcexception-task-cancellationtoken) | `Task` | Awaits and executes async success / sync failure. |
| [`MatchAsync(Func<T, CancellationToken, Task>?, Action<Exception>?, CancellationToken)`](#matchasync-taskresult-funccancellationtoken-task-funcexception-cancellationtoken-task-cancellationtoken) | `Task` | Awaits and executes cancellable async success / sync failure. |
| [`MatchAsync(Action<T>?, Func<Exception, Task>?, CancellationToken)`](#matchasync-taskresultt-actiont-actionexception-cancellationtoken) | `Task` | Awaits and executes sync success / async failure. |
| [`MatchAsync(Action<T>?, Func<Exception, CancellationToken, Task>?, CancellationToken)`](#matchasync-taskresultt-funct-task-actionexception-cancellationtoken) | `Task` | Awaits and executes sync success / cancellable async failure. |
| [`MatchAsync(Func<T, Task>?, Func<Exception, Task>?, CancellationToken)`](#matchasync-taskresultt-funct-cancellationtoken-task-actionexception-cancellationtoken) | `Task` | Awaits and executes async success / async failure. |
| [`MatchAsync(Func<T, CancellationToken, Task>?, Func<Exception, CancellationToken, Task>?, CancellationToken)`](#matchasync-taskresultt-actiont-funcexception-task-cancellationtoken) | `Task` | Awaits and executes cancellable async success / cancellable async failure. |

#### MatchAsync&lt;TResult&gt; — Task&lt;Result&lt;T&gt;&gt; receiver (value-returning)

| Overload | Returns | Description |
| --- | --- | --- |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresult-taskresultt-funct-tresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Awaits and executes sync success / sync failure, returning `TResult`. |
| [`MatchAsync<TResult>(Func<T, Task<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresult-taskresultt-funct-tasktresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Awaits and executes async success / sync failure, returning `TResult`. |
| [`MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresult-taskresultt-funct-cancellationtoken-tasktresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Awaits and executes cancellable async success / sync failure, returning `TResult`. |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Exception, Task<TResult>>, CancellationToken)`](#matchasynctresult-taskresultt-funct-tresult-funcexception-tasktresult-cancellationtoken) | `Task<TResult>` | Awaits and executes sync success / async failure, returning `TResult`. |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Exception, CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresult-taskresultt-funct-tresult-funcexception-cancellationtoken-tasktresult-cancellationtoken) | `Task<TResult>` | Awaits and executes sync success / cancellable async failure, returning `TResult`. |
| [`MatchAsync<TResult>(Func<T, Task<TResult>>, Func<Exception, Task<TResult>>, CancellationToken)`](#matchasynctresult-taskresultt-funct-tasktresult-funcexception-tasktresult-cancellationtoken) | `Task<TResult>` | Awaits and executes async success / async failure, returning `TResult`. |
| [`MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, Func<Exception, CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresult-taskresultt-funct-cancellationtoken-tasktresult-funcexception-cancellationtoken-tasktresult-cancellationtoken) | `Task<TResult>` | Awaits and executes cancellable async success / cancellable async failure, returning `TResult`. |

#### SelectAsync — Task&lt;Result&lt;T&gt;&gt; receiver

| Overload | Returns | Description |
| --- | --- | --- |
| [`SelectAsync(Action<T>, CancellationToken)`](#selectasync-taskresultt-actiont-cancellationtoken) | `Task<Result>` | Awaits and applies a synchronous selector to the value, returning a `Result`. |
| [`SelectAsync(Func<T, Task>, CancellationToken)`](#selectasync-taskresult-functask-cancellationtoken) | `Task<Result>` | Awaits and applies an async selector to the value, returning a `Result`. |
| [`SelectAsync(Func<T, CancellationToken, Task>, CancellationToken)`](#selectasync-taskresult-funccancellationtoken-task-cancellationtoken) | `Task<Result>` | Awaits and applies a cancellable async selector to the value, returning a `Result`. |
| [`SelectAsync<TResult>(Func<T, TResult>, CancellationToken)`](#selectasynctresult-taskresult-functasktresult-cancellationtoken) | `Task<Result<TResult>>` | Awaits and applies a value-producing synchronous selector. |
| [`SelectAsync<TResult>(Func<T, Task<TResult>>, CancellationToken)`](#selectasynctresult-taskresult-funccancellationtoken-tasktresult-cancellationtoken) | `Task<Result<TResult>>` | Awaits and applies a value-producing async selector. |
| [`SelectAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, CancellationToken)`](#selectasynctresult-taskresultt-funct-tresult-cancellationtoken) | `Task<Result<TResult>>` | Awaits and applies a value-producing cancellable async selector. |

#### SelectManyAsync — Task&lt;Result&lt;T&gt;&gt; receiver

| Overload | Returns | Description |
| --- | --- | --- |
| [`SelectManyAsync(Func<T, Result>, CancellationToken)`](#selectmanyasync-taskresult-functaskresult-cancellationtoken) | `Task<Result>` | Awaits and applies a `Result`-producing synchronous selector. |
| [`SelectManyAsync(Func<T, Task<Result>>, CancellationToken)`](#selectmanyasync-taskresult-funccancellationtoken-taskresult-cancellationtoken) | `Task<Result>` | Awaits and applies a `Result`-producing async selector. |
| [`SelectManyAsync(Func<T, CancellationToken, Task<Result>>, CancellationToken)`](#selectmanyasync-taskresultt-funct-result-cancellationtoken) | `Task<Result>` | Awaits and applies a `Result`-producing cancellable async selector. |
| [`SelectManyAsync<TResult>(Func<T, Result<TResult>>, CancellationToken)`](#selectmanyasynctresult-taskresult-functaskresulttresult-cancellationtoken) | `Task<Result<TResult>>` | Awaits and applies a `Result<TResult>`-producing synchronous selector. |
| [`SelectManyAsync<TResult>(Func<T, Task<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresult-taskresult-funccancellationtoken-taskresulttresult-cancellationtoken) | `Task<Result<TResult>>` | Awaits and applies a `Result<TResult>`-producing async selector. |
| [`SelectManyAsync<TResult>(Func<T, CancellationToken, Task<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresult-taskresultt-funct-resulttresult-cancellationtoken) | `Task<Result<TResult>>` | Awaits and applies a `Result<TResult>`-producing cancellable async selector. |

#### ThrowAsync — Task&lt;Result&lt;T&gt;&gt; receiver

| Overload | Returns | Description |
| --- | --- | --- |
| [`ThrowAsync(CancellationToken)`](#throwasync-taskresultt-cancellationtoken) | `ValueTask` | Awaits the result and rethrows the captured exception if failed; otherwise a no-op. |

---

### Optional-bridging extensions

| Method | Receiver | Returns | Constraint | Description |
| --- | --- | --- | --- | --- |
| [`GetValueOrNone<T>()`](#getvalueornone-resultt) | `Result<T>` | `Optional<T>` | `T : notnull` | Returns the value as an [`Optional<T>`](OnixLabs.Core.Optional), or `None` if failed. |
| [`GetValueOrNone<T>()`](#getvalueornone-resultoptionalt) | `Result<Optional<T>>` | `Optional<T>` | `T : notnull` | Returns the inner [`Optional<T>`](OnixLabs.Core.Optional), or `None` if failed. |
| [`GetValueOrNoneAsync<T>(CancellationToken)`](#getvalueornoneasync-taskresultt-cancellationtoken) | `Task<Result<T>>` | `ValueTask<Optional<T>>` | `T : notnull` | Awaits and returns the value as an [`Optional<T>`](OnixLabs.Core.Optional), or `None` if failed. |
| [`GetValueOrNoneAsync<T>(CancellationToken)`](#getvalueornoneasync-taskresultoptionalt-cancellationtoken) | `Task<Result<Optional<T>>>` | `ValueTask<Optional<T>>` | `T : notnull` | Awaits and returns the inner [`Optional<T>`](OnixLabs.Core.Optional), or `None` if failed. |
| [`GetOptionalValueOrThrow<T>()`](#getoptionalvalueorthrow) | `Result<Optional<T>>` | `T` | `T : notnull` | Gets the inner value, or throws if failed or `None`. |
| [`GetOptionalValueOrThrowAsync<T>(CancellationToken)`](#getoptionalvalueorthrowasync-cancellationtoken) | `Task<Result<Optional<T>>>` | `ValueTask<T>` | `T : notnull` | Awaits and gets the inner value, or throws if failed or `None`. |
| [`GetOptionalValueOrDefault<T>(T)`](#getoptionalvalueordefault-t) | `Result<Optional<T>>` | `T` | `T : notnull` | Gets the inner value, or the specified default if failed or `None`. |
| [`GetOptionalValueOrDefaultAsync<T>(T, CancellationToken)`](#getoptionalvalueordefaultasync-t-cancellationtoken) | `Task<Result<Optional<T>>>` | `ValueTask<T>` | `T : notnull` | Awaits and gets the inner value, or the specified default if failed or `None`. |

---

### Failure-conversion extensions

| Method | Receiver | Returns | Description |
| --- | --- | --- | --- |
| [`ToTypedResultAsync<TResult>(CancellationToken)`](#totypedresultasync-taskfailure-cancellationtoken) | `Task<Failure>` | `ValueTask<Failure<TResult>>` | Awaits a `Task<Failure>` and promotes it to a `Failure<TResult>`. |
| [`ToTypedResultAsync<T, TResult>(CancellationToken)`](#totypedresultasync-taskfailuret-cancellationtoken) | `Task<Failure<T>>` | `ValueTask<Failure<TResult>>` | Awaits a `Task<Failure<T>>` and re-types it to a `Failure<TResult>`. |
| [`ToUntypedResultAsync<T>(CancellationToken)`](#tountypedresultasync-cancellationtoken) | `Task<Failure<T>>` | `ValueTask<Failure>` | Awaits a `Task<Failure<T>>` and converts it to a non-generic [`Failure`](OnixLabs.Core.Failure). |

---

## Method Details

### GetExceptionOrDefaultAsync (Task&lt;Result&gt;, CancellationToken)

```csharp
public async ValueTask<Exception?> GetExceptionOrDefaultAsync(CancellationToken token = default)
```

Awaits the `Task<Result>` and returns the underlying exception if the result is a [`Failure`](OnixLabs.Core.Failure); otherwise `null`.

| Parameter | Type | Description |
| --- | --- | --- |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The captured `Exception`, or `null` when successful.

---

### GetExceptionOrDefaultAsync (Task&lt;Result&gt;, Exception, CancellationToken)

```csharp
public async ValueTask<Exception> GetExceptionOrDefaultAsync(Exception defaultException, CancellationToken token = default)
```

Awaits the `Task<Result>` and returns the underlying exception if the result is a [`Failure`](OnixLabs.Core.Failure); otherwise `defaultException`.

| Parameter | Type | Description |
| --- | --- | --- |
| `defaultException` | `Exception` | The default exception to return when the result is successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The captured `Exception`, or `defaultException` when successful.

---

### GetExceptionOrThrowAsync (Task&lt;Result&gt;, CancellationToken)

```csharp
public async ValueTask<Exception> GetExceptionOrThrowAsync(CancellationToken token = default)
```

Awaits the `Task<Result>` and returns the underlying exception if the result is a [`Failure`](OnixLabs.Core.Failure); otherwise throws.

| Parameter | Type | Description |
| --- | --- | --- |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The captured `Exception`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `InvalidOperationException` | The result is in a success state. |

---

### MatchAsync (Task&lt;Result&gt;, Action?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public async Task MatchAsync(Action? success = null, Action<Exception>? failure = null, CancellationToken token = default)
```

Awaits the `Task<Result>` and executes the delegate that matches the current state. Both delegates are optional.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Action?` | The delegate to execute when successful. |
| `failure` | `Action<Exception>?` | The delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

---

### MatchAsync (Task&lt;Result&gt;, Func&lt;Task&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public async Task MatchAsync(Func<Task>? success = null, Action<Exception>? failure = null, CancellationToken token = default)
```

Awaits the `Task<Result>` and executes an asynchronous success delegate or a synchronous failure delegate.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<Task>?` | The async delegate to execute when successful. |
| `failure` | `Action<Exception>?` | The delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

---

### MatchAsync (Task&lt;Result&gt;, Func&lt;CancellationToken, Task&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public async Task MatchAsync(Func<CancellationToken, Task>? success = null, Action<Exception>? failure = null, CancellationToken token = default)
```

Awaits the `Task<Result>` and executes a cancellable asynchronous success delegate or a synchronous failure delegate.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<CancellationToken, Task>?` | The cancellable async delegate to execute when successful. |
| `failure` | `Action<Exception>?` | The delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

---

### MatchAsync (Task&lt;Result&gt;, Action?, Func&lt;Exception, Task&gt;?, CancellationToken)

```csharp
public async Task MatchAsync(Action? success = null, Func<Exception, Task>? failure = null, CancellationToken token = default)
```

Awaits the `Task<Result>` and executes a synchronous success delegate or an asynchronous failure delegate.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Action?` | The delegate to execute when successful. |
| `failure` | `Func<Exception, Task>?` | The async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

---

### MatchAsync (Task&lt;Result&gt;, Action?, Func&lt;Exception, CancellationToken, Task&gt;?, CancellationToken)

```csharp
public async Task MatchAsync(Action? success = null, Func<Exception, CancellationToken, Task>? failure = null, CancellationToken token = default)
```

Awaits the `Task<Result>` and executes a synchronous success delegate or a cancellable asynchronous failure delegate.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Action?` | The delegate to execute when successful. |
| `failure` | `Func<Exception, CancellationToken, Task>?` | The cancellable async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

---

### MatchAsync (Task&lt;Result&gt;, Func&lt;Task&gt;?, Func&lt;Exception, Task&gt;?, CancellationToken)

```csharp
public async Task MatchAsync(Func<Task>? success = null, Func<Exception, Task>? failure = null, CancellationToken token = default)
```

Awaits the `Task<Result>` and executes asynchronous success and failure delegates.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<Task>?` | The async delegate to execute when successful. |
| `failure` | `Func<Exception, Task>?` | The async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

---

### MatchAsync (Task&lt;Result&gt;, Func&lt;CancellationToken, Task&gt;?, Func&lt;Exception, CancellationToken, Task&gt;?, CancellationToken)

```csharp
public async Task MatchAsync(Func<CancellationToken, Task>? success = null, Func<Exception, CancellationToken, Task>? failure = null, CancellationToken token = default)
```

Awaits the `Task<Result>` and executes cancellable asynchronous success and failure delegates.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<CancellationToken, Task>?` | The cancellable async delegate to execute when successful. |
| `failure` | `Func<Exception, CancellationToken, Task>?` | The cancellable async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

---

### MatchAsync&lt;TResult&gt; (Task&lt;Result&gt;, Func&lt;TResult&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public async Task<TResult> MatchAsync<TResult>(Func<TResult> success, Func<Exception, TResult> failure, CancellationToken token = default)
```

Awaits the `Task<Result>` and executes the matching synchronous delegate, returning its result.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<TResult>` | The delegate to execute when successful. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The result of `success` when successful; otherwise the result of `failure`.

---

### MatchAsync&lt;TResult&gt; (Task&lt;Result&gt;, Func&lt;Task&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public async Task<TResult> MatchAsync<TResult>(Func<Task<TResult>> success, Func<Exception, TResult> failure, CancellationToken token = default)
```

Awaits the `Task<Result>` and executes an async success delegate or a synchronous failure delegate, returning `TResult`.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<Task<TResult>>` | The async delegate to execute when successful. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The result of `success` when successful; otherwise the result of `failure`.

---

### MatchAsync&lt;TResult&gt; (Task&lt;Result&gt;, Func&lt;CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public async Task<TResult> MatchAsync<TResult>(Func<CancellationToken, Task<TResult>> success, Func<Exception, TResult> failure, CancellationToken token = default)
```

Awaits the `Task<Result>` and executes a cancellable async success delegate or a synchronous failure delegate, returning `TResult`.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<CancellationToken, Task<TResult>>` | The cancellable async delegate to execute when successful. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The result of `success` when successful; otherwise the result of `failure`.

---

### MatchAsync&lt;TResult&gt; (Task&lt;Result&gt;, Func&lt;TResult&gt;, Func&lt;Exception, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public async Task<TResult> MatchAsync<TResult>(Func<TResult> success, Func<Exception, Task<TResult>> failure, CancellationToken token = default)
```

Awaits the `Task<Result>` and executes a synchronous success delegate or an async failure delegate, returning `TResult`.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<TResult>` | The delegate to execute when successful. |
| `failure` | `Func<Exception, Task<TResult>>` | The async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The result of `success` when successful; otherwise the result of `failure`.

---

### MatchAsync&lt;TResult&gt; (Task&lt;Result&gt;, Func&lt;TResult&gt;, Func&lt;Exception, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public async Task<TResult> MatchAsync<TResult>(Func<TResult> success, Func<Exception, CancellationToken, Task<TResult>> failure, CancellationToken token = default)
```

Awaits the `Task<Result>` and executes a synchronous success delegate or a cancellable async failure delegate, returning `TResult`.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<TResult>` | The delegate to execute when successful. |
| `failure` | `Func<Exception, CancellationToken, Task<TResult>>` | The cancellable async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The result of `success` when successful; otherwise the result of `failure`.

---

### MatchAsync&lt;TResult&gt; (Task&lt;Result&gt;, Func&lt;Task&lt;TResult&gt;&gt;, Func&lt;Exception, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public async Task<TResult> MatchAsync<TResult>(Func<Task<TResult>> success, Func<Exception, Task<TResult>> failure, CancellationToken token = default)
```

Awaits the `Task<Result>` and executes async success and failure delegates, returning `TResult`.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<Task<TResult>>` | The async delegate to execute when successful. |
| `failure` | `Func<Exception, Task<TResult>>` | The async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The result of `success` when successful; otherwise the result of `failure`.

---

### MatchAsync&lt;TResult&gt; (Task&lt;Result&gt;, Func&lt;CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;Exception, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public async Task<TResult> MatchAsync<TResult>(Func<CancellationToken, Task<TResult>> success, Func<Exception, CancellationToken, Task<TResult>> failure, CancellationToken token = default)
```

Awaits the `Task<Result>` and executes cancellable async success and failure delegates, returning `TResult`.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<CancellationToken, Task<TResult>>` | The cancellable async delegate to execute when successful. |
| `failure` | `Func<Exception, CancellationToken, Task<TResult>>` | The cancellable async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The result of `success` when successful; otherwise the result of `failure`.

---

### SelectAsync (Task&lt;Result&gt;, Action, CancellationToken)

```csharp
public async Task<Result> SelectAsync(Action selector, CancellationToken token = default)
```

Awaits the `Task<Result>` and applies the synchronous selector if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Action` | The delegate to apply when the result is successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A [`Success`](OnixLabs.Core.Success) if currently successful and `selector` completes; otherwise a [`Failure`](OnixLabs.Core.Failure).

---

### SelectAsync (Task&lt;Result&gt;, Func&lt;Task&gt;, CancellationToken)

```csharp
public async Task<Result> SelectAsync(Func<Task> selector, CancellationToken token = default)
```

Awaits the `Task<Result>` and applies the asynchronous selector if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<Task>` | The async delegate to apply when the result is successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A [`Success`](OnixLabs.Core.Success) if currently successful and `selector` completes; otherwise a [`Failure`](OnixLabs.Core.Failure).

---

### SelectAsync (Task&lt;Result&gt;, Func&lt;CancellationToken, Task&gt;, CancellationToken)

```csharp
public async Task<Result> SelectAsync(Func<CancellationToken, Task> selector, CancellationToken token = default)
```

Awaits the `Task<Result>` and applies the cancellable asynchronous selector if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<CancellationToken, Task>` | The cancellable async delegate to apply when the result is successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A [`Success`](OnixLabs.Core.Success) if currently successful and `selector` completes; otherwise a [`Failure`](OnixLabs.Core.Failure).

---

### SelectAsync&lt;TResult&gt; (Task&lt;Result&gt;, Func&lt;TResult&gt;, CancellationToken)

```csharp
public async Task<Result<TResult>> SelectAsync<TResult>(Func<TResult> selector, CancellationToken token = default)
```

Awaits the `Task<Result>` and applies the synchronous value-producing selector if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<TResult>` | The value-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A `Result<TResult>` representing the outcome.

---

### SelectAsync&lt;TResult&gt; (Task&lt;Result&gt;, Func&lt;Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public async Task<Result<TResult>> SelectAsync<TResult>(Func<Task<TResult>> selector, CancellationToken token = default)
```

Awaits the `Task<Result>` and applies the asynchronous value-producing selector if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<Task<TResult>>` | The async value-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A `Result<TResult>` representing the outcome.

---

### SelectAsync&lt;TResult&gt; (Task&lt;Result&gt;, Func&lt;CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public async Task<Result<TResult>> SelectAsync<TResult>(Func<CancellationToken, Task<TResult>> selector, CancellationToken token = default)
```

Awaits the `Task<Result>` and applies the cancellable asynchronous value-producing selector if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<CancellationToken, Task<TResult>>` | The cancellable async value-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A `Result<TResult>` representing the outcome.

---

### SelectManyAsync (Task&lt;Result&gt;, Func&lt;Result&gt;, CancellationToken)

```csharp
public async Task<Result> SelectManyAsync(Func<Result> selector, CancellationToken token = default)
```

Awaits the `Task<Result>` and applies the synchronous `Result`-producing selector if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<Result>` | The `Result`-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The `Result` produced by `selector`, the original failure, or a [`Failure`](OnixLabs.Core.Failure) wrapping a thrown exception.

---

### SelectManyAsync (Task&lt;Result&gt;, Func&lt;Task&lt;Result&gt;&gt;, CancellationToken)

```csharp
public async Task<Result> SelectManyAsync(Func<Task<Result>> selector, CancellationToken token = default)
```

Awaits the `Task<Result>` and applies the async `Result`-producing selector if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<Task<Result>>` | The async `Result`-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The `Result` produced by `selector`, the original failure, or a [`Failure`](OnixLabs.Core.Failure) wrapping a thrown exception.

---

### SelectManyAsync (Task&lt;Result&gt;, Func&lt;CancellationToken, Task&lt;Result&gt;&gt;, CancellationToken)

```csharp
public async Task<Result> SelectManyAsync(Func<CancellationToken, Task<Result>> selector, CancellationToken token = default)
```

Awaits the `Task<Result>` and applies the cancellable async `Result`-producing selector if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<CancellationToken, Task<Result>>` | The cancellable async `Result`-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The `Result` produced by `selector`, the original failure, or a [`Failure`](OnixLabs.Core.Failure) wrapping a thrown exception.

---

### SelectManyAsync&lt;TResult&gt; (Task&lt;Result&gt;, Func&lt;Result&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public async Task<Result<TResult>> SelectManyAsync<TResult>(Func<Result<TResult>> selector, CancellationToken token = default)
```

Awaits the `Task<Result>` and applies the synchronous `Result<TResult>`-producing selector if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<Result<TResult>>` | The `Result<TResult>`-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A `Result<TResult>` representing the outcome.

---

### SelectManyAsync&lt;TResult&gt; (Task&lt;Result&gt;, Func&lt;Task&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public async Task<Result<TResult>> SelectManyAsync<TResult>(Func<Task<Result<TResult>>> selector, CancellationToken token = default)
```

Awaits the `Task<Result>` and applies the async `Result<TResult>`-producing selector if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<Task<Result<TResult>>>` | The async `Result<TResult>`-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A `Result<TResult>` representing the outcome.

---

### SelectManyAsync&lt;TResult&gt; (Task&lt;Result&gt;, Func&lt;CancellationToken, Task&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public async Task<Result<TResult>> SelectManyAsync<TResult>(Func<CancellationToken, Task<Result<TResult>>> selector, CancellationToken token = default)
```

Awaits the `Task<Result>` and applies the cancellable async `Result<TResult>`-producing selector if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<CancellationToken, Task<Result<TResult>>>` | The cancellable async `Result<TResult>`-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A `Result<TResult>` representing the outcome.

---

### ThrowAsync (Task&lt;Result&gt;, CancellationToken)

```csharp
public async ValueTask ThrowAsync(CancellationToken token = default)
```

Awaits the `Task<Result>` and rethrows the captured exception if the result is a [`Failure`](OnixLabs.Core.Failure); otherwise a no-op. The original stack trace is preserved via `ExceptionDispatchInfo`.

| Parameter | Type | Description |
| --- | --- | --- |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Exceptions**

| Exception | Condition |
| --- | --- |
| The captured `Exception` | The result is in a failed state. |

---

### GetExceptionOrDefaultAsync (Task&lt;Result&lt;T&gt;&gt;, CancellationToken)

```csharp
public async ValueTask<Exception?> GetExceptionOrDefaultAsync(CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and returns the underlying exception if the result is a [`Failure<T>`](OnixLabs.Core.Failure-T); otherwise `null`.

| Parameter | Type | Description |
| --- | --- | --- |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The captured `Exception`, or `null` when successful.

---

### GetExceptionOrDefaultAsync (Task&lt;Result&lt;T&gt;&gt;, Exception, CancellationToken)

```csharp
public async ValueTask<Exception> GetExceptionOrDefaultAsync(Exception defaultException, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and returns the underlying exception if failed; otherwise `defaultException`.

| Parameter | Type | Description |
| --- | --- | --- |
| `defaultException` | `Exception` | The default exception to return when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The captured `Exception`, or `defaultException` when successful.

---

### GetExceptionOrThrowAsync (Task&lt;Result&lt;T&gt;&gt;, CancellationToken)

```csharp
public async ValueTask<Exception> GetExceptionOrThrowAsync(CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and returns the underlying exception if failed; otherwise throws.

| Parameter | Type | Description |
| --- | --- | --- |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The captured `Exception`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `InvalidOperationException` | The result is in a success state. |

---

### GetValueOrDefaultAsync (CancellationToken)

```csharp
public async ValueTask<T?> GetValueOrDefaultAsync(CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and returns the underlying value if the result is a [`Success<T>`](OnixLabs.Core.Success-T); otherwise `default(T)`.

| Parameter | Type | Description |
| --- | --- | --- |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The underlying value, or `default(T)` when failed.

---

### GetValueOrDefaultAsync (T, CancellationToken)

```csharp
public async ValueTask<T> GetValueOrDefaultAsync(T defaultValue, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and returns the underlying value if successful; otherwise `defaultValue`.

| Parameter | Type | Description |
| --- | --- | --- |
| `defaultValue` | `T` | The default value to return when the result is failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The underlying value, or `defaultValue` when failed.

---

### GetValueOrThrowAsync (CancellationToken)

```csharp
public async ValueTask<T> GetValueOrThrowAsync(CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and returns the underlying value if successful; otherwise rethrows the captured exception, preserving its original stack trace.

| Parameter | Type | Description |
| --- | --- | --- |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The underlying value.

**Exceptions**

| Exception | Condition |
| --- | --- |
| The captured `Exception` | The result is in a failed state. |

---

### MatchAsync (Task&lt;Result&lt;T&gt;&gt;, Action&lt;T&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public async Task MatchAsync(Action<T>? success = null, Action<Exception>? failure = null, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and executes the matching synchronous delegate.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Action<T>?` | The delegate to execute when successful (receives the value). |
| `failure` | `Action<Exception>?` | The delegate to execute when failed (receives the exception). |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

---

### MatchAsync (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, Task&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public async Task MatchAsync(Func<T, Task>? success = null, Action<Exception>? failure = null, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and executes an async success delegate or a synchronous failure delegate.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<T, Task>?` | The async delegate to execute when successful. |
| `failure` | `Action<Exception>?` | The delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

---

### MatchAsync (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, CancellationToken, Task&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public async Task MatchAsync(Func<T, CancellationToken, Task>? success = null, Action<Exception>? failure = null, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and executes a cancellable async success delegate or a synchronous failure delegate.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<T, CancellationToken, Task>?` | The cancellable async delegate to execute when successful. |
| `failure` | `Action<Exception>?` | The delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

---

### MatchAsync (Task&lt;Result&lt;T&gt;&gt;, Action&lt;T&gt;?, Func&lt;Exception, Task&gt;?, CancellationToken)

```csharp
public async Task MatchAsync(Action<T>? success = null, Func<Exception, Task>? failure = null, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and executes a synchronous success delegate or an async failure delegate.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Action<T>?` | The delegate to execute when successful. |
| `failure` | `Func<Exception, Task>?` | The async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

---

### MatchAsync (Task&lt;Result&lt;T&gt;&gt;, Action&lt;T&gt;?, Func&lt;Exception, CancellationToken, Task&gt;?, CancellationToken)

```csharp
public async Task MatchAsync(Action<T>? success = null, Func<Exception, CancellationToken, Task>? failure = null, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and executes a synchronous success delegate or a cancellable async failure delegate.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Action<T>?` | The delegate to execute when successful. |
| `failure` | `Func<Exception, CancellationToken, Task>?` | The cancellable async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

---

### MatchAsync (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, Task&gt;?, Func&lt;Exception, Task&gt;?, CancellationToken)

```csharp
public async Task MatchAsync(Func<T, Task>? success = null, Func<Exception, Task>? failure = null, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and executes async success and failure delegates.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<T, Task>?` | The async delegate to execute when successful. |
| `failure` | `Func<Exception, Task>?` | The async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

---

### MatchAsync (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, CancellationToken, Task&gt;?, Func&lt;Exception, CancellationToken, Task&gt;?, CancellationToken)

```csharp
public async Task MatchAsync(Func<T, CancellationToken, Task>? success = null, Func<Exception, CancellationToken, Task>? failure = null, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and executes cancellable async success and failure delegates.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<T, CancellationToken, Task>?` | The cancellable async delegate to execute when successful. |
| `failure` | `Func<Exception, CancellationToken, Task>?` | The cancellable async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

---

### MatchAsync&lt;TResult&gt; (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, TResult&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public async Task<TResult> MatchAsync<TResult>(Func<T, TResult> success, Func<Exception, TResult> failure, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and executes the matching synchronous delegate, returning `TResult`.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<T, TResult>` | The delegate to execute when successful (receives the value). |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when failed (receives the exception). |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The result of `success` applied to the value when successful; otherwise the result of `failure`.

---

### MatchAsync&lt;TResult&gt; (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, Task&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public async Task<TResult> MatchAsync<TResult>(Func<T, Task<TResult>> success, Func<Exception, TResult> failure, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and executes an async success delegate or a synchronous failure delegate, returning `TResult`.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<T, Task<TResult>>` | The async delegate to execute when successful. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The result of `success` when successful; otherwise the result of `failure`.

---

### MatchAsync&lt;TResult&gt; (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public async Task<TResult> MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>> success, Func<Exception, TResult> failure, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and executes a cancellable async success delegate or a synchronous failure delegate, returning `TResult`.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<T, CancellationToken, Task<TResult>>` | The cancellable async delegate to execute when successful. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The result of `success` when successful; otherwise the result of `failure`.

---

### MatchAsync&lt;TResult&gt; (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, TResult&gt;, Func&lt;Exception, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public async Task<TResult> MatchAsync<TResult>(Func<T, TResult> success, Func<Exception, Task<TResult>> failure, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and executes a synchronous success delegate or an async failure delegate, returning `TResult`.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<T, TResult>` | The delegate to execute when successful. |
| `failure` | `Func<Exception, Task<TResult>>` | The async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The result of `success` when successful; otherwise the result of `failure`.

---

### MatchAsync&lt;TResult&gt; (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, TResult&gt;, Func&lt;Exception, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public async Task<TResult> MatchAsync<TResult>(Func<T, TResult> success, Func<Exception, CancellationToken, Task<TResult>> failure, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and executes a synchronous success delegate or a cancellable async failure delegate, returning `TResult`.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<T, TResult>` | The delegate to execute when successful. |
| `failure` | `Func<Exception, CancellationToken, Task<TResult>>` | The cancellable async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The result of `success` when successful; otherwise the result of `failure`.

---

### MatchAsync&lt;TResult&gt; (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, Task&lt;TResult&gt;&gt;, Func&lt;Exception, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public async Task<TResult> MatchAsync<TResult>(Func<T, Task<TResult>> success, Func<Exception, Task<TResult>> failure, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and executes async success and failure delegates, returning `TResult`.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<T, Task<TResult>>` | The async delegate to execute when successful. |
| `failure` | `Func<Exception, Task<TResult>>` | The async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The result of `success` when successful; otherwise the result of `failure`.

---

### MatchAsync&lt;TResult&gt; (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;Exception, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public async Task<TResult> MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>> success, Func<Exception, CancellationToken, Task<TResult>> failure, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and executes cancellable async success and failure delegates, returning `TResult`.

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `Func<T, CancellationToken, Task<TResult>>` | The cancellable async delegate to execute when successful. |
| `failure` | `Func<Exception, CancellationToken, Task<TResult>>` | The cancellable async delegate to execute when failed. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The result of `success` when successful; otherwise the result of `failure`.

---

### SelectAsync (Task&lt;Result&lt;T&gt;&gt;, Action&lt;T&gt;, CancellationToken)

```csharp
public async Task<Result> SelectAsync(Action<T> selector, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and applies the synchronous selector to the value if successful, returning an untyped `Result`.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Action<T>` | The delegate to apply to the value when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A [`Success`](OnixLabs.Core.Success) if currently successful and `selector` completes; otherwise a [`Failure`](OnixLabs.Core.Failure).

---

### SelectAsync (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, Task&gt;, CancellationToken)

```csharp
public async Task<Result> SelectAsync(Func<T, Task> selector, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and applies the async selector to the value if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, Task>` | The async delegate to apply to the value when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A [`Success`](OnixLabs.Core.Success) if currently successful and `selector` completes; otherwise a [`Failure`](OnixLabs.Core.Failure).

---

### SelectAsync (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, CancellationToken, Task&gt;, CancellationToken)

```csharp
public async Task<Result> SelectAsync(Func<T, CancellationToken, Task> selector, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and applies the cancellable async selector to the value if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, CancellationToken, Task>` | The cancellable async delegate to apply to the value when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A [`Success`](OnixLabs.Core.Success) if currently successful and `selector` completes; otherwise a [`Failure`](OnixLabs.Core.Failure).

---

### SelectAsync&lt;TResult&gt; (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, TResult&gt;, CancellationToken)

```csharp
public async Task<Result<TResult>> SelectAsync<TResult>(Func<T, TResult> selector, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and applies the synchronous value-producing selector to the value if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, TResult>` | The value-producing delegate to apply to the value when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A `Result<TResult>` representing the outcome.

---

### SelectAsync&lt;TResult&gt; (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public async Task<Result<TResult>> SelectAsync<TResult>(Func<T, Task<TResult>> selector, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and applies the async value-producing selector to the value if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, Task<TResult>>` | The async value-producing delegate to apply to the value when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A `Result<TResult>` representing the outcome.

---

### SelectAsync&lt;TResult&gt; (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public async Task<Result<TResult>> SelectAsync<TResult>(Func<T, CancellationToken, Task<TResult>> selector, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and applies the cancellable async value-producing selector to the value if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, CancellationToken, Task<TResult>>` | The cancellable async value-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A `Result<TResult>` representing the outcome.

---

### SelectManyAsync (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, Result&gt;, CancellationToken)

```csharp
public async Task<Result> SelectManyAsync(Func<T, Result> selector, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and applies the synchronous `Result`-producing selector to the value if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, Result>` | The `Result`-producing delegate to apply to the value when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — An untyped [Result](OnixLabs.Core.Result) representing the outcome.

---

### SelectManyAsync (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, Task&lt;Result&gt;&gt;, CancellationToken)

```csharp
public async Task<Result> SelectManyAsync(Func<T, Task<Result>> selector, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and applies the async `Result`-producing selector to the value if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, Task<Result>>` | The async `Result`-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — An untyped [Result](OnixLabs.Core.Result) representing the outcome.

---

### SelectManyAsync (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, CancellationToken, Task&lt;Result&gt;&gt;, CancellationToken)

```csharp
public async Task<Result> SelectManyAsync(Func<T, CancellationToken, Task<Result>> selector, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and applies the cancellable async `Result`-producing selector to the value if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, CancellationToken, Task<Result>>` | The cancellable async `Result`-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — An untyped [Result](OnixLabs.Core.Result) representing the outcome.

---

### SelectManyAsync&lt;TResult&gt; (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, Result&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public async Task<Result<TResult>> SelectManyAsync<TResult>(Func<T, Result<TResult>> selector, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and applies the synchronous `Result<TResult>`-producing selector to the value if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, Result<TResult>>` | The `Result<TResult>`-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A `Result<TResult>` representing the outcome.

---

### SelectManyAsync&lt;TResult&gt; (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, Task&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public async Task<Result<TResult>> SelectManyAsync<TResult>(Func<T, Task<Result<TResult>>> selector, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and applies the async `Result<TResult>`-producing selector to the value if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, Task<Result<TResult>>>` | The async `Result<TResult>`-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A `Result<TResult>` representing the outcome.

---

### SelectManyAsync&lt;TResult&gt; (Task&lt;Result&lt;T&gt;&gt;, Func&lt;T, CancellationToken, Task&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public async Task<Result<TResult>> SelectManyAsync<TResult>(Func<T, CancellationToken, Task<Result<TResult>>> selector, CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and applies the cancellable async `Result<TResult>`-producing selector to the value if successful.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, CancellationToken, Task<Result<TResult>>>` | The cancellable async `Result<TResult>`-producing delegate to apply when successful. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A `Result<TResult>` representing the outcome.

---

### ThrowAsync (Task&lt;Result&lt;T&gt;&gt;, CancellationToken)

```csharp
public async ValueTask ThrowAsync(CancellationToken token = default)
```

Awaits the `Task<Result<T>>` and rethrows the captured exception if the result is a [`Failure<T>`](OnixLabs.Core.Failure-T); otherwise a no-op.

| Parameter | Type | Description |
| --- | --- | --- |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Exceptions**

| Exception | Condition |
| --- | --- |
| The captured `Exception` | The result is in a failed state. |

---

### GetValueOrNone (Result&lt;T&gt;)

```csharp
public static Optional<T> GetValueOrNone<T>(this Result<T> result) where T : notnull
```

Gets the underlying value of the specified `Result<T>` as an [`Optional<T>`](OnixLabs.Core.Optional), or [`Optional<T>.None`](OnixLabs.Core.Optional#none) if the result is a [`Failure<T>`](OnixLabs.Core.Failure-T).

| Parameter | Type | Description |
| --- | --- | --- |
| `result` | `Result<T>` | The result from which to obtain the optional value. |

**Returns** — `Some(value)` when successful; otherwise `None`.

---

### GetValueOrNone (Result&lt;Optional&lt;T&gt;&gt;)

```csharp
public static Optional<T> GetValueOrNone<T>(this Result<Optional<T>> result) where T : notnull
```

Gets the inner [`Optional<T>`](OnixLabs.Core.Optional) value of the specified `Result<Optional<T>>`, or `None` if the result is a [`Failure<T>`](OnixLabs.Core.Failure-T).

| Parameter | Type | Description |
| --- | --- | --- |
| `result` | `Result<Optional<T>>` | The result from which to obtain the optional value. |

**Returns** — The inner `Optional<T>` when successful; otherwise `None`.

---

### GetValueOrNoneAsync (Task&lt;Result&lt;T&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Optional<T>> GetValueOrNoneAsync<T>(this Task<Result<T>> task, CancellationToken token = default) where T : notnull
```

Awaits the `Task<Result<T>>` and returns the underlying value as an [`Optional<T>`](OnixLabs.Core.Optional), or `None` if failed.

| Parameter | Type | Description |
| --- | --- | --- |
| `task` | `Task<Result<T>>` | The task to await. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — `Some(value)` when successful; otherwise `None`.

---

### GetValueOrNoneAsync (Task&lt;Result&lt;Optional&lt;T&gt;&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Optional<T>> GetValueOrNoneAsync<T>(this Task<Result<Optional<T>>> task, CancellationToken token = default) where T : notnull
```

Awaits the `Task<Result<Optional<T>>>` and returns the inner `Optional<T>`, or `None` if failed.

| Parameter | Type | Description |
| --- | --- | --- |
| `task` | `Task<Result<Optional<T>>>` | The task to await. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The inner `Optional<T>` when successful; otherwise `None`.

---

### GetOptionalValueOrThrow

```csharp
public static T GetOptionalValueOrThrow<T>(this Result<Optional<T>> result) where T : notnull
```

Gets the underlying `T` value from the `Result<Optional<T>>`, or throws if the result is failed or the optional is `None`.

| Parameter | Type | Description |
| --- | --- | --- |
| `result` | `Result<Optional<T>>` | The result from which to obtain the value. |

**Returns** — The underlying `T` value.

**Exceptions**

| Exception | Condition |
| --- | --- |
| The captured `Exception` | The result is in a failed state. |
| `InvalidOperationException` | The result is successful but the inner `Optional<T>` is `None`. |

---

### GetOptionalValueOrThrowAsync (CancellationToken)

```csharp
public static async ValueTask<T> GetOptionalValueOrThrowAsync<T>(this Task<Result<Optional<T>>> task, CancellationToken token = default) where T : notnull
```

Awaits the `Task<Result<Optional<T>>>` and returns the inner `T` value, or throws if the result is failed or the optional is `None`.

| Parameter | Type | Description |
| --- | --- | --- |
| `task` | `Task<Result<Optional<T>>>` | The task to await. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The underlying `T` value.

**Exceptions**

| Exception | Condition |
| --- | --- |
| The captured `Exception` | The result is in a failed state. |
| `InvalidOperationException` | The result is successful but the inner `Optional<T>` is `None`. |

---

### GetOptionalValueOrDefault (T)

```csharp
public static T GetOptionalValueOrDefault<T>(this Result<Optional<T>> result, T defaultValue) where T : notnull
```

Gets the underlying `T` value from the `Result<Optional<T>>`, or `defaultValue` if the result is failed or the optional is `None`.

| Parameter | Type | Description |
| --- | --- | --- |
| `result` | `Result<Optional<T>>` | The result from which to obtain the value. |
| `defaultValue` | `T` | The default value to return when failed or `None`. |

**Returns** — The underlying `T` value, or `defaultValue`.

---

### GetOptionalValueOrDefaultAsync (T, CancellationToken)

```csharp
public static async ValueTask<T> GetOptionalValueOrDefaultAsync<T>(this Task<Result<Optional<T>>> task, T defaultValue, CancellationToken token = default) where T : notnull
```

Awaits the `Task<Result<Optional<T>>>` and returns the inner `T` value, or `defaultValue` if the result is failed or the optional is `None`.

| Parameter | Type | Description |
| --- | --- | --- |
| `task` | `Task<Result<Optional<T>>>` | The task to await. |
| `defaultValue` | `T` | The default value to return when failed or `None`. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — The underlying `T` value, or `defaultValue`.

---

### ToTypedResultAsync (Task&lt;Failure&gt;, CancellationToken)

```csharp
public static async ValueTask<Failure<TResult>> ToTypedResultAsync<TResult>(this Task<Failure> task, CancellationToken token = default)
```

Awaits a `Task<Failure>` and promotes it to a `Failure<TResult>` carrying the same exception.

| Parameter | Type | Description |
| --- | --- | --- |
| `task` | `Task<Failure>` | The task to await. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A new [`Failure<TResult>`](OnixLabs.Core.Failure-T) carrying the awaited exception.

---

### ToTypedResultAsync (Task&lt;Failure&lt;T&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Failure<TResult>> ToTypedResultAsync<T, TResult>(this Task<Failure<T>> task, CancellationToken token = default)
```

Awaits a `Task<Failure<T>>` and re-types it to a `Failure<TResult>` carrying the same exception.

| Parameter | Type | Description |
| --- | --- | --- |
| `task` | `Task<Failure<T>>` | The task to await. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A new `Failure<TResult>` carrying the awaited exception.

---

### ToUntypedResultAsync (CancellationToken)

```csharp
public static async ValueTask<Failure> ToUntypedResultAsync<T>(this Task<Failure<T>> task, CancellationToken token = default)
```

Awaits a `Task<Failure<T>>` and converts it to a non-generic [`Failure`](OnixLabs.Core.Failure) carrying the same exception.

| Parameter | Type | Description |
| --- | --- | --- |
| `task` | `Task<Failure<T>>` | The task to await. |
| `token` | `CancellationToken` | The cancellation token that can be used to cancel long-running tasks. |

**Returns** — A new [`Failure`](OnixLabs.Core.Failure) carrying the awaited exception.

---

## Examples

### Awaiting a Task&lt;Result&gt; and matching

```csharp
using OnixLabs.Core;

Task<Result> work = Result.OfAsync(() => SaveAsync(entity));

await work.MatchAsync(
    success: () => Console.WriteLine("Saved."),
    failure: exception => Console.WriteLine($"Failed: {exception.Message}"));
```

### Awaiting a Task&lt;Result&lt;T&gt;&gt; and extracting the value

```csharp
using OnixLabs.Core;

Task<Result<User>> fetch = Result<User>.OfAsync(token => FetchUserAsync(id, token), cancellationToken);

string name = await fetch.MatchAsync(
    success: user => user.Name,
    failure: _ => "(unknown)");
```

### Bridging to Optional

```csharp
Optional<User> maybeUser = await fetch.GetValueOrNoneAsync();
```

### Chaining async combinators

```csharp
string greeting = await Result<string>
    .OfAsync(() => ReadInputAsync())
    .SelectAsync(s => s.Trim())
    .SelectAsync(s => $"Hello, {s}!")
    .MatchAsync(
        success: msg => msg,
        failure: _ => "Hello, stranger!");
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [Result](OnixLabs.Core.Result)
- [Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [OnixLabs.Core.Optional](OnixLabs.Core.Optional)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
