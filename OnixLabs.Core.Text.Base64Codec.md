# Base64Codec Class

Represents a codec for encoding and decoding Base-64 values.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Base64Codec` |
| **Implements** | [`IBaseCodec`](OnixLabs.Core.Text.IBaseCodec) |

## Definition

```csharp
public sealed class Base64Codec : IBaseCodec
```

## Remarks

`Base64Codec` encodes using [`Convert.ToBase64String`](https://learn.microsoft.com/dotnet/api/system.convert.tobase64string) and decodes using [`Convert.FromBase64String`](https://learn.microsoft.com/dotnet/api/system.convert.frombase64string). Its default and only supported provider is [`Base64FormatProvider.Rfc4648`](OnixLabs.Core.Text.Base64FormatProvider); the provider is used to validate that the codec was invoked with a compatible format provider rather than to vary the alphabet.

An empty input is treated as a successful no-op, producing an empty `string` (encoding) or an empty `byte[]` (decoding). Supplying a format provider of an incompatible type causes the `Try*` operations to return `false` and the `Encode`/`Decode` operations to throw a `FormatException`.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Encode(ReadOnlySpan<byte>, IFormatProvider?)`](#encodereadonlyspanbyte-iformatprovider) | `string` | Encodes the specified value into a Base-64 string. |
| [`Decode(ReadOnlySpan<char>, IFormatProvider?)`](#decodereadonlyspanchar-iformatprovider) | `byte[]` | Decodes the specified Base-64 value into a byte array. |
| [`TryEncode(ReadOnlySpan<byte>, IFormatProvider?, out string)`](#tryencodereadonlyspanbyte-iformatprovider-out-string) | `bool` | Tries to encode the specified value into a Base-64 string. |
| [`TryDecode(ReadOnlySpan<char>, IFormatProvider?, out byte[])`](#trydecodereadonlyspanchar-iformatprovider-out-byte) | `bool` | Tries to decode the specified Base-64 value into a byte array. |

### Encode(ReadOnlySpan&lt;byte&gt;, IFormatProvider?)

```csharp
public string Encode(ReadOnlySpan<byte> value, IFormatProvider? provider = null);
```

Encodes the specified value into a Base-64 string representation. See [`IBaseCodec.Encode`](OnixLabs.Core.Text.IBaseCodec#encodereadonlyspanbyte-iformatprovider) for the full contract.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<byte>` | The value to encode into a Base-64 string representation. |
| `provider` | `IFormatProvider?` | The [`Base64FormatProvider`](OnixLabs.Core.Text.Base64FormatProvider) to use. When `null` or a [`CultureInfo`](https://learn.microsoft.com/dotnet/api/system.globalization.cultureinfo), defaults to `Base64FormatProvider.Rfc4648`. |

**Returns** — A new Base-64 string representation encoded from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` cannot be encoded, or `provider` is not a `Base64FormatProvider`. |

### Decode(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
public byte[] Decode(ReadOnlySpan<char> value, IFormatProvider? provider = null);
```

Decodes the specified Base-64 representation into a byte array. See [`IBaseCodec.Decode`](OnixLabs.Core.Text.IBaseCodec#decodereadonlyspanchar-iformatprovider) for the full contract.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The Base-64 value to decode into a byte array. |
| `provider` | `IFormatProvider?` | The [`Base64FormatProvider`](OnixLabs.Core.Text.Base64FormatProvider) to use. When `null` or a [`CultureInfo`](https://learn.microsoft.com/dotnet/api/system.globalization.cultureinfo), defaults to `Base64FormatProvider.Rfc4648`. |

**Returns** — A new byte array decoded from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` is not a valid Base-64 string, or `provider` is not a `Base64FormatProvider`. |

### TryEncode(ReadOnlySpan&lt;byte&gt;, IFormatProvider?, out string)

```csharp
public bool TryEncode(ReadOnlySpan<byte> value, IFormatProvider? provider, out string result);
```

Tries to encode the specified value into a Base-64 string representation. See [`IBaseCodec.TryEncode`](OnixLabs.Core.Text.IBaseCodec#tryencodereadonlyspanbyte-iformatprovider-out-string) for the full contract.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<byte>` | The value to encode into a Base-64 string representation. |
| `provider` | `IFormatProvider?` | The [`Base64FormatProvider`](OnixLabs.Core.Text.Base64FormatProvider) to use. |
| `result` | `out string` | When this method returns, contains the Base-64 string encoded from `value`, or an empty string if the value could not be encoded. |

**Returns** — `true` if the value was encoded successfully; otherwise, `false`.

### TryDecode(ReadOnlySpan&lt;char&gt;, IFormatProvider?, out byte[])

```csharp
public bool TryDecode(ReadOnlySpan<char> value, IFormatProvider? provider, out byte[] result);
```

Tries to decode the specified Base-64 representation into a byte array. See [`IBaseCodec.TryDecode`](OnixLabs.Core.Text.IBaseCodec#trydecodereadonlyspanchar-iformatprovider-out-byte) for the full contract.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The Base-64 value to decode into a byte array. |
| `provider` | `IFormatProvider?` | The [`Base64FormatProvider`](OnixLabs.Core.Text.Base64FormatProvider) to use. |
| `result` | `out byte[]` | When this method returns, contains the byte array decoded from `value`, or an empty byte array if the value could not be decoded. |

**Returns** — `true` if the value was decoded successfully; otherwise, `false`.

## Examples

### Encoding and decoding

```csharp
using System;
using System.Text;
using OnixLabs.Core.Text;

byte[] data = Encoding.UTF8.GetBytes("Hello, World!");
Base64Codec codec = new();

string encoded = codec.Encode(data);
byte[] decoded = codec.Decode(encoded);

Console.WriteLine(encoded);                              // SGVsbG8sIFdvcmxkIQ==
Console.WriteLine(Encoding.UTF8.GetString(decoded));     // Hello, World!
```

### Dispatching via the static IBaseCodec helper

```csharp
using System;
using OnixLabs.Core.Text;

byte[] data = [0xCA, 0xFE, 0xBA, 0xBE];

string encoded = IBaseCodec.GetString(data, Base64FormatProvider.Rfc4648);

if (IBaseCodec.TryGetBytes(encoded, Base64FormatProvider.Rfc4648, out byte[] decoded))
{
    Console.WriteLine(decoded.Length); // 4
}
```

## See Also

- [`IBaseCodec`](OnixLabs.Core.Text.IBaseCodec)
- [`Base64FormatProvider`](OnixLabs.Core.Text.Base64FormatProvider)
- [`Base64`](OnixLabs.Core.Text.Base64)
- [`Base16Codec`](OnixLabs.Core.Text.Base16Codec)
- [`Base32Codec`](OnixLabs.Core.Text.Base32Codec)
- [`Base58Codec`](OnixLabs.Core.Text.Base58Codec)
- [OnixLabs.Core.Text](OnixLabs.Core.Text)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
