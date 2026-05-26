# OnixLabs.Security.Cryptography

[View on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)

Strongly typed cryptographic primitives and structures with value semantics, designed to make cryptographic operations safer and more explicit.

## Installation

```bash
dotnet add package OnixLabs.Security.Cryptography
```

## Features

- Public and private key abstractions (`PublicKey`, `PrivateKey`).
- ECDH, ECDSA, EdDSA, and RSA key implementations.
- Digital signature types (`DigitalSignature`, `DigitalSignatureAndPublicKey`).
- Cryptographic hash value types (`Hash`, `NamedHash`).
- Extensions for `HashAlgorithm`.
- Fully managed FIPS-202 SHA-3 implementation (SHA3-224/256/384/512, SHAKE128/256).
- Merkle tree implementations (`MerkleTree`, `MerkleTree<T>`).
- Cryptographic salt value type (`Salt`).
- Encrypted-in-memory secret handling (`Secret`).
- Common cryptographic primitive abstraction (`ICryptoPrimitive`).

## API Reference

All types are in the `OnixLabs.Security.Cryptography` namespace.

### Hashing

| Type | Description |
| --- | --- |
| [Hash](OnixLabs.Security.Cryptography.Hash) | An immutable, algorithm-agnostic hash value with value semantics. |
| [NamedHash](OnixLabs.Security.Cryptography.NamedHash) | A `Hash` paired with the name of the algorithm that produced it. |
| [Sha3](OnixLabs.Security.Cryptography.Sha3) | FIPS-202 SHA-3 `HashAlgorithm` implementation — SHA3-224/256/384/512 and the SHAKE128/256 extendable-output functions. |
| [MerkleTree](OnixLabs.Security.Cryptography.MerkleTree) | An immutable Merkle tree of `Hash` values, with a typed `MerkleTree<T>` variant. |

### Keys

| Type | Description |
| --- | --- |
| [PrivateKey](OnixLabs.Security.Cryptography.PrivateKey) | Abstract base for asymmetric private keys (encrypted in memory, disposable). |
| [PublicKey](OnixLabs.Security.Cryptography.PublicKey) | Abstract base for asymmetric public keys. |
| [NamedPrivateKey](OnixLabs.Security.Cryptography.NamedPrivateKey) / [NamedPublicKey](OnixLabs.Security.Cryptography.NamedPublicKey) | A key paired with its algorithm name. |
| [EcdhPrivateKey](OnixLabs.Security.Cryptography.EcdhPrivateKey) / [EcdhPublicKey](OnixLabs.Security.Cryptography.EcdhPublicKey) | Elliptic Curve Diffie-Hellman key-agreement keys. |
| [EcdsaPrivateKey](OnixLabs.Security.Cryptography.EcdsaPrivateKey) / [EcdsaPublicKey](OnixLabs.Security.Cryptography.EcdsaPublicKey) | Elliptic Curve Digital Signature Algorithm keys. |
| [EddsaPrivateKey](OnixLabs.Security.Cryptography.EddsaPrivateKey) / [EddsaPublicKey](OnixLabs.Security.Cryptography.EddsaPublicKey) | Edwards-curve Digital Signature Algorithm keys. |
| [RsaPrivateKey](OnixLabs.Security.Cryptography.RsaPrivateKey) / [RsaPublicKey](OnixLabs.Security.Cryptography.RsaPublicKey) | RSA signing keys. |

### Signatures, salts, and secrets

| Type | Description |
| --- | --- |
| [DigitalSignature](OnixLabs.Security.Cryptography.DigitalSignature) | An immutable digital signature value (with the `DigitalSignatureAndPublicKey` pair type). |
| [Salt](OnixLabs.Security.Cryptography.Salt) | A cryptographic salt value backed by random bytes. |
| [Secret](OnixLabs.Security.Cryptography.Secret) | An encrypted-in-memory, disposable secret value. |

### Abstractions, interfaces, and extensions

| Type | Description |
| --- | --- |
| [Cryptographic abstractions](OnixLabs.Security.Cryptography.CryptoAbstractions) | `ICryptoPrimitive<T>` and `IHashable`. |
| [Private key interfaces](OnixLabs.Security.Cryptography.PrivateKeyInterfaces) | Algorithm and import/export contracts for private keys. |
| [Public key interfaces](OnixLabs.Security.Cryptography.PublicKeyInterfaces) | Algorithm and import/export contracts for public keys. |
| [Extensions](OnixLabs.Security.Cryptography.Extensions) | `HashAlgorithm` and `ReadOnlySpan<byte>` extension methods. |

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
