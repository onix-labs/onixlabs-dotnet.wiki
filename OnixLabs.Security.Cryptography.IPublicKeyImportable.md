# IPublicKeyImportable&lt;T&gt; Interface

Defines a cryptographic public key that can be imported from binary and RFC 7468 PEM-encoded data.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPublicKeyRawImportable<T>`](OnixLabs.Security.Cryptography.IPublicKeyRawImportable), [`IPublicKeyPemImportable<T>`](OnixLabs.Security.Cryptography.IPublicKeyPemImportable) |

## Definition

```csharp
public interface IPublicKeyImportable<out T> :
    IPublicKeyRawImportable<T>,
    IPublicKeyPemImportable<T>
    where T : PublicKey;
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of `PublicKey` returned by the static import members. Declared covariant (`out T`). Must derive from `PublicKey`. |

## Remarks

`IPublicKeyImportable<T>` is a convenience composition interface. It declares no members of its own; implementing it is equivalent to implementing both constituent import interfaces. All import members are declared `static abstract` and are called on the concrete type.

The constituent interfaces are:

| Interface | Members | Description |
| --- | --- | --- |
| [`IPublicKeyRawImportable<T>`](OnixLabs.Security.Cryptography.IPublicKeyRawImportable) | `Import(ReadOnlySpan<byte>)`, `Import(ReadOnlySpan<byte>, out int)`, `Import(IBinaryConvertible)`, `Import(IBinaryConvertible, out int)` | Imports from raw binary. |
| [`IPublicKeyPemImportable<T>`](OnixLabs.Security.Cryptography.IPublicKeyPemImportable) | `ImportPem(ReadOnlySpan<char>)`, `ImportPem(ReadOnlySpan<char>, ReadOnlySpan<char>)`, `ImportPem(ReadOnlySpan<char>, ReadOnlySpan<byte>)` | Imports from RFC 7468 PEM. |

## See Also

- [IPublicKeyRawImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPublicKeyRawImportable)
- [IPublicKeyPemImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPublicKeyPemImportable)
- [IPublicKeyExportable](OnixLabs.Security.Cryptography.IPublicKeyExportable)
- [PublicKey](OnixLabs.Security.Cryptography.PublicKey)
- [Public Key Interfaces](OnixLabs.Security.Cryptography.PublicKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
