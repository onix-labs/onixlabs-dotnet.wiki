# Extensions

A collection of general-purpose extension method classes that augment common BCL types — arrays, `DateTime`, `IComparable<T>`, `ISpanParsable<T>`, `object`, `Random`, `ReadOnlySequence<T>`, and `string`.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |

## Remarks

These classes are `public static` extension containers. They are decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, which keeps the container classes themselves out of IntelliSense lists while their extension methods remain fully usable on the receiver types. Bring them into scope with `using OnixLabs.Core;`.

The methods are pure helpers: most return new values rather than mutating their receiver, and the `string` helpers default to [`StringComparison.Ordinal`](https://learn.microsoft.com/dotnet/api/system.stringcomparison) for predictable, culture-independent matching.

Several of these classes use C# 14 *extension blocks* (`extension(Receiver receiver) { ... }`), so the receiver type appears in the block declaration rather than as a `this` parameter. The signatures shown below are the call-site signatures as consumed by user code.

---

## ArrayExtensions

Extension methods for arrays, including generic-array copying and concatenation, and a `byte[]`-to-`string` conversion.

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class ArrayExtensions
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Copy<T>()`](#copyt) | `T[]` | Creates an exact copy of the current array. |
| [`Copy<T>(int, int)`](#copytint-int) | `T[]` | Creates a copy of a contiguous range of the current array. |
| [`ConcatenateWith<T>(T[])`](#concatenatewithtt) | `T[]` | Concatenates the current array with another array. |
| [`ToString(Encoding)`](#tostringencoding) | `string` | Decodes the current `byte[]` to a `string` using the specified encoding. |

### Copy&lt;T&gt;()

```csharp
public T[] Copy<T>()
```

Creates a copy of the current `T` array.

**Returns** — An exact copy of the current `T` array.

```csharp
int[] source = [1, 2, 3];
int[] clone = source.Copy(); // [1, 2, 3] (new array)
```

### Copy&lt;T&gt;(int, int)

```csharp
public T[] Copy<T>(int index, int count)
```

Creates a copy of a contiguous range of the current `T` array.

| Parameter | Type | Description |
| --- | --- | --- |
| `index` | `int` | The index of the array to begin copying from. |
| `count` | `int` | The number of elements of the array to copy. |

**Returns** — A new `T` array containing the specified range of elements from the current array.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentOutOfRangeException` | `index` and `count` fall outside the bounds of the array. |

```csharp
int[] source = [10, 20, 30, 40, 50];
int[] middle = source.Copy(1, 3); // [20, 30, 40]
```

### ConcatenateWith&lt;T&gt;(T[])

```csharp
public T[] ConcatenateWith<T>(T[] other)
```

Concatenates the current `T` array with another `T` array.

| Parameter | Type | Description |
| --- | --- | --- |
| `other` | `T[]` | The other `T` array to concatenate with the current array. |

**Returns** — A new `T` array consisting of the current array followed by `other`.

```csharp
byte[] head = [0x01, 0x02];
byte[] tail = [0x03, 0x04];
byte[] all = head.ConcatenateWith(tail); // [0x01, 0x02, 0x03, 0x04]
```

### ToString(Encoding)

```csharp
public string ToString(Encoding encoding)
```

Obtains the `string` representation of the current `byte[]` array, decoded with the specified encoding.

| Parameter | Type | Description |
| --- | --- | --- |
| `encoding` | `Encoding` | The `Encoding` used to convert the current `byte[]` into a `string`. |

**Returns** — The `string` representation of the current `byte[]` array.

```csharp
byte[] bytes = [0x48, 0x65, 0x6C, 0x6C, 0x6F];
string text = bytes.ToString(Encoding.UTF8); // "Hello"
```

---

## DateTimeExtensions

Extension methods for [`DateTime`](https://learn.microsoft.com/dotnet/api/system.datetime) instances that split a `DateTime` into its date-only and time-only components.

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class DateTimeExtensions
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToDateOnly()`](#todateonly) | `DateOnly` | Obtains a `DateOnly` from the current `DateTime`. |
| [`ToTimeOnly()`](#totimeonly) | `TimeOnly` | Obtains a `TimeOnly` from the current `DateTime`. |

### ToDateOnly()

```csharp
public DateOnly ToDateOnly()
```

Obtains a [`DateOnly`](https://learn.microsoft.com/dotnet/api/system.dateonly) instance from the current `DateTime` instance.

**Returns** — The `DateOnly` instance obtained from the current `DateTime`.

### ToTimeOnly()

```csharp
public TimeOnly ToTimeOnly()
```

Obtains a [`TimeOnly`](https://learn.microsoft.com/dotnet/api/system.timeonly) instance from the current `DateTime` instance.

**Returns** — The `TimeOnly` instance obtained from the current `DateTime`.

```csharp
DateTime now = new(2026, 5, 26, 14, 30, 0);
DateOnly date = now.ToDateOnly(); // 2026-05-26
TimeOnly time = now.ToTimeOnly(); // 14:30
```

---

## ComparableExtensions

Extension methods for [`IComparable<T>`](https://learn.microsoft.com/dotnet/api/system.icomparable-1) instances, providing a non-generic `CompareTo(object)` bridge and inclusive/exclusive range tests.

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class ComparableExtensions
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`CompareToObject<T>(this IComparable<T>, object?)`](#comparetoobjecttthis-icomparablet-object) | `int` | Implements the non-generic `CompareTo(object)` contract for a type where the implementer differs from the comparable parameter `T` (the F-bounded/CRTP path). |
| [`CompareToObject<T>(this T, object?)`](#comparetoobjecttthis-t-object) | `int` | Implements the non-generic `CompareTo(object)` contract for a self-comparable type (`T : IComparable<T>`). |
| [`IsWithinRangeInclusive<T>(this T, T, T)`](#iswithinrangeinclusivetthis-t-t-t) | `bool` | Determines whether the value falls within an inclusive range. |
| [`IsWithinRangeExclusive<T>(this T, T, T)`](#iswithinrangeexclusivetthis-t-t-t) | `bool` | Determines whether the value falls within an exclusive range. |

### CompareToObject&lt;T&gt;(this IComparable&lt;T&gt;, object?)

```csharp
public static int CompareToObject<T>(this IComparable<T> left, object? right)
```

Implements the non-generic `IComparable.CompareTo(object)` contract on top of a generic `IComparable<T>` implementation, where the implementing type differs from the comparable parameter `T`. This is the F-bounded / CRTP path — for example, `Enumeration<T> : IComparable<T>` where `T : Enumeration<T>`.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `IComparable<T>` | The current `IComparable<T>` instance. |
| `right` | `object?` | The object to compare against. May be `null`. |

**Returns** — A positive value (`1`) when `right` is `null`; otherwise the signed comparison result from `IComparable<T>.CompareTo(T)`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentException` | `right` is not `null` and is not of type `T`. |

### CompareToObject&lt;T&gt;(this T, object?)

```csharp
public static int CompareToObject<T>(this T left, object? right) where T : IComparable<T>
```

Implements the non-generic `IComparable.CompareTo(object)` contract on top of a generic `IComparable<T>` implementation, where the implementing type is itself `T`. This is the self-comparable path — for example, `Hash : IComparable<Hash>`. It avoids boxing when `T` is a value type.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `T` | The current `T` instance. |
| `right` | `object?` | The object to compare against. May be `null`. |

**Returns** — A positive value (`1`) when `right` is `null`; otherwise the signed comparison result from `IComparable<T>.CompareTo(T)`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentException` | `right` is not `null` and is not of type `T`. |

```csharp
public readonly struct Version : IComparable<Version>, IComparable
{
    private readonly int value;
    public Version(int value) => this.value = value;
    public int CompareTo(Version other) => value.CompareTo(other.value);
    public int CompareTo(object? obj) => this.CompareToObject(obj);
}
```

### IsWithinRangeInclusive&lt;T&gt;(this T, T, T)

```csharp
public static bool IsWithinRangeInclusive<T>(this T left, T minimum, T maximum) where T : IComparable<T>
```

Determines whether the current value falls within range, inclusive of the specified minimum and maximum values.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `T` | The current `T` instance. |
| `minimum` | `T` | The inclusive minimum value. |
| `maximum` | `T` | The inclusive maximum value. |

**Returns** — `true` if the value falls within range, inclusive of `minimum` and `maximum`; otherwise, `false`.

```csharp
bool valid = 5.IsWithinRangeInclusive(1, 5); // True
```

### IsWithinRangeExclusive&lt;T&gt;(this T, T, T)

```csharp
public static bool IsWithinRangeExclusive<T>(this T left, T minimum, T maximum) where T : IComparable<T>
```

Determines whether the current value falls within range, exclusive of the specified minimum and maximum values.

| Parameter | Type | Description |
| --- | --- | --- |
| `left` | `T` | The current `T` instance. |
| `minimum` | `T` | The exclusive minimum value. |
| `maximum` | `T` | The exclusive maximum value. |

**Returns** — `true` if the value falls within range, exclusive of `minimum` and `maximum`; otherwise, `false`.

```csharp
bool valid = 5.IsWithinRangeExclusive(1, 5); // False (5 is excluded)
```

---

## ISpanParsableExtensions

Extension methods for [`ISpanParsable<TSelf>`](https://learn.microsoft.com/dotnet/api/system.ispanparsable-1) types, providing a throwing parse helper.

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class ISpanParsableExtensions
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ParseOrThrow<T>(ReadOnlySpan<char>, IFormatProvider?)`](#parseorthrowtreadonlyspanchar-iformatprovider) | `T` | Parses the specified value, or throws a `FormatException` if it cannot be parsed. |

### ParseOrThrow&lt;T&gt;(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
public static T ParseOrThrow<T>(ReadOnlySpan<char> value, IFormatProvider? provider = null)
    where T : ISpanParsable<T>
```

Tries to parse the specified `value` using `T.TryParse`, or throws a `FormatException` if the value cannot be parsed. This is a `static` member exposed on the type `T` itself.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The value to parse. |
| `provider` | `IFormatProvider?` | An object that provides culture-specific formatting information about the value. Defaults to `null`. |

**Returns** — A new instance of `T` parsed from the specified value.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | The value cannot be parsed. |

```csharp
int number = int.ParseOrThrow("123"); // 123
Guid id = Guid.ParseOrThrow("00000000-0000-0000-0000-000000000000");
```

---

## ObjectExtensions

Extension methods for `object` instances, including functional pipe helpers, record-style string formatting, and conversions to [`Optional<T>`](OnixLabs.Core.Optional) and [`Result<T>`](OnixLabs.Core.Result-T).

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class ObjectExtensions
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Apply<T>(this T, Action<T>)`](#applytthis-t-actiont) | `T` | Invokes an action with the current reference-type value and returns the value. |
| [`Apply<T>(this T, Func<T, T>)`](#applytthis-t-funct-t) | `T` | Invokes a function with the current value-type value and returns its result. |
| [`Let<TSource, TResult>(this TSource, Func<TSource, TResult>)`](#lettsource-tresultthis-tsource-functsource-tresult) | `TResult` | Invokes a function with the current value and returns its result. |
| [`ToRecordString(this object?)`](#torecordstringthis-object) | `string` | Gets a record-like string representation of the current object. |
| [`ToStringOrNull(this object?)`](#tostringornullthis-object) | `string` | Gets a string representation, or the literal `"null"` when the object is `null`. |
| [`ToOptional<T>(this T?)` (class)](#tooptionaltthis-t-class) | `Optional<T>` | Wraps a reference-type value as an `Optional<T>`. |
| [`ToOptional<T>(this T?)` (struct)](#tooptionaltthis-t-struct) | `Optional<T>` | Wraps a value-type value as an `Optional<T>`. |
| [`ToOptionalAsync<T>(this Task<T?>, CancellationToken)` (class)](#tooptionalasynctthis-taskt-cancellationtoken-class) | `Task<Optional<T>>` | Asynchronously wraps a reference-type value as an `Optional<T>`. |
| [`ToOptionalAsync<T>(this Task<T?>, CancellationToken)` (struct)](#tooptionalasynctthis-taskt-cancellationtoken-struct) | `Task<Optional<T>>` | Asynchronously wraps a value-type value as an `Optional<T>`. |
| [`ToSuccess<T>(this T)`](#tosuccesstthis-t) | `Success<T>` | Wraps the current value as a `Success<T>` result. |
| [`ToSuccessAsync<T>(this Task<T>, CancellationToken)`](#tosuccessasynctthis-taskt-cancellationtoken) | `Task<Success<T>>` | Asynchronously wraps the current value as a `Success<T>` result. |
| [`TryGetNonNull<T>(this T?, out T)`](#trygetnonnulltthis-t-out-t) | `bool` | Attempts to extract a non-null value from the current nullable object. |

### Apply&lt;T&gt;(this T, Action&lt;T&gt;)

```csharp
public static T Apply<T>(this T value, Action<T> action) where T : class
```

Calls the specified `Action<T>` with the current `value`, then returns the value unchanged. Useful for configuring a reference-type object in a fluent chain.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The value to pass to the action. |
| `action` | `Action<T>` | The action into which `value` is passed. |

**Returns** — The current `value`, after the action has executed.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | `action` is `null`. |

```csharp
var list = new List<int>().Apply(items => items.Add(1)).Apply(items => items.Add(2));
// list contains { 1, 2 }
```

### Apply&lt;T&gt;(this T, Func&lt;T, T&gt;)

```csharp
public static T Apply<T>(this T value, Func<T, T> function) where T : struct
```

Calls the specified `Func<T, T>` with the current value-type `value` and returns its result. This overload is constrained to value types.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The value to pass to the function. |
| `function` | `Func<T, T>` | The function into which `value` is passed. |

**Returns** — The result of `function`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | `function` is `null`. |

```csharp
int result = 10.Apply(value => value * 2); // 20
```

### Let&lt;TSource, TResult&gt;(this TSource, Func&lt;TSource, TResult&gt;)

```csharp
public static TResult Let<TSource, TResult>(this TSource value, Func<TSource, TResult> function)
```

Calls the specified `Func<TSource, TResult>` with the current `value` as its argument and returns the result, transforming the value into a new type.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `TSource` | The value to pass to the function. |
| `function` | `Func<TSource, TResult>` | The function into which `value` is passed. |

**Returns** — The result of `function`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | `function` is `null`. |

```csharp
int length = "Hello".Let(text => text.Length); // 5
```

### ToRecordString(this object?)

```csharp
public static string ToRecordString(this object? value)
```

Gets a record-like `string` representation of the current `object` instance, listing its public instance properties as `Name = Value` pairs inside braces. Returns the literal `"null"` when `value` is `null`.

> **Note**
> This method is designed specifically for record-like objects and may produce undesirable results when applied to primitive-like objects.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `object?` | The current `object` instance. |

**Returns** — A record-like `string` representation of the current `object` instance.

```csharp
var point = new { X = 1, Y = 2 };
string text = point.ToRecordString(); // e.g. "<>f__AnonymousType { X = 1, Y = 2 }"
```

### ToStringOrNull(this object?)

```csharp
public static string ToStringOrNull(this object? value)
```

Obtains a `string` representation of the current `object`, or the string literal `"null"` if the current object is `null`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `object?` | The current `object` instance. |

**Returns** — The result of `value.ToString()`, or `"null"` when `value` is `null`.

### ToOptional&lt;T&gt;(this T?) (class)

```csharp
public static Optional<T> ToOptional<T>(this T? value) where T : notnull
```

Obtains an [`Optional<T>`](OnixLabs.Core.Optional) representation of the current reference-type `object`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T?` | The `object` to wrap as an `Optional<T>` value. |

**Returns** — An `Optional<T>` representation of the current `object`.

```csharp
Optional<string> some = "value".ToOptional();
Optional<string> none = ((string?)null).ToOptional();
```

### ToOptional&lt;T&gt;(this T?) (struct)

```csharp
public static Optional<T> ToOptional<T>(this T? value) where T : struct
```

Obtains an [`Optional<T>`](OnixLabs.Core.Optional) representation of the current value-type `object`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T?` | The `object` to wrap as an `Optional<T>` value. |

**Returns** — An `Optional<T>` representation of the current `object`.

```csharp
Optional<int> some = ((int?)42).ToOptional();
```

### ToOptionalAsync&lt;T&gt;(this Task&lt;T?&gt;, CancellationToken) (class)

```csharp
public static async Task<Optional<T>> ToOptionalAsync<T>(this Task<T?> value, CancellationToken token = default)
    where T : notnull
```

Asynchronously obtains an [`Optional<T>`](OnixLabs.Core.Optional) representation of the current reference-type `object` produced by the awaited task.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `Task<T?>` | The task whose result is wrapped as an `Optional<T>` value. |
| `token` | `CancellationToken` | A cancellation token that can be used to cancel long-running tasks. Defaults to `default`. |

**Returns** — A task that produces an `Optional<T>` representation of the awaited result.

### ToOptionalAsync&lt;T&gt;(this Task&lt;T?&gt;, CancellationToken) (struct)

```csharp
public static async Task<Optional<T>> ToOptionalAsync<T>(this Task<T?> value, CancellationToken token = default)
    where T : struct
```

Asynchronously obtains an [`Optional<T>`](OnixLabs.Core.Optional) representation of the current value-type `object` produced by the awaited task.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `Task<T?>` | The task whose result is wrapped as an `Optional<T>` value. |
| `token` | `CancellationToken` | A cancellation token that can be used to cancel long-running tasks. Defaults to `default`. |

**Returns** — A task that produces an `Optional<T>` representation of the awaited result.

### ToSuccess&lt;T&gt;(this T)

```csharp
public static Success<T> ToSuccess<T>(this T value)
```

Obtains a [`Success<T>`](OnixLabs.Core.Result-T) representation of the current `object`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The `object` to wrap as a `Success<T>` result. |

**Returns** — A `Success<T>` representation of the current `object`.

```csharp
Success<int> success = 42.ToSuccess();
```

### ToSuccessAsync&lt;T&gt;(this Task&lt;T&gt;, CancellationToken)

```csharp
public static async Task<Success<T>> ToSuccessAsync<T>(this Task<T> value, CancellationToken token = default)
```

Asynchronously obtains a [`Success<T>`](OnixLabs.Core.Result-T) representation of the value produced by the awaited task.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `Task<T>` | The task whose result is wrapped as a `Success<T>` result. |
| `token` | `CancellationToken` | A cancellation token that can be used to cancel long-running tasks. Defaults to `default`. |

**Returns** — A task that produces a `Success<T>` representation of the awaited result.

### TryGetNonNull&lt;T&gt;(this T?, out T)

```csharp
public static bool TryGetNonNull<T>(this T? value, [NotNullWhen(true)] out T result)
```

Attempts to extract a non-null value from the current nullable `object`. When the method returns `true`, `result` is guaranteed non-null (annotated with `[NotNullWhen(true)]`).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T?` | The current nullable `object` to test for nullability. |
| `result` | `out T` | The non-null value when this method returns `true`; otherwise, `null`. |

**Returns** — `true` if the current nullable `object` is not null; otherwise, `false`.

```csharp
string? maybe = GetValueOrNull();

if (maybe.TryGetNonNull(out string value))
{
    Console.WriteLine(value.Length);
}
```

---

## RandomExtensions

Extension methods for [`Random`](https://learn.microsoft.com/dotnet/api/system.random) instances.

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class RandomExtensions
```

### Methods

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

---

## ReadOnlySequenceExtensions

Extension methods for [`ReadOnlySequence<T>`](https://learn.microsoft.com/dotnet/api/system.buffers.readonlysequence-1) instances.

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class ReadOnlySequenceExtensions
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`CopyTo<T>(out T[])`](#copytotout-t) | `void` | Copies the current sequence to a new `T` array. |

### CopyTo&lt;T&gt;(out T[])

```csharp
public void CopyTo<T>(out T[] array)
```

Copies the current `ReadOnlySequence<T>` to the specified `T` array. When the sequence is a single segment, the array is materialized directly from that segment's span; otherwise a new array of `Length` elements is allocated and the multi-segment sequence is copied into it.

| Parameter | Type | Description |
| --- | --- | --- |
| `array` | `out T[]` | The `T` array to copy into. Assigned by the method. |

```csharp
ReadOnlySequence<byte> sequence = new(buffer);
sequence.CopyTo(out byte[] bytes);
```

---

## StringExtensions

Extension methods for `string` instances, covering nth-occurrence indexing, delimiter-based substring extraction, repetition, wrapping, encoding/parsing conversions, and escaping.

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class StringExtensions
```

All comparison-based methods default to `StringComparison.Ordinal`.

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`NthIndexOf(char, int)`](#nthindexofchar-int) | `int` | Index of the nth occurrence of a character, or -1. |
| [`NthIndexOf(string, int, StringComparison)`](#nthindexofstring-int-stringcomparison) | `int` | Index of the nth occurrence of a substring, or -1. |
| [`Repeat(int)`](#repeatint) | `string` | Repeats the string the specified number of times. |
| [`SubstringBeforeFirst(char, string?)`](#substringbeforefirstchar-string) | `string` | Sub-string before the first occurrence of a character. |
| [`SubstringBeforeFirst(string, string?, StringComparison)`](#substringbeforefirststring-string-stringcomparison) | `string` | Sub-string before the first occurrence of a substring. |
| [`SubstringBeforeLast(char, string?)`](#substringbeforelastchar-string) | `string` | Sub-string before the last occurrence of a character. |
| [`SubstringBeforeLast(string, string?, StringComparison)`](#substringbeforelaststring-string-stringcomparison) | `string` | Sub-string before the last occurrence of a substring. |
| [`SubstringAfterFirst(char, string?)`](#substringafterfirstchar-string) | `string` | Sub-string after the first occurrence of a character. |
| [`SubstringAfterFirst(string, string?, StringComparison)`](#substringafterfirststring-string-stringcomparison) | `string` | Sub-string after the first occurrence of a substring. |
| [`SubstringAfterLast(char, string?)`](#substringafterlastchar-string) | `string` | Sub-string after the last occurrence of a character. |
| [`SubstringAfterLast(string, string?, StringComparison)`](#substringafterlaststring-string-stringcomparison) | `string` | Sub-string after the last occurrence of a substring. |
| [`SubstringBeforeNth(char, int, string?)`](#substringbeforenthchar-int-string) | `string` | Sub-string before the nth occurrence of a character. |
| [`SubstringBeforeNth(string, int, string?, StringComparison)`](#substringbeforenthstring-int-string-stringcomparison) | `string` | Sub-string before the nth occurrence of a substring. |
| [`SubstringAfterNth(char, int, string?)`](#substringafternthchar-int-string) | `string` | Sub-string after the nth occurrence of a character. |
| [`SubstringAfterNth(string, int, string?, StringComparison)`](#substringafternthstring-int-string-stringcomparison) | `string` | Sub-string after the nth occurrence of a substring. |
| [`ToByteArray(Encoding?)`](#tobytearrayencoding) | `byte[]` | Encodes the string into a `byte[]`. |
| [`ToDateTime(IFormatProvider?, DateTimeStyles)`](#todatetimeiformatprovider-datetimestyles) | `DateTime` | Parses the string into a `DateTime`. |
| [`ToDateOnly(IFormatProvider?, DateTimeStyles)`](#todateonlyiformatprovider-datetimestyles) | `DateOnly` | Parses the string into a `DateOnly`. |
| [`ToTimeOnly(IFormatProvider?, DateTimeStyles)`](#totimeonlyiformatprovider-datetimestyles) | `TimeOnly` | Parses the string into a `TimeOnly`. |
| [`ToEscapedString()`](#toescapedstring) | `string` | Formats escape characters as escape character literals. |
| [`TryCopyTo(Span<char>, out int)`](#trycopytospanchar-out-int) | `bool` | Tries to copy the string into a destination span. |
| [`Wrap(char, char)`](#wrapchar-char) | `string` | Wraps the string between two characters. |
| [`Wrap(string, string)`](#wrapstring-string) | `string` | Wraps the string between two substrings. |

### NthIndexOf(char, int)

```csharp
public int NthIndexOf(char seekValue, int count)
```

Obtains the zero-based index of the nth occurrence of the specified character in this instance. Returns -1 if the receiver is null or empty, if `count` is less than or equal to zero, or if the specified occurrence does not exist.

| Parameter | Type | Description |
| --- | --- | --- |
| `seekValue` | `char` | The character to seek. |
| `count` | `int` | The 1-based occurrence number to locate. |

**Returns** — The zero-based index of the nth occurrence of `seekValue`, if found; otherwise, -1.

```csharp
int index = "a.b.c.d".NthIndexOf('.', 2); // 3
```

### NthIndexOf(string, int, StringComparison)

```csharp
public int NthIndexOf(string seekValue, int count, StringComparison comparison = StringComparison.Ordinal)
```

Obtains the zero-based index of the nth occurrence of the specified substring in this instance. Returns -1 if the receiver or `seekValue` is null or empty, if `count` is less than or equal to zero, or if the specified occurrence does not exist.

| Parameter | Type | Description |
| --- | --- | --- |
| `seekValue` | `string` | The substring to seek. |
| `count` | `int` | The 1-based occurrence number to locate. |
| `comparison` | `StringComparison` | The comparison used to compare the receiver and `seekValue`. Defaults to `StringComparison.Ordinal`. |

**Returns** — The zero-based index of the nth occurrence of `seekValue`, if found; otherwise, -1.

### Repeat(int)

```csharp
public string Repeat(int count)
```

Repeats the current `string` by the specified number of repetitions. Returns `string.Empty` when `count` is less than or equal to zero.

| Parameter | Type | Description |
| --- | --- | --- |
| `count` | `int` | The number of repetitions of the current `string`. |

**Returns** — A new `string` representing the repetition of the current `string`.

```csharp
string line = "ab".Repeat(3); // "ababab"
```

### SubstringBeforeFirst(char, string?)

```csharp
public string SubstringBeforeFirst(char delimiter, string? defaultValue = null)
```

Obtains a sub-string before the first occurrence of the specified delimiter.

| Parameter | Type | Description |
| --- | --- | --- |
| `delimiter` | `char` | The delimiter to find within the current `string`. |
| `defaultValue` | `string?` | The value to return when the delimiter is not found. If `null`, the current `string` is returned. |

**Returns** — The sub-string before the first occurrence of `delimiter`; otherwise, `defaultValue` or the current `string` when `defaultValue` is `null`.

```csharp
string name = "user@example.com".SubstringBeforeFirst('@'); // "user"
```

### SubstringBeforeFirst(string, string?, StringComparison)

```csharp
public string SubstringBeforeFirst(string delimiter, string? defaultValue = null, StringComparison comparison = StringComparison.Ordinal)
```

Obtains a sub-string before the first occurrence of the specified delimiter substring.

| Parameter | Type | Description |
| --- | --- | --- |
| `delimiter` | `string` | The delimiter to find within the current `string`. |
| `defaultValue` | `string?` | The value to return when the delimiter is not found. If `null`, the current `string` is returned. |
| `comparison` | `StringComparison` | The culture, case and sort rules applied when searching. Defaults to `StringComparison.Ordinal`. |

**Returns** — The sub-string before the first occurrence of `delimiter`; otherwise, `defaultValue` or the current `string` when `defaultValue` is `null`.

### SubstringBeforeLast(char, string?)

```csharp
public string SubstringBeforeLast(char delimiter, string? defaultValue = null)
```

Obtains a sub-string before the last occurrence of the specified delimiter.

| Parameter | Type | Description |
| --- | --- | --- |
| `delimiter` | `char` | The delimiter to find within the current `string`. |
| `defaultValue` | `string?` | The value to return when the delimiter is not found. If `null`, the current `string` is returned. |

**Returns** — The sub-string before the last occurrence of `delimiter`; otherwise, `defaultValue` or the current `string` when `defaultValue` is `null`.

```csharp
string path = "a/b/c/file.txt".SubstringBeforeLast('/'); // "a/b/c"
```

### SubstringBeforeLast(string, string?, StringComparison)

```csharp
public string SubstringBeforeLast(string delimiter, string? defaultValue = null, StringComparison comparison = StringComparison.Ordinal)
```

Obtains a sub-string before the last occurrence of the specified delimiter substring.

| Parameter | Type | Description |
| --- | --- | --- |
| `delimiter` | `string` | The delimiter to find within the current `string`. |
| `defaultValue` | `string?` | The value to return when the delimiter is not found. If `null`, the current `string` is returned. |
| `comparison` | `StringComparison` | The culture, case and sort rules applied when searching. Defaults to `StringComparison.Ordinal`. |

**Returns** — The sub-string before the last occurrence of `delimiter`; otherwise, `defaultValue` or the current `string` when `defaultValue` is `null`.

### SubstringAfterFirst(char, string?)

```csharp
public string SubstringAfterFirst(char delimiter, string? defaultValue = null)
```

Obtains a sub-string after the first occurrence of the specified delimiter.

| Parameter | Type | Description |
| --- | --- | --- |
| `delimiter` | `char` | The delimiter to find within the current `string`. |
| `defaultValue` | `string?` | The value to return when the delimiter is not found. If `null`, the current `string` is returned. |

**Returns** — The sub-string after the first occurrence of `delimiter`; otherwise, `defaultValue` or the current `string` when `defaultValue` is `null`.

```csharp
string domain = "user@example.com".SubstringAfterFirst('@'); // "example.com"
```

### SubstringAfterFirst(string, string?, StringComparison)

```csharp
public string SubstringAfterFirst(string delimiter, string? defaultValue = null, StringComparison comparison = StringComparison.Ordinal)
```

Obtains a sub-string after the first occurrence of the specified delimiter substring.

| Parameter | Type | Description |
| --- | --- | --- |
| `delimiter` | `string` | The delimiter to find within the current `string`. |
| `defaultValue` | `string?` | The value to return when the delimiter is not found. If `null`, the current `string` is returned. |
| `comparison` | `StringComparison` | The culture, case and sort rules applied when searching. Defaults to `StringComparison.Ordinal`. |

**Returns** — The sub-string after the first occurrence of `delimiter`; otherwise, `defaultValue` or the current `string` when `defaultValue` is `null`.

### SubstringAfterLast(char, string?)

```csharp
public string SubstringAfterLast(char delimiter, string? defaultValue = null)
```

Obtains a sub-string after the last occurrence of the specified delimiter.

| Parameter | Type | Description |
| --- | --- | --- |
| `delimiter` | `char` | The delimiter to find within the current `string`. |
| `defaultValue` | `string?` | The value to return when the delimiter is not found. If `null`, the current `string` is returned. |

**Returns** — The sub-string after the last occurrence of `delimiter`; otherwise, `defaultValue` or the current `string` when `defaultValue` is `null`.

```csharp
string extension = "archive.tar.gz".SubstringAfterLast('.'); // "gz"
```

### SubstringAfterLast(string, string?, StringComparison)

```csharp
public string SubstringAfterLast(string delimiter, string? defaultValue = null, StringComparison comparison = StringComparison.Ordinal)
```

Obtains a sub-string after the last occurrence of the specified delimiter substring.

| Parameter | Type | Description |
| --- | --- | --- |
| `delimiter` | `string` | The delimiter to find within the current `string`. |
| `defaultValue` | `string?` | The value to return when the delimiter is not found. If `null`, the current `string` is returned. |
| `comparison` | `StringComparison` | The culture, case and sort rules applied when searching. Defaults to `StringComparison.Ordinal`. |

**Returns** — The sub-string after the last occurrence of `delimiter`; otherwise, `defaultValue` or the current `string` when `defaultValue` is `null`.

### SubstringBeforeNth(char, int, string?)

```csharp
public string SubstringBeforeNth(char seekValue, int count, string? defaultValue = null)
```

Obtains a sub-string before the nth occurrence of the specified character. If the nth occurrence is not found, returns `defaultValue`, or the entire string when `defaultValue` is `null`.

| Parameter | Type | Description |
| --- | --- | --- |
| `seekValue` | `char` | The character to find the nth occurrence of. |
| `count` | `int` | The nth occurrence to find. |
| `defaultValue` | `string?` | The value to return if the nth occurrence is not found. If `null`, the current `string` is returned. |

**Returns** — The sub-string before the nth occurrence of `seekValue` if found; otherwise, `defaultValue` or the entire string when `defaultValue` is `null`.

```csharp
string head = "a.b.c.d".SubstringBeforeNth('.', 2); // "a.b"
```

### SubstringBeforeNth(string, int, string?, StringComparison)

```csharp
public string SubstringBeforeNth(string seekValue, int count, string? defaultValue = null, StringComparison comparison = StringComparison.Ordinal)
```

Obtains a sub-string before the nth occurrence of the specified substring. If the nth occurrence is not found, returns `defaultValue`, or the entire string when `defaultValue` is `null`.

| Parameter | Type | Description |
| --- | --- | --- |
| `seekValue` | `string` | The substring to find the nth occurrence of. |
| `count` | `int` | The nth occurrence to find. |
| `defaultValue` | `string?` | The value to return if the nth occurrence is not found. If `null`, the current `string` is returned. |
| `comparison` | `StringComparison` | The comparison used to compare the receiver and `seekValue`. Defaults to `StringComparison.Ordinal`. |

**Returns** — The sub-string before the nth occurrence of `seekValue` if found; otherwise, `defaultValue` or the entire string when `defaultValue` is `null`.

### SubstringAfterNth(char, int, string?)

```csharp
public string SubstringAfterNth(char seekValue, int count, string? defaultValue = null)
```

Obtains a sub-string after the nth occurrence of the specified character. If the nth occurrence is not found, returns `defaultValue`, or the entire string when `defaultValue` is `null`.

| Parameter | Type | Description |
| --- | --- | --- |
| `seekValue` | `char` | The character to find the nth occurrence of. |
| `count` | `int` | The nth occurrence to find. |
| `defaultValue` | `string?` | The value to return if the nth occurrence is not found. If `null`, the current `string` is returned. |

**Returns** — The sub-string after the nth occurrence of `seekValue` if found; otherwise, `defaultValue` or the entire string when `defaultValue` is `null`.

```csharp
string tail = "a.b.c.d".SubstringAfterNth('.', 2); // "c.d"
```

### SubstringAfterNth(string, int, string?, StringComparison)

```csharp
public string SubstringAfterNth(string seekValue, int count, string? defaultValue = null, StringComparison comparison = StringComparison.Ordinal)
```

Obtains a sub-string after the nth occurrence of the specified substring. If the nth occurrence is not found, returns `defaultValue`, or the entire string when `defaultValue` is `null`.

| Parameter | Type | Description |
| --- | --- | --- |
| `seekValue` | `string` | The substring to find the nth occurrence of. |
| `count` | `int` | The nth occurrence to find. |
| `defaultValue` | `string?` | The value to return if the nth occurrence is not found. If `null`, the current `string` is returned. |
| `comparison` | `StringComparison` | The comparison used to compare the receiver and `seekValue`. Defaults to `StringComparison.Ordinal`. |

**Returns** — The sub-string after the nth occurrence of `seekValue` if found; otherwise, `defaultValue` or the entire string when `defaultValue` is `null`.

### ToByteArray(Encoding?)

```csharp
public byte[] ToByteArray(Encoding? encoding = null)
```

Converts the current `string` instance into a new `byte[]` array. When `encoding` is `null`, a default encoding is used.

| Parameter | Type | Description |
| --- | --- | --- |
| `encoding` | `Encoding?` | The encoding used to convert the current `string` into a `byte[]`. Defaults to `null`. |

**Returns** — A new `byte[]` representation of the current `string`.

```csharp
byte[] bytes = "Hello".ToByteArray(Encoding.UTF8);
```

### ToDateTime(IFormatProvider?, DateTimeStyles)

```csharp
public DateTime ToDateTime(IFormatProvider? provider = null, DateTimeStyles styles = DateTimeStyles.None)
```

Converts the current `string` instance into a new `DateTime` instance via `DateTime.Parse`.

| Parameter | Type | Description |
| --- | --- | --- |
| `provider` | `IFormatProvider?` | An object that provides culture-specific formatting information. Defaults to `null`. |
| `styles` | `DateTimeStyles` | A bit-wise combination of values that indicate the permitted style elements. Defaults to `DateTimeStyles.None`. |

**Returns** — A new `DateTime` instance parsed from the current `string`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | The current `string` is not a recognised `DateTime`. |

### ToDateOnly(IFormatProvider?, DateTimeStyles)

```csharp
public DateOnly ToDateOnly(IFormatProvider? provider = null, DateTimeStyles styles = DateTimeStyles.None)
```

Converts the current `string` instance into a new `DateOnly` instance via `DateOnly.Parse`.

| Parameter | Type | Description |
| --- | --- | --- |
| `provider` | `IFormatProvider?` | An object that provides culture-specific formatting information. Defaults to `null`. |
| `styles` | `DateTimeStyles` | A bit-wise combination of values that indicate the permitted style elements. Defaults to `DateTimeStyles.None`. |

**Returns** — A new `DateOnly` instance parsed from the current `string`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | The current `string` is not a recognised `DateOnly`. |

### ToTimeOnly(IFormatProvider?, DateTimeStyles)

```csharp
public TimeOnly ToTimeOnly(IFormatProvider? provider = null, DateTimeStyles styles = DateTimeStyles.None)
```

Converts the current `string` instance into a new `TimeOnly` instance via `TimeOnly.Parse`.

| Parameter | Type | Description |
| --- | --- | --- |
| `provider` | `IFormatProvider?` | An object that provides culture-specific formatting information. Defaults to `null`. |
| `styles` | `DateTimeStyles` | A bit-wise combination of values that indicate the permitted style elements. Defaults to `DateTimeStyles.None`. |

**Returns** — A new `TimeOnly` instance parsed from the current `string`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | The current `string` is not a recognised `TimeOnly`. |

### ToEscapedString()

```csharp
public string ToEscapedString()
```

Obtains a `string` with all escape characters formatted as escape character literals. Newline, carriage return, tab, double quote, single quote and backslash are rendered as their escape sequences; other control characters are rendered as `\uXXXX`.

**Returns** — A `string` with all escape characters formatted as escape character literals.

```csharp
string escaped = "line1\nline2\t\"quoted\"".ToEscapedString();
// "line1\\nline2\\t\\\"quoted\\\""
```

### TryCopyTo(Span&lt;char&gt;, out int)

```csharp
public bool TryCopyTo(Span<char> destination, out int charsWritten)
```

Tries to copy the current `string` instance into the destination `Span<char>`.

| Parameter | Type | Description |
| --- | --- | --- |
| `destination` | `Span<char>` | The span into which the current `string` contents are copied. |
| `charsWritten` | `out int` | The number of characters written to `destination`; `0` when the copy fails. |

**Returns** — `true` if the current `string` was copied into `destination`; otherwise, `false` if the destination was too short.

### Wrap(char, char)

```csharp
public string Wrap(char before, char after)
```

Wraps the current `string` instance between the specified before and after `char` instances.

| Parameter | Type | Description |
| --- | --- | --- |
| `before` | `char` | The `char` that should precede the current `string`. |
| `after` | `char` | The `char` that should succeed the current `string`. |

**Returns** — A new `string` representing the current `string` wrapped between `before` and `after`.

```csharp
string wrapped = "value".Wrap('[', ']'); // "[value]"
```

### Wrap(string, string)

```csharp
public string Wrap(string before, string after)
```

Wraps the current `string` instance between the specified before and after `string` instances.

| Parameter | Type | Description |
| --- | --- | --- |
| `before` | `string` | The `string` that should precede the current `string`. |
| `after` | `string` | The `string` that should succeed the current `string`. |

**Returns** — A new `string` representing the current `string` wrapped between `before` and `after`.

```csharp
string wrapped = "value".Wrap("<<", ">>"); // "<<value>>"
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.Linq](OnixLabs.Core.Linq)
- [OnixLabs.Core.Text.Extensions](OnixLabs.Core.Text.Extensions)
- [OnixLabs.Core.Optional](OnixLabs.Core.Optional)
- [OnixLabs.Core.Result&lt;T&gt;](OnixLabs.Core.Result-T)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
