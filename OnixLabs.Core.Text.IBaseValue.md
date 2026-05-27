# IBaseValue Interface

Defines a Base-N value.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Implements** | [`IBinaryConvertible`](OnixLabs.Core.IBinaryConvertible), `ISpanFormattable` |

## Definition

```csharp
public interface IBaseValue : IBinaryConvertible, ISpanFormattable
```

## Remarks

`IBaseValue` is the non-generic base contract for the Base-N value types ([`Base16`](OnixLabs.Core.Text.Base16), [`Base32`](OnixLabs.Core.Text.Base32), [`Base58`](OnixLabs.Core.Text.Base58), and [`Base64`](OnixLabs.Core.Text.Base64)). By extending [`IBinaryConvertible`](OnixLabs.Core.IBinaryConvertible) it guarantees access to the underlying bytes, and by extending `ISpanFormattable` it guarantees span-based formatting. It adds two provider-aware `ToString` overloads that let callers select the Base-N alphabet through an [`IFormatProvider`](https://learn.microsoft.com/dotnet/api/system.iformatprovider).

The strongly typed generic extension of this interface is [`IBaseValue<T>`](OnixLabs.Core.Text.IBaseValue-T), which is the contract implemented by the concrete Base-N value structs.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToString(IFormatProvider?)`](#tostringiformatprovider) | `string` | Formats the value using the specified format provider. |
| [`ToString(ReadOnlySpan<char>, IFormatProvider?)`](#tostringreadonlyspanchar-iformatprovider) | `string` | Formats the value using the specified format and format provider. |

### ToString(IFormatProvider?)

```csharp
string ToString(IFormatProvider? formatProvider);
```

Formats the value of the current instance using the specified format provider.

| Parameter | Type | Description |
| --- | --- | --- |
| `formatProvider` | `IFormatProvider?` | The provider to use to format the value. |

**Returns** — The value of the current instance formatted using the specified format provider.

### ToString(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
string ToString(ReadOnlySpan<char> format, IFormatProvider? formatProvider);
```

Formats the value of the current instance using the specified format and format provider.

| Parameter | Type | Description |
| --- | --- | --- |
| `format` | `ReadOnlySpan<char>` | The format to use. |
| `formatProvider` | `IFormatProvider?` | The provider to use to format the value. |

**Returns** — The value of the current instance formatted using the specified format and format provider.

## See Also

- [`IBaseValue<T>`](OnixLabs.Core.Text.IBaseValue-T)
- [`IBaseCodec`](OnixLabs.Core.Text.IBaseCodec)
- [`Base16`](OnixLabs.Core.Text.Base16)
- [`Base32`](OnixLabs.Core.Text.Base32)
- [`Base58`](OnixLabs.Core.Text.Base58)
- [`Base64`](OnixLabs.Core.Text.Base64)
- [`Base16FormatProvider`](OnixLabs.Core.Text.Base16FormatProvider)
- [`Base32FormatProvider`](OnixLabs.Core.Text.Base32FormatProvider)
- [`Base58FormatProvider`](OnixLabs.Core.Text.Base58FormatProvider)
- [`Base64FormatProvider`](OnixLabs.Core.Text.Base64FormatProvider)
- [`IBinaryConvertible`](OnixLabs.Core.IBinaryConvertible)
- [OnixLabs.Core.Text](OnixLabs.Core.Text)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
