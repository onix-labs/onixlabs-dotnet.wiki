# IQueryableExtensions Class

Provides LINQ-like extension methods for [`IQueryable<T>`](https://learn.microsoft.com/dotnet/api/system.linq.iqueryable-1) instances, enabling specification-based filtering that can be translated by query providers such as Entity Framework.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Linq` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `IQueryableExtensions` |

## Definition

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class IQueryableExtensions
```

> **Note**
> `IQueryableExtensions` is decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`. Although the class is `public`, it is hidden from IntelliSense completion lists so that only the extension methods themselves appear on their receiver types. Bring the extensions into scope with `using OnixLabs.Core.Linq;`.
>
> This class uses a C# 14 *extension block* (`extension<T>(IQueryable<T> queryable) { ... }`), so the receiver type appears in the block declaration rather than as a `this` parameter. The signatures shown below are the call-site signatures as consumed by user code.

## Remarks

These extensions filter a queryable source using the [`Specification<T>`](OnixLabs.Core.Specification) pattern. Because they pass the specification's `Criteria` expression tree directly to the underlying provider (via `IQueryable<T>.Where(Expression<Func<T, bool>>)`), the filter can be translated to SQL or another query language by providers such as Entity Framework rather than evaluated in memory.

To compose complex filter criteria, combine specifications with their `And`, `Or`, and `Not` combinators — which in turn delegate to [`ExpressionExtensions`](OnixLabs.Core.Linq.ExpressionExtensions) — before passing the result to these methods.

For equivalent filtering over in-memory `IEnumerable<T>` sequences, see [`IEnumerableExtensions`](OnixLabs.Core.Linq.IEnumerableExtensions).

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Where(Specification<T>)`](#wherespecificationt) | `IQueryable<T>` | Filters by a specification. |
| [`WhereNot(Specification<T>)`](#wherenotspecificationt) | `IQueryable<T>` | Filters by a negated specification. |

## Examples

```csharp
using OnixLabs.Core;
using OnixLabs.Core.Linq;
using System.Linq;

Specification<Person> adults = new CriteriaSpecification<Person>(p => p.Age >= 18);

IQueryable<Person> query   = people.AsQueryable().Where(adults);
IQueryable<Person> minors  = people.AsQueryable().WhereNot(adults);
```

---

### Where(Specification&lt;T&gt;)

```csharp
public IQueryable<T> Where(Specification<T> specification)
```

Filters a sequence of values based on a [`Specification<T>`](OnixLabs.Core.Specification), passing its `Criteria` expression to the query provider.

| Parameter | Type | Description |
| --- | --- | --- |
| `specification` | `Specification<T>` | The specification to filter by. |

**Returns** — An `IQueryable<T>` containing elements that satisfy the specification.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current `IQueryable<T>` or `specification` is `null`. |

---

### WhereNot(Specification&lt;T&gt;)

```csharp
public IQueryable<T> WhereNot(Specification<T> specification)
```

Filters a sequence of values based on a negated [`Specification<T>`](OnixLabs.Core.Specification), passing the negated `Criteria` expression to the query provider.

| Parameter | Type | Description |
| --- | --- | --- |
| `specification` | `Specification<T>` | The specification to filter by. |

**Returns** — An `IQueryable<T>` containing elements that satisfy the negated specification.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current `IQueryable<T>` or `specification` is `null`. |

---

## See Also

- [OnixLabs.Core.Linq](OnixLabs.Core.Linq) (namespace overview)
- [ExpressionExtensions](OnixLabs.Core.Linq.ExpressionExtensions)
- [IEnumerableExtensions](OnixLabs.Core.Linq.IEnumerableExtensions)
- [OnixLabs.Core.Specification](OnixLabs.Core.Specification)
- [OnixLabs.Core.Optional](OnixLabs.Core.Optional)
- [OnixLabs.Core.Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
