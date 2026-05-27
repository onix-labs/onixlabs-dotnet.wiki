# IRsaPrivateKey Interface

Defines an RSA cryptographic private key.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPrivateKeyDerivable<RsaPublicKey>`](OnixLabs.Security.Cryptography.IPrivateKeyDerivable), [`IPrivateKeyImportable<RsaPrivateKey>`](OnixLabs.Security.Cryptography.IPrivateKeyImportable), [`IPrivateKeyExportable`](OnixLabs.Security.Cryptography.IPrivateKeyExportable), `IBinaryConvertible` |

## Definition

```csharp
public interface IRsaPrivateKey :
    IPrivateKeyDerivable<RsaPublicKey>,
    IPrivateKeyImportable<RsaPrivateKey>,
    IPrivateKeyExportable,
    IBinaryConvertible
```

## Remarks

`IRsaPrivateKey` follows the same `SignData` / `SignHash` pattern as [`IEcdsaPrivateKey`](OnixLabs.Security.Cryptography.IEcdsaPrivateKey) but always requires an `RSASignaturePadding` argument (PKCS1v15 or PSS) in addition to the hash algorithm. RSA keys accept a `HashAlgorithmName` only (not a `HashAlgorithm` instance), consistent with the .NET RSA API.

## Methods

| Member | Returns | Description |
| --- | --- | --- |
| [`SignData(ReadOnlySpan<byte>, HashAlgorithmName, RSASignaturePadding)`](#signdata-overloads) | `byte[]` | Hashes and signs a span of bytes. |
| [`SignData(ReadOnlySpan<byte>, int, int, HashAlgorithmName, RSASignaturePadding)`](#signdata-overloads) | `byte[]` | Hashes and signs a byte-range slice. |
| [`SignData(Stream, HashAlgorithmName, RSASignaturePadding)`](#signdata-overloads) | `byte[]` | Hashes and signs a `Stream`. |
| [`SignData(IBinaryConvertible, HashAlgorithmName, RSASignaturePadding)`](#signdata-overloads) | `byte[]` | Hashes and signs an `IBinaryConvertible`. |
| [`SignHash(Hash, HashAlgorithmName, RSASignaturePadding)`](#signhash-overloads) | `byte[]` | Signs a pre-computed `Hash`. |
| [`SignHash(ReadOnlySpan<byte>, HashAlgorithmName, RSASignaturePadding)`](#signhash-overloads) | `byte[]` | Signs a pre-computed hash supplied as a raw span. |

---

### SignData overloads

```csharp
byte[] SignData(ReadOnlySpan<byte> data, HashAlgorithmName algorithm, RSASignaturePadding padding);
byte[] SignData(ReadOnlySpan<byte> data, int offset, int count, HashAlgorithmName algorithm, RSASignaturePadding padding);
byte[] SignData(Stream data, HashAlgorithmName algorithm, RSASignaturePadding padding);
byte[] SignData(IBinaryConvertible data, HashAlgorithmName algorithm, RSASignaturePadding padding);
```

Hashes the specified input data and signs the resulting hash.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` / `Stream` / `IBinaryConvertible` | The input data to hash and sign. |
| `offset` | `int` | *(slice overload)* The offset into the span from which to begin reading. |
| `count` | `int` | *(slice overload)* The number of bytes to read from the span. |
| `algorithm` | `HashAlgorithmName` | The hash algorithm used to hash the input data. |
| `padding` | `RSASignaturePadding` | The RSA signature padding mode (e.g. `RSASignaturePadding.Pkcs1` or `RSASignaturePadding.Pss`). |

**Returns** — A `byte[]` containing the cryptographic digital signature.

---

### SignHash overloads

```csharp
byte[] SignHash(Hash hash, HashAlgorithmName algorithm, RSASignaturePadding padding);
byte[] SignHash(ReadOnlySpan<byte> hash, HashAlgorithmName algorithm, RSASignaturePadding padding);
```

Signs a pre-computed hash value.

| Parameter | Type | Description |
| --- | --- | --- |
| `hash` | `Hash` or `ReadOnlySpan<byte>` | The pre-computed hash to sign. |
| `algorithm` | `HashAlgorithmName` | The hash algorithm that was used to produce the hash. |
| `padding` | `RSASignaturePadding` | The RSA signature padding mode. |

**Returns** — A `byte[]` containing the cryptographic digital signature.

## See Also

- [`PrivateKey`](OnixLabs.Security.Cryptography.PrivateKey)
- [`RsaPrivateKey`](OnixLabs.Security.Cryptography.RsaPrivateKey)
- [`IRsaPublicKey`](OnixLabs.Security.Cryptography.IRsaPublicKey)
- [`IPrivateKeyDerivable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyDerivable)
- [`IPrivateKeyImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyImportable)
- [`IPrivateKeyExportable`](OnixLabs.Security.Cryptography.IPrivateKeyExportable)
- [`IEcdsaPrivateKey`](OnixLabs.Security.Cryptography.IEcdsaPrivateKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
