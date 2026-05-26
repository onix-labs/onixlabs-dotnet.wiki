# Cryptography Extensions

A collection of extension method classes that augment BCL cryptographic types — [`HashAlgorithm`](https://learn.microsoft.com/dotnet/api/system.security.cryptography.hashalgorithm) and [`ReadOnlySpan<byte>`](https://learn.microsoft.com/dotnet/api/system.readonlyspan-1) — with crypto-oriented helpers for computing hashes and converting spans into cryptographic primitives.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

## Remarks

These classes are `public static` extension containers. They are decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, which keeps the container classes themselves out of IntelliSense lists while their extension methods remain fully usable on the receiver types. Bring them into scope with `using OnixLabs.Security.Cryptography;`.

Both classes use C# 14 *extension blocks* (`extension(Receiver receiver) { ... }`), so the receiver type appears in the block declaration rather than as a `this` parameter. The signatures shown below are the call-site signatures as consumed by user code.

---

## HashAlgorithmExtensions

Extension methods for [`HashAlgorithm`](https://learn.microsoft.com/dotnet/api/system.security.cryptography.hashalgorithm) instances, providing multi-round hash computation over byte spans, sliced byte spans, text, [`IBinaryConvertible`](https://www.nuget.org/packages/OnixLabs.Core) data, and streams, together with a low-level try-pattern overload.

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class HashAlgorithmExtensions
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ComputeHash(ReadOnlySpan<byte>, int)`](#computehashreadonlyspanbyte-int) | `byte[]` | Computes the hash value for the specified `ReadOnlySpan<byte>`, optionally repeating for multiple rounds. |
| [`ComputeHash(ReadOnlySpan<byte>, int, int, int)`](#computehashreadonlyspanbyte-int-int-int) | `byte[]` | Computes the hash value for a sliced region of the specified `ReadOnlySpan<byte>`. |
| [`ComputeHash(ReadOnlySpan<char>, Encoding?, int)`](#computehashreadonlyspanchar-encoding-int) | `byte[]` | Computes the hash value for the specified `ReadOnlySpan<char>` by encoding it to bytes first. |
| [`ComputeHash(IBinaryConvertible, int)`](#computehashibinaryconvertible-int) | `byte[]` | Computes the hash value for the specified `IBinaryConvertible` value. |
| [`ComputeHash(IBinaryConvertible, int, int, int)`](#computehashibinaryconvertible-int-int-int) | `byte[]` | Computes the hash value for a sliced region of the specified `IBinaryConvertible` value. |
| [`ComputeHash(ISpanBinaryConvertible, int)`](#computehashispanbinaryconvertible-int) | `byte[]` | Computes the hash value for the specified `ISpanBinaryConvertible` value. |
| [`ComputeHash(ISpanBinaryConvertible, int, int, int)`](#computehashispanbinaryconvertible-int-int-int) | `byte[]` | Computes the hash value for a sliced region of the specified `ISpanBinaryConvertible` value. |
| [`ComputeHash(Stream, int)`](#computehashstream-int) | `byte[]` | Computes the hash value for the specified `Stream`, optionally repeating for multiple rounds. |
| [`TryComputeHash(ReadOnlySpan<byte>, Span<byte>, int, int, int, out int)`](#trycomputehashreadonlyspanbyte-spanbyte-int-int-int-out-int) | `bool` | Attempts to compute the hash value for the specified `ReadOnlySpan<byte>` into a pre-allocated destination span. |

### ComputeHash(ReadOnlySpan&lt;byte&gt;, int)

```csharp
public byte[] ComputeHash(ReadOnlySpan<byte> data, int rounds = 1)
```

Computes the hash value for the specified `ReadOnlySpan<byte>` value. When `rounds` is greater than `1`, the hash is re-applied to its own output for the specified number of iterations.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` | The input data to compute the hash for. |
| `rounds` | `int` | The number of rounds that the input data should be hashed. Defaults to `1`. |

**Returns** — A new `byte[]` containing the computed hash value.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | The hash could not be computed for the specified input data. |

```csharp
using System.Security.Cryptography;

byte[] data = [0x01, 0x02, 0x03];
byte[] hash = SHA256.Create().ComputeHash((ReadOnlySpan<byte>)data);
byte[] doubleHash = SHA256.Create().ComputeHash((ReadOnlySpan<byte>)data, rounds: 2);
```

### ComputeHash(ReadOnlySpan&lt;byte&gt;, int, int, int)

```csharp
public byte[] ComputeHash(ReadOnlySpan<byte> data, int offset, int count, int rounds = 1)
```

Computes the hash value for a contiguous region of the specified `ReadOnlySpan<byte>` value, defined by `offset` and `count`. When `rounds` is greater than `1`, the hash is re-applied to its own output for the specified number of iterations.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` | The input data to compute the hash for. |
| `offset` | `int` | The offset into the input from which to begin using data. |
| `count` | `int` | The number of bytes in the input to use as data. |
| `rounds` | `int` | The number of rounds that the input data should be hashed. Defaults to `1`. |

**Returns** — A new `byte[]` containing the computed hash value.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | The hash could not be computed for the specified input data. |

```csharp
byte[] data = [0x00, 0x01, 0x02, 0x03, 0x04];
// Hash only bytes at index 1, 2, 3 (count = 3)
byte[] hash = SHA256.Create().ComputeHash((ReadOnlySpan<byte>)data, offset: 1, count: 3);
```

### ComputeHash(ReadOnlySpan&lt;char&gt;, Encoding?, int)

```csharp
public byte[] ComputeHash(ReadOnlySpan<char> data, Encoding? encoding = null, int rounds = 1)
```

Computes the hash value for the specified `ReadOnlySpan<char>` value by first encoding it to bytes using the specified `encoding`. When `encoding` is `null`, a default encoding is used.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<char>` | The input data to compute the hash for. |
| `encoding` | `Encoding?` | The `Encoding` used to convert the character span to bytes. Defaults to `null`. |
| `rounds` | `int` | The number of rounds that the input data should be hashed. Defaults to `1`. |

**Returns** — A new `byte[]` containing the computed hash value.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | The hash could not be computed for the specified input data. |

```csharp
byte[] hash = SHA256.Create().ComputeHash("hello world".AsSpan(), Encoding.UTF8);
```

### ComputeHash(IBinaryConvertible, int)

```csharp
public byte[] ComputeHash(IBinaryConvertible data, int rounds = 1)
```

Computes the hash value for the specified [`IBinaryConvertible`](https://www.nuget.org/packages/OnixLabs.Core) value by obtaining its underlying byte span. When `rounds` is greater than `1`, the hash is re-applied to its own output for the specified number of iterations.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `IBinaryConvertible` | The input data to compute the hash for. |
| `rounds` | `int` | The number of rounds that the input data should be hashed. Defaults to `1`. |

**Returns** — A new `byte[]` containing the computed hash value.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | The hash could not be computed for the specified input data. |

### ComputeHash(IBinaryConvertible, int, int, int)

```csharp
public byte[] ComputeHash(IBinaryConvertible data, int offset, int count, int rounds = 1)
```

Computes the hash value for a contiguous region of the specified [`IBinaryConvertible`](https://www.nuget.org/packages/OnixLabs.Core) value, defined by `offset` and `count`. When `rounds` is greater than `1`, the hash is re-applied to its own output for the specified number of iterations.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `IBinaryConvertible` | The input data to compute the hash for. |
| `offset` | `int` | The offset into the input from which to begin using data. |
| `count` | `int` | The number of bytes in the input to use as data. |
| `rounds` | `int` | The number of rounds that the input data should be hashed. Defaults to `1`. |

**Returns** — A new `byte[]` containing the computed hash value.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | The hash could not be computed for the specified input data. |

### ComputeHash(ISpanBinaryConvertible, int)

```csharp
public byte[] ComputeHash(ISpanBinaryConvertible data, int rounds = 1)
```

Computes the hash value for the specified [`ISpanBinaryConvertible`](https://www.nuget.org/packages/OnixLabs.Core) value by obtaining its underlying byte span. When `rounds` is greater than `1`, the hash is re-applied to its own output for the specified number of iterations.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ISpanBinaryConvertible` | The input data to compute the hash for. |
| `rounds` | `int` | The number of rounds that the input data should be hashed. Defaults to `1`. |

**Returns** — A new `byte[]` containing the computed hash value.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | The hash could not be computed for the specified input data. |

### ComputeHash(ISpanBinaryConvertible, int, int, int)

```csharp
public byte[] ComputeHash(ISpanBinaryConvertible data, int offset, int count, int rounds = 1)
```

Computes the hash value for a contiguous region of the specified [`ISpanBinaryConvertible`](https://www.nuget.org/packages/OnixLabs.Core) value, defined by `offset` and `count`. When `rounds` is greater than `1`, the hash is re-applied to its own output for the specified number of iterations.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ISpanBinaryConvertible` | The input data to compute the hash for. |
| `offset` | `int` | The offset into the input from which to begin using data. |
| `count` | `int` | The number of bytes in the input to use as data. |
| `rounds` | `int` | The number of rounds that the input data should be hashed. Defaults to `1`. |

**Returns** — A new `byte[]` containing the computed hash value.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | The hash could not be computed for the specified input data. |

### ComputeHash(Stream, int)

```csharp
public byte[] ComputeHash(Stream stream, int rounds)
```

Computes the hash value for the specified `Stream`. When `rounds` is greater than `1`, the hash is re-applied to its own output for the specified number of iterations.

| Parameter | Type | Description |
| --- | --- | --- |
| `stream` | `Stream` | The input data to compute the hash for. |
| `rounds` | `int` | The number of rounds that the input data should be hashed. |

**Returns** — A new `byte[]` containing the computed hash value.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | The hash could not be computed for the specified input data. |

```csharp
using FileStream fs = File.OpenRead("data.bin");
byte[] hash = SHA256.Create().ComputeHash(fs, rounds: 1);
```

### TryComputeHash(ReadOnlySpan&lt;byte&gt;, Span&lt;byte&gt;, int, int, int, out int)

```csharp
public bool TryComputeHash(ReadOnlySpan<byte> source, Span<byte> destination, int offset, int count, int rounds, out int bytesWritten)
```

Attempts to compute the hash value for the specified `ReadOnlySpan<byte>` into a caller-allocated `destination` span, supporting multi-round hashing. Returns `false` without throwing if the destination is too short, `rounds` is less than `1`, or an error occurs during computation.

| Parameter | Type | Description |
| --- | --- | --- |
| `source` | `ReadOnlySpan<byte>` | The input to compute the hash code for. |
| `destination` | `Span<byte>` | The buffer to receive the hash value. |
| `offset` | `int` | The offset into the input from which to begin using data. |
| `count` | `int` | The number of bytes in the input to use as data. |
| `rounds` | `int` | The number of rounds that the input data should be hashed. |
| `bytesWritten` | `out int` | When this method returns, the total number of bytes written into `destination`. This parameter is treated as uninitialized. |

**Returns** — `true` if `destination` is long enough to receive the hash value and computation succeeded; otherwise, `false`.

```csharp
HashAlgorithm sha = SHA256.Create();
byte[] data = [0x01, 0x02, 0x03];
Span<byte> dest = stackalloc byte[32];

if (sha.TryComputeHash(data, dest, offset: 0, count: data.Length, rounds: 1, out int written))
{
    Console.WriteLine($"Hash written: {written} bytes");
}
```

---

## ReadOnlySpanExtensions

Extension methods for `ReadOnlySpan<byte>` instances, providing conversions into cryptographic primitive types defined in this library.

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class ReadOnlySpanExtensions
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToHash()`](#tohash) | [`Hash`](OnixLabs.Security.Cryptography.Hash) | Converts the current `ReadOnlySpan<byte>` into a new `Hash` instance. |
| [`ToSecret()`](#tosecret) | `Secret` | Converts the current `ReadOnlySpan<byte>` into a new `Secret` instance. |

### ToHash()

```csharp
public Hash ToHash()
```

Converts the current `ReadOnlySpan<byte>` into a new [`Hash`](OnixLabs.Security.Cryptography.Hash) instance by implicitly converting the span.

**Returns** — A new [`Hash`](OnixLabs.Security.Cryptography.Hash) instance created from the current `ReadOnlySpan<byte>`.

```csharp
ReadOnlySpan<byte> bytes = [0xde, 0xad, 0xbe, 0xef];
Hash hash = bytes.ToHash();
```

### ToSecret()

```csharp
public Secret ToSecret()
```

Converts the current `ReadOnlySpan<byte>` into a new `Secret` instance by implicitly converting the span.

**Returns** — A new `Secret` instance created from the current `ReadOnlySpan<byte>`.

```csharp
ReadOnlySpan<byte> keyMaterial = [0x00, 0x01, 0x02, 0x03];
Secret secret = keyMaterial.ToSecret();
```

---

## See Also

- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography.Hash](OnixLabs.Security.Cryptography.Hash)
- [`HashAlgorithm` on Microsoft Docs](https://learn.microsoft.com/dotnet/api/system.security.cryptography.hashalgorithm)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
