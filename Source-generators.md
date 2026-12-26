# Source generators

Compile-time generation, all incremental:

| Attribute | Generates |
| --- | --- |
| `[FileExportable]` | Excel/CSV export for a data class, with `[ColumnHeader]` for column titles; needs `Istarnova.Export` (error `ISTAR001` without it) |
| `[AutoEquatable]` | `Equals()` and `GetHashCode()`, optionally keyed on selected properties |
| `[GenerateApiController]` | An API controller for a service |
| `[EnumExtras]` | The enum convenience layer, described in the next section |
| `[TypedUnion]` | A C# 15 union that does not box value types, described [below](#typedunion--unions-without-boxing) |

## `[EnumExtras]` — the enum layer

Sits on top of [NetEscapades.EnumGenerators](https://github.com/andrewlock/NetEscapades.EnumGenerators)
and adds a second `partial` part to the `{Enum}Extensions` class it emits, so both sets of helpers
arrive under one name. **`[EnumExtensions]` from NetEscapades is required on the same enum** — the
generated code calls its `GetValues()` and `ToStringFast()` directly.

```csharp
[EnumExtensions]
[EnumExtras]
public enum OrderState
{
    [Display(Name = "Waiting")]      Pending,
    [Description("Being packed")]     Packing,
    [LocalizedDescription(nameof(OrderResources.Shipped), typeof(OrderResources))] Shipped,
}

OrderState.Pending.GetDisplayName();          // "Waiting"
OrderStateExtensions.GetDisplayList();         // EnumKeyValue<OrderState>[] for a dropdown
OrderStateExtensions.TryParseByDisplayName("Waiting", out var state);
OrderState.Pending.GetNext();                  // circular navigation
OrderStateExtensions.GetValuesDescending();    // highest underlying value first
```

Display names come from `[Display]`, `[Description]` or `[LocalizedDescription]`. The first two are
resolved at compile time into a `switch`; the third is resolved **at runtime through its
`ResourceManager`**, so the name follows the current UI culture. `[LocalizedDescription]` ships with
the generator attributes and also derives from `DescriptionAttribute`, so anything reading
descriptions by reflection sees the translated text as well. A key the resource file does not carry
renders as `[[Key]]` — visibly wrong on screen rather than quietly plausible.

For a `[Flags]` enum it also emits `CombineFlags` / `GetFlags`. Each group can be switched off:
`[EnumExtras(GenerateNavigation = false)]`.

An enum of another assembly is named at assembly level, again with both attributes:

```csharp
[assembly: EnumExtensions<HttpStatusCode>]
[assembly: EnumExtras<HttpStatusCode>]
```

## `[TypedUnion]` — unions without boxing

A C# 15 `union` keeps its value in one `object?`, so an `int` in it is boxed. `[TypedUnion]` completes a
partial struct to a union that keeps every value type in a field of its own. Each public partial
constructor with one parameter is a case, and a type parameter can be one:

```csharp
[TypedUnion]
public readonly partial struct Outcome<T>
{
    public partial Outcome(T value);
    public partial Outcome(Failure value);
}

Outcome<int> outcome = 5;

var text = outcome switch
{
    int number => $"value {number}",
    Failure failure => failure.Message,
    null => "empty",                      // default(Outcome<int>)
};
```

It converts, matches and warns about a missing case (CS8509) like a built-in union, also when cases
overlap. Only reading `Value` directly still boxes.

**When to use it:** when a case is a value type. With classes only, `union Outcome(Success, Failure);` does
the same in one line and is smaller: a typed union grows with every value type it holds.

A declaration that cannot work is the error `ISTAR002`: the struct or a type around it is not `partial`,
there is no case, a public one-parameter constructor has a body, a case appears twice (`int` and `int?` are
the same one), or it is a `Span`, a pointer or `dynamic`.

> **Version pin.** The generators are built against `Microsoft.CodeAnalysis.CSharp`. If a consuming
> project pins a version newer than the Roslyn its SDK carries, the compiler raises **CS9057** and
> silently stops running every generator here — the build stays green and the generated code is
> simply absent. Keep the analyzer package at or below the SDK's Roslyn.
