# twstyling-skills

Agent Skills for [TwStyling](https://github.com/Shahid-khan5/TwStyling) — Tailwind utility
styling for native .NET MAUI controls (the NuGet packages
[`TwStyling.Maui`](https://www.nuget.org/packages/TwStyling.Maui) and
[`TwStyling`](https://www.nuget.org/packages/TwStyling)).

## Install

```bash
npx skills add shahid-khan5/twstyling-skills
```

Target a specific agent with `-a` (e.g. `-a claude-code`) and a specific skill with
`-s twstyling-maui`.

## Skills

### `twstyling-maui`

Teaches an agent to use the TwStyling.Maui engine:

- **What it is** — `tw:Tw.Class`, `.Tw("...")`, `Tw.ActiveClass`/`Tw.IsActive`, and setup.
- **What's supported** — every utility, its accepted values, and the MAUI property it
  lands on; the variant prefixes (`dark:` `pressed:` `md:` `ios:` `tablet:` …); the
  deliberate deviations from web Tailwind; and the utilities with no native equivalent,
  each with its replacement.
- **How the engine works** — the parse → `StylePlan` → per-type lowering → reconcile
  pipeline, the caching and build-time precompilation model, theme/state/breakpoint
  composition, and the diagnostic channels (`TW0001`, `TWG001`, runtime).

| File | Loaded |
|---|---|
| `skills/twstyling-maui/SKILL.md` | always |
| `references/utilities.md` | full utility table and value syntax |
| `references/engine.md` | engine architecture and internals |
| `references/usage.md` | worked usage patterns |

## Layout

`skills/<name>/SKILL.md` is the layout the [`skills` CLI](https://github.com/vercel-labs/skills)
discovers. Supporting material lives under `references/` and is loaded by the agent only
when the task needs it.

## License

MIT
