# SecurityTokenBuilder Class

A fluent builder that assembles a [`SecurityToken`](OnixLabs.Security.SecurityToken) of a fixed length from a configurable character set, drawing characters from a pseudo-random or cryptographically secure random number source.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Security` |
| **Assembly** | OnixLabs.Security.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Security)) |
| **Inheritance** | `object` → `SecurityTokenBuilder` |

## Definition

```csharp
public sealed class SecurityTokenBuilder
```

## Remarks

`SecurityTokenBuilder` has no public constructor. Obtain an instance from one of the static factory methods, each of which fixes the token **length** and selects the random number source:

- [`CreateSecureRandom`](#createsecurerandomint) — backed by [`RandomNumberGenerator`](https://learn.microsoft.com/dotnet/api/system.security.cryptography.randomnumbergenerator). Use this for any token that protects a real asset.
- [`CreatePseudoRandom`](#createpseudorandomint-random) — backed by [`Random`](https://learn.microsoft.com/dotnet/api/system.random). Convenient and seedable for tests and reproducible output, but **not** cryptographically secure.

After construction, call the fluent `Use…` methods to accumulate the set of characters a generated token may contain; each returns the same builder so calls can be chained. The character set is a *set* — adding the same character more than once (for example via overlapping `Use…` calls) has no additional effect. Finally, [`ToSecurityToken`](#tosecuritytoken) draws `length` characters uniformly at random from the configured set and returns the resulting [`SecurityToken`](OnixLabs.Security.SecurityToken).

> **Warning**
> [`CreatePseudoRandom`](#createpseudorandomint-random) uses [`Random`](https://learn.microsoft.com/dotnet/api/system.random), which is not cryptographically secure and produces predictable output. Do not use it to generate tokens in production — prefer [`CreateSecureRandom`](#createsecurerandomint).

Behavioural notes:

- The factory methods throw [`ArgumentOutOfRangeException`](https://learn.microsoft.com/dotnet/api/system.argumentoutofrangeexception) when `length` is negative.
- [`ToSecurityToken`](#tosecuritytoken) throws [`InvalidOperationException`](https://learn.microsoft.com/dotnet/api/system.invalidoperationexception) when no character set has been specified.
- A `length` of `0` is valid and produces an empty token (provided a character set has been specified).

## Examples

### Generating a secure alphanumeric token

```csharp
using OnixLabs.Security;

SecurityToken token = SecurityTokenBuilder
    .CreateSecureRandom(32)
    .UseAlphaNumericCharacters()
    .ToSecurityToken();
```

### Composing a custom character set

```csharp
using OnixLabs.Security;

SecurityToken token = SecurityTokenBuilder
    .CreateSecureRandom(16)
    .UseUpperCase()
    .UseDigits()
    .UseBasicSpecialCharacters()
    .ToSecurityToken();
```

### Reproducible tokens for tests

```csharp
using OnixLabs.Security;

// Seeded pseudo-random source — deterministic, NOT for production use.
SecurityToken token = SecurityTokenBuilder
    .CreatePseudoRandom(8, seed: 12345)
    .UseLowerCase()
    .ToSecurityToken();
```

## Methods

### Static Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`CreatePseudoRandom(int, Random?)`](#createpseudorandomint-random) | `SecurityTokenBuilder` | Creates a builder using a pseudo-random number provider. |
| [`CreatePseudoRandom(int, int)`](#createpseudorandomint-int) | `SecurityTokenBuilder` | Creates a builder using a pseudo-random number provider seeded with the specified value. |
| [`CreateSecureRandom(int)`](#createsecurerandomint) | `SecurityTokenBuilder` | Creates a builder using a cryptographically secure random number provider. |

### Instance Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`UseCharacters(ReadOnlySpan<char>)`](#usecharactersreadonlyspanchar) | `SecurityTokenBuilder` | Allows the specified arbitrary characters. |
| [`UseLowerCase()`](#uselowercase) | `SecurityTokenBuilder` | Allows lowercase characters. |
| [`UseUpperCase()`](#useuppercase) | `SecurityTokenBuilder` | Allows uppercase characters. |
| [`UseDigits()`](#usedigits) | `SecurityTokenBuilder` | Allows digit characters. |
| [`UseBasicSpecialCharacters()`](#usebasicspecialcharacters) | `SecurityTokenBuilder` | Allows basic special characters. |
| [`UseExtendedSpecialCharacters()`](#useextendedspecialcharacters) | `SecurityTokenBuilder` | Allows extended special characters. |
| [`UseAlphaNumericCharacters()`](#usealphanumericcharacters) | `SecurityTokenBuilder` | Allows lowercase, uppercase, and digit characters. |
| [`ToSecurityToken()`](#tosecuritytoken) | `SecurityToken` | Builds a new token from the configured character set. |

---

### CreatePseudoRandom(int, Random?)

```csharp
public static SecurityTokenBuilder CreatePseudoRandom(int length, Random? random = null)
```

Creates a new `SecurityTokenBuilder` that draws characters from a pseudo-random number provider. When `random` is `null`, a new [`Random`](https://learn.microsoft.com/dotnet/api/system.random) instance is used. **Not cryptographically secure** — see the [Remarks](#remarks).

| Parameter | Type | Description |
| --- | --- | --- |
| `length` | `int` | The desired length of the generated security token. |
| `random` | `Random?` | The underlying pseudo-random instance. Defaults to `null`, in which case a new `Random` is created. |

**Returns** — A new `SecurityTokenBuilder` instance using a pseudo-random number provider.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentOutOfRangeException` | `length` is negative. |

### CreatePseudoRandom(int, int)

```csharp
public static SecurityTokenBuilder CreatePseudoRandom(int length, int seed)
```

Creates a new `SecurityTokenBuilder` that draws characters from a pseudo-random number provider seeded with `seed`, producing deterministic output for a given seed. **Not cryptographically secure** — see the [Remarks](#remarks).

| Parameter | Type | Description |
| --- | --- | --- |
| `length` | `int` | The desired length of the generated security token. |
| `seed` | `int` | The seed for the pseudo-random number provider. |

**Returns** — A new `SecurityTokenBuilder` instance using a seeded pseudo-random number provider.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentOutOfRangeException` | `length` is negative. |

### CreateSecureRandom(int)

```csharp
public static SecurityTokenBuilder CreateSecureRandom(int length)
```

Creates a new `SecurityTokenBuilder` that draws characters from a cryptographically secure random number provider ([`RandomNumberGenerator`](https://learn.microsoft.com/dotnet/api/system.security.cryptography.randomnumbergenerator)). This is the recommended factory for production use.

| Parameter | Type | Description |
| --- | --- | --- |
| `length` | `int` | The desired length of the generated security token. |

**Returns** — A new `SecurityTokenBuilder` instance using a secure random number provider.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentOutOfRangeException` | `length` is negative. |

### UseCharacters(ReadOnlySpan&lt;char&gt;)

```csharp
public SecurityTokenBuilder UseCharacters(ReadOnlySpan<char> allowedCharacters)
```

Adds the specified arbitrary characters to the set of characters a generated token may contain. Duplicate characters are ignored.

| Parameter | Type | Description |
| --- | --- | --- |
| `allowedCharacters` | `ReadOnlySpan<char>` | The characters that are allowed as part of a generated security token. |

**Returns** — The current `SecurityTokenBuilder` instance.

### UseLowerCase()

```csharp
public SecurityTokenBuilder UseLowerCase()
```

Allows the lowercase characters `abcdefghijklmnopqrstuvwxyz` in generated tokens.

**Returns** — The current `SecurityTokenBuilder` instance.

### UseUpperCase()

```csharp
public SecurityTokenBuilder UseUpperCase()
```

Allows the uppercase characters `ABCDEFGHIJKLMNOPQRSTUVWXYZ` in generated tokens.

**Returns** — The current `SecurityTokenBuilder` instance.

### UseDigits()

```csharp
public SecurityTokenBuilder UseDigits()
```

Allows the digit characters `0123456789` in generated tokens.

**Returns** — The current `SecurityTokenBuilder` instance.

### UseBasicSpecialCharacters()

```csharp
public SecurityTokenBuilder UseBasicSpecialCharacters()
```

Allows the basic special characters `!@#$%^&*` in generated tokens.

**Returns** — The current `SecurityTokenBuilder` instance.

### UseExtendedSpecialCharacters()

```csharp
public SecurityTokenBuilder UseExtendedSpecialCharacters()
```

Allows the extended special characters ``!@#$%^&*()_+-={}[]:;"'<>,.?/~`|\`` in generated tokens.

**Returns** — The current `SecurityTokenBuilder` instance.

### UseAlphaNumericCharacters()

```csharp
public SecurityTokenBuilder UseAlphaNumericCharacters()
```

Allows alphanumeric characters in generated tokens — equivalent to calling [`UseLowerCase`](#uselowercase), [`UseUpperCase`](#useuppercase), and [`UseDigits`](#usedigits).

**Returns** — The current `SecurityTokenBuilder` instance.

### ToSecurityToken()

```csharp
public SecurityToken ToSecurityToken()
```

Builds a new [`SecurityToken`](OnixLabs.Security.SecurityToken) of the configured length, selecting each character uniformly at random from the configured character set using the builder's random number source.

**Returns** — A new [`SecurityToken`](OnixLabs.Security.SecurityToken) instance.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `InvalidOperationException` | No character set has been specified (no `Use…` method was called). |

## See Also

- [OnixLabs.Security](OnixLabs.Security)
- [Home](Home)
- [OnixLabs.Security.SecurityToken](OnixLabs.Security.SecurityToken)
- [OnixLabs.Security on NuGet](https://www.nuget.org/packages/OnixLabs.Security)
</content>
