# PrivateKey Class

Represents the abstract base class for all asymmetric cryptographic private keys. `EcdhPrivateKey`, `EcdsaPrivateKey`, `EddsaPrivateKey`, and `RsaPrivateKey` all derive from this class.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Inheritance** | `object` → `PrivateKey` |
| **Implements** | `ICryptoPrimitive<PrivateKey>`, `IValueEquatable<PrivateKey>`, `IEquatable<PrivateKey>`, `IBinaryConvertible`, `IDisposable` |
| **Derived** | `EcdhPrivateKey`, `EcdsaPrivateKey`, `EddsaPrivateKey`, `RsaPrivateKey` |

## Definition

```csharp
public abstract partial class PrivateKey : ICryptoPrimitive<PrivateKey>, IDisposable
```

## Remarks

`PrivateKey` is the root of the asymmetric private-key hierarchy. It holds raw key material in memory using an internal `ProtectedData` wrapper that encrypts the bytes at rest, limiting the window during which clear key bytes are accessible. The key bytes are only decrypted in-process when a subclass reads the protected `KeyData` property, and they are scrubbed when the instance is disposed.

Because the constructor is `protected`, only subclasses can instantiate `PrivateKey`. Three overloads accept `ReadOnlySpan<byte>`, `ReadOnlyMemory<byte>`, and `ReadOnlySequence<byte>` respectively; all three create a defensive internal copy so that the caller's buffer does not alias the stored key material.

Algorithm-specific capabilities — signing data, deriving shared secrets, deriving the corresponding public key, and all import/export formats — are expressed through the key interface family such as [IPrivateKeyExportable](OnixLabs.Security.Cryptography.IPrivateKeyExportable), [IPrivateKeyImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPrivateKeyImportable), and the algorithm interfaces (e.g. [IEcdsaPrivateKey](OnixLabs.Security.Cryptography.IEcdsaPrivateKey)). The concrete subclasses implement the appropriate combination of those interfaces.

`PrivateKey` implements `IDisposable`. Always dispose private-key instances (or use a `using` statement) to ensure the in-memory key bytes are zeroed promptly. Reading `KeyData` or any method that accesses it after disposal throws `ObjectDisposedException`.

Equality comparisons use `System.Security.Cryptography.CryptographicOperations.FixedTimeEquals` to avoid timing side-channels. Two instances are equal only when they share the same runtime type and identical key bytes.

`ToString()` returns a hexadecimal (Base16) encoding of the raw key bytes. An alternative encoding can be obtained by passing an `IFormatProvider` (such as a Base58 or Base64 provider) to `ToString(IFormatProvider)`. For a self-describing representation that embeds the algorithm name, call [`ToNamedPrivateKey()`](#tonamedprivatekey) to obtain a [`NamedPrivateKey`](OnixLabs.Security.Cryptography.NamedPrivateKey).

> **Note**
> `PrivateKey` uses [value semantics](OnixLabs.Core.IValueEquatable): equality and hash codes are based on the runtime type and key bytes, not reference identity. The `==` and `!=` operators are defined accordingly.

## Examples

### Creating and using an ECDSA private key

The base class is abstract; work with a concrete subclass. The example below creates a fresh key pair, signs a payload, and then disposes both keys.

```csharp
using System.Security.Cryptography;
using OnixLabs.Security.Cryptography;

// Generate a new ECDSA private key (default curve).
using EcdsaPrivateKey privateKey = EcdsaPrivateKey.Create();

// Derive the corresponding public key.
EcdsaPublicKey publicKey = privateKey.GetPublicKey();

byte[] data = System.Text.Encoding.UTF8.GetBytes("Hello, ONIXLabs!");

// Sign the data using SHA-256.
byte[] signature = privateKey.SignData(data, SHA256.Create());

// Verify the signature.
bool valid = publicKey.IsDataValid(signature, data, SHA256.Create());
Console.WriteLine(valid); // True
```

### Obtaining a self-describing named key

```csharp
using OnixLabs.Security.Cryptography;

using EcdsaPrivateKey privateKey = EcdsaPrivateKey.Create();

// Wrap in a NamedPrivateKey to carry the algorithm name alongside the key bytes.
NamedPrivateKey named = privateKey.ToNamedPrivateKey();

Console.WriteLine(named.AlgorithmName); // ECDSA
Console.WriteLine(named);               // ECDSA:<hex-encoded key bytes>
```

### Comparing keys

```csharp
using OnixLabs.Security.Cryptography;

using EcdsaPrivateKey a = EcdsaPrivateKey.Create();
using EcdsaPrivateKey b = EcdsaPrivateKey.Create();

Console.WriteLine(a == a); // True  (same instance)
Console.WriteLine(a == b); // False (different key material)
```

## Constructors

| Constructor | Description |
| --- | --- |
| [`PrivateKey(ReadOnlySpan<byte>)`](#privatekeyreadonlyspanbyte) | Initializes a new instance of the `PrivateKey` class from a span of bytes. Protected; called from a derived type's constructor. |
| [`PrivateKey(ReadOnlyMemory<byte>)`](#privatekeyreadonlymemorybyte) | Initializes a new instance of the `PrivateKey` class from a memory region. Protected; called from a derived type's constructor. |
| [`PrivateKey(ReadOnlySequence<byte>)`](#privatekeyreadonlysequencebyte) | Initializes a new instance of the `PrivateKey` class from a byte sequence. Protected; called from a derived type's constructor. |

---

### PrivateKey(ReadOnlySpan&lt;byte&gt;)

```csharp
protected PrivateKey(ReadOnlySpan<byte> keyData)
```

Initializes a new instance of the `PrivateKey` class. The provided span is copied into an internal `ProtectedData` wrapper; the span itself is not retained.

| Parameter | Type | Description |
| --- | --- | --- |
| `keyData` | `ReadOnlySpan<byte>` | The underlying key data of the cryptographic private key. |

### PrivateKey(ReadOnlyMemory&lt;byte&gt;)

```csharp
protected PrivateKey(ReadOnlyMemory<byte> keyData)
```

Initializes a new instance of the `PrivateKey` class. The provided memory region is copied into an internal `ProtectedData` wrapper; the original memory is not retained.

| Parameter | Type | Description |
| --- | --- | --- |
| `keyData` | `ReadOnlyMemory<byte>` | The underlying key data of the cryptographic private key. |

### PrivateKey(ReadOnlySequence&lt;byte&gt;)

```csharp
protected PrivateKey(ReadOnlySequence<byte> keyData)
```

Initializes a new instance of the `PrivateKey` class. The provided byte sequence is copied into an internal `ProtectedData` wrapper; the original sequence is not retained.

| Parameter | Type | Description |
| --- | --- | --- |
| `keyData` | `ReadOnlySequence<byte>` | The underlying key data of the cryptographic private key. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`KeyData`](#keydata) | `byte[]` | Gets the decrypted key bytes. Protected; accessible only to subclasses. |

---

### KeyData

```csharp
protected byte[] KeyData { get; }
```

Gets the cryptographic private key data by decrypting the in-memory `ProtectedData` store. The returned array is a fresh decryption each time the property is read; callers should minimize the lifetime of the returned array.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `PrivateKey` has been disposed. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`AsReadOnlyMemory()`](#asreadonlymemory) | `ReadOnlyMemory<byte>` | Returns the key bytes as a read-only memory region. |
| [`AsReadOnlySpan()`](#asreadonlyspan) | `ReadOnlySpan<byte>` | Returns the key bytes as a read-only span. |
| [`Dispose()`](#dispose) | `void` | Releases the in-memory key material and suppresses finalization. |
| [`Dispose(bool)`](#disposebool) | `void` | Releases managed resources when disposing deterministically. Protected; override in derived types. |
| [`Equals(PrivateKey?)`](#equalsprivatekey) | `bool` | Determines whether this key is equal to another `PrivateKey`. |
| [`Equals(object?)`](#equalsobject) | `bool` | Determines whether this key is equal to another object. |
| [`GetHashCode()`](#gethashcode) | `int` | Returns a hash code derived from the runtime type and key bytes. |
| [`ToNamedPrivateKey()`](#tonamedprivatekey) | `NamedPrivateKey` | Creates a [`NamedPrivateKey`](OnixLabs.Security.Cryptography.NamedPrivateKey) from this instance. Abstract; implemented by each concrete subclass. |
| [`ToString()`](#tostring) | `string` | Returns the Base16 (hexadecimal) representation of the key bytes. |
| [`ToString(IFormatProvider)`](#tostringiformatprovider) | `string` | Returns the key bytes encoded using the supplied format provider. |

---

### AsReadOnlyMemory()

```csharp
public ReadOnlyMemory<byte> AsReadOnlyMemory()
```

Returns the key bytes as a `ReadOnlyMemory<byte>`. The memory refers to the decrypted key data for the duration of the call.

**Returns** — A `ReadOnlyMemory<byte>` containing the cryptographic private key bytes.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `PrivateKey` has been disposed. |

### AsReadOnlySpan()

```csharp
public ReadOnlySpan<byte> AsReadOnlySpan()
```

Returns the key bytes as a `ReadOnlySpan<byte>`. The span refers to the decrypted key data for the duration of the call.

**Returns** — A `ReadOnlySpan<byte>` containing the cryptographic private key bytes.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `PrivateKey` has been disposed. |

### Dispose()

```csharp
public void Dispose()
```

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. Disposes the internal `ProtectedData` store, which zeroes and releases the encrypted key bytes, then suppresses GC finalization.

### Dispose(bool)

```csharp
protected virtual void Dispose(bool disposing)
```

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. When `disposing` is `true`, the managed `ProtectedData` store is disposed. Override this method in a derived class to release additional managed or unmanaged resources.

| Parameter | Type | Description |
| --- | --- | --- |
| `disposing` | `bool` | `true` when called from `Dispose()`; `false` when called from a finalizer. |

### Equals(PrivateKey?)

```csharp
public bool Equals(PrivateKey? other)
```

Determines whether the current instance is equal to another `PrivateKey`. Two instances are equal when they have the same runtime type and their key bytes compare equal using `CryptographicOperations.FixedTimeEquals`, which avoids timing side-channels.

**Returns** — `true` if the instances are equal; otherwise, `false`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `PrivateKey` or `other` has been disposed. |

### Equals(object?)

```csharp
public override bool Equals(object? obj)
```

Determines whether the current instance is equal to another object. Delegates to [`Equals(PrivateKey?)`](#equalsprivatekey) when `obj` is a `PrivateKey`.

**Returns** — `true` if `obj` is an equal `PrivateKey`; otherwise, `false`.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `PrivateKey` or `obj` has been disposed. |

### GetHashCode()

```csharp
public override int GetHashCode()
```

Returns a hash code for the current instance, combining the runtime type and the content of the key bytes.

**Returns** — A 32-bit signed integer hash code.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `PrivateKey` has been disposed. |

### ToNamedPrivateKey()

```csharp
public abstract NamedPrivateKey ToNamedPrivateKey()
```

Creates a new [`NamedPrivateKey`](OnixLabs.Security.Cryptography.NamedPrivateKey) from the current `PrivateKey` instance. Each concrete subclass implements this method to supply the appropriate algorithm name (for example, `"ECDSA"` or `"RSA"`).

**Returns** — A `NamedPrivateKey` pairing this instance with its algorithm name.

### ToString()

```csharp
public override string ToString()
```

Returns a string representation of the key bytes encoded as uppercase hexadecimal (Base16, invariant culture).

**Returns** — A hexadecimal string representing the cryptographic private key bytes.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `PrivateKey` has been disposed. |

### ToString(IFormatProvider)

```csharp
public string ToString(IFormatProvider provider)
```

Returns a string representation of the key bytes encoded using the supplied `IFormatProvider`. Pass a Base58, Base64, or other codec provider to obtain an alternative encoding.

| Parameter | Type | Description |
| --- | --- | --- |
| `provider` | `IFormatProvider` | The format provider that determines the output encoding. |

**Returns** — A string representing the cryptographic private key bytes in the requested encoding.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ObjectDisposedException` | The current `PrivateKey` has been disposed. |

## Operators

| Operator | Description |
| --- | --- |
| [`operator ==`](#operator-) | Determines whether two `PrivateKey` instances are equal. |
| [`operator !=`](#operator--1) | Determines whether two `PrivateKey` instances are not equal. |

---

### operator ==

```csharp
public static bool operator ==(PrivateKey? left, PrivateKey? right)
```

Performs an equality comparison between two `PrivateKey` instances. Returns `true` if `left` is equal to `right`; otherwise, `false`. Two `null` references are considered equal.

### operator !=

```csharp
public static bool operator !=(PrivateKey? left, PrivateKey? right)
```

Performs an inequality comparison between two `PrivateKey` instances. Returns `true` if `left` is not equal to `right`; otherwise, `false`.

## See Also

- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [EcdhPrivateKey](OnixLabs.Security.Cryptography.EcdhPrivateKey)
- [EcdsaPrivateKey](OnixLabs.Security.Cryptography.EcdsaPrivateKey)
- [EddsaPrivateKey](OnixLabs.Security.Cryptography.EddsaPrivateKey)
- [RsaPrivateKey](OnixLabs.Security.Cryptography.RsaPrivateKey)
- [PublicKey](OnixLabs.Security.Cryptography.PublicKey)
- [NamedPrivateKey](OnixLabs.Security.Cryptography.NamedPrivateKey)
- [IPrivateKeyExportable](OnixLabs.Security.Cryptography.IPrivateKeyExportable)
- [IPrivateKeyImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPrivateKeyImportable)
- [Value semantics](OnixLabs.Core.IValueEquatable)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
