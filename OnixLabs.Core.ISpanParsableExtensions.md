# ISpanParsableExtensions Class

Extension methods for [`ISpanParsable<TSelf>`](https://learn.microsoft.com/dotnet/api/system.ispanparsable-1) types, providing a throwing parse helper.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `ISpanParsableExtensions` |

## Definition

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class ISpanParsableExtensions
```

> **Note**
> This class is decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, which keeps the container class itself out of IntelliSense lists while its extension methods remain fully usable on the receiver types. Bring the methods into scope with `using OnixLabs.Core;`.

## Remarks

`ISpanParsableExtensions` exposes a `ParseOrThrow` static helper directly on the type `T` (via the generic constraint `where T : ISpanParsable<T>`), offering a concise parse-or-throw pattern without requiring a separate try/catch block.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ParseOrThrow<T>(ReadOnlySpan<char>, IFormatProvider?)`](#parseorthrowtreadonlyspanchar-iformatprovider) | `T` | Parses the specified value, or throws a `FormatException` if it cannot be parsed. |

### ParseOrThrow&lt;T&gt;(ReadOnlySpan&lt;char&gt;, IFormatProvider?)

```csharp
public static T ParseOrThrow<T>(ReadOnlySpan<char> value, IFormatProvider? provider = null)
    where T : ISpanParsable<T>
```

Tries to parse the specified `value` using `T.TryParse`, or throws a `FormatException` if the value cannot be parsed. This is a `static` member exposed on the type `T` itself.

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | `ReadOnlySpan<char>` | The value to parse. |
| `provider` | `IFormatProvider?` | An object that provides culture-specific formatting information about the value. Defaults to `null`. |

**Returns** — A new instance of `T` parsed from the specified value.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `FormatException` | The value cannot be parsed. |

```csharp
int number = int.ParseOrThrow("123"); // 123
Guid id = Guid.ParseOrThrow("00000000-0000-0000-0000-000000000000");
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.ArrayExtensions](OnixLabs.Core.ArrayExtensions)
- [OnixLabs.Core.DateTimeExtensions](OnixLabs.Core.DateTimeExtensions)
- [OnixLabs.Core.ComparableExtensions](OnixLabs.Core.ComparableExtensions)
- [OnixLabs.Core.ObjectExtensions](OnixLabs.Core.ObjectExtensions)
- [OnixLabs.Core.RandomExtensions](OnixLabs.Core.RandomExtensions)
- [OnixLabs.Core.ReadOnlySequenceExtensions](OnixLabs.Core.ReadOnlySequenceExtensions)
- [OnixLabs.Core.ReadOnlySpanExtensions](OnixLabs.Core.ReadOnlySpanExtensions)
- [OnixLabs.Core.StringExtensions](OnixLabs.Core.StringExtensions)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
