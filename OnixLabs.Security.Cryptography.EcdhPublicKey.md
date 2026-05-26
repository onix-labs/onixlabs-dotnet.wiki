# EcdhPublicKey Class

Represents an EC Diffie-Hellman cryptographic public key used for shared-secret key agreement.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Inheritance** | `object` → [`PublicKey`](OnixLabs.Security.Cryptography.PublicKey) → `EcdhPublicKey` |
| **Implements** | `IEcdhPublicKey`, `ISpanParsable<EcdhPublicKey>`, `IPublicKeyImportable<EcdhPublicKey>`, `IPublicKeyExportable`, `IBinaryConvertible` |

## Definition

```csharp
public sealed partial class EcdhPublicKey : PublicKey, IEcdhPublicKey, ISpanParsable<EcdhPublicKey>
```

## Remarks

`EcdhPublicKey` is the concrete public-key type for the Elliptic Curve Diffie-Hellman (ECDH) key-agreement protocol. An ECDH public key is the value that is shared with the remote party so that both sides can independently derive the same shared secret via [`EcdhPrivateKey.DeriveSharedSecret`](OnixLabs.Security.Cryptography.EcdhPrivateKey#derivesharedsecretiecdhpublickey). `EcdhPublicKey` is not used for signature verification; for that purpose, see `EcdsaPublicKey` or `EddsaPublicKey`.

**Obtaining instances** — The standard way to obtain an `EcdhPublicKey` is by calling [`GetPublicKey()`](OnixLabs.Security.Cryptography.EcdhPrivateKey#getpublickey) on the corresponding [`EcdhPrivateKey`](OnixLabs.Security.Cryptography.EcdhPrivateKey). An existing SubjectPublicKeyInfo (X.509 DER) byte array can be loaded via [`Import`](#importreadonlyspanbyte), and RFC 7468 PEM text via [`ImportPem`](#importpemreadonlyspanchar). Hex- or Base64-encoded key strings can be parsed back via [`Parse`](#parsestring-iformatprovider) / [`TryParse`](#tryparsestring-iformatprovider-out-ecdhpublickey).

**Export formats** — `EcdhPublicKey` supports two export formats:
- [`Export()`](#export) — SubjectPublicKeyInfo (X.509 DER) bytes.
- [`ExportPem()`](#exportpem) — RFC 7468 PEM text with the `PUBLIC KEY` label.

**Named key** — [`ToNamedPublicKey()`](#tonamedpublickey) wraps this instance in a [`NamedPublicKey`](OnixLabs.Security.Cryptography.NamedPublicKey) tagged with the algorithm name `"ECDH"`.

Unlike [`EcdhPrivateKey`](OnixLabs.Security.Cryptography.EcdhPrivateKey), `EcdhPublicKey` does not implement `IDisposable` because it contains no sensitive material that requires secure erasure.

Equality comparisons, operators, `ToString`, `AsReadOnlySpan`, `AsReadOnlyMemory`, and `GetHash` semantics are all inherited from [`PublicKey`](OnixLabs.Security.Cryptography.PublicKey) and are documented there.

## Examples

### Deriving a public key and sharing it

```csharp
using OnixLabs.Security.Cryptography;

// Generate an ECDH key pair and extract the public key to share.
using EcdhPrivateKey privateKey = EcdhPrivateKey.Create();
EcdhPublicKey publicKey = privateKey.GetPublicKey();

// Export as SubjectPublicKeyInfo bytes to transmit to the remote party.
byte[] spkiBytes = publicKey.Export();

// The remote party imports the bytes and uses them to derive the shared secret.
EcdhPublicKey remoteImported = EcdhPublicKey.Import(spkiBytes);
Console.WriteLine(publicKey == remoteImported); // True
```

### Importing from PEM and exporting back to PEM

```csharp
using OnixLabs.Security.Cryptography;

// Import from a PEM-encoded SubjectPublicKeyInfo.
EcdhPublicKey publicKey = EcdhPublicKey.ImportPem(pemText);

// Round-trip back to PEM.
string pem = publicKey.ExportPem();
Console.WriteLine(pem); // -----BEGIN PUBLIC KEY-----...
```

### Wrapping in a NamedPublicKey

```csharp
using OnixLabs.Security.Cryptography;

using EcdhPrivateKey privateKey = EcdhPrivateKey.Create();
EcdhPublicKey publicKey = privateKey.GetPublicKey();

NamedPublicKey named = publicKey.ToNamedPublicKey();

Console.WriteLine(named.AlgorithmName); // ECDH
Console.WriteLine(named);               // ECDH:<hex-encoded key bytes>
```

## Constructors

| Constructor | Description |
| --- | --- |
| [`EcdhPublicKey(ReadOnlySpan<byte>)`](#ecdhpublickeyreadonlyspanbyte) | Initializes a new instance from a span of bytes. |
| [`EcdhPublicKey(ReadOnlyMemory<byte>)`](#ecdhpublickeyreadonlymemorybyte) | Initializes a new instance from a memory region. |
| [`EcdhPublicKey(ReadOnlySequence<byte>)`](#ecdhpublickeyreadonlysequencebyte) | Initializes a new instance from a byte sequence. |

---

### EcdhPublicKey(ReadOnlySpan&lt;byte&gt;)

```csharp
public EcdhPublicKey(ReadOnlySpan<byte> keyData)
```

Initializes a new instance of the `EcdhPublicKey` class. The provided span is copied to an internal array; the span itself is not retained.

| Parameter | Type | Description |
| --- | --- | --- |
| `keyData` | `ReadOnlySpan<byte>` | The underlying key data of the EC Diffie-Hellman cryptographic public key. |

### EcdhPublicKey(ReadOnlyMemory&lt;byte&gt;)

```csharp
public EcdhPublicKey(ReadOnlyMemory<byte> keyData)
```

Initializes a new instance of the `EcdhPublicKey` class. The provided memory region is copied to an internal array; the original memory is not retained.

| Parameter | Type | Description |
| --- | --- | --- |
| `keyData` | `ReadOnlyMemory<byte>` | The underlying key data of the EC Diffie-Hellman cryptographic public key. |

### EcdhPublicKey(ReadOnlySequence&lt;byte&gt;)

```csharp
public EcdhPublicKey(ReadOnlySequence<byte> keyData)
```

Initializes a new instance of the `EcdhPublicKey` class. The provided byte sequence is copied to an internal array; the original sequence is not retained.

| Parameter | Type | Description |
| --- | --- | --- |
| `keyData` | `ReadOnlySequence<byte>` | The underlying key data of the EC Diffie-Hellman cryptographic public key. |

## Static Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Import(IBinaryConvertible)`](#importibinaryconvertible) | `EcdhPublicKey` | Imports a SubjectPublicKeyInfo public key from an `IBinaryConvertible` value. |
| [`Import(IBinaryConvertible, out int)`](#importibinaryconvertible-out-int) | `EcdhPublicKey` | Imports a SubjectPublicKeyInfo public key from an `IBinaryConvertible` value and reports bytes consumed. |
| [`Import(ReadOnlySpan<byte>)`](#importreadonlyspanbyte) | `EcdhPublicKey` | Imports a SubjectPublicKeyInfo public key from a span of bytes. |
| [`Import(ReadOnlySpan<byte>, out int)`](#importreadonlyspanbyte-out-int) | `EcdhPublicKey` | Imports a SubjectPublicKeyInfo public key from a span of bytes and reports bytes consumed. |
| [`ImportPem(ReadOnlySpan<char>)`](#importpemreadonlyspanchar) | `EcdhPublicKey` | Imports a key from RFC 7468 PEM text. |
| [`ImportPem(ReadOnlySpan<char>, ReadOnlySpan<char>)`](#importpemreadonlyspanchar-readonlyspanchar) | `EcdhPublicKey` | Imports a key from RFC 7468 PEM text encrypted with a character-based password. |
| [`ImportPem(ReadOnlySpan<char>, ReadOnlySpan<byte>)`](#importpemreadonlyspanchar-readonlyspanbyte) | `EcdhPublicKey` | Imports a key from RFC 7468 PEM text encrypted with a byte-based password. |
| [`Parse(string, IFormatProvider?)`](#parsestring-iformatprovider) | `EcdhPublicKey` | Parses an encoded string into an `EcdhPublicKey`. |
| [`Parse(ReadOnlySpan<char>, IFormatProvider?)`](#parsereadonlyspanchar-iformatprovider) | `EcdhPublicKey` | Parses an encoded character span into an `EcdhPublicKey`. |
| [`TryParse(string?, IFormatProvider?, out EcdhPublicKey)`](#tryparsestring-iformatprovider-out-ecdhpublickey) | `bool` | Attempts to parse an encoded string into an `EcdhPublicKey`. |
| [`TryParse(ReadOnlySpan<char>, IFormatProvider?, out EcdhPublicKey)`](#tryparsereadonlyspanchar-iformatprovider-out-ecdhpublickey) | `bool` | Attempts to parse an encoded character span into an `EcdhPublicKey`. |

---

### Import(IBinaryConvertible)

```csharp
public static EcdhPublicKey Import(IBinaryConvertible data)
```

Imports a SubjectPublicKeyInfo (X.509 DER format) public key from an `IBinaryConvertible` value.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `IBinaryConvertible` | The binary-convertible value containing the SubjectPublicKeyInfo bytes to import. |

**Returns** — A new `EcdhPublicKey` instance.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | `data` does not represent a valid ECDH SubjectPublicKeyInfo. |

### Import(IBinaryConvertible, out int)

```csharp
public static EcdhPublicKey Import(IBinaryConvertible data, out int bytesRead)
```

Imports a SubjectPublicKeyInfo public key from an `IBinaryConvertible` value and reports the number of bytes consumed.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `IBinaryConvertible` | The binary-convertible value containing the SubjectPublicKeyInfo bytes to import. |
| `bytesRead` | `out int` | When this method returns, contains the number of bytes read from `data`. |

**Returns** — A new `EcdhPublicKey` instance.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | `data` does not represent a valid ECDH SubjectPublicKeyInfo. |

### Import(ReadOnlySpan&lt;byte&gt;)

```csharp
public static EcdhPublicKey Import(ReadOnlySpan<byte> data)
```

Imports a SubjectPublicKeyInfo (X.509 DER format) public key from a span of bytes.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` | The span containing the SubjectPublicKeyInfo bytes to import. |

**Returns** — A new `EcdhPublicKey` instance.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | `data` does not represent a valid ECDH SubjectPublicKeyInfo. |

### Import(ReadOnlySpan&lt;byte&gt;, out int)

```csharp
public static EcdhPublicKey Import(ReadOnlySpan<byte> data, out int bytesRead)
```

Imports a SubjectPublicKeyInfo public key from a span of bytes and reports the number of bytes consumed.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` | The span containing the SubjectPublicKeyInfo bytes to import. |
| `bytesRead` | `out int` | When this method returns, contains the number of bytes read from `data`. |

**Returns** — A new `EcdhPublicKey` instance.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | `data` does not represent a valid ECDH SubjectPublicKeyInfo. |

### ImportPem(ReadOnlySpan&lt;char&gt;)

```csharp
public static EcdhPublicKey ImportPem(ReadOnlySpan<char> data)
```

Imports a key from RFC 7468 PEM-encoded text. Supports the `PUBLIC KEY` label (SubjectPublicKeyInfo).

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<char>` | The PEM-encoded character span to import. |

**Returns** — A new `EcdhPublicKey` instance.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | The PEM data is malformed or does not represent a valid ECDH public key. |

### ImportPem(ReadOnlySpan&lt;char&gt;, ReadOnlySpan&lt;char&gt;)

```csharp
public static EcdhPublicKey ImportPem(ReadOnlySpan<char> data, ReadOnlySpan<char> password)
```

Imports a key from encrypted RFC 7468 PEM text using a character-based password.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<char>` | The encrypted PEM-encoded character span to import. |
| `password` | `ReadOnlySpan<char>` | The password used to decrypt the PEM data. |

**Returns** — A new `EcdhPublicKey` instance.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | The PEM data is malformed, the password is incorrect, or the key is not a valid ECDH public key. |

### ImportPem(ReadOnlySpan&lt;char&gt;, ReadOnlySpan&lt;byte&gt;)

```csharp
public static EcdhPublicKey ImportPem(ReadOnlySpan<char> data, ReadOnlySpan<byte> password)
```

Imports a key from encrypted RFC 7468 PEM text using a byte-based password.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<char>` | The encrypted PEM-encoded character span to import. |
| `password` | `ReadOnlySpan<byte>` | The password bytes used to decrypt the PEM data. |

**Returns** — A new `EcdhPublicKey` instance.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | The PEM data is malformed, the password is incorrect, or the key is not a valid ECDH public key. |

### Parse(string, IFormatProvider?)

```csharp
public static EcdhPublicKey Parse(string value, IFormatProvider? provider = null)
```

Parses an encoded string into an `EcdhPublicKey`. The default encoding is Base16 (hexadecimal, invariant culture); pass an alternative `IFormatProvider` (such as a Base58 or Base64 provider) to decode other formats.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string` | The encoded string representation of the key. |
| `provider` | `IFormatProvider?` | An optional format provider that controls decoding. Defaults to Base16 invariant if `null`. |

**Returns** — A new `EcdhPublicKey` instance decoded from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` is not a valid encoded representation of an ECDH public key. |

### Parse(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
public static EcdhPublicKey Parse(ReadOnlySpan<char> value, IFormatProvider? provider = null)
```

Parses an encoded character span into an `EcdhPublicKey`. The default encoding is Base16; pass an alternative `IFormatProvider` to decode other formats.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The encoded character span representation of the key. |
| `provider` | `IFormatProvider?` | An optional format provider that controls decoding. Defaults to Base16 invariant if `null`. |

**Returns** — A new `EcdhPublicKey` instance decoded from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` is not a valid encoded representation of an ECDH public key. |

### TryParse(string?, IFormatProvider?, out EcdhPublicKey)

```csharp
public static bool TryParse(string? value, IFormatProvider? provider, out EcdhPublicKey result)
```

Attempts to parse an encoded string into an `EcdhPublicKey` without throwing on failure.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string?` | The encoded string representation of the key. |
| `provider` | `IFormatProvider?` | An optional format provider that controls decoding. |
| `result` | `out EcdhPublicKey` | When this method returns, contains the parsed `EcdhPublicKey` if successful, or a default instance if unsuccessful. |

**Returns** — `true` if `value` was parsed successfully; otherwise, `false`.

### TryParse(ReadOnlySpan&lt;char&gt;, IFormatProvider?, out EcdhPublicKey)

```csharp
public static bool TryParse(ReadOnlySpan<char> value, IFormatProvider? provider, out EcdhPublicKey result)
```

Attempts to parse an encoded character span into an `EcdhPublicKey` without throwing on failure.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The encoded character span representation of the key. |
| `provider` | `IFormatProvider?` | An optional format provider that controls decoding. |
| `result` | `out EcdhPublicKey` | When this method returns, contains the parsed `EcdhPublicKey` if successful, or a default instance if unsuccessful. |

**Returns** — `true` if `value` was parsed successfully; otherwise, `false`.

## Instance Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Export()`](#export) | `byte[]` | Exports the key as SubjectPublicKeyInfo (X.509 DER) bytes. |
| [`ExportPem()`](#exportpem) | `string` | Exports the key as RFC 7468 PEM text with the `PUBLIC KEY` label. |
| [`ToNamedPublicKey()`](#tonamedpublickey) | `NamedPublicKey` | Creates a `NamedPublicKey` tagging this instance with the algorithm name `"ECDH"`. |

---

### Export()

```csharp
public byte[] Export()
```

Exports the key as SubjectPublicKeyInfo bytes in X.509 DER format. This is the standard wire format for sharing an ECDH public key with a remote party.

**Returns** — A `byte[]` containing the SubjectPublicKeyInfo-encoded public key.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | The key data is malformed or the export operation fails. |

### ExportPem()

```csharp
public string ExportPem()
```

Exports the key as RFC 7468 PEM text with the `PUBLIC KEY` label (SubjectPublicKeyInfo).

**Returns** — A PEM-encoded string containing the public key.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | The key data is malformed or the export operation fails. |

### ToNamedPublicKey()

```csharp
public override NamedPublicKey ToNamedPublicKey()
```

Creates a new [`NamedPublicKey`](OnixLabs.Security.Cryptography.NamedPublicKey) pairing this instance with the algorithm name `"ECDH"`.

**Returns** — A `NamedPublicKey` whose `AlgorithmName` is `"ECDH"` and whose `PublicKey` is this instance.

## Implicit Conversion Operators

| Operator | From | Description |
| --- | --- | --- |
| `implicit operator EcdhPublicKey` | `ReadOnlySpan<byte>` | Creates a new `EcdhPublicKey` from a span of bytes. |
| `implicit operator EcdhPublicKey` | `ReadOnlyMemory<byte>` | Creates a new `EcdhPublicKey` from a memory region. |
| `implicit operator EcdhPublicKey` | `ReadOnlySequence<byte>` | Creates a new `EcdhPublicKey` from a byte sequence. |

## See Also

- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [EcdhPrivateKey](OnixLabs.Security.Cryptography.EcdhPrivateKey)
- [PublicKey](OnixLabs.Security.Cryptography.PublicKey)
- [NamedPublicKey](OnixLabs.Security.Cryptography.NamedPublicKey)
- [Private Key Interfaces](OnixLabs.Security.Cryptography.PrivateKeyInterfaces)
- [Public Key Interfaces](OnixLabs.Security.Cryptography.PublicKeyInterfaces)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
