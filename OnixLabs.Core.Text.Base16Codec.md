# Base16Codec Class

Represents a codec for encoding and decoding Base-16 (hexadecimal) values.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `Base16Codec` |
| **Implements** | [`IBaseCodec`](OnixLabs.Core.Text.IBaseCodec) |

## Definition

```csharp
public sealed class Base16Codec : IBaseCodec
```

## Remarks

`Base16Codec` encodes using [`Convert.ToHexString`](https://learn.microsoft.com/dotnet/api/system.convert.tohexstring) and decodes using [`Convert.FromHexString`](https://learn.microsoft.com/dotnet/api/system.convert.fromhexstring). Its default provider is [`Base16FormatProvider.Invariant`](OnixLabs.Core.Text.Base16FormatProvider).

The casing of the encoded output depends on the provider: [`Base16FormatProvider.Uppercase`](OnixLabs.Core.Text.Base16FormatProvider) produces uppercase output, while any other provider produces lowercase output. On decode, the casing rule is enforced: input containing lowercase letters is rejected under the `Uppercase` provider, and input containing uppercase letters is rejected under the `Lowercase` provider — in those cases `TryDecode` returns `false` (and `Decode` throws `FormatException`).

An empty input is treated as a successful no-op, producing an empty `string` (encoding) or an empty `byte[]` (decoding). Supplying a format provider of an incompatible type causes the `Try*` operations to return `false` and the `Encode`/`Decode` operations to throw a `FormatException`.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Encode(ReadOnlySpan<byte>, IFormatProvider?)`](#encodereadonlyspanbyte-iformatprovider) | `string` | Encodes the specified value into a Base-16 string. |
| [`Decode(ReadOnlySpan<char>, IFormatProvider?)`](#decodereadonlyspanchar-iformatprovider) | `byte[]` | Decodes the specified Base-16 value into a byte array. |
| [`TryEncode(ReadOnlySpan<byte>, IFormatProvider?, out string)`](#tryencodereadonlyspanbyte-iformatprovider-out-string) | `bool` | Tries to encode the specified value into a Base-16 string. |
| [`TryDecode(ReadOnlySpan<char>, IFormatProvider?, out byte[])`](#trydecodereadonlyspanchar-iformatprovider-out-byte) | `bool` | Tries to decode the specified Base-16 value into a byte array. |

### Encode(ReadOnlySpan&lt;byte&gt;, IFormatProvider?)

```csharp
public string Encode(ReadOnlySpan<byte> value, IFormatProvider? provider = null);
```

Encodes the specified value into a Base-16 string representation. See [`IBaseCodec.Encode`](OnixLabs.Core.Text.IBaseCodec#encodereadonlyspanbyte-iformatprovider) for the full contract.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<byte>` | The value to encode into a Base-16 string representation. |
| `provider` | `IFormatProvider?` | The [`Base16FormatProvider`](OnixLabs.Core.Text.Base16FormatProvider) that controls casing. When `null` or a [`CultureInfo`](https://learn.microsoft.com/dotnet/api/system.globalization.cultureinfo), defaults to `Base16FormatProvider.Invariant` (lowercase output). |

**Returns** — A new Base-16 string representation encoded from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` cannot be encoded, or `provider` is not a `Base16FormatProvider`. |

### Decode(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
public byte[] Decode(ReadOnlySpan<char> value, IFormatProvider? provider = null);
```

Decodes the specified Base-16 representation into a byte array. See [`IBaseCodec.Decode`](OnixLabs.Core.Text.IBaseCodec#decodereadonlyspanchar-iformatprovider) for the full contract.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The Base-16 value to decode into a byte array. |
| `provider` | `IFormatProvider?` | The [`Base16FormatProvider`](OnixLabs.Core.Text.Base16FormatProvider) that controls casing enforcement. When `null` or a [`CultureInfo`](https://learn.microsoft.com/dotnet/api/system.globalization.cultureinfo), defaults to `Base16FormatProvider.Invariant`. |

**Returns** — A new byte array decoded from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` cannot be decoded, contains characters of the wrong case for the selected provider, or `provider` is not a `Base16FormatProvider`. |

### TryEncode(ReadOnlySpan&lt;byte&gt;, IFormatProvider?, out string)

```csharp
public bool TryEncode(ReadOnlySpan<byte> value, IFormatProvider? provider, out string result);
```

Tries to encode the specified value into a Base-16 string representation. See [`IBaseCodec.TryEncode`](OnixLabs.Core.Text.IBaseCodec#tryencodereadonlyspanbyte-iformatprovider-out-string) for the full contract.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<byte>` | The value to encode into a Base-16 string representation. |
| `provider` | `IFormatProvider?` | The [`Base16FormatProvider`](OnixLabs.Core.Text.Base16FormatProvider) that controls casing. |
| `result` | `out string` | When this method returns, contains the Base-16 string encoded from `value`, or an empty string if the value could not be encoded. |

**Returns** — `true` if the value was encoded successfully; otherwise, `false`.

### TryDecode(ReadOnlySpan&lt;char&gt;, IFormatProvider?, out byte[])

```csharp
public bool TryDecode(ReadOnlySpan<char> value, IFormatProvider? provider, out byte[] result);
```

Tries to decode the specified Base-16 representation into a byte array. See [`IBaseCodec.TryDecode`](OnixLabs.Core.Text.IBaseCodec#trydecodereadonlyspanchar-iformatprovider-out-byte) for the full contract.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The Base-16 value to decode into a byte array. |
| `provider` | `IFormatProvider?` | The [`Base16FormatProvider`](OnixLabs.Core.Text.Base16FormatProvider) that controls casing enforcement. |
| `result` | `out byte[]` | When this method returns, contains the byte array decoded from `value`, or an empty byte array if the value could not be decoded. |

**Returns** — `true` if the value was decoded successfully; otherwise, `false`.

## Examples

### Encoding with uppercase and lowercase providers

```csharp
using System;
using System.Text;
using OnixLabs.Core.Text;

byte[] data = Encoding.UTF8.GetBytes("Hello, World!");
Base16Codec codec = new();

string upper = codec.Encode(data, Base16FormatProvider.Uppercase);
string lower = codec.Encode(data, Base16FormatProvider.Lowercase);

Console.WriteLine(upper); // 48656C6C6F2C20576F726C6421
Console.WriteLine(lower); // 48656c6c6f2c20576f726c6421
```

### Casing enforcement on decode

```csharp
using System;
using OnixLabs.Core.Text;

Base16Codec codec = new();

// Lowercase input is rejected under the uppercase provider.
if (!codec.TryDecode("deadbeef", Base16FormatProvider.Uppercase, out byte[] _))
{
    Console.WriteLine("Casing did not match the uppercase format provider.");
}

// Uppercase input is rejected under the lowercase provider.
if (!codec.TryDecode("DEADBEEF", Base16FormatProvider.Lowercase, out byte[] _))
{
    Console.WriteLine("Casing did not match the lowercase format provider.");
}
```

## See Also

- [`IBaseCodec`](OnixLabs.Core.Text.IBaseCodec)
- [`Base16FormatProvider`](OnixLabs.Core.Text.Base16FormatProvider)
- [`Base16`](OnixLabs.Core.Text.Base16)
- [`Base32Codec`](OnixLabs.Core.Text.Base32Codec)
- [`Base58Codec`](OnixLabs.Core.Text.Base58Codec)
- [`Base64Codec`](OnixLabs.Core.Text.Base64Codec)
- [OnixLabs.Core.Text](OnixLabs.Core.Text)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
