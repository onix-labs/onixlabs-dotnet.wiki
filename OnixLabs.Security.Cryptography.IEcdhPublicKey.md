# IEcdhPublicKey Interface

Defines an EC Diffie-Hellman cryptographic public key.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPublicKeyImportable<EcdhPublicKey>`](OnixLabs.Security.Cryptography.IPublicKeyImportable), [`IPublicKeyExportable`](OnixLabs.Security.Cryptography.IPublicKeyExportable), `IBinaryConvertible` |

## Definition

```csharp
public interface IEcdhPublicKey :
    IPublicKeyImportable<EcdhPublicKey>,
    IPublicKeyExportable,
    IBinaryConvertible;
```

## Remarks

`IEcdhPublicKey` is a marker composition: it declares no members beyond those inherited from its base interfaces. An ECDH public key's role is to be exchanged with a peer and passed to [`IEcdhPrivateKey.DeriveSharedSecret`](OnixLabs.Security.Cryptography.IEcdhPrivateKey#derivesharedsecretiecdhpublickey) on the private-key side. The interface therefore inherits full import/export capability but exposes no verification operations.

Because `IEcdhPublicKey` composes [`IPublicKeyImportable<EcdhPublicKey>`](OnixLabs.Security.Cryptography.IPublicKeyImportable) and [`IPublicKeyExportable`](OnixLabs.Security.Cryptography.IPublicKeyExportable), any implementation automatically supports:

- Raw binary export (`Export`) via [`IPublicKeyRawExportable`](OnixLabs.Security.Cryptography.IPublicKeyRawExportable)
- RFC 7468 PEM export (`ExportPem`) via [`IPublicKeyPemExportable`](OnixLabs.Security.Cryptography.IPublicKeyPemExportable)
- Raw binary import (`Import`) via [`IPublicKeyRawImportable<EcdhPublicKey>`](OnixLabs.Security.Cryptography.IPublicKeyRawImportable)
- RFC 7468 PEM import (`ImportPem`) via [`IPublicKeyPemImportable<EcdhPublicKey>`](OnixLabs.Security.Cryptography.IPublicKeyPemImportable)

## See Also

- [PublicKey](OnixLabs.Security.Cryptography.PublicKey)
- [EcdhPublicKey](OnixLabs.Security.Cryptography.EcdhPublicKey)
- [IPublicKeyExportable](OnixLabs.Security.Cryptography.IPublicKeyExportable)
- [IPublicKeyImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPublicKeyImportable)
- [Public Key Interfaces](OnixLabs.Security.Cryptography.PublicKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
