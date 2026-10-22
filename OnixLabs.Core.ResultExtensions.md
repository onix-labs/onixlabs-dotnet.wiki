# ResultExtensions Class

Provides extension methods for [`Result`](OnixLabs.Core.Result) and [`Result<T>`](OnixLabs.Core.Result-T) instances, including asynchronous combinators over `Task<Result>`, `Task<Result<T>>`, `ValueTask<Result>`, and `ValueTask<Result<T>>`, `Optional<T>`-bridging helpers, and failure conversions.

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

All members are declared in C# 14 *extension blocks*, one block per receiver type. Each member is shown below in its equivalent classic static-extension-method form, with the block's receiver as the leading `this` parameter named `receiver`; at the call site they are invoked as instance methods on the receiver.

The members fall into three categories:

1. **Async combinators** over `Task<Result>`, `Task<Result<T>>`, `ValueTask<Result>`, and `ValueTask<Result<T>>`. These await the receiver and then apply the corresponding synchronous or asynchronous combinator of [`Result`](OnixLabs.Core.Result) or [`Result<T>`](OnixLabs.Core.Result-T), so that a pipeline can be composed without intermediate `await` expressions.
2. **`Optional<T>` bridging** over `Result<T>`, `Result<Optional<T>>`, and their `Task`/`ValueTask` forms.
3. **Failure conversions** over `Task<Failure>`, `Task<Failure<T>>`, and their `ValueTask` forms.

The return type follows the receiver: every member on a `Task<…>` receiver returns `Task` or `Task<…>` (110 members), and every member on a `ValueTask<…>` receiver returns `ValueTask` or `ValueTask<…>` (110 members). Every asynchronous member accepts a trailing `CancellationToken cancellationToken = default`, *the token to monitor for cancellation requests*; it is observed while awaiting the receiver and is passed to any delegate that accepts a `CancellationToken`.

Within each receiver, the combinators `MatchAsync`, `SelectAsync`, and `SelectManyAsync` accept synchronous delegates, `Task`-returning delegates, and `ValueTask`-returning delegates, each with and without a `CancellationToken` parameter.

> **Overload resolution note**
> Where both a `Task`-returning and a `ValueTask`-returning delegate overload exist, an `async` lambda (or a lambda whose body is only a `throw` expression) is convertible to both delegate types, so the call is ambiguous and fails with compiler error CS0121. Give the lambda an explicit return type to select an overload, for example `async Task<Result> (_) => ...` or `async ValueTask (value) => ...`. Method groups and non-`async` lambdas that return an existing `Task`/`ValueTask` resolve without annotation.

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
    failure: _ => "(unknown)",
    cancellationToken: cancellationToken);
```

### Using ValueTask-returning delegates

```csharp
ValueTask<Result<User>> pending = LoadUserAsync(id); // returns ValueTask<Result<User>>

Result<Profile> profile = await pending.SelectAsync(
    async ValueTask<Profile> (user) => await profiles.GetAsync(user.Id));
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

## Methods

The methods are grouped by receiver type. Select a method to view its full signature and parameters.

### Extensions on Result&lt;T&gt;

Synchronous `Optional<T>` bridging for a `Result<T>` whose value type is non-nullable (`T : notnull`).

| Method | Returns | Description |
| --- | --- | --- |
| [`GetValueOrNone()`](#getvalueornone) | `Optional<T>` | Gets the `Optional<T>` value of the current `Result<T>` instance, or `Optional<T>.None` if the result is in a `Failure<T>` state. |

---

### Extensions on Result&lt;Optional&lt;T&gt;&gt;

Synchronous helpers for a `Result<T>` that wraps an [`Optional<T>`](OnixLabs.Core.Optional).

| Method | Returns | Description |
| --- | --- | --- |
| [`GetOptionalValueOrDefault(T)`](#getoptionalvalueordefaultt) | `T` | Gets the underlying `T` value from the current `Result<T>` of `Optional<T>`, or returns the default value if the result is in a `Failure<T>` state, or the `Optional<T>` is `Optional<T>.None`. |
| [`GetOptionalValueOrThrow()`](#getoptionalvalueorthrow) | `T` | Gets the underlying `T` value from the current `Result<T>` of `Optional<T>`, or throws an exception if the result is in a `Failure<T>` state, or the `Optional<T>` is `Optional<T>.None`. |
| [`GetValueOrNone()`](#getvalueornone-1) | `Optional<T>` | Gets the `Optional<T>` value of the current `Result<T>` instance, or `Optional<T>.None` if the result is in a `Failure<T>` state. |

---

### Extensions on Task&lt;Result&gt;

Each member awaits the `Task` (observing `cancellationToken` where present) and delegates to the corresponding synchronous member of [`Result`](OnixLabs.Core.Result). All members return `Task`/`Task<TResult>`.

| Method | Returns | Description |
| --- | --- | --- |
| [`GetExceptionOrDefaultAsync(CancellationToken)`](#getexceptionordefaultasynccancellationtoken) | `Task<Exception?>` | Asynchronously gets the underlying exception if the current `Result` is in a `Failure` state, or `null` if the current `Result` is in a `Success` state. |
| [`GetExceptionOrDefaultAsync(Exception, CancellationToken)`](#getexceptionordefaultasyncexception-cancellationtoken) | `Task<Exception>` | Asynchronously gets the underlying exception if the current `Result` is in a `Failure` state, or the specified default exception if the current `Result` is in a `Success` state. |
| [`GetExceptionOrThrowAsync(CancellationToken)`](#getexceptionorthrowasynccancellationtoken) | `Task<Exception>` | Asynchronously gets the underlying exception if the current `Result` is in a `Failure` state, or throws `InvalidOperationException` if the current `Result` is in a `Success` state. |
| [`MatchAsync(Action?, Action<Exception>?, CancellationToken)`](#matchasyncaction-actionexception-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: synchronous; `failure`: synchronous. |
| [`MatchAsync(Func<Task>?, Action<Exception>?, CancellationToken)`](#matchasyncfunctask-actionexception-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `Task`-returning; `failure`: synchronous. |
| [`MatchAsync(Func<ValueTask>?, Action<Exception>?, CancellationToken)`](#matchasyncfuncvaluetask-actionexception-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `ValueTask`-returning; `failure`: synchronous. |
| [`MatchAsync(Func<CancellationToken, Task>?, Action<Exception>?, CancellationToken)`](#matchasyncfunccancellationtoken-task-actionexception-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `Task`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync(Func<CancellationToken, ValueTask>?, Action<Exception>?, CancellationToken)`](#matchasyncfunccancellationtoken-valuetask-actionexception-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync(Action?, Func<Exception, Task>?, CancellationToken)`](#matchasyncaction-funcexception-task-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: synchronous; `failure`: `Task`-returning. |
| [`MatchAsync(Action?, Func<Exception, ValueTask>?, CancellationToken)`](#matchasyncaction-funcexception-valuetask-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning. |
| [`MatchAsync(Action?, Func<Exception, CancellationToken, Task>?, CancellationToken)`](#matchasyncaction-funcexception-cancellationtoken-task-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: synchronous; `failure`: `Task`-returning (cancellable). |
| [`MatchAsync(Action?, Func<Exception, CancellationToken, ValueTask>?, CancellationToken)`](#matchasyncaction-funcexception-cancellationtoken-valuetask-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning (cancellable). |
| [`MatchAsync(Func<Task>?, Func<Exception, Task>?, CancellationToken)`](#matchasyncfunctask-funcexception-task-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `Task`-returning; `failure`: `Task`-returning. |
| [`MatchAsync(Func<ValueTask>?, Func<Exception, ValueTask>?, CancellationToken)`](#matchasyncfuncvaluetask-funcexception-valuetask-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `ValueTask`-returning; `failure`: `ValueTask`-returning. |
| [`MatchAsync(Func<CancellationToken, Task>?, Func<Exception, CancellationToken, Task>?, CancellationToken)`](#matchasyncfunccancellationtoken-task-funcexception-cancellationtoken-task-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `Task`-returning (cancellable); `failure`: `Task`-returning (cancellable). |
| [`MatchAsync(Func<CancellationToken, ValueTask>?, Func<Exception, CancellationToken, ValueTask>?, CancellationToken)`](#matchasyncfunccancellationtoken-valuetask-funcexception-cancellationtoken-valuetask-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: `ValueTask`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<TResult>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunctresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: synchronous; `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<Task<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunctasktresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `Task`-returning; `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<ValueTask<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfuncvaluetasktresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `ValueTask`-returning; `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<CancellationToken, Task<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunccancellationtoken-tasktresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `Task`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<CancellationToken, ValueTask<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunccancellationtoken-valuetasktresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<TResult>, Func<Exception, Task<TResult>>, CancellationToken)`](#matchasynctresultfunctresult-funcexception-tasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: synchronous; `failure`: `Task`-returning. |
| [`MatchAsync<TResult>(Func<TResult>, Func<Exception, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunctresult-funcexception-valuetasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning. |
| [`MatchAsync<TResult>(Func<TResult>, Func<Exception, CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresultfunctresult-funcexception-cancellationtoken-tasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: synchronous; `failure`: `Task`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<TResult>, Func<Exception, CancellationToken, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunctresult-funcexception-cancellationtoken-valuetasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<Task<TResult>>, Func<Exception, Task<TResult>>, CancellationToken)`](#matchasynctresultfunctasktresult-funcexception-tasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `Task`-returning; `failure`: `Task`-returning. |
| [`MatchAsync<TResult>(Func<ValueTask<TResult>>, Func<Exception, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfuncvaluetasktresult-funcexception-valuetasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `ValueTask`-returning; `failure`: `ValueTask`-returning. |
| [`MatchAsync<TResult>(Func<CancellationToken, Task<TResult>>, Func<Exception, CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresultfunccancellationtoken-tasktresult-funcexception-cancellationtoken-tasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `Task`-returning (cancellable); `failure`: `Task`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<CancellationToken, ValueTask<TResult>>, Func<Exception, CancellationToken, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunccancellationtoken-valuetasktresult-funcexception-cancellationtoken-valuetasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: `ValueTask`-returning (cancellable). |
| [`SelectAsync(Action, CancellationToken)`](#selectasyncaction-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: synchronous. |
| [`SelectAsync(Func<Task>, CancellationToken)`](#selectasyncfunctask-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectAsync(Func<ValueTask>, CancellationToken)`](#selectasyncfuncvaluetask-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectAsync(Func<CancellationToken, Task>, CancellationToken)`](#selectasyncfunccancellationtoken-task-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectAsync(Func<CancellationToken, ValueTask>, CancellationToken)`](#selectasyncfunccancellationtoken-valuetask-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`SelectAsync<TResult>(Func<TResult>, CancellationToken)`](#selectasynctresultfunctresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: synchronous. |
| [`SelectAsync<TResult>(Func<Task<TResult>>, CancellationToken)`](#selectasynctresultfunctasktresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectAsync<TResult>(Func<ValueTask<TResult>>, CancellationToken)`](#selectasynctresultfuncvaluetasktresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectAsync<TResult>(Func<CancellationToken, Task<TResult>>, CancellationToken)`](#selectasynctresultfunccancellationtoken-tasktresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectAsync<TResult>(Func<CancellationToken, ValueTask<TResult>>, CancellationToken)`](#selectasynctresultfunccancellationtoken-valuetasktresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`SelectManyAsync(Func<Result>, CancellationToken)`](#selectmanyasyncfuncresult-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: synchronous. |
| [`SelectManyAsync(Func<Task<Result>>, CancellationToken)`](#selectmanyasyncfunctaskresult-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectManyAsync(Func<ValueTask<Result>>, CancellationToken)`](#selectmanyasyncfuncvaluetaskresult-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectManyAsync(Func<CancellationToken, Task<Result>>, CancellationToken)`](#selectmanyasyncfunccancellationtoken-taskresult-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectManyAsync(Func<CancellationToken, ValueTask<Result>>, CancellationToken)`](#selectmanyasyncfunccancellationtoken-valuetaskresult-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`SelectManyAsync<TResult>(Func<Result<TResult>>, CancellationToken)`](#selectmanyasynctresultfuncresulttresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: synchronous. |
| [`SelectManyAsync<TResult>(Func<Task<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunctaskresulttresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectManyAsync<TResult>(Func<ValueTask<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfuncvaluetaskresulttresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectManyAsync<TResult>(Func<CancellationToken, Task<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunccancellationtoken-taskresulttresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectManyAsync<TResult>(Func<CancellationToken, ValueTask<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunccancellationtoken-valuetaskresulttresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`ThrowAsync(CancellationToken)`](#throwasynccancellationtoken) | `Task` | Asynchronously throws the underlying exception if the current `Result` is in a failure state. |

---

### Extensions on Task&lt;Result&lt;T&gt;&gt;

Each member awaits the `Task` (observing `cancellationToken` where present) and delegates to the corresponding synchronous member of [`Result<T>`](OnixLabs.Core.Result-T). All members return `Task`/`Task<TResult>`. `GetValueOrNoneAsync` additionally requires `T : notnull`.

| Method | Returns | Description |
| --- | --- | --- |
| [`GetExceptionOrDefaultAsync(CancellationToken)`](#getexceptionordefaultasynccancellationtoken-1) | `Task<Exception?>` | Asynchronously gets the underlying exception if the current `Result<T>` is in a `Failure<T>` state, or `null` if the current `Result<T>` is in a `Success<T>` state. |
| [`GetExceptionOrDefaultAsync(Exception, CancellationToken)`](#getexceptionordefaultasyncexception-cancellationtoken-1) | `Task<Exception>` | Asynchronously gets the underlying exception if the current `Result<T>` is in a `Failure<T>` state, or the specified default exception if the current `Result<T>` is in a `Success<T>` state. |
| [`GetExceptionOrThrowAsync(CancellationToken)`](#getexceptionorthrowasynccancellationtoken-1) | `Task<Exception>` | Asynchronously gets the underlying exception if the current `Result<T>` is in a `Failure<T>` state, or throws `InvalidOperationException` if the current `Result<T>` is in a `Success<T>` state. |
| [`GetValueOrDefaultAsync(CancellationToken)`](#getvalueordefaultasynccancellationtoken) | `Task<T?>` | Asynchronously gets the underlying value of the current `Result<T>` instance, if the underlying value is present; otherwise returns the default `T` value. |
| [`GetValueOrDefaultAsync(T, CancellationToken)`](#getvalueordefaultasynct-cancellationtoken) | `Task<T>` | Asynchronously gets the underlying value of the current `Result<T>` instance, if the underlying value is present; otherwise returns the specified default value. |
| [`GetValueOrNoneAsync(CancellationToken)`](#getvalueornoneasynccancellationtoken) | `Task<Optional<T>>` | Asynchronously gets the `Optional<T>` value of the current `Result<T>` instance, or `Optional<T>.None` if the result is in a `Failure<T>` state. |
| [`GetValueOrThrowAsync(CancellationToken)`](#getvalueorthrowasynccancellationtoken) | `Task<T>` | Asynchronously gets the underlying value of the current `Result<T>` instance; otherwise throws the underlying exception if the current `Result<T>` is in a failed stated. |
| [`MatchAsync(Action<T>?, Action<Exception>?, CancellationToken)`](#matchasyncactiont-actionexception-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: synchronous; `failure`: synchronous. |
| [`MatchAsync(Func<T, Task>?, Action<Exception>?, CancellationToken)`](#matchasyncfunct-task-actionexception-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `Task`-returning; `failure`: synchronous. |
| [`MatchAsync(Func<T, ValueTask>?, Action<Exception>?, CancellationToken)`](#matchasyncfunct-valuetask-actionexception-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `ValueTask`-returning; `failure`: synchronous. |
| [`MatchAsync(Func<T, CancellationToken, Task>?, Action<Exception>?, CancellationToken)`](#matchasyncfunct-cancellationtoken-task-actionexception-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `Task`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync(Func<T, CancellationToken, ValueTask>?, Action<Exception>?, CancellationToken)`](#matchasyncfunct-cancellationtoken-valuetask-actionexception-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync(Action<T>?, Func<Exception, Task>?, CancellationToken)`](#matchasyncactiont-funcexception-task-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: synchronous; `failure`: `Task`-returning. |
| [`MatchAsync(Action<T>?, Func<Exception, ValueTask>?, CancellationToken)`](#matchasyncactiont-funcexception-valuetask-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning. |
| [`MatchAsync(Action<T>?, Func<Exception, CancellationToken, Task>?, CancellationToken)`](#matchasyncactiont-funcexception-cancellationtoken-task-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: synchronous; `failure`: `Task`-returning (cancellable). |
| [`MatchAsync(Action<T>?, Func<Exception, CancellationToken, ValueTask>?, CancellationToken)`](#matchasyncactiont-funcexception-cancellationtoken-valuetask-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning (cancellable). |
| [`MatchAsync(Func<T, Task>?, Func<Exception, Task>?, CancellationToken)`](#matchasyncfunct-task-funcexception-task-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `Task`-returning; `failure`: `Task`-returning. |
| [`MatchAsync(Func<T, ValueTask>?, Func<Exception, ValueTask>?, CancellationToken)`](#matchasyncfunct-valuetask-funcexception-valuetask-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `ValueTask`-returning; `failure`: `ValueTask`-returning. |
| [`MatchAsync(Func<T, CancellationToken, Task>?, Func<Exception, CancellationToken, Task>?, CancellationToken)`](#matchasyncfunct-cancellationtoken-task-funcexception-cancellationtoken-task-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `Task`-returning (cancellable); `failure`: `Task`-returning (cancellable). |
| [`MatchAsync(Func<T, CancellationToken, ValueTask>?, Func<Exception, CancellationToken, ValueTask>?, CancellationToken)`](#matchasyncfunct-cancellationtoken-valuetask-funcexception-cancellationtoken-valuetask-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: `ValueTask`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunct-tresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: synchronous; `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<T, Task<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunct-tasktresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `Task`-returning; `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<T, ValueTask<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunct-valuetasktresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `ValueTask`-returning; `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-tasktresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `Task`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-valuetasktresult-funcexception-tresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Exception, Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-funcexception-tasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: synchronous; `failure`: `Task`-returning. |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Exception, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-funcexception-valuetasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning. |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Exception, CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-funcexception-cancellationtoken-tasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: synchronous; `failure`: `Task`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Exception, CancellationToken, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-funcexception-cancellationtoken-valuetasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, Task<TResult>>, Func<Exception, Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-tasktresult-funcexception-tasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `Task`-returning; `failure`: `Task`-returning. |
| [`MatchAsync<TResult>(Func<T, ValueTask<TResult>>, Func<Exception, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-valuetasktresult-funcexception-valuetasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `ValueTask`-returning; `failure`: `ValueTask`-returning. |
| [`MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, Func<Exception, CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-tasktresult-funcexception-cancellationtoken-tasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `Task`-returning (cancellable); `failure`: `Task`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, Func<Exception, CancellationToken, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-valuetasktresult-funcexception-cancellationtoken-valuetasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: `ValueTask`-returning (cancellable). |
| [`SelectAsync(Action<T>, CancellationToken)`](#selectasyncactiont-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: synchronous. |
| [`SelectAsync(Func<T, Task>, CancellationToken)`](#selectasyncfunct-task-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectAsync(Func<T, ValueTask>, CancellationToken)`](#selectasyncfunct-valuetask-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectAsync(Func<T, CancellationToken, Task>, CancellationToken)`](#selectasyncfunct-cancellationtoken-task-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectAsync(Func<T, CancellationToken, ValueTask>, CancellationToken)`](#selectasyncfunct-cancellationtoken-valuetask-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`SelectAsync<TResult>(Func<T, TResult>, CancellationToken)`](#selectasynctresultfunct-tresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: synchronous. |
| [`SelectAsync<TResult>(Func<T, Task<TResult>>, CancellationToken)`](#selectasynctresultfunct-tasktresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectAsync<TResult>(Func<T, ValueTask<TResult>>, CancellationToken)`](#selectasynctresultfunct-valuetasktresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, CancellationToken)`](#selectasynctresultfunct-cancellationtoken-tasktresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, CancellationToken)`](#selectasynctresultfunct-cancellationtoken-valuetasktresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`SelectManyAsync(Func<T, Result>, CancellationToken)`](#selectmanyasyncfunct-result-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: synchronous. |
| [`SelectManyAsync(Func<T, Task<Result>>, CancellationToken)`](#selectmanyasyncfunct-taskresult-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectManyAsync(Func<T, ValueTask<Result>>, CancellationToken)`](#selectmanyasyncfunct-valuetaskresult-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectManyAsync(Func<T, CancellationToken, Task<Result>>, CancellationToken)`](#selectmanyasyncfunct-cancellationtoken-taskresult-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectManyAsync(Func<T, CancellationToken, ValueTask<Result>>, CancellationToken)`](#selectmanyasyncfunct-cancellationtoken-valuetaskresult-cancellationtoken) | `Task<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`SelectManyAsync<TResult>(Func<T, Result<TResult>>, CancellationToken)`](#selectmanyasynctresultfunct-resulttresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: synchronous. |
| [`SelectManyAsync<TResult>(Func<T, Task<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-taskresulttresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectManyAsync<TResult>(Func<T, ValueTask<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-valuetaskresulttresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectManyAsync<TResult>(Func<T, CancellationToken, Task<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-cancellationtoken-taskresulttresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectManyAsync<TResult>(Func<T, CancellationToken, ValueTask<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-cancellationtoken-valuetaskresulttresult-cancellationtoken) | `Task<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`ThrowAsync(CancellationToken)`](#throwasynccancellationtoken-1) | `Task` | Asynchronously throws the underlying exception if the current `Result<T>` is in a failure state. |

---

### Extensions on Task&lt;Result&lt;Optional&lt;T&gt;&gt;&gt;

Awaits the `Task` and bridges the wrapped [`Optional<T>`](OnixLabs.Core.Optional). All members return `Task`/`Task<TResult>`.

| Method | Returns | Description |
| --- | --- | --- |
| [`GetOptionalValueOrDefaultAsync(T, CancellationToken)`](#getoptionalvalueordefaultasynct-cancellationtoken) | `Task<T>` | Asynchronously gets the underlying `T` value from the current `Result<T>` of `Optional<T>`, or returns the default value if the result is in a `Failure<T>` state, or the `Optional<T>` is `Optional<T>.None`. |
| [`GetOptionalValueOrThrowAsync(CancellationToken)`](#getoptionalvalueorthrowasynccancellationtoken) | `Task<T>` | Asynchronously gets the underlying `T` value from the current `Result<T>` of `Optional<T>`, or throws an exception if the result is in a `Failure<T>` state, or the `Optional<T>` is `Optional<T>.None`. |
| [`GetValueOrNoneAsync(CancellationToken)`](#getvalueornoneasynccancellationtoken-1) | `Task<Optional<T>>` | Asynchronously gets the `Optional<T>` value of the current `Result<T>` instance, or `Optional<T>.None` if the result is in a `Failure<T>` state. |

---

### Extensions on Task&lt;Failure&gt;

Awaits the `Task` and converts the [`Failure`](OnixLabs.Core.Failure). Returns `Task<…>`.

| Method | Returns | Description |
| --- | --- | --- |
| [`ToTypedResultAsync<TResult>(CancellationToken)`](#totypedresultasynctresultcancellationtoken) | `Task<Failure<TResult>>` | Asynchronously obtains a new `Failure<T>` instance containing the current exception. |

---

### Extensions on Task&lt;Failure&lt;T&gt;&gt;

Awaits the `Task` and converts the [`Failure<T>`](OnixLabs.Core.Failure-T). Returns `Task<…>`.

| Method | Returns | Description |
| --- | --- | --- |
| [`ToTypedResultAsync<TResult>(CancellationToken)`](#totypedresultasynctresultcancellationtoken-1) | `Task<Failure<TResult>>` | Asynchronously obtains a new `Failure<T>` instance containing the current exception. |
| [`ToUntypedResultAsync(CancellationToken)`](#tountypedresultasynccancellationtoken) | `Task<Failure>` | Asynchronously obtains a new `Failure` instance containing the current exception. |

---

### Extensions on ValueTask&lt;Result&gt;

Each member awaits the `ValueTask` (observing `cancellationToken` where present) and delegates to the corresponding synchronous member of [`Result`](OnixLabs.Core.Result). All members return `ValueTask`/`ValueTask<TResult>`.

| Method | Returns | Description |
| --- | --- | --- |
| [`GetExceptionOrDefaultAsync(CancellationToken)`](#getexceptionordefaultasynccancellationtoken-2) | `ValueTask<Exception?>` | Asynchronously gets the underlying exception if the current `Result` is in a `Failure` state, or `null` if the current `Result` is in a `Success` state. |
| [`GetExceptionOrDefaultAsync(Exception, CancellationToken)`](#getexceptionordefaultasyncexception-cancellationtoken-2) | `ValueTask<Exception>` | Asynchronously gets the underlying exception if the current `Result` is in a `Failure` state, or the specified default exception if the current `Result` is in a `Success` state. |
| [`GetExceptionOrThrowAsync(CancellationToken)`](#getexceptionorthrowasynccancellationtoken-2) | `ValueTask<Exception>` | Asynchronously gets the underlying exception if the current `Result` is in a `Failure` state, or throws `InvalidOperationException` if the current `Result` is in a `Success` state. |
| [`MatchAsync(Action?, Action<Exception>?, CancellationToken)`](#matchasyncaction-actionexception-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: synchronous; `failure`: synchronous. |
| [`MatchAsync(Func<Task>?, Action<Exception>?, CancellationToken)`](#matchasyncfunctask-actionexception-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `Task`-returning; `failure`: synchronous. |
| [`MatchAsync(Func<ValueTask>?, Action<Exception>?, CancellationToken)`](#matchasyncfuncvaluetask-actionexception-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `ValueTask`-returning; `failure`: synchronous. |
| [`MatchAsync(Func<CancellationToken, Task>?, Action<Exception>?, CancellationToken)`](#matchasyncfunccancellationtoken-task-actionexception-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `Task`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync(Func<CancellationToken, ValueTask>?, Action<Exception>?, CancellationToken)`](#matchasyncfunccancellationtoken-valuetask-actionexception-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync(Action?, Func<Exception, Task>?, CancellationToken)`](#matchasyncaction-funcexception-task-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: synchronous; `failure`: `Task`-returning. |
| [`MatchAsync(Action?, Func<Exception, ValueTask>?, CancellationToken)`](#matchasyncaction-funcexception-valuetask-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning. |
| [`MatchAsync(Action?, Func<Exception, CancellationToken, Task>?, CancellationToken)`](#matchasyncaction-funcexception-cancellationtoken-task-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: synchronous; `failure`: `Task`-returning (cancellable). |
| [`MatchAsync(Action?, Func<Exception, CancellationToken, ValueTask>?, CancellationToken)`](#matchasyncaction-funcexception-cancellationtoken-valuetask-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning (cancellable). |
| [`MatchAsync(Func<Task>?, Func<Exception, Task>?, CancellationToken)`](#matchasyncfunctask-funcexception-task-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `Task`-returning; `failure`: `Task`-returning. |
| [`MatchAsync(Func<ValueTask>?, Func<Exception, ValueTask>?, CancellationToken)`](#matchasyncfuncvaluetask-funcexception-valuetask-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `ValueTask`-returning; `failure`: `ValueTask`-returning. |
| [`MatchAsync(Func<CancellationToken, Task>?, Func<Exception, CancellationToken, Task>?, CancellationToken)`](#matchasyncfunccancellationtoken-task-funcexception-cancellationtoken-task-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `Task`-returning (cancellable); `failure`: `Task`-returning (cancellable). |
| [`MatchAsync(Func<CancellationToken, ValueTask>?, Func<Exception, CancellationToken, ValueTask>?, CancellationToken)`](#matchasyncfunccancellationtoken-valuetask-funcexception-cancellationtoken-valuetask-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result` instance. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: `ValueTask`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<TResult>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunctresult-funcexception-tresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: synchronous; `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<Task<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunctasktresult-funcexception-tresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `Task`-returning; `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<ValueTask<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfuncvaluetasktresult-funcexception-tresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `ValueTask`-returning; `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<CancellationToken, Task<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunccancellationtoken-tasktresult-funcexception-tresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `Task`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<CancellationToken, ValueTask<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunccancellationtoken-valuetasktresult-funcexception-tresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<TResult>, Func<Exception, Task<TResult>>, CancellationToken)`](#matchasynctresultfunctresult-funcexception-tasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: synchronous; `failure`: `Task`-returning. |
| [`MatchAsync<TResult>(Func<TResult>, Func<Exception, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunctresult-funcexception-valuetasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning. |
| [`MatchAsync<TResult>(Func<TResult>, Func<Exception, CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresultfunctresult-funcexception-cancellationtoken-tasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: synchronous; `failure`: `Task`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<TResult>, Func<Exception, CancellationToken, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunctresult-funcexception-cancellationtoken-valuetasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<Task<TResult>>, Func<Exception, Task<TResult>>, CancellationToken)`](#matchasynctresultfunctasktresult-funcexception-tasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `Task`-returning; `failure`: `Task`-returning. |
| [`MatchAsync<TResult>(Func<ValueTask<TResult>>, Func<Exception, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfuncvaluetasktresult-funcexception-valuetasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `ValueTask`-returning; `failure`: `ValueTask`-returning. |
| [`MatchAsync<TResult>(Func<CancellationToken, Task<TResult>>, Func<Exception, CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresultfunccancellationtoken-tasktresult-funcexception-cancellationtoken-tasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `Task`-returning (cancellable); `failure`: `Task`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<CancellationToken, ValueTask<TResult>>, Func<Exception, CancellationToken, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunccancellationtoken-valuetasktresult-funcexception-cancellationtoken-valuetasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result` instance and returns its result. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: `ValueTask`-returning (cancellable). |
| [`SelectAsync(Action, CancellationToken)`](#selectasyncaction-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: synchronous. |
| [`SelectAsync(Func<Task>, CancellationToken)`](#selectasyncfunctask-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectAsync(Func<ValueTask>, CancellationToken)`](#selectasyncfuncvaluetask-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectAsync(Func<CancellationToken, Task>, CancellationToken)`](#selectasyncfunccancellationtoken-task-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectAsync(Func<CancellationToken, ValueTask>, CancellationToken)`](#selectasyncfunccancellationtoken-valuetask-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`SelectAsync<TResult>(Func<TResult>, CancellationToken)`](#selectasynctresultfunctresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: synchronous. |
| [`SelectAsync<TResult>(Func<Task<TResult>>, CancellationToken)`](#selectasynctresultfunctasktresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectAsync<TResult>(Func<ValueTask<TResult>>, CancellationToken)`](#selectasynctresultfuncvaluetasktresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectAsync<TResult>(Func<CancellationToken, Task<TResult>>, CancellationToken)`](#selectasynctresultfunccancellationtoken-tasktresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectAsync<TResult>(Func<CancellationToken, ValueTask<TResult>>, CancellationToken)`](#selectasynctresultfunccancellationtoken-valuetasktresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`SelectManyAsync(Func<Result>, CancellationToken)`](#selectmanyasyncfuncresult-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: synchronous. |
| [`SelectManyAsync(Func<Task<Result>>, CancellationToken)`](#selectmanyasyncfunctaskresult-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectManyAsync(Func<ValueTask<Result>>, CancellationToken)`](#selectmanyasyncfuncvaluetaskresult-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectManyAsync(Func<CancellationToken, Task<Result>>, CancellationToken)`](#selectmanyasyncfunccancellationtoken-taskresult-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectManyAsync(Func<CancellationToken, ValueTask<Result>>, CancellationToken)`](#selectmanyasyncfunccancellationtoken-valuetaskresult-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`SelectManyAsync<TResult>(Func<Result<TResult>>, CancellationToken)`](#selectmanyasynctresultfuncresulttresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: synchronous. |
| [`SelectManyAsync<TResult>(Func<Task<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunctaskresulttresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectManyAsync<TResult>(Func<ValueTask<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfuncvaluetaskresulttresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectManyAsync<TResult>(Func<CancellationToken, Task<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunccancellationtoken-taskresulttresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectManyAsync<TResult>(Func<CancellationToken, ValueTask<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunccancellationtoken-valuetaskresulttresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`ThrowAsync(CancellationToken)`](#throwasynccancellationtoken-2) | `ValueTask` | Asynchronously throws the underlying exception if the current `Result` is in a failure state. |

---

### Extensions on ValueTask&lt;Result&lt;T&gt;&gt;

Each member awaits the `ValueTask` (observing `cancellationToken` where present) and delegates to the corresponding synchronous member of [`Result<T>`](OnixLabs.Core.Result-T). All members return `ValueTask`/`ValueTask<TResult>`. `GetValueOrNoneAsync` additionally requires `T : notnull`.

| Method | Returns | Description |
| --- | --- | --- |
| [`GetExceptionOrDefaultAsync(CancellationToken)`](#getexceptionordefaultasynccancellationtoken-3) | `ValueTask<Exception?>` | Asynchronously gets the underlying exception if the current `Result<T>` is in a `Failure<T>` state, or `null` if the current `Result<T>` is in a `Success<T>` state. |
| [`GetExceptionOrDefaultAsync(Exception, CancellationToken)`](#getexceptionordefaultasyncexception-cancellationtoken-3) | `ValueTask<Exception>` | Asynchronously gets the underlying exception if the current `Result<T>` is in a `Failure<T>` state, or the specified default exception if the current `Result<T>` is in a `Success<T>` state. |
| [`GetExceptionOrThrowAsync(CancellationToken)`](#getexceptionorthrowasynccancellationtoken-3) | `ValueTask<Exception>` | Asynchronously gets the underlying exception if the current `Result<T>` is in a `Failure<T>` state, or throws `InvalidOperationException` if the current `Result<T>` is in a `Success<T>` state. |
| [`GetValueOrDefaultAsync(CancellationToken)`](#getvalueordefaultasynccancellationtoken-1) | `ValueTask<T?>` | Asynchronously gets the underlying value of the current `Result<T>` instance, if the underlying value is present; otherwise returns the default `T` value. |
| [`GetValueOrDefaultAsync(T, CancellationToken)`](#getvalueordefaultasynct-cancellationtoken-1) | `ValueTask<T>` | Asynchronously gets the underlying value of the current `Result<T>` instance, if the underlying value is present; otherwise returns the specified default value. |
| [`GetValueOrNoneAsync(CancellationToken)`](#getvalueornoneasynccancellationtoken-2) | `ValueTask<Optional<T>>` | Asynchronously gets the `Optional<T>` value of the current `Result<T>` instance, or `Optional<T>.None` if the result is in a `Failure<T>` state. |
| [`GetValueOrThrowAsync(CancellationToken)`](#getvalueorthrowasynccancellationtoken-1) | `ValueTask<T>` | Asynchronously gets the underlying value of the current `Result<T>` instance; otherwise throws the underlying exception if the current `Result<T>` is in a failed stated. |
| [`MatchAsync(Action<T>?, Action<Exception>?, CancellationToken)`](#matchasyncactiont-actionexception-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: synchronous; `failure`: synchronous. |
| [`MatchAsync(Func<T, Task>?, Action<Exception>?, CancellationToken)`](#matchasyncfunct-task-actionexception-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `Task`-returning; `failure`: synchronous. |
| [`MatchAsync(Func<T, ValueTask>?, Action<Exception>?, CancellationToken)`](#matchasyncfunct-valuetask-actionexception-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `ValueTask`-returning; `failure`: synchronous. |
| [`MatchAsync(Func<T, CancellationToken, Task>?, Action<Exception>?, CancellationToken)`](#matchasyncfunct-cancellationtoken-task-actionexception-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `Task`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync(Func<T, CancellationToken, ValueTask>?, Action<Exception>?, CancellationToken)`](#matchasyncfunct-cancellationtoken-valuetask-actionexception-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync(Action<T>?, Func<Exception, Task>?, CancellationToken)`](#matchasyncactiont-funcexception-task-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: synchronous; `failure`: `Task`-returning. |
| [`MatchAsync(Action<T>?, Func<Exception, ValueTask>?, CancellationToken)`](#matchasyncactiont-funcexception-valuetask-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning. |
| [`MatchAsync(Action<T>?, Func<Exception, CancellationToken, Task>?, CancellationToken)`](#matchasyncactiont-funcexception-cancellationtoken-task-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: synchronous; `failure`: `Task`-returning (cancellable). |
| [`MatchAsync(Action<T>?, Func<Exception, CancellationToken, ValueTask>?, CancellationToken)`](#matchasyncactiont-funcexception-cancellationtoken-valuetask-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning (cancellable). |
| [`MatchAsync(Func<T, Task>?, Func<Exception, Task>?, CancellationToken)`](#matchasyncfunct-task-funcexception-task-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `Task`-returning; `failure`: `Task`-returning. |
| [`MatchAsync(Func<T, ValueTask>?, Func<Exception, ValueTask>?, CancellationToken)`](#matchasyncfunct-valuetask-funcexception-valuetask-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `ValueTask`-returning; `failure`: `ValueTask`-returning. |
| [`MatchAsync(Func<T, CancellationToken, Task>?, Func<Exception, CancellationToken, Task>?, CancellationToken)`](#matchasyncfunct-cancellationtoken-task-funcexception-cancellationtoken-task-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `Task`-returning (cancellable); `failure`: `Task`-returning (cancellable). |
| [`MatchAsync(Func<T, CancellationToken, ValueTask>?, Func<Exception, CancellationToken, ValueTask>?, CancellationToken)`](#matchasyncfunct-cancellationtoken-valuetask-funcexception-cancellationtoken-valuetask-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: `ValueTask`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunct-tresult-funcexception-tresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: synchronous; `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<T, Task<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunct-tasktresult-funcexception-tresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `Task`-returning; `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<T, ValueTask<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunct-valuetasktresult-funcexception-tresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `ValueTask`-returning; `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-tasktresult-funcexception-tresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `Task`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, Func<Exception, TResult>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-valuetasktresult-funcexception-tresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: synchronous. |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Exception, Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-funcexception-tasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: synchronous; `failure`: `Task`-returning. |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Exception, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-funcexception-valuetasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning. |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Exception, CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-funcexception-cancellationtoken-tasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: synchronous; `failure`: `Task`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Exception, CancellationToken, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-funcexception-cancellationtoken-valuetasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: synchronous; `failure`: `ValueTask`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, Task<TResult>>, Func<Exception, Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-tasktresult-funcexception-tasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `Task`-returning; `failure`: `Task`-returning. |
| [`MatchAsync<TResult>(Func<T, ValueTask<TResult>>, Func<Exception, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-valuetasktresult-funcexception-valuetasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `ValueTask`-returning; `failure`: `ValueTask`-returning. |
| [`MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, Func<Exception, CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-tasktresult-funcexception-cancellationtoken-tasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `Task`-returning (cancellable); `failure`: `Task`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, Func<Exception, CancellationToken, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-valuetasktresult-funcexception-cancellationtoken-valuetasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Result<T>` instance and returns its result. Delegates — `success`: `ValueTask`-returning (cancellable); `failure`: `ValueTask`-returning (cancellable). |
| [`SelectAsync(Action<T>, CancellationToken)`](#selectasyncactiont-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: synchronous. |
| [`SelectAsync(Func<T, Task>, CancellationToken)`](#selectasyncfunct-task-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectAsync(Func<T, ValueTask>, CancellationToken)`](#selectasyncfunct-valuetask-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectAsync(Func<T, CancellationToken, Task>, CancellationToken)`](#selectasyncfunct-cancellationtoken-task-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectAsync(Func<T, CancellationToken, ValueTask>, CancellationToken)`](#selectasyncfunct-cancellationtoken-valuetask-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`SelectAsync<TResult>(Func<T, TResult>, CancellationToken)`](#selectasynctresultfunct-tresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: synchronous. |
| [`SelectAsync<TResult>(Func<T, Task<TResult>>, CancellationToken)`](#selectasynctresultfunct-tasktresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectAsync<TResult>(Func<T, ValueTask<TResult>>, CancellationToken)`](#selectasynctresultfunct-valuetasktresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, CancellationToken)`](#selectasynctresultfunct-cancellationtoken-tasktresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, CancellationToken)`](#selectasynctresultfunct-cancellationtoken-valuetasktresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`SelectManyAsync(Func<T, Result>, CancellationToken)`](#selectmanyasyncfunct-result-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: synchronous. |
| [`SelectManyAsync(Func<T, Task<Result>>, CancellationToken)`](#selectmanyasyncfunct-taskresult-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectManyAsync(Func<T, ValueTask<Result>>, CancellationToken)`](#selectmanyasyncfunct-valuetaskresult-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectManyAsync(Func<T, CancellationToken, Task<Result>>, CancellationToken)`](#selectmanyasyncfunct-cancellationtoken-taskresult-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectManyAsync(Func<T, CancellationToken, ValueTask<Result>>, CancellationToken)`](#selectmanyasyncfunct-cancellationtoken-valuetaskresult-cancellationtoken-1) | `ValueTask<Result>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`SelectManyAsync<TResult>(Func<T, Result<TResult>>, CancellationToken)`](#selectmanyasynctresultfunct-resulttresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: synchronous. |
| [`SelectManyAsync<TResult>(Func<T, Task<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-taskresulttresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectManyAsync<TResult>(Func<T, ValueTask<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-valuetaskresulttresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectManyAsync<TResult>(Func<T, CancellationToken, Task<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-cancellationtoken-taskresulttresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectManyAsync<TResult>(Func<T, CancellationToken, ValueTask<Result<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-cancellationtoken-valuetaskresulttresult-cancellationtoken-1) | `ValueTask<Result<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Result<T>` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`ThrowAsync(CancellationToken)`](#throwasynccancellationtoken-3) | `ValueTask` | Asynchronously throws the underlying exception if the current `Result<T>` is in a failure state. |

---

### Extensions on ValueTask&lt;Result&lt;Optional&lt;T&gt;&gt;&gt;

Awaits the `ValueTask` and bridges the wrapped [`Optional<T>`](OnixLabs.Core.Optional). All members return `ValueTask`/`ValueTask<TResult>`.

| Method | Returns | Description |
| --- | --- | --- |
| [`GetOptionalValueOrDefaultAsync(T, CancellationToken)`](#getoptionalvalueordefaultasynct-cancellationtoken-1) | `ValueTask<T>` | Asynchronously gets the underlying `T` value from the current `Result<T>` of `Optional<T>`, or returns the default value if the result is in a `Failure<T>` state, or the `Optional<T>` is `Optional<T>.None`. |
| [`GetOptionalValueOrThrowAsync(CancellationToken)`](#getoptionalvalueorthrowasynccancellationtoken-1) | `ValueTask<T>` | Asynchronously gets the underlying `T` value from the current `Result<T>` of `Optional<T>`, or throws an exception if the result is in a `Failure<T>` state, or the `Optional<T>` is `Optional<T>.None`. |
| [`GetValueOrNoneAsync(CancellationToken)`](#getvalueornoneasynccancellationtoken-3) | `ValueTask<Optional<T>>` | Asynchronously gets the `Optional<T>` value of the current `Result<T>` instance, or `Optional<T>.None` if the result is in a `Failure<T>` state. |

---

### Extensions on ValueTask&lt;Failure&gt;

Awaits the `ValueTask` and converts the [`Failure`](OnixLabs.Core.Failure). Returns `ValueTask<…>`.

| Method | Returns | Description |
| --- | --- | --- |
| [`ToTypedResultAsync<TResult>(CancellationToken)`](#totypedresultasynctresultcancellationtoken-2) | `ValueTask<Failure<TResult>>` | Asynchronously obtains a new `Failure<T>` instance containing the current exception. |

---

### Extensions on ValueTask&lt;Failure&lt;T&gt;&gt;

Awaits the `ValueTask` and converts the [`Failure<T>`](OnixLabs.Core.Failure-T). Returns `ValueTask<…>`.

| Method | Returns | Description |
| --- | --- | --- |
| [`ToTypedResultAsync<TResult>(CancellationToken)`](#totypedresultasynctresultcancellationtoken-3) | `ValueTask<Failure<TResult>>` | Asynchronously obtains a new `Failure<T>` instance containing the current exception. |
| [`ToUntypedResultAsync(CancellationToken)`](#tountypedresultasynccancellationtoken-1) | `ValueTask<Failure>` | Asynchronously obtains a new `Failure` instance containing the current exception. |

---

## Method Details

### Result&lt;T&gt; receiver

#### GetValueOrNone()

```csharp
public static Optional<T> GetValueOrNone<T>(this Result<T> receiver) where T : notnull
```

Gets the [`Optional<T>`](OnixLabs.Core.Optional) value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, or [`Optional<T>.None`](OnixLabs.Core.Optional#none) if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Result<T>` | The current `Result<T>` instance. |

**Returns** — `Optional<T>`. The [`Optional<T>`](OnixLabs.Core.Optional) value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, or [`Optional<T>.None`](OnixLabs.Core.Optional#none) if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state.

---

### Result&lt;Optional&lt;T&gt;&gt; receiver

#### GetOptionalValueOrDefault(T)

```csharp
public static T GetOptionalValueOrDefault<T>(this Result<Optional<T>> receiver, T defaultValue) where T : notnull
```

Gets the underlying `T` value from the current [`Result<T>`](OnixLabs.Core.Result-T) of [`Optional<T>`](OnixLabs.Core.Optional), or returns the default value if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none).

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Result<Optional<T>>` | The current `Result<Optional<T>>` instance. |
| `defaultValue` | `T` | The default value to return if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none). |

**Returns** — `T`. The underlying `T` value from the current [`Result<T>`](OnixLabs.Core.Result-T) of [`Optional<T>`](OnixLabs.Core.Optional), or returns the default value if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none).

---

#### GetOptionalValueOrThrow()

```csharp
public static T GetOptionalValueOrThrow<T>(this Result<Optional<T>> receiver) where T : notnull
```

Gets the underlying `T` value from the current [`Result<T>`](OnixLabs.Core.Result-T) of [`Optional<T>`](OnixLabs.Core.Optional), or throws an exception if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none).

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Result<Optional<T>>` | The current `Result<Optional<T>>` instance. |

**Returns** — `T`. The underlying `T` value from the current [`Result<T>`](OnixLabs.Core.Result-T) of [`Optional<T>`](OnixLabs.Core.Optional), or throws an exception if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none).

---

#### GetValueOrNone()

```csharp
public static Optional<T> GetValueOrNone<T>(this Result<Optional<T>> receiver) where T : notnull
```

Gets the [`Optional<T>`](OnixLabs.Core.Optional) value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, or [`Optional<T>.None`](OnixLabs.Core.Optional#none) if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Result<Optional<T>>` | The current `Result<Optional<T>>` instance. |

**Returns** — `Optional<T>`. The [`Optional<T>`](OnixLabs.Core.Optional) value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, or [`Optional<T>.None`](OnixLabs.Core.Optional#none) if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state.

---

### Task&lt;Result&gt; receiver

#### GetExceptionOrDefaultAsync(CancellationToken)

```csharp
public static async Task<Exception?> GetExceptionOrDefaultAsync(this Task<Result> receiver, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Failure`](OnixLabs.Core.Failure) state, or `null` if the current [`Result`](OnixLabs.Core.Result) is in a [`Success`](OnixLabs.Core.Success) state.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Exception?>`. The underlying exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Failure`](OnixLabs.Core.Failure) state, or `null` if the current [`Result`](OnixLabs.Core.Result) is in a [`Success`](OnixLabs.Core.Success) state.

---

#### GetExceptionOrDefaultAsync(Exception, CancellationToken)

```csharp
public static async Task<Exception> GetExceptionOrDefaultAsync(this Task<Result> receiver, Exception defaultException, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Failure`](OnixLabs.Core.Failure) state, or the specified default exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Success`](OnixLabs.Core.Success) state.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `defaultException` | `Exception` | The default exception to return in the event that the current [`Result`](OnixLabs.Core.Result) is in a [`Success`](OnixLabs.Core.Success) state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Exception>`. The underlying exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Failure`](OnixLabs.Core.Failure) state, or the specified default exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Success`](OnixLabs.Core.Success) state.

---

#### GetExceptionOrThrowAsync(CancellationToken)

```csharp
public static async Task<Exception> GetExceptionOrThrowAsync(this Task<Result> receiver, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Failure`](OnixLabs.Core.Failure) state, or throws `InvalidOperationException` if the current [`Result`](OnixLabs.Core.Result) is in a [`Success`](OnixLabs.Core.Success) state.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Exception>`. The underlying exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Failure`](OnixLabs.Core.Failure) state, or throws `InvalidOperationException` if the current [`Result`](OnixLabs.Core.Result) is in a [`Success`](OnixLabs.Core.Success) state.

---

#### MatchAsync(Action?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync(this Task<Result> receiver, Action? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Action?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;Task&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync(this Task<Result> receiver, Func<Task>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;ValueTask&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync(this Task<Result> receiver, Func<ValueTask>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;CancellationToken, Task&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync(this Task<Result> receiver, Func<CancellationToken, Task>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<CancellationToken, Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;CancellationToken, ValueTask&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync(this Task<Result> receiver, Func<CancellationToken, ValueTask>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Action?, Func&lt;Exception, Task&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync(this Task<Result> receiver, Action? success = null, Func<Exception, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Action?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Action?, Func&lt;Exception, ValueTask&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync(this Task<Result> receiver, Action? success = null, Func<Exception, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Action?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Action?, Func&lt;Exception, CancellationToken, Task&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync(this Task<Result> receiver, Action? success = null, Func<Exception, CancellationToken, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Action?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Action?, Func&lt;Exception, CancellationToken, ValueTask&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync(this Task<Result> receiver, Action? success = null, Func<Exception, CancellationToken, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Action?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;Task&gt;?, Func&lt;Exception, Task&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync(this Task<Result> receiver, Func<Task>? success = null, Func<Exception, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;ValueTask&gt;?, Func&lt;Exception, ValueTask&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync(this Task<Result> receiver, Func<ValueTask>? success = null, Func<Exception, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;CancellationToken, Task&gt;?, Func&lt;Exception, CancellationToken, Task&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync(this Task<Result> receiver, Func<CancellationToken, Task>? success = null, Func<Exception, CancellationToken, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<CancellationToken, Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;CancellationToken, ValueTask&gt;?, Func&lt;Exception, CancellationToken, ValueTask&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync(this Task<Result> receiver, Func<CancellationToken, ValueTask>? success = null, Func<Exception, CancellationToken, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;TResult&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<TResult>(this Task<Result> receiver, Func<TResult> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;Task&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<TResult>(this Task<Result> receiver, Func<Task<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<TResult>(this Task<Result> receiver, Func<ValueTask<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<TResult>(this Task<Result> receiver, Func<CancellationToken, Task<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;CancellationToken, ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<TResult>(this Task<Result> receiver, Func<CancellationToken, ValueTask<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;TResult&gt;, Func&lt;Exception, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<TResult>(this Task<Result> receiver, Func<TResult> success, Func<Exception, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;TResult&gt;, Func&lt;Exception, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<TResult>(this Task<Result> receiver, Func<TResult> success, Func<Exception, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;TResult&gt;, Func&lt;Exception, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<TResult>(this Task<Result> receiver, Func<TResult> success, Func<Exception, CancellationToken, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;TResult&gt;, Func&lt;Exception, CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<TResult>(this Task<Result> receiver, Func<TResult> success, Func<Exception, CancellationToken, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;Task&lt;TResult&gt;&gt;, Func&lt;Exception, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<TResult>(this Task<Result> receiver, Func<Task<TResult>> success, Func<Exception, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<TResult>(this Task<Result> receiver, Func<ValueTask<TResult>> success, Func<Exception, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;Exception, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<TResult>(this Task<Result> receiver, Func<CancellationToken, Task<TResult>> success, Func<Exception, CancellationToken, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;CancellationToken, ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<TResult>(this Task<Result> receiver, Func<CancellationToken, ValueTask<TResult>> success, Func<Exception, CancellationToken, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `success` | `Func<CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### SelectAsync(Action, CancellationToken)

```csharp
public static async Task<Result> SelectAsync(this Task<Result> receiver, Action selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Action` | The delegate to apply to current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;Task&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectAsync(this Task<Result> receiver, Func<Task> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<Task>` | The delegate to apply to current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;ValueTask&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectAsync(this Task<Result> receiver, Func<ValueTask> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<ValueTask>` | The delegate to apply to current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;CancellationToken, Task&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectAsync(this Task<Result> receiver, Func<CancellationToken, Task> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<CancellationToken, Task>` | The delegate to apply to current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;CancellationToken, ValueTask&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectAsync(this Task<Result> receiver, Func<CancellationToken, ValueTask> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<CancellationToken, ValueTask>` | The delegate to apply to current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;TResult&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectAsync<TResult>(this Task<Result> receiver, Func<TResult> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<TResult>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectAsync<TResult>(this Task<Result> receiver, Func<Task<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<Task<TResult>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectAsync<TResult>(this Task<Result> receiver, Func<ValueTask<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<ValueTask<TResult>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectAsync<TResult>(this Task<Result> receiver, Func<CancellationToken, Task<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<CancellationToken, Task<TResult>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectAsync<TResult>(this Task<Result> receiver, Func<CancellationToken, ValueTask<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<CancellationToken, ValueTask<TResult>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync(Func&lt;Result&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectManyAsync(this Task<Result> receiver, Func<Result> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<Result>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;Task&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectManyAsync(this Task<Result> receiver, Func<Task<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<Task<Result>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;ValueTask&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectManyAsync(this Task<Result> receiver, Func<ValueTask<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<ValueTask<Result>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;CancellationToken, Task&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectManyAsync(this Task<Result> receiver, Func<CancellationToken, Task<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<CancellationToken, Task<Result>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;CancellationToken, ValueTask&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectManyAsync(this Task<Result> receiver, Func<CancellationToken, ValueTask<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<CancellationToken, ValueTask<Result>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;Result&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectManyAsync<TResult>(this Task<Result> receiver, Func<Result<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<Result<TResult>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;Task&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectManyAsync<TResult>(this Task<Result> receiver, Func<Task<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<Task<Result<TResult>>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;ValueTask&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectManyAsync<TResult>(this Task<Result> receiver, Func<ValueTask<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<ValueTask<Result<TResult>>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;CancellationToken, Task&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectManyAsync<TResult>(this Task<Result> receiver, Func<CancellationToken, Task<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<CancellationToken, Task<Result<TResult>>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;CancellationToken, ValueTask&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectManyAsync<TResult>(this Task<Result> receiver, Func<CancellationToken, ValueTask<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `selector` | `Func<CancellationToken, ValueTask<Result<TResult>>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### ThrowAsync(CancellationToken)

```csharp
public static async Task ThrowAsync(this Task<Result> receiver, CancellationToken cancellationToken = default)
```

Asynchronously throws the underlying exception if the current [`Result`](OnixLabs.Core.Result) is in a failure state.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result>` | The current `Task<Result>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

### Task&lt;Result&lt;T&gt;&gt; receiver

#### GetExceptionOrDefaultAsync(CancellationToken)

```csharp
public static async Task<Exception?> GetExceptionOrDefaultAsync<T>(this Task<Result<T>> receiver, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or `null` if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Success<T>`](OnixLabs.Core.Success-T) state.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Exception?>`. The underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or `null` if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Success<T>`](OnixLabs.Core.Success-T) state.

---

#### GetExceptionOrDefaultAsync(Exception, CancellationToken)

```csharp
public static async Task<Exception> GetExceptionOrDefaultAsync<T>(this Task<Result<T>> receiver, Exception defaultException, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the specified default exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Success<T>`](OnixLabs.Core.Success-T) state.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `defaultException` | `Exception` | The default exception to return in the event that the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Success<T>`](OnixLabs.Core.Success-T) state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Exception>`. The underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the specified default exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Success<T>`](OnixLabs.Core.Success-T) state.

---

#### GetExceptionOrThrowAsync(CancellationToken)

```csharp
public static async Task<Exception> GetExceptionOrThrowAsync<T>(this Task<Result<T>> receiver, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or throws `InvalidOperationException` if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Success<T>`](OnixLabs.Core.Success-T) state.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Exception>`. The underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or throws `InvalidOperationException` if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Success<T>`](OnixLabs.Core.Success-T) state.

---

#### GetValueOrDefaultAsync(CancellationToken)

```csharp
public static async Task<T?> GetValueOrDefaultAsync<T>(this Task<Result<T>> receiver, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, if the underlying value is present; otherwise returns the default `T` value.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<T?>`. The underlying value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, if the underlying value is present; otherwise returns the default `T` value.

---

#### GetValueOrDefaultAsync(T, CancellationToken)

```csharp
public static async Task<T> GetValueOrDefaultAsync<T>(this Task<Result<T>> receiver, T defaultValue, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, if the underlying value is present; otherwise returns the specified default value.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `defaultValue` | `T` | The default value to return in the event that the underlying value is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<T>`. The underlying value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, if the underlying value is present; otherwise returns the specified default value.

---

#### GetValueOrNoneAsync(CancellationToken)

```csharp
public static async Task<Optional<T>> GetValueOrNoneAsync<T>(this Task<Result<T>> receiver, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously gets the [`Optional<T>`](OnixLabs.Core.Optional) value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, or [`Optional<T>.None`](OnixLabs.Core.Optional#none) if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Optional<T>>`. The [`Optional<T>`](OnixLabs.Core.Optional) value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, or [`Optional<T>.None`](OnixLabs.Core.Optional#none) if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state.

---

#### GetValueOrThrowAsync(CancellationToken)

```csharp
public static async Task<T> GetValueOrThrowAsync<T>(this Task<Result<T>> receiver, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance; otherwise throws the underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a failed stated.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<T>`. The underlying value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance; otherwise throws the underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a failed stated.

---

#### MatchAsync(Action&lt;T&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Result<T>> receiver, Action<T>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Action<T>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, Task&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Result<T>> receiver, Func<T, Task>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, ValueTask&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Result<T>> receiver, Func<T, ValueTask>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, Task&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Result<T>> receiver, Func<T, CancellationToken, Task>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, ValueTask&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Result<T>> receiver, Func<T, CancellationToken, ValueTask>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;Exception, Task&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Result<T>> receiver, Action<T>? success = null, Func<Exception, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Action<T>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;Exception, ValueTask&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Result<T>> receiver, Action<T>? success = null, Func<Exception, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Action<T>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;Exception, CancellationToken, Task&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Result<T>> receiver, Action<T>? success = null, Func<Exception, CancellationToken, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Action<T>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;Exception, CancellationToken, ValueTask&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Result<T>> receiver, Action<T>? success = null, Func<Exception, CancellationToken, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Action<T>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, Task&gt;?, Func&lt;Exception, Task&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Result<T>> receiver, Func<T, Task>? success = null, Func<Exception, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, ValueTask&gt;?, Func&lt;Exception, ValueTask&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Result<T>> receiver, Func<T, ValueTask>? success = null, Func<Exception, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, Task&gt;?, Func&lt;Exception, CancellationToken, Task&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Result<T>> receiver, Func<T, CancellationToken, Task>? success = null, Func<Exception, CancellationToken, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, ValueTask&gt;?, Func&lt;Exception, CancellationToken, ValueTask&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Result<T>> receiver, Func<T, CancellationToken, ValueTask>? success = null, Func<Exception, CancellationToken, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, TResult> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, Task&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, Task<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, ValueTask<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, CancellationToken, Task<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, CancellationToken, ValueTask<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;Exception, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, TResult> success, Func<Exception, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;Exception, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, TResult> success, Func<Exception, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;Exception, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, TResult> success, Func<Exception, CancellationToken, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;Exception, CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, TResult> success, Func<Exception, CancellationToken, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, Task&lt;TResult&gt;&gt;, Func&lt;Exception, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, Task<TResult>> success, Func<Exception, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, ValueTask<TResult>> success, Func<Exception, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;Exception, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, CancellationToken, Task<TResult>> success, Func<Exception, CancellationToken, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, CancellationToken, ValueTask<TResult>> success, Func<Exception, CancellationToken, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### SelectAsync(Action&lt;T&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectAsync<T>(this Task<Result<T>> receiver, Action<T> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Action<T>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;T, Task&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectAsync<T>(this Task<Result<T>> receiver, Func<T, Task> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, Task>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;T, ValueTask&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectAsync<T>(this Task<Result<T>> receiver, Func<T, ValueTask> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, ValueTask>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;T, CancellationToken, Task&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectAsync<T>(this Task<Result<T>> receiver, Func<T, CancellationToken, Task> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, Task>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;T, CancellationToken, ValueTask&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectAsync<T>(this Task<Result<T>> receiver, Func<T, CancellationToken, ValueTask> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, ValueTask>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, TResult> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, TResult>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, Task<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, Task<TResult>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, ValueTask<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, ValueTask<TResult>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, CancellationToken, Task<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, Task<TResult>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, CancellationToken, ValueTask<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, ValueTask<TResult>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync(Func&lt;T, Result&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectManyAsync<T>(this Task<Result<T>> receiver, Func<T, Result> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, Result>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;T, Task&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectManyAsync<T>(this Task<Result<T>> receiver, Func<T, Task<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, Task<Result>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;T, ValueTask&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectManyAsync<T>(this Task<Result<T>> receiver, Func<T, ValueTask<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, ValueTask<Result>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;T, CancellationToken, Task&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectManyAsync<T>(this Task<Result<T>> receiver, Func<T, CancellationToken, Task<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, Task<Result>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;T, CancellationToken, ValueTask&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result> SelectManyAsync<T>(this Task<Result<T>> receiver, Func<T, CancellationToken, ValueTask<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, ValueTask<Result>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, Result&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectManyAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, Result<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, Result<TResult>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, Task&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectManyAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, Task<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, Task<Result<TResult>>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectManyAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, ValueTask<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, ValueTask<Result<TResult>>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectManyAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, CancellationToken, Task<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, Task<Result<TResult>>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async Task<Result<TResult>> SelectManyAsync<T, TResult>(this Task<Result<T>> receiver, Func<T, CancellationToken, ValueTask<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, ValueTask<Result<TResult>>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### ThrowAsync(CancellationToken)

```csharp
public static async Task ThrowAsync<T>(this Task<Result<T>> receiver, CancellationToken cancellationToken = default)
```

Asynchronously throws the underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a failure state.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<T>>` | The current `Task<Result<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

### Task&lt;Result&lt;Optional&lt;T&gt;&gt;&gt; receiver

#### GetOptionalValueOrDefaultAsync(T, CancellationToken)

```csharp
public static async Task<T> GetOptionalValueOrDefaultAsync<T>(this Task<Result<Optional<T>>> receiver, T defaultValue, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously gets the underlying `T` value from the current [`Result<T>`](OnixLabs.Core.Result-T) of [`Optional<T>`](OnixLabs.Core.Optional), or returns the default value if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none).

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<Optional<T>>>` | The current `Task<Result<Optional<T>>>` instance. |
| `defaultValue` | `T` | The default value to return if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none). |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<T>`. The underlying `T` value from the current [`Result<T>`](OnixLabs.Core.Result-T) of [`Optional<T>`](OnixLabs.Core.Optional), or returns the default value if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none).

---

#### GetOptionalValueOrThrowAsync(CancellationToken)

```csharp
public static async Task<T> GetOptionalValueOrThrowAsync<T>(this Task<Result<Optional<T>>> receiver, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously gets the underlying `T` value from the current [`Result<T>`](OnixLabs.Core.Result-T) of [`Optional<T>`](OnixLabs.Core.Optional), or throws an exception if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none).

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<Optional<T>>>` | The current `Task<Result<Optional<T>>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<T>`. The underlying `T` value from the current [`Result<T>`](OnixLabs.Core.Result-T) of [`Optional<T>`](OnixLabs.Core.Optional), or throws an exception if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none).

---

#### GetValueOrNoneAsync(CancellationToken)

```csharp
public static async Task<Optional<T>> GetValueOrNoneAsync<T>(this Task<Result<Optional<T>>> receiver, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously gets the [`Optional<T>`](OnixLabs.Core.Optional) value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, or [`Optional<T>.None`](OnixLabs.Core.Optional#none) if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Result<Optional<T>>>` | The current `Task<Result<Optional<T>>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Optional<T>>`. The [`Optional<T>`](OnixLabs.Core.Optional) value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, or [`Optional<T>.None`](OnixLabs.Core.Optional#none) if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state.

---

### Task&lt;Failure&gt; receiver

#### ToTypedResultAsync&lt;TResult&gt;(CancellationToken)

```csharp
public static async Task<Failure<TResult>> ToTypedResultAsync<TResult>(this Task<Failure> receiver, CancellationToken cancellationToken = default)
```

Asynchronously obtains a new [`Failure<T>`](OnixLabs.Core.Failure-T) instance containing the current exception.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the [`Failure<T>`](OnixLabs.Core.Failure-T) to return. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Failure>` | The current `Task<Failure>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Failure<TResult>>`. A new [`Failure<T>`](OnixLabs.Core.Failure-T) instance containing the current exception.

---

### Task&lt;Failure&lt;T&gt;&gt; receiver

#### ToTypedResultAsync&lt;TResult&gt;(CancellationToken)

```csharp
public static async Task<Failure<TResult>> ToTypedResultAsync<T, TResult>(this Task<Failure<T>> receiver, CancellationToken cancellationToken = default)
```

Asynchronously obtains a new [`Failure<T>`](OnixLabs.Core.Failure-T) instance containing the current exception.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the current failure. |
| `TResult` | The underlying type of the [`Failure<T>`](OnixLabs.Core.Failure-T) to return. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Failure<T>>` | The current `Task<Failure<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Failure<TResult>>`. A new [`Failure<T>`](OnixLabs.Core.Failure-T) instance containing the current exception.

---

#### ToUntypedResultAsync(CancellationToken)

```csharp
public static async Task<Failure> ToUntypedResultAsync<T>(this Task<Failure<T>> receiver, CancellationToken cancellationToken = default)
```

Asynchronously obtains a new [`Failure`](OnixLabs.Core.Failure) instance containing the current exception.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the current failure. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Failure<T>>` | The current `Task<Failure<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Failure>`. A new [`Failure`](OnixLabs.Core.Failure) instance containing the current exception.

---

### ValueTask&lt;Result&gt; receiver

#### GetExceptionOrDefaultAsync(CancellationToken)

```csharp
public static async ValueTask<Exception?> GetExceptionOrDefaultAsync(this ValueTask<Result> receiver, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Failure`](OnixLabs.Core.Failure) state, or `null` if the current [`Result`](OnixLabs.Core.Result) is in a [`Success`](OnixLabs.Core.Success) state.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Exception?>`. The underlying exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Failure`](OnixLabs.Core.Failure) state, or `null` if the current [`Result`](OnixLabs.Core.Result) is in a [`Success`](OnixLabs.Core.Success) state.

---

#### GetExceptionOrDefaultAsync(Exception, CancellationToken)

```csharp
public static async ValueTask<Exception> GetExceptionOrDefaultAsync(this ValueTask<Result> receiver, Exception defaultException, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Failure`](OnixLabs.Core.Failure) state, or the specified default exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Success`](OnixLabs.Core.Success) state.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `defaultException` | `Exception` | The default exception to return in the event that the current [`Result`](OnixLabs.Core.Result) is in a [`Success`](OnixLabs.Core.Success) state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Exception>`. The underlying exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Failure`](OnixLabs.Core.Failure) state, or the specified default exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Success`](OnixLabs.Core.Success) state.

---

#### GetExceptionOrThrowAsync(CancellationToken)

```csharp
public static async ValueTask<Exception> GetExceptionOrThrowAsync(this ValueTask<Result> receiver, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Failure`](OnixLabs.Core.Failure) state, or throws `InvalidOperationException` if the current [`Result`](OnixLabs.Core.Result) is in a [`Success`](OnixLabs.Core.Success) state.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Exception>`. The underlying exception if the current [`Result`](OnixLabs.Core.Result) is in a [`Failure`](OnixLabs.Core.Failure) state, or throws `InvalidOperationException` if the current [`Result`](OnixLabs.Core.Result) is in a [`Success`](OnixLabs.Core.Success) state.

---

#### MatchAsync(Action?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync(this ValueTask<Result> receiver, Action? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Action?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;Task&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync(this ValueTask<Result> receiver, Func<Task>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;ValueTask&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync(this ValueTask<Result> receiver, Func<ValueTask>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;CancellationToken, Task&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync(this ValueTask<Result> receiver, Func<CancellationToken, Task>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<CancellationToken, Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;CancellationToken, ValueTask&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync(this ValueTask<Result> receiver, Func<CancellationToken, ValueTask>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Action?, Func&lt;Exception, Task&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync(this ValueTask<Result> receiver, Action? success = null, Func<Exception, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Action?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Action?, Func&lt;Exception, ValueTask&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync(this ValueTask<Result> receiver, Action? success = null, Func<Exception, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Action?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Action?, Func&lt;Exception, CancellationToken, Task&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync(this ValueTask<Result> receiver, Action? success = null, Func<Exception, CancellationToken, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Action?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Action?, Func&lt;Exception, CancellationToken, ValueTask&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync(this ValueTask<Result> receiver, Action? success = null, Func<Exception, CancellationToken, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Action?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;Task&gt;?, Func&lt;Exception, Task&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync(this ValueTask<Result> receiver, Func<Task>? success = null, Func<Exception, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;ValueTask&gt;?, Func&lt;Exception, ValueTask&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync(this ValueTask<Result> receiver, Func<ValueTask>? success = null, Func<Exception, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;CancellationToken, Task&gt;?, Func&lt;Exception, CancellationToken, Task&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync(this ValueTask<Result> receiver, Func<CancellationToken, Task>? success = null, Func<Exception, CancellationToken, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<CancellationToken, Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;CancellationToken, ValueTask&gt;?, Func&lt;Exception, CancellationToken, ValueTask&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync(this ValueTask<Result> receiver, Func<CancellationToken, ValueTask>? success = null, Func<Exception, CancellationToken, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;TResult&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<TResult>(this ValueTask<Result> receiver, Func<TResult> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;Task&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<TResult>(this ValueTask<Result> receiver, Func<Task<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<TResult>(this ValueTask<Result> receiver, Func<ValueTask<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<TResult>(this ValueTask<Result> receiver, Func<CancellationToken, Task<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;CancellationToken, ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<TResult>(this ValueTask<Result> receiver, Func<CancellationToken, ValueTask<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;TResult&gt;, Func&lt;Exception, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<TResult>(this ValueTask<Result> receiver, Func<TResult> success, Func<Exception, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;TResult&gt;, Func&lt;Exception, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<TResult>(this ValueTask<Result> receiver, Func<TResult> success, Func<Exception, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;TResult&gt;, Func&lt;Exception, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<TResult>(this ValueTask<Result> receiver, Func<TResult> success, Func<Exception, CancellationToken, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;TResult&gt;, Func&lt;Exception, CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<TResult>(this ValueTask<Result> receiver, Func<TResult> success, Func<Exception, CancellationToken, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<TResult>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;Task&lt;TResult&gt;&gt;, Func&lt;Exception, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<TResult>(this ValueTask<Result> receiver, Func<Task<TResult>> success, Func<Exception, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<TResult>(this ValueTask<Result> receiver, Func<ValueTask<TResult>> success, Func<Exception, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;Exception, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<TResult>(this ValueTask<Result> receiver, Func<CancellationToken, Task<TResult>> success, Func<Exception, CancellationToken, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;CancellationToken, ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<TResult>(this ValueTask<Result> receiver, Func<CancellationToken, ValueTask<TResult>> success, Func<Exception, CancellationToken, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result`](OnixLabs.Core.Result) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `success` | `Func<CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result`](OnixLabs.Core.Result) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result`](OnixLabs.Core.Result) instance is in a failed state.

---

#### SelectAsync(Action, CancellationToken)

```csharp
public static async ValueTask<Result> SelectAsync(this ValueTask<Result> receiver, Action selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Action` | The delegate to apply to current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;Task&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectAsync(this ValueTask<Result> receiver, Func<Task> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<Task>` | The delegate to apply to current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;ValueTask&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectAsync(this ValueTask<Result> receiver, Func<ValueTask> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<ValueTask>` | The delegate to apply to current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;CancellationToken, Task&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectAsync(this ValueTask<Result> receiver, Func<CancellationToken, Task> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<CancellationToken, Task>` | The delegate to apply to current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;CancellationToken, ValueTask&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectAsync(this ValueTask<Result> receiver, Func<CancellationToken, ValueTask> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<CancellationToken, ValueTask>` | The delegate to apply to current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectAsync<TResult>(this ValueTask<Result> receiver, Func<TResult> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<TResult>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectAsync<TResult>(this ValueTask<Result> receiver, Func<Task<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<Task<TResult>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectAsync<TResult>(this ValueTask<Result> receiver, Func<ValueTask<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<ValueTask<TResult>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectAsync<TResult>(this ValueTask<Result> receiver, Func<CancellationToken, Task<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<CancellationToken, Task<TResult>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectAsync<TResult>(this ValueTask<Result> receiver, Func<CancellationToken, ValueTask<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<CancellationToken, ValueTask<TResult>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync(Func&lt;Result&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectManyAsync(this ValueTask<Result> receiver, Func<Result> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<Result>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;Task&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectManyAsync(this ValueTask<Result> receiver, Func<Task<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<Task<Result>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;ValueTask&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectManyAsync(this ValueTask<Result> receiver, Func<ValueTask<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<ValueTask<Result>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;CancellationToken, Task&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectManyAsync(this ValueTask<Result> receiver, Func<CancellationToken, Task<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<CancellationToken, Task<Result>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;CancellationToken, ValueTask&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectManyAsync(this ValueTask<Result> receiver, Func<CancellationToken, ValueTask<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<CancellationToken, ValueTask<Result>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;Result&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectManyAsync<TResult>(this ValueTask<Result> receiver, Func<Result<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<Result<TResult>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;Task&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectManyAsync<TResult>(this ValueTask<Result> receiver, Func<Task<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<Task<Result<TResult>>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;ValueTask&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectManyAsync<TResult>(this ValueTask<Result> receiver, Func<ValueTask<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<ValueTask<Result<TResult>>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;CancellationToken, Task&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectManyAsync<TResult>(this ValueTask<Result> receiver, Func<CancellationToken, Task<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<CancellationToken, Task<Result<TResult>>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;CancellationToken, ValueTask&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectManyAsync<TResult>(this ValueTask<Result> receiver, Func<CancellationToken, ValueTask<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result`](OnixLabs.Core.Result) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `selector` | `Func<CancellationToken, ValueTask<Result<TResult>>>` | The delegate to apply to the current [`Result`](OnixLabs.Core.Result) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result`](OnixLabs.Core.Result) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### ThrowAsync(CancellationToken)

```csharp
public static async ValueTask ThrowAsync(this ValueTask<Result> receiver, CancellationToken cancellationToken = default)
```

Asynchronously throws the underlying exception if the current [`Result`](OnixLabs.Core.Result) is in a failure state.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result>` | The current `ValueTask<Result>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

### ValueTask&lt;Result&lt;T&gt;&gt; receiver

#### GetExceptionOrDefaultAsync(CancellationToken)

```csharp
public static async ValueTask<Exception?> GetExceptionOrDefaultAsync<T>(this ValueTask<Result<T>> receiver, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or `null` if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Success<T>`](OnixLabs.Core.Success-T) state.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Exception?>`. The underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or `null` if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Success<T>`](OnixLabs.Core.Success-T) state.

---

#### GetExceptionOrDefaultAsync(Exception, CancellationToken)

```csharp
public static async ValueTask<Exception> GetExceptionOrDefaultAsync<T>(this ValueTask<Result<T>> receiver, Exception defaultException, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the specified default exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Success<T>`](OnixLabs.Core.Success-T) state.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `defaultException` | `Exception` | The default exception to return in the event that the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Success<T>`](OnixLabs.Core.Success-T) state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Exception>`. The underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the specified default exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Success<T>`](OnixLabs.Core.Success-T) state.

---

#### GetExceptionOrThrowAsync(CancellationToken)

```csharp
public static async ValueTask<Exception> GetExceptionOrThrowAsync<T>(this ValueTask<Result<T>> receiver, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or throws `InvalidOperationException` if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Success<T>`](OnixLabs.Core.Success-T) state.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Exception>`. The underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or throws `InvalidOperationException` if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a [`Success<T>`](OnixLabs.Core.Success-T) state.

---

#### GetValueOrDefaultAsync(CancellationToken)

```csharp
public static async ValueTask<T?> GetValueOrDefaultAsync<T>(this ValueTask<Result<T>> receiver, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, if the underlying value is present; otherwise returns the default `T` value.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<T?>`. The underlying value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, if the underlying value is present; otherwise returns the default `T` value.

---

#### GetValueOrDefaultAsync(T, CancellationToken)

```csharp
public static async ValueTask<T> GetValueOrDefaultAsync<T>(this ValueTask<Result<T>> receiver, T defaultValue, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, if the underlying value is present; otherwise returns the specified default value.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `defaultValue` | `T` | The default value to return in the event that the underlying value is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<T>`. The underlying value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, if the underlying value is present; otherwise returns the specified default value.

---

#### GetValueOrNoneAsync(CancellationToken)

```csharp
public static async ValueTask<Optional<T>> GetValueOrNoneAsync<T>(this ValueTask<Result<T>> receiver, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously gets the [`Optional<T>`](OnixLabs.Core.Optional) value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, or [`Optional<T>.None`](OnixLabs.Core.Optional#none) if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Optional<T>>`. The [`Optional<T>`](OnixLabs.Core.Optional) value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, or [`Optional<T>.None`](OnixLabs.Core.Optional#none) if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state.

---

#### GetValueOrThrowAsync(CancellationToken)

```csharp
public static async ValueTask<T> GetValueOrThrowAsync<T>(this ValueTask<Result<T>> receiver, CancellationToken cancellationToken = default)
```

Asynchronously gets the underlying value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance; otherwise throws the underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a failed stated.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<T>`. The underlying value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance; otherwise throws the underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a failed stated.

---

#### MatchAsync(Action&lt;T&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Result<T>> receiver, Action<T>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Action<T>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, Task&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Result<T>> receiver, Func<T, Task>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, ValueTask&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Result<T>> receiver, Func<T, ValueTask>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, Task&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, Task>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, ValueTask&gt;?, Action&lt;Exception&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, ValueTask>? success = null, Action<Exception>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Action<Exception>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;Exception, Task&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Result<T>> receiver, Action<T>? success = null, Func<Exception, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Action<T>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;Exception, ValueTask&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Result<T>> receiver, Action<T>? success = null, Func<Exception, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Action<T>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;Exception, CancellationToken, Task&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Result<T>> receiver, Action<T>? success = null, Func<Exception, CancellationToken, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Action<T>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;Exception, CancellationToken, ValueTask&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Result<T>> receiver, Action<T>? success = null, Func<Exception, CancellationToken, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Action<T>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, Task&gt;?, Func&lt;Exception, Task&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Result<T>> receiver, Func<T, Task>? success = null, Func<Exception, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, ValueTask&gt;?, Func&lt;Exception, ValueTask&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Result<T>> receiver, Func<T, ValueTask>? success = null, Func<Exception, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, Task&gt;?, Func&lt;Exception, CancellationToken, Task&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, Task>? success = null, Func<Exception, CancellationToken, Task>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, ValueTask&gt;?, Func&lt;Exception, CancellationToken, ValueTask&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, ValueTask>? success = null, Func<Exception, CancellationToken, ValueTask>? failure = null, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask>?` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, TResult> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, Task&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, Task<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, ValueTask<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, Task<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, ValueTask<TResult>> success, Func<Exception, TResult> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;Exception, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, TResult> success, Func<Exception, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;Exception, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, TResult> success, Func<Exception, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;Exception, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, TResult> success, Func<Exception, CancellationToken, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;Exception, CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, TResult> success, Func<Exception, CancellationToken, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, TResult>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, Task&lt;TResult&gt;&gt;, Func&lt;Exception, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, Task<TResult>> success, Func<Exception, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, ValueTask<TResult>> success, Func<Exception, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;Exception, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, Task<TResult>> success, Func<Exception, CancellationToken, Task<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, Task<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;TResult&gt;&gt;, Func&lt;Exception, CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, ValueTask<TResult>> success, Func<Exception, CancellationToken, ValueTask<TResult>> failure, CancellationToken cancellationToken = default)
```

Asynchronously executes the delegate that matches the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `success` | `Func<T, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state. |
| `failure` | `Func<Exception, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `success` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a successful state; otherwise, returns the result of the `failure` delegate if the current [`Result<T>`](OnixLabs.Core.Result-T) instance is in a failed state.

---

#### SelectAsync(Action&lt;T&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectAsync<T>(this ValueTask<Result<T>> receiver, Action<T> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Action<T>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;T, Task&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectAsync<T>(this ValueTask<Result<T>> receiver, Func<T, Task> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, Task>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;T, ValueTask&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectAsync<T>(this ValueTask<Result<T>> receiver, Func<T, ValueTask> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, ValueTask>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;T, CancellationToken, Task&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectAsync<T>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, Task> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, Task>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync(Func&lt;T, CancellationToken, ValueTask&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectAsync<T>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, ValueTask> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, ValueTask>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, TResult> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, TResult>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, Task<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, Task<TResult>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, ValueTask<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, ValueTask<TResult>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, Task<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, Task<TResult>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, ValueTask<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, ValueTask<TResult>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync(Func&lt;T, Result&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectManyAsync<T>(this ValueTask<Result<T>> receiver, Func<T, Result> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, Result>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;T, Task&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectManyAsync<T>(this ValueTask<Result<T>> receiver, Func<T, Task<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, Task<Result>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;T, ValueTask&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectManyAsync<T>(this ValueTask<Result<T>> receiver, Func<T, ValueTask<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, ValueTask<Result>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;T, CancellationToken, Task&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectManyAsync<T>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, Task<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, Task<Result>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync(Func&lt;T, CancellationToken, ValueTask&lt;Result&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result> SelectManyAsync<T>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, ValueTask<Result>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, ValueTask<Result>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result>`. [`Success`](OnixLabs.Core.Success) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure`](OnixLabs.Core.Failure).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, Result&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectManyAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, Result<TResult>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, Result<TResult>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, Task&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectManyAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, Task<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, Task<Result<TResult>>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectManyAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, ValueTask<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, ValueTask<Result<TResult>>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectManyAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, Task<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, Task<Result<TResult>>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;Result&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Result<TResult>> SelectManyAsync<T, TResult>(this ValueTask<Result<T>> receiver, Func<T, CancellationToken, ValueTask<Result<TResult>>> selector, CancellationToken cancellationToken = default)
```

Asynchronously applies the provided selector delegate to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `selector` | `Func<T, CancellationToken, ValueTask<Result<TResult>>>` | The delegate to apply to the value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<TResult>>`. [`Success<T>`](OnixLabs.Core.Success-T) if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a successful state, and the delegate invocation is also successful; otherwise; [`Failure<T>`](OnixLabs.Core.Failure-T).

---

#### ThrowAsync(CancellationToken)

```csharp
public static async ValueTask ThrowAsync<T>(this ValueTask<Result<T>> receiver, CancellationToken cancellationToken = default)
```

Asynchronously throws the underlying exception if the current [`Result<T>`](OnixLabs.Core.Result-T) is in a failure state.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying result value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<T>>` | The current `ValueTask<Result<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

### ValueTask&lt;Result&lt;Optional&lt;T&gt;&gt;&gt; receiver

#### GetOptionalValueOrDefaultAsync(T, CancellationToken)

```csharp
public static async ValueTask<T> GetOptionalValueOrDefaultAsync<T>(this ValueTask<Result<Optional<T>>> receiver, T defaultValue, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously gets the underlying `T` value from the current [`Result<T>`](OnixLabs.Core.Result-T) of [`Optional<T>`](OnixLabs.Core.Optional), or returns the default value if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none).

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<Optional<T>>>` | The current `ValueTask<Result<Optional<T>>>` instance. |
| `defaultValue` | `T` | The default value to return if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none). |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<T>`. The underlying `T` value from the current [`Result<T>`](OnixLabs.Core.Result-T) of [`Optional<T>`](OnixLabs.Core.Optional), or returns the default value if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none).

---

#### GetOptionalValueOrThrowAsync(CancellationToken)

```csharp
public static async ValueTask<T> GetOptionalValueOrThrowAsync<T>(this ValueTask<Result<Optional<T>>> receiver, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously gets the underlying `T` value from the current [`Result<T>`](OnixLabs.Core.Result-T) of [`Optional<T>`](OnixLabs.Core.Optional), or throws an exception if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none).

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<Optional<T>>>` | The current `ValueTask<Result<Optional<T>>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<T>`. The underlying `T` value from the current [`Result<T>`](OnixLabs.Core.Result-T) of [`Optional<T>`](OnixLabs.Core.Optional), or throws an exception if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state, or the [`Optional<T>`](OnixLabs.Core.Optional) is [`Optional<T>.None`](OnixLabs.Core.Optional#none).

---

#### GetValueOrNoneAsync(CancellationToken)

```csharp
public static async ValueTask<Optional<T>> GetValueOrNoneAsync<T>(this ValueTask<Result<Optional<T>>> receiver, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously gets the [`Optional<T>`](OnixLabs.Core.Optional) value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, or [`Optional<T>.None`](OnixLabs.Core.Optional#none) if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Result<Optional<T>>>` | The current `ValueTask<Result<Optional<T>>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Optional<T>>`. The [`Optional<T>`](OnixLabs.Core.Optional) value of the current [`Result<T>`](OnixLabs.Core.Result-T) instance, or [`Optional<T>.None`](OnixLabs.Core.Optional#none) if the result is in a [`Failure<T>`](OnixLabs.Core.Failure-T) state.

---

### ValueTask&lt;Failure&gt; receiver

#### ToTypedResultAsync&lt;TResult&gt;(CancellationToken)

```csharp
public static async ValueTask<Failure<TResult>> ToTypedResultAsync<TResult>(this ValueTask<Failure> receiver, CancellationToken cancellationToken = default)
```

Asynchronously obtains a new [`Failure<T>`](OnixLabs.Core.Failure-T) instance containing the current exception.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `TResult` | The underlying type of the [`Failure<T>`](OnixLabs.Core.Failure-T) to return. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Failure>` | The current `ValueTask<Failure>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Failure<TResult>>`. A new [`Failure<T>`](OnixLabs.Core.Failure-T) instance containing the current exception.

---

### ValueTask&lt;Failure&lt;T&gt;&gt; receiver

#### ToTypedResultAsync&lt;TResult&gt;(CancellationToken)

```csharp
public static async ValueTask<Failure<TResult>> ToTypedResultAsync<T, TResult>(this ValueTask<Failure<T>> receiver, CancellationToken cancellationToken = default)
```

Asynchronously obtains a new [`Failure<T>`](OnixLabs.Core.Failure-T) instance containing the current exception.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the current failure. |
| `TResult` | The underlying type of the [`Failure<T>`](OnixLabs.Core.Failure-T) to return. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Failure<T>>` | The current `ValueTask<Failure<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Failure<TResult>>`. A new [`Failure<T>`](OnixLabs.Core.Failure-T) instance containing the current exception.

---

#### ToUntypedResultAsync(CancellationToken)

```csharp
public static async ValueTask<Failure> ToUntypedResultAsync<T>(this ValueTask<Failure<T>> receiver, CancellationToken cancellationToken = default)
```

Asynchronously obtains a new [`Failure`](OnixLabs.Core.Failure) instance containing the current exception.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the current failure. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Failure<T>>` | The current `ValueTask<Failure<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Failure>`. A new [`Failure`](OnixLabs.Core.Failure) instance containing the current exception.

---

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [Result](OnixLabs.Core.Result)
- [Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [Optional&lt;T&gt;](OnixLabs.Core.Optional)
- [OptionalExtensions](OnixLabs.Core.OptionalExtensions)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
