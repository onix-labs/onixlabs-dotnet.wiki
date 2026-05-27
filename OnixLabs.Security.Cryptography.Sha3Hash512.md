# Sha3Hash512 Class

Represents the FIPS 202 SHA-3 512-bit fixed-length hash algorithm.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Inheritance** | `object` → [`HashAlgorithm`](https://learn.microsoft.com/dotnet/api/system.security.cryptography.hashalgorithm) → [`Sha3`](OnixLabs.Security.Cryptography.Sha3) → `Sha3Hash512` |

## Definition

```csharp
public sealed class Sha3Hash512 : Sha3
```

## Remarks

`Sha3Hash512` implements the SHA3-512 variant of the FIPS 202 standard. It always produces a **512-bit (64-byte)** digest. The sponge rate is fixed at **72 bytes** — the smallest rate in the SHA-3 fixed-length family, reflecting the larger capacity used to achieve 512-bit security — and the domain-separation delimiter `0x06` (`HashDelimiter`) is applied during padding.

Because the output length is baked into the constructor, the digest size cannot be changed after construction. Use [`Sha3Shake128`](OnixLabs.Security.Cryptography.Sha3Shake128) or [`Sha3Shake256`](OnixLabs.Security.Cryptography.Sha3Shake256) if a variable-length output is needed.

The preferred instantiation path is the static factory method [`Sha3.CreateSha3Hash512()`](OnixLabs.Security.Cryptography.Sha3#createsha3hash512). Constructing directly with `new Sha3Hash512()` is equivalent.

Because `Sha3Hash512` extends [`HashAlgorithm`](https://learn.microsoft.com/dotnet/api/system.security.cryptography.hashalgorithm), it integrates with all BCL hashing idioms: `ComputeHash`, `TransformBlock` / `TransformFinalBlock`, the `using`-disposable pattern, and [`Hash.Compute`](OnixLabs.Security.Cryptography.Hash) all work without modification.

## Examples

### Computing a SHA3-512 digest

```csharp
using OnixLabs.Security.Cryptography;

byte[] input = System.Text.Encoding.UTF8.GetBytes("Hello, World!");

using Sha3Hash512 sha3 = Sha3.CreateSha3Hash512();
byte[] hash = sha3.ComputeHash(input);

Console.WriteLine(Convert.ToHexString(hash)); // 128 hex characters
```

### Computing a SHA3-512 digest via the Hash wrapper

```csharp
using System.Security.Cryptography;
using OnixLabs.Security.Cryptography;

byte[] input = System.Text.Encoding.UTF8.GetBytes("Hello, World!");

using HashAlgorithm sha3 = new Sha3Hash512();
Hash hash = Hash.Compute(sha3, input);

Console.WriteLine(hash.Length); // 64
```

## Constructors

| Constructor | Description |
| --- | --- |
| [`Sha3Hash512()`](#sha3hash512) | Initializes a new instance of the `Sha3Hash512` class. |

---

### Sha3Hash512()

```csharp
public Sha3Hash512()
```

Initializes a new instance of the `Sha3Hash512` class, configuring the Keccak sponge with a rate of **72 bytes** and a **512-bit** output length. The sponge state is reset immediately via `Initialize`.

## See Also

- [Sha3](OnixLabs.Security.Cryptography.Sha3) — abstract base class and factory methods
- [Sha3Hash224](OnixLabs.Security.Cryptography.Sha3Hash224)
- [Sha3Hash256](OnixLabs.Security.Cryptography.Sha3Hash256)
- [Sha3Hash384](OnixLabs.Security.Cryptography.Sha3Hash384)
- [Sha3Shake128](OnixLabs.Security.Cryptography.Sha3Shake128)
- [Sha3Shake256](OnixLabs.Security.Cryptography.Sha3Shake256)
- [Hash](OnixLabs.Security.Cryptography.Hash)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
