# TwStyling.Maui usage patterns

Worked compositions for the shapes that come up most. All assume `xmlns:tw="https://tw"`.

## Card

`Border` is the workhorse: the only general-purpose control that renders corners, a
stroke, and a shadow.

```xml
<Border tw:Tw.Class="bg-white dark:bg-slate-800 rounded-2xl shadow-md p-6 border border-slate-200 dark:border-slate-700">
    <VerticalStackLayout tw:Tw.Class="gap-2">
        <Label tw:Tw.Class="text-lg font-semibold text-slate-900 dark:text-white" Text="Upgrade to Pro" />
        <Label tw:Tw.Class="text-sm text-slate-500 dark:text-slate-400" Text="Unlock unlimited projects." />
    </VerticalStackLayout>
</Border>
```

## Button with press feedback

Use `pressed:`, not `hover:` — `hover:` only fires on desktop. Adding `transition-colors`
tweens the state change instead of snapping.

```xml
<Button Text="Get started"
        tw:Tw.Class="bg-indigo-600 pressed:bg-indigo-800 disabled:bg-slate-300
                     text-white font-semibold rounded-lg px-4 py-3
                     transition-colors duration-150" />
```

A press that scales rather than recolors:

```xml
<Button Text="Tap me"
        tw:Tw.Class="bg-indigo-600 rounded-xl px-5 py-3 transition-transform duration-100 pressed:scale-95" />
```

`transition-colors` will not tween a transform, and `transition-transform` will not tween
a color — the transition spec filters by property kind. Use `transition-all` when both
change.

## Rounding a control that can't round itself

`rounded-*` binds only on `Border`, `Button`, `ImageButton`, `BoxView`. For anything else
— an `Image`, an `Entry`, a whole layout — wrap it and clip:

```xml
<Border tw:Tw.Class="rounded-full overflow-hidden size-12">
    <Image Source="avatar.png" tw:Tw.Class="object-cover" />
</Border>
```

## Input with a focus ring

There is no `ring-*`; use a border color that changes on `focus:`.

```xml
<Border tw:Tw.Class="rounded-lg border border-slate-300 focus:border-indigo-500
                     bg-white px-3 py-2 transition-colors duration-150">
    <Entry Placeholder="you@example.com" tw:Tw.Class="text-base text-slate-900" />
</Border>
```

## Row with a trailing element

There is no `flex-1` on a stack. Push the trailing element over with an auto margin
(`ml-auto` becomes `HorizontalOptions.End`, not a margin):

```xml
<HorizontalStackLayout tw:Tw.Class="gap-3 p-4">
    <Image Source="icon.png" tw:Tw.Class="size-10" />
    <Label tw:Tw.Class="text-base font-medium" Text="Settings" VerticalOptions="Center" />
    <Label tw:Tw.Class="ml-auto text-sm text-slate-400" Text="›" />
</HorizontalStackLayout>
```

`items-center` would be inert here — a stack has no `AlignItems`. Reach for `FlexLayout`
only when you need real `justify-*` / `items-*` / wrapping; it is the heavier layout:

```xml
<FlexLayout tw:Tw.Class="flex-row justify-between items-center gap-3 p-4">
    <Label tw:Tw.Class="text-base font-medium" Text="Settings" />
    <Label tw:Tw.Class="text-sm text-slate-400" Text="›" />
</FlexLayout>
```

## Responsive grid

Breakpoints track the **window** width. Crossing a tier re-applies the plan (cached
lookups + `SetValue`s), so this is cheap.

```xml
<Grid tw:Tw.Class="grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 p-4">
    <Border tw:Tw.Class="bg-white rounded-xl p-4 shadow-sm" />
    <!-- … -->
</Grid>
```

Children still need `Grid.Row` / `Grid.Column`, or `col-start-N` / `row-start-N` (1-based).

## Gradient

A direction utility is required — `from-*` alone does nothing. Compiles to a
`LinearGradientBrush`.

```xml
<Border tw:Tw.Class="bg-gradient-to-br from-indigo-500 via-purple-500 to-pink-500 rounded-3xl p-8">
    <Label tw:Tw.Class="text-3xl font-bold text-white" Text="Welcome" />
</Border>
```

## Animation

```xml
<Image Source="spinner.png" tw:Tw.Class="size-6 animate-spin" />
<Border tw:Tw.Class="h-4 rounded bg-slate-200 animate-pulse" />
```

Keyframe loops are engine-managed. Reapplying a plan stops and resets any running loop
first, so plan-declared `rotate-*`/`opacity-*` values land on top.

## State-driven styling from a view-model

```xml
<Label tw:Tw.Class="transition-all duration-300 text-sm text-slate-500 p-2 rounded"
       tw:Tw.ActiveClass="text-2xl text-white bg-indigo-600 font-bold"
       tw:Tw.IsActive="{Binding IsImportant}" />
```

`ActiveClass` is appended last-wins while `IsActive` is true. Both compositions are cached
plans, so toggling is two dictionary lookups; `transition-*` in the base class makes the
switch animate.

Prefer this over binding `Tw.Class` to a string property: `ActiveClass` keeps both strings
literal, so the source generator precompiles both plans. A bound `Tw.Class` parses at
runtime on every change.

## Dark mode

`dark:` produces an `AppThemeBinding` on the properties that actually differ, so you pay
nothing for theme-invariant properties.

```xml
<Border tw:Tw.Class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl p-4">
    <Label tw:Tw.Class="text-slate-900 dark:text-slate-100" Text="Adapts automatically" />
</Border>
```

## Platform and idiom variants

Filtered out when the plan compiles, so the unused branch costs nothing at runtime.

```xml
<Button tw:Tw.Class="rounded-lg ios:rounded-full android:rounded-md
                     px-4 tablet:px-8 desktop:px-8" Text="Continue" />
```

## C# markup

```csharp
new VerticalStackLayout
{
    Children =
    {
        new Label { Text = "Upgrade to Pro" }.Tw("text-lg font-semibold text-slate-900"),
        new Button { Text = "Go" }.Tw("bg-indigo-600 pressed:bg-indigo-800 text-white rounded-lg px-4 py-3"),
    }
}.Tw("gap-2 p-6")
```

Literal strings are precompiled and analyzer-checked (`TW0001`). Interpolated strings
(`$"p-{n}"`) fall through to the runtime parser and are unchecked — avoid them.

## Enforcing no runtime parsing

```csharp
builder.UseTw(o =>
{
    o.WarnOnRuntimeParse = true;
    o.DiagnosticMode = TwDiagnosticMode.Throw;
});
```

Any class string that was not precompiled now throws. Run your UI tests against this
configuration to prove every string is literal.

## Clearing styling

Setting `Tw.Class` to `null` or `""` reconciles every applied property back off the
element. It does not leave the last plan in place.
