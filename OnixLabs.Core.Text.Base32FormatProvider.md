# Base32FormatProvider Class

Represents a Base-32 format provider.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → [`Enumeration<Base32FormatProvider>`](OnixLabs.Core.Enumeration) → `Base32FormatProvider` |
| **Implements** | `IEquatable<Base32FormatProvider>`, `IComparable<Base32FormatProvider>`, `IComparable`, `IFormatProvider` |

## Definition

```csharp
public sealed class Base32FormatProvider : Enumeration<Base32FormatProvider>, IFormatProvider
```

## Remarks

`Base32FormatProvider` is a [smart enumeration](OnixLabs.Core.Enumeration) that carries both the alphabet and the padding flag used by [`Base32Codec`](OnixLabs.Core.Text.Base32Codec) to encode and decode Base-32 values. It derives from [`Enumeration<Base32FormatProvider>`](OnixLabs.Core.Enumeration) and implements [`IFormatProvider`](https://learn.microsoft.com/dotnet/api/system.iformatprovider).

Ten entries are declared, covering five widely-used alphabets in both an unpadded and a padded variant. When [`IsPadded`](#ispadded) is `true`, encoded output is padded with `=` characters to a multiple of eight characters, and decoding rejects input whose length is not a multiple of eight.

Because the type derives from `Enumeration<T>`, all entries are also available through the inherited static query methods such as `GetAll`, `FromName`, and `FromValue`.

## Fields

Each alphabet is available in an unpadded and a padded variant. All fields are declared as `public static readonly Base32FormatProvider`.

| Field | Padded | Alphabet |
| --- | --- | --- |
| [`Rfc4648`](#rfc4648) | No | `ABCDEFGHIJKLMNOPQRSTUVWXYZ234567` |
| [`ZBase32`](#zbase32) | No | `ybndrfg8ejkmcpqxot1uwisza345h769` |
| [`GeoHash`](#geohash) | No | `0123456789bcdefghjkmnpqrstuvwxyz` |
| [`Crockford`](#crockford) | No | `0123456789ABCDEFGHJKMNPQRSTVWXYZ` |
| [`Base32Hex`](#base32hex) | No | `0123456789ABCDEFGHIJKLMNOPQRSTUV` |
| [`PaddedRfc4648`](#paddedrfc4648) | Yes | `ABCDEFGHIJKLMNOPQRSTUVWXYZ234567` |
| [`PaddedZBase32`](#paddedzbase32) | Yes | `ybndrfg8ejkmcpqxot1uwisza345h769` |
| [`PaddedGeoHash`](#paddedgeohash) | Yes | `0123456789bcdefghjkmnpqrstuvwxyz` |
| [`PaddedCrockford`](#paddedcrockford) | Yes | `0123456789ABCDEFGHJKMNPQRSTVWXYZ` |
| [`PaddedBase32Hex`](#paddedbase32hex) | Yes | `0123456789ABCDEFGHIJKLMNOPQRSTUV` |

### Rfc4648

```csharp
public static readonly Base32FormatProvider Rfc4648;
```

The unpadded RFC 4648 Base-32 format provider. Alphabet `ABCDEFGHIJKLMNOPQRSTUVWXYZ234567`. This is the default provider used by [`Base32Codec`](OnixLabs.Core.Text.Base32Codec).

### ZBase32

```csharp
public static readonly Base32FormatProvider ZBase32;
```

The unpadded Z-Base-32 format provider. Alphabet `ybndrfg8ejkmcpqxot1uwisza345h769`. Z-Base-32 is a human-oriented encoding designed to be easier to read and type than RFC 4648.

### GeoHash

```csharp
public static readonly Base32FormatProvider GeoHash;
```

The unpadded GeoHash Base-32 format provider. Alphabet `0123456789bcdefghjkmnpqrstuvwxyz`. Used by the GeoHash geographic coordinate system.

### Crockford

```csharp
public static readonly Base32FormatProvider Crockford;
```

The unpadded Crockford Base-32 format provider. Alphabet `0123456789ABCDEFGHJKMNPQRSTVWXYZ`. Douglas Crockford's Base-32 variant, designed for human readability by excluding ambiguous characters.

### Base32Hex

```csharp
public static readonly Base32FormatProvider Base32Hex;
```

The unpadded Base-32 Hex format provider. Alphabet `0123456789ABCDEFGHIJKLMNOPQRSTUV`. Preserves the sort order of the underlying data when the encoded strings are compared lexicographically.

### PaddedRfc4648

```csharp
public static readonly Base32FormatProvider PaddedRfc4648;
```

The padded RFC 4648 Base-32 format provider. Same alphabet as [`Rfc4648`](#rfc4648) but with `=` padding to a multiple of eight characters.

### PaddedZBase32

```csharp
public static readonly Base32FormatProvider PaddedZBase32;
```

The padded Z-Base-32 format provider. Same alphabet as [`ZBase32`](#zbase32) but with `=` padding to a multiple of eight characters.

### PaddedGeoHash

```csharp
public static readonly Base32FormatProvider PaddedGeoHash;
```

The padded GeoHash Base-32 format provider. Same alphabet as [`GeoHash`](#geohash) but with `=` padding to a multiple of eight characters.

### PaddedCrockford

```csharp
public static readonly Base32FormatProvider PaddedCrockford;
```

The padded Crockford Base-32 format provider. Same alphabet as [`Crockford`](#crockford) but with `=` padding to a multiple of eight characters.

### PaddedBase32Hex

```csharp
public static readonly Base32FormatProvider PaddedBase32Hex;
```

The padded Base-32 Hex format provider. Same alphabet as [`Base32Hex`](#base32hex) but with `=` padding to a multiple of eight characters.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [`Alphabet`](#alphabet) | `string` | Gets the Base-32 alphabet associated with the current format provider. |
| [`IsPadded`](#ispadded) | `bool` | Gets a value indicating whether the current format provider uses padding. |

### Alphabet

```csharp
public string Alphabet { get; }
```

Gets the alphabet of the current `Base32FormatProvider` instance.

### IsPadded

```csharp
public bool IsPadded { get; }
```

Gets a value indicating whether the current `Base32FormatProvider` instance uses padding. `true` if the current format provider uses padding; otherwise, `false`. When `true`, the associated [`Base32Codec`](OnixLabs.Core.Text.Base32Codec) pads encoded output to a multiple of eight characters with `=` and requires input lengths to be a multiple of eight during decoding.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`GetFormat(Type?)`](#getformattype) | `object?` | Returns the current instance when `formatType` is `typeof(Base32FormatProvider)`; otherwise, returns `null`. |

### GetFormat(Type?)

```csharp
public object? GetFormat(Type? formatType)
```

Returns the current instance when `formatType` is `typeof(Base32FormatProvider)`; otherwise, returns `null`. This is the [`IFormatProvider`](https://learn.microsoft.com/dotnet/api/system.iformatprovider) contract method that allows the format provider to be passed to any API that accepts `IFormatProvider`.

| Parameter | Type | Description |
| --- | --- | --- |
| `formatType` | `Type?` | The type of format object to obtain. |

**Returns** — The current instance if `formatType` is `typeof(Base32FormatProvider)`; otherwise, `null`.

## See Also

- [Base32Codec](OnixLabs.Core.Text.Base32Codec)
- [Base32](OnixLabs.Core.Text.Base32)
- [Base16FormatProvider](OnixLabs.Core.Text.Base16FormatProvider)
- [Base58FormatProvider](OnixLabs.Core.Text.Base58FormatProvider)
- [Base64FormatProvider](OnixLabs.Core.Text.Base64FormatProvider)
- [OnixLabs.Core.Text](OnixLabs.Core.Text)
- [OnixLabs.Core.Enumeration](OnixLabs.Core.Enumeration)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
