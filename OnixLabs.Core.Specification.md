# Specification&lt;T&gt; Class

Represents the base class for the **specification pattern**: an encapsulated, named, reusable predicate over a subject type `T`, expressed as a LINQ-compatible `Expression<Func<T, bool>>` so that the same rule can be evaluated in memory or translated into a database query.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Specification<T>` |
| **Derived** | [`CriteriaSpecification<T>`](#criteriaspecificationt-class) |

## Definition

```csharp
public abstract class Specification<T>
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The underlying type of the subject to which the specification applies. |

## Remarks

A specification encapsulates a business rule as an object. The rule itself is exposed by the abstract [`Criteria`](#criteria) property as an `Expression<Func<T, bool>>` rather than a compiled `Func<T, bool>`. Storing the rule as an *expression tree* is what makes the pattern useful beyond a simple predicate:

- **In-memory evaluation** — call [`IsSatisfiedBy(T)`](#issatisfiedbyt) to test a single subject. The expression is compiled to a delegate on first use and cached, so repeated calls do not recompile.
- **`IQueryable` translation** — because [`Criteria`](#criteria) is an expression tree, it can be passed directly to LINQ providers such as Entity Framework Core (`dbSet.Where(spec.Criteria)`), where it is translated into SQL and executed in the database rather than in memory.

Specifications are **composable**. The logical combinators [`And`](#andspecificationt), [`Or`](#orspecificationt) and [`Not`](#not) each return a new `Specification<T>` whose `Criteria` is the corresponding combination of the operand expressions. Because composition happens at the expression-tree level (via the `And`/`Or`/`Not` expression extensions in [OnixLabs.Core.Linq](OnixLabs.Core.Linq)), the composed specification remains fully translatable by a LINQ provider.

Two static identity specifications are provided:

- [`Empty`](#empty) — always evaluates to `true`; the identity element for AND composition.
- [`Never`](#never) — always evaluates to `false`; the identity element for OR composition.

The static [`And(params IEnumerable<Specification<T>>)`](#andparams-ienumerablespecificationt) and [`Or(params IEnumerable<Specification<T>>)`](#orparams-ienumerablespecificationt) overloads fold a collection of specifications into one, returning [`Empty`](#empty) or [`Never`](#never) respectively when the collection is empty.

> **Note**
> The compiled criteria are cached in a `Lazy<Func<T, bool>>` that uses double-checked locking, so the expression is compiled exactly once even under concurrent access.

To define a concrete specification, either derive from `Specification<T>` and override [`Criteria`](#criteria), or construct a [`CriteriaSpecification<T>`](#criteriaspecificationt-class) directly from an expression.

## Examples

### Defining specifications by deriving from the base class

```csharp
using System;
using System.Linq.Expressions;
using OnixLabs.Core;

public sealed record Customer(string Name, int Age, bool IsActive);

public sealed class IsAdultSpecification : Specification<Customer>
{
    public override Expression<Func<Customer, bool>> Criteria => customer => customer.Age >= 18;
}

public sealed class IsActiveSpecification : Specification<Customer>
{
    public override Expression<Func<Customer, bool>> Criteria => customer => customer.IsActive;
}
```

### Evaluating a single subject in memory

```csharp
Customer customer = new("Alice", 30, IsActive: true);

Specification<Customer> isAdult = new IsAdultSpecification();

bool result = isAdult.IsSatisfiedBy(customer); // true
```

### Composing specifications

```csharp
Specification<Customer> isAdult = new IsAdultSpecification();
Specification<Customer> isActive = new IsActiveSpecification();

// Logical AND, OR and NOT each produce a new specification.
Specification<Customer> activeAdult = isAdult.And(isActive);
Specification<Customer> minorOrInactive = isAdult.Not().Or(isActive.Not());

bool isActiveAdult = activeAdult.IsSatisfiedBy(new Customer("Bob", 40, true)); // true
```

### Translating to a database query with IQueryable

Because the rule is exposed as an expression tree, it can be handed straight to a LINQ provider for server-side evaluation.

```csharp
Specification<Customer> activeAdult = new IsAdultSpecification().And(new IsActiveSpecification());

// EF Core translates the criteria expression into SQL.
IQueryable<Customer> query = dbContext.Customers.Where(activeAdult.Criteria);
```

### Folding a collection of specifications

```csharp
Specification<Customer>[] rules =
[
    new IsAdultSpecification(),
    new IsActiveSpecification()
];

Specification<Customer> all = Specification<Customer>.And(rules);
Specification<Customer> any = Specification<Customer>.Or(rules);

// And(...) over an empty collection returns Specification<Customer>.Empty (always true).
// Or(...)  over an empty collection returns Specification<Customer>.Never (always false).
```

## Constructors

| Constructor | Description |
| --- | --- |
| [`Specification()`](#specification) | Initializes a new instance of the `Specification<T>` class. Protected; called from a derived type's constructor. |

### Specification()

```csharp
protected Specification()
```

Initializes a new instance of the `Specification<T>` class, preparing the lazily compiled criteria delegate used by [`IsSatisfiedBy(T)`](#issatisfiedbyt).

## Fields

| Field | Type | Description |
| --- | --- | --- |
| [`Empty`](#empty) | `Specification<T>` | The specification that always evaluates to `true`. |
| [`Never`](#never) | `Specification<T>` | The specification that always evaluates to `false`. |

### Empty

```csharp
public static readonly Specification<T> Empty
```

The empty specification, which always evaluates to `true`. Serves as the identity element for [`And(params IEnumerable<Specification<T>>)`](#andparams-ienumerablespecificationt).

### Never

```csharp
public static readonly Specification<T> Never
```

The never specification, which always evaluates to `false`. Serves as the identity element for [`Or(params IEnumerable<Specification<T>>)`](#orparams-ienumerablespecificationt).

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Criteria`](#criteria) | `Expression<Func<T, bool>>` | Gets the underlying expression criteria of the current specification. |

### Criteria

```csharp
public abstract Expression<Func<T, bool>> Criteria { get; }
```

Gets the underlying expression criteria of the current specification. Returning an expression tree (rather than a compiled delegate) allows the criteria to be composed with other specifications and translated by LINQ providers such as Entity Framework Core into a query.

## Methods

### Static Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`And(params IEnumerable<Specification<T>>)`](#andparams-ienumerablespecificationt) | `Specification<T>` | Combines multiple specifications using a logical AND operation. |
| [`Or(params IEnumerable<Specification<T>>)`](#orparams-ienumerablespecificationt) | `Specification<T>` | Combines multiple specifications using a logical OR operation. |

### Instance Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`And(Specification<T>)`](#andspecificationt) | `Specification<T>` | Combines the current specification with another using a logical AND operation. |
| [`Or(Specification<T>)`](#orspecificationt) | `Specification<T>` | Combines the current specification with another using a logical OR operation. |
| [`Not()`](#not) | `Specification<T>` | Negates the current specification's logic using a logical NOT operation. |
| [`IsSatisfiedBy(T)`](#issatisfiedbyt) | `bool` | Evaluates whether the specified subject satisfies the current specification. |

---

### And(params IEnumerable&lt;Specification&lt;T&gt;&gt;)

```csharp
public static Specification<T> And(params IEnumerable<Specification<T>> specifications)
```

Combines multiple specifications using a logical AND operation.

| Parameter | Type | Description |
| --- | --- | --- |
| `specifications` | `IEnumerable<Specification<T>>` | A collection of specifications to combine. |

**Returns** — A combined specification that evaluates to `true` if all the provided specifications are satisfied, or [`Empty`](#empty) (always `true`) if no specifications are provided.

### Or(params IEnumerable&lt;Specification&lt;T&gt;&gt;)

```csharp
public static Specification<T> Or(params IEnumerable<Specification<T>> specifications)
```

Combines multiple specifications using a logical OR operation.

| Parameter | Type | Description |
| --- | --- | --- |
| `specifications` | `IEnumerable<Specification<T>>` | A collection of specifications to combine. |

**Returns** — A combined specification that evaluates to `true` if any of the provided specifications are satisfied, or [`Never`](#never) (always `false`) if no specifications are provided.

### And(Specification&lt;T&gt;)

```csharp
public Specification<T> And(Specification<T> other)
```

Combines the current specification with another using a logical AND operation.

| Parameter | Type | Description |
| --- | --- | --- |
| `other` | `Specification<T>` | The other specification to combine with. |

**Returns** — A combined specification that evaluates to `true` if both specifications are satisfied; otherwise, `false`.

### Or(Specification&lt;T&gt;)

```csharp
public Specification<T> Or(Specification<T> other)
```

Combines the current specification with another using a logical OR operation.

| Parameter | Type | Description |
| --- | --- | --- |
| `other` | `Specification<T>` | The other specification to combine with. |

**Returns** — A combined specification that evaluates to `true` if either specification is satisfied; otherwise, `false`.

### Not()

```csharp
public Specification<T> Not()
```

Creates a specification that negates the current specification's logic using a logical NOT operation.

**Returns** — A specification that evaluates to `true` if the current specification is not satisfied; otherwise, `false`.

### IsSatisfiedBy(T)

```csharp
public bool IsSatisfiedBy(T subject)
```

Evaluates whether the specified subject satisfies the current specification. On first invocation the [`Criteria`](#criteria) expression is compiled into a delegate, which is then cached for subsequent calls.

| Parameter | Type | Description |
| --- | --- | --- |
| `subject` | `T` | The subject to evaluate. |

**Returns** — `true` if the subject satisfies the specification; otherwise, `false`.

---

# CriteriaSpecification&lt;T&gt; Class

Represents a specification that wraps a supplied `Expression<Func<T, bool>>` criteria directly, without requiring a dedicated derived class.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Specification<T>`](#specificationt-class) → `CriteriaSpecification<T>` |

## Definition

```csharp
public class CriteriaSpecification<T>(Expression<Func<T, bool>> criteria) : Specification<T>
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The underlying type of the subject to which the specification applies. |

## Remarks

`CriteriaSpecification<T>` is the simplest way to create a specification: pass an expression to the primary constructor and the type exposes it as [`Criteria`](#criteria-1). It is useful when a rule does not warrant its own named class, and it is the base used internally to implement the [`And`](#andspecificationt), [`Or`](#orspecificationt) and [`Not`](#not) combinators of [`Specification<T>`](#specificationt-class).

## Examples

### Wrapping an expression directly

```csharp
using System;
using System.Linq.Expressions;
using OnixLabs.Core;

public sealed record Customer(string Name, int Age, bool IsActive);

Specification<Customer> isAdult = new CriteriaSpecification<Customer>(customer => customer.Age >= 18);

bool result = isAdult.IsSatisfiedBy(new Customer("Alice", 30, true)); // true

// Wrapped specifications compose just like derived ones.
Specification<Customer> activeAdult = isAdult
    .And(new CriteriaSpecification<Customer>(customer => customer.IsActive));
```

## Constructors

| Constructor | Description |
| --- | --- |
| [`CriteriaSpecification(Expression<Func<T, bool>>)`](#criteriaspecificationexpressionfunct-bool) | Initializes a new instance of the `CriteriaSpecification<T>` class with the specified criteria. |

### CriteriaSpecification(Expression&lt;Func&lt;T, bool&gt;&gt;)

```csharp
public CriteriaSpecification(Expression<Func<T, bool>> criteria)
```

Initializes a new instance of the `CriteriaSpecification<T>` class that wraps the specified expression criteria.

| Parameter | Type | Description |
| --- | --- | --- |
| `criteria` | `Expression<Func<T, bool>>` | The expression criteria to wrap. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Criteria`](#criteria-1) | `Expression<Func<T, bool>>` | Gets the wrapped expression criteria of the current specification. |

### Criteria

```csharp
public override Expression<Func<T, bool>> Criteria { get; }
```

Gets the expression criteria supplied to the constructor. Overrides [`Specification<T>.Criteria`](#criteria).

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.Linq](OnixLabs.Core.Linq)
- [OnixLabs.Core.Preconditions](OnixLabs.Core.Preconditions)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
