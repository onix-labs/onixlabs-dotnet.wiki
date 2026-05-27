# IEcdhPrivateKey Interface

Defines an EC Diffie-Hellman cryptographic private key.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPrivateKeyDerivable<EcdhPublicKey>`](OnixLabs.Security.Cryptography.IPrivateKeyDerivable), [`IPrivateKeyImportable<EcdhPrivateKey>`](OnixLabs.Security.Cryptography.IPrivateKeyImportable), [`IPrivateKeyExportable`](OnixLabs.Security.Cryptography.IPrivateKeyExportable), `IBinaryConvertible` |

## Definition

```csharp
public interface IEcdhPrivateKey :
    IPrivateKeyDerivable<EcdhPublicKey>,
    IPrivateKeyImportable<EcdhPrivateKey>,
    IPrivateKeyExportable,
    IBinaryConvertible
```

## Remarks

`IEcdhPrivateKey` extends the capability interfaces with ECDH-specific key agreement. In addition to exporting all serialization formats and deriving the public key, it exposes `DeriveSharedSecret`, which produces a `Secret` from this private key and a peer's public key. The shared secret can then be used as input to a key-derivation function.

## Methods

| Member | Returns | Description |
| --- | --- | --- |
| [`DeriveSharedSecret(IEcdhPublicKey)`](#derivesharedsecretiecdhpublickey) | `Secret` | Derives a shared secret from this private key and the specified public key. |

---

### DeriveSharedSecret(IEcdhPublicKey)

```csharp
Secret DeriveSharedSecret(IEcdhPublicKey publicKey);
```

Derives a cryptographic shared secret from the current EC Diffie-Hellman cryptographic private key and the specified cryptographic public key.

| Parameter | Type | Description |
| --- | --- | --- |
| `publicKey` | `IEcdhPublicKey` | The EC Diffie-Hellman cryptographic public key from which to derive the shared secret. |

**Returns** — A `Secret` derived from the combination of this private key and the supplied public key.

## See Also

- [`PrivateKey`](OnixLabs.Security.Cryptography.PrivateKey)
- [`EcdhPrivateKey`](OnixLabs.Security.Cryptography.EcdhPrivateKey)
- [`IEcdhPublicKey`](OnixLabs.Security.Cryptography.IEcdhPublicKey)
- [`IPrivateKeyDerivable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyDerivable)
- [`IPrivateKeyImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyImportable)
- [`IPrivateKeyExportable`](OnixLabs.Security.Cryptography.IPrivateKeyExportable)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
