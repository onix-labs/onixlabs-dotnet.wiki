# PreconditionInterpolatedStringHandler Struct

Represents an interpolated string handler for precondition messages, which formats the message only when the precondition fails.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `ValueType` → `PreconditionInterpolatedStringHandler` |

## Definition

```csharp
[InterpolatedStringHandler]
[EditorBrowsable(EditorBrowsableState.Never)]
public ref struct PreconditionInterpolatedStringHandler
```

> **Note**
> This struct is decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, which hides it from IntelliSense completion lists in some IDE configurations. It is used automatically by the compiler for every interpolated string passed as a precondition message; callers never construct it themselves.

## Remarks

A precondition such as `Require(found, $"Entry '{name}' not found in {typeof(T).Name}.")` would otherwise format its message on every call, including the vast majority that succeed. [`Preconditions.Check(bool, ref PreconditionInterpolatedStringHandler)`](OnixLabs.Core.Preconditions#checkbool-ref-preconditioninterpolatedstringhandler) and [`Preconditions.Require(bool, ref PreconditionInterpolatedStringHandler, string?)`](OnixLabs.Core.Preconditions#requirebool-ref-preconditioninterpolatedstringhandler-string) take their message as this handler, with `[InterpolatedStringHandlerArgument(nameof(condition))]`, so the compiler passes the condition to the handler's constructor.

When the condition is `true`, the constructor reports that nothing should be appended, so no formatting happens at all and the expressions inside the `{…}` holes are not evaluated, in the same way as `System.Diagnostics.Debug.Assert(bool)`. When the condition is `false`, the message is built with a `DefaultInterpolatedStringHandler` and used as the exception message.

Because `PreconditionInterpolatedStringHandler` is a `ref struct`, it cannot be boxed, stored in a field of a class, or captured by a lambda.

## Examples

### Lazy precondition messages

```csharp
using static OnixLabs.Core.Preconditions;

public void Withdraw(Account account, decimal amount)
{
    // When the balance is sufficient, the message is not formatted and account.Describe() is not called.
    Check(account.Balance >= amount, $"Insufficient funds in {account.Describe()} to withdraw {amount:C}.");
}
```

## Constructors

| Constructor | Description |
| --- | --- |
| [`PreconditionInterpolatedStringHandler(int, int, bool, out bool)`](#preconditioninterpolatedstringhandlerint-int-bool-out-bool) | Initializes a new handler for the specified precondition. Called by the compiler. |

---

### PreconditionInterpolatedStringHandler(int, int, bool, out bool)

```csharp
public PreconditionInterpolatedStringHandler(int literalLength, int formattedCount, bool condition, out bool shouldAppend)
```

Initializes a new instance of the `PreconditionInterpolatedStringHandler` struct.

| Parameter | Type | Description |
| --- | --- | --- |
| `literalLength` | `int` | The number of constant characters outside the interpolation expressions. |
| `formattedCount` | `int` | The number of interpolation expressions. |
| `condition` | `bool` | The precondition being checked; the message is only formatted when it is `false`. |
| `shouldAppend` | `out bool` | When this constructor returns, contains a value indicating whether the message should be formatted; `true` only when `condition` is `false`. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`AppendLiteral(string)`](#appendliteralstring) | `void` | Appends the specified literal text to the message. |
| [`AppendFormatted<T>(T)`](#appendformattedtt) | `void` | Appends the specified value to the message. |
| [`AppendFormatted<T>(T, string?)`](#appendformattedtt-string) | `void` | Appends the specified value to the message, using the specified format. |
| [`AppendFormatted<T>(T, int)`](#appendformattedtt-int) | `void` | Appends the specified value to the message, using the specified alignment. |
| [`AppendFormatted<T>(T, int, string?)`](#appendformattedtt-int-string) | `void` | Appends the specified value to the message, using the specified alignment and format. |
| [`AppendFormatted(ReadOnlySpan<char>)`](#appendformattedreadonlyspanchar) | `void` | Appends the specified characters to the message. |
| [`AppendFormatted(ReadOnlySpan<char>, int, string?)`](#appendformattedreadonlyspanchar-int-string) | `void` | Appends the specified characters to the message, using the specified alignment and format. |
| [`AppendFormatted(string?)`](#appendformattedstring) | `void` | Appends the specified string to the message. |
| [`AppendFormatted(string?, int, string?)`](#appendformattedstring-int-string) | `void` | Appends the specified string to the message, using the specified alignment and format. |
| [`AppendFormatted(object?, int, string?)`](#appendformattedobject-int-string) | `void` | Appends the specified object to the message, using the specified alignment and format. |

The compiler calls these methods only when the constructor sets `shouldAppend` to `true`. They forward to the corresponding `DefaultInterpolatedStringHandler` methods.

---

### AppendLiteral(string)

```csharp
public void AppendLiteral(string value)
```

Appends the specified literal text to the message.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string` | The literal text to append. |

### AppendFormatted&lt;T&gt;(T)

```csharp
public void AppendFormatted<T>(T value)
```

Appends the specified value to the message.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The value to append. |

### AppendFormatted&lt;T&gt;(T, string?)

```csharp
public void AppendFormatted<T>(T value, string? format)
```

Appends the specified value to the message, using the specified format.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The value to append. |
| `format` | `string?` | The format string. |

### AppendFormatted&lt;T&gt;(T, int)

```csharp
public void AppendFormatted<T>(T value, int alignment)
```

Appends the specified value to the message, using the specified alignment.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The value to append. |
| `alignment` | `int` | The minimum width; a negative value left-aligns the value. |

### AppendFormatted&lt;T&gt;(T, int, string?)

```csharp
public void AppendFormatted<T>(T value, int alignment, string? format)
```

Appends the specified value to the message, using the specified alignment and format.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `T` | The value to append. |
| `alignment` | `int` | The minimum width; a negative value left-aligns the value. |
| `format` | `string?` | The format string. |

### AppendFormatted(ReadOnlySpan&lt;char&gt;)

```csharp
public void AppendFormatted(ReadOnlySpan<char> value)
```

Appends the specified characters to the message.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The characters to append. |

### AppendFormatted(ReadOnlySpan&lt;char&gt;, int, string?)

```csharp
public void AppendFormatted(ReadOnlySpan<char> value, int alignment = 0, string? format = null)
```

Appends the specified characters to the message, using the specified alignment and format.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The characters to append. |
| `alignment` | `int` | The minimum width; a negative value left-aligns the value. |
| `format` | `string?` | The format string, which is ignored for characters. |

### AppendFormatted(string?)

```csharp
public void AppendFormatted(string? value)
```

Appends the specified string to the message.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string?` | The string to append. |

### AppendFormatted(string?, int, string?)

```csharp
public void AppendFormatted(string? value, int alignment = 0, string? format = null)
```

Appends the specified string to the message, using the specified alignment and format.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `string?` | The string to append. |
| `alignment` | `int` | The minimum width; a negative value left-aligns the value. |
| `format` | `string?` | The format string, which is ignored for strings. |

### AppendFormatted(object?, int, string?)

```csharp
public void AppendFormatted(object? value, int alignment = 0, string? format = null)
```

Appends the specified object to the message, using the specified alignment and format.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `object?` | The object to append. |
| `alignment` | `int` | The minimum width; a negative value left-aligns the value. |
| `format` | `string?` | The format string. |

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.Preconditions](OnixLabs.Core.Preconditions)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
