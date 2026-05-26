# OnixLabs.Core.Text Extensions

Extension methods that streamline working with `Encoding`, `ReadOnlySpan<byte>`, and `StringBuilder` instances within the text and Base value codec APIs.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |

## Remarks

This page documents the public static extension classes declared in the `OnixLabs.Core.Text` namespace. Each class augments a single receiver type:

- [`EncodingExtensions`](#encodingextensions) — null-safe access to an `Encoding` and span-based byte conversion.
- [`ReadOnlySpanExtensions`](#readonlyspanextensions) — fluent conversion of a `ReadOnlySpan<byte>` into the [Base16](OnixLabs.Core.Text.Base16), [Base32](OnixLabs.Core.Text.Base32), [Base58](OnixLabs.Core.Text.Base58), and [Base64](OnixLabs.Core.Text.Base64) value types.
- [`StringBuilderExtensions`](#stringbuilderextensions) — appending, prepending, trimming, and wrapping helpers for `StringBuilder`.

> **Note**
> All three classes are decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, which hides them from IntelliSense completion lists in some IDE configurations. The methods remain fully public and callable; they primarily support the Base value codecs and other internal text formatting throughout the library.

## EncodingExtensions

Provides extension methods for `Encoding` instances. These methods are exposed through a C# extension block over a receiver of type `Encoding?`, so they may be invoked even when the receiver is `null`.

```csharp
public static class EncodingExtensions
```

| Method | Returns | Description |
| --- | --- | --- |
| [`GetOrDefault()`](#getordefault) | `Encoding` | Gets the current encoding, or the default encoding if the receiver is `null`. |
| [`GetBytes(ReadOnlySpan<char>)`](#getbytesreadonlyspanchar) | `byte[]` | Obtains a byte array from the specified character span using the current or default encoding. |

---

### GetOrDefault()

```csharp
public Encoding GetOrDefault()
```

Gets the current `Encoding`, or the default encoding if the current `Encoding` is `null`. The default encoding is `Encoding.UTF8`.

**Returns** — The receiving `Encoding`, or `Encoding.UTF8` when the receiver is `null`.

```csharp
using OnixLabs.Core.Text;
using System.Text;

Encoding? maybeNull = null;
Encoding encoding = maybeNull.GetOrDefault(); // Encoding.UTF8

Encoding ascii = Encoding.ASCII.GetOrDefault(); // Encoding.ASCII
```

### GetBytes(ReadOnlySpan&lt;char&gt;)

```csharp
public byte[] GetBytes(ReadOnlySpan<char> value)
```

Obtains a `byte` array from the specified `ReadOnlySpan<char>` instance, encoding the characters using the receiving `Encoding`, or `Encoding.UTF8` when the receiver is `null` (see [`GetOrDefault()`](#getordefault)).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The value from which to obtain a `byte` array. |

**Returns** — A `byte` array containing the encoded representation of `value`.

```csharp
using OnixLabs.Core.Text;
using System.Text;

byte[] utf8 = Encoding.UTF8.GetBytes("ABC");   // [ 0x41, 0x42, 0x43 ]

Encoding? fallback = null;
byte[] viaDefault = fallback.GetBytes("ABC");  // encoded as UTF-8
```

## ReadOnlySpanExtensions

Provides extension methods for `ReadOnlySpan<T>` instances. The methods are exposed through a C# extension block over a receiver of type `ReadOnlySpan<byte>`, and convert the underlying bytes into the corresponding Base value type.

```csharp
public static class ReadOnlySpanExtensions
```

| Method | Returns | Description |
| --- | --- | --- |
| [`ToBase16()`](#tobase16) | [`Base16`](OnixLabs.Core.Text.Base16) | Converts the current byte span into a new `Base16` instance. |
| [`ToBase32()`](#tobase32) | [`Base32`](OnixLabs.Core.Text.Base32) | Converts the current byte span into a new `Base32` instance. |
| [`ToBase58()`](#tobase58) | [`Base58`](OnixLabs.Core.Text.Base58) | Converts the current byte span into a new `Base58` instance. |
| [`ToBase64()`](#tobase64) | [`Base64`](OnixLabs.Core.Text.Base64) | Converts the current byte span into a new `Base64` instance. |

---

### ToBase16()

```csharp
public Base16 ToBase16()
```

Converts the current `ReadOnlySpan<byte>` into a new [`Base16`](OnixLabs.Core.Text.Base16) instance.

**Returns** — A new `Base16` instance wrapping the bytes in the span.

### ToBase32()

```csharp
public Base32 ToBase32()
```

Converts the current `ReadOnlySpan<byte>` into a new [`Base32`](OnixLabs.Core.Text.Base32) instance.

**Returns** — A new `Base32` instance wrapping the bytes in the span.

### ToBase58()

```csharp
public Base58 ToBase58()
```

Converts the current `ReadOnlySpan<byte>` into a new [`Base58`](OnixLabs.Core.Text.Base58) instance.

**Returns** — A new `Base58` instance wrapping the bytes in the span.

### ToBase64()

```csharp
public Base64 ToBase64()
```

Converts the current `ReadOnlySpan<byte>` into a new [`Base64`](OnixLabs.Core.Text.Base64) instance.

**Returns** — A new `Base64` instance wrapping the bytes in the span.

```csharp
using OnixLabs.Core.Text;

ReadOnlySpan<byte> data = [ 0x01, 0x02, 0x03 ];

Base16 base16 = data.ToBase16();
Base32 base32 = data.ToBase32();
Base58 base58 = data.ToBase58();
Base64 base64 = data.ToBase64();
```

## StringBuilderExtensions

Provides extension methods for `StringBuilder` instances, complementing the built-in `Append`/`Insert` API with prepend, trim, and wrap operations. Every method returns the same `StringBuilder` instance, enabling fluent chaining.

```csharp
public static class StringBuilderExtensions
```

| Method | Returns | Description |
| --- | --- | --- |
| [`Append(params object[])`](#appendparams-object) | `StringBuilder` | Appends the specified values with no separator. |
| [`Prepend(object)`](#prependobject) | `StringBuilder` | Prepends the specified `object` value. |
| [`Prepend(char)`](#prependchar) | `StringBuilder` | Prepends the specified `char` value. |
| [`Prepend(string)`](#prependstring) | `StringBuilder` | Prepends the specified `string` value. |
| [`Prepend(params object[])`](#prependparams-object) | `StringBuilder` | Prepends the specified values with no separator. |
| [`PrependJoin(string, params object?[])`](#prependjoinstring-params-object) | `StringBuilder` | Joins the specified values with a separator and prepends the result. |
| [`Trim(char)`](#trimchar) | `StringBuilder` | Trims the specified `char` from the start and end. |
| [`TrimStart(char)`](#trimstartchar) | `StringBuilder` | Trims the specified `char` from the start. |
| [`TrimEnd(char)`](#trimendchar) | `StringBuilder` | Trims the specified `char` from the end. |
| [`Trim(string)`](#trimstring) | `StringBuilder` | Trims the specified `string` from the start and end. |
| [`TrimStart(string)`](#trimstartstring) | `StringBuilder` | Trims the specified `string` from the start. |
| [`TrimEnd(string)`](#trimendstring) | `StringBuilder` | Trims the specified `string` from the end. |
| [`Wrap(char, char)`](#wrapchar-char) | `StringBuilder` | Wraps the builder between the specified start and end `char` values. |
| [`Wrap(string, string)`](#wrapstring-string) | `StringBuilder` | Wraps the builder between the specified start and end `string` values. |

---

### Append(params object[])

```csharp
public static StringBuilder Append(this StringBuilder receiver, params object[] values)
```

Appends the specified values to the current `StringBuilder`, concatenated with no separator between elements (implemented as `AppendJoin(string.Empty, values)`).

| Parameter | Type | Description |
| --- | --- | --- |
| `values` | `object[]` | The values to append. |

**Returns** — The current `StringBuilder` with the specified values appended.

### Prepend(object)

```csharp
public static StringBuilder Prepend(this StringBuilder receiver, object value)
```

Prepends the specified `object` value to the current `StringBuilder` (inserts at index `0`).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `object` | The value to prepend. |

**Returns** — The current `StringBuilder` with the specified value prepended.

### Prepend(char)

```csharp
public static StringBuilder Prepend(this StringBuilder receiver, char value)
```

Prepends the specified `char` value to the current `StringBuilder`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `char` | The value to prepend. |

**Returns** — The current `StringBuilder` with the specified value prepended.

### Prepend(string)

```csharp
public static StringBuilder Prepend(this StringBuilder receiver, string value)
```

Prepends the specified `string` value to the current `StringBuilder`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string` | The value to prepend. |

**Returns** — The current `StringBuilder` with the specified value prepended.

### Prepend(params object[])

```csharp
public static StringBuilder Prepend(this StringBuilder receiver, params object[] values)
```

Prepends the specified values to the current `StringBuilder`, concatenated with no separator between elements (implemented as `PrependJoin(string.Empty, values)`).

| Parameter | Type | Description |
| --- | --- | --- |
| `values` | `object[]` | The values to prepend. |

**Returns** — The current `StringBuilder` with the specified values prepended.

### PrependJoin(string, params object?[])

```csharp
public static StringBuilder PrependJoin(this StringBuilder receiver, string separator, params object?[] values)
```

Concatenates the string representations of the elements in `values`, using `separator` between each member, then prepends the result to the current `StringBuilder`.

| Parameter | Type | Description |
| --- | --- | --- |
| `separator` | `string` | The string to use as a separator. `separator` is included in the joined string only if `values` has more than one element. |
| `values` | `object?[]` | An array containing the values to concatenate and prepend. |

**Returns** — The current `StringBuilder` with the specified values joined and prepended.

### Trim(char)

```csharp
public static StringBuilder Trim(this StringBuilder receiver, char value)
```

Trims the specified `char` value from the start and end of the current `StringBuilder`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `char` | The `char` value to trim. |

**Returns** — The current `StringBuilder` with the specified `char` value trimmed from the start and end.

### TrimStart(char)

```csharp
public static StringBuilder TrimStart(this StringBuilder receiver, char value)
```

Trims the specified `char` value from the start of the current `StringBuilder`. Removes leading occurrences repeatedly until the first character no longer matches `value`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `char` | The `char` value to trim. |

**Returns** — The current `StringBuilder` with the specified `char` value trimmed from the start.

### TrimEnd(char)

```csharp
public static StringBuilder TrimEnd(this StringBuilder receiver, char value)
```

Trims the specified `char` value from the end of the current `StringBuilder`. Removes trailing occurrences repeatedly until the last character no longer matches `value`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `char` | The `char` value to trim. |

**Returns** — The current `StringBuilder` with the specified `char` value trimmed from the end.

### Trim(string)

```csharp
public static StringBuilder Trim(this StringBuilder receiver, string value)
```

Trims the specified `string` value from the start and end of the current `StringBuilder`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string` | The `string` value to trim. |

**Returns** — The current `StringBuilder` with the specified `string` value trimmed from the start and end.

### TrimStart(string)

```csharp
public static StringBuilder TrimStart(this StringBuilder receiver, string value)
```

Trims the specified `string` value from the start of the current `StringBuilder`. Removes leading occurrences repeatedly until the builder no longer begins with `value`. If `value` is `null` or empty, the builder is returned unchanged.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string` | The `string` value to trim. |

**Returns** — The current `StringBuilder` with the specified `string` value trimmed from the start.

### TrimEnd(string)

```csharp
public static StringBuilder TrimEnd(this StringBuilder receiver, string value)
```

Trims the specified `string` value from the end of the current `StringBuilder`. Removes trailing occurrences repeatedly until the builder no longer ends with `value`. If `value` is `null` or empty, the builder is returned unchanged.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string` | The `string` value to trim. |

**Returns** — The current `StringBuilder` with the specified `string` value trimmed from the end.

### Wrap(char, char)

```csharp
public static StringBuilder Wrap(this StringBuilder receiver, char start, char end)
```

Wraps the current `StringBuilder` between the specified start and end `char` values, prepending `start` and appending `end`.

| Parameter | Type | Description |
| --- | --- | --- |
| `start` | `char` | The `char` value to prepend. |
| `end` | `char` | The `char` value to append. |

**Returns** — The current `StringBuilder` wrapped between the specified start and end `char` values.

### Wrap(string, string)

```csharp
public static StringBuilder Wrap(this StringBuilder receiver, string start, string end)
```

Wraps the current `StringBuilder` between the specified start and end `string` values, prepending `start` and appending `end`.

| Parameter | Type | Description |
| --- | --- | --- |
| `start` | `string` | The `string` value to prepend. |
| `end` | `string` | The `string` value to append. |

**Returns** — The current `StringBuilder` wrapped between the specified start and end `string` values.

```csharp
using OnixLabs.Core.Text;
using System.Text;

var builder = new StringBuilder("value");

builder.Wrap('[', ']');        // "[value]"
builder.Trim('[').Trim(']');   // "value"
builder.Prepend("key=");       // "key=value"
builder.Append(1, 2, 3);       // "key=value123"
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.Extensions](OnixLabs.Core.Extensions)
- [OnixLabs.Core.Text.Base16](OnixLabs.Core.Text.Base16)
- [OnixLabs.Core.Text.Base32](OnixLabs.Core.Text.Base32)
- [OnixLabs.Core.Text.Base58](OnixLabs.Core.Text.Base58)
- [OnixLabs.Core.Text.Base64](OnixLabs.Core.Text.Base64)
- [OnixLabs.Core.Text.Codecs](OnixLabs.Core.Text.Codecs)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
