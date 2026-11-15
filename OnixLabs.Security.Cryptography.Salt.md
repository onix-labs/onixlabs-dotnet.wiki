# Salt Struct

Represents a cryptographically secure random number, otherwise known as a salt value.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Inheritance** | `object` → [`ValueType`](https://learn.microsoft.com/en-us/dotnet/api/system.valuetype) → `Salt` |
| **Implements** | `ICryptoPrimitive<Salt>`, `IValueEquatable<Salt>`, `IEquatable<Salt>`, `IBinaryConvertible` |

## Definition

```csharp
public readonly partial struct Salt : ICryptoPrimitive<Salt>
```

## Remarks

`Salt` wraps an immutable byte array representing a cryptographically secure random value. Instances are constructed from existing byte data via the public constructors, or generated from a cryptographically secure random number generator via the [`Create`](#createint) and [`CreateNonZero`](#createnonzeroint) factory methods.

All constructors accept their input as `ReadOnlySpan<byte>`, `ReadOnlyMemory<byte>`, or `ReadOnlySequence<byte>` and immediately copy the provided bytes into a private array, ensuring that the `Salt` cannot be mutated after construction through an external reference.

Equality is implemented via `ICryptoPrimitive<Salt>` → `IValueEquatable<Salt>` → `IEquatable<Salt>`, and uses **constant-time byte comparison** (`CryptographicOperations.FixedTimeEquals`) to prevent timing-based side-channel attacks. Two `Salt` values are equal if and only if their underlying byte arrays have identical length and content.

`ToString()` and `ToString(IFormatProvider)` encode the underlying bytes using a base-encoded format. The default (no-argument) overload uses lowercase hexadecimal (`Base16FormatProvider.Invariant`). Passing a different `IFormatProvider` — such as `Base58FormatProvider.Bitcoin` or `Base64FormatProvider.Invariant` — selects the corresponding encoding. The `AsReadOnlySpan()` and `AsReadOnlyMemory()` members satisfy `IBinaryConvertible` and provide zero-allocation access to the underlying data.

> **Note**
> A default-initialized `Salt` (`default(Salt)`) has a `null` internal array and a `Length` of `0`. Comparisons involving a default instance are safe; two default instances are considered equal.

## Examples

### Generating a random salt

```csharp
using OnixLabs.Security.Cryptography;

// Create a 32-byte cryptographically random salt (may contain zero bytes).
Salt salt = Salt.Create(32);
Console.WriteLine(salt.Length);   // 32
Console.WriteLine(salt);          // e.g. 3a7f... (64 hex characters)

// Create a 16-byte salt that contains no zero bytes.
Salt nonZero = Salt.CreateNonZero(16);
```

### Constructing from existing bytes

```csharp
using OnixLabs.Security.Cryptography;

byte[] existing = { 0x01, 0x02, 0x03, 0x04 };
Salt salt = new Salt(existing.AsSpan());

Console.WriteLine(salt);          // 01020304
```

### Encoding with a different format provider

```csharp
using OnixLabs.Core.Text;
using OnixLabs.Security.Cryptography;

Salt salt = Salt.Create(16);

string hex    = salt.ToString(Base16FormatProvider.Invariant);
string base64 = salt.ToString(Base64FormatProvider.Invariant);

Console.WriteLine(hex);    // lowercase hex
Console.WriteLine(base64); // base-64 encoded
```

### Constant-time equality

```csharp
using OnixLabs.Security.Cryptography;

Salt a = Salt.Create(32);
Salt b = new Salt(a.AsReadOnlySpan()); // copy of the same bytes

Console.WriteLine(a == b); // True  (constant-time comparison)
Console.WriteLine(a != b); // False
```

## Static Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`Create(int)`](#createint) | `Salt` | Creates a new `Salt` of the specified length filled with cryptographically random bytes. |
| [`CreateNonZero(int)`](#createnonzeroint) | `Salt` | Creates a new `Salt` of the specified length filled with cryptographically random non-zero bytes. |

---

### Create(int)

```csharp
public static Salt Create(int length)
```

Creates a new `Salt` instance of the specified length, filled with cryptographically random bytes sourced from `RandomNumberGenerator`. The resulting bytes may include zero bytes.

| Parameter | Type | Description |
| --- | --- | --- |
| `length` | `int` | The number of random bytes to generate. |

**Returns** — A new `Salt` containing `length` cryptographically random bytes.

**Exceptions**

| Exception | Condition |
| --- | --- |
| [`ArgumentOutOfRangeException`](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception) | `length` is negative. |

---

### CreateNonZero(int)

```csharp
public static Salt CreateNonZero(int length)
```

Creates a new `Salt` instance of the specified length, filled with cryptographically random bytes that are guaranteed to be non-zero. Internally uses `RandomNumberGenerator.GetNonZeroBytes`.

| Parameter | Type | Description |
| --- | --- | --- |
| `length` | `int` | The number of random non-zero bytes to generate. |

**Returns** — A new `Salt` containing `length` cryptographically random non-zero bytes.

**Exceptions**

| Exception | Condition |
| --- | --- |
| [`ArgumentOutOfRangeException`](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception) | `length` is negative. |

## Constructors

| Constructor | Description |
| --- | --- |
| [`Salt(ReadOnlySpan<byte>)`](#saltreadonlyspanbyte) | Initializes a new instance from a `ReadOnlySpan<byte>`. |
| [`Salt(ReadOnlyMemory<byte>)`](#saltreadonlymemorybyte) | Initializes a new instance from a `ReadOnlyMemory<byte>`. |
| [`Salt(ReadOnlySequence<byte>)`](#saltreadonlysequencebyte) | Initializes a new instance from a `ReadOnlySequence<byte>`. |

---

### Salt(ReadOnlySpan&lt;byte&gt;)

```csharp
public Salt(ReadOnlySpan<byte> value)
```

Initializes a new instance of the `Salt` struct from the specified `ReadOnlySpan<byte>`. The bytes are copied into a private array; subsequent mutation of the source does not affect the `Salt`.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | [`ReadOnlySpan<byte>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlyspan-1) | The byte span from which to initialize the salt. |

---

### Salt(ReadOnlyMemory&lt;byte&gt;)

```csharp
public Salt(ReadOnlyMemory<byte> value)
```

Initializes a new instance of the `Salt` struct from the specified `ReadOnlyMemory<byte>`. The bytes are copied into a private array.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | [`ReadOnlyMemory<byte>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlymemory-1) | The byte memory from which to initialize the salt. |

---

### Salt(ReadOnlySequence&lt;byte&gt;)

```csharp
public Salt(ReadOnlySequence<byte> value)
```

Initializes a new instance of the `Salt` struct from the specified `ReadOnlySequence<byte>`. The bytes are copied into a private array.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | [`ReadOnlySequence<byte>`](https://learn.microsoft.com/en-us/dotnet/api/system.buffers.readonlysequence-1) | The byte sequence from which to initialize the salt. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Length`](#length) | `int` | Gets the length of the current `Salt` in bytes. |

### Length

```csharp
public int Length { get; }
```

Gets the number of bytes in the underlying salt value. Returns `0` for a default-initialized `Salt`.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`AsReadOnlyMemory()`](#asreadonlymemory) | `ReadOnlyMemory<byte>` | Returns the underlying bytes as a `ReadOnlyMemory<byte>`. |
| [`AsReadOnlySpan()`](#asreadonlyspan) | `ReadOnlySpan<byte>` | Returns the underlying bytes as a `ReadOnlySpan<byte>`. |
| [`Equals(Salt)`](#equalssalt) | `bool` | Determines whether this instance equals another `Salt` using constant-time comparison. |
| [`Equals(object?)`](#equalsobject) | `bool` | Determines whether this instance equals another object. |
| [`GetHashCode()`](#gethashcode) | `int` | Returns a hash code derived from the content of the underlying byte array. |
| [`ToString()`](#tostring) | `string` | Returns the underlying bytes encoded as lowercase hexadecimal. |
| [`ToString(IFormatProvider)`](#tostringiformatprovider) | `string` | Returns the underlying bytes encoded using the specified format provider. |

---

### AsReadOnlyMemory()

```csharp
public ReadOnlyMemory<byte> AsReadOnlyMemory()
```

Returns the underlying salt bytes as a [`ReadOnlyMemory<byte>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlymemory-1). Satisfies `IBinaryConvertible`.

**Returns** — A `ReadOnlyMemory<byte>` over the underlying byte array.

---

### AsReadOnlySpan()

```csharp
public ReadOnlySpan<byte> AsReadOnlySpan()
```

Returns the underlying salt bytes as a [`ReadOnlySpan<byte>`](https://learn.microsoft.com/en-us/dotnet/api/system.readonlyspan-1). Satisfies `IBinaryConvertible`.

**Returns** — A `ReadOnlySpan<byte>` over the underlying byte array.

---

### Equals(Salt)

```csharp
public bool Equals(Salt other)
```

Determines whether this instance is equal to `other` using constant-time byte comparison (`CryptographicOperations.FixedTimeEquals`). Two `Salt` values are equal when their underlying byte arrays have identical length and content. Two default-initialized values are considered equal.

| Parameter | Type | Description |
| --- | --- | --- |
| `other` | `Salt` | The value to compare with this instance. |

**Returns** — `true` if the two values are equal; otherwise, `false`.

---

### Equals(object?)

```csharp
public override bool Equals(object? obj)
```

Determines whether this instance is equal to another object.

| Parameter | Type | Description |
| --- | --- | --- |
| `obj` | `object?` | The object to compare with this instance. |

**Returns** — `true` if `obj` is a `Salt` equal to this instance; otherwise, `false`.

---

### GetHashCode()

```csharp
public override int GetHashCode()
```

Returns a hash code derived from the content of the underlying byte array. Equal values produce equal hash codes; like `HashCode`, the result is randomised per process and must not be persisted.

**Returns** — A 32-bit signed integer hash code.

---

### ToString()

```csharp
public override string ToString()
```

Returns the underlying bytes encoded as lowercase hexadecimal using `Base16FormatProvider.Invariant`.

**Returns** — A lowercase hexadecimal string representation of the salt bytes.

---

### ToString(IFormatProvider)

```csharp
public string ToString(IFormatProvider provider)
```

Returns the underlying bytes encoded using the specified format provider. Satisfies `ICryptoPrimitive<Salt>`.

| Parameter | Type | Description |
| --- | --- | --- |
| `provider` | `IFormatProvider` | The format provider that selects the base encoding, such as `Base16FormatProvider.Invariant`, `Base58FormatProvider.Bitcoin`, or `Base64FormatProvider.Invariant`. |

**Returns** — A string representation of the salt bytes in the encoding selected by `provider`.

## Operators

| Operator | Description |
| --- | --- |
| [`operator ==`](#operator-) | Determines whether two `Salt` values are equal. |
| [`operator !=`](#operator--1) | Determines whether two `Salt` values are not equal. |

### operator ==

```csharp
public static bool operator ==(Salt left, Salt right)
```

Determines whether two `Salt` values are equal. Delegates to [`Equals(Salt)`](#equalssalt), which uses constant-time comparison.

### operator !=

```csharp
public static bool operator !=(Salt left, Salt right)
```

Determines whether two `Salt` values are not equal. Returns `true` if `left` is not equal to `right`; otherwise, `false`.

## See Also

- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography.Secret](OnixLabs.Security.Cryptography.Secret)
- [OnixLabs.Security.Cryptography.Hash](OnixLabs.Security.Cryptography.Hash)
- [IValueEquatable](OnixLabs.Core.IValueEquatable)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
