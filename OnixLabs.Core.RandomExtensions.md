# RandomExtensions Class

Extension methods for [`Random`](https://learn.microsoft.com/dotnet/api/system.random) instances.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `RandomExtensions` |

## Definition

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class RandomExtensions
```

> **Note**
> This class is decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, which keeps the container class itself out of IntelliSense lists while its extension methods remain fully usable on the receiver types. Bring the methods into scope with `using OnixLabs.Core;`.

## Remarks

`RandomExtensions` augments `System.Random` with collection-aware helpers. The `Next<T>` overload selects a uniformly distributed element from any `IReadOnlyList<T>`, complementing the BCL's built-in numeric `Next` methods.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Next<T>(IReadOnlyList<T>)`](#nexttireadonlylistt) | `T` | Obtains a random element from the specified read-only list. |

### Next&lt;T&gt;(IReadOnlyList&lt;T&gt;)

```csharp
public T Next<T>(IReadOnlyList<T> items)
```

Obtains a random element from the specified [`IReadOnlyList<T>`](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist-1) items, selecting a uniformly distributed index in the range `[0, items.Count)`.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `IReadOnlyList<T>` | The items from which to obtain a random element. |

**Returns** — A random element from the specified items.

```csharp
string[] colors = ["Red", "Green", "Blue"];
string picked = Random.Shared.Next(colors);
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.ArrayExtensions](OnixLabs.Core.ArrayExtensions)
- [OnixLabs.Core.DateTimeExtensions](OnixLabs.Core.DateTimeExtensions)
- [OnixLabs.Core.ComparableExtensions](OnixLabs.Core.ComparableExtensions)
- [OnixLabs.Core.ISpanParsableExtensions](OnixLabs.Core.ISpanParsableExtensions)
- [OnixLabs.Core.ObjectExtensions](OnixLabs.Core.ObjectExtensions)
- [OnixLabs.Core.ReadOnlySequenceExtensions](OnixLabs.Core.ReadOnlySequenceExtensions)
- [OnixLabs.Core.ReadOnlySpanExtensions](OnixLabs.Core.ReadOnlySpanExtensions)
- [OnixLabs.Core.StringExtensions](OnixLabs.Core.StringExtensions)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
