# IBaseValue&lt;T&gt; Interface

Defines a generic base encoding representation.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Implements** | [`IValueEquatable<T>`](OnixLabs.Core.IValueEquatable), `ISpanParsable<T>`, [`IBaseValue`](OnixLabs.Core.Text.IBaseValue) |

## Definition

```csharp
public interface IBaseValue<T> : IValueEquatable<T>, ISpanParsable<T>, IBaseValue
    where T : struct, IBaseValue<T>
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The underlying value type implementing the base encoding representation. The constraint `where T : struct, IBaseValue<T>` is the [curiously recurring template pattern](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern), restricting `T` to a value type that implements this interface in terms of itself. |

## Remarks

`IBaseValue<T>` is the strongly typed contract implemented by the concrete Base-N value structs ([`Base16`](OnixLabs.Core.Text.Base16), [`Base32`](OnixLabs.Core.Text.Base32), [`Base58`](OnixLabs.Core.Text.Base58), and [`Base64`](OnixLabs.Core.Text.Base64)). In addition to value equality (via [`IValueEquatable<T>`](OnixLabs.Core.IValueEquatable)), span parsing (via `ISpanParsable<T>`), and the formatting members inherited from [`IBaseValue`](OnixLabs.Core.Text.IBaseValue), it declares a family of `static abstract` implicit conversion operators. These allow any byte- or character-based buffer — a span, memory, or buffer sequence — to be converted into a `T` instance without an explicit cast. The character-based conversions use the default `Encoding`.

## Operators

| Operator | Description |
| --- | --- |
| [`implicit operator T(ReadOnlySpan<byte>)`](#implicit-operator-treadonlyspanbyte) | Converts a byte span into a new `T` instance. |
| [`implicit operator T(ReadOnlyMemory<byte>)`](#implicit-operator-treadonlymemorybyte) | Converts a byte memory region into a new `T` instance. |
| [`implicit operator T(ReadOnlySequence<byte>)`](#implicit-operator-treadonlysequencebyte) | Converts a byte buffer sequence into a new `T` instance. |
| [`implicit operator T(ReadOnlySpan<char>)`](#implicit-operator-treadonlyspanchar) | Converts a character span into a new `T` instance using the default `Encoding`. |
| [`implicit operator T(ReadOnlyMemory<char>)`](#implicit-operator-treadonlymemorychar) | Converts a character memory region into a new `T` instance using the default `Encoding`. |
| [`implicit operator T(ReadOnlySequence<char>)`](#implicit-operator-treadonlysequencechar) | Converts a character buffer sequence into a new `T` instance using the default `Encoding`. |

### implicit operator T(ReadOnlySpan&lt;byte&gt;)

```csharp
public static abstract implicit operator T(ReadOnlySpan<byte> value);
```

Implicitly converts the specified `ReadOnlySpan<byte>` into a new `T` instance.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<byte>` | The value to convert. |

**Returns** — A new `T` instance converted from `value`.

### implicit operator T(ReadOnlyMemory&lt;byte&gt;)

```csharp
public static abstract implicit operator T(ReadOnlyMemory<byte> value);
```

Implicitly converts the specified `ReadOnlyMemory<byte>` into a new `T` instance.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlyMemory<byte>` | The value to convert. |

**Returns** — A new `T` instance converted from `value`.

### implicit operator T(ReadOnlySequence&lt;byte&gt;)

```csharp
public static abstract implicit operator T(ReadOnlySequence<byte> value);
```

Implicitly converts the specified `ReadOnlySequence<byte>` into a new `T` instance.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySequence<byte>` | The value to convert. |

**Returns** — A new `T` instance converted from `value`.

### implicit operator T(ReadOnlySpan&lt;char&gt;)

```csharp
public static abstract implicit operator T(ReadOnlySpan<char> value);
```

Implicitly converts the specified `ReadOnlySpan<char>` into a new `T` instance using the default `Encoding`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The value to convert. |

**Returns** — A new `T` instance converted from `value`.

### implicit operator T(ReadOnlyMemory&lt;char&gt;)

```csharp
public static abstract implicit operator T(ReadOnlyMemory<char> value);
```

Implicitly converts the specified `ReadOnlyMemory<char>` into a new `T` instance using the default `Encoding`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlyMemory<char>` | The value to convert. |

**Returns** — A new `T` instance converted from `value`.

### implicit operator T(ReadOnlySequence&lt;char&gt;)

```csharp
public static abstract implicit operator T(ReadOnlySequence<char> value);
```

Implicitly converts the specified `ReadOnlySequence<char>` into a new `T` instance using the default `Encoding`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySequence<char>` | The value to convert. |

**Returns** — A new `T` instance converted from `value`.

## See Also

- [`IBaseValue`](OnixLabs.Core.Text.IBaseValue)
- [`IBaseCodec`](OnixLabs.Core.Text.IBaseCodec)
- [`Base16`](OnixLabs.Core.Text.Base16)
- [`Base32`](OnixLabs.Core.Text.Base32)
- [`Base58`](OnixLabs.Core.Text.Base58)
- [`Base64`](OnixLabs.Core.Text.Base64)
- [`Base16FormatProvider`](OnixLabs.Core.Text.Base16FormatProvider)
- [`Base32FormatProvider`](OnixLabs.Core.Text.Base32FormatProvider)
- [`Base58FormatProvider`](OnixLabs.Core.Text.Base58FormatProvider)
- [`Base64FormatProvider`](OnixLabs.Core.Text.Base64FormatProvider)
- [`IBinaryConvertible`](OnixLabs.Core.IBinaryConvertible)
- [`IValueEquatable<T>`](OnixLabs.Core.IValueEquatable)
- [OnixLabs.Core.Text](OnixLabs.Core.Text)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
