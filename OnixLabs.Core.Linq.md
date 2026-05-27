# OnixLabs.Core.Linq Namespace

The `OnixLabs.Core.Linq` namespace provides LINQ-like extension methods for composing predicate expressions, querying enumerable sequences, and filtering queryable sources.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Linq` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |

## Remarks

All three classes are declared `[EditorBrowsable(EditorBrowsableState.Never)]`, so although they are `public`, their extension methods are hidden from IntelliSense completion lists; they are intended to be discovered through documentation and used as natural extensions of the underlying types.

Many of the enumerable extensions accept a `null` receiver — methods such as `ForEach`, `GetContentHashCode`, `JoinToString`, and `ToCollectionString` treat `null` as an empty sequence, while methods that must enumerate to produce a meaningful answer throw `ArgumentNullException` via the [Preconditions](OnixLabs.Core.Preconditions) guards. The `*OrNone` query methods return [`Optional<T>`](OnixLabs.Core.Optional) and [`Result<Optional<T>>`](OnixLabs.Core.Result-T), and the `Where(Specification<T>)` overloads bridge to the [`Specification<T>`](OnixLabs.Core.Specification) pattern that [`ExpressionExtensions`](OnixLabs.Core.Linq.ExpressionExtensions) helps compose.

Bring the namespace into scope with `using OnixLabs.Core.Linq;`.

## Types in this namespace

| Type | Description |
| --- | --- |
| [ExpressionExtensions](OnixLabs.Core.Linq.ExpressionExtensions) | Combines and negates boolean predicate expressions (`Expression<Func<T, bool>>`). |
| [IEnumerableExtensions](OnixLabs.Core.Linq.IEnumerableExtensions) | LINQ-like helpers for non-generic `IEnumerable` and generic `IEnumerable<T>` sequences. |
| [IQueryableExtensions](OnixLabs.Core.Linq.IQueryableExtensions) | Specification-based filtering for `IQueryable<T>`. |

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.Specification](OnixLabs.Core.Specification)
- [OnixLabs.Core.Optional](OnixLabs.Core.Optional)
- [OnixLabs.Core.Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
</content>
