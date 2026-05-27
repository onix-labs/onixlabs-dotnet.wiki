# Sha3Shake256 Class

Represents the FIPS 202 SHAKE256 extendable-output function (XOF).

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Inheritance** | `object` → [`HashAlgorithm`](https://learn.microsoft.com/dotnet/api/system.security.cryptography.hashalgorithm) → [`Sha3`](OnixLabs.Security.Cryptography.Sha3) → `Sha3Shake256` |

## Definition

```csharp
public sealed class Sha3Shake256 : Sha3
```

## Remarks

`Sha3Shake256` implements the SHAKE256 extendable-output function (XOF) defined in FIPS 202. Like [`Sha3Shake128`](OnixLabs.Security.Cryptography.Sha3Shake128), the output size is not predetermined; the caller specifies the desired number of output **bytes** at construction time via the `length` parameter.

Key parameters:

- **Sponge rate**: 136 bytes (same as SHA3-256)
- **Domain-separation delimiter**: `0x1f` (`ShakeDelimiter`)
- **Output length**: caller-supplied, in bytes (`length * 8` bits stored internally)

SHAKE256 uses the same rate as SHA3-256 but applies the SHAKE domain-separation byte (`0x1f`) instead of the hash delimiter (`0x06`), and the output length is caller-controlled rather than fixed. The narrower rate (compared to SHAKE128's 168 bytes) provides a higher capacity and a security strength capped at 256 bits, making SHAKE256 the preferred XOF when a higher security margin is required.

The preferred instantiation path is the static factory method [`Sha3.CreateSha3Shake256(int)`](OnixLabs.Security.Cryptography.Sha3#createsha3shake256int). Constructing directly with `new Sha3Shake256(length)` is equivalent.

Because `Sha3Shake256` extends [`HashAlgorithm`](https://learn.microsoft.com/dotnet/api/system.security.cryptography.hashalgorithm), it integrates with all BCL hashing idioms: `ComputeHash`, `TransformBlock` / `TransformFinalBlock`, the `using`-disposable pattern, and [`Hash.Compute`](OnixLabs.Security.Cryptography.Hash) all work without modification.

## Examples

### Producing 32 bytes of SHAKE256 output

```csharp
using OnixLabs.Security.Cryptography;

byte[] input = System.Text.Encoding.UTF8.GetBytes("Hello, World!");

using Sha3Shake256 shake = Sha3.CreateSha3Shake256(length: 32);
byte[] hash = shake.ComputeHash(input);

Console.WriteLine(Convert.ToHexString(hash)); // 64 hex characters (32 bytes)
```

### Producing 64 bytes of SHAKE256 output via the Hash wrapper

```csharp
using System.Security.Cryptography;
using OnixLabs.Security.Cryptography;

byte[] input = System.Text.Encoding.UTF8.GetBytes("Hello, World!");

using HashAlgorithm shake = new Sha3Shake256(length: 64);
Hash hash = Hash.Compute(shake, input);

Console.WriteLine(hash.Length); // 64
```

## Constructors

| Constructor | Description |
| --- | --- |
| [`Sha3Shake256(int)`](#sha3shake256int) | Initializes a new instance of the `Sha3Shake256` class with the specified output length. |

---

### Sha3Shake256(int)

```csharp
public Sha3Shake256(int length)
```

Initializes a new instance of the `Sha3Shake256` class, configuring the Keccak sponge with a rate of **136 bytes** and an output length of `length * 8` bits. The sponge state is reset immediately via `Initialize`.

| Parameter | Type | Description |
| --- | --- | --- |
| `length` | `int` | The desired hash output length in **bytes**. |

## See Also

- [Sha3](OnixLabs.Security.Cryptography.Sha3) — abstract base class and factory methods
- [Sha3Hash224](OnixLabs.Security.Cryptography.Sha3Hash224)
- [Sha3Hash256](OnixLabs.Security.Cryptography.Sha3Hash256)
- [Sha3Hash384](OnixLabs.Security.Cryptography.Sha3Hash384)
- [Sha3Hash512](OnixLabs.Security.Cryptography.Sha3Hash512)
- [Sha3Shake128](OnixLabs.Security.Cryptography.Sha3Shake128)
- [Hash](OnixLabs.Security.Cryptography.Hash)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
