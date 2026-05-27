# IPrivateKeyDerivable&lt;T&gt; Interface

Defines a cryptographic private key that can export its associated public key component.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

## Definition

```csharp
public interface IPrivateKeyDerivable<out T> where T : PublicKey
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of `PublicKey` that `GetPublicKey()` returns. Declared covariant (`out T`). Must derive from `PublicKey`. |

## Remarks

`IPrivateKeyDerivable<T>` is the foundation of public-key extraction in the private-key interface hierarchy. It is implemented by all four algorithm interfaces — [`IEcdhPrivateKey`](OnixLabs.Security.Cryptography.IEcdhPrivateKey), [`IEcdsaPrivateKey`](OnixLabs.Security.Cryptography.IEcdsaPrivateKey), [`IEddsaPrivateKey`](OnixLabs.Security.Cryptography.IEddsaPrivateKey), and [`IRsaPrivateKey`](OnixLabs.Security.Cryptography.IRsaPrivateKey) — each bound to the corresponding public-key type via the `T` parameter. The covariant `out T` declaration allows the interface to be used in contexts where a less specific type is expected.

## Methods

| Member | Returns | Description |
| --- | --- | --- |
| [`GetPublicKey()`](#getpublickey) | `T` | Gets the public key component from the current private key. |

---

### GetPublicKey()

```csharp
T GetPublicKey();
```

Gets the cryptographic public key component from the current cryptographic private key.

**Returns** — The public key component of type `T` derived from this private key.

## See Also

- [`PrivateKey`](OnixLabs.Security.Cryptography.PrivateKey)
- [`IEcdhPrivateKey`](OnixLabs.Security.Cryptography.IEcdhPrivateKey)
- [`IEcdsaPrivateKey`](OnixLabs.Security.Cryptography.IEcdsaPrivateKey)
- [`IEddsaPrivateKey`](OnixLabs.Security.Cryptography.IEddsaPrivateKey)
- [`IRsaPrivateKey`](OnixLabs.Security.Cryptography.IRsaPrivateKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
