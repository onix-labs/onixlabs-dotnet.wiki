# IPrivateKeyRawPemExportable Interface

Defines a cryptographic private key that can be exported in its algorithm-native RFC 7468 PEM form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

## Definition

```csharp
public interface IPrivateKeyRawPemExportable
{
    string ExportPem();
}
```

## Remarks

`IPrivateKeyRawPemExportable` produces algorithm-native PEM — for example, `EC PRIVATE KEY` (SEC1 encoding) for ECDSA keys, or `RSA PRIVATE KEY` (PKCS #1 encoding) for RSA keys. For a format-neutral PKCS #8 PEM (`PRIVATE KEY`), use [`IPrivateKeyPkcs8PemExportable`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8PemExportable) instead.

This interface is composed into [`IPrivateKeyExportable`](OnixLabs.Security.Cryptography.IPrivateKeyExportable). It is not implemented by [`IEddsaPrivateKey`](OnixLabs.Security.Cryptography.IEddsaPrivateKey), which does not have an algorithm-native raw PEM format.

## Methods

| Member | Returns | Description |
| --- | --- | --- |
| [`ExportPem()`](#exportpem) | `string` | Exports the key in algorithm-native RFC 7468 PEM format. |

---

### ExportPem()

```csharp
string ExportPem();
```

Exports the cryptographic private key data in its algorithm-native RFC 7468 PEM format.

**Returns** — A `string` containing the RFC 7468 PEM-encoded private key.

## See Also

- [`PrivateKey`](OnixLabs.Security.Cryptography.PrivateKey)
- [`IPrivateKeyExportable`](OnixLabs.Security.Cryptography.IPrivateKeyExportable)
- [`IPrivateKeyPkcs8PemExportable`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8PemExportable)
- [`IPrivateKeyRawExportable`](OnixLabs.Security.Cryptography.IPrivateKeyRawExportable)
- [`EcdsaPrivateKey`](OnixLabs.Security.Cryptography.EcdsaPrivateKey)
- [`RsaPrivateKey`](OnixLabs.Security.Cryptography.RsaPrivateKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
