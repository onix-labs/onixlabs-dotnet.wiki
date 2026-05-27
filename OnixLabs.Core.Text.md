# OnixLabs.Core.Text Namespace

The `OnixLabs.Core.Text` namespace provides strongly typed Base-N value types, the codecs and format providers that encode and decode them, and text-oriented extension methods.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Text` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |

## Remarks

The `Base16`, `Base32`, `Base58`, and `Base64` types wrap binary data as an immutable, strongly typed text value with value semantics, so an encoded string is modelled as a distinct type rather than a bare `string`. Each value type parses and formats through a corresponding codec and [format provider](OnixLabs.Core.Text.Codecs), which perform the actual Base-N encode and decode and honour a format string. The extension methods augment common text and binary BCL types — `Encoding`, `ReadOnlySpan<byte>`, and `StringBuilder`.

Bring the namespace into scope with `using OnixLabs.Core.Text;`.

## Types in this namespace

### Base-N value types

| Type | Description |
| --- | --- |
| [Base16](OnixLabs.Core.Text.Base16) | Strongly typed Base-16 (hexadecimal) value. |
| [Base32](OnixLabs.Core.Text.Base32) | Strongly typed Base-32 value. |
| [Base58](OnixLabs.Core.Text.Base58) | Strongly typed Base-58 value. |
| [Base64](OnixLabs.Core.Text.Base64) | Strongly typed Base-64 value. |

### Codecs, providers, and extensions

| Type | Description |
| --- | --- |
| [Codecs and providers](OnixLabs.Core.Text.Codecs) | `IBaseCodec`, `IBaseValue`, the Base-N codecs, and their format providers. |
| [Text extensions](OnixLabs.Core.Text.Extensions) | Extensions for `Encoding`, `ReadOnlySpan<byte>`, and `StringBuilder`. |

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
</content>
