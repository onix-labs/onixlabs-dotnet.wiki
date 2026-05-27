# OnixLabs.Core.Linq Namespace

The `OnixLabs.Core.Linq` namespace provides LINQ-like extension methods for predicate expressions, enumerable sequences, and queryable sources.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Linq` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |

## Types in this namespace

This namespace contains three `static` extension classes:

- [`ExpressionExtensions`](#expressionextensions-class) — combines and negates boolean predicate expressions (`Expression<Func<T, bool>>`).
- [`IEnumerableExtensions`](#ienumerableextensions-class) — LINQ-like helpers for both non-generic [`IEnumerable`](https://learn.microsoft.com/dotnet/api/system.collections.ienumerable) and generic [`IEnumerable<T>`](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1) sequences.
- [`IQueryableExtensions`](#iqueryableextensions-class) — specification-based filtering for [`IQueryable<T>`](https://learn.microsoft.com/dotnet/api/system.linq.iqueryable-1).

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class ExpressionExtensions

[EditorBrowsable(EditorBrowsableState.Never)]
public static class IEnumerableExtensions

[EditorBrowsable(EditorBrowsableState.Never)]
public static class IQueryableExtensions
```

## Remarks

All three classes are declared with `[EditorBrowsable(EditorBrowsableState.Never)]`, so although they are `public`, their extension methods are hidden from IntelliSense completion lists. They are designed to be discovered via documentation and used as natural extensions of the underlying types.

Many enumerable extensions accept a **`null` receiver**. Methods such as `ForEach`, `GetContentHashCode`, `JoinToString`, and `ToCollectionString` treat `null` as an empty sequence and return harmlessly; methods that need to enumerate to produce a meaningful answer (for example `Count`, `IsEmpty`, `IsSingle`, and the `*OrNone` family) instead throw `ArgumentNullException` via the [Preconditions](OnixLabs.Core.Preconditions) `RequireNotNull` guard.

The `*OrNone` query methods return [`Optional<T>`](OnixLabs.Core.Optional) and [`Result<Optional<T>>`](OnixLabs.Core.Result-T) rather than nullable values, integrating with the library's option and result types. The `Where(Specification<T>)` overloads bridge to the [`Specification<T>`](OnixLabs.Core.Specification) pattern, while [`ExpressionExtensions`](#expressionextensions-class) underpins composing the predicates those specifications wrap.

## Examples

### Composing predicate expressions

```csharp
using OnixLabs.Core.Linq;
using System;
using System.Linq.Expressions;

Expression<Func<int, bool>> isPositive = x => x > 0;
Expression<Func<int, bool>> isEven = x => x % 2 == 0;

Expression<Func<int, bool>> isPositiveAndEven = isPositive.And(isEven);
Expression<Func<int, bool>> isPositiveOrEven = isPositive.Or(isEven);
Expression<Func<int, bool>> isNotPositive = isPositive.Not();

Func<int, bool> predicate = isPositiveAndEven.Compile();
bool result = predicate(4); // True
```

### Querying sequences

```csharp
using OnixLabs.Core;
using OnixLabs.Core.Linq;
using System.Collections.Generic;

IEnumerable<int> numbers = [1, 2, 3, 4];

bool single = numbers.IsSingle();              // False
int oddCount = numbers.CountNot(n => n % 2 == 0); // 2
int total = numbers.SumBy(n => n);             // 10
string text = numbers.ToCollectionString();    // "[1, 2, 3, 4]"

Optional<int> firstEven = numbers.FirstOrNone(n => n % 2 == 0); // Some(2)
Result<Optional<int>> theFive = numbers.SingleOrNone(n => n == 5); // Some(None)
```

### Filtering by specification

```csharp
using OnixLabs.Core;
using OnixLabs.Core.Linq;
using System.Linq;

Specification<Person> adults = new CriteriaSpecification<Person>(p => p.Age >= 18);

IQueryable<Person> query = people.AsQueryable().Where(adults);
IQueryable<Person> minors = people.AsQueryable().WhereNot(adults);
```

## ExpressionExtensions Class

Provides extension methods for [`Expression<TDelegate>`](https://learn.microsoft.com/dotnet/api/system.linq.expressions.expression-1) instances.

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class ExpressionExtensions
```

The extensions operate over a receiver of type `Expression<Func<T, bool>>` — a boolean predicate expression. When combining or negating expressions, a fresh, shared parameter (named `$param`) is introduced so that both operands reference the same parameter, producing a valid combined expression tree. Internal or nested lambda parameters that do not match the replaced parameter remain untouched.

| Method | Returns | Description |
| --- | --- | --- |
| [`And(Expression<Func<T, bool>>)`](#andexpressionfunct-bool) | `Expression<Func<T, bool>>` | Combines two predicate expressions with logical AND. |
| [`Or(Expression<Func<T, bool>>)`](#orexpressionfunct-bool) | `Expression<Func<T, bool>>` | Combines two predicate expressions with logical OR. |
| [`Not()`](#not) | `Expression<Func<T, bool>>` | Negates the predicate expression with logical NOT. |

### And(Expression&lt;Func&lt;T, bool&gt;&gt;)

```csharp
public Expression<Func<T, bool>> And(Expression<Func<T, bool>> other)
```

Combines two `Expression<Func<T, bool>>` instances into a single expression using the logical AND operator (`AndAlso`).

| Parameter | Type | Description |
| --- | --- | --- |
| `other` | `Expression<Func<T, bool>>` | The other (right-hand) expression to combine. |

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the (left-hand) expression. |

**Returns** — A new `Expression<Func<T, bool>>` that combines the two expressions using the logical AND operator.

### Or(Expression&lt;Func&lt;T, bool&gt;&gt;)

```csharp
public Expression<Func<T, bool>> Or(Expression<Func<T, bool>> other)
```

Combines two `Expression<Func<T, bool>>` instances into a single expression using the logical OR operator (`OrElse`).

| Parameter | Type | Description |
| --- | --- | --- |
| `other` | `Expression<Func<T, bool>>` | The other (right-hand) expression to combine. |

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the (left-hand) expression. |

**Returns** — A new `Expression<Func<T, bool>>` that combines the two expressions using the logical OR operator.

### Not()

```csharp
public Expression<Func<T, bool>> Not()
```

Negates the current `Expression<Func<T, bool>>` instance using the logical NOT operator.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the expression. |

**Returns** — A new `Expression<Func<T, bool>>` that negates the current expression using the logical NOT operator.

## IEnumerableExtensions Class

Provides LINQ-like extension methods for [`IEnumerable`](https://learn.microsoft.com/dotnet/api/system.collections.ienumerable) and [`IEnumerable<T>`](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1) instances.

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class IEnumerableExtensions
```

The methods are grouped by the receiver they extend: the non-generic `IEnumerable`, the generic `IEnumerable<T>`, and a further `IEnumerable<T>` group constrained to non-nullable element types (`where T : notnull`). A small set of additional methods extend `IEnumerable<T>` with element-type constraints (numeric, reference, or value-type) and are written as classic `this`-parameter extensions.

### Extensions for IEnumerable

| Method | Returns | Description |
| --- | --- | --- |
| [`Count()`](#count) | `int` | Counts the elements of the sequence. |
| [`LongCount()`](#longcount) | `long` | Counts the elements of the sequence as a 64-bit value. |
| [`ForEach(Action<object?>)`](#foreachactionobject) | `void` | Performs an action for each element. |
| [`GetContentHashCode()`](#getcontenthashcode) | `int` | Computes a content hash code from the elements. |
| [`IsEmpty()`](#isempty) | `bool` | Determines whether the sequence is empty. |
| [`IsNotEmpty()`](#isnotempty) | `bool` | Determines whether the sequence is not empty. |
| [`IsSingle()`](#issingle) | `bool` | Determines whether the sequence contains exactly one element. |
| [`IsCountEven()`](#iscounteven) | `bool` | Determines whether the element count is even. |
| [`IsCountOdd()`](#iscountodd) | `bool` | Determines whether the element count is odd. |
| [`JoinToString(string)`](#jointostringstring) | `string` | Joins the elements into a single string. |
| [`ToCollectionString()`](#tocollectionstring) | `string` | Formats the sequence as a bracketed collection string. |

### Extensions for IEnumerable&lt;T&gt;

| Method | Returns | Description |
| --- | --- | --- |
| [`AllEqualBy<TProperty>(Func<T, TProperty>, IEqualityComparer<TProperty>?)`](#allequalbytpropertyfunct-tproperty-iequalitycomparertproperty) | `bool` | Determines whether all elements are equal by a selected property. |
| [`AnyEqualBy<TProperty>(Func<T, TProperty>, IEqualityComparer<TProperty>?)`](#anyequalbytpropertyfunct-tproperty-iequalitycomparertproperty) | `bool` | Determines whether any two elements are equal by a selected property. |
| [`CountNot(Func<T, bool>)`](#countnotfunct-bool) | `int` | Counts elements that do not satisfy a predicate. |
| [`ForEach(Action<T>)`](#foreachactiont) | `void` | Performs an action for each element. |
| [`GetContentHashCode()`](#getcontenthashcode-1) | `int` | Computes a content hash code from the elements. |
| [`IsEmpty()`](#isempty-1) | `bool` | Determines whether the sequence is empty. |
| [`IsNotEmpty()`](#isnotempty-1) | `bool` | Determines whether the sequence is not empty. |
| [`IsSingle()`](#issingle-1) | `bool` | Determines whether the sequence contains exactly one element. |
| [`IsCountEven(Func<T, bool>?)`](#iscountevenfunct-bool) | `bool` | Determines whether the count of matching elements is even. |
| [`IsCountOdd(Func<T, bool>?)`](#iscountoddfunct-bool) | `bool` | Determines whether the count of matching elements is odd. |
| [`JoinToString(string)`](#jointostringstring-1) | `string` | Joins the elements into a single string. |
| [`None(Func<T, bool>)`](#nonefunct-bool) | `bool` | Determines whether no element satisfies a predicate. |
| [`SequenceEqualOrNull(IEnumerable<T>?, IEqualityComparer<T>?)`](#sequenceequalornullienumerablet-iequalitycomparert) | `bool` | Compares two sequences, treating two `null` sequences as equal. |
| [`SumBy<TResult>(Func<T, TResult>)`](#sumbytresultfunct-tresult) | `TResult` | Sums a selected numeric property of the elements. |
| [`Where(Specification<T>)`](#wherespecificationt) | `IEnumerable<T>` | Filters by a specification. |
| [`WhereNot(Specification<T>)`](#wherenotspecificationt) | `IEnumerable<T>` | Filters by a negated specification. |
| [`WhereNot(Func<T, bool>)`](#wherenotfunct-bool) | `IEnumerable<T>` | Filters out elements that satisfy a predicate. |
| [`ToCollectionString()`](#tocollectionstring-1) | `string` | Formats the sequence as a bracketed collection string. |

### Extensions for IEnumerable&lt;T&gt; (where T : notnull)

| Method | Returns | Description |
| --- | --- | --- |
| [`FirstOrNone(Func<T, bool>?)`](#firstornonefunct-bool) | `Optional<T>` | Gets the first matching element, or `None`. |
| [`LastOrNone(Func<T, bool>?)`](#lastornonefunct-bool) | `Optional<T>` | Gets the last matching element, or `None`. |
| [`SingleOrNone(Func<T, bool>?)`](#singleornonefunct-bool) | `Result<Optional<T>>` | Gets the single matching element, `None`, or a failure. |

### Static (this-parameter) extensions

| Method | Returns | Description |
| --- | --- | --- |
| [`Sum<T>(this IEnumerable<T>)`](#sumtthis-ienumerablet) | `T` | Sums a sequence of numbers. |
| [`WhereNotNull<T>(this IEnumerable<T?>)` (reference)](#wherenotnulltthis-ienumerablet-where-t--class) | `IEnumerable<T>` | Filters out `null` reference elements. |
| [`WhereNotNull<T>(this IEnumerable<T?>)` (value)](#wherenotnulltthis-ienumerablet-where-t--struct) | `IEnumerable<T>` | Filters out `null` nullable-value elements. |
| [`ToCollectionString<T>(this IEnumerable<T>, string, IFormatProvider?)`](#tocollectionstringtthis-ienumerablet-string-iformatprovider) | `string` | Formats a formattable sequence as a collection string. |

---

### Count()

```csharp
public int Count()
```

Obtains a number that represents how many elements are in the current `IEnumerable`.

**Returns** — The element count.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence is `null`. |

### LongCount()

```csharp
public long LongCount()
```

Obtains a 64-bit number that represents how many elements are in the current `IEnumerable`.

**Returns** — The element count.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence is `null`. |

### ForEach(Action&lt;object?&gt;)

```csharp
public void ForEach(Action<object?> action)
```

Performs the specified action for each element of the current `IEnumerable`. If the sequence is `null`, the method returns without invoking `action`.

| Parameter | Type | Description |
| --- | --- | --- |
| `action` | `Action<object?>` | The action to perform for each element. |

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | `action` is `null` (and the sequence is non-`null`). |

### GetContentHashCode()

```csharp
public int GetContentHashCode()
```

Gets the content hash code of the elements of the current `IEnumerable`. Returns `0` when the sequence is `null`.

**Returns** — The computed content hash code.

### IsEmpty()

```csharp
public bool IsEmpty()
```

Determines whether the current `IEnumerable` is empty.

**Returns** — `true` if the sequence is empty; otherwise, `false`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence is `null`. |

### IsNotEmpty()

```csharp
public bool IsNotEmpty()
```

Determines whether the current `IEnumerable` is not empty.

**Returns** — `true` if the sequence is not empty; otherwise, `false`.

### IsSingle()

```csharp
public bool IsSingle()
```

Determines whether the current `IEnumerable` contains a single element.

**Returns** — `true` if the sequence contains exactly one element; otherwise, `false`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence is `null`. |

### IsCountEven()

```csharp
public bool IsCountEven()
```

Determines whether the current `IEnumerable` contains an even number of elements.

**Returns** — `true` if the element count is even; otherwise, `false`.

### IsCountOdd()

```csharp
public bool IsCountOdd()
```

Determines whether the current `IEnumerable` contains an odd number of elements.

**Returns** — `true` if the element count is odd; otherwise, `false`.

### JoinToString(string)

```csharp
public string JoinToString(string separator = ", ")
```

Joins the elements of the current `IEnumerable` into a new string. Returns `string.Empty` when the sequence is `null`. Each element is rendered via `ToStringOrNull`.

| Parameter | Type | Description |
| --- | --- | --- |
| `separator` | `string` | The separator that appears between joined elements. Defaults to `", "`. |

**Returns** — The joined string.

### ToCollectionString()

```csharp
public string ToCollectionString()
```

Formats the current `IEnumerable` as a collection string, joining the elements and wrapping the result in `[` and `]`. Returns `string.Empty` when the sequence is `null`.

**Returns** — A string representing the sequence, for example `[1, 2, 3]`.

### AllEqualBy&lt;TProperty&gt;(Func&lt;T, TProperty&gt;, IEqualityComparer&lt;TProperty&gt;?)

```csharp
public bool AllEqualBy<TProperty>(Func<T, TProperty> selector, IEqualityComparer<TProperty>? comparer = null)
```

Determines whether all elements of the current `IEnumerable<T>` are equal by a specified property. An empty sequence returns `true`.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, TProperty>` | The selector used to project the property from each element. |
| `comparer` | `IEqualityComparer<TProperty>?` | The comparer used to compare projected values, or `null` to use the default comparer. |

| Type Parameter | Description |
| --- | --- |
| `TProperty` | The underlying type of each selected property. |

**Returns** — `true` if all selected element properties are equal; otherwise, `false`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence or `selector` is `null`. |

### AnyEqualBy&lt;TProperty&gt;(Func&lt;T, TProperty&gt;, IEqualityComparer&lt;TProperty&gt;?)

```csharp
public bool AnyEqualBy<TProperty>(Func<T, TProperty> selector, IEqualityComparer<TProperty>? comparer = null)
```

Determines whether any element of the current `IEnumerable<T>` shares the same selected property value as the first element. An empty sequence returns `false`.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, TProperty>` | The selector used to project the property from each element. |
| `comparer` | `IEqualityComparer<TProperty>?` | The comparer used to compare projected values, or `null` to use the default comparer. |

| Type Parameter | Description |
| --- | --- |
| `TProperty` | The underlying type of each selected property. |

**Returns** — `true` if any selected element properties are equal; otherwise, `false`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence or `selector` is `null`. |

### CountNot(Func&lt;T, bool&gt;)

```csharp
public int CountNot(Func<T, bool> predicate)
```

Obtains a number that represents how many elements in the current `IEnumerable<T>` do not satisfy the specified predicate.

| Parameter | Type | Description |
| --- | --- | --- |
| `predicate` | `Func<T, bool>` | The function to test each element for a condition. |

**Returns** — The number of elements that do not satisfy `predicate`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence or `predicate` is `null`. |

### ForEach(Action&lt;T&gt;)

```csharp
public void ForEach(Action<T> action)
```

Performs the specified action for each element of the current `IEnumerable<T>`. If the sequence is `null`, the method returns without invoking `action`.

| Parameter | Type | Description |
| --- | --- | --- |
| `action` | `Action<T>` | The action to perform for each element. |

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | `action` is `null` (and the sequence is non-`null`). |

### GetContentHashCode()

```csharp
public int GetContentHashCode()
```

Gets the content hash code of the elements of the current `IEnumerable<T>`. Returns `0` when the sequence is `null`.

**Returns** — The computed content hash code.

### IsEmpty()

```csharp
public bool IsEmpty()
```

Determines whether the current `IEnumerable<T>` is empty.

**Returns** — `true` if the sequence is empty; otherwise, `false`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence is `null`. |

### IsNotEmpty()

```csharp
public bool IsNotEmpty()
```

Determines whether the current `IEnumerable<T>` is not empty.

**Returns** — `true` if the sequence is not empty; otherwise, `false`.

### IsSingle()

```csharp
public bool IsSingle()
```

Determines whether the current `IEnumerable<T>` contains a single element.

**Returns** — `true` if the sequence contains exactly one element; otherwise, `false`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence is `null`. |

### IsCountEven(Func&lt;T, bool&gt;?)

```csharp
public bool IsCountEven(Func<T, bool>? predicate = null)
```

Determines whether the current `IEnumerable<T>` contains an even number of elements that match the specified predicate, or in total when no predicate is supplied.

| Parameter | Type | Description |
| --- | --- | --- |
| `predicate` | `Func<T, bool>?` | An optional function to test each element. If `null`, all elements are counted. |

**Returns** — `true` if the matching element count is even; otherwise, `false`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence is `null`. |

### IsCountOdd(Func&lt;T, bool&gt;?)

```csharp
public bool IsCountOdd(Func<T, bool>? predicate = null)
```

Determines whether the current `IEnumerable<T>` contains an odd number of elements that match the specified predicate, or in total when no predicate is supplied.

| Parameter | Type | Description |
| --- | --- | --- |
| `predicate` | `Func<T, bool>?` | An optional function to test each element. If `null`, all elements are counted. |

**Returns** — `true` if the matching element count is odd; otherwise, `false`.

### JoinToString(string)

```csharp
public string JoinToString(string separator = ", ")
```

Joins the elements of the current `IEnumerable<T>` into a new string. Returns `string.Empty` when the sequence is `null`. Each element is rendered via `ToStringOrNull`.

| Parameter | Type | Description |
| --- | --- | --- |
| `separator` | `string` | The separator that appears between joined elements. Defaults to `", "`. |

**Returns** — The joined string.

### None(Func&lt;T, bool&gt;)

```csharp
public bool None(Func<T, bool> predicate)
```

Determines whether none of the elements of the current `IEnumerable<T>` satisfy the specified predicate.

| Parameter | Type | Description |
| --- | --- | --- |
| `predicate` | `Func<T, bool>` | The function to test each element for a condition. |

**Returns** — `true` if no element satisfies `predicate`; otherwise, `false`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence is `null`. |

### SequenceEqualOrNull(IEnumerable&lt;T&gt;?, IEqualityComparer&lt;T&gt;?)

```csharp
public bool SequenceEqualOrNull(IEnumerable<T>? other, IEqualityComparer<T>? comparer = null)
```

Determines whether two sequences are both `null`, or equal by comparing their elements using a specified comparer. If exactly one sequence is `null`, the result is `false`.

| Parameter | Type | Description |
| --- | --- | --- |
| `other` | `IEnumerable<T>?` | The sequence to compare to the current sequence. |
| `comparer` | `IEqualityComparer<T>?` | The comparer used to compare elements, or `null` to use the default comparer. |

**Returns** — `true` if both sequences are `null`, or of equal length with corresponding elements comparing equal; otherwise, `false`.

### SumBy&lt;TResult&gt;(Func&lt;T, TResult&gt;)

```csharp
public TResult SumBy<TResult>(Func<T, TResult> selector) where TResult : INumberBase<TResult>
```

Calculates the sum of a selected numeric property of the elements of the current `IEnumerable<T>`.

| Parameter | Type | Description |
| --- | --- | --- |
| `selector` | `Func<T, TResult>` | The selector used to project the numeric property from each element. |

| Type Parameter | Description |
| --- | --- |
| `TResult` | The `INumberBase<TResult>` type of each element to sum. |

**Returns** — The sum of the selected properties.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence or `selector` is `null`. |

### Where(Specification&lt;T&gt;)

```csharp
public IEnumerable<T> Where(Specification<T> specification)
```

Filters a sequence of values based on a [`Specification<T>`](OnixLabs.Core.Specification).

| Parameter | Type | Description |
| --- | --- | --- |
| `specification` | `Specification<T>` | The specification to filter by. |

**Returns** — An `IEnumerable<T>` containing elements that satisfy the specification.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence or `specification` is `null`. |

### WhereNot(Specification&lt;T&gt;)

```csharp
public IEnumerable<T> WhereNot(Specification<T> specification)
```

Filters a sequence of values based on a negated [`Specification<T>`](OnixLabs.Core.Specification).

| Parameter | Type | Description |
| --- | --- | --- |
| `specification` | `Specification<T>` | The specification to filter by. |

**Returns** — An `IEnumerable<T>` containing elements that satisfy the negated specification.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence or `specification` is `null`. |

### WhereNot(Func&lt;T, bool&gt;)

```csharp
public IEnumerable<T> WhereNot(Func<T, bool> predicate)
```

Filters the current `IEnumerable<T>`, yielding only elements that do not satisfy the specified predicate. The result is lazily evaluated.

| Parameter | Type | Description |
| --- | --- | --- |
| `predicate` | `Func<T, bool>` | The function to test each element for a condition. |

**Returns** — A new `IEnumerable<T>` containing elements that do not satisfy the condition.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence or `predicate` is `null`. |

### ToCollectionString()

```csharp
public string ToCollectionString()
```

Formats the current `IEnumerable<T>` as a collection string, joining the elements and wrapping the result in `[` and `]`. Returns `string.Empty` when the sequence is `null`.

**Returns** — A string representing the sequence, for example `[1, 2, 3]`.

### FirstOrNone(Func&lt;T, bool&gt;?)

```csharp
public Optional<T> FirstOrNone(Func<T, bool>? predicate = null)
```

Obtains the first element of the current `IEnumerable<T>` that satisfies the specified predicate; otherwise [`Optional<T>.None`](OnixLabs.Core.Optional) if no such element is found. When `predicate` is `null`, the first element of the sequence is returned.

| Parameter | Type | Description |
| --- | --- | --- |
| `predicate` | `Func<T, bool>?` | An optional function to test each element for a condition. |

| Type Parameter | Description |
| --- | --- |
| `T` | The non-nullable element type (`where T : notnull`). |

**Returns** — The first matching element wrapped in an `Optional<T>`, or `Optional<T>.None`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence is `null`. |

### LastOrNone(Func&lt;T, bool&gt;?)

```csharp
public Optional<T> LastOrNone(Func<T, bool>? predicate = null)
```

Obtains the last element of the current `IEnumerable<T>` that satisfies the specified predicate; otherwise [`Optional<T>.None`](OnixLabs.Core.Optional) if no such element is found. When `predicate` is `null`, the last element of the sequence is returned.

| Parameter | Type | Description |
| --- | --- | --- |
| `predicate` | `Func<T, bool>?` | An optional function to test each element for a condition. |

| Type Parameter | Description |
| --- | --- |
| `T` | The non-nullable element type (`where T : notnull`). |

**Returns** — The last matching element wrapped in an `Optional<T>`, or `Optional<T>.None`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence is `null`. |

### SingleOrNone(Func&lt;T, bool&gt;?)

```csharp
public Result<Optional<T>> SingleOrNone(Func<T, bool>? predicate = null)
```

Obtains a single element of the current `IEnumerable<T>` that satisfies the specified predicate; otherwise [`Optional<T>.None`](OnixLabs.Core.Optional) if no such element is found, or a [`Failure<T>`](OnixLabs.Core.Result-T) wrapping an `InvalidOperationException` if the sequence contains more than one matching element. When `predicate` is `null`, all elements are considered.

| Parameter | Type | Description |
| --- | --- | --- |
| `predicate` | `Func<T, bool>?` | An optional function to test each element for a condition. |

| Type Parameter | Description |
| --- | --- |
| `T` | The non-nullable element type (`where T : notnull`). |

**Returns** — A `Result<Optional<T>>`: a success containing the single matching element (or `None`), or a failure wrapping `InvalidOperationException` when more than one element matches.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | The current sequence is `null`. |

### Sum&lt;T&gt;(this IEnumerable&lt;T&gt;)

```csharp
public static T Sum<T>(this IEnumerable<T> enumerable) where T : INumberBase<T>
```

Calculates the sum of the elements of the current `IEnumerable<T>`, starting from `T.Zero`.

| Parameter | Type | Description |
| --- | --- | --- |
| `enumerable` | `IEnumerable<T>` | The sequence to sum. |

| Type Parameter | Description |
| --- | --- |
| `T` | The `INumberBase<T>` element type of the sequence. |

**Returns** — The sum of the elements.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | `enumerable` is `null`. |

### WhereNotNull&lt;T&gt;(this IEnumerable&lt;T?&gt;) (where T : class)

```csharp
public static IEnumerable<T> WhereNotNull<T>(this IEnumerable<T?> enumerable) where T : class
```

Filters the current sequence, returning only elements that are not `null`.

| Parameter | Type | Description |
| --- | --- | --- |
| `enumerable` | `IEnumerable<T?>` | The sequence on which to perform the operation. |

| Type Parameter | Description |
| --- | --- |
| `T` | The reference element type of the sequence (`where T : class`). |

**Returns** — A new `IEnumerable<T>` containing the non-`null` elements.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | `enumerable` is `null`. |

### WhereNotNull&lt;T&gt;(this IEnumerable&lt;T?&gt;) (where T : struct)

```csharp
public static IEnumerable<T> WhereNotNull<T>(this IEnumerable<T?> enumerable) where T : struct
```

Filters the current sequence of nullable value types, returning the underlying values of elements that have a value.

| Parameter | Type | Description |
| --- | --- | --- |
| `enumerable` | `IEnumerable<T?>` | The sequence on which to perform the operation. |

| Type Parameter | Description |
| --- | --- |
| `T` | The value element type of the sequence (`where T : struct`). |

**Returns** — A new `IEnumerable<T>` containing the values of elements that are not `null`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | `enumerable` is `null`. |

### ToCollectionString&lt;T&gt;(this IEnumerable&lt;T&gt;, string, IFormatProvider?)

```csharp
public static string ToCollectionString<T>(
    this IEnumerable<T> enumerable, string format, IFormatProvider? provider = null) where T : IFormattable
```

Formats the current `IEnumerable<T>` as a collection string, applying the specified format to each element before joining and wrapping the result in `[` and `]`.

| Parameter | Type | Description |
| --- | --- | --- |
| `enumerable` | `IEnumerable<T>` | The sequence to format. |
| `format` | `string` | The format applied to each element. |
| `provider` | `IFormatProvider?` | An object that supplies culture-specific formatting information, or `null`. |

| Type Parameter | Description |
| --- | --- |
| `T` | The `IFormattable` element type of the sequence. |

**Returns** — A string representing the sequence.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | `enumerable` is `null`. |

## IQueryableExtensions Class

Provides LINQ-like extension methods for [`IQueryable<T>`](https://learn.microsoft.com/dotnet/api/system.linq.iqueryable-1) instances.

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class IQueryableExtensions
```

These extensions filter a queryable source using the [`Specification<T>`](OnixLabs.Core.Specification) pattern. Because they pass the specification's `Criteria` expression tree directly to the underlying provider, the filter can be translated by query providers such as Entity Framework rather than evaluated in memory.

| Method | Returns | Description |
| --- | --- | --- |
| [`Where(Specification<T>)`](#wherespecificationt-1) | `IQueryable<T>` | Filters by a specification. |
| [`WhereNot(Specification<T>)`](#wherenotspecificationt-1) | `IQueryable<T>` | Filters by a negated specification. |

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

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [OnixLabs.Core.Specification](OnixLabs.Core.Specification)
- [OnixLabs.Core.Optional](OnixLabs.Core.Optional)
- [OnixLabs.Core.Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [OnixLabs.Core.Collections](OnixLabs.Core.Collections)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
