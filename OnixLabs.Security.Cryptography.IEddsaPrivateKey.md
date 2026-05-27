# IEddsaPrivateKey Interface

Defines an EdDSA cryptographic private key, as specified in RFC 8032 (Ed25519, PureEdDSA).

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPrivateKeyDerivable<EddsaPublicKey>`](OnixLabs.Security.Cryptography.IPrivateKeyDerivable), [`IPrivateKeyRawImportable<EddsaPrivateKey>`](OnixLabs.Security.Cryptography.IPrivateKeyRawImportable), [`IPrivateKeyPkcs8Importable<EddsaPrivateKey>`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8Importable), [`IPrivateKeyPemImportable<EddsaPrivateKey>`](OnixLabs.Security.Cryptography.IPrivateKeyPemImportable), [`IPrivateKeyRawExportable`](OnixLabs.Security.Cryptography.IPrivateKeyRawExportable), [`IPrivateKeyPkcs8Exportable`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8Exportable), [`IPrivateKeyPkcs8PemExportable`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8PemExportable), `IBinaryConvertible` |

## Definition

```csharp
public interface IEddsaPrivateKey :
    IPrivateKeyDerivable<EddsaPublicKey>,
    IPrivateKeyRawImportable<EddsaPrivateKey>,
    IPrivateKeyPkcs8Importable<EddsaPrivateKey>,
    IPrivateKeyPemImportable<EddsaPrivateKey>,
    IPrivateKeyRawExportable,
    IPrivateKeyPkcs8Exportable,
    IPrivateKeyPkcs8PemExportable,
    IBinaryConvertible
```

## Remarks

EdDSA (Ed25519/PureEdDSA) does not use a separate hash step — the algorithm incorporates hashing internally. Accordingly, `IEddsaPrivateKey.SignData` accepts raw data without an algorithm parameter. The interface also differs from the ECDSA and RSA key interfaces in that it explicitly lists the individual import/export capability interfaces rather than using the composite [`IPrivateKeyImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyImportable) and [`IPrivateKeyExportable`](OnixLabs.Security.Cryptography.IPrivateKeyExportable), because EdDSA keys omit the algorithm-native raw PEM export format (`IPrivateKeyRawPemExportable`).

## Methods

| Member | Returns | Description |
| --- | --- | --- |
| [`SignData(ReadOnlySpan<byte>)`](#signdata-overloads) | `byte[]` | Signs a span of bytes. |
| [`SignData(ReadOnlySpan<byte>, int, int)`](#signdata-overloads) | `byte[]` | Signs a byte-range slice. |
| [`SignData(Stream)`](#signdata-overloads) | `byte[]` | Signs a `Stream`. |
| [`SignData(IBinaryConvertible)`](#signdata-overloads) | `byte[]` | Signs an `IBinaryConvertible`. |

---

### SignData overloads

```csharp
byte[] SignData(ReadOnlySpan<byte> data);
byte[] SignData(ReadOnlySpan<byte> data, int offset, int count);
byte[] SignData(Stream data);
byte[] SignData(IBinaryConvertible data);
```

Signs the specified input data. Ed25519 incorporates its own hash function internally, so no hash-algorithm parameter is required.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` / `Stream` / `IBinaryConvertible` | The input data to sign. |
| `offset` | `int` | *(slice overload)* The offset into the span from which to begin reading. |
| `count` | `int` | *(slice overload)* The number of bytes to read from the span. |

**Returns** — A `byte[]` containing the cryptographic digital signature.

## See Also

- [`PrivateKey`](OnixLabs.Security.Cryptography.PrivateKey)
- [`EddsaPrivateKey`](OnixLabs.Security.Cryptography.EddsaPrivateKey)
- [`IEddsaPublicKey`](OnixLabs.Security.Cryptography.IEddsaPublicKey)
- [`IPrivateKeyDerivable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyDerivable)
- [`IPrivateKeyRawImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyRawImportable)
- [`IPrivateKeyPkcs8Importable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8Importable)
- [`IPrivateKeyPemImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyPemImportable)
- [`IPrivateKeyRawExportable`](OnixLabs.Security.Cryptography.IPrivateKeyRawExportable)
- [`IPrivateKeyPkcs8Exportable`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8Exportable)
- [`IPrivateKeyPkcs8PemExportable`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8PemExportable)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
