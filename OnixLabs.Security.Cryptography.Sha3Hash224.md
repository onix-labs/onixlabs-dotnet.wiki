# Sha3Hash224 Class

Represents the FIPS 202 SHA-3 224-bit fixed-length hash algorithm.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Inheritance** | `object` → [`HashAlgorithm`](https://learn.microsoft.com/dotnet/api/system.security.cryptography.hashalgorithm) → [`Sha3`](OnixLabs.Security.Cryptography.Sha3) → `Sha3Hash224` |

## Definition

```csharp
public sealed class Sha3Hash224 : Sha3
```

## Remarks

`Sha3Hash224` implements the SHA3-224 variant of the FIPS 202 standard. It always produces a **224-bit (28-byte)** digest. The sponge rate is fixed at **144 bytes** and the domain-separation delimiter `0x06` (`HashDelimiter`) is applied during padding, as required by FIPS 202 for the fixed-length hash family.

Because the output length is baked into the constructor, the digest size cannot be changed after construction. Use [`Sha3Shake128`](OnixLabs.Security.Cryptography.Sha3Shake128) or [`Sha3Shake256`](OnixLabs.Security.Cryptography.Sha3Shake256) if a variable-length output is needed.

The preferred instantiation path is the static factory method [`Sha3.CreateSha3Hash224()`](OnixLabs.Security.Cryptography.Sha3#createsha3hash224). Constructing directly with `new Sha3Hash224()` is equivalent.

Because `Sha3Hash224` extends [`HashAlgorithm`](https://learn.microsoft.com/dotnet/api/system.security.cryptography.hashalgorithm), it integrates with all BCL hashing idioms: `ComputeHash`, `TransformBlock` / `TransformFinalBlock`, the `using`-disposable pattern, and [`Hash.Compute`](OnixLabs.Security.Cryptography.Hash) all work without modification.

## Examples

### Computing a SHA3-224 digest

```csharp
using OnixLabs.Security.Cryptography;

byte[] input = System.Text.Encoding.UTF8.GetBytes("Hello, World!");

using Sha3Hash224 sha3 = Sha3.CreateSha3Hash224();
byte[] hash = sha3.ComputeHash(input);

Console.WriteLine(Convert.ToHexString(hash));
// 853048A46D57D84357E54A763CC7C5CF01B7E2A5EA1D2B70ACB5B4C
```

### Computing a SHA3-224 digest via the Hash wrapper

```csharp
using System.Security.Cryptography;
using OnixLabs.Security.Cryptography;

byte[] input = System.Text.Encoding.UTF8.GetBytes("Hello, World!");

using HashAlgorithm sha3 = new Sha3Hash224();
Hash hash = Hash.Compute(sha3, input);

Console.WriteLine(hash); // lowercase hex, 56 characters
```

## Constructors

| Constructor | Description |
| --- | --- |
| [`Sha3Hash224()`](#sha3hash224) | Initializes a new instance of the `Sha3Hash224` class. |

---

### Sha3Hash224()

```csharp
public Sha3Hash224()
```

Initializes a new instance of the `Sha3Hash224` class, configuring the Keccak sponge with a rate of **144 bytes** and a **224-bit** output length. The sponge state is reset immediately via `Initialize`.

## See Also

- [Sha3](OnixLabs.Security.Cryptography.Sha3) — abstract base class and factory methods
- [Sha3Hash256](OnixLabs.Security.Cryptography.Sha3Hash256)
- [Sha3Hash384](OnixLabs.Security.Cryptography.Sha3Hash384)
- [Sha3Hash512](OnixLabs.Security.Cryptography.Sha3Hash512)
- [Sha3Shake128](OnixLabs.Security.Cryptography.Sha3Shake128)
- [Sha3Shake256](OnixLabs.Security.Cryptography.Sha3Shake256)
- [Hash](OnixLabs.Security.Cryptography.Hash)
- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
