# NamedHash Struct

Represents a named cryptographic hash: a [`Hash`](OnixLabs.Security.Cryptography.Hash) value paired with the name of the algorithm that produced it.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Inheritance** | `object` → [`ValueType`](https://learn.microsoft.com/en-us/dotnet/api/system.valuetype) → `NamedHash` |
| **Implements** | `ICryptoPrimitive<NamedHash>`, `IValueEquatable<NamedHash>`, `IEquatable<NamedHash>`, `IBinaryConvertible`, `ISpanParsable<NamedHash>` |

## Definition

```csharp
public readonly partial record struct NamedHash :
    ICryptoPrimitive<NamedHash>,
    ISpanParsable<NamedHash>
```

## Remarks

`NamedHash` solves a common serialisation problem: a raw `Hash` value alone is uninterpretable without knowing which algorithm produced it. By bundling the [`Hash`](#hash) together with an [`AlgorithmName`](#algorithmname) string, `NamedHash` creates a self-describing token that can survive a round-trip through storage or a wire protocol and be validated on the other side without out-of-band metadata.

The canonical string representation — produced by [`ToString()`](#tostring) and consumed by [`Parse`](#parsestring-iformatprovider) / [`TryParse`](#tryparsestring-iformatprovider-out-namedhash) — is:

```
<AlgorithmName>:<hex-encoded hash bytes>
```

For example, a SHA-256 hash might render as `SHA256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`.

**Value semantics** — as a `record struct`, `NamedHash` uses structural equality: two instances are equal when both their `Hash` value and their `AlgorithmName` string are equal. The compiler-generated `==` and `!=` operators, `Equals`, `GetHashCode`, and `Deconstruct` all follow from this.

> **Note**
> `NamedHash` implements `ICryptoPrimitive<NamedHash>`, which transitively requires `IValueEquatable<NamedHash>` and `IBinaryConvertible`. The binary-convertible methods (`AsReadOnlySpan`, `AsReadOnlyMemory`) delegate to the underlying `Hash`, not the algorithm name.

## Examples

### Creating a NamedHash

```csharp
using System.Security.Cryptography;
using OnixLabs.Security.Cryptography;

// Compute a hash and wrap it with its algorithm name
byte[] data = System.Text.Encoding.UTF8.GetBytes("Hello, World!");
byte[] hashBytes = SHA256.HashData(data);

Hash hash = new Hash(hashBytes);
NamedHash named = new NamedHash(hash, HashAlgorithmName.SHA256);

Console.WriteLine(named.AlgorithmName); // SHA256
Console.WriteLine(named.Hash);          // (hex of hash bytes)
Console.WriteLine(named);               // SHA256:<hex>
```

### Round-tripping through a string

```csharp
using OnixLabs.Security.Cryptography;

string serialised = named.ToString(); // "SHA256:<hex>"

NamedHash restored = NamedHash.Parse(serialised);

Console.WriteLine(restored == named); // True
```

### Using a format provider for Base58

```csharp
using OnixLabs.Core.Text;
using OnixLabs.Security.Cryptography;

// Encode the hash bytes as Base58 rather than hex
string base58Form = named.ToString(Base58FormatProvider.Invariant);
```

## Constructors

| Constructor | Description |
| --- | --- |
| [`NamedHash(Hash, string)`](#namedhashhash-string) | Initializes a new instance with a hash value and a string algorithm name. |
| [`NamedHash(Hash, HashAlgorithmName)`](#namedhashhash-hashalgorithmname) | Initializes a new instance with a hash value and a `HashAlgorithmName`. |

### NamedHash(Hash, string)

```csharp
public NamedHash(Hash hash, string algorithmName)
```

Initializes a new instance of the `NamedHash` struct.

| Parameter | Type | Description |
| --- | --- | --- |
| `hash` | `Hash` | The underlying hash value. |
| `algorithmName` | `string` | The name of the hash algorithm that was used to produce the associated hash. |

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentException` | `algorithmName` is `null`, empty, or consists only of whitespace. |

### NamedHash(Hash, HashAlgorithmName)

```csharp
public NamedHash(Hash hash, HashAlgorithmName algorithmName)
```

Initializes a new instance of the `NamedHash` struct using a [`HashAlgorithmName`](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.hashalgorithmname).

| Parameter | Type | Description |
| --- | --- | --- |
| `hash` | `Hash` | The underlying hash value. |
| `algorithmName` | [`HashAlgorithmName`](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.hashalgorithmname) | The name of the hash algorithm that was used to produce the associated hash. The `Name` property of this struct is used. |

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentException` | The `Name` of `algorithmName` is `null`, empty, or consists only of whitespace. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Hash`](#hash) | `Hash` | Gets the underlying hash value. |
| [`AlgorithmName`](#algorithmname) | `string` | Gets the name of the hash algorithm that produced the hash. |

### Hash

```csharp
public Hash Hash { get; }
```

Gets the underlying [`Hash`](OnixLabs.Security.Cryptography.Hash) value associated with this instance.

### AlgorithmName

```csharp
public string AlgorithmName { get; }
```

Gets the name of the hash algorithm that was used to produce the associated hash. This is a non-null, non-empty, non-whitespace string that identifies the algorithm — for example, `"SHA256"` or `"SHA512"`.

## Methods

### Static Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Parse(string, IFormatProvider?)`](#parsestring-iformatprovider) | `NamedHash` | Parses a `string` into a `NamedHash` value. |
| [`Parse(ReadOnlySpan<char>, IFormatProvider?)`](#parsereadonlyspanchar-iformatprovider) | `NamedHash` | Parses a `ReadOnlySpan<char>` into a `NamedHash` value. |
| [`TryParse(string?, IFormatProvider?, out NamedHash)`](#tryparsestring-iformatprovider-out-namedhash) | `bool` | Tries to parse a `string` into a `NamedHash` value. |
| [`TryParse(ReadOnlySpan<char>, IFormatProvider?, out NamedHash)`](#tryparsereadonlyspanchar-iformatprovider-out-namedhash) | `bool` | Tries to parse a `ReadOnlySpan<char>` into a `NamedHash` value. |

### Instance Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`AsReadOnlyMemory()`](#asreadonlymemory) | `ReadOnlyMemory<byte>` | Returns the underlying hash bytes as a `ReadOnlyMemory<byte>`. |
| [`AsReadOnlySpan()`](#asreadonlyspan) | `ReadOnlySpan<byte>` | Returns the underlying hash bytes as a `ReadOnlySpan<byte>`. |
| [`ToString()`](#tostring) | `string` | Returns the canonical `<AlgorithmName>:<hex>` string representation. |
| [`ToString(IFormatProvider)`](#tostringiformatprovider) | `string` | Returns the `<AlgorithmName>:<encoded>` string using the given format provider to encode the hash bytes. |

---

### Parse(string, IFormatProvider?)

```csharp
public static NamedHash Parse(string value, IFormatProvider? provider = null)
```

Parses the specified `string` into a `NamedHash` value. The expected format is `<AlgorithmName>:<encoded-hash-bytes>` where the hash bytes are encoded according to `provider` (defaulting to Base16/hex when `provider` is `null`).

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string` | The string to parse. |
| `provider` | `IFormatProvider?` | A format provider that controls how the hash bytes are decoded, or `null` to use Base16 (hex). |

**Returns** — A new `NamedHash` parsed from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` does not contain a `:` separator, either segment is empty, or the hash portion cannot be decoded. |

---

### Parse(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
public static NamedHash Parse(ReadOnlySpan<char> value, IFormatProvider? provider = null)
```

Parses the specified `ReadOnlySpan<char>` into a `NamedHash` value.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | [`ReadOnlySpan<char>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlyspan-1) | The character span to parse. |
| `provider` | `IFormatProvider?` | A format provider that controls how the hash bytes are decoded, or `null` to use Base16 (hex). |

**Returns** — A new `NamedHash` parsed from `value`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | `value` does not contain a `:` separator, either segment is empty, or the hash portion cannot be decoded. |

---

### TryParse(string?, IFormatProvider?, out NamedHash)

```csharp
public static bool TryParse(string? value, IFormatProvider? provider, out NamedHash result)
```

Tries to parse the specified `string` into a `NamedHash` value.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string?` | The string to parse. |
| `provider` | `IFormatProvider?` | A format provider that controls how the hash bytes are decoded, or `null` to use Base16 (hex). |
| `result` | `out NamedHash` | On return, contains the parsed value, or the default if parsing failed. |

**Returns** — `true` if parsing succeeded; otherwise, `false`.

---

### TryParse(ReadOnlySpan&lt;char&gt;, IFormatProvider?, out NamedHash)

```csharp
public static bool TryParse(ReadOnlySpan<char> value, IFormatProvider? provider, out NamedHash result)
```

Tries to parse the specified `ReadOnlySpan<char>` into a `NamedHash` value.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | [`ReadOnlySpan<char>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlyspan-1) | The character span to parse. |
| `provider` | `IFormatProvider?` | A format provider that controls how the hash bytes are decoded, or `null` to use Base16 (hex). |
| `result` | `out NamedHash` | On return, contains the parsed value, or the default if parsing failed. |

**Returns** — `true` if parsing succeeded; otherwise, `false`.

---

### AsReadOnlyMemory()

```csharp
public ReadOnlyMemory<byte> AsReadOnlyMemory()
```

Returns the underlying hash bytes as a [`ReadOnlyMemory<byte>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlymemory-1). Delegates to the wrapped [`Hash`](#hash).

**Returns** — A `ReadOnlyMemory<byte>` view of the hash bytes.

---

### AsReadOnlySpan()

```csharp
public ReadOnlySpan<byte> AsReadOnlySpan()
```

Returns the underlying hash bytes as a [`ReadOnlySpan<byte>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlyspan-1). Delegates to the wrapped [`Hash`](#hash).

**Returns** — A `ReadOnlySpan<byte>` view of the hash bytes.

---

### ToString()

```csharp
public override string ToString()
```

Returns the canonical string representation of this instance, using Base16 (lowercase hex) encoding for the hash bytes.

**Returns** — A string of the form `<AlgorithmName>:<hex-encoded-hash>`, for example `SHA256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`.

---

### ToString(IFormatProvider)

```csharp
public string ToString(IFormatProvider provider)
```

Returns a string representation of this instance, encoding the hash bytes using the specified format provider (for example, a Base58 or Base64 provider from `OnixLabs.Core.Text`).

| Parameter | Type | Description |
| --- | --- | --- |
| `provider` | `IFormatProvider` | The format provider that controls how the hash bytes are encoded. |

**Returns** — A string of the form `<AlgorithmName>:<encoded-hash>`.

## Operators

| Operator | Description |
| --- | --- |
| [`operator ==`](#operator-) | Determines whether two `NamedHash` values are equal. |
| [`operator !=`](#operator--1) | Determines whether two `NamedHash` values are not equal. |

### operator ==

```csharp
public static bool operator ==(NamedHash? left, NamedHash? right)
```

Determines whether two `NamedHash` values are equal. Two values are equal when both their `Hash` and `AlgorithmName` are equal. Synthesised by the `record struct` compiler feature and required by `IValueEquatable<NamedHash>`.

### operator !=

```csharp
public static bool operator !=(NamedHash? left, NamedHash? right)
```

Determines whether two `NamedHash` values are not equal. The negation of [`operator ==`](#operator--1).

## See Also

- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography.Hash](OnixLabs.Security.Cryptography.Hash)
- [OnixLabs.Security.Cryptography.NamedPrivateKey](OnixLabs.Security.Cryptography.NamedPrivateKey)
- [OnixLabs.Security.Cryptography.NamedPublicKey](OnixLabs.Security.Cryptography.NamedPublicKey)
- [OnixLabs.Core.ValueSemantics](OnixLabs.Core.ValueSemantics)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
