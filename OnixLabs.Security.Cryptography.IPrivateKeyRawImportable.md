# IPrivateKeyRawImportable&lt;T&gt; Interface

Defines a cryptographic private key that can be imported from its raw binary form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

## Definition

```csharp
public interface IPrivateKeyRawImportable<out T> where T : PrivateKey
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of `PrivateKey` returned by the static import members. Declared covariant (`out T`). Must derive from `PrivateKey`. |

## Remarks

`IPrivateKeyRawImportable<T>` defines the raw binary import contract. The input data is the algorithm-specific raw key material without any wrapping structure. Overloads that include an `out int bytesRead` parameter report how many bytes were consumed from the input span, which is useful when importing from a larger buffer. All members are declared `static abstract` and are called on the concrete type.

This interface is composed into [`IPrivateKeyImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyImportable) and is also implemented directly by [`IEddsaPrivateKey`](OnixLabs.Security.Cryptography.IEddsaPrivateKey).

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

Imports a cryptographic private key from its raw binary representation.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` or `IBinaryConvertible` | The raw private key data to import. |
| `bytesRead` | `out int` | *(bytesRead overloads)* Receives the number of bytes consumed from `data`. |

**Returns** — A new `T` instance containing the imported private key.

## See Also

- [`PrivateKey`](OnixLabs.Security.Cryptography.PrivateKey)
- [`IPrivateKeyImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyImportable)
- [`IPrivateKeyPkcs8Importable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8Importable)
- [`IPrivateKeyPemImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyPemImportable)
- [`IPrivateKeyRawExportable`](OnixLabs.Security.Cryptography.IPrivateKeyRawExportable)
- [`IEddsaPrivateKey`](OnixLabs.Security.Cryptography.IEddsaPrivateKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
