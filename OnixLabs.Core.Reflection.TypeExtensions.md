# TypeExtensions Class

Provides extension methods over [`System.Type`](https://learn.microsoft.com/dotnet/api/system.type) for rendering a `Type` as a C# type declaration string, with configurable formatting controlled by [`TypeDeclarationFlags`](OnixLabs.Core.Reflection.TypeDeclarationFlags).

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Reflection` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Inheritance** | `object` → `TypeExtensions` |

## Definition

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class TypeExtensions
```

Because the type is decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, the extension method is hidden from IntelliSense by default in editors that honour the attribute, though it remains fully callable.

## Remarks

`TypeExtensions` exposes a single extension method, [`GetCSharpTypeDeclaration`](#getcsharptypedeclarationtype-typedeclarationflags), which converts a `Type` into a human-readable C# type declaration string. The exact form of the output is controlled by the [`TypeDeclarationFlags`](OnixLabs.Core.Reflection.TypeDeclarationFlags) bit field passed to the method.

The default reflection name returned by `Type.Name` is often unsuitable for display: generic types carry an arity suffix (for example, ``List`1``), generic arguments are not rendered, and there is no support for C# language aliases (`int` rather than `Int32`), nullable shorthand (`int?` rather than `Nullable<Int32>`), or value tuple syntax (`(string Item1, int Item2)`). `GetCSharpTypeDeclaration` addresses these cases, producing output that resembles how the type would be written in C# source.

The actual formatting is performed by an internal type declaration formatter; only the public extension method is part of the supported surface.

> **Note**
> Several flags supersede others when combined. For example, [`UseNullableShorthandTypeNames`](OnixLabs.Core.Reflection.TypeDeclarationFlags#fields) takes precedence over [`UseGenericTypeArguments`](OnixLabs.Core.Reflection.TypeDeclarationFlags#fields) for `Nullable<T>` types, [`UseValueTupleSyntax`](OnixLabs.Core.Reflection.TypeDeclarationFlags#fields) takes precedence over [`UseGenericTypeArguments`](OnixLabs.Core.Reflection.TypeDeclarationFlags#fields) for value tuples, and [`UseValueTupleNames`](OnixLabs.Core.Reflection.TypeDeclarationFlags#fields) takes precedence over both. See [`TypeDeclarationFlags`](OnixLabs.Core.Reflection.TypeDeclarationFlags) for the full precedence rules.

## Examples

### Formatting a type declaration

```csharp
using System;
using System.Collections.Generic;
using OnixLabs.Core.Reflection;

// Simple CLR type name (the default).
string a = typeof(int).GetCSharpTypeDeclaration();                                   // "Int32"

// C# language alias.
string b = typeof(int).GetCSharpTypeDeclaration(TypeDeclarationFlags.UseAliasedTypeNames); // "int"

// Generic type with its generic arguments.
string c = typeof(List<int>).GetCSharpTypeDeclaration(TypeDeclarationFlags.UseGenericTypeArguments); // "List<Int32>"

// Fully expanded: namespace-qualified, aliased, nullable shorthand, generics and tuples.
string d = typeof(Dictionary<string, int>).GetCSharpTypeDeclaration(TypeDeclarationFlags.All);
// "System.Collections.Generic.Dictionary<string, int>"
```

### Nullable shorthand and value tuples

```csharp
using OnixLabs.Core.Reflection;

string nullable = typeof(int?).GetCSharpTypeDeclaration(
    TypeDeclarationFlags.UseNullableShorthandTypeNames | TypeDeclarationFlags.UseAliasedTypeNames);
// "int?"

string tuple = typeof((string, int)).GetCSharpTypeDeclaration(TypeDeclarationFlags.All);
// "(string Item1, int Item2)"
```

## Methods

### Extension Methods

| Method | Returns | Description |
| --- | --- | --- |
| [`GetCSharpTypeDeclaration(Type, TypeDeclarationFlags)`](#getcsharptypedeclarationtype-typedeclarationflags) | `string` | Gets the C# type declaration for the current `Type` instance. |

---

### GetCSharpTypeDeclaration(Type, TypeDeclarationFlags)

```csharp
public static string GetCSharpTypeDeclaration(this Type type, TypeDeclarationFlags flags = default)
```

Gets the type declaration for the current `Type` instance.

Depending on the specified [`TypeDeclarationFlags`](OnixLabs.Core.Reflection.TypeDeclarationFlags), this method is capable of returning type declarations including simple type names, namespace-qualified type names, aliased type names, nullable shorthand notation, generic arguments, and value tuples.

| Parameter | Type | Description |
| --- | --- | --- |
| `type` | `Type` | The current `Type` instance from which to obtain the type declaration. |
| `flags` | [`TypeDeclarationFlags`](OnixLabs.Core.Reflection.TypeDeclarationFlags) | The flags that specify how the type declaration should be formatted. Defaults to [`None`](OnixLabs.Core.Reflection.TypeDeclarationFlags#fields), which produces the simple CLR type name. |

**Returns** — The type declaration for the current `Type` instance.

**Exceptions**

| Exception | Condition |
| --- | --- |
| `ArgumentNullException` | `type` is `null`. |

## See Also

- [OnixLabs.Core.Reflection](OnixLabs.Core.Reflection) (namespace overview)
- [Home](Home)
- [TypeDeclarationFlags](OnixLabs.Core.Reflection.TypeDeclarationFlags)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
