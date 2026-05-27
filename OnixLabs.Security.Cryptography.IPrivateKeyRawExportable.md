# IPrivateKeyRawExportable Interface

Defines a cryptographic private key that can be exported in its raw binary form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

## Definition

```csharp
public interface IPrivateKeyRawExportable
{
    byte[] Export();
}
```

## Remarks

`IPrivateKeyRawExportable` defines the raw binary export contract. The exported bytes are the algorithm-specific raw key material without any wrapping structure (no PKCS #8 header, no PEM armoring). For a standard interoperable encoding, prefer [`IPrivateKeyPkcs8Exportable`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8Exportable) or [`IPrivateKeyPkcs8PemExportable`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8PemExportable).

This interface is composed into [`IPrivateKeyExportable`](OnixLabs.Security.Cryptography.IPrivateKeyExportable) and is also implemented directly by [`IEddsaPrivateKey`](OnixLabs.Security.Cryptography.IEddsaPrivateKey).

## Methods

| Member | Returns | Description |
| --- | --- | --- |
| [`Export()`](#export) | `byte[]` | Exports the raw private key bytes. |

---

### Export()

```csharp
byte[] Export();
```

Exports the cryptographic private key data in its raw binary form.

**Returns** — A `byte[]` containing the raw private key data.

## See Also

- [`PrivateKey`](OnixLabs.Security.Cryptography.PrivateKey)
- [`IPrivateKeyExportable`](OnixLabs.Security.Cryptography.IPrivateKeyExportable)
- [`IPrivateKeyRawImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyRawImportable)
- [`IPrivateKeyRawPemExportable`](OnixLabs.Security.Cryptography.IPrivateKeyRawPemExportable)
- [`IEddsaPrivateKey`](OnixLabs.Security.Cryptography.IEddsaPrivateKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
