# OnixLabs.Core.Collections Namespace

The `OnixLabs.Core.Collections` namespace provides factory helpers for constructing mutable and immutable collections through a single, uniform naming convention, together with a comparer-normalising extension. The `IEqualityComparerExtensions` class resides in the nested `OnixLabs.Core.Collections.Generic` namespace.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Collections`, `OnixLabs.Core.Collections.Generic` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |

## Remarks

The [`Collection`](OnixLabs.Core.Collections.Collection) class makes collection construction read consistently regardless of the target type: each factory comes in an `Empty…` flavour (an empty collection of the named type) and an `…Of` flavour (a collection populated with the supplied items). [`IEqualityComparerExtensions`](OnixLabs.Core.Collections.Generic.IEqualityComparerExtensions) resolves an optional, possibly-`null` [`IEqualityComparer<T>`](https://learn.microsoft.com/dotnet/api/system.collections.generic.iequalitycomparer-1) to a concrete comparer, and is used throughout the [LINQ extensions](OnixLabs.Core.Linq) to normalise comparer arguments.

Bring the namespace into scope with `using OnixLabs.Core.Collections;` (and `using OnixLabs.Core.Collections.Generic;` for the comparer extension).

## Types in this namespace

| Type | Description |
| --- | --- |
| [Collection](OnixLabs.Core.Collections.Collection) | A `static` factory class that creates empty or pre-populated instances of the standard mutable and immutable collection types. |
| [IEqualityComparerExtensions](OnixLabs.Core.Collections.Generic.IEqualityComparerExtensions) | A `static` class (in `OnixLabs.Core.Collections.Generic`) that resolves an optional `IEqualityComparer<T>` to a concrete comparer. |

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.Linq](OnixLabs.Core.Linq)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
</content>
