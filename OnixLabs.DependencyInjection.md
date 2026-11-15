# OnixLabs.DependencyInjection

[View on NuGet](https://www.nuget.org/packages/OnixLabs.DependencyInjection)

Lightweight extensions for Microsoft's dependency injection abstractions, focused on reducing boilerplate and improving the configurability of service registration.

## Installation

```bash
dotnet add package OnixLabs.DependencyInjection
```

## Features

- `IServiceCollection` extensions.
- Configuration-driven service lifetime selection.
- Cleaner, more consistent registration APIs.

## API Reference

| Type | Description |
| --- | --- |
| [IServiceCollectionExtensions](OnixLabs.DependencyInjection.IServiceCollectionExtensions) | `IServiceCollection` extension methods that register keyed and unkeyed services with a configurable `ServiceLifetime` selected at the call site. |

## Requirements

| Item | Supported |
| --- | --- |
| Target frameworks | .NET 8.0, .NET 9.0, .NET 10.0, .NET 11.0 |
| Language version | C# 15 |
| License | Apache-2.0 |

### Package Dependencies

Each target framework references `Microsoft.Extensions.DependencyInjection.Abstractions` from its own runtime's servicing line. On .NET 11.0 the abstractions are part of the shared framework, so there is no package reference.

| Package | .NET 8.0 | .NET 9.0 | .NET 10.0 | .NET 11.0 |
| --- | --- | --- | --- | --- |
| [OnixLabs.Core](OnixLabs.Core) | Same version | Same version | Same version | Same version |
| `Microsoft.Extensions.DependencyInjection.Abstractions` | 8.0.2 | 9.0.23 | 10.0.15 | Shared framework (no package reference) |

## See Also

- [Home](Home)
- [OnixLabs.DependencyInjection on NuGet](https://www.nuget.org/packages/OnixLabs.DependencyInjection)
- [Source repository](https://github.com/onix-labs/onixlabs-dotnet)
