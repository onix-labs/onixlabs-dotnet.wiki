# Base58Codec Class

Represents a codec for encoding and decoding Base-58 values.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Base58Codec` |
| **Implements** | [`IBaseCodec`](OnixLabs.Core.Text.IBaseCodec) |

## Definition

```csharp
public sealed class Base58Codec : IBaseCodec
```

## Remarks

`Base58Codec` implements the big-integer Base-58 algorithm, preserving leading zero bytes by emitting the alphabet's first character once per leading zero byte. The alphabet is taken from the supplied [`Base58FormatProvider`](OnixLabs.Core.Text.Base58FormatProvider); its default provider is [`Base58FormatProvider.Bitcoin`](OnixLabs.Core.Text.Base58FormatProvider).

Decoding fails if the input contains a character that is not part of the provider's alphabet (`TryDecode` returns `false`).

An empty input is treated as a successful no-op, producing an empty `string` (encoding) or an empty `byte[]` (decoding). Supplying a format provider of an incompatible type causes the `Try*` operations to return `false` and the `Encode`/`Decode` operations to throw a `FormatException`.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Encode(ReadOnlySpan<byte>, IFormatProvider?)`](#encodereadonlyspanbyte-iformatprovider) | `string` | Encodes the specified value into a Base-58 string. |
| [`Decode(ReadOnlySpan<char>, IFormatProvider?)`](#decodereadonlyspanchar-iformatprovider) | `byte[]` | Decodes the specified Base-58 value into a byte array. |
| [`TryEncode(ReadOnlySpan<byte>, IFormatProvider?, out string)`](#tryencodereadonlyspanbyte-iformatprovider-out-string) | `bool` | Tries to encode the specified value into a Base-58 string. |
| [`TryDecode(ReadOnlySpan<char>, IFormatProvider?, out byte[])`](#trydecodereadonlyspanchar-iformatprovider-out-byte) | `bool` | Tries to decode the specified Base-58 value into a byte array. |

### Encode(ReadOnlySpan&lt;byte&gt;, IFormatProvider?)

```csharp
public string Encode(ReadOnlySpan<byte> value, IFormatProvider? provider = null);
```

Encodes the specified value into a Base-58 string representation. See [`IBaseCodec.Encode`](OnixLabs.Core.Text.IBaseCodec#encodereadonlyspanbyte-iformatprovider) for the full contract.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<byte>` | The value to encode into a Base-58 string representation. |
| `provider` | `IFormatProvider?` | The [`Base58FormatProvider`](OnixLabs.Core.Text.Base58FormatProvider) that supplies the alphabet. When `null` or a [`CultureInfo`](https://learn.microsoft.com/dotnet/api/system.globalization.cultureinfo), defaults to `Base58FormatProvider.Bitcoin`. |

**Returns** — A new Base-58 string representation encoded from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` cannot be encoded, or `provider` is not a `Base58FormatProvider`. |

### Decode(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
public byte[] Decode(ReadOnlySpan<char> value, IFormatProvider? provider = null);
```

Decodes the specified Base-58 representation into a byte array. See [`IBaseCodec.Decode`](OnixLabs.Core.Text.IBaseCodec#decodereadonlyspanchar-iformatprovider) for the full contract.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The Base-58 value to decode into a byte array. |
| `provider` | `IFormatProvider?` | The [`Base58FormatProvider`](OnixLabs.Core.Text.Base58FormatProvider) that supplies the alphabet. When `null` or a [`CultureInfo`](https://learn.microsoft.com/dotnet/api/system.globalization.cultureinfo), defaults to `Base58FormatProvider.Bitcoin`. |

**Returns** — A new byte array decoded from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` cannot be decoded, contains a character not in the provider's alphabet, or `provider` is not a `Base58FormatProvider`. |

### TryEncode(ReadOnlySpan&lt;byte&gt;, IFormatProvider?, out string)

```csharp
public bool TryEncode(ReadOnlySpan<byte> value, IFormatProvider? provider, out string result);
```

Tries to encode the specified value into a Base-58 string representation. See [`IBaseCodec.TryEncode`](OnixLabs.Core.Text.IBaseCodec#tryencodereadonlyspanbyte-iformatprovider-out-string) for the full contract.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<byte>` | The value to encode into a Base-58 string representation. |
| `provider` | `IFormatProvider?` | The [`Base58FormatProvider`](OnixLabs.Core.Text.Base58FormatProvider) that supplies the alphabet. |
| `result` | `out string` | When this method returns, contains the Base-58 string encoded from `value`, or an empty string if the value could not be encoded. |

**Returns** — `true` if the value was encoded successfully; otherwise, `false`.

### TryDecode(ReadOnlySpan&lt;char&gt;, IFormatProvider?, out byte[])

```csharp
public bool TryDecode(ReadOnlySpan<char> value, IFormatProvider? provider, out byte[] result);
```

Tries to decode the specified Base-58 representation into a byte array. See [`IBaseCodec.TryDecode`](OnixLabs.Core.Text.IBaseCodec#trydecodereadonlyspanchar-iformatprovider-out-byte) for the full contract.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The Base-58 value to decode into a byte array. |
| `provider` | `IFormatProvider?` | The [`Base58FormatProvider`](OnixLabs.Core.Text.Base58FormatProvider) that supplies the alphabet. |
| `result` | `out byte[]` | When this method returns, contains the byte array decoded from `value`, or an empty byte array if the value could not be decoded. |

**Returns** — `true` if the value was decoded successfully; otherwise, `false`.

## Examples

### Encoding with the Bitcoin alphabet (default)

```csharp
using System;
using System.Text;
using OnixLabs.Core.Text;

byte[] data = Encoding.UTF8.GetBytes("Hello, World!");
Base58Codec codec = new();

string encoded = codec.Encode(data);                         // uses Bitcoin alphabet by default
byte[] decoded = codec.Decode(encoded);
Console.WriteLine(Encoding.UTF8.GetString(decoded));         // Hello, World!
```

### Encoding with different alphabets

```csharp
using System;
using OnixLabs.Core.Text;

byte[] data = [0xDE, 0xAD, 0xBE, 0xEF];
Base58Codec codec = new();

string bitcoin = codec.Encode(data, Base58FormatProvider.Bitcoin);
string flickr  = codec.Encode(data, Base58FormatProvider.Flickr);
string ripple  = codec.Encode(data, Base58FormatProvider.Ripple);

Console.WriteLine(bitcoin);
Console.WriteLine(flickr);
Console.WriteLine(ripple);
```

### Leading zero preservation

```csharp
using OnixLabs.Core.Text;

// Leading zero bytes are represented as the first character of the alphabet ('1' for Bitcoin).
byte[] data = [0x00, 0x00, 0xDE, 0xAD];
Base58Codec codec = new();

string encoded = codec.Encode(data, Base58FormatProvider.Bitcoin);
// encoded starts with "11" — one character per leading zero byte.
```

## See Also

- [`IBaseCodec`](OnixLabs.Core.Text.IBaseCodec)
- [`Base58FormatProvider`](OnixLabs.Core.Text.Base58FormatProvider)
- [`Base58`](OnixLabs.Core.Text.Base58)
- [`Base16Codec`](OnixLabs.Core.Text.Base16Codec)
- [`Base32Codec`](OnixLabs.Core.Text.Base32Codec)
- [`Base64Codec`](OnixLabs.Core.Text.Base64Codec)
- [OnixLabs.Core.Text](OnixLabs.Core.Text)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
