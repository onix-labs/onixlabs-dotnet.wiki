# CriteriaSpecification&lt;T&gt; Class

Represents a concrete specification that wraps a supplied `Expression<Func<T, bool>>` directly, without requiring a dedicated derived class.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Specification<T>`](OnixLabs.Core.Specification) → `CriteriaSpecification<T>` |

## Definition

```csharp
public class CriteriaSpecification<T>(Expression<Func<T, bool>> criteria) : Specification<T>
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The underlying type of the subject to which the specification applies. |

## Remarks

`CriteriaSpecification<T>` is the simplest way to create a specification: pass an expression to the primary constructor and the type exposes it as [`Criteria`](#criteria). It is useful when a rule does not warrant its own named class.

`CriteriaSpecification<T>` is also used internally by the [`And(Specification<T>)`](OnixLabs.Core.Specification#andspecificationt), [`Or(Specification<T>)`](OnixLabs.Core.Specification#orspecificationt), and [`Not()`](OnixLabs.Core.Specification#not) combinators of [`Specification<T>`](OnixLabs.Core.Specification) — each combinator constructs a `CriteriaSpecification<T>` whose expression is the composed or negated form of the operand expressions, so composed specifications remain fully translatable by a LINQ provider.

Because `CriteriaSpecification<T>` inherits all combinators from [`Specification<T>`](OnixLabs.Core.Specification), a wrapped expression composes with derived specifications and other `CriteriaSpecification<T>` instances identically.

## Examples

### Wrapping an expression directly

```csharp
using System;
using System.Linq.Expressions;
using OnixLabs.Core;

public sealed record Customer(string Name, int Age, bool IsActive);

Specification<Customer> isAdult = new CriteriaSpecification<Customer>(customer => customer.Age >= 18);

bool result = isAdult.IsSatisfiedBy(new Customer("Alice", 30, true)); // true
```

### Composing wrapped specifications

```csharp
Specification<Customer> isAdult  = new CriteriaSpecification<Customer>(c => c.Age >= 18);
Specification<Customer> isActive = new CriteriaSpecification<Customer>(c => c.IsActive);

// Wrapped specifications compose just like derived ones.
Specification<Customer> activeAdult = isAdult.And(isActive);

bool result = activeAdult.IsSatisfiedBy(new Customer("Bob", 40, true)); // true
```

### Mixing with derived specifications

```csharp
public sealed class IsAdultSpecification : Specification<Customer>
{
    public override Expression<Func<Customer, bool>> Criteria => c => c.Age >= 18;
}

Specification<Customer> isActive = new CriteriaSpecification<Customer>(c => c.IsActive);
Specification<Customer> activeAdult = new IsAdultSpecification().And(isActive);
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
| [`Criteria`](#criteria) | `Expression<Func<T, bool>>` | Gets the wrapped expression criteria of the current specification. |

### Criteria

```csharp
public override Expression<Func<T, bool>> Criteria { get; }
```

Gets the expression criteria supplied to the constructor. Overrides [`Specification<T>.Criteria`](OnixLabs.Core.Specification#criteria).

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [Specification&lt;T&gt;](OnixLabs.Core.Specification)
- [OnixLabs.Core.Linq](OnixLabs.Core.Linq)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
