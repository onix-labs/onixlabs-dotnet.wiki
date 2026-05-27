# OnixLabs.Core.Reflection Namespace

The `OnixLabs.Core.Reflection` namespace provides reflection helpers for rendering CLR types as C# type-declaration strings.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Reflection` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |

## Remarks

[`TypeExtensions`](OnixLabs.Core.Reflection.TypeExtensions) converts a [`Type`](https://learn.microsoft.com/dotnet/api/system.type) into a human-readable C# type-declaration string — resolving generic arity suffixes, rendering generic arguments, and applying C# language aliases, nullable shorthand, and value-tuple syntax. The exact output is controlled by the [`TypeDeclarationFlags`](OnixLabs.Core.Reflection.TypeDeclarationFlags) bit field.

Bring the namespace into scope with `using OnixLabs.Core.Reflection;`.

## Types in this namespace

| Type | Description |
| --- | --- |
| [TypeExtensions](OnixLabs.Core.Reflection.TypeExtensions) | Extension methods over `System.Type` for rendering a type as a C# type-declaration string. |
| [TypeDeclarationFlags](OnixLabs.Core.Reflection.TypeDeclarationFlags) | A `[Flags]` enum that configures how `GetCSharpTypeDeclaration` formats its output. |

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
</content>
