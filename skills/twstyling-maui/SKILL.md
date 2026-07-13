---
name: twstyling-maui
description: Style .NET MAUI controls with Tailwind utility classes using the TwStyling.Maui engine. Use when writing or reviewing MAUI XAML/C# UI that uses tw:Tw.Class, Tw.ActiveClass, or .Tw("..."), when choosing which Tailwind utilities and variant prefixes are available, when a class string produces a TW0001/TWG001 diagnostic, or when reasoning about how the Tw engine compiles, caches, and applies style plans.
license: MIT
---

# TwStyling.Maui — Tailwind utility styling for .NET MAUI

TwStyling.Maui applies the Tailwind class vocabulary to **native** MAUI controls. There is no
WebView and no CSS engine on the device.

At **build time**, the real Tailwind CLI compiles the project's `tw.css`, scanning the
`.xaml` and `.cs` for class strings. The CSS it emits is lowered into immutable
`StylePlan`s, then into `(BindableProperty, boxed value)` pairs per control type, and
baked into the assembly. At **runtime** applying a class is a dictionary hit plus
`SetValue` — nothing is parsed. A `Label` styled with `text-xl font-bold` is an ordinary
`Label` with `FontSize` and `FontAttributes` set.

Because Tailwind itself resolves the class names, arbitrary values (`w-[137px]`),
`@theme` tokens, `@utility` and `@custom-variant` all work. A project with no `tw.css`
gets a default entry stylesheet generated into obj, so the pipeline still runs; a `tw.css`
is how you customise. There is no second vocabulary — Tailwind is the only one.

```xml
<Border tw:Tw.Class="bg-white dark:bg-slate-800 rounded-2xl shadow-md p-6">
    <VerticalStackLayout tw:Tw.Class="gap-3">
        <Label tw:Tw.Class="text-xl font-bold text-slate-900 dark:text-white" Text="Upgrade to Pro" />
        <Button tw:Tw.Class="bg-indigo-600 pressed:bg-indigo-800 text-white rounded-lg px-4 py-3" Text="Go" />
    </VerticalStackLayout>
</Border>
```

## Setup

XAML namespace: `xmlns:tw="https://tw"` (or `clr-namespace:TwStyling.Maui;assembly=TwStyling.Maui`).

The engine self-initializes on first use. `UseTw` is optional and only picks how
compile-time problems surface:

```csharp
// MauiProgram.cs
builder.UseTw(o => o.DiagnosticMode = TwDiagnosticMode.Throw);  // Throw in Debug/CI, DebugOutput in prod
```

- `TwDiagnosticMode`: `DebugOutput` (default), `Throw`, `Silent`.
- `o.DiagnosticSink`: an `Action<TwDiagnostic>` for logging/telemetry. Always invoked,
  regardless of mode.
- `o.WarnOnRuntimeParse = true`: report a diagnostic whenever a class string is parsed at
  runtime instead of being served from a build-time-precompiled plan. Pair with `Throw`
  to hard-enforce "no runtime parsing" in CI.

## The three APIs

**`Tw.Class`** — the attached property. Applies to any `VisualElement`; on anything else
it reports a diagnostic.

```xml
<Label tw:Tw.Class="text-sm text-slate-500" />
```

**`.Tw("...")`** — the C# markup extension, equivalent to setting `Tw.Class`.

```csharp
new Label { Text = "Hi" }.Tw("text-xl font-bold text-slate-900")
```

**`Tw.ActiveClass` + `Tw.IsActive`** — state-driven styling. `ActiveClass` utilities are
appended last-wins (Tailwind semantics) while `IsActive` is true. Both compositions are
separate cached plans, so toggling costs two dictionary lookups. With `transition-*` in
the base classes the switch animates.

```xml
<Label tw:Tw.Class="transition-all duration-300 text-sm text-slate-500"
       tw:Tw.ActiveClass="text-2xl text-white bg-indigo-600 font-bold"
       tw:Tw.IsActive="{Binding IsImportant}" />
```

Prefer this over binding `Tw.Class` itself to a string property: `ActiveClass` keeps both
strings literal, so the source generator precompiles both plans.

Setting `Tw.Class` to `null` or `""` **removes** the styling — every applied property is
reconciled back off the element. It does not leave the last plan in place.

## Supported utilities

Roughly 85% of AI-emitted Tailwind (usage-weighted) resolves. For the full table — every
utility, its accepted values, and the MAUI property it lands on — read
[references/utilities.md](references/utilities.md).

Orientation: `bg-*` `text-*` `border-*` (the full Tailwind **v4** palette — `bg-blue-500` is
`#2B7FFF`, not v3's `#3B82F6` — plus `bg-black/50` opacity and `bg-[#rrggbb]` arbitrary) ·
`bg-linear-to-*` + `from/via/to-*` · `p*-*` `m*-*` `gap-*` ·
`text-xs…9xl` `font-thin…black` `tracking-*` `leading-*` `truncate` `line-clamp-N` ·
`rounded*` `border-{0,2,4,8}` · `shadow-*` `opacity-*` · `w/h-*` `size-*` `min/max-w/h-*` ·
`flex-*` `justify-*` `items-*` `self-*` `grow` `shrink` `basis-*` · `grid-cols-N`
`col-span-N` `col-start-N` · `rotate-*` `scale-*` `translate-x/y-*` `z-*` `origin-*` ·
`transition-*` `duration-N` `delay-N` `ease-*` · `animate-{spin,pulse,bounce,none}` ·
`hidden` `invisible` `overflow-hidden` `pointer-events-none` ·
`object-{cover,contain,fill,none,scale-down}`.

Values accept the scale (`p-4` = 16 DIU, 4 per step), `px` (`p-px` = 1), halves (`p-2.5`),
arbitrary (`p-[13px]`, `bg-[#1e293b]`), and negatives on margins (`-mt-2`).

### Variants

Stackable, in any order: `md:dark:pressed:bg-indigo-400`.

| Class | Prefixes | Cost |
|---|---|---|
| Platform | `android:` `ios:` `mac:`/`macos:` `windows:` `tizen:` `mobile:` (=android+ios) | zero — filtered at plan compile |
| Idiom | `phone:` `tablet:` `desktop:` `tv:` `watch:` | zero — filtered at plan compile |
| Theme | `dark:` `light:` | `AppThemeBinding` on differing properties only |
| Interactive | `pressed:`/`active:` `hover:` `focus:` `disabled:` | `VisualStateManager`, built only when present |
| Responsive | `sm:`(640) `md:`(768) `lg:`(1024) `xl:`(1280) `2xl:`(1536) | overlay entries + window-size tier tracking |

Responsive breakpoints track the **window** width, not the screen.

**Not supported:** breakpoints combined with interactive variants (`md:hover:` — the VSM
and the breakpoint overlay can't both own the property), and `group-*` / `peer-*` (MAUI
has no parent-state channel).

## Deliberate deviations from web Tailwind

- `pressed:` is first-class and is what you reach for on touch. `active:` is its alias.
- `hover:` maps to `PointerOver` — desktop only, so never make it load-bearing.
- Auto margins (`mx-auto`, `mt-auto`, …) become `LayoutOptions`, not margins.
- `w-full` / `h-full` set `LayoutOptions.Fill`, not a width request.
- `col-start-N` is 1-based (Tailwind grid lines); the engine converts to MAUI's 0-based
  `Grid.Column`.

## Three rules that matter most

1. **Bad classes are never silent.** An unknown or unsupported utility raises a
   diagnostic — `TW0001` (analyzer, C# literals), `TWG001` (source generator, XAML
   literals — a build **error**), or a runtime `TwDiagnostic`. If a class appears to do
   nothing, read the diagnostic; do not guess.
2. **Layout utilities only bind on the control that owns the property.** `flex-*`,
   `justify-*`, `items-*` need a `FlexLayout`. `grid-cols-*` / `grid-rows-*` need a
   `Grid`. `gap-*` maps to `Spacing` on `VerticalStackLayout` / `HorizontalStackLayout`
   and to `RowSpacing`/`ColumnSpacing` on `Grid` — it does nothing on a `Border`.
3. **`rounded-*` only works on controls that can render corners**: `Border` (via
   `StrokeShape`), `Button`, `ImageButton`, `BoxView`. To round anything else, wrap it in
   a `Border` with `overflow-hidden`.

### Utilities with no native equivalent

Reach for the replacement — do not leave the class in and expect a no-op.

| Class | Instead |
|---|---|
| `space-*` | `gap-*` on the layout |
| `divide-*` | style the children directly |
| `ring-*` | `border-*` or `shadow-*` |
| `aspect-*` | explicit `WidthRequest` / `HeightRequest` |
| `w-screen` `h-screen` | `w-full` / `h-full` on a root element |
| `w-1/2` and fractional widths | `basis-1/2` on a FlexLayout child, or a `Grid` |
| `sr-only` | `SemanticProperties` |
| `capitalize` | MAUI `TextTransform` is upper/lower only |
| `skew-*` | no skew transform in MAUI |
| `blur-*` `brightness-*` `backdrop-*` | CSS filters have no native equivalent |
| `absolute` `relative` `top-*` `inset-*` | layout containers, margins, or `translate-x/y-*` |
| `object-{top,left,…}` | no position anchor; use `object-cover`/`contain`/`fill` |
| `shadow-inner` | no inset shadow |
| `w-min` `h-max` … | MAUI sizes to content by default |
| `select-*` | no user-select |
| font families | set `FontFamily` directly |

## How the engine works

Class strings are static in practice, so the design is *compute once per unique string,
share across all elements*:

```
"bg-indigo-600 rounded-lg px-4"   (once per unique string)
  → looked up in the Tailwind-compiled stylesheet → CSS declarations evaluated
    (var/calc/oklch/color-mix) → lowered per CSS property → StylePlan (immutable,
    platform-filtered)
  → lowered per control type to (BindableProperty, boxed value) pairs   (once per (string, type))
  → per element: reconcile against what's applied, then a for-loop of SetValue
```

Cache hit ~53 ns, 0 B allocated; cold compile of a 10-utility string ~4 µs. No reflection
anywhere — trimming/AOT safe.

**Precompilation.** Installing the `TwStyling.Maui` package (assembly `TwStyling.Maui`) wires up a source generator that
parses every **literal** `.Tw("...")`, `tw:Tw.Class`, and `Tw.ActiveClass` at build time
and preloads the resulting plans into the engine cache via a `[ModuleInitializer]`.
Applying such a class at runtime is a dictionary hit, never a parse. Only genuinely
dynamic strings — interpolation, bindings, and device-dependent `platform:`/`idiom:`
variants — fall through to the runtime parser. Opt out with
`<TwPrecompile>false</TwPrecompile>`.

*Consequence for how you write classes:* prefer one literal class string per element over
building strings at runtime. `tw:Tw.Class="p-4 bg-white"` is free and analyzer-checked;
`$"p-{n} bg-white"` parses on every apply and is unchecked.

For the layered architecture — `TwEngine` cache, `StylePlan` / `StatePlan` /
`BreakpointPlan`, per-type lowering in `TwMauiPlan`, and the reconciler that owns the
apply loop — read [references/engine.md](references/engine.md). Read it when you need to
reason about *why* a property did or didn't change, about theme/state/breakpoint
interaction, or about extending the engine.

## Usage patterns

Worked compositions — card, button press states, focus ring, responsive grid, gradient,
rounding a clipped image, state-driven styling, C# markup — are in
[references/usage.md](references/usage.md).
