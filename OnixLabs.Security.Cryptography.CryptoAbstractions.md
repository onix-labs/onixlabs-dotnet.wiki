# Cryptographic Abstractions

Two foundational interfaces — `ICryptoPrimitive<T>` and `IHashable` — that establish the shared behavioral contract for all cryptographic value types and hash-producing data structures in `OnixLabs.Security.Cryptography`.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

## Remarks

Every concrete cryptographic primitive in the library — `Hash`, `DigitalSignature`, `Secret`, `PrivateKey`, `PublicKey`, and so on — implements [`ICryptoPrimitive<T>`](#icryptoprimitivet-interface). The interface composes [value semantics](OnixLabs.Core.ValueSemantics) and [binary conversion](OnixLabs.Core.BinaryConvertible) into a single contract, so any type that bears it is guaranteed to support typed equality operators, a binary representation as both `ReadOnlySpan<byte>` and `ReadOnlyMemory<byte>`, and a format-provider-aware `ToString` overload.

[`IHashable`](#ihashable-interface) is an orthogonal contract used by types whose content can be hashed — most notably the cryptographic primitive types themselves, but also user-defined data structures that want to participate in hash-based workflows. Because it accepts a `HashAlgorithm` parameter, the caller controls which algorithm is used, keeping the interface algorithm-agnostic.

The two interfaces are independent: a type may implement `IHashable` without implementing `ICryptoPrimitive<T>`, and vice versa.

---

## ICryptoPrimitive&lt;T&gt; Interface

Defines a cryptographic primitive with value semantics, binary convertibility, and format-provider-aware string representation.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |
| **Implements** | [`IValueEquatable<T>`](OnixLabs.Core.ValueSemantics), [`IBinaryConvertible`](OnixLabs.Core.BinaryConvertible) |

### Definition

```csharp
public interface ICryptoPrimitive<T> : IValueEquatable<T>, IBinaryConvertible
    where T : ICryptoPrimitive<T>
```

### Type Parameters

| Parameter | Description |
| --- | --- |
| `T` | The underlying type of the cryptographic primitive. The self-referential constraint `where T : ICryptoPrimitive<T>` is the [curiously recurring template pattern](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern), which binds the equality operators inherited from `IValueEquatable<T>` to the concrete implementing type. |

### Remarks

`ICryptoPrimitive<T>` composes three capabilities:

- **Value equality** — from [`IValueEquatable<T>`](OnixLabs.Core.ValueSemantics): the `==` and `!=` operators, plus the `IEquatable<T>.Equals(T?)` method. Two primitive instances with identical byte content compare as equal regardless of reference.
- **Binary conversion** — from [`IBinaryConvertible`](OnixLabs.Core.BinaryConvertible): `AsReadOnlySpan()` and `AsReadOnlyMemory()` expose the raw bytes without forcing a `byte[]` allocation.
- **Format-aware formatting** — the single member declared directly on this interface, `ToString(IFormatProvider)`, allows the caller to supply a culture or custom `IFormatProvider` when formatting the primitive as a string.

An implementing type must also supply operator bodies, override `object.Equals` and `object.GetHashCode`, and implement `IEquatable<T>.Equals(T?)` so that equality is consistent across all call paths.

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`ToString(IFormatProvider)`](#tostringiformatprovider) | `string` | Returns a string representation of the current object using the specified format provider. |

#### ToString(IFormatProvider)

```csharp
string ToString(IFormatProvider provider);
```

Returns a `string` that represents the current object, formatted according to the specified provider.

| Parameter | Type | Description |
| --- | --- | --- |
| `provider` | `IFormatProvider` | The format provider used to determine the format of the returned string. |

**Returns** — A `string` representing the current object, formatted by `provider`.

---

## IHashable Interface

Defines a mechanism for computing the [`Hash`](OnixLabs.Security.Cryptography.Hash) of a data structure.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security.Cryptography` |
| **Assembly** | OnixLabs.Security.Cryptography.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)) |

### Definition

```csharp
public interface IHashable
{
    Hash ComputeHash(HashAlgorithm algorithm);
}
```

### Remarks

`IHashable` is a single-member interface. It deliberately accepts a `HashAlgorithm` rather than naming a fixed algorithm so that the hashing policy is decided by the caller: the same object can be hashed with SHA-256, SHA-512, or any other `HashAlgorithm`-derived type without the implementing type needing to change.

The return type is [`Hash`](OnixLabs.Security.Cryptography.Hash), the library's own cryptographic-hash value type, which itself implements [`ICryptoPrimitive<Hash>`](#icryptoprimitivet-interface). This means the computed hash inherits value semantics and binary conversion automatically.

Any user-defined type that can meaningfully produce a hash of its state — a message, a document, a composite object — can implement `IHashable` to expose that capability through a uniform API.

### Members

| Member | Returns | Description |
| --- | --- | --- |
| [`ComputeHash(HashAlgorithm)`](#computehashhashalgorithm) | [`Hash`](OnixLabs.Security.Cryptography.Hash) | Computes the hash of the current object using the specified algorithm. |

#### ComputeHash(HashAlgorithm)

```csharp
Hash ComputeHash(HashAlgorithm algorithm);
```

Computes the [`Hash`](OnixLabs.Security.Cryptography.Hash) of the current object.

| Parameter | Type | Description |
| --- | --- | --- |
| `algorithm` | `HashAlgorithm` | The `HashAlgorithm` used to compute the hash. |

**Returns** — The computed [`Hash`](OnixLabs.Security.Cryptography.Hash) of the current object.

---

## See Also

- [OnixLabs.Security.Cryptography](OnixLabs.Security.Cryptography)
- [Home](Home)
- [Private Key Interfaces](OnixLabs.Security.Cryptography.PrivateKeyInterfaces)
- [Public Key Interfaces](OnixLabs.Security.Cryptography.PublicKeyInterfaces)
- [Value semantics](OnixLabs.Core.ValueSemantics)
- [Binary conversion](OnixLabs.Core.BinaryConvertible)
- [OnixLabs.Security.Cryptography on NuGet](https://www.nuget.org/packages/OnixLabs.Security.Cryptography)
