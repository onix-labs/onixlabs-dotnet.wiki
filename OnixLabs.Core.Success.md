# Success Class

Represents a successful, non-generic result.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Result`](OnixLabs.Core.Result) → `Success` |
| **Implements** | `IValueEquatable<Result>` |

## Definition

```csharp
public sealed class Success : Result
```

`Success` has no public constructor; obtain the shared instance via [`Result.Success()`](OnixLabs.Core.Result#success). All successful non-generic results share a single singleton instance — there is nothing to distinguish one success from another, so allocating multiple instances would be wasteful.

`Success` is one of exactly two sealed derivations of [`Result`](OnixLabs.Core.Result). The other is [`Failure`](OnixLabs.Core.Failure). Because [`Result`](OnixLabs.Core.Result) is a `closed` class, a C# 15 `switch` over `Success` and `Failure` is exhaustive without a discard arm.

## Remarks

`Success` represents the outcome of an operation that completed without throwing an exception. Because it carries no payload, it is effectively a unit type: the only information it conveys is that the operation succeeded.

All `Success` instances compare equal to one another. [`Result.GetHashCode`](OnixLabs.Core.Result#gethashcode) returns `0` for a `Success`, and [`Result.ToString`](OnixLabs.Core.Result#tostring) returns `string.Empty`.

`Success` inherits the full combinator API — [`Select`](OnixLabs.Core.Result#selectaction), [`SelectMany`](OnixLabs.Core.Result#selectmanyfuncresult), [`Match`](OnixLabs.Core.Result#matchaction-actionexception), [`Throw`](OnixLabs.Core.Result#throw), and their async variants — from [`Result`](OnixLabs.Core.Result). When the current instance is a `Success`, those combinators execute their delegate; when cast to [`Failure`](OnixLabs.Core.Failure), they short-circuit. See the [`Result`](OnixLabs.Core.Result) page for the complete inherited member list.

To promote an untyped `Success` to a typed `Success<TResult>`, use [`ToTypedResult<TResult>(TResult)`](#totypedresulttresulttresult).

## Examples

### Obtaining a Success

```csharp
using OnixLabs.Core;

// Via the factory method (returns the singleton).
Success success = Result.Success();

// Via Result.Of — returns Success when the action does not throw.
Result result = Result.Of(() => File.Delete("/tmp/scratch.txt"));
Console.WriteLine(result.IsSuccess); // True
```

### Promoting to a typed Success

```csharp
using OnixLabs.Core;

Success untyped = Result.Success();
Success<int> typed = untyped.ToTypedResult(42);
Console.WriteLine(typed.IsSuccess); // True
```

### Pattern matching against Success

```csharp
using OnixLabs.Core;

Result result = Result.Of(DoWork);

if (result is Success)
    Console.WriteLine("Work completed successfully.");
```

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToTypedResult<TResult>(TResult)`](#totypedresulttresulttresult) | `Success<TResult>` | Promotes this success to a typed success carrying the specified value. |

### ToTypedResult&lt;TResult&gt;(TResult)

```csharp
public Success<TResult> ToTypedResult<TResult>(TResult value)
```

Obtains a new `Success<TResult>` containing the specified value, promoting an untyped success to a typed one. This is the bridge from the non-generic result model to the generic [Result&lt;T&gt;](OnixLabs.Core.Result-T) model.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `TResult` | The underlying successful result value. |

**Returns** — A new `Success<TResult>` containing `value`.

## See Also

- [Result](OnixLabs.Core.Result)
- [Failure](OnixLabs.Core.Failure)
- [Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [ResultExtensions](OnixLabs.Core.ResultExtensions)
- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
