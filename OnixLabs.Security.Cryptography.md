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
| [Sha3](OnixLabs.Security.Cryptography.Sha3) | FIPS-202 SHA-3 `HashAlgorithm` base class. |
| [Sha3Hash224](OnixLabs.Security.Cryptography.Sha3Hash224) / [Sha3Hash256](OnixLabs.Security.Cryptography.Sha3Hash256) / [Sha3Hash384](OnixLabs.Security.Cryptography.Sha3Hash384) / [Sha3Hash512](OnixLabs.Security.Cryptography.Sha3Hash512) | Fixed-length SHA-3 hash algorithms. |
| [Sha3Shake128](OnixLabs.Security.Cryptography.Sha3Shake128) / [Sha3Shake256](OnixLabs.Security.Cryptography.Sha3Shake256) | SHAKE extendable-output functions. |
| [MerkleTree](OnixLabs.Security.Cryptography.MerkleTree) | An immutable Merkle tree of `Hash` values. |
| [MerkleTree&lt;T&gt;](OnixLabs.Security.Cryptography.MerkleTree-T) | A Merkle tree that retains its typed leaf values. |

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
| [DigitalSignature](OnixLabs.Security.Cryptography.DigitalSignature) | An immutable digital signature value. |
| [DigitalSignatureAndPublicKey](OnixLabs.Security.Cryptography.DigitalSignatureAndPublicKey) | A digital signature paired with its public key. |
| [Salt](OnixLabs.Security.Cryptography.Salt) | A cryptographic salt value backed by random bytes. |
| [Secret](OnixLabs.Security.Cryptography.Secret) | An encrypted-in-memory, disposable secret value. |

### Abstractions

| Type | Description |
| --- | --- |
| [ICryptoPrimitive&lt;T&gt;](OnixLabs.Security.Cryptography.ICryptoPrimitive) | Base contract for cryptographic primitives (value equality + binary conversion). |
| [IHashable](OnixLabs.Security.Cryptography.IHashable) | Defines computing the `Hash` of an object. |

### Private key interfaces

| Type | Description |
| --- | --- |
| [IEcdhPrivateKey](OnixLabs.Security.Cryptography.IEcdhPrivateKey) | ECDH private-key operations (shared-secret derivation). |
| [IEcdsaPrivateKey](OnixLabs.Security.Cryptography.IEcdsaPrivateKey) | ECDSA private-key signing operations. |
| [IEddsaPrivateKey](OnixLabs.Security.Cryptography.IEddsaPrivateKey) | EdDSA private-key signing operations. |
| [IRsaPrivateKey](OnixLabs.Security.Cryptography.IRsaPrivateKey) | RSA private-key signing operations. |
| [IPrivateKeyDerivable&lt;T&gt;](OnixLabs.Security.Cryptography.IPrivateKeyDerivable) | Derives the corresponding public key. |
| [IPrivateKeyExportable](OnixLabs.Security.Cryptography.IPrivateKeyExportable) | Aggregate private-key export contract. |
| [IPrivateKeyImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPrivateKeyImportable) | Aggregate private-key import contract. |
| [IPrivateKeyPemImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPrivateKeyPemImportable) | PEM (RFC 7468) private-key import. |
| [IPrivateKeyPkcs8Exportable](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8Exportable) | PKCS #8 private-key export. |
| [IPrivateKeyPkcs8Importable&lt;T&gt;](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8Importable) | PKCS #8 private-key import. |
| [IPrivateKeyPkcs8PemExportable](OnixLabs.Security.Cryptography.IPrivateKeyPkcs8PemExportable) | PKCS #8 PEM private-key export. |
| [IPrivateKeyRawExportable](OnixLabs.Security.Cryptography.IPrivateKeyRawExportable) | Raw-bytes private-key export. |
| [IPrivateKeyRawImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPrivateKeyRawImportable) | Raw-bytes private-key import. |
| [IPrivateKeyRawPemExportable](OnixLabs.Security.Cryptography.IPrivateKeyRawPemExportable) | Raw PEM private-key export. |

### Public key interfaces

| Type | Description |
| --- | --- |
| [IEcdhPublicKey](OnixLabs.Security.Cryptography.IEcdhPublicKey) | ECDH public-key marker. |
| [IEcdsaPublicKey](OnixLabs.Security.Cryptography.IEcdsaPublicKey) | ECDSA public-key verification operations. |
| [IEddsaPublicKey](OnixLabs.Security.Cryptography.IEddsaPublicKey) | EdDSA public-key verification operations. |
| [IRsaPublicKey](OnixLabs.Security.Cryptography.IRsaPublicKey) | RSA public-key verification operations. |
| [IPublicKeyExportable](OnixLabs.Security.Cryptography.IPublicKeyExportable) | Aggregate public-key export contract. |
| [IPublicKeyImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPublicKeyImportable) | Aggregate public-key import contract. |
| [IPublicKeyPemExportable](OnixLabs.Security.Cryptography.IPublicKeyPemExportable) | PEM (RFC 7468) public-key export. |
| [IPublicKeyPemImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPublicKeyPemImportable) | PEM public-key import. |
| [IPublicKeyRawExportable](OnixLabs.Security.Cryptography.IPublicKeyRawExportable) | Raw-bytes public-key export. |
| [IPublicKeyRawImportable&lt;T&gt;](OnixLabs.Security.Cryptography.IPublicKeyRawImportable) | Raw-bytes public-key import. |

### Extensions

| Type | Description |
| --- | --- |
| [HashAlgorithmExtensions](OnixLabs.Security.Cryptography.HashAlgorithmExtensions) | `HashAlgorithm` extensions that compute a `Hash`. |
| [ReadOnlySpanExtensions](OnixLabs.Security.Cryptography.ReadOnlySpanExtensions) | `ReadOnlySpan<byte>` extensions (`ToHash`, `ToSecret`). |

## Requirements

| Item | Supported |
| --- | --- |
| Target frameworks | .NET 8.0, .NET 9.0, .NET 10.0, .NET 11.0 |
| Language version | C# 15 |
| License | Apache-2.0 |

### Package Dependencies

`Pkcs8PrivateKeyInfo` is not part of the shared framework on any target, so each target framework references `System.Security.Cryptography.Pkcs` from its own runtime's servicing line.

| Package | .NET 8.0 | .NET 9.0 | .NET 10.0 | .NET 11.0 |
| --- | --- | --- | --- | --- |
| [OnixLabs.Core](OnixLabs.Core) | Same version | Same version | Same version | Same version |
| `System.Security.Cryptography.Pkcs` | 8.0.2 | 9.0.23 | 10.0.15 | 11.0.0 |

## See Also

- [Home](Home)
- [OnixLabs.Security](OnixLabs.Security)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
- [Source repository](https://github.com/onix-labs/onixlabs-dotnet)
