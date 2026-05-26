# Base-N Codecs and Format Providers

The Base-N codec API in `OnixLabs.Core.Text` provides a uniform way to encode binary data to, and decode it from, textual Base-16, Base-32, Base-58, and Base-64 representations. The model is built from three layers:

- **[`IBaseCodec`](#ibasecodec-interface)** — the common contract implemented by every codec, plus a set of static helpers for dispatching encode/decode operations by [`IFormatProvider`](https://learn.microsoft.com/dotnet/api/system.iformatprovider).
- **The codec classes** — [`Base16Codec`](#base16codec-class), [`Base32Codec`](#base32codec-class), [`Base58Codec`](#base58codec-class), and [`Base64Codec`](#base64codec-class) — the concrete sealed implementations.
- **The format providers** — [`Base16FormatProvider`](#base16formatprovider-class), [`Base32FormatProvider`](#base32formatprovider-class), [`Base58FormatProvider`](#base58formatprovider-class), and [`Base64FormatProvider`](#base64formatprovider-class) — [smart enumerations](OnixLabs.Core.Enumeration) that carry the alphabet (and, for Base-32, the padding behaviour) used by a codec.

The **[`IBaseValue`](#ibasevalue-interface)** and **[`IBaseValue&lt;T&gt;`](#ibasevaluet-interface)** interfaces define the contract for the value types built on top of these codecs, such as [`Base16`](OnixLabs.Core.Text.Base16), [`Base32`](OnixLabs.Core.Text.Base32), [`Base58`](OnixLabs.Core.Text.Base58), and [`Base64`](OnixLabs.Core.Text.Base64).

---

## IBaseCodec Interface

Defines a codec for encoding and decoding Base-N values.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Implemented by** | [`Base16Codec`](#base16codec-class), [`Base32Codec`](#base32codec-class), [`Base58Codec`](#base58codec-class), [`Base64Codec`](#base64codec-class) |

## Definition

```csharp
public interface IBaseCodec
```

## Remarks

`IBaseCodec` is the unifying contract for the four Base-N codecs. It declares the four instance members every codec must provide — [`Encode`](#encodereadonlyspanbyte-iformatprovider), [`Decode`](#decodereadonlyspanchar-iformatprovider), [`TryEncode`](#tryencodereadonlyspanbyte-iformatprovider-out-string), and [`TryDecode`](#trydecodereadonlyspanchar-iformatprovider-out-byte) — and supplies a set of `static` convenience members.

The static factory properties ([`Base16`](#base16), [`Base32`](#base32), [`Base58`](#base58), [`Base64`](#base64)) each return a newly-allocated codec instance. The static [`GetString`](#getstringreadonlyspanbyte-iformatprovider) / [`GetBytes`](#getbytesreadonlyspanchar-iformatprovider) (and their `Try` counterparts) inspect the runtime type of the supplied [`IFormatProvider`](https://learn.microsoft.com/dotnet/api/system.iformatprovider) and dispatch to the matching codec, which makes them convenient when the encoding is selected solely by the format provider.

The `Encode`/`Decode` operations throw a [`FormatException`](https://learn.microsoft.com/dotnet/api/system.formatexception) on failure, whereas the `Try*` operations report failure through their `bool` return value and produce an empty result.

## Static Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Base16`](#base16) | [`Base16Codec`](#base16codec-class) | Gets a new [`Base16Codec`](#base16codec-class) instance. |
| [`Base32`](#base32) | [`Base32Codec`](#base32codec-class) | Gets a new [`Base32Codec`](#base32codec-class) instance. |
| [`Base58`](#base58) | [`Base58Codec`](#base58codec-class) | Gets a new [`Base58Codec`](#base58codec-class) instance. |
| [`Base64`](#base64) | [`Base64Codec`](#base64codec-class) | Gets a new [`Base64Codec`](#base64codec-class) instance. |

### Base16

```csharp
public static Base16Codec Base16 => new();
```

Gets a newly-allocated [`Base16Codec`](#base16codec-class) instance.

### Base32

```csharp
public static Base32Codec Base32 => new();
```

Gets a newly-allocated [`Base32Codec`](#base32codec-class) instance.

### Base58

```csharp
public static Base58Codec Base58 => new();
```

Gets a newly-allocated [`Base58Codec`](#base58codec-class) instance.

### Base64

```csharp
public static Base64Codec Base64 => new();
```

Gets a newly-allocated [`Base64Codec`](#base64codec-class) instance.

## Static Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`GetString(ReadOnlySpan<byte>, IFormatProvider)`](#getstringreadonlyspanbyte-iformatprovider) | `string` | Obtains a Base-N string representation of the specified value, dispatching by `provider`. |
| [`GetBytes(ReadOnlySpan<char>, IFormatProvider)`](#getbytesreadonlyspanchar-iformatprovider) | `byte[]` | Obtains a new byte array by decoding the specified value, dispatching by `provider`. |
| [`TryGetString(ReadOnlySpan<byte>, IFormatProvider, out string)`](#trygetstringreadonlyspanbyte-iformatprovider-out-string) | `bool` | Tries to obtain a Base-N string representation of the specified value. |
| [`TryGetBytes(ReadOnlySpan<char>, IFormatProvider, out byte[])`](#trygetbytesreadonlyspanchar-iformatprovider-out-byte) | `bool` | Tries to obtain a new byte array by decoding the specified value. |

### GetString(ReadOnlySpan&lt;byte&gt;, IFormatProvider)

```csharp
public static string GetString(ReadOnlySpan<byte> value, IFormatProvider provider)
```

Obtains a Base-N string representation of the specified value. The codec is selected from the runtime type of `provider`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<byte>` | The value to convert. |
| `provider` | `IFormatProvider` | The format provider used to obtain the base representation. Allowed values are [`Base16FormatProvider`](#base16formatprovider-class), [`Base32FormatProvider`](#base32formatprovider-class), [`Base58FormatProvider`](#base58formatprovider-class), and [`Base64FormatProvider`](#base64formatprovider-class). |

**Returns** — A Base-N string representation of `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` cannot be converted, or `provider` is not one of the recognized Base-N format providers. |

### GetBytes(ReadOnlySpan&lt;char&gt;, IFormatProvider)

```csharp
public static byte[] GetBytes(ReadOnlySpan<char> value, IFormatProvider provider)
```

Obtains a new byte array by decoding the specified Base-N value. The codec is selected from the runtime type of `provider`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The value to convert. |
| `provider` | `IFormatProvider` | The format provider used to convert the value. Allowed values are [`Base16FormatProvider`](#base16formatprovider-class), [`Base32FormatProvider`](#base32formatprovider-class), [`Base58FormatProvider`](#base58formatprovider-class), and [`Base64FormatProvider`](#base64formatprovider-class). |

**Returns** — A new byte array decoded from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` cannot be converted, or `provider` is not one of the recognized Base-N format providers. |

### TryGetString(ReadOnlySpan&lt;byte&gt;, IFormatProvider, out string)

```csharp
public static bool TryGetString(ReadOnlySpan<byte> value, IFormatProvider provider, out string result)
```

Tries to obtain a Base-N string representation of the specified value, dispatching to the codec that matches the runtime type of `provider`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<byte>` | The value to convert. |
| `provider` | `IFormatProvider` | The format provider used to obtain the base representation. |
| `result` | `out string` | When this method returns, contains the Base-N string representation of `value`, or an empty string if the value cannot be converted. |

**Returns** — `true` if the conversion was successful; otherwise, `false`. Returns `false` when `provider` is not one of the recognized Base-N format providers.

### TryGetBytes(ReadOnlySpan&lt;char&gt;, IFormatProvider, out byte[])

```csharp
public static bool TryGetBytes(ReadOnlySpan<char> value, IFormatProvider provider, out byte[] result)
```

Tries to obtain a new byte array by decoding the specified Base-N value, dispatching to the codec that matches the runtime type of `provider`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The value to convert. |
| `provider` | `IFormatProvider` | The format provider used to convert the value. |
| `result` | `out byte[]` | When this method returns, contains the byte array decoded from `value`, or an empty byte array if the value cannot be converted. |

**Returns** — `true` if the conversion was successful; otherwise, `false`. Returns `false` when `provider` is not one of the recognized Base-N format providers.

## Instance Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Encode(ReadOnlySpan<byte>, IFormatProvider?)`](#encodereadonlyspanbyte-iformatprovider) | `string` | Encodes the specified value into a Base-N string. |
| [`Decode(ReadOnlySpan<char>, IFormatProvider?)`](#decodereadonlyspanchar-iformatprovider) | `byte[]` | Decodes the specified Base-N value into a byte array. |
| [`TryEncode(ReadOnlySpan<byte>, IFormatProvider?, out string)`](#tryencodereadonlyspanbyte-iformatprovider-out-string) | `bool` | Tries to encode the specified value into a Base-N string. |
| [`TryDecode(ReadOnlySpan<char>, IFormatProvider?, out byte[])`](#trydecodereadonlyspanchar-iformatprovider-out-byte) | `bool` | Tries to decode the specified Base-N value into a byte array. |

### Encode(ReadOnlySpan&lt;byte&gt;, IFormatProvider?)

```csharp
string Encode(ReadOnlySpan<byte> value, IFormatProvider? provider = null);
```

Encodes the specified value into a Base-N string representation.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<byte>` | The value to encode into a Base-N string representation. |
| `provider` | `IFormatProvider?` | The format provider that will be used to encode the value. When `null`, the codec's default provider is used. |

**Returns** — A new Base-N string representation encoded from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` cannot be encoded. |

### Decode(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
byte[] Decode(ReadOnlySpan<char> value, IFormatProvider? provider = null);
```

Decodes the specified Base-N representation into a byte array.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The Base-N value to decode into a byte array. |
| `provider` | `IFormatProvider?` | The format provider that will be used to decode the value. When `null`, the codec's default provider is used. |

**Returns** — A new byte array decoded from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` cannot be decoded. |

### TryEncode(ReadOnlySpan&lt;byte&gt;, IFormatProvider?, out string)

```csharp
bool TryEncode(ReadOnlySpan<byte> value, IFormatProvider? provider, out string result);
```

Tries to encode the specified value into a Base-N string representation.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<byte>` | The value to encode into a Base-N string representation. |
| `provider` | `IFormatProvider?` | The format provider that will be used to encode the value. |
| `result` | `out string` | When this method returns, contains the Base-N string encoded from `value`, or an empty string if the value could not be encoded. |

**Returns** — `true` if the value was encoded successfully; otherwise, `false`.

### TryDecode(ReadOnlySpan&lt;char&gt;, IFormatProvider?, out byte[])

```csharp
bool TryDecode(ReadOnlySpan<char> value, IFormatProvider? provider, out byte[] result);
```

Tries to decode the specified Base-N representation into a byte array.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The Base-N value to decode into a byte array. |
| `provider` | `IFormatProvider?` | The format provider that will be used to decode the value. |
| `result` | `out byte[]` | When this method returns, contains the byte array decoded from `value`, or an empty byte array if the value could not be decoded. |

**Returns** — `true` if the value was decoded successfully; otherwise, `false`.

---

## IBaseValue Interface

Defines a Base-N value.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Implements** | [`IBinaryConvertible`](OnixLabs.Core.BinaryConvertible), `ISpanFormattable` |

## Definition

```csharp
public interface IBaseValue : IBinaryConvertible, ISpanFormattable
```

## Remarks

`IBaseValue` is the non-generic base contract for the Base-N value types ([`Base16`](OnixLabs.Core.Text.Base16), [`Base32`](OnixLabs.Core.Text.Base32), [`Base58`](OnixLabs.Core.Text.Base58), and [`Base64`](OnixLabs.Core.Text.Base64)). By extending [`IBinaryConvertible`](OnixLabs.Core.BinaryConvertible) it guarantees access to the underlying bytes, and by extending `ISpanFormattable` it guarantees span-based formatting. It adds two provider-aware `ToString` overloads that let callers select the Base-N alphabet through an [`IFormatProvider`](https://learn.microsoft.com/dotnet/api/system.iformatprovider).

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToString(IFormatProvider?)`](#tostringiformatprovider) | `string` | Formats the value using the specified format provider. |
| [`ToString(ReadOnlySpan<char>, IFormatProvider?)`](#tostringreadonlyspanchar-iformatprovider) | `string` | Formats the value using the specified format and format provider. |

### ToString(IFormatProvider?)

```csharp
string ToString(IFormatProvider? formatProvider);
```

Formats the value of the current instance using the specified format provider.

| Parameter | Type | Description |
| --- | --- | --- |
| `formatProvider` | `IFormatProvider?` | The provider to use to format the value. |

**Returns** — The value of the current instance formatted using the specified format provider.

### ToString(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
string ToString(ReadOnlySpan<char> format, IFormatProvider? formatProvider);
```

Formats the value of the current instance using the specified format and format provider.

| Parameter | Type | Description |
| --- | --- | --- |
| `format` | `ReadOnlySpan<char>` | The format to use. |
| `formatProvider` | `IFormatProvider?` | The provider to use to format the value. |

**Returns** — The value of the current instance formatted using the specified format and format provider.

---

## IBaseValue&lt;T&gt; Interface

Defines a generic base encoding representation.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Implements** | [`IValueEquatable<T>`](OnixLabs.Core.ValueSemantics), `ISpanParsable<T>`, [`IBaseValue`](#ibasevalue-interface) |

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

`IBaseValue<T>` is the strongly typed contract implemented by the concrete Base-N value structs. In addition to value equality (via [`IValueEquatable<T>`](OnixLabs.Core.ValueSemantics)), span parsing (via `ISpanParsable<T>`), and the formatting members inherited from [`IBaseValue`](#ibasevalue-interface), it declares a family of `static abstract` implicit conversion operators. These allow any byte- or character-based buffer — a span, memory, or buffer sequence — to be converted into a `T` instance without an explicit cast. The character-based conversions use the default `Encoding`.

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

### implicit operator T(ReadOnlyMemory&lt;byte&gt;)

```csharp
public static abstract implicit operator T(ReadOnlyMemory<byte> value);
```

Implicitly converts the specified `ReadOnlyMemory<byte>` into a new `T` instance.

### implicit operator T(ReadOnlySequence&lt;byte&gt;)

```csharp
public static abstract implicit operator T(ReadOnlySequence<byte> value);
```

Implicitly converts the specified `ReadOnlySequence<byte>` into a new `T` instance.

### implicit operator T(ReadOnlySpan&lt;char&gt;)

```csharp
public static abstract implicit operator T(ReadOnlySpan<char> value);
```

Implicitly converts the specified `ReadOnlySpan<char>` into a new `T` instance using the default `Encoding`.

### implicit operator T(ReadOnlyMemory&lt;char&gt;)

```csharp
public static abstract implicit operator T(ReadOnlyMemory<char> value);
```

Implicitly converts the specified `ReadOnlyMemory<char>` into a new `T` instance using the default `Encoding`.

### implicit operator T(ReadOnlySequence&lt;char&gt;)

```csharp
public static abstract implicit operator T(ReadOnlySequence<char> value);
```

Implicitly converts the specified `ReadOnlySequence<char>` into a new `T` instance using the default `Encoding`.

---

# Codecs

The four codec classes are sealed implementations of [`IBaseCodec`](#ibasecodec-interface). Each accepts an optional [`IFormatProvider`](https://learn.microsoft.com/dotnet/api/system.iformatprovider); when none is supplied (or when a [`CultureInfo`](https://learn.microsoft.com/dotnet/api/system.globalization.cultureinfo) is supplied), the codec falls back to its own default provider. Supplying a format provider of an incompatible type causes the `Try*` operations to return `false` and the `Encode`/`Decode` operations to throw a `FormatException`.

Every codec treats an empty input as a successful no-op, producing an empty `string` (encoding) or an empty `byte[]` (decoding).

## Base16Codec Class

Represents a codec for encoding and decoding Base-16 (hexadecimal) values.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Base16Codec` |
| **Implements** | [`IBaseCodec`](#ibasecodec-interface) |

## Definition

```csharp
public sealed class Base16Codec : IBaseCodec
```

## Remarks

`Base16Codec` encodes using [`Convert.ToHexString`](https://learn.microsoft.com/dotnet/api/system.convert.tohexstring) and decodes using [`Convert.FromHexString`](https://learn.microsoft.com/dotnet/api/system.convert.fromhexstring). Its default provider is [`Base16FormatProvider.Invariant`](#base16formatprovider-class).

The casing of the encoded output depends on the provider: [`Base16FormatProvider.Uppercase`](#base16formatprovider-class) produces uppercase output, while any other provider produces lowercase output. On decode, the casing rule is enforced: input containing lowercase letters is rejected under the `Uppercase` provider, and input containing uppercase letters is rejected under the `Lowercase` provider, in which case `TryDecode` returns `false` (and `Decode` throws `FormatException`).

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Encode(ReadOnlySpan<byte>, IFormatProvider?)` | `string` | Encodes the specified value into a Base-16 string. See [`IBaseCodec.Encode`](#encodereadonlyspanbyte-iformatprovider). |
| `Decode(ReadOnlySpan<char>, IFormatProvider?)` | `byte[]` | Decodes the specified Base-16 value into a byte array. See [`IBaseCodec.Decode`](#decodereadonlyspanchar-iformatprovider). |
| `TryEncode(ReadOnlySpan<byte>, IFormatProvider?, out string)` | `bool` | Tries to encode the specified value into a Base-16 string. See [`IBaseCodec.TryEncode`](#tryencodereadonlyspanbyte-iformatprovider-out-string). |
| `TryDecode(ReadOnlySpan<char>, IFormatProvider?, out byte[])` | `bool` | Tries to decode the specified Base-16 value into a byte array. See [`IBaseCodec.TryDecode`](#trydecodereadonlyspanchar-iformatprovider-out-byte). |

## Base32Codec Class

Represents a codec for encoding and decoding Base-32 values.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Base32Codec` |
| **Implements** | [`IBaseCodec`](#ibasecodec-interface) |

## Definition

```csharp
public sealed class Base32Codec : IBaseCodec
```

## Remarks

`Base32Codec` implements the standard 5-bit group Base-32 algorithm. The alphabet and padding behaviour are taken from the supplied [`Base32FormatProvider`](#base32formatprovider-class); its default provider is [`Base32FormatProvider.Rfc4648`](#base32formatprovider-class).

When the selected provider uses padding (see [`Base32FormatProvider.IsPadded`](#ispadded)), encoded output is padded with `=` characters to a multiple of eight characters, and decoding rejects input whose length is not a multiple of eight (`TryDecode` returns `false`). Decoding also fails if the input contains a character that is not part of the provider's alphabet.

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Encode(ReadOnlySpan<byte>, IFormatProvider?)` | `string` | Encodes the specified value into a Base-32 string. See [`IBaseCodec.Encode`](#encodereadonlyspanbyte-iformatprovider). |
| `Decode(ReadOnlySpan<char>, IFormatProvider?)` | `byte[]` | Decodes the specified Base-32 value into a byte array. See [`IBaseCodec.Decode`](#decodereadonlyspanchar-iformatprovider). |
| `TryEncode(ReadOnlySpan<byte>, IFormatProvider?, out string)` | `bool` | Tries to encode the specified value into a Base-32 string. See [`IBaseCodec.TryEncode`](#tryencodereadonlyspanbyte-iformatprovider-out-string). |
| `TryDecode(ReadOnlySpan<char>, IFormatProvider?, out byte[])` | `bool` | Tries to decode the specified Base-32 value into a byte array. See [`IBaseCodec.TryDecode`](#trydecodereadonlyspanchar-iformatprovider-out-byte). |

## Base58Codec Class

Represents a codec for encoding and decoding Base-58 values.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Base58Codec` |
| **Implements** | [`IBaseCodec`](#ibasecodec-interface) |

## Definition

```csharp
public sealed class Base58Codec : IBaseCodec
```

## Remarks

`Base58Codec` implements the big-integer Base-58 algorithm, preserving leading zero bytes by emitting the alphabet's first character once per leading zero. The alphabet is taken from the supplied [`Base58FormatProvider`](#base58formatprovider-class); its default provider is [`Base58FormatProvider.Bitcoin`](#base58formatprovider-class). Decoding fails if the input contains a character that is not part of the provider's alphabet (`TryDecode` returns `false`).

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Encode(ReadOnlySpan<byte>, IFormatProvider?)` | `string` | Encodes the specified value into a Base-58 string. See [`IBaseCodec.Encode`](#encodereadonlyspanbyte-iformatprovider). |
| `Decode(ReadOnlySpan<char>, IFormatProvider?)` | `byte[]` | Decodes the specified Base-58 value into a byte array. See [`IBaseCodec.Decode`](#decodereadonlyspanchar-iformatprovider). |
| `TryEncode(ReadOnlySpan<byte>, IFormatProvider?, out string)` | `bool` | Tries to encode the specified value into a Base-58 string. See [`IBaseCodec.TryEncode`](#tryencodereadonlyspanbyte-iformatprovider-out-string). |
| `TryDecode(ReadOnlySpan<char>, IFormatProvider?, out byte[])` | `bool` | Tries to decode the specified Base-58 value into a byte array. See [`IBaseCodec.TryDecode`](#trydecodereadonlyspanchar-iformatprovider-out-byte). |

## Base64Codec Class

Represents a codec for encoding and decoding Base-64 values.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Base64Codec` |
| **Implements** | [`IBaseCodec`](#ibasecodec-interface) |

## Definition

```csharp
public sealed class Base64Codec : IBaseCodec
```

## Remarks

`Base64Codec` encodes using [`Convert.ToBase64String`](https://learn.microsoft.com/dotnet/api/system.convert.tobase64string) and decodes using [`Convert.FromBase64String`](https://learn.microsoft.com/dotnet/api/system.convert.frombase64string). Its default and only provider is [`Base64FormatProvider.Rfc4648`](#base64formatprovider-class); the provider is used to validate that the codec was invoked with a compatible format provider rather than to vary the alphabet.

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Encode(ReadOnlySpan<byte>, IFormatProvider?)` | `string` | Encodes the specified value into a Base-64 string. See [`IBaseCodec.Encode`](#encodereadonlyspanbyte-iformatprovider). |
| `Decode(ReadOnlySpan<char>, IFormatProvider?)` | `byte[]` | Decodes the specified Base-64 value into a byte array. See [`IBaseCodec.Decode`](#decodereadonlyspanchar-iformatprovider). |
| `TryEncode(ReadOnlySpan<byte>, IFormatProvider?, out string)` | `bool` | Tries to encode the specified value into a Base-64 string. See [`IBaseCodec.TryEncode`](#tryencodereadonlyspanbyte-iformatprovider-out-string). |
| `TryDecode(ReadOnlySpan<char>, IFormatProvider?, out byte[])` | `bool` | Tries to decode the specified Base-64 value into a byte array. See [`IBaseCodec.TryDecode`](#trydecodereadonlyspanchar-iformatprovider-out-byte). |

---

# Format Providers

The four format providers are [smart enumerations](OnixLabs.Core.Enumeration) — each derives from [`Enumeration<TFormatProvider>`](OnixLabs.Core.Enumeration) and implements [`IFormatProvider`](https://learn.microsoft.com/dotnet/api/system.iformatprovider). Each declared entry carries the `Alphabet` used by its codec (and, for Base-32, a padding flag), and each implements `GetFormat` to return itself only when asked for its own provider type.

Because they derive from [`Enumeration<T>`](OnixLabs.Core.Enumeration), all entries are also available through the inherited static query methods such as `GetAll`, `FromName`, and `FromValue`.

## Base16FormatProvider Class

Represents a Base-16 format provider.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Enumeration<Base16FormatProvider>`](OnixLabs.Core.Enumeration) → `Base16FormatProvider` |
| **Implements** | `IEquatable<Base16FormatProvider>`, `IComparable<Base16FormatProvider>`, `IComparable`, `IFormatProvider` |

## Definition

```csharp
public sealed class Base16FormatProvider : Enumeration<Base16FormatProvider>, IFormatProvider
```

## Fields

| Field | Description |
| --- | --- |
| `Invariant` | The invariant Base-16 format provider. Favors lowercase output; its alphabet `"0123456789ABCDEFabcdef"` is not a strict Base-16 alphabet as it contains both uppercase and lowercase values. |
| `Uppercase` | The uppercase Base-16 format provider. Alphabet `"0123456789ABCDEF"`. |
| `Lowercase` | The lowercase Base-16 format provider. Alphabet `"0123456789abcdef"`. |

All fields are declared as `public static readonly Base16FormatProvider`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Alphabet`](#alphabet) | `string` | Gets the Base-16 alphabet associated with the current format provider. |

### Alphabet

```csharp
public string Alphabet { get; }
```

Gets the alphabet of the current `Base16FormatProvider` instance.

## Methods

### GetFormat(Type?)

```csharp
public object? GetFormat(Type? formatType)
```

Returns the current instance when `formatType` is `typeof(Base16FormatProvider)`; otherwise, returns `null`.

| Parameter | Type | Description |
| --- | --- | --- |
| `formatType` | `Type?` | The type of format object to obtain. |

**Returns** — The current instance if `formatType` is `Base16FormatProvider`; otherwise, `null`.

## Base32FormatProvider Class

Represents a Base-32 format provider.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Enumeration<Base32FormatProvider>`](OnixLabs.Core.Enumeration) → `Base32FormatProvider` |
| **Implements** | `IEquatable<Base32FormatProvider>`, `IComparable<Base32FormatProvider>`, `IComparable`, `IFormatProvider` |

## Definition

```csharp
public sealed class Base32FormatProvider : Enumeration<Base32FormatProvider>, IFormatProvider
```

## Fields

Each format provider comes in an unpadded and a padded variant. All fields are declared as `public static readonly Base32FormatProvider`.

| Field | Padded | Alphabet |
| --- | --- | --- |
| `Rfc4648` | No | `ABCDEFGHIJKLMNOPQRSTUVWXYZ234567` |
| `ZBase32` | No | `ybndrfg8ejkmcpqxot1uwisza345h769` |
| `GeoHash` | No | `0123456789bcdefghjkmnpqrstuvwxyz` |
| `Crockford` | No | `0123456789ABCDEFGHJKMNPQRSTVWXYZ` |
| `Base32Hex` | No | `0123456789ABCDEFGHIJKLMNOPQRSTUV` |
| `PaddedRfc4648` | Yes | `ABCDEFGHIJKLMNOPQRSTUVWXYZ234567` |
| `PaddedZBase32` | Yes | `ybndrfg8ejkmcpqxot1uwisza345h769` |
| `PaddedGeoHash` | Yes | `0123456789bcdefghjkmnpqrstuvwxyz` |
| `PaddedCrockford` | Yes | `0123456789ABCDEFGHJKMNPQRSTVWXYZ` |
| `PaddedBase32Hex` | Yes | `0123456789ABCDEFGHIJKLMNOPQRSTUV` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Alphabet`](#alphabet-1) | `string` | Gets the Base-32 alphabet associated with the current format provider. |
| [`IsPadded`](#ispadded) | `bool` | Gets a value indicating whether the current format provider uses padding. |

### Alphabet

```csharp
public string Alphabet { get; }
```

Gets the alphabet of the current `Base32FormatProvider` instance.

### IsPadded

```csharp
public bool IsPadded { get; }
```

Gets a value indicating whether the current `Base32FormatProvider` instance uses padding. `true` if the current format provider uses padding; otherwise, `false`.

## Methods

### GetFormat(Type?)

```csharp
public object? GetFormat(Type? formatType)
```

Returns the current instance when `formatType` is `typeof(Base32FormatProvider)`; otherwise, returns `null`.

| Parameter | Type | Description |
| --- | --- | --- |
| `formatType` | `Type?` | The type of format object to obtain. |

**Returns** — The current instance if `formatType` is `Base32FormatProvider`; otherwise, `null`.

## Base58FormatProvider Class

Represents a Base-58 format provider.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Enumeration<Base58FormatProvider>`](OnixLabs.Core.Enumeration) → `Base58FormatProvider` |
| **Implements** | `IEquatable<Base58FormatProvider>`, `IComparable<Base58FormatProvider>`, `IComparable`, `IFormatProvider` |

## Definition

```csharp
public sealed class Base58FormatProvider : Enumeration<Base58FormatProvider>, IFormatProvider
```

## Fields

All fields are declared as `public static readonly Base58FormatProvider`.

| Field | Description |
| --- | --- |
| `Bitcoin` | The Bitcoin Base-58 format provider. Also the format used by Monero and IPFS. Alphabet `123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz`. |
| `Flickr` | The Flickr Base-58 format provider. Alphabet `123456789abcdefghijkmnopqrstuvwxyzABCDEFGHJKLMNPQRSTUVWXYZ`. |
| `Ripple` | The Ripple Base-58 format provider. Alphabet `rpshnaf39wBUDNEGHJKLM4PQRST7VWXYZ2bcdeCg65jkm8oFqi1tuvAxyz`. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Alphabet`](#alphabet-2) | `string` | Gets the Base-58 alphabet associated with the current format provider. |

### Alphabet

```csharp
public string Alphabet { get; }
```

Gets the alphabet of the current `Base58FormatProvider` instance.

## Methods

### GetFormat(Type?)

```csharp
public object? GetFormat(Type? formatType)
```

Returns the current instance when `formatType` is `typeof(Base58FormatProvider)`; otherwise, returns `null`.

| Parameter | Type | Description |
| --- | --- | --- |
| `formatType` | `Type?` | The type of format object to obtain. |

**Returns** — The current instance if `formatType` is `Base58FormatProvider`; otherwise, `null`.

## Base64FormatProvider Class

Represents a Base-64 format provider.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Enumeration<Base64FormatProvider>`](OnixLabs.Core.Enumeration) → `Base64FormatProvider` |
| **Implements** | `IEquatable<Base64FormatProvider>`, `IComparable<Base64FormatProvider>`, `IComparable`, `IFormatProvider` |

## Definition

```csharp
public sealed class Base64FormatProvider : Enumeration<Base64FormatProvider>, IFormatProvider
```

## Fields

| Field | Description |
| --- | --- |
| `Rfc4648` | The RFC 4648 Base-64 format provider. Alphabet `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/=`. |

The field is declared as `public static readonly Base64FormatProvider`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Alphabet`](#alphabet-3) | `string` | Gets the Base-64 alphabet associated with the current format provider. |

### Alphabet

```csharp
public string Alphabet { get; }
```

Gets the alphabet of the current `Base64FormatProvider` instance.

## Methods

### GetFormat(Type?)

```csharp
public object? GetFormat(Type? formatType)
```

Returns the current instance when `formatType` is `typeof(Base64FormatProvider)`; otherwise, returns `null`.

| Parameter | Type | Description |
| --- | --- | --- |
| `formatType` | `Type?` | The type of format object to obtain. |

**Returns** — The current instance if `formatType` is `Base64FormatProvider`; otherwise, `null`.

---

## Examples

### Encoding and decoding with a codec instance

```csharp
using System;
using System.Text;
using OnixLabs.Core.Text;

byte[] data = Encoding.UTF8.GetBytes("Hello, World!");

// Base-16 (hexadecimal), uppercase.
Base16Codec base16 = new();
string hex = base16.Encode(data, Base16FormatProvider.Uppercase);
byte[] fromHex = base16.Decode(hex, Base16FormatProvider.Uppercase);

// Base-58, Bitcoin alphabet (the default when provider is null).
Base58Codec base58 = new();
string b58 = base58.Encode(data);
byte[] fromB58 = base58.Decode(b58);

Console.WriteLine(hex); // 48656C6C6F2C20576F726C6421
Console.WriteLine(Encoding.UTF8.GetString(fromB58)); // Hello, World!
```

### Using the static factory properties

```csharp
using OnixLabs.Core.Text;

byte[] data = [0xDE, 0xAD, 0xBE, 0xEF];

string b32 = IBaseCodec.Base32.Encode(data, Base32FormatProvider.Rfc4648);
string b64 = IBaseCodec.Base64.Encode(data);
```

### Dispatching by format provider

```csharp
using System;
using OnixLabs.Core.Text;

byte[] data = [0xCA, 0xFE, 0xBA, 0xBE];

// The codec is selected from the runtime type of the provider.
string encoded = IBaseCodec.GetString(data, Base64FormatProvider.Rfc4648);

if (IBaseCodec.TryGetBytes(encoded, Base64FormatProvider.Rfc4648, out byte[] decoded))
{
    Console.WriteLine(decoded.Length); // 4
}
```

### Safe decoding with the Try pattern

```csharp
using System;
using OnixLabs.Core.Text;

Base16Codec codec = new();

// Lowercase input is rejected under the uppercase provider.
if (!codec.TryDecode("deadbeef", Base16FormatProvider.Uppercase, out byte[] _))
{
    Console.WriteLine("Casing did not match the uppercase format provider.");
}
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [OnixLabs.Core.Enumeration](OnixLabs.Core.Enumeration)
- [OnixLabs.Core.Text.Base16](OnixLabs.Core.Text.Base16)
- [OnixLabs.Core.Text.Base32](OnixLabs.Core.Text.Base32)
- [OnixLabs.Core.Text.Base58](OnixLabs.Core.Text.Base58)
- [OnixLabs.Core.Text.Base64](OnixLabs.Core.Text.Base64)
- [OnixLabs.Core.BinaryConvertible](OnixLabs.Core.BinaryConvertible)
- [OnixLabs.Core.ValueSemantics](OnixLabs.Core.ValueSemantics)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
