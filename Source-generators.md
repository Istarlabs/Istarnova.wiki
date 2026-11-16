# Source generators

Compile-time generation, all incremental:

| Attribute | Generates |
| --- | --- |
| `[FileExportable]` | Excel/CSV export for a data class, with `[ColumnHeader]` for column titles; needs `Istarnova.Export` (error `ISTAR001` without it) |
| `[AutoEquatable]` | `Equals()` and `GetHashCode()`, optionally keyed on selected properties |
| `[GenerateApiController]` | An API controller for a service |
| `[EnumExtras]` | The enum convenience layer, described in the next section |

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

> **Version pin.** The generators are built against `Microsoft.CodeAnalysis.CSharp`. If a consuming
> project pins a version newer than the Roslyn its SDK carries, the compiler raises **CS9057** and
> silently stops running every generator here — the build stays green and the generated code is
> simply absent. Keep the analyzer package at or below the SDK's Roslyn.
