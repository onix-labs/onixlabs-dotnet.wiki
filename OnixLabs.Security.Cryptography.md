# OnixLabs.Security.Cryptography

[View on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)

Strongly typed cryptographic primitives and structures with value semantics, designed to make cryptographic operations safer and more explicit.

## Installation

```bash
dotnet add package OnixLabs.Security.Cryptography
```

## Features

- Public and private key abstractions (`PublicKey`, `PrivateKey`).
- ECDH, ECDSA, and RSA key implementations.
- Digital signature types (`DigitalSignature`, `DigitalSignatureAndPublicKey`).
- Cryptographic hash value types (`Hash`, `NamedHash`).
- Extensions for `HashAlgorithm`.
- Fully managed FIPS-202 SHA-3 implementation (SHA3-224/256/384/512, SHAKE128/256).
- Merkle tree implementations (`MerkleTree`, `MerkleTree<T>`).
- Cryptographic salt value type (`Salt`).
- Encrypted-in-memory secret handling (`Secret`).
- Common cryptographic primitive abstraction (`ICryptoPrimitive`).

## Requirements

| Item | Supported |
| --- | --- |
| Target frameworks | .NET 8.0, .NET 9.0, .NET 10.0 |
| Language version | C# 14 |
| License | Apache-2.0 |

## See Also

- [Home](Home)
- [OnixLabs.Security](OnixLabs.Security)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
- [Source repository](https://github.com/onix-labs/onixlabs-dotnet)
</content>
