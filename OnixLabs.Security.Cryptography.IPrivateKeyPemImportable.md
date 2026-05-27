# IPrivateKeyPemImportable&lt;T&gt; Interface

Defines a cryptographic private key that can be imported from RFC 7468 PEM-encoded data.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

## Definition

```csharp
public interface IPrivateKeyPemImportable<out T> where T : PrivateKey
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of `PrivateKey` returned by the static import members. Declared covariant (`out T`). Must derive from `PrivateKey`. |

## Remarks

`IPrivateKeyPemImportable<T>` defines the PEM import contract. The PEM label in the input data determines the encoding format — for example, PKCS #8 `PRIVATE KEY`, SEC1 `EC PRIVATE KEY`, or PKCS #1 `RSA PRIVATE KEY`. The two-argument overloads additionally decrypt an `ENCRYPTED PRIVATE KEY` PEM block using the supplied password. All members are declared `static abstract` and are called on the concrete type.

This interface is composed into [`IPrivateKeyImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyImportable) and is also implemented directly by [`IEddsaPrivateKey`](OnixLabs.Security.Cryptography.IEddsaPrivateKey).

## Methods

| Member | Returns | Description |
| --- | --- | --- |
| [`ImportPem(ReadOnlySpan<char>)`](#importpem-overloads) | `T` | Imports from unencrypted RFC 7468 PEM-encoded text. |
| [`ImportPem(ReadOnlySpan<char>, ReadOnlySpan<char>)`](#importpem-overloads) | `T` | Imports from encrypted PEM using a char-based password. |
| [`ImportPem(ReadOnlySpan<char>, ReadOnlySpan<byte>)`](#importpem-overloads) | `T` | Imports from encrypted PEM using a byte-based password. |

---

### ImportPem overloads

```csharp
public static abstract T ImportPem(ReadOnlySpan<char> data);
public static abstract T ImportPem(ReadOnlySpan<char> data, ReadOnlySpan<char> password);
public static abstract T ImportPem(ReadOnlySpan<char> data, ReadOnlySpan<byte> password);
```

Imports a cryptographic private key from RFC 7468 PEM-encoded text. The PEM label determines the encoding format (for example, PKCS #8 `PRIVATE KEY`, SEC1 `EC PRIVATE KEY`, or PKCS #1 `RSA PRIVATE KEY`). The two-argument overloads additionally decrypt an `ENCRYPTED PRIVATE KEY` PEM block.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<char>` | The PEM-encoded private key data to import. |
| `password` | `ReadOnlySpan<char>` or `ReadOnlySpan<byte>` | *(encrypted overloads)* The password required for password-based decryption. |

**Returns** — A new `T` instance containing the imported private key.

## See Also

- [`PrivateKey`](OnixLabs.Security.Cryptography.PrivateKey)
- [`IPrivateKeyImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyImportable)
- [`IPrivateKeyRawImportable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyRawImportable)
- [`IPrivateKeyPkcs8Importable<T>`](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8Importable)
- [`IEddsaPrivateKey`](OnixLabs.Security.Cryptography.IEddsaPrivateKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
