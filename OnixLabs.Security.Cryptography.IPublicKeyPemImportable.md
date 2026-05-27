# IPublicKeyPemImportable&lt;T&gt; Interface

Defines a cryptographic public key that can be imported from RFC 7468 PEM-encoded data.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

## Definition

```csharp
public interface IPublicKeyPemImportable<out T> where T : PublicKey
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of `PublicKey` returned by the static import members. Declared covariant (`out T`). Must derive from `PublicKey`. |

## Remarks

`IPublicKeyPemImportable<T>` defines the contract for importing a public key from RFC 7468 PEM-encoded text. The PEM label determines the encoding format that is decoded — typically `PUBLIC KEY` (SPKI). All import members are declared `static abstract` and are called on the concrete implementing type, not on an instance.

An unencrypted `ImportPem(ReadOnlySpan<char>)` overload handles plain `PUBLIC KEY` PEM blocks. The two password overloads handle encrypted PEM, accepting either a char-based or byte-based password for password-based decryption.

This interface is composed into [`IPublicKeyImportable<T>`](OnixLabs.Security.Cryptography.IPublicKeyImportable) alongside [`IPublicKeyRawImportable<T>`](OnixLabs.Security.Cryptography.IPublicKeyRawImportable). Callers that need both import forms should depend on `IPublicKeyImportable<T>` rather than the two leaf interfaces individually.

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

Imports a cryptographic public key from RFC 7468 PEM-encoded text. The PEM label determines the format that is decoded (typically `PUBLIC KEY`, i.e. SPKI).

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<char>` | The PEM-encoded public key data to import. |
| `password` | `ReadOnlySpan<char>` or `ReadOnlySpan<byte>` | *(encrypted overloads)* The password required for password-based decryption. |

**Returns** — A new `T` instance containing the imported public key.

## See Also

- [IPublicKeyRawImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPublicKeyRawImportable)
- [IPublicKeyImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPublicKeyImportable)
- [IPublicKeyPemExportable](OnixLabs.Security.Cryptography.IPublicKeyPemExportable)
- [PublicKey](OnixLabs.Security.Cryptography.PublicKey)
- [Public Key Interfaces](OnixLabs.Security.Cryptography.PublicKey)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
