# IPrivateKeyImportable&lt;T&gt; Interface

Defines a cryptographic private key that can be imported from raw binary, PKCS #8 binary, and RFC 7468 PEM-encoded data.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPrivateKeyRawImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyRawImportable), [`IPrivateKeyPkcs8Importable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8Importable), [`IPrivateKeyPemImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyPemImportable) |

## Definition

```csharp
public interface IPrivateKeyImportable<out T> :
    IPrivateKeyRawImportable<T>,
    IPrivateKeyPkcs8Importable<T>,
    IPrivateKeyPemImportable<T>
    where T : PrivateKey;
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of `PrivateKey` returned by the static import members. Declared covariant (`out T`). Must derive from `PrivateKey`. |

## Remarks

`IPrivateKeyImportable<T>` is a convenience composition interface. It declares no members of its own; implementing it is equivalent to implementing the three constituent import interfaces. All import members are declared `static abstract` and are called on the concrete type.

This interface is used by [`IEcdhPrivateKey`](OnixLabs.Security.Cryptography.IEcdhPrivateKey), [`IEcdsaPrivateKey`](OnixLabs.Security.Cryptography.IEcdsaPrivateKey), and [`IRsaPrivateKey`](OnixLabs.Security.Cryptography.IRsaPrivateKey). [`IEddsaPrivateKey`](OnixLabs.Security.Cryptography.IEddsaPrivateKey) does not implement this composite interface; it instead lists the three constituent import interfaces individually.

## See Also

- [`PrivateKey`](OnixLabs.Security.Cryptography.PrivateKey)
- [`IPrivateKeyRawImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyRawImportable)
- [`IPrivateKeyPkcs8Importable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8Importable)
- [`IPrivateKeyPemImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyPemImportable)
- [`IEcdhPrivateKey`](OnixLabs.Security.Cryptography.IEcdhPrivateKey)
- [`IEcdsaPrivateKey`](OnixLabs.Security.Cryptography.IEcdsaPrivateKey)
- [`IRsaPrivateKey`](OnixLabs.Security.Cryptography.IRsaPrivateKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
