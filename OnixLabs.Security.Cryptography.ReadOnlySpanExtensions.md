# ReadOnlySpanExtensions Class

Provides extension methods for [`ReadOnlySpan<byte>`](https://learn.microsoft.com/dotnet/api/system.readonlyspan-1) instances, offering conversions into cryptographic primitive types defined in `OnixLabs.Security.Cryptography`.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Inheritance** | `object` → `ReadOnlySpanExtensions` |

## Definition

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class ReadOnlySpanExtensions
```

## Remarks

`ReadOnlySpanExtensions` is a `public static` extension container decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, which keeps the class itself out of IntelliSense lists while its extension methods remain fully usable on `ReadOnlySpan<byte>` receivers. Bring the methods into scope with `using OnixLabs.Security.Cryptography;`.

The class uses C# 14 *extension blocks* (`extension(ReadOnlySpan<byte> receiver) { ... }`), so the receiver type appears in the block declaration rather than as a `this` parameter. The signatures below are the call-site signatures as consumed by user code.

The conversion methods delegate to the implicit conversion operators defined on [`Hash`](OnixLabs.Security.Cryptography.Hash) and [`Secret`](OnixLabs.Security.Cryptography.Secret) respectively, providing a fluent, method-chain-friendly alternative to an explicit cast.

> **Note**
> This `ReadOnlySpanExtensions` class is the one in the `OnixLabs.Security.Cryptography` namespace and contains only the two cryptographic-primitive conversion methods below. It is distinct from any similarly named extension class in `OnixLabs.Core`.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToHash()`](#tohash) | [`Hash`](OnixLabs.Security.Cryptography.Hash) | Converts the current `ReadOnlySpan<byte>` into a new `Hash` instance. |
| [`ToSecret()`](#tosecret) | [`Secret`](OnixLabs.Security.Cryptography.Secret) | Converts the current `ReadOnlySpan<byte>` into a new `Secret` instance. |

---

### ToHash()

```csharp
public Hash ToHash()
```

Converts the current `ReadOnlySpan<byte>` into a new [`Hash`](OnixLabs.Security.Cryptography.Hash) instance by implicitly converting the span.

**Returns** — A new [`Hash`](OnixLabs.Security.Cryptography.Hash) instance created from the current `ReadOnlySpan<byte>`.

```csharp
using OnixLabs.Security.Cryptography;

ReadOnlySpan<byte> bytes = [0xde, 0xad, 0xbe, 0xef];
Hash hash = bytes.ToHash();
```

---

### ToSecret()

```csharp
public Secret ToSecret()
```

Converts the current `ReadOnlySpan<byte>` into a new [`Secret`](OnixLabs.Security.Cryptography.Secret) instance by implicitly converting the span.

**Returns** — A new [`Secret`](OnixLabs.Security.Cryptography.Secret) instance created from the current `ReadOnlySpan<byte>`.

```csharp
using OnixLabs.Security.Cryptography;

ReadOnlySpan<byte> keyMaterial = [0x00, 0x01, 0x02, 0x03];
Secret secret = keyMaterial.ToSecret();
```

## Examples

### Using ToHash() in a hash-computation pipeline

```csharp
using System.Security.Cryptography;
using OnixLabs.Security.Cryptography;

byte[] raw = System.Text.Encoding.UTF8.GetBytes("Hello, World!");
using HashAlgorithm sha256 = SHA256.Create();

Hash hash = sha256.ComputeHash((ReadOnlySpan<byte>)raw).AsSpan().ToHash();
Console.WriteLine(hash);
```

### Protecting a key material span as a Secret

```csharp
using OnixLabs.Security.Cryptography;

byte[] keyBytes = DeriveKeyMaterial();
Secret secret = ((ReadOnlySpan<byte>)keyBytes).ToSecret();
```

## See Also

- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography.HashAlgorithmExtensions](OnixLabs.Security.Cryptography.HashAlgorithmExtensions)
- [OnixLabs.Security.Cryptography.Hash](OnixLabs.Security.Cryptography.Hash)
- [OnixLabs.Security.Cryptography.Secret](OnixLabs.Security.Cryptography.Secret)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
