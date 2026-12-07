# Scaffolds

A collection of **build specs** — self-contained Markdown documents you hand to
[Claude Code](https://claude.com/claude-code) to reconstruct an opinionated project
starter from scratch.

Each spec fixes the *structure, config, and conventions* of a starter while letting
dependency versions float to `@latest`. You get a consistent, battle-tested baseline
without vendoring a template that rots as its dependencies age.

## How to use

1. Open an **empty directory**.
2. Hand the relevant spec (e.g. [spec/web.md](spec/web.md)) to Claude Code and say:

   > follow this build spec exactly.

3. Claude reproduces every file verbatim, installs dependencies at latest, adapts any
   config that a newer major changed, and runs the verification step until
   `bun run lint`, `bun run tsc`, and `bun run test` all pass clean.

The result is a ready-to-build project sitting at a known-good baseline.

## Available specs

| Spec | Stack |
| --- | --- |
| [spec/web.md](spec/web.md) | React 19 · Vite · TypeScript · Tailwind v4 · Zustand · Zod · Supabase · Vitest (100% coverage) · ESLint + Prettier · Husky |
| [spec/mobile.md](spec/mobile.md) | Expo (React Native) · TypeScript · React Navigation · NativeWind · Zustand · Supabase · jest-expo (100% coverage) · UI/Logic component split · ESLint + Prettier · Husky · EAS |

## Why specs instead of templates

A starter template is a **snapshot** — it freezes a set of dependency versions, config,
and demo code on the day it was authored. The moment you clone it, it starts drifting from
reality: deps go stale, config APIs change under you, security advisories pile up, and the
example code you have to delete is tangled with the parts you actually want. Six months
later a "starter" is really a *migration*.

A spec inverts that. It fixes only the things that *should* stay stable — the structure,
config, and conventions — and regenerates everything else from scratch, at latest, every
time you run it.

- **No version rot.** Templates pin versions; specs pin *conventions*. Dependencies install
  at `@latest` and the agent adapts config to any breaking major (ESLint flat config,
  Tailwind, reanimated — whatever moved), so a project you generate today starts on current
  deps, not the author's months-old lockfile.
- **Nothing to strip out.** Templates ship demo screens, example routes, their own README
  and CI, and dependencies you don't need — you clone, then spend an afternoon deleting.
  A spec generates *exactly* the baseline and nothing else.
- **Re-runnable, not a dead copy.** A cloned template is a fork with no upstream — fixes to
  the template never reach it. A spec is a living source of truth: improve the spec once and
  every future project inherits the change.
- **Conventions are the real payload.** The value isn't the boilerplate, it's the opinions —
  folder layout, the UI/Logic component split, testing style, lint rules, commit rules. A
  spec encodes those as explicit rules the agent enforces *while building*, and ships them as
  an `.ai/claude.md` file so your coding agent keeps following them long after generation.
- **Adaptable per project.** Because a spec is instructions rather than files, you can tell
  the agent to deviate as it builds ("swap Zustand for Redux", "add an onboarding flow").
  A template is take-it-or-leave-it.
- **Verified on your machine.** The agent runs `lint`, `tsc`, and `test` to green against the
  versions that actually installed — so "it builds" means it builds *for you, today*, not
  "it built when the template was last touched."
- **Reviewable & self-documenting.** A spec is a single readable Markdown file — easy to
  audit, diff, and evolve in a PR — and the project it produces ships a `.docs/` wiki that
  explains its own patterns.

## License

[MIT](license.md) © 2026-Present Ajay Gupta / Mono Software OPC Private Limited
