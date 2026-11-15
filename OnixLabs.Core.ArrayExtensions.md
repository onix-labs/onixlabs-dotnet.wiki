# ArrayExtensions Class

Extension methods for arrays, including generic-array copying and concatenation, and a `byte[]`-to-`string` conversion.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `ArrayExtensions` |

## Definition

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class ArrayExtensions
```

> **Note**
> This class is decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, which keeps the container class itself out of IntelliSense lists while its extension methods remain fully usable on the receiver types. Bring the methods into scope with `using OnixLabs.Core;`.

## Remarks

`ArrayExtensions` provides helpers that operate on generic `T[]` arrays and on `byte[]` specifically. The copy methods produce new arrays rather than mutating the receiver. Several of these methods use C# 14 *extension blocks* (`extension(Receiver receiver) { ... }`), so the receiver type appears in the block declaration rather than as a `this` parameter; the signatures shown below are the call-site signatures as consumed by user code.

## Methods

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

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.DateTimeExtensions](OnixLabs.Core.DateTimeExtensions)
- [OnixLabs.Core.ComparableExtensions](OnixLabs.Core.ComparableExtensions)
- [OnixLabs.Core.ISpanParsableExtensions](OnixLabs.Core.ISpanParsableExtensions)
- [OnixLabs.Core.ObjectExtensions](OnixLabs.Core.ObjectExtensions)
- [OnixLabs.Core.RandomExtensions](OnixLabs.Core.RandomExtensions)
- [OnixLabs.Core.ReadOnlySequenceExtensions](OnixLabs.Core.ReadOnlySequenceExtensions)
- [OnixLabs.Core.ReadOnlySpanExtensions](OnixLabs.Core.ReadOnlySpanExtensions)
- [OnixLabs.Core.StringExtensions](OnixLabs.Core.StringExtensions)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
