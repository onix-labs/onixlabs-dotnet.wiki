# Binary-Convertible Interfaces

A small hierarchy of interfaces that mark a type as convertible to its underlying binary representation, exposed as a `ReadOnlySpan<byte>`, a `ReadOnlyMemory<byte>`, or both.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |

## Remarks

Many types in the library wrap raw bytes — cryptographic hashes, keys, signatures, base-N encoded values, and so on. The binary-convertible interfaces provide a uniform way to obtain that raw representation without forcing every caller to allocate a `byte[]`.

The abstraction is split into three interfaces so that a type can advertise exactly which representation it supports:

| Interface | Member | Representation |
| --- | --- | --- |
| [`ISpanBinaryConvertible`](#ispanbinaryconvertible-interface) | `AsReadOnlySpan()` | `ReadOnlySpan<byte>` — a stack-friendly, non-allocating view suitable for synchronous, immediate consumption. |
| [`IMemoryBinaryConvertible`](#imemorybinaryconvertible-interface) | `AsReadOnlyMemory()` | `ReadOnlyMemory<byte>` — a heap-storable view that can be captured in fields, passed across `async` boundaries, and used where a `ref struct` span cannot. |
| [`IBinaryConvertible`](#ibinaryconvertible-interface) | *(both, inherited)* | Composes the two above; a type implementing it supports both representations. |

`IBinaryConvertible` is the interface most types implement, because both views are cheap to derive from the same backing bytes. The two narrower interfaces exist for cases where only one representation is meaningful, and they allow APIs to constrain to the minimum capability they require.

> **Note**
> These interfaces declare the conversion members but provide no implementation. Implementers typically hold an immutable backing `byte[]` and return views over a defensive copy so that the original data cannot be mutated through the returned span or memory. Because `ReadOnlySpan<byte>` is a `ref struct`, it cannot be stored in a field, captured by a lambda, or used in `async` methods — reach for `AsReadOnlyMemory()` in those scenarios.

Within the wider library, [`ICryptoPrimitive<T>`](OnixLabs.Core) in `OnixLabs.Security.Cryptography` extends `IBinaryConvertible`, so all cryptographic primitives expose a consistent binary surface.

---

# IBinaryConvertible Interface

Defines a type that is convertible to a `ReadOnlySpan<byte>` or a `ReadOnlyMemory<byte>`.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |
| **Implements** | `ISpanBinaryConvertible`, `IMemoryBinaryConvertible` |

## Definition

```csharp
public interface IBinaryConvertible : ISpanBinaryConvertible, IMemoryBinaryConvertible;
```

## Remarks

`IBinaryConvertible` is a marker composition of [`ISpanBinaryConvertible`](#ispanbinaryconvertible-interface) and [`IMemoryBinaryConvertible`](#imemorybinaryconvertible-interface). It declares no members of its own; a type that implements it must implement both inherited members — [`AsReadOnlySpan()`](#asreadonlyspan) and [`AsReadOnlyMemory()`](#asreadonlymemory) — and thereby advertises that it supports both binary representations.

## Members

Inherited from [`ISpanBinaryConvertible`](#ispanbinaryconvertible-interface) and [`IMemoryBinaryConvertible`](#imemorybinaryconvertible-interface):

| Member | Returns | Description |
| --- | --- | --- |
| [`AsReadOnlySpan()`](#asreadonlyspan) | `ReadOnlySpan<byte>` | Gets the current instance as a new `ReadOnlySpan<byte>`. |
| [`AsReadOnlyMemory()`](#asreadonlymemory) | `ReadOnlyMemory<byte>` | Gets the current instance as a new `ReadOnlyMemory<byte>`. |

---

# ISpanBinaryConvertible Interface

Defines a type that is convertible to an instance of `ReadOnlySpan<byte>`.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |

## Definition

```csharp
public interface ISpanBinaryConvertible
{
    ReadOnlySpan<byte> AsReadOnlySpan();
}
```

## Remarks

`ISpanBinaryConvertible` exposes the binary representation as a `ReadOnlySpan<byte>`. A span is a stack-only, non-allocating window over contiguous memory, making it the most efficient representation for immediate, synchronous reads. It cannot be stored in a field or used across `await`; use [`IMemoryBinaryConvertible`](#imemorybinaryconvertible-interface) in those situations.

## Members

### AsReadOnlySpan()

```csharp
ReadOnlySpan<byte> AsReadOnlySpan();
```

Gets the current `ISpanBinaryConvertible` instance as a new `ReadOnlySpan<byte>` instance.

**Returns** — The current instance as a new `ReadOnlySpan<byte>`.

---

# IMemoryBinaryConvertible Interface

Defines a type that is convertible to an instance of `ReadOnlyMemory<byte>`.

| | |
| --- | --- |
| **Namespace** | `OnixLabs.Core` |
| **Assembly** | OnixLabs.Core.dll ([NuGet](https://www.nuget.org/packages/OnixLabs.Core)) |

## Definition

```csharp
public interface IMemoryBinaryConvertible
{
    ReadOnlyMemory<byte> AsReadOnlyMemory();
}
```

## Remarks

`IMemoryBinaryConvertible` exposes the binary representation as a `ReadOnlyMemory<byte>`. Unlike a span, a `ReadOnlyMemory<byte>` is an ordinary value type that can be stored in fields, captured by lambdas, and flowed through `async` methods, at the cost of being slightly less direct than a span. A `ReadOnlySpan<byte>` can always be obtained from it via its `Span` property.

## Members

### AsReadOnlyMemory()

```csharp
ReadOnlyMemory<byte> AsReadOnlyMemory();
```

Gets the current `IMemoryBinaryConvertible` instance as a new `ReadOnlyMemory<byte>` instance.

**Returns** — The current instance as a new `ReadOnlyMemory<byte>`.

---

## Examples

### Implementing IBinaryConvertible

The type below wraps an immutable byte buffer and returns defensive copies, so neither the span nor the memory view can mutate the backing data.

```csharp
using System;
using OnixLabs.Core;

public sealed class ByteBuffer : IBinaryConvertible
{
    private readonly byte[] value;

    public ByteBuffer(ReadOnlySpan<byte> value)
    {
        this.value = value.ToArray();
    }

    public ReadOnlySpan<byte> AsReadOnlySpan() => value.ToArray();

    public ReadOnlyMemory<byte> AsReadOnlyMemory() => value.ToArray();
}
```

### Consuming the representations

```csharp
var buffer = new ByteBuffer([0x01, 0x02, 0x03]);

// Span: efficient, synchronous, immediate consumption.
ReadOnlySpan<byte> span = buffer.AsReadOnlySpan();
int length = span.Length; // 3

// Memory: storable and safe to flow across async boundaries.
ReadOnlyMemory<byte> memory = buffer.AsReadOnlyMemory();
await WriteAsync(memory);

static async Task WriteAsync(ReadOnlyMemory<byte> data)
{
    // A ReadOnlyMemory<byte> can be captured across await; a span cannot.
    await Task.Yield();
    Console.WriteLine($"Wrote {data.Length} bytes.");
}
```

### Constraining to the minimum capability

An API that only reads bytes synchronously can accept the narrower [`ISpanBinaryConvertible`](#ispanbinaryconvertible-interface), so it works with any binary-convertible type while declaring exactly what it needs.

```csharp
static int CountNonZero(ISpanBinaryConvertible source)
{
    ReadOnlySpan<byte> bytes = source.AsReadOnlySpan();
    int count = 0;

    foreach (byte b in bytes)
    {
        if (b != 0) count++;
    }

    return count;
}
```

## See Also

- [OnixLabs.Core](OnixLabs.Core)
- [Home](Home)
- [OnixLabs.Core.ValueSemantics](OnixLabs.Core.ValueSemantics)
- [OnixLabs.Core.Text.Codecs](OnixLabs.Core.Text.Codecs)
- [OnixLabs.Core on NuGet](https://www.nuget.org/packages/OnixLabs.Core)
