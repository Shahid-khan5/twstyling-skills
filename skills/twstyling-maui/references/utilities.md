# TwStyling.Maui utility reference

Every utility the parser resolves, the values it accepts, and where it lands in MAUI.
Anything not listed here raises a diagnostic rather than silently doing nothing — see
the "no native equivalent" table in `SKILL.md`.

Units are device-independent units (DIU). The spacing unit is **4 DIU per step**
(Tailwind's `0.25rem`), so `p-4` = 16 DIU.

## Value syntax

Wherever a utility takes a numeric value, these forms all work:

| Form | Example | Meaning |
|---|---|---|
| Scale step | `p-4` | 4 × 4 DIU = 16 |
| Half step | `p-2.5` | 10 DIU |
| Pixel | `p-px` | 1 DIU |
| Arbitrary | `p-[13px]`, `bg-[#1e293b]`, `w-[42]` | literal value |
| Negative | `-mt-2` | margins only; padding rejects it |

## Color

`bg-*` · `text-*` · `border-*` · `from-*` `via-*` `to-*`

- Full Tailwind **v4** palette: `slate` `gray` `zinc` `neutral` `stone` `red` `orange`
  `amber` `yellow` `lime` `green` `emerald` `teal` `cyan` `sky` `blue` `indigo`
  `violet` `purple` `fuchsia` `pink` `rose`, each `50`–`950`. These are v4's oklch
  values, so they differ from v3: `bg-blue-500` is `#2B7FFF`, not `#3B82F6`.
- Keywords: `white` `black` `transparent`.
- Opacity suffix: `bg-black/50`, `text-white/70`.
- Arbitrary: `bg-[#rrggbb]`, `bg-[#rrggbbaa]`, and `bg-(--your-token)`.
- Anything Tailwind resolves works, including `@theme` tokens you define in `tw.css`.

`text-*` sets `TextColor` on text-bearing controls. `bg-*` sets `BackgroundColor`
(or `Background` when a gradient is present). `border-*` sets the stroke color;
a bare `border` with no `border-<color>` defaults to `gray-200`.

## Gradients

`bg-gradient-to-{t,tr,r,br,b,bl,l,tl}` plus `from-*`, optional `via-*`, `to-*`.
Compiles to a `LinearGradientBrush`. Requires a direction utility — `from-*` alone
does nothing.

## Spacing

| Utility | Sides |
|---|---|
| `p-*` `px-*` `py-*` `pt-*` `pr-*` `pb-*` `pl-*` | Padding |
| `m-*` `mx-*` `my-*` `mt-*` `mr-*` `mb-*` `ml-*` | Margin (negatives allowed) |
| `m-auto` `mx-auto` `my-auto` `mt-auto` `mr-auto` `mb-auto` `ml-auto` | → `HorizontalOptions` / `VerticalOptions`, **not** a margin |
| `gap-*` `gap-x-*` `gap-y-*` | see below |

`gap-*` maps by container type:

| Container | Property |
|---|---|
| `VerticalStackLayout` | `Spacing` (uses the y component) |
| `HorizontalStackLayout` | `Spacing` (uses the x component) |
| `Grid` | `RowSpacing` (y) and `ColumnSpacing` (x) |
| legacy `StackLayout` | **not mapped** — `Orientation` is a runtime property, so the axis can't be picked at compile time. Use `VerticalStackLayout`/`HorizontalStackLayout`. |
| anything else | no-op |

`Padding` only exists on layouts, `Border`, `Button`, and `ContentView`-likes. On a bare
`Label`, use margin.

## Typography

| Utility | Values | Maps to |
|---|---|---|
| `text-*` | `xs`(12) `sm`(14) `base`(16) `lg`(18) `xl`(20) `2xl`(24) `3xl`(30) `4xl`(36) `5xl`(48) `6xl`(60) `7xl`(72) `8xl`(96) `9xl`(128) | `FontSize` (+ implied line height) |
| `font-*` | `thin`(100) `extralight`(200) `light`(300) `normal`(400) `medium`(500) `semibold`(600) `bold`(700) `extrabold`(800) `black`(900) | `FontAttributes` / `FontWeight` |
| `italic` `not-italic` | | `FontAttributes` |
| `tracking-*` | `tighter`(-0.05em) `tight`(-0.025) `normal`(0) `wide`(0.025) `wider`(0.05) `widest`(0.1) | `CharacterSpacing` |
| `leading-*` | `none`(1) `tight`(1.25) `snug`(1.375) `normal`(1.5) `relaxed`(1.625) `loose`(2), or a number | `LineHeight` |
| `text-left/center/right/justify` | | `HorizontalTextAlignment` |
| `underline` `line-through` `no-underline` | | `TextDecorations` |
| `uppercase` `lowercase` `normal-case` | | `TextTransform` (no `capitalize`) |
| `truncate` | | `LineBreakMode = TailTruncation` |
| `line-clamp-N` | positive integer | `MaxLines` (Label only) |
| `whitespace-normal` `whitespace-nowrap` | | `LineBreakMode` |
| `break-normal` `break-words` `break-all` | | `LineBreakMode` |

`text-<size>` and `text-<color>` are disambiguated by the token, so
`text-sm text-slate-500` is two distinct utilities.

## Shape and border

| Utility | Notes |
|---|---|
| `rounded` (4) `rounded-none` (0) `-sm` (2) `-md` (6) `-lg` (8) `-xl` (12) `-2xl` (16) `-3xl` (24) `-full` (9999) | Only on `Border` (→ `StrokeShape`), `Button`, `ImageButton`, `BoxView`. Others raise a diagnostic. |
| `rounded-t-*` `rounded-b-*` `rounded-l-*` `rounded-r-*` and corners | Per-side radii; `Button`/`ImageButton` take a uniform radius only. |
| `border` `border-0` `border-2` `border-4` `border-8` | `StrokeThickness`. Bare `border` = 1 DIU. |

## Effects

| Utility | Notes |
|---|---|
| `shadow` `shadow-sm/md/lg/xl/2xl/none` | Tailwind's multi-layer shadows are reduced to the dominant layer (native shadow systems render one). `shadow-inner` is unsupported. |
| `opacity-0` … `opacity-100` | `Opacity` |

## Sizing

`w-*` `h-*` `size-*` (both axes) `min-w-*` `min-h-*` `max-w-*` `max-h-*`

- `w-full` / `h-full` → `LayoutOptions.Fill` (not a `WidthRequest`).
- `max-w-*` named scale: `xs`(320) `sm`(384) `md`(448) `lg`(512) `xl`(576) `2xl`(672)
  `3xl`(768) `4xl`(896) `5xl`(1024) `6xl`(1152) `7xl`(1280) `none`.
- Fractional widths (`w-1/2`) and `w-screen`/`h-screen` are unsupported.

## Flexbox — on `FlexLayout` and its children

Container: `flex` `flex-row` `flex-row-reverse` `flex-col` `flex-col-reverse`
`flex-wrap` `flex-wrap-reverse` `flex-nowrap` `justify-*` `items-*` `content-*`

Child: `self-*` `grow` `grow-0` `grow-N` `shrink` `shrink-0` `shrink-N`
`basis-{N,auto,full,1/2}` `order-N` `flex-1` `flex-auto` `flex-initial` `flex-none`

`justify-*` accepts `start` `end` `center` `between` `around` `evenly`.
`items-*` / `self-*` accept `start` `end` `center` `stretch` `baseline` (`self-auto` too).

These bind to `FlexLayout` properties. On a `VerticalStackLayout` they are inert — the
stack already implies the direction; use `HorizontalOptions`/`VerticalOptions` or an
auto margin.

## Grid — on `Grid` and its children

Container: `grid-cols-N` `grid-rows-N` (star tracks: `grid-cols-3` → `*,*,*`)
Child: `col-span-N` `row-span-N` `col-start-N` `row-start-N`

`col-start-N` / `row-start-N` take a **1-based** track index, matching Tailwind's grid
lines; the engine converts to MAUI's 0-based `Grid.Column`/`Grid.Row`. `col-start-0`
is an error.

## Transforms

`rotate-*` (deg) · `scale-*` `scale-x-*` `scale-y-*` (percent: `scale-95` = 0.95) ·
`translate-x-*` `translate-y-*` · `origin-*` (`AnchorX`/`AnchorY`) · `z-*` (`ZIndex`)

`skew-*` has no MAUI equivalent.

## Transitions and animation

`transition` `transition-all` `transition-colors` `transition-opacity`
`transition-transform` `transition-none` · `duration-N` (ms) · `delay-N` (ms) ·
`ease-linear` `ease-in` `ease-out` `ease-in-out`

A transition animates class changes, theme flips, breakpoint crossings, **and**
interactive states — with `transition-*` present, `pressed:`/`hover:`/`focus:` tween
instead of snapping. `transition-all` also tweens font size.

`animate-spin` `animate-pulse` `animate-bounce` `animate-none` are engine-managed
keyframe loops. Reapplying a plan stops and resets any running loop first.

## Visibility and hit testing

`hidden` (`IsVisible=false`) · `visible` · `invisible` (`Opacity=0`, still occupies
space) · `overflow-hidden` / `overflow-visible` (on `Layout`, via `Clip`) ·
`pointer-events-none` / `pointer-events-auto` (`InputTransparent`)

## Images

`object-cover` `object-contain` `object-fill` `object-none` `object-scale-down`
→ `Aspect` on `Image`. `object-<position>` is unsupported (no anchor in MAUI).
