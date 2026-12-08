# Scaffolds

A collection of **build specs**: self-contained Markdown documents you hand to
[Claude Code](https://claude.com/claude-code) to build an opinionated project
starter from scratch.

Each spec fixes the stack, structure, config, conventions and Claude setup of a
starter, with every file inlined. The result is a working skeleton with a hello
world home page, a 404 page and a 500 page, and nothing else.

## How to use

1. Open an **empty folder**.
2. Hand the relevant spec (e.g. [spec/astro.md](spec/astro.md)) to Claude Code and say:

   > Build the project described in this spec.

3. Claude asks you once for the project's values (name, slug, URLs, keys), fills
   them into every placeholder, writes each file exactly as given, installs
   dependencies with Bun and commits the scaffold locally. **It never pushes.**
4. Run the acceptance checks at the end of the spec (`bun run lint`,
   `bun run tsc`, plus the build or test suite for that stack).

If you don't have a value yet (Supabase keys, Sentry DSNs, an EAS project id),
leave it blank: Claude writes an empty string and lists what is missing at the
end. It never invents keys.

## Available specs

| Spec | Stack |
| --- | --- |
| [spec/astro.md](spec/astro.md) | Astro 6 (static) · Vercel adapter · TypeScript (strict) · Tailwind v4 · class-based dark mode · view transitions · sitemap · ESLint 8 + Prettier 2 · Husky (pre-push lint + tsc) · Bun. Optional companion-app URLs. |
| [spec/react.md](spec/react.md) | React 19 SPA · Vite 8 · TypeScript · Tailwind v4 · class-based dark mode · React Router 7 · TanStack Query 5 · Supabase (Postgres, Auth, Storage, edge functions) · Sentry · Vitest + Testing Library (95% per-file coverage) · ESLint 8 + Prettier 3 · Husky + lint-staged · Vercel · Bun. |
| [spec/react-native.md](spec/react-native.md) | Expo SDK 58 (React Native 0.88, new architecture) · TypeScript · React Navigation 7 with universal links · NativeWind 4 · TanStack Query 5 (persisted) · Zustand 5 · Zod 4 · Supabase (Postgres, Auth, Storage, edge functions) · Sentry · jest-expo (100% coverage) · ESLint 9 + Prettier 3 · Husky + lint-staged · EAS dev/prod variants · Bun. |

Every generated project ships with:

- **`CLAUDE.md`**: the project's rules for Claude Code, read every session.
- **`MEMORY.md`**: durable decisions, read every session.
- **`docs/`**: an internal wiki covering architecture, configuration and deployment.
- Committed `.env.development` / `.env.production` (public values only), selected by `env-cmd`.

## Why specs instead of templates

A starter template is a **snapshot**: config, demo code and conventions frozen on
the day it was authored, with no way back to its source once cloned. A spec is
the recipe instead of the result.

- **Nothing to strip out.** Templates ship demo screens, example routes, their own
  README and CI. A spec generates exactly the baseline and nothing else.
- **One source of truth.** Versions, config and conventions live in a single file.
  Bump a version or fix a rule in the spec once, and every project generated after
  inherits it.
- **Conventions are the real payload.** The value isn't the boilerplate, it's the
  opinions: folder layout, naming, testing style, lint and commit rules. A spec
  encodes them as rules Claude follows while building, and ships them in
  `CLAUDE.md` so your coding agent keeps following them afterwards.
- **Adaptable per project.** Because a spec is instructions rather than files, you
  can tell Claude to deviate as it builds ("add an onboarding flow", "no Sentry").
- **Reviewable.** A spec is one readable Markdown file: easy to audit, diff and
  evolve in a PR.

## License

[MIT](license.md) © 2026-Present Ajay Gupta / Mono Software OPC Private Limited
