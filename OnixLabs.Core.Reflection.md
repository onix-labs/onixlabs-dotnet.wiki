# OnixLabs.Core.Reflection Namespace

The `OnixLabs.Core.Reflection` namespace provides reflection helpers for rendering CLR types as C# type-declaration strings. It contains the `TypeExtensions` extension class and the [`TypeDeclarationFlags`](#typedeclarationflags-enum) enum that configures it.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Reflection` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |

## Types in this namespace

| Type | Description |
| --- | --- |
| [`TypeExtensions`](#typeextensions) | Extension methods over `System.Type` for rendering a type as a C# type-declaration string. |
| [`TypeDeclarationFlags`](#typedeclarationflags-enum) | Bit-field enum that configures how `GetCSharpTypeDeclaration` formats its output. |

## TypeExtensions

Provides extension methods over [`System.Type`](https://learn.microsoft.com/dotnet/api/system.type) for rendering a `Type` as a C# type declaration string, with configurable formatting controlled by [`TypeDeclarationFlags`](#typedeclarationflags-enum).

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public static class TypeExtensions
```

## Remarks

`TypeExtensions` exposes a single extension method, [`GetCSharpTypeDeclaration`](#getcsharptypedeclarationtype-typedeclarationflags), which converts a `Type` into a human-readable C# type declaration string. The exact form of the output is controlled by the [`TypeDeclarationFlags`](#typedeclarationflags-enum) bit field passed to the method.

The default reflection name returned by `Type.Name` is often unsuitable for display: generic types carry an arity suffix (for example, `List`1`), generic arguments are not rendered, and there is no support for C# language aliases (`int` rather than `Int32`), nullable shorthand (`int?` rather than `Nullable<Int32>`), or value tuple syntax (`(string Item1, int Item2)`). `GetCSharpTypeDeclaration` addresses these cases, producing output that resembles how the type would be written in C# source.

The actual formatting is performed by an internal type declaration formatter; only the public extension method is part of the supported surface. Because the type is decorated with `[EditorBrowsable(EditorBrowsableState.Never)]`, the extension method is hidden from IntelliSense by default in editors that honour the attribute, though it remains fully callable.

> **Note**
> Several flags supersede others when combined. For example, [`UseNullableShorthandTypeNames`](#typedeclarationflags-enum) takes precedence over [`UseGenericTypeArguments`](#typedeclarationflags-enum) for `Nullable<T>` types, [`UseValueTupleSyntax`](#typedeclarationflags-enum) takes precedence over [`UseGenericTypeArguments`](#typedeclarationflags-enum) for value tuples, and [`UseValueTupleNames`](#typedeclarationflags-enum) takes precedence over both. See the [`TypeDeclarationFlags`](#typedeclarationflags-enum) section for the full precedence rules.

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

Depending on the specified [`TypeDeclarationFlags`](#typedeclarationflags-enum), this method is capable of returning type declarations including simple type names, namespace-qualified type names, aliased type names, nullable shorthand notation, generic arguments, and value tuples.

| Parameter | Type | Description |
| --- | --- | --- |
| `type` | `Type` | The current `Type` instance from which to obtain the type declaration. |
| `flags` | [`TypeDeclarationFlags`](#typedeclarationflags-enum) | The flags that specify how the type declaration should be formatted. Defaults to [`None`](#typedeclarationflags-enum), which produces the simple CLR type name. |

**Returns** — The type declaration for the current `Type` instance.

## TypeDeclarationFlags Enum

Specifies flags that control how a type name is formatted by [`GetCSharpTypeDeclaration`](#getcsharptypedeclarationtype-typedeclarationflags).

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core.Reflection` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |

### Definition

```csharp
[Flags]
public enum TypeDeclarationFlags
```

This is a [`[Flags]`](https://learn.microsoft.com/dotnet/api/system.flagsattribute) enumeration, so its members can be combined with the bitwise OR (`|`) operator to control multiple aspects of the output simultaneously.

### Members

| Member | Value | Description |
| --- | --- | --- |
| `None` | `0` | No type name arguments are applied. Only simple CLR type names are used, excluding generic type arguments and tuple syntax. |
| `UseNamespaceQualifiedTypeNames` | `1` | Namespace-qualified CLR type names are used where applicable. If the namespace-qualified name is not available, the type's simple CLR type name is used instead. |
| `UseAliasedTypeNames` | `2` | Type alias names (for example, `int`, `string`, `bool`) are used where applicable. Supersedes `UseNamespaceQualifiedTypeNames`: if an alias is not available, the namespace-qualified name is used when `UseNamespaceQualifiedTypeNames` is set; otherwise the simple CLR type name is used. |
| `UseNullableShorthandTypeNames` | `4` | `Nullable<T>` types are formatted using nullable shorthand syntax (for example, `int?`). Supersedes `UseGenericTypeArguments`. |
| `UseGenericTypeArguments` | `8` | If a type is generic, it is formatted with its generic type arguments (for example, `List<Int32>`). |
| `UseValueTupleSyntax` | `16` | `ValueTuple` types are formatted using tuple syntax (for example, `(String, Int32)`). Supersedes `UseGenericTypeArguments`. |
| `UseValueTupleNames` | `32` | `ValueTuple` types are formatted using tuple element names where applicable (for example, `(String Item1, Int32 Item2)`). Supersedes `UseValueTupleSyntax` and `UseGenericTypeArguments`. |
| `All` | `63` | All type name flags are set. Equivalent to `UseNamespaceQualifiedTypeNames | UseAliasedTypeNames | UseNullableShorthandTypeNames | UseGenericTypeArguments | UseValueTupleSyntax | UseValueTupleNames`. |

### Remarks

The flags interact according to a precedence chain that determines which formatting wins when multiple flags apply to the same construct:

- `UseAliasedTypeNames` supersedes `UseNamespaceQualifiedTypeNames` for types that have a C# language alias.
- `UseNullableShorthandTypeNames` supersedes `UseGenericTypeArguments` for `Nullable<T>` types.
- `UseValueTupleSyntax` supersedes `UseGenericTypeArguments` for value tuples.
- `UseValueTupleNames` supersedes both `UseValueTupleSyntax` and `UseGenericTypeArguments` for value tuples.

The following table illustrates how `typeof(int)`, `typeof(int?)`, `typeof(List<int>)`, and `typeof((string, int))` render under representative flag combinations.

| Type | Flags | Result |
| --- | --- | --- |
| `int` | `None` | `Int32` |
| `int` | `UseAliasedTypeNames` | `int` |
| `int` | `UseNamespaceQualifiedTypeNames` | `System.Int32` |
| `int?` | `UseNullableShorthandTypeNames` | `Int32?` |
| `int?` | `UseNullableShorthandTypeNames \| UseAliasedTypeNames` | `int?` |
| `int?` | `UseGenericTypeArguments` | `Nullable<Int32>` |
| `List<int>` | `UseGenericTypeArguments` | `List<Int32>` |
| `List<int>` | `All` | `System.Collections.Generic.List<int>` |
| `(string, int)` | `UseValueTupleSyntax` | `(String, Int32)` |
| `(string, int)` | `UseValueTupleNames` | `(String Item1, Int32 Item2)` |
| `(string, int)` | `All` | `(string Item1, int Item2)` |

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [OnixLabs.Core.Extensions](OnixLabs.Core.Extensions)
- [Home](Home)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
