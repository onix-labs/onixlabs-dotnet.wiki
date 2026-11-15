# DateTimeExtensions Class

Extension methods for [`DateTime`](https://learn.microsoft.com/dotnet/api/system.datetime) instances that split a `DateTime` into its date-only and time-only components.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `DateTimeExtensions` |

## Definition

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class DateTimeExtensions
```

> **Note**
> This class is decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, which keeps the container class itself out of IntelliSense lists while its extension methods remain fully usable on the receiver types. Bring the methods into scope with `using OnixLabs.Core;`.

## Remarks

`DateTimeExtensions` provides concise conversions from `DateTime` to the modern [`DateOnly`](https://learn.microsoft.com/dotnet/api/system.dateonly) and [`TimeOnly`](https://learn.microsoft.com/dotnet/api/system.timeonly) types introduced in .NET 6.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`ToDateOnly()`](#todateonly) | `DateOnly` | Obtains a `DateOnly` from the current `DateTime`. |
| [`ToTimeOnly()`](#totimeonly) | `TimeOnly` | Obtains a `TimeOnly` from the current `DateTime`. |

### ToDateOnly()

```csharp
public DateOnly ToDateOnly()
```

Obtains a [`DateOnly`](https://learn.microsoft.com/dotnet/api/system.dateonly) instance from the current `DateTime` instance.

**Returns** — The `DateOnly` instance obtained from the current `DateTime`.

### ToTimeOnly()

```csharp
public TimeOnly ToTimeOnly()
```

Obtains a [`TimeOnly`](https://learn.microsoft.com/dotnet/api/system.timeonly) instance from the current `DateTime` instance.

**Returns** — The `TimeOnly` instance obtained from the current `DateTime`.

```csharp
DateTime now = new(2026, 5, 26, 14, 30, 0);
DateOnly date = now.ToDateOnly(); // 2026-05-26
TimeOnly time = now.ToTimeOnly(); // 14:30
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.ArrayExtensions](OnixLabs.Core.ArrayExtensions)
- [OnixLabs.Core.ComparableExtensions](OnixLabs.Core.ComparableExtensions)
- [OnixLabs.Core.ISpanParsableExtensions](OnixLabs.Core.ISpanParsableExtensions)
- [OnixLabs.Core.ObjectExtensions](OnixLabs.Core.ObjectExtensions)
- [OnixLabs.Core.RandomExtensions](OnixLabs.Core.RandomExtensions)
- [OnixLabs.Core.ReadOnlySequenceExtensions](OnixLabs.Core.ReadOnlySequenceExtensions)
- [OnixLabs.Core.ReadOnlySpanExtensions](OnixLabs.Core.ReadOnlySpanExtensions)
- [OnixLabs.Core.StringExtensions](OnixLabs.Core.StringExtensions)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
