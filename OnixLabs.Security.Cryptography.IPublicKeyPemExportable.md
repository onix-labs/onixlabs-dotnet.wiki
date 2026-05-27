# IPublicKeyPemExportable Interface

Defines a cryptographic public key that can be exported in RFC 7468 PEM form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

## Definition

```csharp
public interface IPublicKeyPemExportable
{
    string ExportPem();
}
```

## Remarks

`IPublicKeyPemExportable` defines the contract for exporting a public key's material in RFC 7468 PEM format. The PEM label is typically `PUBLIC KEY` (SPKI — SubjectPublicKeyInfo), as opposed to the algorithm-native raw bytes exposed by [`IPublicKeyRawExportable`](OnixLabs.Security.Cryptography.IPublicKeyRawExportable).

This interface is composed into [`IPublicKeyExportable`](OnixLabs.Security.Cryptography.IPublicKeyExportable) alongside `IPublicKeyRawExportable`. Callers that need both export forms should depend on `IPublicKeyExportable` rather than the two leaf interfaces individually.

## Methods

| Member | Returns | Description |
| --- | --- | --- |
| [`ExportPem()`](#exportpem) | `string` | Exports the public key in RFC 7468 PEM format. |

---

### ExportPem()

```csharp
string ExportPem();
```

Exports the cryptographic public key data in RFC 7468 PEM format (typically `PUBLIC KEY`, that is, SPKI).

**Returns** — A `string` containing the RFC 7468 PEM-encoded public key.

## See Also

- [IPublicKeyRawExportable](OnixLabs.Security.Cryptography.IPublicKeyRawExportable)
- [IPublicKeyExportable](OnixLabs.Security.Cryptography.IPublicKeyExportable)
- [IPublicKeyPemImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPublicKeyPemImportable)
- [PublicKey](OnixLabs.Security.Cryptography.PublicKey)
- [Public Key Interfaces](OnixLabs.Security.Cryptography.PublicKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
