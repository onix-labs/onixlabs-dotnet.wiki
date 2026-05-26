# Private Key Interfaces

A layered set of interfaces that define the capabilities of cryptographic private keys: algorithm-specific operations (signing, shared-secret derivation), public-key extraction, and serialization round-trips via raw bytes, PKCS #8, and RFC 7468 PEM encoding.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

## Remarks

The private-key interface hierarchy is organized in two orthogonal layers.

**Algorithm interfaces** — [`IEcdhPrivateKey`](#iecdhprivatekey-interface), [`IEcdsaPrivateKey`](#iecdsaprivatekey-interface), [`IEddsaPrivateKey`](#ieddsaprivatekey-interface), and [`IRsaPrivateKey`](#irsaprivatekey-interface) — describe what a private key *does*: ECDH keys derive shared secrets; ECDSA, EdDSA, and RSA keys sign data or pre-computed hashes. Each algorithm interface also composes the appropriate import/export capability interfaces for its format requirements.

**Capability interfaces** — the `IPrivateKey*` group — describe how a private key *serializes and deserializes*:

| Interface | Capability |
| --- | --- |
| [`IPrivateKeyDerivable<T>`](#iprivatekeyderivablet-interface) | Extracts the public key component from a private key. |
| [`IPrivateKeyExportable`](#iprivatekeyexportable-interface) | Composes all four export formats (raw binary, raw PEM, PKCS #8 binary, PKCS #8 PEM). |
| [`IPrivateKeyImportable<T>`](#iprivatekeyimportablet-interface) | Composes all three import formats (raw binary, PKCS #8 binary, PEM). |
| [`IPrivateKeyRawExportable`](#iprivatekeyrawexportable-interface) | Exports raw binary. |
| [`IPrivateKeyRawImportable<T>`](#iprivatekeyrawimportablet-interface) | Imports raw binary. |
| [`IPrivateKeyRawPemExportable`](#iprivatekeyrawpemexportable-interface) | Exports algorithm-native RFC 7468 PEM (e.g. `EC PRIVATE KEY`, `RSA PRIVATE KEY`). |
| [`IPrivateKeyPkcs8Exportable`](#iprivatekeypkcs8exportable-interface) | Exports PKCS #8 binary, optionally encrypted. |
| [`IPrivateKeyPkcs8Importable<T>`](#iprivatekeypkcs8importablet-interface) | Imports PKCS #8 binary, optionally encrypted. |
| [`IPrivateKeyPkcs8PemExportable`](#iprivatekeypkcs8pemexportable-interface) | Exports PKCS #8 RFC 7468 PEM, optionally encrypted. |
| [`IPrivateKeyPemImportable<T>`](#iprivatekeypemimportablet-interface) | Imports from RFC 7468 PEM (any supported label), optionally encrypted. |

Static import members (`Import`, `ImportPkcs8`, `ImportPem`) are declared `static abstract` so that they can be called on the concrete type without an existing instance. Instance export members (`Export`, `ExportPkcs8`, `ExportPem`, `ExportPkcs8Pem`) are ordinary interface members.

---

## IEcdhPrivateKey Interface

Defines an EC Diffie-Hellman cryptographic private key.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPrivateKeyDerivable<EcdhPublicKey>`](#iprivatekeyderivablet-interface), [`IPrivateKeyImportable<EcdhPrivateKey>`](#iprivatekeyimportablet-interface), [`IPrivateKeyExportable`](#iprivatekeyexportable-interface), `IBinaryConvertible` |

### Definition

```csharp
public interface IEcdhPrivateKey :
    IPrivateKeyDerivable<EcdhPublicKey>,
    IPrivateKeyImportable<EcdhPrivateKey>,
    IPrivateKeyExportable,
    IBinaryConvertible
```

### Remarks

`IEcdhPrivateKey` extends the capability interfaces with ECDH-specific key agreement. In addition to exporting all serialization formats and deriving the public key, it exposes `DeriveSharedSecret`, which produces a `Secret` from this private key and a peer's public key. The shared secret can then be used as input to a key-derivation function.

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`DeriveSharedSecret(IEcdhPublicKey)`](#derivesharedsecretiecdhpublickey) | `Secret` | Derives a shared secret from this private key and the specified public key. |

#### DeriveSharedSecret(IEcdhPublicKey)

```csharp
Secret DeriveSharedSecret(IEcdhPublicKey publicKey);
```

Derives a cryptographic shared secret from the current EC Diffie-Hellman cryptographic private key and the specified cryptographic public key.

| Parameter | Type | Description |
| --- | --- | --- |
| `publicKey` | `IEcdhPublicKey` | The EC Diffie-Hellman cryptographic public key from which to derive the shared secret. |

**Returns** — A `Secret` derived from the combination of this private key and the supplied public key.

---

## IEcdsaPrivateKey Interface

Defines an ECDSA cryptographic private key.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPrivateKeyDerivable<EcdsaPublicKey>`](#iprivatekeyderivablet-interface), [`IPrivateKeyImportable<EcdsaPrivateKey>`](#iprivatekeyimportablet-interface), [`IPrivateKeyExportable`](#iprivatekeyexportable-interface), `IBinaryConvertible` |

### Definition

```csharp
public interface IEcdsaPrivateKey :
    IPrivateKeyDerivable<EcdsaPublicKey>,
    IPrivateKeyImportable<EcdsaPrivateKey>,
    IPrivateKeyExportable,
    IBinaryConvertible
```

### Remarks

`IEcdsaPrivateKey` provides two families of signing operation: `SignData` hashes input data before signing (accepting raw bytes, a byte-range slice, a `Stream`, or an `IBinaryConvertible`); `SignHash` signs a pre-computed hash directly. Both families accept either a `HashAlgorithm` instance or a `HashAlgorithmName` string, and both accept an optional `DSASignatureFormat` to select between IEEE P1363 and DER encoding.

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`SignData(ReadOnlySpan<byte>, HashAlgorithm, DSASignatureFormat)`](#signdata-overloads) | `byte[]` | Hashes and signs a span of bytes using a `HashAlgorithm` instance. |
| [`SignData(ReadOnlySpan<byte>, int, int, HashAlgorithm, DSASignatureFormat)`](#signdata-overloads) | `byte[]` | Hashes and signs a byte-range slice using a `HashAlgorithm` instance. |
| [`SignData(Stream, HashAlgorithm, DSASignatureFormat)`](#signdata-overloads) | `byte[]` | Hashes and signs a `Stream` using a `HashAlgorithm` instance. |
| [`SignData(IBinaryConvertible, HashAlgorithm, DSASignatureFormat)`](#signdata-overloads) | `byte[]` | Hashes and signs an `IBinaryConvertible` using a `HashAlgorithm` instance. |
| [`SignData(ReadOnlySpan<byte>, HashAlgorithmName, DSASignatureFormat)`](#signdata-overloads) | `byte[]` | Hashes and signs a span of bytes using a `HashAlgorithmName`. |
| [`SignData(ReadOnlySpan<byte>, int, int, HashAlgorithmName, DSASignatureFormat)`](#signdata-overloads) | `byte[]` | Hashes and signs a byte-range slice using a `HashAlgorithmName`. |
| [`SignData(Stream, HashAlgorithmName, DSASignatureFormat)`](#signdata-overloads) | `byte[]` | Hashes and signs a `Stream` using a `HashAlgorithmName`. |
| [`SignData(IBinaryConvertible, HashAlgorithmName, DSASignatureFormat)`](#signdata-overloads) | `byte[]` | Hashes and signs an `IBinaryConvertible` using a `HashAlgorithmName`. |
| [`SignHash(Hash, DSASignatureFormat)`](#signhash-overloads) | `byte[]` | Signs a pre-computed `Hash`. |
| [`SignHash(ReadOnlySpan<byte>, DSASignatureFormat)`](#signhash-overloads) | `byte[]` | Signs a pre-computed hash supplied as a raw span of bytes. |

#### SignData overloads

```csharp
byte[] SignData(ReadOnlySpan<byte> data, HashAlgorithm algorithm, DSASignatureFormat format = default);
byte[] SignData(ReadOnlySpan<byte> data, int offset, int count, HashAlgorithm algorithm, DSASignatureFormat format = default);
byte[] SignData(Stream data, HashAlgorithm algorithm, DSASignatureFormat format = default);
byte[] SignData(IBinaryConvertible data, HashAlgorithm algorithm, DSASignatureFormat format = default);
byte[] SignData(ReadOnlySpan<byte> data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
byte[] SignData(ReadOnlySpan<byte> data, int offset, int count, HashAlgorithmName algorithm, DSASignatureFormat format = default);
byte[] SignData(Stream data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
byte[] SignData(IBinaryConvertible data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
```

Hashes the specified input data and signs the resulting hash.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` / `Stream` / `IBinaryConvertible` | The input data to hash and sign. |
| `offset` | `int` | *(slice overloads)* The offset into the span from which to begin reading. |
| `count` | `int` | *(slice overloads)* The number of bytes to read from the span. |
| `algorithm` | `HashAlgorithm` or `HashAlgorithmName` | The hash algorithm used to hash the input data. |
| `format` | `DSASignatureFormat` | The digital signature format (IEEE P1363 or DER). Defaults to `DSASignatureFormat.IeeeP1363FixedFieldConcatenation`. |

**Returns** — A `byte[]` containing the cryptographic digital signature.

#### SignHash overloads

```csharp
byte[] SignHash(Hash hash, DSASignatureFormat format = default);
byte[] SignHash(ReadOnlySpan<byte> hash, DSASignatureFormat format = default);
```

Signs a pre-computed hash value.

| Parameter | Type | Description |
| --- | --- | --- |
| `hash` | `Hash` or `ReadOnlySpan<byte>` | The pre-computed hash to sign. |
| `format` | `DSASignatureFormat` | The digital signature format. Defaults to `DSASignatureFormat.IeeeP1363FixedFieldConcatenation`. |

**Returns** — A `byte[]` containing the cryptographic digital signature.

---

## IEddsaPrivateKey Interface

Defines an EdDSA cryptographic private key, as specified in RFC 8032 (Ed25519, PureEdDSA).

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPrivateKeyDerivable<EddsaPublicKey>`](#iprivatekeyderivablet-interface), [`IPrivateKeyRawImportable<EddsaPrivateKey>`](#iprivatekeyrawimportablet-interface), [`IPrivateKeyPkcs8Importable<EddsaPrivateKey>`](#iprivatekeypkcs8importablet-interface), [`IPrivateKeyPemImportable<EddsaPrivateKey>`](#iprivatekeypemimportablet-interface), [`IPrivateKeyRawExportable`](#iprivatekeyrawexportable-interface), [`IPrivateKeyPkcs8Exportable`](#iprivatekeypkcs8exportable-interface), [`IPrivateKeyPkcs8PemExportable`](#iprivatekeypkcs8pemexportable-interface), `IBinaryConvertible` |

### Definition

```csharp
public interface IEddsaPrivateKey :
    IPrivateKeyDerivable<EddsaPublicKey>,
    IPrivateKeyRawImportable<EddsaPrivateKey>,
    IPrivateKeyPkcs8Importable<EddsaPrivateKey>,
    IPrivateKeyPemImportable<EddsaPrivateKey>,
    IPrivateKeyRawExportable,
    IPrivateKeyPkcs8Exportable,
    IPrivateKeyPkcs8PemExportable,
    IBinaryConvertible
```

### Remarks

EdDSA (Ed25519/PureEdDSA) does not use a separate hash step — the algorithm incorporates hashing internally. Accordingly, `IEddsaPrivateKey.SignData` accepts raw data without an algorithm parameter. The interface also differs from the ECDSA and RSA key interfaces in that it explicitly lists the individual import/export capability interfaces rather than using the composite [`IPrivateKeyImportable<T>`](#iprivatekeyimportablet-interface) and [`IPrivateKeyExportable`](#iprivatekeyexportable-interface), because EdDSA keys omit the algorithm-native raw PEM export format (`IPrivateKeyRawPemExportable`).

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`SignData(ReadOnlySpan<byte>)`](#signdata-overloads-1) | `byte[]` | Signs a span of bytes. |
| [`SignData(ReadOnlySpan<byte>, int, int)`](#signdata-overloads-1) | `byte[]` | Signs a byte-range slice. |
| [`SignData(Stream)`](#signdata-overloads-1) | `byte[]` | Signs a `Stream`. |
| [`SignData(IBinaryConvertible)`](#signdata-overloads-1) | `byte[]` | Signs an `IBinaryConvertible`. |

#### SignData overloads

```csharp
byte[] SignData(ReadOnlySpan<byte> data);
byte[] SignData(ReadOnlySpan<byte> data, int offset, int count);
byte[] SignData(Stream data);
byte[] SignData(IBinaryConvertible data);
```

Signs the specified input data. Ed25519 incorporates its own hash function internally, so no hash-algorithm parameter is required.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` / `Stream` / `IBinaryConvertible` | The input data to sign. |
| `offset` | `int` | *(slice overload)* The offset into the span from which to begin reading. |
| `count` | `int` | *(slice overload)* The number of bytes to read from the span. |

**Returns** — A `byte[]` containing the cryptographic digital signature.

---

## IRsaPrivateKey Interface

Defines an RSA cryptographic private key.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPrivateKeyDerivable<RsaPublicKey>`](#iprivatekeyderivablet-interface), [`IPrivateKeyImportable<RsaPrivateKey>`](#iprivatekeyimportablet-interface), [`IPrivateKeyExportable`](#iprivatekeyexportable-interface), `IBinaryConvertible` |

### Definition

```csharp
public interface IRsaPrivateKey :
    IPrivateKeyDerivable<RsaPublicKey>,
    IPrivateKeyImportable<RsaPrivateKey>,
    IPrivateKeyExportable,
    IBinaryConvertible
```

### Remarks

`IRsaPrivateKey` follows the same `SignData` / `SignHash` pattern as [`IEcdsaPrivateKey`](#iecdsaprivatekey-interface) but always requires an `RSASignaturePadding` argument (PKCS1v15 or PSS) in addition to the hash algorithm. RSA keys accept a `HashAlgorithmName` only (not a `HashAlgorithm` instance), consistent with the .NET RSA API.

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`SignData(ReadOnlySpan<byte>, HashAlgorithmName, RSASignaturePadding)`](#signdata-overloads-2) | `byte[]` | Hashes and signs a span of bytes. |
| [`SignData(ReadOnlySpan<byte>, int, int, HashAlgorithmName, RSASignaturePadding)`](#signdata-overloads-2) | `byte[]` | Hashes and signs a byte-range slice. |
| [`SignData(Stream, HashAlgorithmName, RSASignaturePadding)`](#signdata-overloads-2) | `byte[]` | Hashes and signs a `Stream`. |
| [`SignData(IBinaryConvertible, HashAlgorithmName, RSASignaturePadding)`](#signdata-overloads-2) | `byte[]` | Hashes and signs an `IBinaryConvertible`. |
| [`SignHash(Hash, HashAlgorithmName, RSASignaturePadding)`](#signhash-overloads-1) | `byte[]` | Signs a pre-computed `Hash`. |
| [`SignHash(ReadOnlySpan<byte>, HashAlgorithmName, RSASignaturePadding)`](#signhash-overloads-1) | `byte[]` | Signs a pre-computed hash supplied as a raw span. |

#### SignData overloads

```csharp
byte[] SignData(ReadOnlySpan<byte> data, HashAlgorithmName algorithm, RSASignaturePadding padding);
byte[] SignData(ReadOnlySpan<byte> data, int offset, int count, HashAlgorithmName algorithm, RSASignaturePadding padding);
byte[] SignData(Stream data, HashAlgorithmName algorithm, RSASignaturePadding padding);
byte[] SignData(IBinaryConvertible data, HashAlgorithmName algorithm, RSASignaturePadding padding);
```

Hashes the specified input data and signs the resulting hash.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` / `Stream` / `IBinaryConvertible` | The input data to hash and sign. |
| `offset` | `int` | *(slice overload)* The offset into the span from which to begin reading. |
| `count` | `int` | *(slice overload)* The number of bytes to read from the span. |
| `algorithm` | `HashAlgorithmName` | The hash algorithm used to hash the input data. |
| `padding` | `RSASignaturePadding` | The RSA signature padding mode (e.g. `RSASignaturePadding.Pkcs1` or `RSASignaturePadding.Pss`). |

**Returns** — A `byte[]` containing the cryptographic digital signature.

#### SignHash overloads

```csharp
byte[] SignHash(Hash hash, HashAlgorithmName algorithm, RSASignaturePadding padding);
byte[] SignHash(ReadOnlySpan<byte> hash, HashAlgorithmName algorithm, RSASignaturePadding padding);
```

Signs a pre-computed hash value.

| Parameter | Type | Description |
| --- | --- | --- |
| `hash` | `Hash` or `ReadOnlySpan<byte>` | The pre-computed hash to sign. |
| `algorithm` | `HashAlgorithmName` | The hash algorithm that was used to produce the hash. |
| `padding` | `RSASignaturePadding` | The RSA signature padding mode. |

**Returns** — A `byte[]` containing the cryptographic digital signature.

---

## IPrivateKeyDerivable&lt;T&gt; Interface

Defines a cryptographic private key that can export its associated public key component.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

### Definition

```csharp
public interface IPrivateKeyDerivable<out T> where T : PublicKey
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of `PublicKey` that `GetPublicKey()` returns. Declared covariant (`out T`). Must derive from `PublicKey`. |

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`GetPublicKey()`](#getpublickey) | `T` | Gets the public key component from the current private key. |

#### GetPublicKey()

```csharp
T GetPublicKey();
```

Gets the cryptographic public key component from the current cryptographic private key.

**Returns** — The public key component of type `T` derived from this private key.

---

## IPrivateKeyExportable Interface

Defines a cryptographic private key that can be exported in raw binary, raw RFC 7468 PEM, PKCS #8 binary, and PKCS #8 RFC 7468 PEM forms.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPrivateKeyRawExportable`](#iprivatekeyrawexportable-interface), [`IPrivateKeyRawPemExportable`](#iprivatekeyrawpemexportable-interface), [`IPrivateKeyPkcs8Exportable`](#iprivatekeypkcs8exportable-interface), [`IPrivateKeyPkcs8PemExportable`](#iprivatekeypkcs8pemexportable-interface) |

### Definition

```csharp
public interface IPrivateKeyExportable :
    IPrivateKeyRawExportable,
    IPrivateKeyRawPemExportable,
    IPrivateKeyPkcs8Exportable,
    IPrivateKeyPkcs8PemExportable;
```

### Remarks

`IPrivateKeyExportable` is a convenience composition interface. It declares no members of its own; implementing it is equivalent to implementing all four constituent export interfaces. A type that implements `IPrivateKeyExportable` can export its key material as raw bytes (`Export`), algorithm-native PEM (`ExportPem`), PKCS #8 DER (`ExportPkcs8`), and PKCS #8 PEM (`ExportPkcs8Pem`), with optional password-based encryption where applicable.

---

## IPrivateKeyImportable&lt;T&gt; Interface

Defines a cryptographic private key that can be imported from raw binary, PKCS #8 binary, and RFC 7468 PEM-encoded data.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPrivateKeyRawImportable<T>`](#iprivatekeyrawimportablet-interface), [`IPrivateKeyPkcs8Importable<T>`](#iprivatekeypkcs8importablet-interface), [`IPrivateKeyPemImportable<T>`](#iprivatekeypemimportablet-interface) |

### Definition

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

### Remarks

`IPrivateKeyImportable<T>` is a convenience composition interface. It declares no members of its own; implementing it is equivalent to implementing the three constituent import interfaces. All import members are declared `static abstract` and are called on the concrete type.

---

## IPrivateKeyPemImportable&lt;T&gt; Interface

Defines a cryptographic private key that can be imported from RFC 7468 PEM-encoded data.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

### Definition

```csharp
public interface IPrivateKeyPemImportable<out T> where T : PrivateKey
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of `PrivateKey` returned by the static import members. Declared covariant (`out T`). Must derive from `PrivateKey`. |

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`ImportPem(ReadOnlySpan<char>)`](#importpem-overloads) | `T` | Imports from unencrypted RFC 7468 PEM-encoded text. |
| [`ImportPem(ReadOnlySpan<char>, ReadOnlySpan<char>)`](#importpem-overloads) | `T` | Imports from encrypted PEM using a char-based password. |
| [`ImportPem(ReadOnlySpan<char>, ReadOnlySpan<byte>)`](#importpem-overloads) | `T` | Imports from encrypted PEM using a byte-based password. |

#### ImportPem overloads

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

---

## IPrivateKeyPkcs8Exportable Interface

Defines a cryptographic private key that can be exported in PKCS #8 binary form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

### Definition

```csharp
public interface IPrivateKeyPkcs8Exportable
{
    byte[] ExportPkcs8();
    byte[] ExportPkcs8(ReadOnlySpan<char> password, PbeParameters parameters);
    byte[] ExportPkcs8(ReadOnlySpan<byte> password, PbeParameters parameters);
}
```

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`ExportPkcs8()`](#exportpkcs8-overloads) | `byte[]` | Exports the key in PKCS #8 DER format. |
| [`ExportPkcs8(ReadOnlySpan<char>, PbeParameters)`](#exportpkcs8-overloads) | `byte[]` | Exports the key in encrypted PKCS #8 DER format using a char-based password. |
| [`ExportPkcs8(ReadOnlySpan<byte>, PbeParameters)`](#exportpkcs8-overloads) | `byte[]` | Exports the key in encrypted PKCS #8 DER format using a byte-based password. |

#### ExportPkcs8 overloads

```csharp
byte[] ExportPkcs8();
byte[] ExportPkcs8(ReadOnlySpan<char> password, PbeParameters parameters);
byte[] ExportPkcs8(ReadOnlySpan<byte> password, PbeParameters parameters);
```

Exports the cryptographic private key data in PKCS #8 format.

| Parameter | Type | Description |
| --- | --- | --- |
| `password` | `ReadOnlySpan<char>` or `ReadOnlySpan<byte>` | *(encrypted overloads)* The password used to encrypt the exported key. |
| `parameters` | `PbeParameters` | *(encrypted overloads)* The password-based encryption parameters (algorithm and iteration count). |

**Returns** — A `byte[]` containing the key in PKCS #8 (or encrypted PKCS #8) DER format.

---

## IPrivateKeyPkcs8Importable&lt;T&gt; Interface

Defines a cryptographic private key that can be imported from PKCS #8 binary form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

### Definition

```csharp
public interface IPrivateKeyPkcs8Importable<out T> where T : PrivateKey
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of `PrivateKey` returned by the static import members. Declared covariant (`out T`). Must derive from `PrivateKey`. |

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`ImportPkcs8(ReadOnlySpan<byte>)`](#importpkcs8-overloads) | `T` | Imports unencrypted PKCS #8 from a span. |
| [`ImportPkcs8(ReadOnlySpan<byte>, out int)`](#importpkcs8-overloads) | `T` | Imports unencrypted PKCS #8 from a span; reports bytes read. |
| [`ImportPkcs8(ReadOnlySpan<byte>, ReadOnlySpan<char>)`](#importpkcs8-overloads) | `T` | Imports encrypted PKCS #8 from a span using a char-based password. |
| [`ImportPkcs8(ReadOnlySpan<byte>, ReadOnlySpan<char>, out int)`](#importpkcs8-overloads) | `T` | Imports encrypted PKCS #8 from a span using a char-based password; reports bytes read. |
| [`ImportPkcs8(ReadOnlySpan<byte>, ReadOnlySpan<byte>)`](#importpkcs8-overloads) | `T` | Imports encrypted PKCS #8 from a span using a byte-based password. |
| [`ImportPkcs8(ReadOnlySpan<byte>, ReadOnlySpan<byte>, out int)`](#importpkcs8-overloads) | `T` | Imports encrypted PKCS #8 from a span using a byte-based password; reports bytes read. |
| [`ImportPkcs8(IBinaryConvertible)`](#importpkcs8-overloads) | `T` | Imports unencrypted PKCS #8 from an `IBinaryConvertible`. |
| [`ImportPkcs8(IBinaryConvertible, out int)`](#importpkcs8-overloads) | `T` | Imports unencrypted PKCS #8 from an `IBinaryConvertible`; reports bytes read. |
| [`ImportPkcs8(IBinaryConvertible, ReadOnlySpan<char>)`](#importpkcs8-overloads) | `T` | Imports encrypted PKCS #8 from an `IBinaryConvertible` using a char-based password. |
| [`ImportPkcs8(IBinaryConvertible, ReadOnlySpan<char>, out int)`](#importpkcs8-overloads) | `T` | Imports encrypted PKCS #8 from an `IBinaryConvertible` using a char-based password; reports bytes read. |
| [`ImportPkcs8(IBinaryConvertible, ReadOnlySpan<byte>)`](#importpkcs8-overloads) | `T` | Imports encrypted PKCS #8 from an `IBinaryConvertible` using a byte-based password. |
| [`ImportPkcs8(IBinaryConvertible, ReadOnlySpan<byte>, out int)`](#importpkcs8-overloads) | `T` | Imports encrypted PKCS #8 from an `IBinaryConvertible` using a byte-based password; reports bytes read. |

#### ImportPkcs8 overloads

```csharp
public static abstract T ImportPkcs8(ReadOnlySpan<byte> data);
public static abstract T ImportPkcs8(ReadOnlySpan<byte> data, out int bytesRead);
public static abstract T ImportPkcs8(ReadOnlySpan<byte> data, ReadOnlySpan<char> password);
public static abstract T ImportPkcs8(ReadOnlySpan<byte> data, ReadOnlySpan<char> password, out int bytesRead);
public static abstract T ImportPkcs8(ReadOnlySpan<byte> data, ReadOnlySpan<byte> password);
public static abstract T ImportPkcs8(ReadOnlySpan<byte> data, ReadOnlySpan<byte> password, out int bytesRead);
public static abstract T ImportPkcs8(IBinaryConvertible data);
public static abstract T ImportPkcs8(IBinaryConvertible data, out int bytesRead);
public static abstract T ImportPkcs8(IBinaryConvertible data, ReadOnlySpan<char> password);
public static abstract T ImportPkcs8(IBinaryConvertible data, ReadOnlySpan<char> password, out int bytesRead);
public static abstract T ImportPkcs8(IBinaryConvertible data, ReadOnlySpan<byte> password);
public static abstract T ImportPkcs8(IBinaryConvertible data, ReadOnlySpan<byte> password, out int bytesRead);
```

Imports a cryptographic private key from PKCS #8 DER-encoded data.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` or `IBinaryConvertible` | The PKCS #8 DER-encoded key data to import. |
| `password` | `ReadOnlySpan<char>` or `ReadOnlySpan<byte>` | *(encrypted overloads)* The password required for password-based decryption. |
| `bytesRead` | `out int` | *(bytesRead overloads)* Receives the number of bytes consumed from `data`. |

**Returns** — A new `T` instance containing the imported private key.

---

## IPrivateKeyPkcs8PemExportable Interface

Defines a cryptographic private key that can be exported in PKCS #8 RFC 7468 PEM form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

### Definition

```csharp
public interface IPrivateKeyPkcs8PemExportable
{
    string ExportPkcs8Pem();
    string ExportPkcs8Pem(ReadOnlySpan<char> password, PbeParameters parameters);
    string ExportPkcs8Pem(ReadOnlySpan<byte> password, PbeParameters parameters);
}
```

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`ExportPkcs8Pem()`](#exportpkcs8pem-overloads) | `string` | Exports the key in PKCS #8 RFC 7468 PEM format. |
| [`ExportPkcs8Pem(ReadOnlySpan<char>, PbeParameters)`](#exportpkcs8pem-overloads) | `string` | Exports the key in encrypted PKCS #8 RFC 7468 PEM format using a char-based password. |
| [`ExportPkcs8Pem(ReadOnlySpan<byte>, PbeParameters)`](#exportpkcs8pem-overloads) | `string` | Exports the key in encrypted PKCS #8 RFC 7468 PEM format using a byte-based password. |

#### ExportPkcs8Pem overloads

```csharp
string ExportPkcs8Pem();
string ExportPkcs8Pem(ReadOnlySpan<char> password, PbeParameters parameters);
string ExportPkcs8Pem(ReadOnlySpan<byte> password, PbeParameters parameters);
```

Exports the cryptographic private key data in PKCS #8 RFC 7468 PEM format. Unencrypted output uses the `PRIVATE KEY` PEM label; encrypted output uses `ENCRYPTED PRIVATE KEY`.

| Parameter | Type | Description |
| --- | --- | --- |
| `password` | `ReadOnlySpan<char>` or `ReadOnlySpan<byte>` | *(encrypted overloads)* The password used to encrypt the exported key. |
| `parameters` | `PbeParameters` | *(encrypted overloads)* The password-based encryption parameters. |

**Returns** — A `string` containing the PEM-encoded PKCS #8 private key.

---

## IPrivateKeyRawExportable Interface

Defines a cryptographic private key that can be exported in its raw binary form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

### Definition

```csharp
public interface IPrivateKeyRawExportable
{
    byte[] Export();
}
```

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`Export()`](#export) | `byte[]` | Exports the raw private key bytes. |

#### Export()

```csharp
byte[] Export();
```

Exports the cryptographic private key data in its raw binary form.

**Returns** — A `byte[]` containing the raw private key data.

---

## IPrivateKeyRawImportable&lt;T&gt; Interface

Defines a cryptographic private key that can be imported from its raw binary form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

### Definition

```csharp
public interface IPrivateKeyRawImportable<out T> where T : PrivateKey
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of `PrivateKey` returned by the static import members. Declared covariant (`out T`). Must derive from `PrivateKey`. |

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`Import(ReadOnlySpan<byte>)`](#import-overloads) | `T` | Imports raw key bytes from a span. |
| [`Import(ReadOnlySpan<byte>, out int)`](#import-overloads) | `T` | Imports raw key bytes from a span; reports bytes read. |
| [`Import(IBinaryConvertible)`](#import-overloads) | `T` | Imports raw key bytes from an `IBinaryConvertible`. |
| [`Import(IBinaryConvertible, out int)`](#import-overloads) | `T` | Imports raw key bytes from an `IBinaryConvertible`; reports bytes read. |

#### Import overloads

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

---

## IPrivateKeyRawPemExportable Interface

Defines a cryptographic private key that can be exported in its algorithm-native RFC 7468 PEM form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

### Definition

```csharp
public interface IPrivateKeyRawPemExportable
{
    string ExportPem();
}
```

### Remarks

This interface produces algorithm-native PEM, for example `EC PRIVATE KEY` (SEC1) for ECDSA keys, or `RSA PRIVATE KEY` (PKCS #1) for RSA keys. For a format-neutral PKCS #8 PEM (`PRIVATE KEY`), use [`IPrivateKeyPkcs8PemExportable`](#iprivatekeypkcs8pemexportable-interface).

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`ExportPem()`](#exportpem) | `string` | Exports the key in algorithm-native RFC 7468 PEM format. |

#### ExportPem()

```csharp
string ExportPem();
```

Exports the cryptographic private key data in its algorithm-native RFC 7468 PEM format.

**Returns** — A `string` containing the RFC 7468 PEM-encoded private key.

---

## See Also

- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography.PrivateKey](OnixLabs.Security.Cryptography.PrivateKey)
- [Public Key Interfaces](OnixLabs.Security.Cryptography.PublicKeyInterfaces)
- [Cryptographic Abstractions](OnixLabs.Security.Cryptography.CryptoAbstractions)
- [Value semantics](OnixLabs.Core.ValueSemantics)
- [Binary conversion](OnixLabs.Core.BinaryConvertible)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
