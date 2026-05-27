# Sha3Hash256 Class

Represents the FIPS 202 SHA-3 256-bit fixed-length hash algorithm.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Inheritance** | `object` → [`HashAlgorithm`](https://learn.microsoft.com/dotnet/api/system.security.cryptography.hashalgorithm) → [`Sha3`](OnixLabs.Security.Cryptography.Sha3) → `Sha3Hash256` |

## Definition

```csharp
public sealed class Sha3Hash256 : Sha3
```

## Remarks

`Sha3Hash256` implements the SHA3-256 variant of the FIPS 202 standard. It always produces a **256-bit (32-byte)** digest. The sponge rate is fixed at **136 bytes** and the domain-separation delimiter `0x06` (`HashDelimiter`) is applied during padding, as required by FIPS 202 for the fixed-length hash family.

Because the output length is baked into the constructor, the digest size cannot be changed after construction. Use [`Sha3Shake128`](OnixLabs.Security.Cryptography.Sha3Shake128) or [`Sha3Shake256`](OnixLabs.Security.Cryptography.Sha3Shake256) if a variable-length output is needed.

> **Note**
> SHA3-256 and SHAKE256 share the same sponge rate (136 bytes) but differ in their domain-separation delimiter (`0x06` vs `0x1f`) and in whether the output length is fixed or caller-controlled.

The preferred instantiation path is the static factory method [`Sha3.CreateSha3Hash256()`](OnixLabs.Security.Cryptography.Sha3#createsha3hash256). Constructing directly with `new Sha3Hash256()` is equivalent.

Because `Sha3Hash256` extends [`HashAlgorithm`](https://learn.microsoft.com/dotnet/api/system.security.cryptography.hashalgorithm), it integrates with all BCL hashing idioms: `ComputeHash`, `TransformBlock` / `TransformFinalBlock`, the `using`-disposable pattern, and [`Hash.Compute`](OnixLabs.Security.Cryptography.Hash) all work without modification.

## Examples

### Computing a SHA3-256 digest

```csharp
using OnixLabs.Security.Cryptography;

byte[] input = System.Text.Encoding.UTF8.GetBytes("Hello, World!");

using Sha3Hash256 sha3 = Sha3.CreateSha3Hash256();
byte[] hash = sha3.ComputeHash(input);

Console.WriteLine(Convert.ToHexString(hash));
// 1AF17A664E3FA8E419B8BA05C2A173169DF76162A5A286E0C405B460D478F7EF
```

### Computing a SHA3-256 digest via the Hash wrapper

```csharp
using System.Security.Cryptography;
using OnixLabs.Security.Cryptography;

byte[] input = System.Text.Encoding.UTF8.GetBytes("Hello, World!");

using HashAlgorithm sha3 = new Sha3Hash256();
Hash hash = Hash.Compute(sha3, input);

Console.WriteLine(hash); // lowercase hex, 64 characters
```

## Constructors

| Constructor | Description |
| --- | --- |
| [`Sha3Hash256()`](#sha3hash256) | Initializes a new instance of the `Sha3Hash256` class. |

---

### Sha3Hash256()

```csharp
public Sha3Hash256()
```

Initializes a new instance of the `Sha3Hash256` class, configuring the Keccak sponge with a rate of **136 bytes** and a **256-bit** output length. The sponge state is reset immediately via `Initialize`.

## See Also

- [Sha3](OnixLabs.Security.Cryptography.Sha3) — abstract base class and factory methods
- [Sha3Hash224](OnixLabs.Security.Cryptography.Sha3Hash224)
- [Sha3Hash384](OnixLabs.Security.Cryptography.Sha3Hash384)
- [Sha3Hash512](OnixLabs.Security.Cryptography.Sha3Hash512)
- [Sha3Shake128](OnixLabs.Security.Cryptography.Sha3Shake128)
- [Sha3Shake256](OnixLabs.Security.Cryptography.Sha3Shake256)
- [Hash](OnixLabs.Security.Cryptography.Hash)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
