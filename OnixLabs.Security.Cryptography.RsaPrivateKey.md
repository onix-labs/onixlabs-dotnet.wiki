# RsaPrivateKey Class

Represents an RSA cryptographic private key. Supports digital signature creation in both PKCS #1 v1.5 and PSS padding modes, and provides full key import and export in raw, PKCS #8, and PEM formats.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Inheritance** | `object` → [`PrivateKey`](OnixLabs.Security.Cryptography.PrivateKey) → `RsaPrivateKey` |
| **Implements** | `IRsaPrivateKey`, `ISpanParsable<RsaPrivateKey>`, `IPrivateKeyDerivable<RsaPublicKey>`, `IPrivateKeyImportable<RsaPrivateKey>`, `IPrivateKeyExportable`, `ICryptoPrimitive<PrivateKey>`, `IValueEquatable<PrivateKey>`, `IEquatable<PrivateKey>`, `IBinaryConvertible`, `IDisposable` |

## Definition

```csharp
public sealed partial class RsaPrivateKey : PrivateKey, IRsaPrivateKey, ISpanParsable<RsaPrivateKey>
```

## Remarks

`RsaPrivateKey` is the concrete RSA implementation of [`PrivateKey`](OnixLabs.Security.Cryptography.PrivateKey). It stores raw RSA private key material (PKCS #1 DER) inside the inherited in-memory `ProtectedData` wrapper, so the key bytes are encrypted at rest and are only transiently decrypted when an operation requires them. Always dispose instances (or use a `using` statement) to zero the key material promptly.

**Signing** — use the `SignData` overloads to hash and sign arbitrary data, or `SignHash` to sign a pre-computed hash. All signing methods require both a [`HashAlgorithmName`](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.hashalgorithmname) and an [`RSASignaturePadding`](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.rsasignaturepadding):

- `RSASignaturePadding.Pkcs1` — deterministic PKCS #1 v1.5 padding, broadly compatible.
- `RSASignaturePadding.Pss` — probabilistic PSS padding, recommended for new applications.

**Obtaining an instance** — generate a fresh key pair with [`Create()`](#create) or [`Create(RSAParameters)`](#creatersaparameters); import existing material via [`Import`](#import-overloads), [`ImportPkcs8`](#importpkcs8-overloads), or [`ImportPem`](#importpem-overloads); or parse a hex-encoded key string with [`Parse`](#parsestring-iformatprovider) / [`TryParse`](#tryparsestring-iformatprovider-out-rsaprivatekey).

**Deriving the public key** — call [`GetPublicKey()`](#getpublickey) to obtain the corresponding [`RsaPublicKey`](OnixLabs.Security.Cryptography.RsaPublicKey).

**Export formats** — the key can be exported as:

| Method | Format |
| --- | --- |
| [`Export()`](#export) | Raw RSA private key bytes (PKCS #1 DER) |
| [`ExportPem()`](#exportpem) | Algorithm-native RFC 7468 PEM (`RSA PRIVATE KEY`) |
| [`ExportPkcs8()`](#exportpkcs8-overloads) | PKCS #8 DER (unencrypted or password-encrypted) |
| [`ExportPkcs8Pem()`](#exportpkcs8pem-overloads) | PKCS #8 RFC 7468 PEM (`PRIVATE KEY` / `ENCRYPTED PRIVATE KEY`) |

`ToString()` returns the raw key bytes encoded as uppercase hexadecimal (Base16). Call [`ToNamedPrivateKey()`](#tonamedprivatekey) to obtain a [`NamedPrivateKey`](OnixLabs.Security.Cryptography.NamedPrivateKey) tagged with the algorithm name `"RSA"`.

> **Note**
> `RsaPrivateKey` inherits [value semantics](OnixLabs.Core.ValueSemantics) from `PrivateKey`: equality and hash codes are based on the runtime type and key bytes, not reference identity.

## Examples

### Generating a key pair, signing data, and verifying

```csharp
using System.Security.Cryptography;
using OnixLabs.Security.Cryptography;

// Generate a new RSA private key (default key size).
using RsaPrivateKey privateKey = RsaPrivateKey.Create();

// Derive the corresponding public key.
RsaPublicKey publicKey = privateKey.GetPublicKey();

byte[] data = System.Text.Encoding.UTF8.GetBytes("Hello, ONIXLabs!");

// Sign data using SHA-256 with PSS padding.
byte[] signature = privateKey.SignData(
    data,
    HashAlgorithmName.SHA256,
    RSASignaturePadding.Pss);

// Verify the signature.
bool valid = publicKey.IsDataValid(
    signature,
    data,
    HashAlgorithmName.SHA256,
    RSASignaturePadding.Pss);

Console.WriteLine(valid); // True
```

### Exporting and importing a key

```csharp
using System.Security.Cryptography;
using OnixLabs.Security.Cryptography;

using RsaPrivateKey original = RsaPrivateKey.Create();

// Export as PKCS #8 DER.
byte[] pkcs8 = original.ExportPkcs8();

// Re-import from PKCS #8.
using RsaPrivateKey restored = RsaPrivateKey.ImportPkcs8(pkcs8);
Console.WriteLine(original == restored); // True

// Export as PKCS #8 PEM.
string pem = original.ExportPkcs8Pem();
Console.WriteLine(pem); // -----BEGIN PRIVATE KEY----- ...
```

### Wrapping in a self-describing named key

```csharp
using OnixLabs.Security.Cryptography;

using RsaPrivateKey privateKey = RsaPrivateKey.Create();
NamedPrivateKey named = privateKey.ToNamedPrivateKey();

Console.WriteLine(named.AlgorithmName); // RSA
Console.WriteLine(named);               // RSA:<hex-encoded key bytes>
```

## Constructors

| Constructor | Description |
| --- | --- |
| [`RsaPrivateKey(ReadOnlySpan<byte>)`](#rsaprivatekeyreadonlyspanbyte) | Initializes a new instance from a span of bytes. |
| [`RsaPrivateKey(ReadOnlyMemory<byte>)`](#rsaprivatekeyreadonlymemorybyte) | Initializes a new instance from a memory region. |
| [`RsaPrivateKey(ReadOnlySequence<byte>)`](#rsaprivatekeyreadonlysequencebyte) | Initializes a new instance from a byte sequence. |

---

### RsaPrivateKey(ReadOnlySpan&lt;byte&gt;)

```csharp
public RsaPrivateKey(ReadOnlySpan<byte> keyData)
```

Initializes a new instance of the `RsaPrivateKey` class. The provided span is copied into an internal `ProtectedData` wrapper; the span itself is not retained.

| Parameter | Type | Description |
| --- | --- | --- |
| `keyData` | `ReadOnlySpan<byte>` | The underlying key data of the RSA cryptographic private key. |

### RsaPrivateKey(ReadOnlyMemory&lt;byte&gt;)

```csharp
public RsaPrivateKey(ReadOnlyMemory<byte> keyData)
```

Initializes a new instance of the `RsaPrivateKey` class. The provided memory region is copied into an internal `ProtectedData` wrapper; the original memory is not retained.

| Parameter | Type | Description |
| --- | --- | --- |
| `keyData` | `ReadOnlyMemory<byte>` | The underlying key data of the RSA cryptographic private key. |

### RsaPrivateKey(ReadOnlySequence&lt;byte&gt;)

```csharp
public RsaPrivateKey(ReadOnlySequence<byte> keyData)
```

Initializes a new instance of the `RsaPrivateKey` class. The provided byte sequence is copied into an internal `ProtectedData` wrapper; the original sequence is not retained.

| Parameter | Type | Description |
| --- | --- | --- |
| `keyData` | `ReadOnlySequence<byte>` | The underlying key data of the RSA cryptographic private key. |

## Static Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Create()`](#create) | `RsaPrivateKey` | Generates a new RSA private key using the default key size. |
| [`Create(RSAParameters)`](#creatersaparameters) | `RsaPrivateKey` | Creates a new RSA private key from the specified `RSAParameters`. |
| [`Import(ReadOnlySpan<byte>)`](#import-overloads) | `RsaPrivateKey` | Imports a raw RSA private key from a span of bytes. |
| [`Import(ReadOnlySpan<byte>, out int)`](#import-overloads) | `RsaPrivateKey` | Imports a raw RSA private key from a span of bytes; reports bytes read. |
| [`Import(IBinaryConvertible)`](#import-overloads) | `RsaPrivateKey` | Imports a raw RSA private key from an `IBinaryConvertible`. |
| [`Import(IBinaryConvertible, out int)`](#import-overloads) | `RsaPrivateKey` | Imports a raw RSA private key from an `IBinaryConvertible`; reports bytes read. |
| [`ImportPkcs8(ReadOnlySpan<byte>)`](#importpkcs8-overloads) | `RsaPrivateKey` | Imports an unencrypted PKCS #8 private key from a span. |
| [`ImportPkcs8(ReadOnlySpan<byte>, out int)`](#importpkcs8-overloads) | `RsaPrivateKey` | Imports an unencrypted PKCS #8 private key from a span; reports bytes read. |
| [`ImportPkcs8(ReadOnlySpan<byte>, ReadOnlySpan<char>)`](#importpkcs8-overloads) | `RsaPrivateKey` | Imports an encrypted PKCS #8 private key from a span using a char password. |
| [`ImportPkcs8(ReadOnlySpan<byte>, ReadOnlySpan<char>, out int)`](#importpkcs8-overloads) | `RsaPrivateKey` | Imports an encrypted PKCS #8 private key from a span using a char password; reports bytes read. |
| [`ImportPkcs8(ReadOnlySpan<byte>, ReadOnlySpan<byte>)`](#importpkcs8-overloads) | `RsaPrivateKey` | Imports an encrypted PKCS #8 private key from a span using a byte password. |
| [`ImportPkcs8(ReadOnlySpan<byte>, ReadOnlySpan<byte>, out int)`](#importpkcs8-overloads) | `RsaPrivateKey` | Imports an encrypted PKCS #8 private key from a span using a byte password; reports bytes read. |
| [`ImportPkcs8(IBinaryConvertible)`](#importpkcs8-overloads) | `RsaPrivateKey` | Imports an unencrypted PKCS #8 private key from an `IBinaryConvertible`. |
| [`ImportPkcs8(IBinaryConvertible, out int)`](#importpkcs8-overloads) | `RsaPrivateKey` | Imports an unencrypted PKCS #8 private key from an `IBinaryConvertible`; reports bytes read. |
| [`ImportPkcs8(IBinaryConvertible, ReadOnlySpan<char>)`](#importpkcs8-overloads) | `RsaPrivateKey` | Imports an encrypted PKCS #8 private key from an `IBinaryConvertible` using a char password. |
| [`ImportPkcs8(IBinaryConvertible, ReadOnlySpan<char>, out int)`](#importpkcs8-overloads) | `RsaPrivateKey` | Imports an encrypted PKCS #8 private key from an `IBinaryConvertible` using a char password; reports bytes read. |
| [`ImportPkcs8(IBinaryConvertible, ReadOnlySpan<byte>)`](#importpkcs8-overloads) | `RsaPrivateKey` | Imports an encrypted PKCS #8 private key from an `IBinaryConvertible` using a byte password. |
| [`ImportPkcs8(IBinaryConvertible, ReadOnlySpan<byte>, out int)`](#importpkcs8-overloads) | `RsaPrivateKey` | Imports an encrypted PKCS #8 private key from an `IBinaryConvertible` using a byte password; reports bytes read. |
| [`ImportPem(ReadOnlySpan<char>)`](#importpem-overloads) | `RsaPrivateKey` | Imports a private key from unencrypted RFC 7468 PEM-encoded text. |
| [`ImportPem(ReadOnlySpan<char>, ReadOnlySpan<char>)`](#importpem-overloads) | `RsaPrivateKey` | Imports a private key from encrypted PEM using a char password. |
| [`ImportPem(ReadOnlySpan<char>, ReadOnlySpan<byte>)`](#importpem-overloads) | `RsaPrivateKey` | Imports a private key from encrypted PEM using a byte password. |
| [`Parse(string, IFormatProvider?)`](#parsestring-iformatprovider) | `RsaPrivateKey` | Parses a hex-encoded key string into an `RsaPrivateKey`. |
| [`Parse(ReadOnlySpan<char>, IFormatProvider?)`](#parsereadonlyspanchar-iformatprovider) | `RsaPrivateKey` | Parses a hex-encoded key span into an `RsaPrivateKey`. |
| [`TryParse(string?, IFormatProvider?, out RsaPrivateKey)`](#tryparsestring-iformatprovider-out-rsaprivatekey) | `bool` | Attempts to parse a hex-encoded key string into an `RsaPrivateKey`. |
| [`TryParse(ReadOnlySpan<char>, IFormatProvider?, out RsaPrivateKey)`](#tryparsereadonlyspanchar-iformatprovider-out-rsaprivatekey) | `bool` | Attempts to parse a hex-encoded key span into an `RsaPrivateKey`. |

---

### Create()

```csharp
public static RsaPrivateKey Create()
```

Creates a new RSA cryptographic private key using the platform default key size. The returned key is ready to use for signing and key derivation.

**Returns** — A new `RsaPrivateKey` instance.

### Create(RSAParameters)

```csharp
public static RsaPrivateKey Create(RSAParameters parameters)
```

Creates a new RSA cryptographic private key from the supplied `RSAParameters`. Use this overload when key material has been obtained from an external source (for example, a hardware token or a key store) and must be wrapped in an `RsaPrivateKey`.

| Parameter | Type | Description |
| --- | --- | --- |
| `parameters` | `RSAParameters` | The RSA parameters from which to create the key. Must contain the private-key fields (`D`, `DP`, `DQ`, `InverseQ`, `P`, `Q`). |

**Returns** — A new `RsaPrivateKey` instance.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | `parameters` does not represent a valid RSA private key. |

### Import overloads

```csharp
public static RsaPrivateKey Import(ReadOnlySpan<byte> data)
public static RsaPrivateKey Import(ReadOnlySpan<byte> data, out int bytesRead)
public static RsaPrivateKey Import(IBinaryConvertible data)
public static RsaPrivateKey Import(IBinaryConvertible data, out int bytesRead)
```

Imports an RSA private key from its raw PKCS #1 DER-encoded binary representation.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` or `IBinaryConvertible` | The raw RSA private key data to import. |
| `bytesRead` | `out int` | *(bytesRead overloads)* Receives the number of bytes consumed from `data`. |

**Returns** — A new `RsaPrivateKey` instance containing the imported key.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | `data` does not contain a valid RSA private key. |

### ImportPkcs8 overloads

```csharp
public static RsaPrivateKey ImportPkcs8(ReadOnlySpan<byte> data)
public static RsaPrivateKey ImportPkcs8(ReadOnlySpan<byte> data, out int bytesRead)
public static RsaPrivateKey ImportPkcs8(ReadOnlySpan<byte> data, ReadOnlySpan<char> password)
public static RsaPrivateKey ImportPkcs8(ReadOnlySpan<byte> data, ReadOnlySpan<char> password, out int bytesRead)
public static RsaPrivateKey ImportPkcs8(ReadOnlySpan<byte> data, ReadOnlySpan<byte> password)
public static RsaPrivateKey ImportPkcs8(ReadOnlySpan<byte> data, ReadOnlySpan<byte> password, out int bytesRead)
public static RsaPrivateKey ImportPkcs8(IBinaryConvertible data)
public static RsaPrivateKey ImportPkcs8(IBinaryConvertible data, out int bytesRead)
public static RsaPrivateKey ImportPkcs8(IBinaryConvertible data, ReadOnlySpan<char> password)
public static RsaPrivateKey ImportPkcs8(IBinaryConvertible data, ReadOnlySpan<char> password, out int bytesRead)
public static RsaPrivateKey ImportPkcs8(IBinaryConvertible data, ReadOnlySpan<byte> password)
public static RsaPrivateKey ImportPkcs8(IBinaryConvertible data, ReadOnlySpan<byte> password, out int bytesRead)
```

Imports an RSA private key from PKCS #8 DER-encoded data. Overloads without a `password` parameter import unencrypted `PRIVATE KEY` structures; overloads with a `password` import `ENCRYPTED PRIVATE KEY` structures.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` or `IBinaryConvertible` | The PKCS #8 DER-encoded key data to import. |
| `password` | `ReadOnlySpan<char>` or `ReadOnlySpan<byte>` | *(encrypted overloads)* The password required to decrypt the key. |
| `bytesRead` | `out int` | *(bytesRead overloads)* Receives the number of bytes consumed from `data`. |

**Returns** — A new `RsaPrivateKey` instance containing the imported key.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | `data` is not a valid PKCS #8 structure, or decryption failed (wrong password or corrupted data). |

### ImportPem overloads

```csharp
public static RsaPrivateKey ImportPem(ReadOnlySpan<char> data)
public static RsaPrivateKey ImportPem(ReadOnlySpan<char> data, ReadOnlySpan<char> password)
public static RsaPrivateKey ImportPem(ReadOnlySpan<char> data, ReadOnlySpan<byte> password)
```

Imports an RSA private key from RFC 7468 PEM-encoded text. The PEM label determines the encoding: `RSA PRIVATE KEY` (PKCS #1), `PRIVATE KEY` (PKCS #8), or `ENCRYPTED PRIVATE KEY` (encrypted PKCS #8). The two-argument overloads additionally decrypt `ENCRYPTED PRIVATE KEY` blocks.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<char>` | The PEM-encoded private key data to import. |
| `password` | `ReadOnlySpan<char>` or `ReadOnlySpan<byte>` | *(encrypted overloads)* The password required to decrypt the key. |

**Returns** — A new `RsaPrivateKey` instance containing the imported key.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `CryptographicException` | The PEM data is malformed, the label is unsupported, or decryption failed. |

### Parse(string, IFormatProvider?)

```csharp
public static RsaPrivateKey Parse(string value, IFormatProvider? provider = null)
```

Parses a string containing the hex-encoded (Base16) raw key bytes into a new `RsaPrivateKey` instance. If `provider` is `null`, `Base16FormatProvider.Invariant` is used.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string` | The hex-encoded string representing the RSA private key. |
| `provider` | `IFormatProvider?` | The format provider that determines how `value` is decoded. |

**Returns** — A new `RsaPrivateKey` decoded from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` is not a valid encoded key string for the given `provider`. |

### Parse(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
public static RsaPrivateKey Parse(ReadOnlySpan<char> value, IFormatProvider? provider = null)
```

Parses a span containing the hex-encoded (Base16) raw key bytes into a new `RsaPrivateKey` instance. If `provider` is `null`, `Base16FormatProvider.Invariant` is used.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The hex-encoded character span representing the RSA private key. |
| `provider` | `IFormatProvider?` | The format provider that determines how `value` is decoded. |

**Returns** — A new `RsaPrivateKey` decoded from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` is not a valid encoded key span for the given `provider`. |

### TryParse(string?, IFormatProvider?, out RsaPrivateKey)

```csharp
public static bool TryParse(string? value, IFormatProvider? provider, out RsaPrivateKey result)
```

Attempts to parse a string containing the hex-encoded (Base16) raw key bytes into a new `RsaPrivateKey` instance. Does not throw on failure.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string?` | The hex-encoded string representing the RSA private key, or `null`. |
| `provider` | `IFormatProvider?` | The format provider that determines how `value` is decoded. |
| `result` | `out RsaPrivateKey` | When the method returns, contains the parsed `RsaPrivateKey`, or a default-initialized instance if parsing failed. |

**Returns** — `true` if `value` was successfully parsed; otherwise, `false`.

### TryParse(ReadOnlySpan&lt;char&gt;, IFormatProvider?, out RsaPrivateKey)

```csharp
public static bool TryParse(ReadOnlySpan<char> value, IFormatProvider? provider, out RsaPrivateKey result)
```

Attempts to parse a span containing the hex-encoded (Base16) raw key bytes into a new `RsaPrivateKey` instance. Does not throw on failure.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The hex-encoded character span representing the RSA private key. |
| `provider` | `IFormatProvider?` | The format provider that determines how `value` is decoded. |
| `result` | `out RsaPrivateKey` | When the method returns, contains the parsed `RsaPrivateKey`, or a default-initialized instance if parsing failed. |

**Returns** — `true` if `value` was successfully parsed; otherwise, `false`.

## Instance Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Export()`](#export) | `byte[]` | Exports the RSA private key as raw PKCS #1 DER bytes. |
| [`ExportPem()`](#exportpem) | `string` | Exports the RSA private key as an `RSA PRIVATE KEY` PEM string. |
| [`ExportPkcs8()`](#exportpkcs8-overloads) | `byte[]` | Exports the RSA private key in PKCS #8 DER format. |
| [`ExportPkcs8(ReadOnlySpan<char>, PbeParameters)`](#exportpkcs8-overloads) | `byte[]` | Exports the RSA private key in encrypted PKCS #8 DER format (char password). |
| [`ExportPkcs8(ReadOnlySpan<byte>, PbeParameters)`](#exportpkcs8-overloads) | `byte[]` | Exports the RSA private key in encrypted PKCS #8 DER format (byte password). |
| [`ExportPkcs8Pem()`](#exportpkcs8pem-overloads) | `string` | Exports the RSA private key in PKCS #8 RFC 7468 PEM format. |
| [`ExportPkcs8Pem(ReadOnlySpan<char>, PbeParameters)`](#exportpkcs8pem-overloads) | `string` | Exports the RSA private key in encrypted PKCS #8 PEM format (char password). |
| [`ExportPkcs8Pem(ReadOnlySpan<byte>, PbeParameters)`](#exportpkcs8pem-overloads) | `string` | Exports the RSA private key in encrypted PKCS #8 PEM format (byte password). |
| [`GetPublicKey()`](#getpublickey) | `RsaPublicKey` | Derives the corresponding RSA public key from this private key. |
| [`SignData(ReadOnlySpan<byte>, HashAlgorithmName, RSASignaturePadding)`](#signdata-overloads) | `byte[]` | Hashes and signs a span of bytes. |
| [`SignData(ReadOnlySpan<byte>, int, int, HashAlgorithmName, RSASignaturePadding)`](#signdata-overloads) | `byte[]` | Hashes and signs a byte-range slice. |
| [`SignData(Stream, HashAlgorithmName, RSASignaturePadding)`](#signdata-overloads) | `byte[]` | Hashes and signs a `Stream`. |
| [`SignData(IBinaryConvertible, HashAlgorithmName, RSASignaturePadding)`](#signdata-overloads) | `byte[]` | Hashes and signs an `IBinaryConvertible`. |
| [`SignHash(Hash, HashAlgorithmName, RSASignaturePadding)`](#signhash-overloads) | `byte[]` | Signs a pre-computed `Hash`. |
| [`SignHash(ReadOnlySpan<byte>, HashAlgorithmName, RSASignaturePadding)`](#signhash-overloads) | `byte[]` | Signs a pre-computed hash supplied as a raw span. |
| [`ToNamedPrivateKey()`](#tonamedprivatekey) | `NamedPrivateKey` | Creates a `NamedPrivateKey` tagging this key with the algorithm name `"RSA"`. |

Inherited members that are unchanged — `AsReadOnlyMemory()`, `AsReadOnlySpan()`, `Dispose()`, `Dispose(bool)`, `Equals(PrivateKey?)`, `Equals(object?)`, `GetHashCode()`, `ToString()`, `ToString(IFormatProvider)`, and the `==` / `!=` operators — are documented on the [`PrivateKey`](OnixLabs.Security.Cryptography.PrivateKey) page.

---

### Export()

```csharp
public byte[] Export()
```

Exports the RSA private key as raw PKCS #1 DER-encoded bytes (equivalent to `RSA.ExportRSAPrivateKey()`). Use this format when interoperating with systems that expect the traditional `RSA PRIVATE KEY` DER structure.

**Returns** — A `byte[]` containing the raw RSA private key in PKCS #1 DER format.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `RsaPrivateKey` has been disposed. |
| `CryptographicException` | The key material could not be exported. |

### ExportPem()

```csharp
public string ExportPem()
```

Exports the RSA private key as an algorithm-native RFC 7468 PEM string with the `RSA PRIVATE KEY` label (PKCS #1).

**Returns** — A `string` containing the PEM-encoded RSA private key.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `RsaPrivateKey` has been disposed. |
| `CryptographicException` | The key material could not be exported. |

### ExportPkcs8 overloads

```csharp
public byte[] ExportPkcs8()
public byte[] ExportPkcs8(ReadOnlySpan<char> password, PbeParameters parameters)
public byte[] ExportPkcs8(ReadOnlySpan<byte> password, PbeParameters parameters)
```

Exports the RSA private key in PKCS #8 DER format. The no-argument overload produces an unencrypted `PRIVATE KEY` structure; the two-argument overloads produce a password-encrypted `ENCRYPTED PRIVATE KEY` structure according to the supplied `PbeParameters`.

| Parameter | Type | Description |
| --- | --- | --- |
| `password` | `ReadOnlySpan<char>` or `ReadOnlySpan<byte>` | *(encrypted overloads)* The password used to encrypt the exported key. |
| `parameters` | `PbeParameters` | *(encrypted overloads)* The password-based encryption parameters (cipher and iteration count). |

**Returns** — A `byte[]` containing the RSA private key in PKCS #8 (or encrypted PKCS #8) DER format.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `RsaPrivateKey` has been disposed. |
| `CryptographicException` | The key material could not be exported. |

### ExportPkcs8Pem overloads

```csharp
public string ExportPkcs8Pem()
public string ExportPkcs8Pem(ReadOnlySpan<char> password, PbeParameters parameters)
public string ExportPkcs8Pem(ReadOnlySpan<byte> password, PbeParameters parameters)
```

Exports the RSA private key as a PKCS #8 RFC 7468 PEM string. The no-argument overload uses the `PRIVATE KEY` label; the two-argument overloads produce `ENCRYPTED PRIVATE KEY` PEM.

| Parameter | Type | Description |
| --- | --- | --- |
| `password` | `ReadOnlySpan<char>` or `ReadOnlySpan<byte>` | *(encrypted overloads)* The password used to encrypt the exported key. |
| `parameters` | `PbeParameters` | *(encrypted overloads)* The password-based encryption parameters. |

**Returns** — A `string` containing the PEM-encoded PKCS #8 RSA private key.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `RsaPrivateKey` has been disposed. |
| `CryptographicException` | The key material could not be exported. |

### GetPublicKey()

```csharp
public RsaPublicKey GetPublicKey()
```

Derives the RSA public key component from this private key by exporting the PKCS #1 public key and wrapping it in an [`RsaPublicKey`](OnixLabs.Security.Cryptography.RsaPublicKey) instance.

**Returns** — The corresponding `RsaPublicKey`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `RsaPrivateKey` has been disposed. |
| `CryptographicException` | The public key component could not be derived. |

### SignData overloads

```csharp
public byte[] SignData(ReadOnlySpan<byte> data, HashAlgorithmName algorithm, RSASignaturePadding padding)
public byte[] SignData(ReadOnlySpan<byte> data, int offset, int count, HashAlgorithmName algorithm, RSASignaturePadding padding)
public byte[] SignData(Stream data, HashAlgorithmName algorithm, RSASignaturePadding padding)
public byte[] SignData(IBinaryConvertible data, HashAlgorithmName algorithm, RSASignaturePadding padding)
```

Hashes the specified input data and signs the resulting hash.

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `ReadOnlySpan<byte>` / `Stream` / `IBinaryConvertible` | The input data to hash and sign. |
| `offset` | `int` | *(slice overload)* The offset into the span from which to begin reading. |
| `count` | `int` | *(slice overload)* The number of bytes to read from the span. |
| `algorithm` | [`HashAlgorithmName`](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.hashalgorithmname) | The hash algorithm used to hash the input data before signing (e.g. `HashAlgorithmName.SHA256`). |
| `padding` | [`RSASignaturePadding`](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.rsasignaturepadding) | The RSA signature padding mode (e.g. `RSASignaturePadding.Pkcs1` or `RSASignaturePadding.Pss`). |

**Returns** — A `byte[]` containing the RSA digital signature.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `RsaPrivateKey` has been disposed. |
| `CryptographicException` | The signing operation failed. |

### SignHash overloads

```csharp
public byte[] SignHash(Hash hash, HashAlgorithmName algorithm, RSASignaturePadding padding)
public byte[] SignHash(ReadOnlySpan<byte> hash, HashAlgorithmName algorithm, RSASignaturePadding padding)
```

Signs a pre-computed hash value. Use these overloads when the hash has already been computed to avoid double-hashing.

| Parameter | Type | Description |
| --- | --- | --- |
| `hash` | `Hash` or `ReadOnlySpan<byte>` | The pre-computed hash to sign. |
| `algorithm` | [`HashAlgorithmName`](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.hashalgorithmname) | The hash algorithm that was used to produce `hash`. |
| `padding` | [`RSASignaturePadding`](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.rsasignaturepadding) | The RSA signature padding mode. |

**Returns** — A `byte[]` containing the RSA digital signature.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `RsaPrivateKey` has been disposed. |
| `CryptographicException` | The signing operation failed. |

### ToNamedPrivateKey()

```csharp
public override NamedPrivateKey ToNamedPrivateKey()
```

Creates a new [`NamedPrivateKey`](OnixLabs.Security.Cryptography.NamedPrivateKey) that pairs this `RsaPrivateKey` with the algorithm name `"RSA"`.

**Returns** — A `NamedPrivateKey` with `AlgorithmName` equal to `"RSA"` and `PrivateKey` equal to this instance.

## Conversion Operators

| Operator | Description |
| --- | --- |
| [`implicit operator RsaPrivateKey(ReadOnlySpan<byte>)`](#implicit-operator-rsaprivatekeyreadonlyspanbyte) | Implicitly converts a `ReadOnlySpan<byte>` to an `RsaPrivateKey`. |
| [`implicit operator RsaPrivateKey(ReadOnlyMemory<byte>)`](#implicit-operator-rsaprivatekeyreadonlymemorybyte) | Implicitly converts a `ReadOnlyMemory<byte>` to an `RsaPrivateKey`. |
| [`implicit operator RsaPrivateKey(ReadOnlySequence<byte>)`](#implicit-operator-rsaprivatekeyreadonlysequencebyte) | Implicitly converts a `ReadOnlySequence<byte>` to an `RsaPrivateKey`. |

---

### implicit operator RsaPrivateKey(ReadOnlySpan&lt;byte&gt;)

```csharp
public static implicit operator RsaPrivateKey(ReadOnlySpan<byte> value)
```

Creates a new `RsaPrivateKey` instance from the specified `ReadOnlySpan<byte>` value. Equivalent to calling the `RsaPrivateKey(ReadOnlySpan<byte>)` constructor.

### implicit operator RsaPrivateKey(ReadOnlyMemory&lt;byte&gt;)

```csharp
public static implicit operator RsaPrivateKey(ReadOnlyMemory<byte> value)
```

Creates a new `RsaPrivateKey` instance from the specified `ReadOnlyMemory<byte>` value. Equivalent to calling the `RsaPrivateKey(ReadOnlyMemory<byte>)` constructor.

### implicit operator RsaPrivateKey(ReadOnlySequence&lt;byte&gt;)

```csharp
public static implicit operator RsaPrivateKey(ReadOnlySequence<byte> value)
```

Creates a new `RsaPrivateKey` instance from the specified `ReadOnlySequence<byte>` value. Equivalent to calling the `RsaPrivateKey(ReadOnlySequence<byte>)` constructor.

## See Also

- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [RsaPublicKey](OnixLabs.Security.Cryptography.RsaPublicKey)
- [PrivateKey](OnixLabs.Security.Cryptography.PrivateKey)
- [NamedPrivateKey](OnixLabs.Security.Cryptography.NamedPrivateKey)
- [DigitalSignature](OnixLabs.Security.Cryptography.DigitalSignature)
- [IRsaPrivateKey](OnixLabs.Security.Cryptography.PrivateKeyInterfaces#irsaprivatekey-interface)
- [Private Key Interfaces](OnixLabs.Security.Cryptography.PrivateKeyInterfaces)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
