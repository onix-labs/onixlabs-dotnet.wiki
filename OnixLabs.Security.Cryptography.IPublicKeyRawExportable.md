# IPublicKeyRawExportable Interface

Defines a cryptographic public key that can be exported in its binary form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

## Definition

```csharp
public interface IPublicKeyRawExportable
{
    byte[] Export();
}
```

## Remarks

`IPublicKeyRawExportable` defines the contract for exporting a public key's material in its raw binary form. The exact encoding of the returned bytes is implementation-defined (commonly SPKI DER for asymmetric keys, or the algorithm-native wire format).

This interface is composed into [`IPublicKeyExportable`](OnixLabs.Security.Cryptography.IPublicKeyExportable) alongside [`IPublicKeyPemExportable`](OnixLabs.Security.Cryptography.IPublicKeyPemExportable). Callers that need both export forms should depend on `IPublicKeyExportable` rather than the two leaf interfaces individually.

## Methods

| Member | Returns | Description |
| --- | --- | --- |
| [`Export()`](#export) | `byte[]` | Exports the raw public key bytes. |

---

### Export()

```csharp
byte[] Export();
```

Exports the cryptographic public key data in its raw binary form.

**Returns** — A `byte[]` containing the raw public key data.

## See Also

- [IPublicKeyPemExportable](OnixLabs.Security.Cryptography.IPublicKeyPemExportable)
- [IPublicKeyExportable](OnixLabs.Security.Cryptography.IPublicKeyExportable)
- [IPublicKeyRawImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPublicKeyRawImportable)
- [PublicKey](OnixLabs.Security.Cryptography.PublicKey)
- [Public Key Interfaces](OnixLabs.Security.Cryptography.PublicKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
