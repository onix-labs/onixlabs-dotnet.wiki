# IPublicKeyExportable Interface

Defines a cryptographic public key that can be exported in binary and RFC 7468 PEM forms.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPublicKeyRawExportable`](OnixLabs.Security.Cryptography.IPublicKeyRawExportable), [`IPublicKeyPemExportable`](OnixLabs.Security.Cryptography.IPublicKeyPemExportable) |

## Definition

```csharp
public interface IPublicKeyExportable :
    IPublicKeyRawExportable,
    IPublicKeyPemExportable;
```

## Remarks

`IPublicKeyExportable` is a convenience composition interface. It declares no members of its own; implementing it is equivalent to implementing both constituent export interfaces. A type that implements it can export its public key material as raw bytes (`Export`) and as RFC 7468 PEM (`ExportPem`).

The constituent interfaces are:

| Interface | Member | Returns | Description |
| --- | --- | --- | --- |
| [`IPublicKeyRawExportable`](OnixLabs.Security.Cryptography.IPublicKeyRawExportable) | `Export()` | `byte[]` | Exports the raw public key bytes. |
| [`IPublicKeyPemExportable`](OnixLabs.Security.Cryptography.IPublicKeyPemExportable) | `ExportPem()` | `string` | Exports the public key in RFC 7468 PEM format. |

## See Also

- [IPublicKeyRawExportable](OnixLabs.Security.Cryptography.IPublicKeyRawExportable)
- [IPublicKeyPemExportable](OnixLabs.Security.Cryptography.IPublicKeyPemExportable)
- [IPublicKeyImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPublicKeyImportable)
- [PublicKey](OnixLabs.Security.Cryptography.PublicKey)
- [Public Key Interfaces](OnixLabs.Security.Cryptography.PublicKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
