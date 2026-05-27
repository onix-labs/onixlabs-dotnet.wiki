# IPrivateKeyPkcs8Exportable Interface

Defines a cryptographic private key that can be exported in PKCS #8 binary form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

## Definition

```csharp
public interface IPrivateKeyPkcs8Exportable
{
    byte[] ExportPkcs8();
    byte[] ExportPkcs8(ReadOnlySpan<char> password, PbeParameters parameters);
    byte[] ExportPkcs8(ReadOnlySpan<byte> password, PbeParameters parameters);
}
```

## Remarks

`IPrivateKeyPkcs8Exportable` defines the PKCS #8 binary export contract. The parameterless overload produces an unencrypted PKCS #8 DER structure. The two-argument overloads wrap the key in an encrypted PKCS #8 (`EncryptedPrivateKeyInfo`) structure using the supplied password and `PbeParameters` (which control the encryption algorithm and iteration count).

This interface is composed into [`IPrivateKeyExportable`](OnixLabs.Security.Cryptography.IPrivateKeyExportable) and is also implemented directly by [`IEddsaPrivateKey`](OnixLabs.Security.Cryptography.IEddsaPrivateKey).

## Methods

| Member | Returns | Description |
| --- | --- | --- |
| [`ExportPkcs8()`](#exportpkcs8-overloads) | `byte[]` | Exports the key in PKCS #8 DER format. |
| [`ExportPkcs8(ReadOnlySpan<char>, PbeParameters)`](#exportpkcs8-overloads) | `byte[]` | Exports the key in encrypted PKCS #8 DER format using a char-based password. |
| [`ExportPkcs8(ReadOnlySpan<byte>, PbeParameters)`](#exportpkcs8-overloads) | `byte[]` | Exports the key in encrypted PKCS #8 DER format using a byte-based password. |

---

### ExportPkcs8 overloads

```csharp
byte[] ExportPkcs8();
byte[] ExportPkcs8(ReadOnlySpan<char> password, PbeParameters parameters);
byte[] ExportPkcs8(ReadOnlySpan<byte> password, PbeParameters parameters);
```

Exports the cryptographic private key data in PKCS #8 format.

| Parameter | Type | Description |
| --- | --- | --- |
| `password` | `ReadOnlySpan<char>` or `ReadOnlySpan<byte>` | *(encrypted overloads)* The password used to encrypt the exported key. |
| `parameters` | `PbeParameters` | *(encrypted overloads)* The password-based encryption parameters (algorithm and iteration count). |

**Returns** — A `byte[]` containing the key in PKCS #8 (or encrypted PKCS #8) DER format.

## See Also

- [`PrivateKey`](OnixLabs.Security.Cryptography.PrivateKey)
- [`IPrivateKeyExportable`](OnixLabs.Security.Cryptography.IPrivateKeyExportable)
- [`IPrivateKeyPkcs8PemExportable`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8PemExportable)
- [`IPrivateKeyRawExportable`](OnixLabs.Security.Cryptography.IPrivateKeyRawExportable)
- [`IEddsaPrivateKey`](OnixLabs.Security.Cryptography.IEddsaPrivateKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
