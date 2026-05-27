# OnixLabs.Core.Collections Namespace

The `OnixLabs.Core.Collections` namespace provides factory helpers and comparer extensions for working with mutable and immutable collections. The `IEqualityComparerExtensions` class resides in the nested `OnixLabs.Core.Collections.Generic` namespace.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Collections`, `OnixLabs.Core.Collections.Generic` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |

## Types in this namespace

This namespace contains two collection-oriented building blocks:

- [`Collection`](#collection-class) — a `static` factory class that creates empty or pre-populated instances of the standard mutable and immutable collection types, using a single, uniform naming convention.
- [`IEqualityComparerExtensions`](#iequalitycomparerextensions-class) — a `static` class that supplies a convenience extension over a possibly-`null` [`IEqualityComparer<T>`](https://learn.microsoft.com/dotnet/api/system.collections.generic.iequalitycomparer-1).

```csharp
public static partial class Collection

public static class IEqualityComparerExtensions
```

## Remarks

The `Collection` class exists to make collection construction read consistently regardless of the target type. Each factory comes in two flavours:

- An **`Empty…`** method that produces an empty collection of the named type.
- An **`…Of`** method that produces a collection of the named type populated with the supplied items.

The factory methods are thin wrappers that defer to collection-expression initializers, copy constructors, or the corresponding `Immutable*.CreateRange` builders. Immutable empties reuse the canonical shared empty instance where one exists (for example, `ImmutableDictionary<TKey, TValue>.Empty`).

`IEqualityComparerExtensions` is used throughout the LINQ extensions in [OnixLabs.Core.Linq](OnixLabs.Core.Linq) to normalise an optional comparer argument: callers may pass `null` to mean "use the default comparer for the element type", and [`GetOrDefault`](#getordefault) resolves that to a concrete comparer.

> **Note**
> `IEqualityComparerExtensions` is marked `[EditorBrowsable(EditorBrowsableState.Never)]`, so it is hidden from IntelliSense completion lists even though it is `public`.

## Examples

### Creating empty and populated collections

```csharp
using OnixLabs.Core.Collections;
using System.Collections.Generic;
using System.Collections.Immutable;

List<int> emptyList = Collection.EmptyList<int>();
int[] numbers = Collection.ArrayOf(1, 2, 3);

ImmutableList<string> names = Collection.ImmutableListOf("Alice", "Bob");
HashSet<int> set = Collection.HashSetOf(1, 1, 2, 3); // { 1, 2, 3 }
```

### Building dictionaries from tuples or key/value pairs

```csharp
using OnixLabs.Core.Collections;
using System.Collections.Generic;

Dictionary<string, int> fromTuples = Collection.DictionaryOf(
    ("one", 1),
    ("two", 2));

Dictionary<string, int> fromPairs = Collection.DictionaryOf(
    new KeyValuePair<string, int>("three", 3));
```

### Normalising an optional comparer

```csharp
using OnixLabs.Core.Collections.Generic;
using System.Collections.Generic;

IEqualityComparer<string>? maybeComparer = null;

// Resolves to EqualityComparer<string>.Default when null.
IEqualityComparer<string> comparer = maybeComparer.GetOrDefault();
bool equal = comparer.Equals("a", "a"); // True
```

## Collection Class

Provides methods to create empty or populated mutable and immutable collections.

```csharp
public static partial class Collection
```

### Empty Factory Methods

Each method returns a new, empty instance of the named collection type.

| Method | Returns | Description |
| --- | --- | --- |
| [`EmptyEnumerable<T>()`](#emptyenumerablet) | `IEnumerable<T>` | Creates an empty enumerable. |
| [`EmptyArray<T>()`](#emptyarrayt) | `T[]` | Creates an empty array. |
| [`EmptyImmutableArray<T>()`](#emptyimmutablearrayt) | `ImmutableArray<T>` | Creates an empty immutable array. |
| [`EmptyList<T>()`](#emptylistt) | `List<T>` | Creates an empty list. |
| [`EmptyImmutableList<T>()`](#emptyimmutablelistt) | `ImmutableList<T>` | Creates an empty immutable list. |
| [`EmptyDictionary<TKey, TValue>()`](#emptydictionarytkey-tvalue) | `Dictionary<TKey, TValue>` | Creates an empty dictionary. |
| [`EmptyImmutableDictionary<TKey, TValue>()`](#emptyimmutabledictionarytkey-tvalue) | `ImmutableDictionary<TKey, TValue>` | Creates an empty immutable dictionary. |
| [`EmptySortedDictionary<TKey, TValue>()`](#emptysorteddictionarytkey-tvalue) | `SortedDictionary<TKey, TValue>` | Creates an empty sorted dictionary. |
| [`EmptyImmutableSortedDictionary<TKey, TValue>()`](#emptyimmutablesorteddictionarytkey-tvalue) | `ImmutableSortedDictionary<TKey, TValue>` | Creates an empty immutable sorted dictionary. |
| [`EmptyHashSet<T>()`](#emptyhashsett) | `HashSet<T>` | Creates an empty hash set. |
| [`EmptyImmutableHashSet<T>()`](#emptyimmutablehashsett) | `ImmutableHashSet<T>` | Creates an empty immutable hash set. |
| [`EmptySortedSet<T>()`](#emptysortedsett) | `SortedSet<T>` | Creates an empty sorted set. |
| [`EmptyImmutableSortedSet<T>()`](#emptyimmutablesortedsett) | `ImmutableSortedSet<T>` | Creates an empty immutable sorted set. |
| [`EmptyStack<T>()`](#emptystackt) | `Stack<T>` | Creates an empty stack. |
| [`EmptyImmutableStack<T>()`](#emptyimmutablestackt) | `ImmutableStack<T>` | Creates an empty immutable stack. |
| [`EmptyQueue<T>()`](#emptyqueuet) | `Queue<T>` | Creates an empty queue. |
| [`EmptyImmutableQueue<T>()`](#emptyimmutablequeuet) | `ImmutableQueue<T>` | Creates an empty immutable queue. |

The `Dictionary`/`SortedDictionary`/`ImmutableDictionary`/`ImmutableSortedDictionary` factories constrain `TKey` with `where TKey : notnull`.

---

#### EmptyEnumerable&lt;T&gt;()

```csharp
public static IEnumerable<T> EmptyEnumerable<T>()
```

Creates an empty `IEnumerable<T>`.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the enumerable. |

**Returns** — An empty enumerable.

#### EmptyArray&lt;T&gt;()

```csharp
public static T[] EmptyArray<T>()
```

Creates an empty `T` array.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the array. |

**Returns** — An empty array.

#### EmptyImmutableArray&lt;T&gt;()

```csharp
public static ImmutableArray<T> EmptyImmutableArray<T>()
```

Creates an empty `ImmutableArray<T>`.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the immutable array. |

**Returns** — An empty immutable array.

#### EmptyList&lt;T&gt;()

```csharp
public static List<T> EmptyList<T>()
```

Creates an empty `List<T>`.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the list. |

**Returns** — An empty list.

#### EmptyImmutableList&lt;T&gt;()

```csharp
public static ImmutableList<T> EmptyImmutableList<T>()
```

Creates an empty `ImmutableList<T>`.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the immutable list. |

**Returns** — An empty immutable list.

#### EmptyDictionary&lt;TKey, TValue&gt;()

```csharp
public static Dictionary<TKey, TValue> EmptyDictionary<TKey, TValue>() where TKey : notnull
```

Creates an empty `Dictionary<TKey, TValue>`.

| Type Parameter | Description |
| --- | --- |
| `TKey` | The underlying type of the dictionary key. |
| `TValue` | The underlying type of the dictionary value. |

**Returns** — An empty dictionary.

#### EmptyImmutableDictionary&lt;TKey, TValue&gt;()

```csharp
public static ImmutableDictionary<TKey, TValue> EmptyImmutableDictionary<TKey, TValue>() where TKey : notnull
```

Creates an empty `ImmutableDictionary<TKey, TValue>`.

| Type Parameter | Description |
| --- | --- |
| `TKey` | The underlying type of the immutable dictionary key. |
| `TValue` | The underlying type of the immutable dictionary value. |

**Returns** — An empty immutable dictionary.

#### EmptySortedDictionary&lt;TKey, TValue&gt;()

```csharp
public static SortedDictionary<TKey, TValue> EmptySortedDictionary<TKey, TValue>() where TKey : notnull
```

Creates an empty `SortedDictionary<TKey, TValue>`.

| Type Parameter | Description |
| --- | --- |
| `TKey` | The underlying type of the sorted dictionary key. |
| `TValue` | The underlying type of the sorted dictionary value. |

**Returns** — An empty sorted dictionary.

#### EmptyImmutableSortedDictionary&lt;TKey, TValue&gt;()

```csharp
public static ImmutableSortedDictionary<TKey, TValue> EmptyImmutableSortedDictionary<TKey, TValue>() where TKey : notnull
```

Creates an empty `ImmutableSortedDictionary<TKey, TValue>`.

| Type Parameter | Description |
| --- | --- |
| `TKey` | The underlying type of the immutable sorted dictionary key. |
| `TValue` | The underlying type of the immutable sorted dictionary value. |

**Returns** — An empty immutable sorted dictionary.

#### EmptyHashSet&lt;T&gt;()

```csharp
public static HashSet<T> EmptyHashSet<T>()
```

Creates an empty `HashSet<T>`.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the hash set. |

**Returns** — An empty hash set.

#### EmptyImmutableHashSet&lt;T&gt;()

```csharp
public static ImmutableHashSet<T> EmptyImmutableHashSet<T>()
```

Creates an empty `ImmutableHashSet<T>`.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the immutable hash set. |

**Returns** — An empty immutable hash set.

#### EmptySortedSet&lt;T&gt;()

```csharp
public static SortedSet<T> EmptySortedSet<T>()
```

Creates an empty `SortedSet<T>`.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the sorted set. |

**Returns** — An empty sorted set.

#### EmptyImmutableSortedSet&lt;T&gt;()

```csharp
public static ImmutableSortedSet<T> EmptyImmutableSortedSet<T>()
```

Creates an empty `ImmutableSortedSet<T>`.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the immutable sorted set. |

**Returns** — An empty immutable sorted set.

#### EmptyStack&lt;T&gt;()

```csharp
public static Stack<T> EmptyStack<T>()
```

Creates an empty `Stack<T>`.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the stack. |

**Returns** — An empty stack.

#### EmptyImmutableStack&lt;T&gt;()

```csharp
public static ImmutableStack<T> EmptyImmutableStack<T>()
```

Creates an empty `ImmutableStack<T>`.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the immutable stack. |

**Returns** — An empty immutable stack.

#### EmptyQueue&lt;T&gt;()

```csharp
public static Queue<T> EmptyQueue<T>()
```

Creates an empty `Queue<T>`.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the queue. |

**Returns** — An empty queue.

#### EmptyImmutableQueue&lt;T&gt;()

```csharp
public static ImmutableQueue<T> EmptyImmutableQueue<T>()
```

Creates an empty `ImmutableQueue<T>`.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the immutable queue. |

**Returns** — An empty immutable queue.

### Of Factory Methods

Each method returns a new instance of the named collection type populated with the supplied items.

| Method | Returns | Description |
| --- | --- | --- |
| [`EnumerableOf<T>(params IEnumerable<T>)`](#enumerableoftparams-ienumerablet) | `IEnumerable<T>` | Creates an enumerable of the specified items. |
| [`ArrayOf<T>(params T[])`](#arrayoftparams-t) | `T[]` | Creates an array of the specified items. |
| [`ImmutableArrayOf<T>(params ImmutableArray<T>)`](#immutablearrayoftparams-immutablearrayt) | `ImmutableArray<T>` | Creates an immutable array of the specified items. |
| [`ListOf<T>(params List<T>)`](#listoftparams-listt) | `List<T>` | Creates a list of the specified items. |
| [`ImmutableListOf<T>(params ImmutableList<T>)`](#immutablelistoftparams-immutablelistt) | `ImmutableList<T>` | Creates an immutable list of the specified items. |
| [`HashSetOf<T>(params HashSet<T>)`](#hashsetoftparams-hashsett) | `HashSet<T>` | Creates a hash set of the specified items. |
| [`ImmutableHashSetOf<T>(params ImmutableHashSet<T>)`](#immutablehashsetoftparams-immutablehashsett) | `ImmutableHashSet<T>` | Creates an immutable hash set of the specified items. |
| [`SortedSetOf<T>(params SortedSet<T>)`](#sortedsetoftparams-sortedsett) | `SortedSet<T>` | Creates a sorted set of the specified items. |
| [`ImmutableSortedSetOf<T>(params ImmutableSortedSet<T>)`](#immutablesortedsetoftparams-immutablesortedsett) | `ImmutableSortedSet<T>` | Creates an immutable sorted set of the specified items. |
| [`StackOf<T>(params IEnumerable<T>)`](#stackoftparams-ienumerablet) | `Stack<T>` | Creates a stack of the specified items. |
| [`ImmutableStackOf<T>(params ImmutableStack<T>)`](#immutablestackoftparams-immutablestackt) | `ImmutableStack<T>` | Creates an immutable stack of the specified items. |
| [`QueueOf<T>(params IEnumerable<T>)`](#queueoftparams-ienumerablet) | `Queue<T>` | Creates a queue of the specified items. |
| [`ImmutableQueueOf<T>(params ImmutableQueue<T>)`](#immutablequeueoftparams-immutablequeuet) | `ImmutableQueue<T>` | Creates an immutable queue of the specified items. |
| [`DictionaryOf<TKey, TValue>(params IEnumerable<KeyValuePair<TKey, TValue>>)`](#dictionaryoftkey-tvalueparams-ienumerablekeyvaluepairtkey-tvalue) | `Dictionary<TKey, TValue>` | Creates a dictionary from key/value pairs. |
| [`DictionaryOf<TKey, TValue>(params IEnumerable<(TKey, TValue)>)`](#dictionaryoftkey-tvalueparams-ienumerabletkey-tvalue) | `Dictionary<TKey, TValue>` | Creates a dictionary from key/value tuples. |
| [`ImmutableDictionaryOf<TKey, TValue>(params IEnumerable<KeyValuePair<TKey, TValue>>)`](#immutabledictionaryoftkey-tvalueparams-ienumerablekeyvaluepairtkey-tvalue) | `ImmutableDictionary<TKey, TValue>` | Creates an immutable dictionary from key/value pairs. |
| [`ImmutableDictionaryOf<TKey, TValue>(params IEnumerable<(TKey, TValue)>)`](#immutabledictionaryoftkey-tvalueparams-ienumerabletkey-tvalue) | `ImmutableDictionary<TKey, TValue>` | Creates an immutable dictionary from key/value tuples. |
| [`SortedDictionaryOf<TKey, TValue>(params IEnumerable<KeyValuePair<TKey, TValue>>)`](#sorteddictionaryoftkey-tvalueparams-ienumerablekeyvaluepairtkey-tvalue) | `SortedDictionary<TKey, TValue>` | Creates a sorted dictionary from key/value pairs. |
| [`SortedDictionaryOf<TKey, TValue>(params IEnumerable<(TKey, TValue)>)`](#sorteddictionaryoftkey-tvalueparams-ienumerabletkey-tvalue) | `SortedDictionary<TKey, TValue>` | Creates a sorted dictionary from key/value tuples. |
| [`ImmutableSortedDictionaryOf<TKey, TValue>(params IEnumerable<KeyValuePair<TKey, TValue>>)`](#immutablesorteddictionaryoftkey-tvalueparams-ienumerablekeyvaluepairtkey-tvalue) | `ImmutableSortedDictionary<TKey, TValue>` | Creates an immutable sorted dictionary from key/value pairs. |
| [`ImmutableSortedDictionaryOf<TKey, TValue>(params IEnumerable<(TKey, TValue)>)`](#immutablesorteddictionaryoftkey-tvalueparams-ienumerabletkey-tvalue) | `ImmutableSortedDictionary<TKey, TValue>` | Creates an immutable sorted dictionary from key/value tuples. |

All dictionary factories constrain `TKey` with `where TKey : notnull`.

---

#### EnumerableOf&lt;T&gt;(params IEnumerable&lt;T&gt;)

```csharp
public static IEnumerable<T> EnumerableOf<T>(params IEnumerable<T> items)
```

Creates an `IEnumerable<T>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params IEnumerable<T>` | The items which will populate the enumerable. |

**Returns** — An enumerable populated with the specified items.

#### ArrayOf&lt;T&gt;(params T[])

```csharp
public static T[] ArrayOf<T>(params T[] items)
```

Creates a `T` array of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params T[]` | The items which will populate the array. |

**Returns** — An array populated with the specified items.

#### ImmutableArrayOf&lt;T&gt;(params ImmutableArray&lt;T&gt;)

```csharp
public static ImmutableArray<T> ImmutableArrayOf<T>(params ImmutableArray<T> items)
```

Creates an `ImmutableArray<T>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params ImmutableArray<T>` | The items which will populate the immutable array. |

**Returns** — An immutable array populated with the specified items.

#### ListOf&lt;T&gt;(params List&lt;T&gt;)

```csharp
public static List<T> ListOf<T>(params List<T> items)
```

Creates a `List<T>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params List<T>` | The items which will populate the list. |

**Returns** — A list populated with the specified items.

#### ImmutableListOf&lt;T&gt;(params ImmutableList&lt;T&gt;)

```csharp
public static ImmutableList<T> ImmutableListOf<T>(params ImmutableList<T> items)
```

Creates an `ImmutableList<T>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params ImmutableList<T>` | The items which will populate the immutable list. |

**Returns** — An immutable list populated with the specified items.

#### HashSetOf&lt;T&gt;(params HashSet&lt;T&gt;)

```csharp
public static HashSet<T> HashSetOf<T>(params HashSet<T> items)
```

Creates a `HashSet<T>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params HashSet<T>` | The items which will populate the hash set. |

**Returns** — A hash set populated with the specified items.

#### ImmutableHashSetOf&lt;T&gt;(params ImmutableHashSet&lt;T&gt;)

```csharp
public static ImmutableHashSet<T> ImmutableHashSetOf<T>(params ImmutableHashSet<T> items)
```

Creates an `ImmutableHashSet<T>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params ImmutableHashSet<T>` | The items which will populate the immutable hash set. |

**Returns** — An immutable hash set populated with the specified items.

#### SortedSetOf&lt;T&gt;(params SortedSet&lt;T&gt;)

```csharp
public static SortedSet<T> SortedSetOf<T>(params SortedSet<T> items)
```

Creates a `SortedSet<T>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params SortedSet<T>` | The items which will populate the sorted set. |

**Returns** — A sorted set populated with the specified items.

#### ImmutableSortedSetOf&lt;T&gt;(params ImmutableSortedSet&lt;T&gt;)

```csharp
public static ImmutableSortedSet<T> ImmutableSortedSetOf<T>(params ImmutableSortedSet<T> items)
```

Creates an `ImmutableSortedSet<T>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params ImmutableSortedSet<T>` | The items which will populate the immutable sorted set. |

**Returns** — An immutable sorted set populated with the specified items.

#### StackOf&lt;T&gt;(params IEnumerable&lt;T&gt;)

```csharp
public static Stack<T> StackOf<T>(params IEnumerable<T> items)
```

Creates a `Stack<T>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params IEnumerable<T>` | The items which will populate the stack. |

**Returns** — A stack populated with the specified items.

#### ImmutableStackOf&lt;T&gt;(params ImmutableStack&lt;T&gt;)

```csharp
public static ImmutableStack<T> ImmutableStackOf<T>(params ImmutableStack<T> items)
```

Creates an `ImmutableStack<T>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params ImmutableStack<T>` | The items which will populate the immutable stack. |

**Returns** — An immutable stack populated with the specified items.

#### QueueOf&lt;T&gt;(params IEnumerable&lt;T&gt;)

```csharp
public static Queue<T> QueueOf<T>(params IEnumerable<T> items)
```

Creates a `Queue<T>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params IEnumerable<T>` | The items which will populate the queue. |

**Returns** — A queue populated with the specified items.

#### ImmutableQueueOf&lt;T&gt;(params ImmutableQueue&lt;T&gt;)

```csharp
public static ImmutableQueue<T> ImmutableQueueOf<T>(params ImmutableQueue<T> items)
```

Creates an `ImmutableQueue<T>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params ImmutableQueue<T>` | The items which will populate the immutable queue. |

**Returns** — An immutable queue populated with the specified items.

#### DictionaryOf&lt;TKey, TValue&gt;(params IEnumerable&lt;KeyValuePair&lt;TKey, TValue&gt;&gt;)

```csharp
public static Dictionary<TKey, TValue> DictionaryOf<TKey, TValue>(
    params IEnumerable<KeyValuePair<TKey, TValue>> items) where TKey : notnull
```

Creates a `Dictionary<TKey, TValue>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params IEnumerable<KeyValuePair<TKey, TValue>>` | The items which will populate the dictionary. |

**Returns** — A dictionary populated with the specified items.

#### DictionaryOf&lt;TKey, TValue&gt;(params IEnumerable&lt;(TKey, TValue)&gt;)

```csharp
public static Dictionary<TKey, TValue> DictionaryOf<TKey, TValue>(
    params IEnumerable<(TKey key, TValue value)> items) where TKey : notnull
```

Creates a `Dictionary<TKey, TValue>` of the specified key/value tuples.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params IEnumerable<(TKey key, TValue value)>` | The items which will populate the dictionary. |

**Returns** — A dictionary populated with the specified items.

#### ImmutableDictionaryOf&lt;TKey, TValue&gt;(params IEnumerable&lt;KeyValuePair&lt;TKey, TValue&gt;&gt;)

```csharp
public static ImmutableDictionary<TKey, TValue> ImmutableDictionaryOf<TKey, TValue>(
    params IEnumerable<KeyValuePair<TKey, TValue>> items) where TKey : notnull
```

Creates an `ImmutableDictionary<TKey, TValue>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params IEnumerable<KeyValuePair<TKey, TValue>>` | The items which will populate the immutable dictionary. |

**Returns** — An immutable dictionary populated with the specified items.

#### ImmutableDictionaryOf&lt;TKey, TValue&gt;(params IEnumerable&lt;(TKey, TValue)&gt;)

```csharp
public static ImmutableDictionary<TKey, TValue> ImmutableDictionaryOf<TKey, TValue>(
    params IEnumerable<(TKey key, TValue value)> items) where TKey : notnull
```

Creates an `ImmutableDictionary<TKey, TValue>` of the specified key/value tuples.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params IEnumerable<(TKey key, TValue value)>` | The items which will populate the immutable dictionary. |

**Returns** — An immutable dictionary populated with the specified items.

#### SortedDictionaryOf&lt;TKey, TValue&gt;(params IEnumerable&lt;KeyValuePair&lt;TKey, TValue&gt;&gt;)

```csharp
public static SortedDictionary<TKey, TValue> SortedDictionaryOf<TKey, TValue>(
    params IEnumerable<KeyValuePair<TKey, TValue>> items) where TKey : notnull
```

Creates a `SortedDictionary<TKey, TValue>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params IEnumerable<KeyValuePair<TKey, TValue>>` | The items which will populate the sorted dictionary. |

**Returns** — A sorted dictionary populated with the specified items.

#### SortedDictionaryOf&lt;TKey, TValue&gt;(params IEnumerable&lt;(TKey, TValue)&gt;)

```csharp
public static SortedDictionary<TKey, TValue> SortedDictionaryOf<TKey, TValue>(
    params IEnumerable<(TKey key, TValue value)> items) where TKey : notnull
```

Creates a `SortedDictionary<TKey, TValue>` of the specified key/value tuples.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params IEnumerable<(TKey key, TValue value)>` | The items which will populate the sorted dictionary. |

**Returns** — A sorted dictionary populated with the specified items.

#### ImmutableSortedDictionaryOf&lt;TKey, TValue&gt;(params IEnumerable&lt;KeyValuePair&lt;TKey, TValue&gt;&gt;)

```csharp
public static ImmutableSortedDictionary<TKey, TValue> ImmutableSortedDictionaryOf<TKey, TValue>(
    params IEnumerable<KeyValuePair<TKey, TValue>> items) where TKey : notnull
```

Creates an `ImmutableSortedDictionary<TKey, TValue>` of the specified items.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params IEnumerable<KeyValuePair<TKey, TValue>>` | The items which will populate the immutable sorted dictionary. |

**Returns** — An immutable sorted dictionary populated with the specified items.

#### ImmutableSortedDictionaryOf&lt;TKey, TValue&gt;(params IEnumerable&lt;(TKey, TValue)&gt;)

```csharp
public static ImmutableSortedDictionary<TKey, TValue> ImmutableSortedDictionaryOf<TKey, TValue>(
    params IEnumerable<(TKey key, TValue value)> items) where TKey : notnull
```

Creates an `ImmutableSortedDictionary<TKey, TValue>` of the specified key/value tuples.

| Parameter | Type | Description |
| --- | --- | --- |
| `items` | `params IEnumerable<(TKey key, TValue value)>` | The items which will populate the immutable sorted dictionary. |

**Returns** — An immutable sorted dictionary populated with the specified items.

## IEqualityComparerExtensions Class

Provides extension methods for [`IEqualityComparer<T>`](https://learn.microsoft.com/dotnet/api/system.collections.generic.iequalitycomparer-1) instances.

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class IEqualityComparerExtensions
```

The extension operates over an `IEqualityComparer<T>?` receiver, which may be `null`.

| Method | Returns | Description |
| --- | --- | --- |
| [`GetOrDefault<T>()`](#getordefault) | `IEqualityComparer<T>` | Gets the current comparer, or the default comparer when it is `null`. |

### GetOrDefault()

```csharp
public IEqualityComparer<T> GetOrDefault()
```

Gets the current `IEqualityComparer<T>`, or the default comparer (`EqualityComparer<T>.Default`) if the current comparer is `null`.

| Type Parameter | Description |
| --- | --- |
| `T` | The underlying type of the current `IEqualityComparer<T>` instance. |

**Returns** — The current `IEqualityComparer<T>`, or `EqualityComparer<T>.Default` if the current comparer is `null`.

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [OnixLabs.Core.Linq](OnixLabs.Core.Linq)
- [OnixLabs.Core.Specification](OnixLabs.Core.Specification)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
