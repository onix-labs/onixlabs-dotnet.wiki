# Public Key Interfaces

A layered set of interfaces that define the capabilities of cryptographic public keys: algorithm-specific signature verification, and serialization round-trips via raw bytes and RFC 7468 PEM encoding.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

## Remarks

The public-key interface hierarchy mirrors its private-key counterpart and is organized in two orthogonal layers.

**Algorithm interfaces** — [`IEcdhPublicKey`](#iecdhpublickey-interface), [`IEcdsaPublicKey`](#iecdsapublickey-interface), [`IEddsaPublicKey`](#ieddsapublickey-interface), and [`IRsaPublicKey`](#irsapublickey-interface) — describe what a public key *does*. ECDH public keys participate in key-agreement (via [`IEcdhPrivateKey.DeriveSharedSecret`](OnixLabs.Security.Cryptography.PrivateKeyInterfaces#derivesharedsecretiecdhpublickey)); ECDSA, EdDSA, and RSA public keys verify that data or a hash was produced by the corresponding private key. Each algorithm interface also composes the appropriate import/export capability interfaces.

**Capability interfaces** — the `IPublicKey*` group — describe how a public key *serializes and deserializes*:

| Interface | Capability |
| --- | --- |
| [`IPublicKeyExportable`](#ipublickeyexportable-interface) | Composes raw binary export and RFC 7468 PEM export. |
| [`IPublicKeyImportable<T>`](#ipublickeyimportablet-interface) | Composes raw binary import and RFC 7468 PEM import. |
| [`IPublicKeyRawExportable`](#ipublickeyrawexportable-interface) | Exports raw binary. |
| [`IPublicKeyRawImportable<T>`](#ipublickeyrawimportablet-interface) | Imports raw binary. |
| [`IPublicKeyPemExportable`](#ipublickeypemexportable-interface) | Exports RFC 7468 PEM. |
| [`IPublicKeyPemImportable<T>`](#ipublickeypemimportablet-interface) | Imports from RFC 7468 PEM. |

Public keys have a simpler export surface than private keys — there are no encrypted forms and no algorithm-native vs. PKCS #8 distinction beyond what is captured in the PEM label. Static import members (`Import`, `ImportPem`) are `static abstract`; instance export members (`Export`, `ExportPem`) are ordinary interface members.

---

## IEcdhPublicKey Interface

Defines an EC Diffie-Hellman cryptographic public key.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPublicKeyImportable<EcdhPublicKey>`](#ipublickeyimportablet-interface), [`IPublicKeyExportable`](#ipublickeyexportable-interface), `IBinaryConvertible` |

### Definition

```csharp
public interface IEcdhPublicKey :
    IPublicKeyImportable<EcdhPublicKey>,
    IPublicKeyExportable,
    IBinaryConvertible;
```

### Remarks

`IEcdhPublicKey` is a marker composition: it declares no members beyond those inherited from its base interfaces. An ECDH public key's role is to be exchanged with a peer and passed to [`IEcdhPrivateKey.DeriveSharedSecret`](OnixLabs.Security.Cryptography.PrivateKeyInterfaces#derivesharedsecretiecdhpublickey) on the private-key side. The interface therefore inherits full import/export capability but exposes no verification operations.

---

## IEcdsaPublicKey Interface

Defines an ECDSA cryptographic public key.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPublicKeyImportable<EcdsaPublicKey>`](#ipublickeyimportablet-interface), [`IPublicKeyExportable`](#ipublickeyexportable-interface), `IBinaryConvertible` |

### Definition

```csharp
public interface IEcdsaPublicKey :
    IPublicKeyImportable<EcdsaPublicKey>,
    IPublicKeyExportable,
    IBinaryConvertible
```

### Remarks

`IEcdsaPublicKey` provides two families of verification operation:

- `IsDataValid` — returns `true` or `false` without throwing.
- `VerifyData` — throws if the signature is invalid (useful for fail-fast paths).

Both families operate on data (hashing before verifying) or on a pre-computed hash (`IsHashValid` / `VerifyHash`). Data overloads accept raw bytes, byte-range slices, `Stream`, and `IBinaryConvertible`. Signature overloads accept either a raw `ReadOnlySpan<byte>` or a `DigitalSignature` value. Hash-algorithm overloads accept either a `HashAlgorithm` instance or a `HashAlgorithmName`. All overloads accept an optional `DSASignatureFormat`.

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`IsDataValid(ReadOnlySpan<byte>, ReadOnlySpan<byte>, HashAlgorithm, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if a span of data was signed with the given signature (HashAlgorithm). |
| [`IsDataValid(ReadOnlySpan<byte>, ReadOnlySpan<byte>, int, int, HashAlgorithm, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if a byte-range slice was signed with the given signature (HashAlgorithm). |
| [`IsDataValid(ReadOnlySpan<byte>, Stream, HashAlgorithm, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if a stream was signed with the given signature (HashAlgorithm). |
| [`IsDataValid(ReadOnlySpan<byte>, IBinaryConvertible, HashAlgorithm, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if an IBinaryConvertible was signed with the given signature (HashAlgorithm). |
| [`IsDataValid(ReadOnlySpan<byte>, ReadOnlySpan<byte>, HashAlgorithmName, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if a span of data was signed with the given signature (HashAlgorithmName). |
| [`IsDataValid(ReadOnlySpan<byte>, ReadOnlySpan<byte>, int, int, HashAlgorithmName, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if a byte-range slice was signed with the given signature (HashAlgorithmName). |
| [`IsDataValid(ReadOnlySpan<byte>, Stream, HashAlgorithmName, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if a stream was signed with the given signature (HashAlgorithmName). |
| [`IsDataValid(ReadOnlySpan<byte>, IBinaryConvertible, HashAlgorithmName, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if an IBinaryConvertible was signed with the given signature (HashAlgorithmName). |
| [`IsDataValid(DigitalSignature, ReadOnlySpan<byte>, HashAlgorithm, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if a span was signed with a DigitalSignature (HashAlgorithm). |
| [`IsDataValid(DigitalSignature, ReadOnlySpan<byte>, int, int, HashAlgorithm, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if a byte-range slice was signed with a DigitalSignature (HashAlgorithm). |
| [`IsDataValid(DigitalSignature, Stream, HashAlgorithm, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if a stream was signed with a DigitalSignature (HashAlgorithm). |
| [`IsDataValid(DigitalSignature, IBinaryConvertible, HashAlgorithm, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if an IBinaryConvertible was signed with a DigitalSignature (HashAlgorithm). |
| [`IsDataValid(DigitalSignature, ReadOnlySpan<byte>, HashAlgorithmName, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if a span was signed with a DigitalSignature (HashAlgorithmName). |
| [`IsDataValid(DigitalSignature, ReadOnlySpan<byte>, int, int, HashAlgorithmName, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if a byte-range slice was signed with a DigitalSignature (HashAlgorithmName). |
| [`IsDataValid(DigitalSignature, Stream, HashAlgorithmName, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if a stream was signed with a DigitalSignature (HashAlgorithmName). |
| [`IsDataValid(DigitalSignature, IBinaryConvertible, HashAlgorithmName, DSASignatureFormat)`](#isdatavalid-overloads) | `bool` | Checks if an IBinaryConvertible was signed with a DigitalSignature (HashAlgorithmName). |
| [`IsHashValid(ReadOnlySpan<byte>, Hash, DSASignatureFormat)`](#ishashvalid-overloads) | `bool` | Checks if a Hash was signed with the given raw signature. |
| [`IsHashValid(ReadOnlySpan<byte>, ReadOnlySpan<byte>, DSASignatureFormat)`](#ishashvalid-overloads) | `bool` | Checks if a raw hash span was signed with the given raw signature. |
| [`IsHashValid(DigitalSignature, Hash, DSASignatureFormat)`](#ishashvalid-overloads) | `bool` | Checks if a Hash was signed with a DigitalSignature. |
| [`IsHashValid(DigitalSignature, ReadOnlySpan<byte>, DSASignatureFormat)`](#ishashvalid-overloads) | `bool` | Checks if a raw hash span was signed with a DigitalSignature. |
| [`VerifyData(ReadOnlySpan<byte>, ReadOnlySpan<byte>, HashAlgorithm, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies a span of data (HashAlgorithm); throws on failure. |
| [`VerifyData(ReadOnlySpan<byte>, ReadOnlySpan<byte>, int, int, HashAlgorithm, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies a byte-range slice (HashAlgorithm); throws on failure. |
| [`VerifyData(ReadOnlySpan<byte>, Stream, HashAlgorithm, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies a stream (HashAlgorithm); throws on failure. |
| [`VerifyData(ReadOnlySpan<byte>, IBinaryConvertible, HashAlgorithm, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies an IBinaryConvertible (HashAlgorithm); throws on failure. |
| [`VerifyData(ReadOnlySpan<byte>, ReadOnlySpan<byte>, HashAlgorithmName, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies a span of data (HashAlgorithmName); throws on failure. |
| [`VerifyData(ReadOnlySpan<byte>, ReadOnlySpan<byte>, int, int, HashAlgorithmName, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies a byte-range slice (HashAlgorithmName); throws on failure. |
| [`VerifyData(ReadOnlySpan<byte>, Stream, HashAlgorithmName, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies a stream (HashAlgorithmName); throws on failure. |
| [`VerifyData(ReadOnlySpan<byte>, IBinaryConvertible, HashAlgorithmName, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies an IBinaryConvertible (HashAlgorithmName); throws on failure. |
| [`VerifyData(DigitalSignature, ReadOnlySpan<byte>, HashAlgorithm, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies a span using a DigitalSignature (HashAlgorithm); throws on failure. |
| [`VerifyData(DigitalSignature, ReadOnlySpan<byte>, int, int, HashAlgorithm, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies a byte-range slice using a DigitalSignature (HashAlgorithm); throws on failure. |
| [`VerifyData(DigitalSignature, Stream, HashAlgorithm, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies a stream using a DigitalSignature (HashAlgorithm); throws on failure. |
| [`VerifyData(DigitalSignature, IBinaryConvertible, HashAlgorithm, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies an IBinaryConvertible using a DigitalSignature (HashAlgorithm); throws on failure. |
| [`VerifyData(DigitalSignature, ReadOnlySpan<byte>, HashAlgorithmName, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies a span using a DigitalSignature (HashAlgorithmName); throws on failure. |
| [`VerifyData(DigitalSignature, ReadOnlySpan<byte>, int, int, HashAlgorithmName, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies a byte-range slice using a DigitalSignature (HashAlgorithmName); throws on failure. |
| [`VerifyData(DigitalSignature, Stream, HashAlgorithmName, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies a stream using a DigitalSignature (HashAlgorithmName); throws on failure. |
| [`VerifyData(DigitalSignature, IBinaryConvertible, HashAlgorithmName, DSASignatureFormat)`](#verifydata-overloads) | `void` | Verifies an IBinaryConvertible using a DigitalSignature (HashAlgorithmName); throws on failure. |
| [`VerifyHash(ReadOnlySpan<byte>, Hash, DSASignatureFormat)`](#verifyhash-overloads) | `void` | Verifies a Hash with a raw signature; throws on failure. |
| [`VerifyHash(ReadOnlySpan<byte>, ReadOnlySpan<byte>, DSASignatureFormat)`](#verifyhash-overloads) | `void` | Verifies a raw hash span with a raw signature; throws on failure. |
| [`VerifyHash(DigitalSignature, Hash, DSASignatureFormat)`](#verifyhash-overloads) | `void` | Verifies a Hash with a DigitalSignature; throws on failure. |
| [`VerifyHash(DigitalSignature, ReadOnlySpan<byte>, DSASignatureFormat)`](#verifyhash-overloads) | `void` | Verifies a raw hash span with a DigitalSignature; throws on failure. |

#### IsDataValid overloads

```csharp
bool IsDataValid(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data, HashAlgorithm algorithm, DSASignatureFormat format = default);
bool IsDataValid(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data, int offset, int count, HashAlgorithm algorithm, DSASignatureFormat format = default);
bool IsDataValid(ReadOnlySpan<byte> signature, Stream data, HashAlgorithm algorithm, DSASignatureFormat format = default);
bool IsDataValid(ReadOnlySpan<byte> signature, IBinaryConvertible data, HashAlgorithm algorithm, DSASignatureFormat format = default);
bool IsDataValid(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
bool IsDataValid(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data, int offset, int count, HashAlgorithmName algorithm, DSASignatureFormat format = default);
bool IsDataValid(ReadOnlySpan<byte> signature, Stream data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
bool IsDataValid(ReadOnlySpan<byte> signature, IBinaryConvertible data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
bool IsDataValid(DigitalSignature signature, ReadOnlySpan<byte> data, HashAlgorithm algorithm, DSASignatureFormat format = default);
bool IsDataValid(DigitalSignature signature, ReadOnlySpan<byte> data, int offset, int count, HashAlgorithm algorithm, DSASignatureFormat format = default);
bool IsDataValid(DigitalSignature signature, Stream data, HashAlgorithm algorithm, DSASignatureFormat format = default);
bool IsDataValid(DigitalSignature signature, IBinaryConvertible data, HashAlgorithm algorithm, DSASignatureFormat format = default);
bool IsDataValid(DigitalSignature signature, ReadOnlySpan<byte> data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
bool IsDataValid(DigitalSignature signature, ReadOnlySpan<byte> data, int offset, int count, HashAlgorithmName algorithm, DSASignatureFormat format = default);
bool IsDataValid(DigitalSignature signature, Stream data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
bool IsDataValid(DigitalSignature signature, IBinaryConvertible data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
```

Determines whether the specified data was signed by the ECDSA private key corresponding to this public key, and that the signed data matches the provided signature.

| Parameter | Type | Description |
| --- | --- | --- |
| `signature` | `ReadOnlySpan<byte>` or `DigitalSignature` | The signature to validate. |
| `data` | `ReadOnlySpan<byte>` / `Stream` / `IBinaryConvertible` | The unsigned data to validate. |
| `offset` | `int` | *(slice overloads)* The offset into the span from which to begin reading. |
| `count` | `int` | *(slice overloads)* The number of bytes to read from the span. |
| `algorithm` | `HashAlgorithm` or `HashAlgorithmName` | The hash algorithm used when signing. |
| `format` | `DSASignatureFormat` | The digital signature format (IEEE P1363 or DER). Defaults to `DSASignatureFormat.IeeeP1363FixedFieldConcatenation`. |

**Returns** — `true` if the signature is valid for the supplied data; otherwise `false`.

#### IsHashValid overloads

```csharp
bool IsHashValid(ReadOnlySpan<byte> signature, Hash hash, DSASignatureFormat format = default);
bool IsHashValid(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> hash, DSASignatureFormat format = default);
bool IsHashValid(DigitalSignature signature, Hash hash, DSASignatureFormat format = default);
bool IsHashValid(DigitalSignature signature, ReadOnlySpan<byte> hash, DSASignatureFormat format = default);
```

Determines whether the specified pre-computed hash was signed by the ECDSA private key corresponding to this public key, and that the hash matches the provided signature.

| Parameter | Type | Description |
| --- | --- | --- |
| `signature` | `ReadOnlySpan<byte>` or `DigitalSignature` | The signature to validate. |
| `hash` | `Hash` or `ReadOnlySpan<byte>` | The pre-computed hash to validate. |
| `format` | `DSASignatureFormat` | The digital signature format. Defaults to `DSASignatureFormat.IeeeP1363FixedFieldConcatenation`. |

**Returns** — `true` if the signature is valid for the supplied hash; otherwise `false`.

#### VerifyData overloads

```csharp
void VerifyData(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data, HashAlgorithm algorithm, DSASignatureFormat format = default);
void VerifyData(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data, int offset, int count, HashAlgorithm algorithm, DSASignatureFormat format = default);
void VerifyData(ReadOnlySpan<byte> signature, Stream data, HashAlgorithm algorithm, DSASignatureFormat format = default);
void VerifyData(ReadOnlySpan<byte> signature, IBinaryConvertible data, HashAlgorithm algorithm, DSASignatureFormat format = default);
void VerifyData(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
void VerifyData(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data, int offset, int count, HashAlgorithmName algorithm, DSASignatureFormat format = default);
void VerifyData(ReadOnlySpan<byte> signature, Stream data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
void VerifyData(ReadOnlySpan<byte> signature, IBinaryConvertible data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
void VerifyData(DigitalSignature signature, ReadOnlySpan<byte> data, HashAlgorithm algorithm, DSASignatureFormat format = default);
void VerifyData(DigitalSignature signature, ReadOnlySpan<byte> data, int offset, int count, HashAlgorithm algorithm, DSASignatureFormat format = default);
void VerifyData(DigitalSignature signature, Stream data, HashAlgorithm algorithm, DSASignatureFormat format = default);
void VerifyData(DigitalSignature signature, IBinaryConvertible data, HashAlgorithm algorithm, DSASignatureFormat format = default);
void VerifyData(DigitalSignature signature, ReadOnlySpan<byte> data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
void VerifyData(DigitalSignature signature, ReadOnlySpan<byte> data, int offset, int count, HashAlgorithmName algorithm, DSASignatureFormat format = default);
void VerifyData(DigitalSignature signature, Stream data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
void VerifyData(DigitalSignature signature, IBinaryConvertible data, HashAlgorithmName algorithm, DSASignatureFormat format = default);
```

Verifies that the specified data was signed by the ECDSA private key corresponding to this public key. Throws if verification fails.

Parameters match those of the [`IsDataValid` overloads](#isdatavalid-overloads) above.

**Exceptions** — Throws (implementation-defined, typically `CryptographicException`) if the signature is not valid for the supplied data and key.

#### VerifyHash overloads

```csharp
void VerifyHash(ReadOnlySpan<byte> signature, Hash hash, DSASignatureFormat format = default);
void VerifyHash(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> hash, DSASignatureFormat format = default);
void VerifyHash(DigitalSignature signature, Hash hash, DSASignatureFormat format = default);
void VerifyHash(DigitalSignature signature, ReadOnlySpan<byte> hash, DSASignatureFormat format = default);
```

Verifies that the specified pre-computed hash was signed by the ECDSA private key corresponding to this public key. Throws if verification fails.

Parameters match those of the [`IsHashValid` overloads](#ishashvalid-overloads) above.

**Exceptions** — Throws (implementation-defined, typically `CryptographicException`) if the signature is not valid for the supplied hash and key.

---

## IEddsaPublicKey Interface

Defines an EdDSA cryptographic public key, as specified in RFC 8032 (Ed25519, PureEdDSA).

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPublicKeyImportable<EddsaPublicKey>`](#ipublickeyimportablet-interface), [`IPublicKeyExportable`](#ipublickeyexportable-interface), `IBinaryConvertible` |

### Definition

```csharp
public interface IEddsaPublicKey :
    IPublicKeyImportable<EddsaPublicKey>,
    IPublicKeyExportable,
    IBinaryConvertible
```

### Remarks

`IEddsaPublicKey` follows the same `IsDataValid` / `VerifyData` pattern as [`IEcdsaPublicKey`](#iecdsapublickey-interface) but omits the `HashAlgorithm`/`HashAlgorithmName` and `DSASignatureFormat` parameters — Ed25519 incorporates its own hash function and produces a fixed-format signature. There is no `IsHashValid` / `VerifyHash` family because EdDSA does not expose an intermediate hash step.

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`IsDataValid(ReadOnlySpan<byte>, ReadOnlySpan<byte>)`](#isdatavalid-overloads-1) | `bool` | Checks if a span was signed with the given raw signature. |
| [`IsDataValid(ReadOnlySpan<byte>, ReadOnlySpan<byte>, int, int)`](#isdatavalid-overloads-1) | `bool` | Checks if a byte-range slice was signed with the given raw signature. |
| [`IsDataValid(ReadOnlySpan<byte>, Stream)`](#isdatavalid-overloads-1) | `bool` | Checks if a stream was signed with the given raw signature. |
| [`IsDataValid(ReadOnlySpan<byte>, IBinaryConvertible)`](#isdatavalid-overloads-1) | `bool` | Checks if an IBinaryConvertible was signed with the given raw signature. |
| [`IsDataValid(DigitalSignature, ReadOnlySpan<byte>)`](#isdatavalid-overloads-1) | `bool` | Checks if a span was signed with a DigitalSignature. |
| [`IsDataValid(DigitalSignature, ReadOnlySpan<byte>, int, int)`](#isdatavalid-overloads-1) | `bool` | Checks if a byte-range slice was signed with a DigitalSignature. |
| [`IsDataValid(DigitalSignature, Stream)`](#isdatavalid-overloads-1) | `bool` | Checks if a stream was signed with a DigitalSignature. |
| [`IsDataValid(DigitalSignature, IBinaryConvertible)`](#isdatavalid-overloads-1) | `bool` | Checks if an IBinaryConvertible was signed with a DigitalSignature. |
| [`VerifyData(ReadOnlySpan<byte>, ReadOnlySpan<byte>)`](#verifydata-overloads-1) | `void` | Verifies a span with a raw signature; throws on failure. |
| [`VerifyData(ReadOnlySpan<byte>, ReadOnlySpan<byte>, int, int)`](#verifydata-overloads-1) | `void` | Verifies a byte-range slice with a raw signature; throws on failure. |
| [`VerifyData(ReadOnlySpan<byte>, Stream)`](#verifydata-overloads-1) | `void` | Verifies a stream with a raw signature; throws on failure. |
| [`VerifyData(ReadOnlySpan<byte>, IBinaryConvertible)`](#verifydata-overloads-1) | `void` | Verifies an IBinaryConvertible with a raw signature; throws on failure. |
| [`VerifyData(DigitalSignature, ReadOnlySpan<byte>)`](#verifydata-overloads-1) | `void` | Verifies a span with a DigitalSignature; throws on failure. |
| [`VerifyData(DigitalSignature, ReadOnlySpan<byte>, int, int)`](#verifydata-overloads-1) | `void` | Verifies a byte-range slice with a DigitalSignature; throws on failure. |
| [`VerifyData(DigitalSignature, Stream)`](#verifydata-overloads-1) | `void` | Verifies a stream with a DigitalSignature; throws on failure. |
| [`VerifyData(DigitalSignature, IBinaryConvertible)`](#verifydata-overloads-1) | `void` | Verifies an IBinaryConvertible with a DigitalSignature; throws on failure. |

#### IsDataValid overloads

```csharp
bool IsDataValid(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data);
bool IsDataValid(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data, int offset, int count);
bool IsDataValid(ReadOnlySpan<byte> signature, Stream data);
bool IsDataValid(ReadOnlySpan<byte> signature, IBinaryConvertible data);
bool IsDataValid(DigitalSignature signature, ReadOnlySpan<byte> data);
bool IsDataValid(DigitalSignature signature, ReadOnlySpan<byte> data, int offset, int count);
bool IsDataValid(DigitalSignature signature, Stream data);
bool IsDataValid(DigitalSignature signature, IBinaryConvertible data);
```

Determines whether the specified data and signature pair was produced by the EdDSA private key corresponding to this public key.

| Parameter | Type | Description |
| --- | --- | --- |
| `signature` | `ReadOnlySpan<byte>` or `DigitalSignature` | The signature to validate. |
| `data` | `ReadOnlySpan<byte>` / `Stream` / `IBinaryConvertible` | The unsigned data to validate. |
| `offset` | `int` | *(slice overloads)* The offset into the span from which to begin reading. |
| `count` | `int` | *(slice overloads)* The number of bytes to read from the span. |

**Returns** — `true` if the signature is valid for the supplied data; otherwise `false`.

#### VerifyData overloads

```csharp
void VerifyData(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data);
void VerifyData(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data, int offset, int count);
void VerifyData(ReadOnlySpan<byte> signature, Stream data);
void VerifyData(ReadOnlySpan<byte> signature, IBinaryConvertible data);
void VerifyData(DigitalSignature signature, ReadOnlySpan<byte> data);
void VerifyData(DigitalSignature signature, ReadOnlySpan<byte> data, int offset, int count);
void VerifyData(DigitalSignature signature, Stream data);
void VerifyData(DigitalSignature signature, IBinaryConvertible data);
```

Verifies that the specified data was signed by the EdDSA private key corresponding to this public key. Throws if verification fails.

Parameters match those of the [`IsDataValid` overloads](#isdatavalid-overloads-1) above.

**Exceptions** — Throws (implementation-defined, typically `CryptographicException`) if the signature is not valid for the supplied data and key.

---

## IRsaPublicKey Interface

Defines an RSA cryptographic public key.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPublicKeyImportable<RsaPublicKey>`](#ipublickeyimportablet-interface), [`IPublicKeyExportable`](#ipublickeyexportable-interface), `IBinaryConvertible` |

### Definition

```csharp
public interface IRsaPublicKey :
    IPublicKeyImportable<RsaPublicKey>,
    IPublicKeyExportable,
    IBinaryConvertible
```

### Remarks

`IRsaPublicKey` follows the same `IsDataValid` / `VerifyData` / `IsHashValid` / `VerifyHash` pattern as [`IEcdsaPublicKey`](#iecdsapublickey-interface), but every overload requires an `RSASignaturePadding` argument in addition to the `HashAlgorithmName`. RSA public keys accept only `HashAlgorithmName` (not a `HashAlgorithm` instance), consistent with the .NET RSA API. There are no slice overloads for `IsHashValid` / `VerifyHash`.

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`IsDataValid(ReadOnlySpan<byte>, ReadOnlySpan<byte>, HashAlgorithmName, RSASignaturePadding)`](#isdatavalid-overloads-2) | `bool` | Checks if a span was signed with the given raw signature. |
| [`IsDataValid(ReadOnlySpan<byte>, ReadOnlySpan<byte>, int, int, HashAlgorithmName, RSASignaturePadding)`](#isdatavalid-overloads-2) | `bool` | Checks if a byte-range slice was signed with the given raw signature. |
| [`IsDataValid(ReadOnlySpan<byte>, Stream, HashAlgorithmName, RSASignaturePadding)`](#isdatavalid-overloads-2) | `bool` | Checks if a stream was signed with the given raw signature. |
| [`IsDataValid(ReadOnlySpan<byte>, IBinaryConvertible, HashAlgorithmName, RSASignaturePadding)`](#isdatavalid-overloads-2) | `bool` | Checks if an IBinaryConvertible was signed with the given raw signature. |
| [`IsDataValid(DigitalSignature, ReadOnlySpan<byte>, HashAlgorithmName, RSASignaturePadding)`](#isdatavalid-overloads-2) | `bool` | Checks if a span was signed with a DigitalSignature. |
| [`IsDataValid(DigitalSignature, ReadOnlySpan<byte>, int, int, HashAlgorithmName, RSASignaturePadding)`](#isdatavalid-overloads-2) | `bool` | Checks if a byte-range slice was signed with a DigitalSignature. |
| [`IsDataValid(DigitalSignature, Stream, HashAlgorithmName, RSASignaturePadding)`](#isdatavalid-overloads-2) | `bool` | Checks if a stream was signed with a DigitalSignature. |
| [`IsDataValid(DigitalSignature, IBinaryConvertible, HashAlgorithmName, RSASignaturePadding)`](#isdatavalid-overloads-2) | `bool` | Checks if an IBinaryConvertible was signed with a DigitalSignature. |
| [`IsHashValid(ReadOnlySpan<byte>, ReadOnlySpan<byte>, HashAlgorithmName, RSASignaturePadding)`](#ishashvalid-overloads-1) | `bool` | Checks if a raw hash span was signed with the given raw signature. |
| [`IsHashValid(DigitalSignature, ReadOnlySpan<byte>, HashAlgorithmName, RSASignaturePadding)`](#ishashvalid-overloads-1) | `bool` | Checks if a raw hash span was signed with a DigitalSignature. |
| [`IsHashValid(ReadOnlySpan<byte>, Hash, HashAlgorithmName, RSASignaturePadding)`](#ishashvalid-overloads-1) | `bool` | Checks if a Hash was signed with the given raw signature. |
| [`IsHashValid(DigitalSignature, Hash, HashAlgorithmName, RSASignaturePadding)`](#ishashvalid-overloads-1) | `bool` | Checks if a Hash was signed with a DigitalSignature. |
| [`VerifyData(ReadOnlySpan<byte>, ReadOnlySpan<byte>, HashAlgorithmName, RSASignaturePadding)`](#verifydata-overloads-2) | `void` | Verifies a span; throws on failure. |
| [`VerifyData(ReadOnlySpan<byte>, ReadOnlySpan<byte>, int, int, HashAlgorithmName, RSASignaturePadding)`](#verifydata-overloads-2) | `void` | Verifies a byte-range slice; throws on failure. |
| [`VerifyData(ReadOnlySpan<byte>, Stream, HashAlgorithmName, RSASignaturePadding)`](#verifydata-overloads-2) | `void` | Verifies a stream; throws on failure. |
| [`VerifyData(ReadOnlySpan<byte>, IBinaryConvertible, HashAlgorithmName, RSASignaturePadding)`](#verifydata-overloads-2) | `void` | Verifies an IBinaryConvertible; throws on failure. |
| [`VerifyData(DigitalSignature, ReadOnlySpan<byte>, HashAlgorithmName, RSASignaturePadding)`](#verifydata-overloads-2) | `void` | Verifies a span using a DigitalSignature; throws on failure. |
| [`VerifyData(DigitalSignature, ReadOnlySpan<byte>, int, int, HashAlgorithmName, RSASignaturePadding)`](#verifydata-overloads-2) | `void` | Verifies a byte-range slice using a DigitalSignature; throws on failure. |
| [`VerifyData(DigitalSignature, Stream, HashAlgorithmName, RSASignaturePadding)`](#verifydata-overloads-2) | `void` | Verifies a stream using a DigitalSignature; throws on failure. |
| [`VerifyData(DigitalSignature, IBinaryConvertible, HashAlgorithmName, RSASignaturePadding)`](#verifydata-overloads-2) | `void` | Verifies an IBinaryConvertible using a DigitalSignature; throws on failure. |
| [`VerifyHash(ReadOnlySpan<byte>, ReadOnlySpan<byte>, HashAlgorithmName, RSASignaturePadding)`](#verifyhash-overloads-1) | `void` | Verifies a raw hash span with a raw signature; throws on failure. |
| [`VerifyHash(DigitalSignature, ReadOnlySpan<byte>, HashAlgorithmName, RSASignaturePadding)`](#verifyhash-overloads-1) | `void` | Verifies a raw hash span with a DigitalSignature; throws on failure. |
| [`VerifyHash(ReadOnlySpan<byte>, Hash, HashAlgorithmName, RSASignaturePadding)`](#verifyhash-overloads-1) | `void` | Verifies a Hash with a raw signature; throws on failure. |
| [`VerifyHash(DigitalSignature, Hash, HashAlgorithmName, RSASignaturePadding)`](#verifyhash-overloads-1) | `void` | Verifies a Hash with a DigitalSignature; throws on failure. |

#### IsDataValid overloads

```csharp
bool IsDataValid(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data, HashAlgorithmName algorithm, RSASignaturePadding padding);
bool IsDataValid(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data, int offset, int count, HashAlgorithmName algorithm, RSASignaturePadding padding);
bool IsDataValid(ReadOnlySpan<byte> signature, Stream data, HashAlgorithmName algorithm, RSASignaturePadding padding);
bool IsDataValid(ReadOnlySpan<byte> signature, IBinaryConvertible data, HashAlgorithmName algorithm, RSASignaturePadding padding);
bool IsDataValid(DigitalSignature signature, ReadOnlySpan<byte> data, HashAlgorithmName algorithm, RSASignaturePadding padding);
bool IsDataValid(DigitalSignature signature, ReadOnlySpan<byte> data, int offset, int count, HashAlgorithmName algorithm, RSASignaturePadding padding);
bool IsDataValid(DigitalSignature signature, Stream data, HashAlgorithmName algorithm, RSASignaturePadding padding);
bool IsDataValid(DigitalSignature signature, IBinaryConvertible data, HashAlgorithmName algorithm, RSASignaturePadding padding);
```

Determines whether the specified data was signed by the RSA private key corresponding to this public key.

| Parameter | Type | Description |
| --- | --- | --- |
| `signature` | `ReadOnlySpan<byte>` or `DigitalSignature` | The signature to validate. |
| `data` | `ReadOnlySpan<byte>` / `Stream` / `IBinaryConvertible` | The unsigned data to validate. |
| `offset` | `int` | *(slice overloads)* The offset into the span from which to begin reading. |
| `count` | `int` | *(slice overloads)* The number of bytes to read from the span. |
| `algorithm` | `HashAlgorithmName` | The hash algorithm used when signing. |
| `padding` | `RSASignaturePadding` | The RSA signature padding mode used when signing. |

**Returns** — `true` if the signature is valid for the supplied data; otherwise `false`.

#### IsHashValid overloads

```csharp
bool IsHashValid(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> hash, HashAlgorithmName algorithm, RSASignaturePadding padding);
bool IsHashValid(DigitalSignature signature, ReadOnlySpan<byte> hash, HashAlgorithmName algorithm, RSASignaturePadding padding);
bool IsHashValid(ReadOnlySpan<byte> signature, Hash hash, HashAlgorithmName algorithm, RSASignaturePadding padding);
bool IsHashValid(DigitalSignature signature, Hash hash, HashAlgorithmName algorithm, RSASignaturePadding padding);
```

Determines whether the specified pre-computed hash was signed by the RSA private key corresponding to this public key.

| Parameter | Type | Description |
| --- | --- | --- |
| `signature` | `ReadOnlySpan<byte>` or `DigitalSignature` | The signature to validate. |
| `hash` | `ReadOnlySpan<byte>` or `Hash` | The pre-computed hash to validate. |
| `algorithm` | `HashAlgorithmName` | The hash algorithm used when signing. |
| `padding` | `RSASignaturePadding` | The RSA signature padding mode used when signing. |

**Returns** — `true` if the signature is valid for the supplied hash; otherwise `false`.

#### VerifyData overloads

```csharp
void VerifyData(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data, HashAlgorithmName algorithm, RSASignaturePadding padding);
void VerifyData(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> data, int offset, int count, HashAlgorithmName algorithm, RSASignaturePadding padding);
void VerifyData(ReadOnlySpan<byte> signature, Stream data, HashAlgorithmName algorithm, RSASignaturePadding padding);
void VerifyData(ReadOnlySpan<byte> signature, IBinaryConvertible data, HashAlgorithmName algorithm, RSASignaturePadding padding);
void VerifyData(DigitalSignature signature, ReadOnlySpan<byte> data, HashAlgorithmName algorithm, RSASignaturePadding padding);
void VerifyData(DigitalSignature signature, ReadOnlySpan<byte> data, int offset, int count, HashAlgorithmName algorithm, RSASignaturePadding padding);
void VerifyData(DigitalSignature signature, Stream data, HashAlgorithmName algorithm, RSASignaturePadding padding);
void VerifyData(DigitalSignature signature, IBinaryConvertible data, HashAlgorithmName algorithm, RSASignaturePadding padding);
```

Verifies that the specified data was signed by the RSA private key corresponding to this public key. Throws if verification fails.

Parameters match those of the [`IsDataValid` overloads](#isdatavalid-overloads-2) above.

**Exceptions** — Throws (implementation-defined, typically `CryptographicException`) if the signature is not valid for the supplied data and key.

#### VerifyHash overloads

```csharp
void VerifyHash(ReadOnlySpan<byte> signature, ReadOnlySpan<byte> hash, HashAlgorithmName algorithm, RSASignaturePadding padding);
void VerifyHash(DigitalSignature signature, ReadOnlySpan<byte> hash, HashAlgorithmName algorithm, RSASignaturePadding padding);
void VerifyHash(ReadOnlySpan<byte> signature, Hash hash, HashAlgorithmName algorithm, RSASignaturePadding padding);
void VerifyHash(DigitalSignature signature, Hash hash, HashAlgorithmName algorithm, RSASignaturePadding padding);
```

Verifies that the specified pre-computed hash was signed by the RSA private key corresponding to this public key. Throws if verification fails.

Parameters match those of the [`IsHashValid` overloads](#ishashvalid-overloads-1) above.

**Exceptions** — Throws (implementation-defined, typically `CryptographicException`) if the signature is not valid for the supplied hash and key.

---

## IPublicKeyExportable Interface

Defines a cryptographic public key that can be exported in binary and RFC 7468 PEM forms.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPublicKeyRawExportable`](#ipublickeyrawexportable-interface), [`IPublicKeyPemExportable`](#ipublickeypemexportable-interface) |

### Definition

```csharp
public interface IPublicKeyExportable :
    IPublicKeyRawExportable,
    IPublicKeyPemExportable;
```

### Remarks

`IPublicKeyExportable` is a convenience composition interface. It declares no members of its own; implementing it is equivalent to implementing both constituent export interfaces. A type that implements it can export its public key material as raw bytes (`Export`) and as RFC 7468 PEM (`ExportPem`).

---

## IPublicKeyImportable&lt;T&gt; Interface

Defines a cryptographic public key that can be imported from binary and RFC 7468 PEM-encoded data.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IPublicKeyRawImportable<T>`](#ipublickeyrawimportablet-interface), [`IPublicKeyPemImportable<T>`](#ipublickeypemimportablet-interface) |

### Definition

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

### Remarks

`IPublicKeyImportable<T>` is a convenience composition interface. It declares no members of its own; implementing it is equivalent to implementing both constituent import interfaces. All import members are declared `static abstract` and are called on the concrete type.

---

## IPublicKeyPemExportable Interface

Defines a cryptographic public key that can be exported in RFC 7468 PEM form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

### Definition

```csharp
public interface IPublicKeyPemExportable
{
    string ExportPem();
}
```

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`ExportPem()`](#exportpem) | `string` | Exports the public key in RFC 7468 PEM format. |

#### ExportPem()

```csharp
string ExportPem();
```

Exports the cryptographic public key data in RFC 7468 PEM format (typically `PUBLIC KEY`, that is, SPKI).

**Returns** — A `string` containing the RFC 7468 PEM-encoded public key.

---

## IPublicKeyPemImportable&lt;T&gt; Interface

Defines a cryptographic public key that can be imported from RFC 7468 PEM-encoded data.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

### Definition

```csharp
public interface IPublicKeyPemImportable<out T> where T : PublicKey
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of `PublicKey` returned by the static import members. Declared covariant (`out T`). Must derive from `PublicKey`. |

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

Imports a cryptographic public key from RFC 7468 PEM-encoded text. The PEM label determines the format that is decoded (typically `PUBLIC KEY`, i.e. SPKI).

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<char>` | The PEM-encoded public key data to import. |
| `password` | `ReadOnlySpan<char>` or `ReadOnlySpan<byte>` | *(encrypted overloads)* The password required for password-based decryption. |

**Returns** — A new `T` instance containing the imported public key.

---

## IPublicKeyRawExportable Interface

Defines a cryptographic public key that can be exported in its binary form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

### Definition

```csharp
public interface IPublicKeyRawExportable
{
    byte[] Export();
}
```

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`Export()`](#export) | `byte[]` | Exports the raw public key bytes. |

#### Export()

```csharp
byte[] Export();
```

Exports the cryptographic public key data in its raw binary form.

**Returns** — A `byte[]` containing the raw public key data.

---

## IPublicKeyRawImportable&lt;T&gt; Interface

Defines a cryptographic public key that can be imported from its binary form.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

### Definition

```csharp
public interface IPublicKeyRawImportable<out T> where T : PublicKey
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The type of `PublicKey` returned by the static import members. Declared covariant (`out T`). Must derive from `PublicKey`. |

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

Imports a cryptographic public key from its raw binary representation.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` or `IBinaryConvertible` | The raw public key data to import. |
| `bytesRead` | `out int` | *(bytesRead overloads)* Receives the number of bytes consumed from `data`. |

**Returns** — A new `T` instance containing the imported public key.

---

## See Also

- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography.PublicKey](OnixLabs.Security.Cryptography.PublicKey)
- [Private Key Interfaces](OnixLabs.Security.Cryptography.PrivateKeyInterfaces)
- [Cryptographic Abstractions](OnixLabs.Security.Cryptography.CryptoAbstractions)
- [Value semantics](OnixLabs.Core.ValueSemantics)
- [Binary conversion](OnixLabs.Core.BinaryConvertible)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
