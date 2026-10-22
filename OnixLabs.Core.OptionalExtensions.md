# OptionalExtensions Class

Provides extension methods for [`Optional<T>`](OnixLabs.Core.Optional) instances — asynchronous combinators over `Task<Optional<T>>` and `ValueTask<Optional<T>>` that mirror the instance API of `Optional<T>`.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `OptionalExtensions` |

## Definition

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class OptionalExtensions
```

> **Note**
> `OptionalExtensions` is decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, so the class itself is hidden from IntelliSense completion lists. Its extension methods are fully callable; they appear on their receiver types at the call site as normal.

## Remarks

All members are declared in C# 14 *extension blocks* over `Task<Optional<T>>` and `ValueTask<Optional<T>>` (both with `T : notnull`). Each member is shown below in its equivalent classic static-extension-method form, with the block's receiver as the leading `this` parameter named `receiver`; at the call site they are invoked as instance methods on the receiver.

Each member awaits the receiver and then applies the corresponding member of [`Optional<T>`](OnixLabs.Core.Optional): `GetValueOrDefaultAsync`, `GetValueOrThrowAsync`, `MatchAsync`, `SelectAsync`, `SelectManyAsync`, and `ToResultAsync`. This lets an optional-producing asynchronous operation be consumed or composed without an intermediate `await` expression.

The return type follows the receiver: members on `Task<Optional<T>>` return `Task` or `Task<…>`, and members on `ValueTask<Optional<T>>` return `ValueTask` or `ValueTask<…>`. `MatchAsync`, `SelectAsync`, and `SelectManyAsync` accept synchronous delegates, `Task`-returning delegates, and `ValueTask`-returning delegates, each with and without a `CancellationToken` parameter. Every member accepts a trailing `CancellationToken cancellationToken = default`, *the token to monitor for cancellation requests*.

> **Overload resolution note**
> Where both a `Task`-returning and a `ValueTask`-returning delegate overload exist, an `async` lambda (or a lambda whose body is only a `throw` expression) is convertible to both delegate types, so the call is ambiguous and fails with compiler error CS0121. Give the lambda an explicit return type to select an overload, for example `async Task<Result> (_) => ...` or `async ValueTask (value) => ...`. Method groups and non-`async` lambdas that return an existing `Task`/`ValueTask` resolve without annotation.

## Examples

### Awaiting a Task&lt;Optional&lt;T&gt;&gt;

```csharp
using OnixLabs.Core;

Task<Optional<User>> lookup = repository.FindUserAsync(id); // returns Task<Optional<User>>

string name = await lookup.MatchAsync(
    some: user => user.Name,
    none: () => "(unknown)");
```

### Composing with async selectors

```csharp
Optional<Profile> profile = await repository
    .FindUserAsync(id)
    .SelectManyAsync(async Task<Optional<Profile>> (user) => await profiles.FindAsync(user.Id));
```

### Converting to a Result

```csharp
Result<Optional<User>> result = await lookup.ToResultAsync();
```

## Methods

The methods are grouped by receiver type. Select a method to view its full signature and parameters.

### Extensions on Task&lt;Optional&lt;T&gt;&gt;

Each member awaits the `Task` (observing `cancellationToken`) and delegates to the corresponding member of [`Optional<T>`](OnixLabs.Core.Optional). All members return `Task` or `Task<…>`.

| Method | Returns | Description |
| --- | --- | --- |
| [`GetValueOrDefaultAsync(CancellationToken)`](#getvalueordefaultasynccancellationtoken) | `Task<T?>` | Asynchronously gets the underlying value of the current `Optional<T>` instance, if the underlying value is present; otherwise, returns the default `T` value. |
| [`GetValueOrDefaultAsync(T, CancellationToken)`](#getvalueordefaultasynct-cancellationtoken) | `Task<T>` | Asynchronously gets the underlying value of the current `Optional<T>` instance, if the underlying value is present; otherwise, returns the specified default value. |
| [`GetValueOrThrowAsync(CancellationToken)`](#getvalueorthrowasynccancellationtoken) | `Task<T>` | Asynchronously gets the underlying value of the current `Optional<T>` instance, if the underlying value is present; otherwise, throws an `InvalidOperationException` exception. |
| [`MatchAsync(Action<T>?, Action?, CancellationToken)`](#matchasyncactiont-action-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: synchronous; `none`: synchronous. |
| [`MatchAsync(Func<T, Task>?, Action?, CancellationToken)`](#matchasyncfunct-task-action-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `Task`-returning; `none`: synchronous. |
| [`MatchAsync(Func<T, ValueTask>?, Action?, CancellationToken)`](#matchasyncfunct-valuetask-action-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `ValueTask`-returning; `none`: synchronous. |
| [`MatchAsync(Func<T, CancellationToken, Task>?, Action?, CancellationToken)`](#matchasyncfunct-cancellationtoken-task-action-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `Task`-returning (cancellable); `none`: synchronous. |
| [`MatchAsync(Func<T, CancellationToken, ValueTask>?, Action?, CancellationToken)`](#matchasyncfunct-cancellationtoken-valuetask-action-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `ValueTask`-returning (cancellable); `none`: synchronous. |
| [`MatchAsync(Action<T>?, Func<Task>?, CancellationToken)`](#matchasyncactiont-functask-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: synchronous; `none`: `Task`-returning. |
| [`MatchAsync(Action<T>?, Func<ValueTask>?, CancellationToken)`](#matchasyncactiont-funcvaluetask-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: synchronous; `none`: `ValueTask`-returning. |
| [`MatchAsync(Action<T>?, Func<CancellationToken, Task>?, CancellationToken)`](#matchasyncactiont-funccancellationtoken-task-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: synchronous; `none`: `Task`-returning (cancellable). |
| [`MatchAsync(Action<T>?, Func<CancellationToken, ValueTask>?, CancellationToken)`](#matchasyncactiont-funccancellationtoken-valuetask-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: synchronous; `none`: `ValueTask`-returning (cancellable). |
| [`MatchAsync(Func<T, Task>?, Func<Task>?, CancellationToken)`](#matchasyncfunct-task-functask-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `Task`-returning; `none`: `Task`-returning. |
| [`MatchAsync(Func<T, ValueTask>?, Func<ValueTask>?, CancellationToken)`](#matchasyncfunct-valuetask-funcvaluetask-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `ValueTask`-returning; `none`: `ValueTask`-returning. |
| [`MatchAsync(Func<T, CancellationToken, Task>?, Func<CancellationToken, Task>?, CancellationToken)`](#matchasyncfunct-cancellationtoken-task-funccancellationtoken-task-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `Task`-returning (cancellable); `none`: `Task`-returning (cancellable). |
| [`MatchAsync(Func<T, CancellationToken, ValueTask>?, Func<CancellationToken, ValueTask>?, CancellationToken)`](#matchasyncfunct-cancellationtoken-valuetask-funccancellationtoken-valuetask-cancellationtoken) | `Task` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `ValueTask`-returning (cancellable); `none`: `ValueTask`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<TResult>, CancellationToken)`](#matchasynctresultfunct-tresult-functresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: synchronous; `none`: synchronous. |
| [`MatchAsync<TResult>(Func<T, Task<TResult>>, Func<TResult>, CancellationToken)`](#matchasynctresultfunct-tasktresult-functresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `Task`-returning; `none`: synchronous. |
| [`MatchAsync<TResult>(Func<T, ValueTask<TResult>>, Func<TResult>, CancellationToken)`](#matchasynctresultfunct-valuetasktresult-functresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `ValueTask`-returning; `none`: synchronous. |
| [`MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, Func<TResult>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-tasktresult-functresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `Task`-returning (cancellable); `none`: synchronous. |
| [`MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, Func<TResult>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-valuetasktresult-functresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `ValueTask`-returning (cancellable); `none`: synchronous. |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-functasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: synchronous; `none`: `Task`-returning. |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-funcvaluetasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: synchronous; `none`: `ValueTask`-returning. |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-funccancellationtoken-tasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: synchronous; `none`: `Task`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<CancellationToken, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-funccancellationtoken-valuetasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: synchronous; `none`: `ValueTask`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, Task<TResult>>, Func<Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-tasktresult-functasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `Task`-returning; `none`: `Task`-returning. |
| [`MatchAsync<TResult>(Func<T, ValueTask<TResult>>, Func<ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-valuetasktresult-funcvaluetasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `ValueTask`-returning; `none`: `ValueTask`-returning. |
| [`MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, Func<CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-tasktresult-funccancellationtoken-tasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `Task`-returning (cancellable); `none`: `Task`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, Func<CancellationToken, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-valuetasktresult-funccancellationtoken-valuetasktresult-cancellationtoken) | `Task<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `ValueTask`-returning (cancellable); `none`: `ValueTask`-returning (cancellable). |
| [`SelectAsync<TResult>(Func<T, TResult>, CancellationToken)`](#selectasynctresultfunct-tresult-cancellationtoken) | `Task<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: synchronous. |
| [`SelectAsync<TResult>(Func<T, Task<TResult>>, CancellationToken)`](#selectasynctresultfunct-tasktresult-cancellationtoken) | `Task<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectAsync<TResult>(Func<T, ValueTask<TResult>>, CancellationToken)`](#selectasynctresultfunct-valuetasktresult-cancellationtoken) | `Task<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, CancellationToken)`](#selectasynctresultfunct-cancellationtoken-tasktresult-cancellationtoken) | `Task<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, CancellationToken)`](#selectasynctresultfunct-cancellationtoken-valuetasktresult-cancellationtoken) | `Task<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`SelectManyAsync<TResult>(Func<T, Optional<TResult>>, CancellationToken)`](#selectmanyasynctresultfunct-optionaltresult-cancellationtoken) | `Task<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: synchronous. |
| [`SelectManyAsync<TResult>(Func<T, Task<Optional<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-taskoptionaltresult-cancellationtoken) | `Task<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectManyAsync<TResult>(Func<T, ValueTask<Optional<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-valuetaskoptionaltresult-cancellationtoken) | `Task<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectManyAsync<TResult>(Func<T, CancellationToken, Task<Optional<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-cancellationtoken-taskoptionaltresult-cancellationtoken) | `Task<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectManyAsync<TResult>(Func<T, CancellationToken, ValueTask<Optional<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-cancellationtoken-valuetaskoptionaltresult-cancellationtoken) | `Task<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`ToResultAsync(CancellationToken)`](#toresultasynccancellationtoken) | `Task<Result<Optional<T>>>` | Asynchronously wraps the current `Optional<T>` instance into new, successful `Result<T>` instance. |

---

### Extensions on ValueTask&lt;Optional&lt;T&gt;&gt;

Each member awaits the `ValueTask` (observing `cancellationToken`) and delegates to the corresponding member of [`Optional<T>`](OnixLabs.Core.Optional). All members return `ValueTask` or `ValueTask<…>`.

| Method | Returns | Description |
| --- | --- | --- |
| [`GetValueOrDefaultAsync(CancellationToken)`](#getvalueordefaultasynccancellationtoken-1) | `ValueTask<T?>` | Asynchronously gets the underlying value of the current `Optional<T>` instance, if the underlying value is present; otherwise, returns the default `T` value. |
| [`GetValueOrDefaultAsync(T, CancellationToken)`](#getvalueordefaultasynct-cancellationtoken-1) | `ValueTask<T>` | Asynchronously gets the underlying value of the current `Optional<T>` instance, if the underlying value is present; otherwise, returns the specified default value. |
| [`GetValueOrThrowAsync(CancellationToken)`](#getvalueorthrowasynccancellationtoken-1) | `ValueTask<T>` | Asynchronously gets the underlying value of the current `Optional<T>` instance, if the underlying value is present; otherwise, throws an `InvalidOperationException` exception. |
| [`MatchAsync(Action<T>?, Action?, CancellationToken)`](#matchasyncactiont-action-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: synchronous; `none`: synchronous. |
| [`MatchAsync(Func<T, Task>?, Action?, CancellationToken)`](#matchasyncfunct-task-action-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `Task`-returning; `none`: synchronous. |
| [`MatchAsync(Func<T, ValueTask>?, Action?, CancellationToken)`](#matchasyncfunct-valuetask-action-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `ValueTask`-returning; `none`: synchronous. |
| [`MatchAsync(Func<T, CancellationToken, Task>?, Action?, CancellationToken)`](#matchasyncfunct-cancellationtoken-task-action-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `Task`-returning (cancellable); `none`: synchronous. |
| [`MatchAsync(Func<T, CancellationToken, ValueTask>?, Action?, CancellationToken)`](#matchasyncfunct-cancellationtoken-valuetask-action-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `ValueTask`-returning (cancellable); `none`: synchronous. |
| [`MatchAsync(Action<T>?, Func<Task>?, CancellationToken)`](#matchasyncactiont-functask-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: synchronous; `none`: `Task`-returning. |
| [`MatchAsync(Action<T>?, Func<ValueTask>?, CancellationToken)`](#matchasyncactiont-funcvaluetask-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: synchronous; `none`: `ValueTask`-returning. |
| [`MatchAsync(Action<T>?, Func<CancellationToken, Task>?, CancellationToken)`](#matchasyncactiont-funccancellationtoken-task-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: synchronous; `none`: `Task`-returning (cancellable). |
| [`MatchAsync(Action<T>?, Func<CancellationToken, ValueTask>?, CancellationToken)`](#matchasyncactiont-funccancellationtoken-valuetask-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: synchronous; `none`: `ValueTask`-returning (cancellable). |
| [`MatchAsync(Func<T, Task>?, Func<Task>?, CancellationToken)`](#matchasyncfunct-task-functask-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `Task`-returning; `none`: `Task`-returning. |
| [`MatchAsync(Func<T, ValueTask>?, Func<ValueTask>?, CancellationToken)`](#matchasyncfunct-valuetask-funcvaluetask-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `ValueTask`-returning; `none`: `ValueTask`-returning. |
| [`MatchAsync(Func<T, CancellationToken, Task>?, Func<CancellationToken, Task>?, CancellationToken)`](#matchasyncfunct-cancellationtoken-task-funccancellationtoken-task-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `Task`-returning (cancellable); `none`: `Task`-returning (cancellable). |
| [`MatchAsync(Func<T, CancellationToken, ValueTask>?, Func<CancellationToken, ValueTask>?, CancellationToken)`](#matchasyncfunct-cancellationtoken-valuetask-funccancellationtoken-valuetask-cancellationtoken-1) | `ValueTask` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance. Delegates — `some`: `ValueTask`-returning (cancellable); `none`: `ValueTask`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<TResult>, CancellationToken)`](#matchasynctresultfunct-tresult-functresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: synchronous; `none`: synchronous. |
| [`MatchAsync<TResult>(Func<T, Task<TResult>>, Func<TResult>, CancellationToken)`](#matchasynctresultfunct-tasktresult-functresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `Task`-returning; `none`: synchronous. |
| [`MatchAsync<TResult>(Func<T, ValueTask<TResult>>, Func<TResult>, CancellationToken)`](#matchasynctresultfunct-valuetasktresult-functresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `ValueTask`-returning; `none`: synchronous. |
| [`MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, Func<TResult>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-tasktresult-functresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `Task`-returning (cancellable); `none`: synchronous. |
| [`MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, Func<TResult>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-valuetasktresult-functresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `ValueTask`-returning (cancellable); `none`: synchronous. |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-functasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: synchronous; `none`: `Task`-returning. |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-funcvaluetasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: synchronous; `none`: `ValueTask`-returning. |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-funccancellationtoken-tasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: synchronous; `none`: `Task`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, TResult>, Func<CancellationToken, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-tresult-funccancellationtoken-valuetasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: synchronous; `none`: `ValueTask`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, Task<TResult>>, Func<Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-tasktresult-functasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `Task`-returning; `none`: `Task`-returning. |
| [`MatchAsync<TResult>(Func<T, ValueTask<TResult>>, Func<ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-valuetasktresult-funcvaluetasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `ValueTask`-returning; `none`: `ValueTask`-returning. |
| [`MatchAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, Func<CancellationToken, Task<TResult>>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-tasktresult-funccancellationtoken-tasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `Task`-returning (cancellable); `none`: `Task`-returning (cancellable). |
| [`MatchAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, Func<CancellationToken, ValueTask<TResult>>, CancellationToken)`](#matchasynctresultfunct-cancellationtoken-valuetasktresult-funccancellationtoken-valuetasktresult-cancellationtoken-1) | `ValueTask<TResult>` | Asynchronously executes the delegate that matches the value of the current `Optional<T>` instance and returns its result. Delegates — `some`: `ValueTask`-returning (cancellable); `none`: `ValueTask`-returning (cancellable). |
| [`SelectAsync<TResult>(Func<T, TResult>, CancellationToken)`](#selectasynctresultfunct-tresult-cancellationtoken-1) | `ValueTask<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: synchronous. |
| [`SelectAsync<TResult>(Func<T, Task<TResult>>, CancellationToken)`](#selectasynctresultfunct-tasktresult-cancellationtoken-1) | `ValueTask<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectAsync<TResult>(Func<T, ValueTask<TResult>>, CancellationToken)`](#selectasynctresultfunct-valuetasktresult-cancellationtoken-1) | `ValueTask<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectAsync<TResult>(Func<T, CancellationToken, Task<TResult>>, CancellationToken)`](#selectasynctresultfunct-cancellationtoken-tasktresult-cancellationtoken-1) | `ValueTask<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectAsync<TResult>(Func<T, CancellationToken, ValueTask<TResult>>, CancellationToken)`](#selectasynctresultfunct-cancellationtoken-valuetasktresult-cancellationtoken-1) | `ValueTask<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`SelectManyAsync<TResult>(Func<T, Optional<TResult>>, CancellationToken)`](#selectmanyasynctresultfunct-optionaltresult-cancellationtoken-1) | `ValueTask<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: synchronous. |
| [`SelectManyAsync<TResult>(Func<T, Task<Optional<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-taskoptionaltresult-cancellationtoken-1) | `ValueTask<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `Task`-returning. |
| [`SelectManyAsync<TResult>(Func<T, ValueTask<Optional<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-valuetaskoptionaltresult-cancellationtoken-1) | `ValueTask<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `ValueTask`-returning. |
| [`SelectManyAsync<TResult>(Func<T, CancellationToken, Task<Optional<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-cancellationtoken-taskoptionaltresult-cancellationtoken-1) | `ValueTask<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `Task`-returning (cancellable). |
| [`SelectManyAsync<TResult>(Func<T, CancellationToken, ValueTask<Optional<TResult>>>, CancellationToken)`](#selectmanyasynctresultfunct-cancellationtoken-valuetaskoptionaltresult-cancellationtoken-1) | `ValueTask<Optional<TResult>>` | Asynchronously applies the provided selector delegate to the value of the current `Optional<T>` instance. Delegates — `selector`: `ValueTask`-returning (cancellable). |
| [`ToResultAsync(CancellationToken)`](#toresultasynccancellationtoken-1) | `ValueTask<Result<Optional<T>>>` | Asynchronously wraps the current `Optional<T>` instance into new, successful `Result<T>` instance. |

---

## Method Details

### Task&lt;Optional&lt;T&gt;&gt; receiver

#### GetValueOrDefaultAsync(CancellationToken)

```csharp
public static async Task<T?> GetValueOrDefaultAsync<T>(this Task<Optional<T>> receiver, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously gets the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance, if the underlying value is present; otherwise, returns the default `T` value.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<T?>`. The underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance, if the underlying value is present; otherwise, returns the default `T` value.

---

#### GetValueOrDefaultAsync(T, CancellationToken)

```csharp
public static async Task<T> GetValueOrDefaultAsync<T>(this Task<Optional<T>> receiver, T defaultValue, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously gets the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance, if the underlying value is present; otherwise, returns the specified default value.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `defaultValue` | `T` | The default value to return in the event that the underlying value is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<T>`. The underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance, if the underlying value is present; otherwise, returns the specified default value.

---

#### GetValueOrThrowAsync(CancellationToken)

```csharp
public static async Task<T> GetValueOrThrowAsync<T>(this Task<Optional<T>> receiver, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously gets the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance, if the underlying value is present; otherwise, throws an `InvalidOperationException` exception.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<T>`. The underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance, if the underlying value is present; otherwise, throws an `InvalidOperationException` exception.

---

#### MatchAsync(Action&lt;T&gt;?, Action?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Optional<T>> receiver, Action<T>? some = null, Action? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Action<T>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Action?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, Task&gt;?, Action?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Optional<T>> receiver, Func<T, Task>? some = null, Action? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Action?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, ValueTask&gt;?, Action?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Optional<T>> receiver, Func<T, ValueTask>? some = null, Action? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Action?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, Task&gt;?, Action?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Optional<T>> receiver, Func<T, CancellationToken, Task>? some = null, Action? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Action?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, ValueTask&gt;?, Action?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Optional<T>> receiver, Func<T, CancellationToken, ValueTask>? some = null, Action? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Action?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;Task&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Optional<T>> receiver, Action<T>? some = null, Func<Task>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Action<T>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;ValueTask&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Optional<T>> receiver, Action<T>? some = null, Func<ValueTask>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Action<T>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;CancellationToken, Task&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Optional<T>> receiver, Action<T>? some = null, Func<CancellationToken, Task>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Action<T>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;CancellationToken, ValueTask&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Optional<T>> receiver, Action<T>? some = null, Func<CancellationToken, ValueTask>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Action<T>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, Task&gt;?, Func&lt;Task&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Optional<T>> receiver, Func<T, Task>? some = null, Func<Task>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, ValueTask&gt;?, Func&lt;ValueTask&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Optional<T>> receiver, Func<T, ValueTask>? some = null, Func<ValueTask>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, Task&gt;?, Func&lt;CancellationToken, Task&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Optional<T>> receiver, Func<T, CancellationToken, Task>? some = null, Func<CancellationToken, Task>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, ValueTask&gt;?, Func&lt;CancellationToken, ValueTask&gt;?, CancellationToken)

```csharp
public static async Task MatchAsync<T>(this Task<Optional<T>> receiver, Func<T, CancellationToken, ValueTask>? some = null, Func<CancellationToken, ValueTask>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task`. A `Task` that represents the asynchronous operation.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, TResult> some, Func<TResult> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, Task&lt;TResult&gt;&gt;, Func&lt;TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, Task<TResult>> some, Func<TResult> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;TResult&gt;&gt;, Func&lt;TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, ValueTask<TResult>> some, Func<TResult> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, CancellationToken, Task<TResult>> some, Func<TResult> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;TResult&gt;&gt;, Func&lt;TResult&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, CancellationToken, ValueTask<TResult>> some, Func<TResult> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, TResult> some, Func<Task<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, TResult> some, Func<ValueTask<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, TResult> some, Func<CancellationToken, Task<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, TResult> some, Func<CancellationToken, ValueTask<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, Task&lt;TResult&gt;&gt;, Func&lt;Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, Task<TResult>> some, Func<Task<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;TResult&gt;&gt;, Func&lt;ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, ValueTask<TResult>> some, Func<ValueTask<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, CancellationToken, Task<TResult>> some, Func<CancellationToken, Task<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;TResult&gt;&gt;, Func&lt;CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<TResult> MatchAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, CancellationToken, ValueTask<TResult>> some, Func<CancellationToken, ValueTask<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, CancellationToken)

```csharp
public static async Task<Optional<TResult>> SelectAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, TResult> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `selector` | `Func<T, TResult>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Optional<TResult>> SelectAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, Task<TResult>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `selector` | `Func<T, Task<TResult>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Optional<TResult>> SelectAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, ValueTask<TResult>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `selector` | `Func<T, ValueTask<TResult>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Optional<TResult>> SelectAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, CancellationToken, Task<TResult>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `selector` | `Func<T, CancellationToken, Task<TResult>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Optional<TResult>> SelectAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, CancellationToken, ValueTask<TResult>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `selector` | `Func<T, CancellationToken, ValueTask<TResult>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, Optional&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async Task<Optional<TResult>> SelectManyAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, Optional<TResult>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `selector` | `Func<T, Optional<TResult>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, Task&lt;Optional&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async Task<Optional<TResult>> SelectManyAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, Task<Optional<TResult>>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `selector` | `Func<T, Task<Optional<TResult>>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;Optional&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async Task<Optional<TResult>> SelectManyAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, ValueTask<Optional<TResult>>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `selector` | `Func<T, ValueTask<Optional<TResult>>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;Optional&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async Task<Optional<TResult>> SelectManyAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, CancellationToken, Task<Optional<TResult>>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `selector` | `Func<T, CancellationToken, Task<Optional<TResult>>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;Optional&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async Task<Optional<TResult>> SelectManyAsync<T, TResult>(this Task<Optional<T>> receiver, Func<T, CancellationToken, ValueTask<Optional<TResult>>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `selector` | `Func<T, CancellationToken, ValueTask<Optional<TResult>>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### ToResultAsync(CancellationToken)

```csharp
public static async Task<Result<Optional<T>>> ToResultAsync<T>(this Task<Optional<T>> receiver, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously wraps the current [`Optional<T>`](OnixLabs.Core.Optional) instance into new, successful [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `Task<Optional<T>>` | The current `Task<Optional<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `Task<Result<Optional<T>>>`. A new, successful [`Result<T>`](OnixLabs.Core.Result-T) instance containing the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

---

### ValueTask&lt;Optional&lt;T&gt;&gt; receiver

#### GetValueOrDefaultAsync(CancellationToken)

```csharp
public static async ValueTask<T?> GetValueOrDefaultAsync<T>(this ValueTask<Optional<T>> receiver, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously gets the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance, if the underlying value is present; otherwise, returns the default `T` value.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<T?>`. The underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance, if the underlying value is present; otherwise, returns the default `T` value.

---

#### GetValueOrDefaultAsync(T, CancellationToken)

```csharp
public static async ValueTask<T> GetValueOrDefaultAsync<T>(this ValueTask<Optional<T>> receiver, T defaultValue, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously gets the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance, if the underlying value is present; otherwise, returns the specified default value.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `defaultValue` | `T` | The default value to return in the event that the underlying value is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<T>`. The underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance, if the underlying value is present; otherwise, returns the specified default value.

---

#### GetValueOrThrowAsync(CancellationToken)

```csharp
public static async ValueTask<T> GetValueOrThrowAsync<T>(this ValueTask<Optional<T>> receiver, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously gets the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance, if the underlying value is present; otherwise, throws an `InvalidOperationException` exception.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<T>`. The underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance, if the underlying value is present; otherwise, throws an `InvalidOperationException` exception.

---

#### MatchAsync(Action&lt;T&gt;?, Action?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Optional<T>> receiver, Action<T>? some = null, Action? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Action<T>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Action?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, Task&gt;?, Action?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Optional<T>> receiver, Func<T, Task>? some = null, Action? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Action?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, ValueTask&gt;?, Action?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Optional<T>> receiver, Func<T, ValueTask>? some = null, Action? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Action?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, Task&gt;?, Action?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Optional<T>> receiver, Func<T, CancellationToken, Task>? some = null, Action? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Action?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, ValueTask&gt;?, Action?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Optional<T>> receiver, Func<T, CancellationToken, ValueTask>? some = null, Action? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Action?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;Task&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Optional<T>> receiver, Action<T>? some = null, Func<Task>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Action<T>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;ValueTask&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Optional<T>> receiver, Action<T>? some = null, Func<ValueTask>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Action<T>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;CancellationToken, Task&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Optional<T>> receiver, Action<T>? some = null, Func<CancellationToken, Task>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Action<T>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Action&lt;T&gt;?, Func&lt;CancellationToken, ValueTask&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Optional<T>> receiver, Action<T>? some = null, Func<CancellationToken, ValueTask>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Action<T>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, Task&gt;?, Func&lt;Task&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Optional<T>> receiver, Func<T, Task>? some = null, Func<Task>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, ValueTask&gt;?, Func&lt;ValueTask&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Optional<T>> receiver, Func<T, ValueTask>? some = null, Func<ValueTask>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, Task&gt;?, Func&lt;CancellationToken, Task&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Optional<T>> receiver, Func<T, CancellationToken, Task>? some = null, Func<CancellationToken, Task>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, Task>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync(Func&lt;T, CancellationToken, ValueTask&gt;?, Func&lt;CancellationToken, ValueTask&gt;?, CancellationToken)

```csharp
public static async ValueTask MatchAsync<T>(this ValueTask<Optional<T>> receiver, Func<T, CancellationToken, ValueTask>? some = null, Func<CancellationToken, ValueTask>? none = null, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, ValueTask>?` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask`. A `ValueTask` that represents the asynchronous operation.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, TResult> some, Func<TResult> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, Task&lt;TResult&gt;&gt;, Func&lt;TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, Task<TResult>> some, Func<TResult> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;TResult&gt;&gt;, Func&lt;TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, ValueTask<TResult>> some, Func<TResult> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, CancellationToken, Task<TResult>> some, Func<TResult> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;TResult&gt;&gt;, Func&lt;TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, CancellationToken, ValueTask<TResult>> some, Func<TResult> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, TResult> some, Func<Task<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, TResult> some, Func<ValueTask<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, TResult> some, Func<CancellationToken, Task<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, Func&lt;CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, TResult> some, Func<CancellationToken, ValueTask<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, TResult>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, Task&lt;TResult&gt;&gt;, Func&lt;Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, Task<TResult>> some, Func<Task<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;TResult&gt;&gt;, Func&lt;ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, ValueTask<TResult>> some, Func<ValueTask<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, Func&lt;CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, CancellationToken, Task<TResult>> some, Func<CancellationToken, Task<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, Task<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### MatchAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;TResult&gt;&gt;, Func&lt;CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<TResult> MatchAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, CancellationToken, ValueTask<TResult>> some, Func<CancellationToken, ValueTask<TResult>> none, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously executes the delegate that matches the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance and returns its result.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the matching delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `some` | `Func<T, CancellationToken, ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present. |
| `none` | `Func<CancellationToken, ValueTask<TResult>>` | The delegate to execute when the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<TResult>`. The result of the `some` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is present; otherwise, returns the result of the `none` delegate if the underlying value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance is absent.

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, TResult&gt;, CancellationToken)

```csharp
public static async ValueTask<Optional<TResult>> SelectAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, TResult> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `selector` | `Func<T, TResult>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Optional<TResult>> SelectAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, Task<TResult>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `selector` | `Func<T, Task<TResult>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Optional<TResult>> SelectAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, ValueTask<TResult>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `selector` | `Func<T, ValueTask<TResult>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Optional<TResult>> SelectAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, CancellationToken, Task<TResult>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `selector` | `Func<T, CancellationToken, Task<TResult>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Optional<TResult>> SelectAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, CancellationToken, ValueTask<TResult>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `selector` | `Func<T, CancellationToken, ValueTask<TResult>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, Optional&lt;TResult&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Optional<TResult>> SelectManyAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, Optional<TResult>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `selector` | `Func<T, Optional<TResult>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, Task&lt;Optional&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Optional<TResult>> SelectManyAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, Task<Optional<TResult>>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `selector` | `Func<T, Task<Optional<TResult>>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, ValueTask&lt;Optional&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Optional<TResult>> SelectManyAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, ValueTask<Optional<TResult>>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `selector` | `Func<T, ValueTask<Optional<TResult>>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, Task&lt;Optional&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Optional<TResult>> SelectManyAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, CancellationToken, Task<Optional<TResult>>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `selector` | `Func<T, CancellationToken, Task<Optional<TResult>>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### SelectManyAsync&lt;TResult&gt;(Func&lt;T, CancellationToken, ValueTask&lt;Optional&lt;TResult&gt;&gt;&gt;, CancellationToken)

```csharp
public static async ValueTask<Optional<TResult>> SelectManyAsync<T, TResult>(this ValueTask<Optional<T>> receiver, Func<T, CancellationToken, ValueTask<Optional<TResult>>> selector, CancellationToken cancellationToken = default) where T : notnull where TResult : notnull
```

Asynchronously applies the provided selector delegate to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |
| `TResult` | The underlying type of the result produced by the selector delegate. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `selector` | `Func<T, CancellationToken, ValueTask<Optional<TResult>>>` | The delegate to apply to the value of the current [`Optional<T>`](OnixLabs.Core.Optional) instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Optional<TResult>>`. A new [`Optional<TResult>`](OnixLabs.Core.Optional) instance containing the result of the delegate if the current [`Optional<T>`](OnixLabs.Core.Optional) instance has an underlying value; otherwise, [`Optional<TResult>.None`](OnixLabs.Core.Optional#none).

---

#### ToResultAsync(CancellationToken)

```csharp
public static async ValueTask<Result<Optional<T>>> ToResultAsync<T>(this ValueTask<Optional<T>> receiver, CancellationToken cancellationToken = default) where T : notnull
```

Asynchronously wraps the current [`Optional<T>`](OnixLabs.Core.Optional) instance into new, successful [`Result<T>`](OnixLabs.Core.Result-T) instance.

**Type Parameters**

| Type Parameter | Description |
| --- | --- |
| `T` | The type of the underlying optional value. |

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `receiver` | `ValueTask<Optional<T>>` | The current `ValueTask<Optional<T>>` instance. |
| `cancellationToken` | `CancellationToken` | The token to monitor for cancellation requests. |

**Returns** — `ValueTask<Result<Optional<T>>>`. A new, successful [`Result<T>`](OnixLabs.Core.Result-T) instance containing the current [`Optional<T>`](OnixLabs.Core.Optional) instance.

---

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [Optional&lt;T&gt;](OnixLabs.Core.Optional)
- [Some&lt;T&gt;](OnixLabs.Core.Some)
- [None&lt;T&gt;](OnixLabs.Core.None)
- [ResultExtensions](OnixLabs.Core.ResultExtensions)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
