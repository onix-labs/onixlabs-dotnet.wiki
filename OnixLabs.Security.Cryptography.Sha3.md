# Sha3 Class

Represents the abstract base class for the FIPS 202 SHA-3 family of hash algorithms, providing fixed-length digest variants (SHA3-224, SHA3-256, SHA3-384, SHA3-512) and variable-length extendable-output functions (SHAKE128, SHAKE256). All variants integrate with the BCL [HashAlgorithm](https://learn.microsoft.com/dotnet/api/system.security.cryptography.hashalgorithm) API.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Inheritance** | `object` → `HashAlgorithm` → `Sha3` |
| **Derived** | [`Sha3Hash224`](#sha3hash224), [`Sha3Hash256`](#sha3hash256), [`Sha3Hash384`](#sha3hash384), [`Sha3Hash512`](#sha3hash512), [`Sha3Shake128`](#sha3shake128-class), [`Sha3Shake256`](#sha3shake256-class) |

## Definition

```csharp
public abstract partial class Sha3 : HashAlgorithm
```

## Remarks

`Sha3` implements the Keccak-based sponge construction specified in [FIPS 202](https://csrc.nist.gov/publications/detail/fips/202/final). The sponge absorbs input in rate-sized blocks, applies the 24-round Keccak-f[1600] permutation (theta, rho-pi, chi, iota steps), and squeezes out the digest during finalisation.

Two sub-families are provided:

- **Fixed-length hash functions** — `Sha3Hash224`, `Sha3Hash256`, `Sha3Hash384`, and `Sha3Hash512` each produce a digest of a specific bit-length and use the domain-separation delimiter `0x06`. The output length is fixed at construction and cannot be changed.
- **Extendable-output functions (XOFs)** — `Sha3Shake128` and `Sha3Shake256` use the delimiter `0x1f` and accept a caller-supplied output length in bytes, so an arbitrary number of output bytes can be produced from the same input.

Because `Sha3` extends `HashAlgorithm`, all derived types integrate transparently with BCL idioms: `ComputeHash`, `TransformBlock` / `TransformFinalBlock`, and the `using`-disposable pattern all work without modification.

Static factory methods on `Sha3` (`CreateSha3Hash224`, `CreateSha3Hash256`, and so on) provide the preferred way to instantiate each variant without requiring a direct reference to the concrete type.

> **Note**
> The two protected constants [`HashDelimiter`](#hashdelimiter) and [`ShakeDelimiter`](#shakedelimiter) are exposed so that derived types can pass the correct domain-separation byte to the base constructor. They are not intended for general use.

## Examples

### Computing a SHA3-256 digest via the factory

```csharp
using OnixLabs.Security.Cryptography;

byte[] input = System.Text.Encoding.UTF8.GetBytes("Hello, World!");

using Sha3Hash256 sha3 = Sha3.CreateSha3Hash256();
byte[] hash = sha3.ComputeHash(input);

Console.WriteLine(Convert.ToHexString(hash));
// 1AF17A664E3FA8E419B8BA05C2A173169DF76162A5A286E0C405B460D478F7EF
```

### Computing a SHA3-256 digest directly from the concrete type

```csharp
using OnixLabs.Security.Cryptography;

byte[] input = System.Text.Encoding.UTF8.GetBytes("Hello, World!");

using var sha3 = new Sha3Hash256();
byte[] hash = sha3.ComputeHash(input);
```

### Producing a variable-length SHAKE128 output

SHAKE128 accepts an output length in **bytes**. The example below requests 32 bytes (256 bits) of output.

```csharp
using OnixLabs.Security.Cryptography;

byte[] input = System.Text.Encoding.UTF8.GetBytes("Hello, World!");

using Sha3Shake128 shake = Sha3.CreateSha3Shake128(length: 32);
byte[] hash = shake.ComputeHash(input);

Console.WriteLine(Convert.ToHexString(hash)); // 32 bytes of XOF output
```

## Constants

| Constant | Type | Value | Description |
| --- | --- | --- | --- |
| [`HashDelimiter`](#hashdelimiter) | `int` | `0x06` | The domain-separation delimiter for the fixed-length hash variants. |
| [`ShakeDelimiter`](#shakedelimiter) | `int` | `0x1f` | The domain-separation delimiter for the SHAKE extendable-output variants. |

### HashDelimiter

```csharp
protected const int HashDelimiter = 0x06;
```

The domain-separation delimiter byte applied during padding for the SHA3-224, SHA3-256, SHA3-384, and SHA3-512 fixed-length hash variants, as specified in FIPS 202.

### ShakeDelimiter

```csharp
protected const int ShakeDelimiter = 0x1f;
```

The domain-separation delimiter byte applied during padding for the SHAKE128 and SHAKE256 extendable-output variants, as specified in FIPS 202.

## Constructors

| Constructor | Description |
| --- | --- |
| [`Sha3(int, int, int)`](#sha3int-int-int) | Initializes a new instance of the `Sha3` class. Protected; called from derived-type constructors. |

### Sha3(int, int, int)

```csharp
protected Sha3(int rateBytes, int delimiter, int bitLength)
```

Initializes a new instance of the `Sha3` class and resets the sponge state via `Initialize`.

| Parameter | Type | Description |
| --- | --- | --- |
| `rateBytes` | `int` | The rate in bytes of the Keccak sponge state. Controls how many bytes are absorbed per permutation. |
| `delimiter` | `int` | The domain-separation delimiter byte. Pass `HashDelimiter` for the fixed-length hash variants or `ShakeDelimiter` for XOFs. |
| `bitLength` | `int` | The desired output length in bits. Stored as `HashSizeValue` and determines how many bytes are squeezed from the sponge. |

## Methods

### Static Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`CreateSha3Hash224()`](#createsha3hash224) | `Sha3Hash224` | Creates an instance of the SHA3-224 algorithm. |
| [`CreateSha3Hash256()`](#createsha3hash256) | `Sha3Hash256` | Creates an instance of the SHA3-256 algorithm. |
| [`CreateSha3Hash384()`](#createsha3hash384) | `Sha3Hash384` | Creates an instance of the SHA3-384 algorithm. |
| [`CreateSha3Hash512()`](#createsha3hash512) | `Sha3Hash512` | Creates an instance of the SHA3-512 algorithm. |
| [`CreateSha3Shake128(int)`](#createsha3shake128int) | `Sha3Shake128` | Creates an instance of the SHAKE128 extendable-output algorithm. |
| [`CreateSha3Shake256(int)`](#createsha3shake256int) | `Sha3Shake256` | Creates an instance of the SHAKE256 extendable-output algorithm. |

### Overridden HashAlgorithm Members

| Method | Returns | Description |
| --- | --- | --- |
| [`Initialize()`](#initialize) | `void` | Resets the hash algorithm to its initial state. |
| [`HashCore(byte[], int, int)`](#hashcorebyte-int-int) | `void` | Routes data written to the object into the sponge absorb phase. |
| [`HashFinal()`](#hashfinal) | `byte[]` | Finalises the hash computation and returns the digest. |

---

### CreateSha3Hash224()

```csharp
public static Sha3Hash224 CreateSha3Hash224()
```

Creates and returns a new instance of the [`Sha3Hash224`](#sha3hash224) algorithm.

**Returns** — A new `Sha3Hash224` instance ready to compute a 224-bit SHA-3 digest.

### CreateSha3Hash256()

```csharp
public static Sha3Hash256 CreateSha3Hash256()
```

Creates and returns a new instance of the [`Sha3Hash256`](#sha3hash256) algorithm.

**Returns** — A new `Sha3Hash256` instance ready to compute a 256-bit SHA-3 digest.

### CreateSha3Hash384()

```csharp
public static Sha3Hash384 CreateSha3Hash384()
```

Creates and returns a new instance of the [`Sha3Hash384`](#sha3hash384) algorithm.

**Returns** — A new `Sha3Hash384` instance ready to compute a 384-bit SHA-3 digest.

### CreateSha3Hash512()

```csharp
public static Sha3Hash512 CreateSha3Hash512()
```

Creates and returns a new instance of the [`Sha3Hash512`](#sha3hash512) algorithm.

**Returns** — A new `Sha3Hash512` instance ready to compute a 512-bit SHA-3 digest.

### CreateSha3Shake128(int)

```csharp
public static Sha3Shake128 CreateSha3Shake128(int length)
```

Creates and returns a new instance of the [`Sha3Shake128`](#sha3shake128-class) extendable-output algorithm with the specified output length.

| Parameter | Type | Description |
| --- | --- | --- |
| `length` | `int` | The desired output length of the hash in **bytes**. |

**Returns** — A new `Sha3Shake128` instance configured to produce `length` bytes of output.

### CreateSha3Shake256(int)

```csharp
public static Sha3Shake256 CreateSha3Shake256(int length)
```

Creates and returns a new instance of the [`Sha3Shake256`](#sha3shake256-class) extendable-output algorithm with the specified output length.

| Parameter | Type | Description |
| --- | --- | --- |
| `length` | `int` | The desired output length of the hash in **bytes**. |

**Returns** — A new `Sha3Shake256` instance configured to produce `length` bytes of output.

### Initialize()

```csharp
public sealed override void Initialize()
```

Resets the hash algorithm to its initial state, clearing the sponge state array, the block-size counter, and the result buffer. Called automatically by the constructor and by `HashAlgorithm` after each `ComputeHash` call.

### HashCore(byte[], int, int)

```csharp
protected override void HashCore(byte[] array, int ibStart, int cbSize)
```

Routes data written to the object into the Keccak sponge absorb phase. Input is XORed into the rate portion of the state in rate-sized chunks; a permutation is applied each time a full block accumulates. This method is called by the BCL `HashAlgorithm` infrastructure when `ComputeHash` or `TransformBlock` is used.

| Parameter | Type | Description |
| --- | --- | --- |
| `array` | `byte[]` | The input data to absorb. |
| `ibStart` | `int` | The offset into `array` at which to begin reading. |
| `cbSize` | `int` | The number of bytes to read from `array`. |

### HashFinal()

```csharp
protected override byte[] HashFinal()
```

Finalises the sponge computation. Applies FIPS 202 multi-rate padding using the configured delimiter, performs the final Keccak-f[1600] permutation(s), and squeezes the requested number of bytes from the state.

**Returns** — A `byte[]` containing the computed hash. The array length equals `HashSize / 8`.

---

## Sha3Hash224 Class

Represents the FIPS 202 SHA-3 224-bit fixed-length hash algorithm.

| | |
| --- | --- |
| **Inheritance** | `object` → `HashAlgorithm` → `Sha3` → `Sha3Hash224` |

### Definition

```csharp
public sealed class Sha3Hash224 : Sha3
```

`Sha3Hash224` always produces a **224-bit (28-byte)** digest. It uses a sponge rate of 144 bytes and the `HashDelimiter` (`0x06`) domain-separation byte as defined in FIPS 202.

### Constructors

| Constructor | Description |
| --- | --- |
| [`Sha3Hash224()`](#sha3hash224) | Initializes a new instance of the `Sha3Hash224` class. |

#### Sha3Hash224()

```csharp
public Sha3Hash224()
```

Initializes a new instance of the `Sha3Hash224` class, configuring the sponge with a rate of 144 bytes and a 224-bit output length.

---

## Sha3Hash256 Class

Represents the FIPS 202 SHA-3 256-bit fixed-length hash algorithm.

| | |
| --- | --- |
| **Inheritance** | `object` → `HashAlgorithm` → `Sha3` → `Sha3Hash256` |

### Definition

```csharp
public sealed class Sha3Hash256 : Sha3
```

`Sha3Hash256` always produces a **256-bit (32-byte)** digest. It uses a sponge rate of 136 bytes and the `HashDelimiter` (`0x06`) domain-separation byte as defined in FIPS 202.

### Constructors

| Constructor | Description |
| --- | --- |
| [`Sha3Hash256()`](#sha3hash256) | Initializes a new instance of the `Sha3Hash256` class. |

#### Sha3Hash256()

```csharp
public Sha3Hash256()
```

Initializes a new instance of the `Sha3Hash256` class, configuring the sponge with a rate of 136 bytes and a 256-bit output length.

---

## Sha3Hash384 Class

Represents the FIPS 202 SHA-3 384-bit fixed-length hash algorithm.

| | |
| --- | --- |
| **Inheritance** | `object` → `HashAlgorithm` → `Sha3` → `Sha3Hash384` |

### Definition

```csharp
public sealed class Sha3Hash384 : Sha3
```

`Sha3Hash384` always produces a **384-bit (48-byte)** digest. It uses a sponge rate of 104 bytes and the `HashDelimiter` (`0x06`) domain-separation byte as defined in FIPS 202.

### Constructors

| Constructor | Description |
| --- | --- |
| [`Sha3Hash384()`](#sha3hash384) | Initializes a new instance of the `Sha3Hash384` class. |

#### Sha3Hash384()

```csharp
public Sha3Hash384()
```

Initializes a new instance of the `Sha3Hash384` class, configuring the sponge with a rate of 104 bytes and a 384-bit output length.

---

## Sha3Hash512 Class

Represents the FIPS 202 SHA-3 512-bit fixed-length hash algorithm.

| | |
| --- | --- |
| **Inheritance** | `object` → `HashAlgorithm` → `Sha3` → `Sha3Hash512` |

### Definition

```csharp
public sealed class Sha3Hash512 : Sha3
```

`Sha3Hash512` always produces a **512-bit (64-byte)** digest. It uses a sponge rate of 72 bytes and the `HashDelimiter` (`0x06`) domain-separation byte as defined in FIPS 202.

### Constructors

| Constructor | Description |
| --- | --- |
| [`Sha3Hash512()`](#sha3hash512) | Initializes a new instance of the `Sha3Hash512` class. |

#### Sha3Hash512()

```csharp
public Sha3Hash512()
```

Initializes a new instance of the `Sha3Hash512` class, configuring the sponge with a rate of 72 bytes and a 512-bit output length.

---

## Sha3Shake128 Class

Represents the FIPS 202 SHAKE128 extendable-output function (XOF).

| | |
| --- | --- |
| **Inheritance** | `object` → `HashAlgorithm` → `Sha3` → `Sha3Shake128` |

### Definition

```csharp
public sealed class Sha3Shake128 : Sha3
```

`Sha3Shake128` is a **variable-length** XOF. Unlike the fixed-length hash variants, the output size is not predetermined; the caller specifies the desired number of output **bytes** at construction time. Any positive `length` is accepted, making SHAKE128 suitable for use cases that require an output of arbitrary size, such as key derivation. The underlying sponge rate is 168 bytes; the domain-separation delimiter is `ShakeDelimiter` (`0x1f`).

### Constructors

| Constructor | Description |
| --- | --- |
| [`Sha3Shake128(int)`](#sha3shake128int) | Initializes a new instance of the `Sha3Shake128` class with the specified output length. |

#### Sha3Shake128(int)

```csharp
public Sha3Shake128(int length)
```

Initializes a new instance of the `Sha3Shake128` class, configuring the sponge with a rate of 168 bytes and an output length of `length * 8` bits.

| Parameter | Type | Description |
| --- | --- | --- |
| `length` | `int` | The hash output length in **bytes**. |

---

## Sha3Shake256 Class

Represents the FIPS 202 SHAKE256 extendable-output function (XOF).

| | |
| --- | --- |
| **Inheritance** | `object` → `HashAlgorithm` → `Sha3` → `Sha3Shake256` |

### Definition

```csharp
public sealed class Sha3Shake256 : Sha3
```

`Sha3Shake256` is a **variable-length** XOF. Like `Sha3Shake128`, the output size is specified by the caller in bytes at construction time. SHAKE256 uses the same rate (136 bytes) as SHA3-256 but applies the SHAKE domain-separation byte (`0x1f`) and the caller-controlled output length, providing a higher security margin than SHAKE128 for applications that require it.

### Constructors

| Constructor | Description |
| --- | --- |
| [`Sha3Shake256(int)`](#sha3shake256int) | Initializes a new instance of the `Sha3Shake256` class with the specified output length. |

#### Sha3Shake256(int)

```csharp
public Sha3Shake256(int length)
```

Initializes a new instance of the `Sha3Shake256` class, configuring the sponge with a rate of 136 bytes and an output length of `length * 8` bits.

| Parameter | Type | Description |
| --- | --- | --- |
| `length` | `int` | The hash output length in **bytes**. |

---

## See Also

- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [HashAlgorithm](https://learn.microsoft.com/dotnet/api/system.security.cryptography.hashalgorithm)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
