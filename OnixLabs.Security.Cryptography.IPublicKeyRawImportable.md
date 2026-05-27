# IPublicKeyRawImportable&lt;T&gt; Interface

Defines a cryptographic public key that can be imported from its binary form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

## Definition

```csharp
public interface IPublicKeyRawImportable<out T> where T : PublicKey
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of `PublicKey` returned by the static import members. Declared covariant (`out T`). Must derive from `PublicKey`. |

## Remarks

`IPublicKeyRawImportable<T>` defines the contract for importing a public key from its raw binary representation. All import members are declared `static abstract` and are called on the concrete implementing type, not on an instance.

The `bytesRead` overloads report the number of bytes consumed from the input buffer, which is useful when deserialising a key embedded in a larger binary structure.

This interface is composed into [`IPublicKeyImportable<T>`](OnixLabs.Security.Cryptography.IPublicKeyImportable) alongside [`IPublicKeyPemImportable<T>`](OnixLabs.Security.Cryptography.IPublicKeyPemImportable). Callers that need both import forms should depend on `IPublicKeyImportable<T>` rather than the two leaf interfaces individually.

## Methods

| Member | Returns | Description |
| --- | --- | --- |
| [`Import(ReadOnlySpan<byte>)`](#import-overloads) | `T` | Imports raw key bytes from a span. |
| [`Import(ReadOnlySpan<byte>, out int)`](#import-overloads) | `T` | Imports raw key bytes from a span; reports bytes read. |
| [`Import(IBinaryConvertible)`](#import-overloads) | `T` | Imports raw key bytes from an `IBinaryConvertible`. |
| [`Import(IBinaryConvertible, out int)`](#import-overloads) | `T` | Imports raw key bytes from an `IBinaryConvertible`; reports bytes read. |

---

### Import overloads

```csharp
public static abstract T Import(ReadOnlySpan<byte> data);
public static abstract T Import(ReadOnlySpan<byte> data, out int bytesRead);
public static abstract T Import(IBinaryConvertible data);
public static abstract T Import(IBinaryConvertible data, out int bytesRead);
```

Imports a cryptographic public key from its raw binary representation.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` or `IBinaryConvertible` | The raw public key data to import. |
| `bytesRead` | `out int` | *(bytesRead overloads)* Receives the number of bytes consumed from `data`. |

**Returns** — A new `T` instance containing the imported public key.

## See Also

- [IPublicKeyPemImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPublicKeyPemImportable)
- [IPublicKeyImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPublicKeyImportable)
- [IPublicKeyRawExportable](OnixLabs.Security.Cryptography.IPublicKeyRawExportable)
- [PublicKey](OnixLabs.Security.Cryptography.PublicKey)
- [Public Key Interfaces](OnixLabs.Security.Cryptography.PublicKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
