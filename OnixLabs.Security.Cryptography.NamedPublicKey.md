# NamedPublicKey Struct

Represents a named cryptographic public key: a [`PublicKey`](OnixLabs.Security.Cryptography.PublicKey) value paired with the name of the algorithm that produced it.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Inheritance** | `object` → [`ValueType`](https://learn.microsoft.com/en-us/dotnet/api/system.valuetype) → `NamedPublicKey` |
| **Implements** | `ICryptoPrimitive<NamedPublicKey>`, `IValueEquatable<NamedPublicKey>`, `IEquatable<NamedPublicKey>`, `IBinaryConvertible` |

## Definition

```csharp
public readonly partial record struct NamedPublicKey :
    ICryptoPrimitive<NamedPublicKey>
```

## Remarks

`NamedPublicKey` solves the same self-describing problem for asymmetric keys that [`NamedHash`](OnixLabs.Security.Cryptography.NamedHash) solves for hashes: a raw `PublicKey` alone does not carry information about the algorithm that owns it. By bundling the [`PublicKey`](#publickey) together with an [`AlgorithmName`](#algorithmname) string, `NamedPublicKey` creates a self-contained value that records which key scheme (for example, `"RSA"` or `"ECDsa"`) the key material belongs to.

The string representation produced by [`ToString()`](#tostring) uses the format:

```
<AlgorithmName>:<hex-encoded key bytes>
```

An alternative encoding (Base58, Base64, etc.) can be obtained via [`ToString(IFormatProvider)`](#tostringiformatprovider).

**Value semantics** — as a `record struct`, `NamedPublicKey` uses structural equality: two instances are equal when both their `PublicKey` and `AlgorithmName` are equal. The compiler-generated `==`, `!=`, `Equals`, `GetHashCode`, and `Deconstruct` members all follow from this.

> **Note**
> The binary-convertible methods `AsReadOnlySpan` and `AsReadOnlyMemory` delegate to the underlying `PublicKey`. When `PublicKey` is `null`, the methods return empty sequences rather than throwing `NullReferenceException`.

`NamedPublicKey` is the public-key counterpart of [`NamedPrivateKey`](OnixLabs.Security.Cryptography.NamedPrivateKey). The two types share an identical public API surface and are typically used together when a key pair needs to travel with its algorithm identity.

## Examples

### Creating a NamedPublicKey

```csharp
using OnixLabs.Security.Cryptography;

// Assume publicKey was obtained from a key-generation or export method
PublicKey publicKey = /* ... */;

NamedPublicKey named = new NamedPublicKey(publicKey, "ECDsa");

Console.WriteLine(named.AlgorithmName); // ECDsa
Console.WriteLine(named);               // ECDsa:<hex>
```

### Encoding with a custom format provider

```csharp
using OnixLabs.Core.Text;
using OnixLabs.Security.Cryptography;

// Encode the key bytes as Base58 instead of hex
string base58Form = named.ToString(Base58FormatProvider.Invariant);
// "ECDsa:<base58>"
```

### Value equality

```csharp
using OnixLabs.Security.Cryptography;

NamedPublicKey a = new NamedPublicKey(key, "RSA");
NamedPublicKey b = new NamedPublicKey(key, "RSA");

Console.WriteLine(a == b); // True — same key bytes and same algorithm name
```

## Constructors

| Constructor | Description |
| --- | --- |
| [`NamedPublicKey(PublicKey, string)`](#namedpublickeypublickey-string) | Initializes a new instance with a public key value and a string algorithm name. |

### NamedPublicKey(PublicKey, string)

```csharp
public NamedPublicKey(PublicKey publicKey, string algorithmName)
```

Initializes a new instance of the `NamedPublicKey` struct.

| Parameter | Type | Description |
| --- | --- | --- |
| `publicKey` | `PublicKey` | The underlying public key value. |
| `algorithmName` | `string` | The name of the key algorithm that was used to produce the associated public key. |

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | `publicKey` is `null`. |
| `ArgumentException` | `algorithmName` is `null`, empty, or consists only of whitespace. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`PublicKey`](#publickey) | `PublicKey` | Gets the underlying public key value. |
| [`AlgorithmName`](#algorithmname) | `string` | Gets the name of the key algorithm that produced the public key. |

### PublicKey

```csharp
public PublicKey PublicKey { get; }
```

Gets the underlying [`PublicKey`](OnixLabs.Security.Cryptography.PublicKey) value associated with this instance.

### AlgorithmName

```csharp
public string AlgorithmName { get; }
```

Gets the name of the key algorithm that was used to produce the associated public key. This is a non-null, non-empty, non-whitespace string that identifies the algorithm — for example, `"RSA"` or `"ECDsa"`.

## Methods

### Instance Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`AsReadOnlyMemory()`](#asreadonlymemory) | `ReadOnlyMemory<byte>` | Returns the underlying key bytes as a `ReadOnlyMemory<byte>`. |
| [`AsReadOnlySpan()`](#asreadonlyspan) | `ReadOnlySpan<byte>` | Returns the underlying key bytes as a `ReadOnlySpan<byte>`. |
| [`ToString()`](#tostring) | `string` | Returns the canonical `<AlgorithmName>:<hex>` string representation. |
| [`ToString(IFormatProvider)`](#tostringiformatprovider) | `string` | Returns the `<AlgorithmName>:<encoded>` string using the given format provider to encode the key bytes. |

---

### AsReadOnlyMemory()

```csharp
public ReadOnlyMemory<byte> AsReadOnlyMemory()
```

Returns the underlying key bytes as a [`ReadOnlyMemory<byte>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlymemory-1). Delegates to the wrapped [`PublicKey`](#publickey). Returns `ReadOnlyMemory<byte>.Empty` when `PublicKey` is `null`.

**Returns** — A `ReadOnlyMemory<byte>` view of the public key bytes.

---

### AsReadOnlySpan()

```csharp
public ReadOnlySpan<byte> AsReadOnlySpan()
```

Returns the underlying key bytes as a [`ReadOnlySpan<byte>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlyspan-1). Delegates to the wrapped [`PublicKey`](#publickey). Returns `ReadOnlySpan<byte>.Empty` when `PublicKey` is `null`.

**Returns** — A `ReadOnlySpan<byte>` view of the public key bytes.

---

### ToString()

```csharp
public override string ToString()
```

Returns the canonical string representation of this instance, using Base16 (lowercase hex) encoding for the key bytes.

**Returns** — A string of the form `<AlgorithmName>:<hex-encoded-key>`, for example `ECDsa:0482...`.

---

### ToString(IFormatProvider)

```csharp
public string ToString(IFormatProvider provider)
```

Returns a string representation of this instance, encoding the key bytes using the specified format provider (for example, a Base58 or Base64 provider from `OnixLabs.Core.Text`).

| Parameter | Type | Description |
| --- | --- | --- |
| `provider` | `IFormatProvider` | The format provider that controls how the key bytes are encoded. |

**Returns** — A string of the form `<AlgorithmName>:<encoded-key>`.

## Operators

| Operator | Description |
| --- | --- |
| [`operator ==`](#operator-) | Determines whether two `NamedPublicKey` values are equal. |
| [`operator !=`](#operator--1) | Determines whether two `NamedPublicKey` values are not equal. |

### operator ==

```csharp
public static bool operator ==(NamedPublicKey? left, NamedPublicKey? right)
```

Determines whether two `NamedPublicKey` values are equal. Two values are equal when both their `PublicKey` and `AlgorithmName` are equal. Synthesised by the `record struct` compiler feature and required by `IValueEquatable<NamedPublicKey>`.

### operator !=

```csharp
public static bool operator !=(NamedPublicKey? left, NamedPublicKey? right)
```

Determines whether two `NamedPublicKey` values are not equal. The negation of [`operator ==`](#operator--1).

## See Also

- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography.PublicKey](OnixLabs.Security.Cryptography.PublicKey)
- [OnixLabs.Security.Cryptography.NamedHash](OnixLabs.Security.Cryptography.NamedHash)
- [OnixLabs.Security.Cryptography.NamedPrivateKey](OnixLabs.Security.Cryptography.NamedPrivateKey)
- [OnixLabs.Core.ValueSemantics](OnixLabs.Core.ValueSemantics)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
