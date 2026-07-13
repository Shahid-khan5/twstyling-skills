# How the Tw engine works

Two assemblies. `TwStyling` is framework-neutral (`net10.0` + `netstandard2.0`, zero UI
references): the CSS parser/evaluator, the lowering, `StylePlan`, the cache. `TwStyling.Maui`
is the adapter: attached properties, per-control-type lowering, the reconciler, the VSM bridge.
`TwStyling.Analyzers` and `TwStyling.Generators` are build-time only and compile the same
engine in, so a build-time plan and a runtime plan are identical by construction.

## The pipeline

At build time the real Tailwind CLI compiles the project's `tw.css`, scanning `.xaml`/`.cs`
for class strings. The engine never parses a class name — it lowers the CSS Tailwind emits.

```
tw.css ──(Tailwind CLI)──▶ CSS
  │  CssStylesheetParser — rules, @property defaults, @media conditions
  ▼
CssRule[]                              keyed by class name; the name is an opaque key
  │  CssEvaluator (var, calc, oklch, color-mix) + TwCssLowering (CSS property → TwPropertyId)
  ▼
TwDeclaration[]                        (TwPropertyId, TwValue) — framework-neutral
  │  StylePlanCompiler.FromItems(items, environment)
  ▼
StylePlan                              immutable, cached by class string in TwEngine
  │  TwMauiPlan.Get(plan, controlType)
  ▼
TwMauiPlan                             (BindableProperty, boxed light, boxed dark)[]
  │  TwReconciler.SetPlan(element, plan)
  ▼
SetValue calls on the element
```

Each arrow is memoized. `TwEngine._cache` is a `ConcurrentDictionary<string, StylePlan>`
keyed ordinally on the class string. `TwMauiPlan` is cached per `(StylePlan, Type)`, so
every `Label` sharing `"text-sm text-slate-500"` shares one lowered plan.

## StylePlan

```csharp
public sealed class StylePlan
{
    public readonly TwDeclaration[] Light;        // normal-state declarations
    public readonly TwDeclaration[] Dark;         // dark: overrides folded in
    public readonly StatePlan[] States;           // pressed/hover/focus/disabled deltas
    public readonly BreakpointPlan[] Breakpoints; // sm:/md:/… deltas, ascending MinWidth
    public readonly TwDiagnostic[] Diagnostics;   // never silently dropped
    public bool DiffersByTheme { get; }
    public bool HasStates => States.Length > 0;
}
```

Compilation is **environment-filtered**: the `TwEnvironment` (platform + idiom, detected
once from `DeviceInfo`) is passed in, so `ios:` utilities are simply absent from the plan
on Android. That is why platform and idiom variants cost nothing at apply time — there is
nothing left to check.

Theme is *not* filtered. `Light` and `Dark` are compiled in parallel; a property whose
light and dark values differ is applied as an `AppThemeBinding` (`SetAppTheme`), so OS
theme flips are handled by MAUI's own binding machinery per property. A property that is
theme-invariant gets a plain `SetValue` — you pay nothing for `dark:` on properties it
doesn't touch.

`StatePlan` and `BreakpointPlan` are **deltas**, not full plans: only the properties that
variant overrides.

## Lowering: TwMauiPlan

Turns framework-neutral declarations into concrete `BindableProperty` targets for one
control type, with values pre-boxed. This is where all the control-type knowledge lives:
`rounded-*` becomes `Border.StrokeShape` on a `Border` but `Button.CornerRadius` on a
`Button`; `gap-*` becomes `Spacing` on a stack but `RowSpacing`/`ColumnSpacing` on a
`Grid`; `flex-*` only resolves against `FlexLayout`.

Values that are themselves `BindableObject`s — shapes, brushes, shadows — cannot be shared
across elements, because attaching one sets its `Parent`. The plan stores a `FreshValue`
(a keyed factory) for those, and the applicator materializes a new instance per element.
Equality is on the key, so theme-identical values still compare equal and skip the
`AppThemeBinding`.

## The reconciler

`TwReconciler` is the whole styling loop. Every dimension of change — class swap,
`IsActive` toggle, breakpoint crossing, interactive state enter/exit — updates an element
state vector and recomputes:

```
targets = base entries
        ⊕ breakpoint overlays (every tier ≤ current window tier)
        ⊕ active interactive-state overlays
```

then diffs `targets` against what is currently applied: set the changed, clear the
removed. **There is no restore path.** Exiting `pressed:` does not remember and replay old
values; it recomputes the target set without the pressed overlay and diffs. This is why
clearing `Tw.Class` genuinely unstyles the element, and why overlapping variants compose
predictably.

Theme is deliberately *not* part of the state vector — it is delegated to
`AppThemeBinding` per property, as above.

When the plan carries `transition-*`, the changed subset tweens (filtered by the
transition spec's property kinds — `transition-colors` won't tween a transform) and then
finalizes with a real apply so bindings are re-established. A generation counter guards
`delay-*`: a scheduled tween whose generation went stale during its delay does not commit
its now-obsolete targets.

`animate-*` keyframe loops are run by `TwKeyframeRunner`, stopped and reset before any
reapply so plan-declared `rotate-*`/`opacity-*` values land on top.

## Interactive states

Present only if some `pressed:`/`hover:`/`focus:`/`disabled:` variant exists in the
string — `mauiPlan.HasStates`. `TwInteractionWiring` then bridges MAUI's
`VisualStateManager` into `TwReconciler.SetState(element, bit, active)`.

States can be active simultaneously, so composition order is fixed, later wins:

```
Hover → Focus → Pressed → Disabled
```

On desktop, pressing implies hovering, so `Pressed` must come after `Hover` or
`hover:bg-*` would override `pressed:bg-*` while the mouse is down. This matches
Tailwind's own emission order (`active` after `hover`). `Disabled` trumps everything.

## Responsive

Elements whose plan has breakpoints are registered with a weak-referenced `SizeTracker`.
It watches each `Window`'s `SizeChanged`, maps width to a tier (0–5 across
640/768/1024/1280/1536), and only when the **tier** changes re-applies the tracked
elements in that window. A re-apply is cached-plan lookups plus `SetValue`s, so crossing a
breakpoint is cheap. Window tier state is held in a `ConditionalWeakTable<Window, _>` so
closed windows collect.

## Diagnostics

Problems are never silently swallowed. They travel three ways:

| Channel | When | Severity |
|---|---|---|
| `TW0001` (TwStyling.Analyzers) | C# literal class strings | warning, with fix hints |
| `TWG001` (TwStyling.Generators) | XAML literal class strings | build **error** |
| `TwDiagnostic` → `TwRuntime.DiagnosticSink` / `DiagnosticMode` | runtime parse | `DebugOutput` / `Throw` / `Silent` |

Diagnostics also ride on `StylePlan.Diagnostics` even with no sink attached. The engine
reports them only from the thread that wins the cache insert race, so a diagnostic is
never duplicated (and never double-throws).

`TwEngine.Validate(classes)` parses without environment filtering — that is what tooling
uses to report problems for *all* platforms, not just the current one.

## Build-time precompilation

`TwStyling.Generators` scans for literal `.Tw("...")` calls in C# and literal `tw:Tw.Class` /
`Tw.ActiveClass` attributes in XAML, compiles each to static `StylePlan` data, and emits a
`[ModuleInitializer]` that calls `TwRuntime.Preload(classes, plan)` for each. Preloads are
buffered until the engine exists (module initializers run first) and are `TryAdd`
semantics — first-come wins, so which plan survives never depends on init timing.

C# and XAML share this one preload path; there is no C#-only interceptor fast lane.
Strings the generator skips — interpolation, bindings, and `platform:`/`idiom:` variants
whose value depends on the device — fall through to the runtime parser.

Set `<TwPrecompile>false</TwPrecompile>` to opt out. Set `WarnOnRuntimeParse` +
`TwDiagnosticMode.Throw` to prove nothing fell through.
