# Build spec: new Expo (React Native) + Supabase project

> Hand this file to Claude Code in an **empty folder** and say: _"Build the project described in this spec."_ It reproduces an Expo (React Native) + Supabase project skeleton (tooling, structure, lint/format/hook config, env files, EAS, Supabase, Claude files, docs) with a Hello World page, a 404 page and a 500 page, and nothing else.
>
> The spec is self-contained. Every file is inlined. Do not look for the reference repo.

## 0. How to execute this spec

1. **Ask the user once** for the values in the placeholder table below. Ask them all in one message. If the user doesn't have a value yet (Supabase keys, Sentry DSNs, EAS project id), leave that value empty and say so at the end. Never invent keys.
2. Replace every `{{PLACEHOLDER}}` in every file with the real value. Placeholders that stay empty must still be written as an empty string, not left as `{{...}}`. The two exceptions are spelled out where they occur (`{{EAS_PROJECT_ID}}` and `{{EXPO_OWNER}}` in `app.config.ts`).
3. Follow the steps in order (section 4). Create files **exactly** as given: same paths, same contents, same script names.
4. This is a one-time bootstrap. After it, `CLAUDE.md` (which you create in this spec) governs every later session. The only verification you run is the acceptance checks in section 5. **Never start Metro, a simulator, an emulator or a dev build.**
5. Do **not** push. Commit locally as described in section 6, then ask the user before any push.

### Placeholders

| Placeholder                  | Meaning                                                                                  | Example                                |
| ---------------------------- | ---------------------------------------------------------------------------------------- | -------------------------------------- |
| `{{APP_NAME}}`               | Display name (the dev variant appends ` Dev`)                                            | `Acme`                                 |
| `{{APP_SLUG}}`               | kebab-case id: package name, Expo slug, Supabase `project_id`, storage key prefix        | `acme`                                 |
| `{{BUNDLE_ID}}`              | iOS bundle id and Android package of the store app (the dev variant appends `.dev`)      | `io.acme.app`                          |
| `{{EXPO_OWNER}}`             | Expo account or organization that owns the EAS project (may be empty)                   | `acmeinc`                              |
| `{{EAS_PROJECT_ID}}`         | EAS project id, from `eas init` (may be empty)                                           | `78f91490-...`                         |
| `{{APP_URL_DEV}}`            | **Hosted** dev web app origin. Its host is the dev variant's universal link domain. Not localhost: a phone can't reach it | `https://acme-web-dev.vercel.app` |
| `{{APP_URL_PROD}}`           | Production web app origin. Its host is the store app's universal link domain             | `https://app.acme.io`                  |
| `{{WEBSITE_URL_PROD}}`       | Marketing site origin                                                                    | `https://acme.io`                      |
| `{{GITHUB_REPO}}`            | `owner/name` on GitHub                                                                   | `acme-io/acme-mobile`                  |
| `{{DEV_SUPABASE_REF}}`       | Dev Supabase project ref                                                                 | `abcdefghijklmnopqrst`                 |
| `{{DEV_SUPABASE_URL}}`       | `https://{{DEV_SUPABASE_REF}}.supabase.co`                                               |                                        |
| `{{DEV_SUPABASE_ANON_KEY}}`  | Dev publishable (anon) key                                                               | `sb_publishable_...`                   |
| `{{PROD_SUPABASE_REF}}`      | Prod Supabase project ref                                                                |                                        |
| `{{PROD_SUPABASE_URL}}`      | `https://{{PROD_SUPABASE_REF}}.supabase.co`                                              |                                        |
| `{{PROD_SUPABASE_ANON_KEY}}` | Prod publishable (anon) key                                                              |                                        |
| `{{SENTRY_DSN_DEV}}`         | Sentry DSN for the app's dev project (may be empty: Sentry stays off)                    |                                        |
| `{{SENTRY_DSN_PROD}}`        | Sentry DSN for the app's prod project (may be empty: Sentry stays off)                   |                                        |
| `{{EDGE_SENTRY_DSN}}`        | Sentry DSN for edge functions, prod only (may be empty)                                  |                                        |

`{{APP_URL_DEV}}` and `{{APP_URL_PROD}}` are **required**: `app.config.ts` refuses to evaluate without a link domain. If the user has no web app yet, ask for the hosts they intend to use.

## 1. Stack

| Layer           | Choice                                                                                       |
| --------------- | -------------------------------------------------------------------------------------------- |
| Platform        | Expo SDK 58 (React Native 0.88, new architecture always on), iOS and Android                 |
| Language        | TypeScript (strict), React 19                                                                |
| Navigation      | React Navigation 7 (`native` + `native-stack` + `bottom-tabs`), linked to universal links    |
| Styling         | NativeWind 4 (Tailwind 3 `className`), light palette tokens, DM Sans only                    |
| Server state    | TanStack Query 5, persisted to AsyncStorage for offline reads                                |
| Client state    | Zustand 5                                                                                    |
| Validation      | Zod 4 at external boundaries (edge function responses)                                       |
| Backend         | Supabase: Postgres + Auth + Storage + Deno edge functions, in this repo's `supabase/`        |
| Errors          | Sentry (`@sentry/react-native` in the app, `@sentry/deno` in edge functions)                 |
| Icons / fonts   | `@tabler/icons-react-native` (via `react-native-svg`), `@expo-google-fonts/dm-sans`          |
| Tests           | jest-expo + `@testing-library/react-native` 14, 100% coverage                                |
| Lint / format   | ESLint 9 (flat config, `eslint-config-expo`), Prettier 3, Husky 9, lint-staged               |
| Package manager | **Bun** only. Never npm, pnpm or yarn.                                                       |
| Env files       | Committed `.env.development` / `.env.production`; `env-cmd` selects one for the scripts      |
| Builds          | EAS (`eas.json`), one Expo project, dev and prod variants installed side by side             |

Versions are pinned by the `package.json` in section 4. Do not "upgrade" them while bootstrapping. If one range fails to resolve, stop and tell the user; don't swap packages. ESLint stays on 9, jest on 29 and Tailwind on 3: the Expo/React Native lint and jest ecosystem doesn't support ESLint 10 / jest 30 yet, and NativeWind 4 targets Tailwind 3.

Expo ships breaking changes every SDK. Before touching an Expo, EAS or React Native API that doesn't behave as written here, read the versioned docs for the installed major (`https://docs.expo.dev/versions/v58.0.0/`); don't work from memory.

## 2. Final project tree

```
.editorconfig
.env.development              committed; public values only
.env.production               committed; public values only
.gitattributes
.gitignore
.husky/pre-commit
.husky/pre-push
.nvmrc
.prettierignore
CLAUDE.md                     rules for Claude Code (read every session)
MEMORY.md                     durable decisions (read every session)
app.config.ts                 dynamic Expo config (no app.json)
assets/
  android-icon-background.png
  android-icon-foreground.png
  android-icon-monochrome.png
  favicon.png
  icon.png
  splash-icon.png
babel.config.js
bun.lock                      generated by bun install
docs/
  README.md
  architecture.md
  decisions/calling-private-apis.md
  features/universal-links.md
  guides/configuration.md
  guides/error-tracking.md
  guides/styling.md
  guides/supabase.md
  guides/testing.md
eas.json
eslint.config.mjs
global.css
jest.config.ts
jest.setup.ts
metro.config.js
nativewind-env.d.ts
package.json
prettier.config.mjs
src/
  app.tsx                     entry (package.json "main")
  common/
    configs.common.ts         (+ __tests__)
    linking.common.ts         (+ __tests__)
    utils.common.ts           (+ __tests__)
  components/
    app-error-boundary.tsx    (+ __tests__)
    app-interstitial.tsx      (+ __tests__)
    app-navigator.tsx         (+ __tests__)
    app-splash.tsx            (+ __tests__)
    pages/
      home/home.tsx                  (+ __tests__)  Hello World
      not-found/not-found.tsx        (+ __tests__)  404
      server-error/server-error.tsx  (+ __tests__)  500
    shared/
      if.shared.tsx           (+ __tests__)
      loading-state.shared.tsx (+ __tests__)
      page-footer.shared.tsx  (+ __tests__)
      page-header.shared.tsx  (+ __tests__)
      page-wrapper.shared.tsx (+ __tests__)
      status-page.shared.tsx  (+ __tests__)
      timeago.shared.tsx      (+ __tests__)
      when-offline.shared.tsx (+ __tests__)
      when-online.shared.tsx  (+ __tests__)
  helpers/
    analytics.helper.ts       (+ __tests__)
    navigation.helper.ts      (+ __tests__)
    query-client.helper.ts    (+ __tests__)
    sentry.helper.ts          (+ __tests__)
    supabase.helper.ts        (+ __tests__)
  services/.gitkeep
  stores/
    profile.store.ts          (+ __tests__)
  types/
    app.types.ts
    db.ts
    declarations/app.d.ts
    declarations/env.d.ts
supabase/
  .gitignore
  config.toml
  seed.sql
  functions/
    README.md
    deno.json
    _shared/cors.ts
    _shared/sentry.ts
    _shared/supabase.ts
    health/index.ts
  migrations/<timestamp>_init.sql
  scripts/deploy-functions.sh
  scripts/deploy-migrations.sh
tailwind.config.js
tsconfig.json
```

Tests live in a `__tests__/` folder beside the file they cover (e.g. `src/helpers/__tests__/sentry.helper.test.ts`). Not tracked and not created by hand: `node_modules/`, `coverage/`, `.expo/`, `/ios`, `/android` (generated by `expo prebuild`; git-ignored), `.husky/_` (generated by Husky on install), `.claude/` (Claude Code's own local state).

### Conventions this structure encodes

- **Role-suffixed kebab-case files**: `*.shared.tsx` (reusable UI), `*.store.ts` (Zustand), `*.helper.ts` (helpers), `*.service.ts` (edge function calls), `*.common.ts` (config/constants), `*.types.ts` (types).
- **App shell** components (`app-*.tsx`) sit directly in `src/components/`; **pages** in `src/components/pages/<feature>/`; **shared UI** in `src/components/shared/`.
- **UI/Logic split** in every component: a presentational `*Ui` and a logic container, both exported.
- **One config module** (`src/common/configs.common.ts`) reads every env var.
- **One Supabase client** (`src/helpers/supabase.helper.ts`), which is also the snake_case → camelCase mapping boundary.
- **Path alias**: `@/*` → `src/*` (Metro via `tsconfigPaths`, TypeScript via `paths`, Jest via `moduleNameMapper`).
- **Schema** only through `supabase/migrations`. Every new table ships its RLS policy in the same migration.
- **Links in**: universal links / App Links on the web app's host. No custom URL scheme.

## 3. Rules that are not obvious from the files

- ESLint is **strict**: `no-console` and `no-alert` are errors, `max-params` 3, `max-depth` 4, `no-plusplus`, `no-inline-comments`, `prefer-destructuring`, `prefer-template`, `curly`, and `@typescript-eslint/consistent-type-imports` with separate `import type` statements. Write code that passes without disabling rules. The only `eslint-disable` comments in the skeleton are the ones inlined below (dev-only `console` in `analytics.helper.ts`, `require` inside `jest.isolateModules`).
- Prettier formats on commit (lint-staged). `supabase/functions` is excluded from ESLint, Prettier and `tsc`: it is Deno code with its own style (single quotes, no semicolons).
- The **pre-push** hook runs lint, type-check and the Jest suite (with coverage). Coverage must stay at **100%**: every source file you add needs tests in the same change. Only `src/app.tsx`, `*.d.ts` and `src/types/**` are excluded.
- **Env loading**: Expo CLI sets `NODE_ENV` itself and loads `.env.development` for `expo start` / `expo run:*` / `expo prebuild`. The `:dev` and `:prod` scripts wrap the command in `env-cmd -f <file> --`; variables already in the environment win over Expo's own `.env` loading, so `:prod` gets production values. EAS builds read the EAS environment named in `eas.json`, not the files.
- **The 500 page is also the error-boundary fallback**, and `AppErrorBoundary` sits **outside** `NavigationContainer`. So `ServerError` (and `NotFound`) never use navigation hooks: they navigate through `resetToHome()` in `navigation.helper.ts`, which drives the container through a ref and is a no-op when no navigator is mounted.
- **Linking**: `src/common/linking.common.ts` maps web paths to screens (`""` → Home, `"500"` → ServerError, `"*"` → NotFound). Screen paths mirror the web app's paths so a universal link or a push `url` maps 1:1.
- **Light mode only, DM Sans only.** Style with the palette tokens (`bg-bg`, `text-text`, `text-muted`, `border-line`, `bg-accent`, …); no default Tailwind palette, no hex literals in `className`, no `dark:` variants. Where a prop takes a colour (e.g. `ActivityIndicator`), use the token's hex value.
- **Every `EXPO_PUBLIC_*` value is public** (inlined into the bundle). The Supabase anon key and Sentry DSNs are public by design; anything else secret lives in Supabase secrets and is reached through an edge function.

## 4. Build steps

### Step 1: Repository and folders

```bash
git init -b main
mkdir -p .husky assets docs/decisions docs/features docs/guides
mkdir -p src/common/__tests__ src/components/__tests__ src/components/shared/__tests__
mkdir -p src/components/pages/home/__tests__ src/components/pages/not-found/__tests__ src/components/pages/server-error/__tests__
mkdir -p src/helpers/__tests__ src/services src/stores/__tests__ src/types/declarations
mkdir -p supabase/functions/_shared supabase/functions/health supabase/migrations supabase/scripts
touch src/services/.gitkeep
```

### Step 2: Root configuration

#### `package.json`

```json
{
  "name": "{{APP_SLUG}}",
  "version": "1.0.0",
  "main": "src/app.tsx",
  "private": true,
  "scripts": {
    "start": "expo start",
    "start:dev": "env-cmd -f .env.development -- expo start",
    "start:prod": "env-cmd -f .env.production -- expo start",
    "web": "expo start --web",
    "ios": "expo run:ios",
    "android": "expo run:android",
    "ios:dev": "env-cmd -f .env.development -- expo run:ios",
    "ios:prod": "env-cmd -f .env.production -- expo run:ios",
    "android:dev": "env-cmd -f .env.development -- expo run:android",
    "android:prod": "env-cmd -f .env.production -- expo run:android",
    "prebuild:dev": "env-cmd -f .env.development -- expo prebuild",
    "prebuild:prod": "env-cmd -f .env.production -- expo prebuild",
    "test": "jest",
    "lint": "eslint .",
    "tsc": "tsc --noEmit",
    "format": "prettier --write .",
    "supabase:fn:deploy": "supabase functions deploy",
    "supabase:db:push": "supabase db push --remote={{DEV_SUPABASE_REF}}",
    "supabase:db:reset": "supabase db reset --remote={{DEV_SUPABASE_REF}}",
    "supabase:db:seed": "supabase db query --remote={{DEV_SUPABASE_REF}} -f supabase/seed.sql",
    "supabase:reset": "bun run supabase:db:reset; bun run supabase:db:seed; bun run supabase:fn:deploy",
    "supabase:deploy": "bun run supabase:db:push; bun run supabase:fn:deploy",
    "prepare": "husky"
  },
  "lint-staged": {
    "*.{ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,md,css,html}": "prettier --write"
  },
  "dependencies": {
    "@expo-google-fonts/dm-sans": "^0.4.2",
    "@react-native-async-storage/async-storage": "2.2.0",
    "@react-navigation/bottom-tabs": "^7.21.0",
    "@react-navigation/native": "^7.5.1",
    "@react-navigation/native-stack": "^7.21.0",
    "@sentry/react-native": "~8.28.0",
    "@supabase/supabase-js": "^2.119.0",
    "@tabler/icons-react-native": "^3.51.0",
    "@tanstack/query-async-storage-persister": "^5.107.1",
    "@tanstack/react-query": "^5.107.1",
    "@tanstack/react-query-persist-client": "^5.107.1",
    "expo": "~58.0.25",
    "expo-build-properties": "~58.0.12",
    "expo-image": "~58.0.18",
    "expo-network": "~58.0.5",
    "expo-splash-screen": "~58.0.14",
    "expo-status-bar": "~58.0.5",
    "expo-system-ui": "~58.0.7",
    "luxon": "^3.7.2",
    "nanoid": "^6.0.2",
    "nativewind": "^4.2.7",
    "react": "19.3.0",
    "react-native": "0.88.1",
    "react-native-reanimated": "4.7.1",
    "react-native-safe-area-context": "~5.11.1",
    "react-native-screens": "~4.30.1",
    "react-native-svg": "15.16.0",
    "react-native-url-polyfill": "^4.0.0",
    "react-native-worklets": "0.13.0",
    "zod": "^4.6.7",
    "zustand": "^5.1.0"
  },
  "devDependencies": {
    "@react-native/jest-preset": "^0.88.1",
    "@testing-library/react-native": "^14.1.0",
    "@types/jest": "^30.0.0",
    "@types/luxon": "^3.7.6",
    "@types/node": "^26.6.6",
    "@types/react": "~19.3.0",
    "@typescript-eslint/eslint-plugin": "^8.72.2",
    "@typescript-eslint/parser": "^8.72.2",
    "babel-preset-expo": "~58.0.0",
    "env-cmd": "^11.0.0",
    "eslint": "^9",
    "eslint-config-expo": "^58.0.4",
    "eslint-config-prettier": "^10.1.8",
    "eslint-plugin-prettier": "^5.5.7",
    "eslint-plugin-react": "^7.37.5",
    "globals": "^17.14.0",
    "husky": "^9.1.7",
    "jest": "^29",
    "jest-expo": "~58.0.14",
    "lint-staged": "^17.6.0",
    "prettier": "^3.10.1",
    "prettier-plugin-tailwindcss": "^0.8.1",
    "react-native-svg-transformer": "^1.5.3",
    "react-test-renderer": "19.3.0",
    "tailwindcss": "^3.4",
    "test-renderer": "^1.3.1",
    "ts-node": "^10.9.2",
    "typescript": "~6.0.3"
  }
}
```

The six `supabase:*` scripts target the **dev** Supabase project. Production is deployed by pushing to `main` (Supabase's GitHub integration applies migrations and functions). If a `supabase:*` script errors because the installed Supabase CLI doesn't accept a flag (`--remote`, `db query -f`), run `supabase <command> --help`, report the mismatch to the user, and don't silently rewrite the script.

`env-cmd` v11 takes the command after `--`; keep the separator so flags reach Expo, not `env-cmd`. Pushing to `main` builds no app: app builds are made with EAS.

#### `.editorconfig`

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
indent_style = space
indent_size = 2
```

#### `.gitattributes`

```gitattributes
# Normalize line endings to LF on checkin (matches .editorconfig)
* text=auto eol=lf

# Shell / Husky hooks must stay LF
*.sh text eol=lf
.husky/* text eol=lf

# Generated / non-authored files — collapse in diffs and exclude from language stats
bun.lock linguist-generated=true -diff
*.snap linguist-generated=true

# Binary assets (never normalized, never diffed as text)
*.png binary
*.jpg binary
*.jpeg binary
*.gif binary
*.ico binary
*.webp binary
*.woff binary
*.woff2 binary
*.ttf binary
*.otf binary
```

#### `.gitignore`

```gitignore
# Learn more https://docs.github.com/en/get-started/getting-started-with-git/ignoring-files

# dependencies
node_modules/

# Expo
.expo/
dist/
web-build/
expo-env.d.ts

# Native
.kotlin/
*.orig.*
*.jks
*.p8
*.p12
*.key
*.mobileprovision

# Metro
.metro-health-check*

# debug
npm-debug.*
yarn-debug.*
yarn-error.*

# macOS
.DS_Store
*.pem

# local env files
.env*.local

# typescript
*.tsbuildinfo

# testing
coverage/

# generated native folders
/ios
/android

# Deno lockfile written by local `deno check`; functions are bundled by Supabase
supabase/functions/deno.lock
```

#### `.nvmrc`

```
24
```

#### `.prettierignore`

```gitignore
# Supabase edge functions run on Deno, not the app's Prettier config.
supabase/functions/
```

#### `prettier.config.mjs`

```js
// Types
/** @type {import("prettier").Config} */

// Config
export default {
  arrowParens: "always",
  bracketSpacing: true,
  bracketSameLine: false,
  htmlWhitespaceSensitivity: "css",
  jsxSingleQuote: false,
  objectWrap: "preserve",
  printWidth: 80,
  proseWrap: "preserve",
  trailingComma: "all",
  singleQuote: false,
  semi: true,
  singleAttributePerLine: true,
  quoteProps: "consistent",
  tabWidth: 2,
  useTabs: false,
};
```

#### `eslint.config.mjs`

```js
// Modules
import expoConfig from "eslint-config-expo/flat.js";
import prettier from "eslint-plugin-prettier";
import prettierConfig from "eslint-config-prettier";

export default [
  ...expoConfig,
  {
    ignores: [
      "dist",
      "coverage",
      "node_modules",
      ".expo",
      // Supabase edge functions run on Deno, not the app's lint config.
      "supabase/functions/**",
    ],
  },
  {
    files: ["**/*.{ts,tsx}"],
    plugins: {
      prettier,
    },
    rules: {
      // Possible Errors
      "no-await-in-loop": "error",
      "no-debugger": "error",
      "no-dupe-args": "error",
      "no-dupe-else-if": "error",
      "no-dupe-keys": "error",
      "no-duplicate-case": "error",
      "no-empty": "error",
      "no-irregular-whitespace": "error",
      "no-sparse-arrays": "error",
      "no-unreachable": "error",
      "use-isnan": "error",
      "valid-typeof": "error",

      // Best Practices
      "array-callback-return": "warn",
      "curly": "warn",
      "default-case": "warn",
      "dot-notation": "warn",
      "eqeqeq": "warn",
      "max-classes-per-file": ["error", 2],
      "no-alert": "error",
      "no-console": "error",
      "no-caller": "error",
      "no-useless-constructor": "warn",
      "no-else-return": "warn",
      "no-empty-function": "warn",
      "no-empty-pattern": "off",
      "no-eval": "error",
      "no-extend-native": "error",
      "no-extra-bind": "warn",
      "no-implicit-globals": "error",
      "no-implied-eval": "error",
      "no-invalid-this": "error",
      "no-iterator": "error",
      "no-lone-blocks": "error",
      "no-loop-func": "warn",
      "no-proto": "error",
      "no-redeclare": "warn",
      "no-return-assign": "warn",
      "no-unmodified-loop-condition": "error",
      "no-unused-expressions": "error",
      "no-useless-concat": "warn",
      "no-useless-return": "warn",
      "require-await": "off",
      "radix": "warn",

      // Variables
      "no-shadow-restricted-names": "error",
      "no-undef-init": "error",
      "no-unused-vars": "off",
      // `variables: false` lets React Native keep its idiomatic
      // `const styles = StyleSheet.create(...)` block at the bottom of a file
      // while still guarding function/class use-before-define.
      "no-use-before-define": ["error", { variables: false }],

      // Stylistic (non-formatting; formatting is left to Prettier)
      "max-depth": ["error", 4],
      "max-params": ["error", 3],
      "no-inline-comments": "error",
      "no-lonely-if": "error",
      "no-plusplus": "error",
      "no-unneeded-ternary": "error",
      "prefer-arrow-callback": "error",
      "prefer-destructuring": "error",
      "prefer-spread": "error",

      // ES6
      "no-const-assign": "error",
      "no-useless-computed-key": "error",
      "no-var": "error",
      "prefer-const": "error",
      "prefer-template": "error",

      // React
      "react/jsx-uses-react": "error",
      "react/jsx-uses-vars": "error",
      "react-hooks/exhaustive-deps": "off",

      // Typescript
      // The UI/Logic component pattern types empty props as `{}`; allow it.
      "@typescript-eslint/no-empty-object-type": "off",
      "@typescript-eslint/no-unused-vars": "warn",
      "@typescript-eslint/consistent-type-imports": [
        "error",
        {
          prefer: "type-imports",
          fixStyle: "separate-type-imports",
        },
      ],
    },
  },
  prettierConfig,
];
```

#### `.husky/pre-commit`

```sh
bunx lint-staged
```

#### `.husky/pre-push`

```sh
CI=true bun run lint
CI=true bun run tsc
CI=true bun run test
```

Make both executable: `chmod +x .husky/pre-commit .husky/pre-push`. Never bypass them with `--no-verify` unless the user asks.

#### `tsconfig.json`

```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true,
    "types": ["jest", "node"],
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["**/*.ts", "**/*.tsx", "nativewind-env.d.ts"],
  "exclude": ["node_modules", "supabase/functions"]
}
```

`supabase/functions` is Deno code (`Deno.*`, `npm:` specifiers) and must stay out of the app's `tsc`.

#### `babel.config.js`

```js
module.exports = function (api) {
  api.cache(true);

  return {
    presets: [
      ["babel-preset-expo", { jsxImportSource: "nativewind" }],
      "nativewind/babel",
    ],
    // Must be listed last (required by react-native-reanimated / NativeWind animations).
    plugins: ["react-native-worklets/plugin"],
  };
};
```

#### `metro.config.js`

```js
// Learn more https://docs.expo.io/guides/customizing-metro
const { getDefaultConfig } = require("expo/metro-config");
const { withNativeWind } = require("nativewind/metro");

/** @type {import("expo/metro-config").MetroConfig} */
const config = getDefaultConfig(__dirname);

const { transformer, resolver } = config;

// Import SVGs as React components (see src/types/declarations/app.d.ts)
config.transformer = {
  ...transformer,
  babelTransformerPath: require.resolve("react-native-svg-transformer/expo"),
};
config.resolver = {
  ...resolver,
  assetExts: resolver.assetExts.filter((ext) => ext !== "svg"),
  sourceExts: [...resolver.sourceExts, "svg"],
};

module.exports = withNativeWind(config, { input: "./global.css" });
```

#### `tailwind.config.js`

```js
/** @type {import('tailwindcss').Config} */

module.exports = {
  content: ["./src/**/*.{ts,tsx}"],
  presets: [require("nativewind/preset")],
  theme: {
    extend: {
      // Light palette. The app is light mode only.
      colors: {
        "bg": "#faf8f2",
        "surface": "#f3f0e7",
        "surface-2": "#eae6d9",
        "card": "#ffffff",
        "text": "#17150f",
        "muted": "#6b6558",
        "line": "#e7e2d4",
        "line-strong": "#d9d3c2",
        "accent": "#059669",
        "accent-dark": "#047857",
        "accent-soft": "#ecfdf5",
        "accent-fg": "#ffffff",
        "danger": "#dc2626",
        "danger-strong": "#b91c1c",
        "danger-soft": "#fef2f2",
        "danger-line": "#fecaca",
        "warning": "#d97706",
        "warning-strong": "#b45309",
        "warning-soft": "#fffbeb",
      },
      fontFamily: {
        "sans-regular": ["DMSans_400Regular"],
        "sans-medium": ["DMSans_500Medium"],
        "sans-semibold": ["DMSans_600SemiBold"],
        "sans-bold": ["DMSans_700Bold"],
        "sans-black": ["DMSans_900Black"],
      },
    },
  },
  plugins: [],
};
```

#### `global.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

#### `nativewind-env.d.ts`

```ts
/// <reference types="nativewind/types" />

// NOTE: This file should not be edited and should be committed with your source code. It is generated by NativeWind.
```

#### `jest.config.ts`

```ts
import type { Config } from "jest";

const config: Config = {
  preset: "jest-expo",
  setupFiles: ["<rootDir>/jest.setup.ts"],
  moduleNameMapper: {
    "^@/(.*)$": "<rootDir>/src/$1",
  },
  collectCoverage: true,
  collectCoverageFrom: [
    "src/**/*.{ts,tsx}",
    "!src/app.tsx",
    "!src/**/*.d.ts",
    "!src/types/**",
  ],
  coverageReporters: ["text", "json", "html"],
  transformIgnorePatterns: [
    "node_modules/(?!((jest-)?react-native|@react-native(-community)?|expo(nent)?|@expo(nent)?/.*|@expo-google-fonts/.*|react-navigation|@react-navigation/.*|@unimodules/.*|unimodules|sentry-expo|native-base|react-native-svg|react-native-url-polyfill|nativewind|react-native-css-interop|react-native-reanimated|react-native-worklets|@tabler/icons-react-native|@supabase/.*|@sentry/.*|@tanstack/.*|nanoid|zustand))",
  ],
};

export default config;
```

#### `jest.setup.ts`

```ts
// Test environment variables — injected before modules load so the config in
// src/common/configs.common.ts reads sane values during tests.
// `process.env` is typed readonly for app code, so widen it here to assign.
const testEnv = process.env as Record<string, string>;

testEnv.EXPO_PUBLIC_APP_ENV = "test";
testEnv.EXPO_PUBLIC_SUPABASE_URL = "https://test.supabase.co";
testEnv.EXPO_PUBLIC_SUPABASE_ANON_KEY = "test-key";
testEnv.EXPO_PUBLIC_URL_WEBSITE = "https://website.test";
testEnv.EXPO_PUBLIC_URL_APP = "https://app.test";
testEnv.EXPO_PUBLIC_SENTRY_DSN = "";

// Mock AsyncStorage (used by the Supabase client for session persistence).
jest.mock("@react-native-async-storage/async-storage", () =>
  // eslint-disable-next-line @typescript-eslint/no-require-imports
  require("@react-native-async-storage/async-storage/jest/async-storage-mock"),
);

// SafeAreaProvider renders nothing until a native layout pass; make it a
// passthrough so components under it render in tests.
jest.mock("react-native-safe-area-context", () => {
  const actual = jest.requireActual("react-native-safe-area-context");

  return {
    ...actual,
    SafeAreaProvider: ({ children }: { children: unknown }) => children,
    useSafeAreaInsets: () => ({ top: 0, right: 0, bottom: 0, left: 0 }),
  };
});

// Sentry's native SDK can't load under Jest; tests assert on these calls.
jest.mock("@sentry/react-native", () => ({
  init: jest.fn(),
  captureException: jest.fn(),
}));
```

#### `.env.development`

```dotenv
# Public values only: every EXPO_PUBLIC_* value is inlined into the app bundle.

# Environment
EXPO_PUBLIC_APP_ENV=development

# Supabase (dev project)
EXPO_PUBLIC_SUPABASE_URL={{DEV_SUPABASE_URL}}
EXPO_PUBLIC_SUPABASE_ANON_KEY={{DEV_SUPABASE_ANON_KEY}}

# URLs
EXPO_PUBLIC_URL_WEBSITE={{WEBSITE_URL_PROD}}
# The hosted dev web app, never localhost: a phone can't reach localhost, and
# this host is the dev variant's universal link domain.
EXPO_PUBLIC_URL_APP={{APP_URL_DEV}}

# Sentry stays off while empty.
EXPO_PUBLIC_SENTRY_DSN={{SENTRY_DSN_DEV}}
```

#### `.env.production`

```dotenv
# Public values only: every EXPO_PUBLIC_* value is inlined into the app bundle.

# Environment
EXPO_PUBLIC_APP_ENV=production

# Supabase (production project)
EXPO_PUBLIC_SUPABASE_URL={{PROD_SUPABASE_URL}}
EXPO_PUBLIC_SUPABASE_ANON_KEY={{PROD_SUPABASE_ANON_KEY}}

# URLs. The app URL's host is the app's universal link domain.
EXPO_PUBLIC_URL_WEBSITE={{WEBSITE_URL_PROD}}
EXPO_PUBLIC_URL_APP={{APP_URL_PROD}}

# The app's own Sentry project. The DSN is public by design: it only permits
# writing events.
EXPO_PUBLIC_SENTRY_DSN={{SENTRY_DSN_PROD}}
```

#### `app.config.ts`

```ts
// Types
import type { ExpoConfig } from "expo/config";

// Versioning
const appVersion = "0.1.0";
const buildNumber = 1;

// Variant
// `EXPO_PUBLIC_APP_ENV` comes from `.env.<NODE_ENV>` locally and from the EAS
// environment named in eas.json on EAS. The dev variant installs beside the
// store app under its own name and bundle id.
const isProduction = process.env.EXPO_PUBLIC_APP_ENV === "production";
const bundleId = isProduction ? "{{BUNDLE_ID}}" : "{{BUNDLE_ID}}.dev";

// Universal Links
// The web app's host (`EXPO_PUBLIC_URL_APP`) is the app's link domain. There is
// deliberately no custom URL scheme. See docs/features/universal-links.md.
const webAppUrl = process.env.EXPO_PUBLIC_URL_APP;

if (!webAppUrl) {
  throw new Error("Missing EXPO_PUBLIC_URL_APP; app.config.ts needs it.");
}

const linkHost = new URL(webAppUrl).host;

// EAS project (expo.dev/accounts/{{EXPO_OWNER}}/projects/{{APP_SLUG}}); not a secret.
const easProjectId = "{{EAS_PROJECT_ID}}";

// Colors (light `bg` token)
const backgroundColor = "#faf8f2";

const config: { expo: ExpoConfig } = {
  expo: {
    version: appVersion,
    runtimeVersion: appVersion,
    name: isProduction ? "{{APP_NAME}}" : "{{APP_NAME}} Dev",
    slug: "{{APP_SLUG}}",
    owner: "{{EXPO_OWNER}}",
    orientation: "portrait",
    icon: "./assets/icon.png",
    userInterfaceStyle: "light",
    ios: {
      buildNumber: String(buildNumber),
      supportsTablet: false,
      bundleIdentifier: bundleId,
      associatedDomains: [`applinks:${linkHost}`, `webcredentials:${linkHost}`],
      infoPlist: {
        ITSAppUsesNonExemptEncryption: false,
      },
    },
    android: {
      versionCode: buildNumber,
      package: bundleId,
      adaptiveIcon: {
        foregroundImage: "./assets/android-icon-foreground.png",
        backgroundColor,
      },
      intentFilters: [
        {
          action: "VIEW",
          autoVerify: true,
          data: [{ scheme: "https", host: linkHost }],
          category: ["BROWSABLE", "DEFAULT"],
        },
      ],
    },
    plugins: [
      "expo-build-properties",
      "expo-image",
      [
        "expo-splash-screen",
        {
          backgroundColor,
          image: "./assets/splash-icon.png",
          resizeMode: "contain",
        },
      ],
    ],
    experiments: {
      tsconfigPaths: true,
    },
    extra: {
      eas: {
        projectId: easProjectId,
      },
    },
  },
};

export default config;
```

If `{{EAS_PROJECT_ID}}` is empty, delete the `easProjectId` constant and its comment and the whole `extra` block; if `{{EXPO_OWNER}}` is empty, delete the `owner` line. `eas init` adds both later. Expo SDK 58: the new architecture is always on (no `newArchEnabled`), and the splash is configured through the `expo-splash-screen` plugin, not a top-level `splash` key.

#### `eas.json`

```json
{
  "cli": {
    "version": ">= 0.34.0",
    "appVersionSource": "remote"
  },
  "build": {
    "development": {
      "autoIncrement": true,
      "environment": "development",
      "channel": "development"
    },
    "production": {
      "autoIncrement": true,
      "environment": "production",
      "channel": "production"
    }
  }
}
```

#### `assets/`

PNG images can't be inlined. Take the default images of Expo's blank template:

```bash
bunx create-expo-app@latest <a temporary folder outside this project> --template blank-typescript --no-install
```

Copy its `assets/*.png` into `assets/` (`icon.png`, `splash-icon.png`, `favicon.png`, `android-icon-foreground.png`, `android-icon-background.png`, `android-icon-monochrome.png`), then delete the temporary folder. If a name differs in the current template, copy the nearest equivalent and rename it to the name above. Tell the user these are placeholders to replace with real artwork.

### Step 3: Application source

Write every file below with the section comments and import grouping exactly as shown. Every test file starts with its own run command.

#### `src/types/declarations/env.d.ts`

```ts
// Ambient typing for the app's public runtime env vars.
// Expo inlines any `EXPO_PUBLIC_*` variable into the bundle at build time.
declare namespace NodeJS {
  interface ProcessEnv {
    readonly EXPO_PUBLIC_APP_ENV?: string;
    readonly EXPO_PUBLIC_SUPABASE_URL?: string;
    readonly EXPO_PUBLIC_SUPABASE_ANON_KEY?: string;
    readonly EXPO_PUBLIC_URL_WEBSITE?: string;
    readonly EXPO_PUBLIC_URL_APP?: string;
    readonly EXPO_PUBLIC_SENTRY_DSN?: string;
  }
}
```

#### `src/types/declarations/app.d.ts`

```ts
declare module "*.svg" {
  import type React from "react";

  const ReactComponent: React.FC<
    React.SVGProps<SVGSVGElement> & { title?: string }
  >;

  export default ReactComponent;
}

declare module "*.jpg" {
  const value: number;
  export default value;
}

declare module "*.png" {
  const value: number;
  export default value;
}

declare module "*.css";
```

#### `src/types/db.ts`

Hand-written for now; replace with `supabase gen types typescript` output whenever you prefer. Add a row type with every new table.

```ts
// Database row types (snake_case) and the `Database` type the Supabase client
// is created with. Kept hand-written; can later be replaced by
// `supabase gen types typescript`. Map rows to app types in
// src/helpers/supabase.helper.ts; never pass a raw row into a store or
// component.

export type Profile = {
  id: string;
  full_name: string | null;
  avatar_url: string | null;
  created_at: string;
  updated_at: string;
};

// Insert: the given keys are required, everything else optional
// (covers columns that are nullable or have database defaults).
type Insertable<Row, Required extends keyof Row> = Pick<Row, Required> &
  Partial<Omit<Row, Required>>;

interface Table<Row, Insert, Update> {
  Row: Row;
  Insert: Insert;
  Update: Update;
  Relationships: [];
}

export interface Database {
  public: {
    Tables: {
      profiles: Table<Profile, Insertable<Profile, "id">, Partial<Profile>>;
    };
    Views: Record<string, never>;
    Functions: Record<string, never>;
    Enums: Record<string, never>;
    CompositeTypes: Record<string, never>;
  };
}
```

#### `src/types/app.types.ts`

```ts
// User
export interface User {
  uid: string;
}

// User Profile
export interface UserProfile extends User {
  fullName: string | null;
  avatarUrl: string | null;
}

// Navigation
// One entry per screen. Screen names map to web paths in
// src/common/linking.common.ts.
export type RootStackParamList = {
  Home: undefined;
  ServerError: undefined;
  NotFound: undefined;
};
```

#### `src/common/configs.common.ts`

```ts
// Read Required Env
// Fails at startup rather than running against a placeholder. Each
// `process.env.EXPO_PUBLIC_*` key is passed in explicitly so Expo can inline it.
export const readRequiredEnv = (name: string, value?: string): string => {
  if (!value) {
    throw new Error(
      `Missing ${name}. Set it in .env.development and .env.production.`,
    );
  }

  return value;
};

// Read Optional Env
// For values that are legitimately empty in some environments. Unset reads as
// empty.
export const readOptionalEnv = (value?: string): string => {
  return value ?? "";
};

// App Config
export const appConfig = {
  name: "{{APP_NAME}}",
  environment: readRequiredEnv(
    "EXPO_PUBLIC_APP_ENV",
    process.env.EXPO_PUBLIC_APP_ENV,
  ),
  websiteUrl: readRequiredEnv(
    "EXPO_PUBLIC_URL_WEBSITE",
    process.env.EXPO_PUBLIC_URL_WEBSITE,
  ),
  webAppUrl: readRequiredEnv(
    "EXPO_PUBLIC_URL_APP",
    process.env.EXPO_PUBLIC_URL_APP,
  ),
};

// Supabase Config
export const supabaseConfig = {
  url: readRequiredEnv(
    "EXPO_PUBLIC_SUPABASE_URL",
    process.env.EXPO_PUBLIC_SUPABASE_URL,
  ),
  anonKey: readRequiredEnv(
    "EXPO_PUBLIC_SUPABASE_ANON_KEY",
    process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY,
  ),
};

// Sentry Config
// Optional: an empty DSN leaves error tracking off.
export const sentryConfig = {
  dsn: readOptionalEnv(process.env.EXPO_PUBLIC_SENTRY_DSN),
};
```

#### `src/common/__tests__/configs.common.test.ts`

```ts
// bunx jest src/common/__tests__/configs.common.test.ts

import {
  appConfig,
  readOptionalEnv,
  readRequiredEnv,
  sentryConfig,
  supabaseConfig,
} from "@/common/configs.common";

describe("configs.common", () => {
  describe("readRequiredEnv", () => {
    it("should return the value when it is set", () => {
      expect(readRequiredEnv("EXPO_PUBLIC_X", "value")).toBe("value");
    });

    it("should throw naming the variable when it is unset", () => {
      expect(() => readRequiredEnv("EXPO_PUBLIC_X")).toThrow(
        "Missing EXPO_PUBLIC_X",
      );
    });

    it("should throw when the value is empty", () => {
      expect(() => readRequiredEnv("EXPO_PUBLIC_X", "")).toThrow(
        "Missing EXPO_PUBLIC_X",
      );
    });
  });

  describe("readOptionalEnv", () => {
    it("should return the value when it is set", () => {
      expect(readOptionalEnv("value")).toBe("value");
    });

    it("should read an unset value as empty", () => {
      expect(readOptionalEnv()).toBe("");
    });
  });

  describe("appConfig", () => {
    it("should expose the app name", () => {
      expect(appConfig.name).toBe("{{APP_NAME}}");
    });

    it("should read the environment, website and web app urls", () => {
      expect(appConfig.environment).toBe("test");
      expect(appConfig.websiteUrl).toBe("https://website.test");
      expect(appConfig.webAppUrl).toBe("https://app.test");
    });
  });

  describe("supabaseConfig", () => {
    it("should read the Supabase url and anon key", () => {
      expect(supabaseConfig.url).toBe("https://test.supabase.co");
      expect(supabaseConfig.anonKey).toBe("test-key");
    });
  });

  describe("sentryConfig", () => {
    it("should read an empty DSN as off", () => {
      expect(sentryConfig.dsn).toBe("");
    });

    it("should default the DSN to empty when unset", () => {
      const env = process.env as Record<string, string | undefined>;
      const previous = env.EXPO_PUBLIC_SENTRY_DSN;
      delete env.EXPO_PUBLIC_SENTRY_DSN;

      let reloaded: { sentryConfig: { dsn: string } } | undefined;
      jest.isolateModules(() => {
        // eslint-disable-next-line @typescript-eslint/no-require-imports
        reloaded = require("@/common/configs.common");
      });

      expect(reloaded?.sentryConfig.dsn).toBe("");

      env.EXPO_PUBLIC_SENTRY_DSN = previous;
    });
  });
});
```

#### `src/common/linking.common.ts`

```ts
// Modules
import type { LinkingOptions } from "@react-navigation/native";

// Global Types
import type { RootStackParamList } from "@/types/app.types";

// Common
import { appConfig } from "@/common/configs.common";

// Linking
// Universal links / App Links on the web app's host open the matching screen.
// Paths mirror the web app's paths; anything unknown lands on NotFound.
export const linking: LinkingOptions<RootStackParamList> = {
  prefixes: [appConfig.webAppUrl],
  config: {
    screens: {
      Home: "",
      ServerError: "500",
      NotFound: "*",
    },
  },
};
```

#### `src/common/__tests__/linking.common.test.ts`

```ts
// bunx jest src/common/__tests__/linking.common.test.ts

import { linking } from "@/common/linking.common";

describe("linking.common", () => {
  describe("linking", () => {
    it("should accept links on the web app's host", () => {
      expect(linking.prefixes).toEqual(["https://app.test"]);
    });

    it("should map web paths to screens with a catch-all 404", () => {
      expect(linking.config?.screens).toEqual({
        Home: "",
        ServerError: "500",
        NotFound: "*",
      });
    });
  });
});
```

#### `src/common/utils.common.ts`

```ts
// Modules
import { DateTime } from "luxon";
import { customAlphabet as NanoId } from "nanoid";

// Get UTC Timestamp
export const getUtcTimestamp = (): number => {
  return DateTime.utc().toMillis();
};

// Get Random ID
export const getRandomId = (length = 6): string => {
  const characters = `abcdefghijklmnopqrstuvwxyz`;

  return NanoId(characters)(length);
};

// Get First Name From Display Name
export const getFirstNameFromDisplayName = (displayName: string): string => {
  return displayName.trim().split(" ")[0];
};
```

#### `src/common/__tests__/utils.common.test.ts`

```ts
// bunx jest src/common/__tests__/utils.common.test.ts

import {
  getFirstNameFromDisplayName,
  getRandomId,
  getUtcTimestamp,
} from "@/common/utils.common";

describe("utils.common", () => {
  describe("getUtcTimestamp", () => {
    it("should return a millisecond timestamp close to now", () => {
      const before = Date.now();
      const result = getUtcTimestamp();
      const after = Date.now();

      expect(result).toBeGreaterThanOrEqual(before);
      expect(result).toBeLessThanOrEqual(after);
    });
  });

  describe("getRandomId", () => {
    it("should default to a length of 6", () => {
      expect(getRandomId()).toHaveLength(6);
    });

    it("should respect a custom length", () => {
      expect(getRandomId(12)).toHaveLength(12);
    });

    it("should only contain lowercase alphabet characters", () => {
      expect(getRandomId(100)).toMatch(/^[a-z]+$/);
    });

    it("should produce unique values across many calls", () => {
      const ids = new Set(Array.from({ length: 100 }, () => getRandomId(10)));

      expect(ids.size).toBe(100);
    });
  });

  describe("getFirstNameFromDisplayName", () => {
    it("should return the first word of a display name", () => {
      expect(getFirstNameFromDisplayName("Ada Lovelace")).toBe("Ada");
    });

    it("should trim surrounding whitespace", () => {
      expect(getFirstNameFromDisplayName("  Grace Hopper ")).toBe("Grace");
    });
  });
});
```

#### `src/helpers/sentry.helper.ts`

```ts
// Modules
import * as Sentry from "@sentry/react-native";

// Global Types
import type { Breadcrumb } from "@sentry/react-native";

// Common
import { appConfig, sentryConfig } from "@/common/configs.common";

// Ids only, no PII, no replay, no tracing, and no query strings in breadcrumbs
// (PostgREST puts filter values in the URL). A no-op while the DSN is empty.

// Local State
let isInitialized = false;

// Strip Query String
export const stripQueryString = (url: string): string => {
  const index = url.indexOf("?");

  return index === -1 ? url : url.slice(0, index);
};

// Scrub Breadcrumb
export const scrubBreadcrumb = (breadcrumb: Breadcrumb): Breadcrumb | null => {
  if (breadcrumb.category === "console") {
    return null;
  }

  const url = breadcrumb.data?.url;

  if (typeof url === "string") {
    return {
      ...breadcrumb,
      data: { ...breadcrumb.data, url: stripQueryString(url) },
    };
  }

  return breadcrumb;
};

// Init Sentry
export const initSentry = (): void => {
  if (!sentryConfig.dsn || isInitialized) {
    return;
  }

  Sentry.init({
    dsn: sentryConfig.dsn,
    environment: appConfig.environment,
    sendDefaultPii: false,
    tracesSampleRate: 0,
    beforeBreadcrumb: scrubBreadcrumb,
  });
  isInitialized = true;
};

// Report Error
export const reportError = (error: unknown): void => {
  if (isInitialized) {
    Sentry.captureException(error);
  }
};
```

#### `src/helpers/__tests__/sentry.helper.test.ts`

```ts
// bunx jest src/helpers/__tests__/sentry.helper.test.ts

import * as Sentry from "@sentry/react-native";

import {
  initSentry,
  reportError,
  scrubBreadcrumb,
  stripQueryString,
} from "@/helpers/sentry.helper";
import type * as SentryHelperModule from "@/helpers/sentry.helper";

type SentryHelper = typeof SentryHelperModule;

const loadWithDsn = (dsn: string): SentryHelper => {
  const env = process.env as Record<string, string | undefined>;
  const previous = env.EXPO_PUBLIC_SENTRY_DSN;
  env.EXPO_PUBLIC_SENTRY_DSN = dsn;

  let helper: SentryHelper | undefined;
  jest.isolateModules(() => {
    // eslint-disable-next-line @typescript-eslint/no-require-imports
    helper = require("@/helpers/sentry.helper");
  });

  env.EXPO_PUBLIC_SENTRY_DSN = previous;

  return helper as SentryHelper;
};

describe("sentry.helper", () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  describe("stripQueryString", () => {
    it("should drop everything from the question mark", () => {
      expect(stripQueryString("https://x.co/rest/v1/profiles?id=eq.1")).toBe(
        "https://x.co/rest/v1/profiles",
      );
    });

    it("should leave a url without a query unchanged", () => {
      expect(stripQueryString("https://x.co/a")).toBe("https://x.co/a");
    });
  });

  describe("scrubBreadcrumb", () => {
    it("should drop console breadcrumbs", () => {
      expect(scrubBreadcrumb({ category: "console" })).toBeNull();
    });

    it("should strip the query string from a breadcrumb url", () => {
      const breadcrumb = scrubBreadcrumb({
        category: "fetch",
        data: { url: "https://x.co/a?email=eq.a@b.co", method: "GET" },
      });

      expect(breadcrumb?.data).toEqual({
        url: "https://x.co/a",
        method: "GET",
      });
    });

    it("should keep a breadcrumb without a url", () => {
      const breadcrumb = { category: "navigation", message: "home" };

      expect(scrubBreadcrumb(breadcrumb)).toBe(breadcrumb);
    });
  });

  describe("initSentry", () => {
    it("should do nothing while the DSN is empty", () => {
      initSentry();
      reportError(new Error("boom"));

      expect(Sentry.init).not.toHaveBeenCalled();
      expect(Sentry.captureException).not.toHaveBeenCalled();
    });

    it("should initialise once with ids-only settings when a DSN is set", () => {
      const helper = loadWithDsn("https://key@sentry.test/1");

      helper.initSentry();
      helper.initSentry();

      expect(Sentry.init).toHaveBeenCalledTimes(1);
      expect(Sentry.init).toHaveBeenCalledWith(
        expect.objectContaining({
          dsn: "https://key@sentry.test/1",
          environment: "test",
          sendDefaultPii: false,
          tracesSampleRate: 0,
        }),
      );
    });
  });

  describe("reportError", () => {
    it("should send the error to Sentry once initialised", () => {
      const helper = loadWithDsn("https://key@sentry.test/1");
      const error = new Error("boom");

      helper.initSentry();
      helper.reportError(error);

      expect(Sentry.captureException).toHaveBeenCalledWith(error);
    });
  });
});
```

#### `src/helpers/analytics.helper.ts`

```ts
// Helpers
import { reportError } from "@/helpers/sentry.helper";

// Capture Event
// Dev-only log for now: the app has no product analytics yet.
export const captureEvent = (event: unknown): void => {
  if (__DEV__) {
    // eslint-disable-next-line no-console
    console.log(event);
  }
};

// Capture Error
// Logged in dev; sent to Sentry whenever it is on.
export const captureError = (error: unknown): void => {
  if (__DEV__) {
    // eslint-disable-next-line no-console
    console.error(error);
  }

  reportError(error);
};
```

#### `src/helpers/__tests__/analytics.helper.test.ts`

```ts
// bunx jest src/helpers/__tests__/analytics.helper.test.ts

import { captureError, captureEvent } from "@/helpers/analytics.helper";
import { reportError } from "@/helpers/sentry.helper";

jest.mock("@/helpers/sentry.helper", () => ({
  reportError: jest.fn(),
}));

describe("analytics.helper", () => {
  describe("captureEvent", () => {
    it("should log the event in development", () => {
      const spy = jest
        .spyOn(console, "log")
        .mockImplementation(() => undefined);

      captureEvent("event:test");

      expect(spy).toHaveBeenCalledWith("event:test");

      spy.mockRestore();
    });
  });

  describe("captureError", () => {
    it("should log the error in development", () => {
      const spy = jest
        .spyOn(console, "error")
        .mockImplementation(() => undefined);
      const error = new Error("boom");

      captureError(error);

      expect(spy).toHaveBeenCalledWith(error);

      spy.mockRestore();
    });

    it("should report the error to Sentry", () => {
      const spy = jest
        .spyOn(console, "error")
        .mockImplementation(() => undefined);
      const error = new Error("boom");

      captureError(error);

      expect(reportError).toHaveBeenCalledWith(error);

      spy.mockRestore();
    });
  });

  describe("outside development", () => {
    const globalRef = globalThis as typeof globalThis & { __DEV__: boolean };

    it("should not log events or errors when __DEV__ is false", () => {
      const logSpy = jest
        .spyOn(console, "log")
        .mockImplementation(() => undefined);
      const errorSpy = jest
        .spyOn(console, "error")
        .mockImplementation(() => undefined);
      const original = globalRef.__DEV__;
      globalRef.__DEV__ = false;

      captureEvent("event:test");
      captureError(new Error("boom"));

      expect(logSpy).not.toHaveBeenCalled();
      expect(errorSpy).not.toHaveBeenCalled();

      globalRef.__DEV__ = original;
      logSpy.mockRestore();
      errorSpy.mockRestore();
    });
  });
});
```

#### `src/helpers/query-client.helper.ts`

```ts
// Modules
import AsyncStorage from "@react-native-async-storage/async-storage";
import { QueryClient } from "@tanstack/react-query";
import { createAsyncStoragePersister } from "@tanstack/query-async-storage-persister";

// Constants
// Persisted queries are kept for a day so the app can show its last data
// offline. `gcTime` must be at least the persister's `maxAge`.
export const QUERY_CACHE_MAX_AGE = 1000 * 60 * 60 * 24;

// Client: server state goes through TanStack Query, keyed by table name then
// owner or tenant id (`["things", ownerId, …]`). Zustand holds client-only
// state.
export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      gcTime: QUERY_CACHE_MAX_AGE,
    },
  },
});

// Persister: the cache is saved to AsyncStorage for offline reads.
export const queryPersister = createAsyncStoragePersister({
  storage: AsyncStorage,
  key: "{{APP_SLUG}}.query-cache",
});
```

#### `src/helpers/__tests__/query-client.helper.test.ts`

```ts
// bunx jest src/helpers/__tests__/query-client.helper.test.ts

import {
  QUERY_CACHE_MAX_AGE,
  queryClient,
  queryPersister,
} from "@/helpers/query-client.helper";

describe("query-client.helper", () => {
  describe("queryClient", () => {
    it("should keep queries in memory as long as the persisted cache", () => {
      expect(queryClient.getDefaultOptions().queries?.gcTime).toBe(
        QUERY_CACHE_MAX_AGE,
      );
    });
  });

  describe("queryPersister", () => {
    it("should save and restore a client snapshot", async () => {
      const snapshot = {
        timestamp: 1,
        buster: "",
        clientState: { mutations: [], queries: [] },
      };

      await queryPersister.persistClient(snapshot);

      await expect(queryPersister.restoreClient()).resolves.toEqual(snapshot);
    });
  });
});
```

#### `src/helpers/supabase.helper.ts`

```ts
// Styles
import "react-native-url-polyfill/auto";

// Modules
import { createClient } from "@supabase/supabase-js";
import AsyncStorage from "@react-native-async-storage/async-storage";

// Global Types
import type { Database, Profile } from "@/types/db";
import type { UserProfile } from "@/types/app.types";

// Common
import { supabaseConfig } from "@/common/configs.common";

// Client: the single backend access point, typed with `Database` from
// src/types/db.ts. The session persists via AsyncStorage.
export const supabase = createClient<Database>(
  supabaseConfig.url,
  supabaseConfig.anonKey,
  {
    auth: {
      storage: AsyncStorage,
      autoRefreshToken: true,
      persistSession: true,
      detectSessionInUrl: false,
    },
  },
);

// ==================
// Mappers (DB row → app type). Never pass a raw row into a store or component.
// ==================

export const mapProfile = (
  row: Pick<Profile, "id" | "full_name" | "avatar_url">,
): UserProfile => ({
  uid: row.id,
  fullName: row.full_name,
  avatarUrl: row.avatar_url,
});
```

#### `src/helpers/__tests__/supabase.helper.test.ts`

```ts
// bunx jest src/helpers/__tests__/supabase.helper.test.ts

import { mapProfile, supabase } from "@/helpers/supabase.helper";

describe("supabase.helper", () => {
  describe("supabase", () => {
    it("should create the client", () => {
      expect(supabase).toBeDefined();
      expect(typeof supabase.from).toBe("function");
    });
  });

  describe("mapProfile", () => {
    it("should map a snake_case row to a camelCase profile", () => {
      const row = {
        id: "user-1",
        full_name: "Ada Lovelace",
        avatar_url: "https://example.com/a.png",
      };

      expect(mapProfile(row)).toEqual({
        uid: "user-1",
        fullName: "Ada Lovelace",
        avatarUrl: "https://example.com/a.png",
      });
    });

    it("should keep missing name and avatar as null", () => {
      const row = {
        id: "user-2",
        full_name: null,
        avatar_url: null,
      };

      const profile = mapProfile(row);

      expect(profile.fullName).toBeNull();
      expect(profile.avatarUrl).toBeNull();
    });
  });
});
```

#### `src/helpers/navigation.helper.ts`

```ts
// Modules
import { createNavigationContainerRef } from "@react-navigation/native";

// Global Types
import type { RootStackParamList } from "@/types/app.types";

// Navigation Ref
// Passed to NavigationContainer in app-navigator.tsx. Lets code outside a
// screen (the error boundary's 500 page, push handlers) navigate.
export const navigationRef = createNavigationContainerRef<RootStackParamList>();

// Reset To Home
// Clears the stack back to Home. A no-op while no navigator is mounted (e.g.
// when the error boundary has replaced it).
export const resetToHome = (): void => {
  if (!navigationRef.isReady()) {
    return;
  }

  navigationRef.reset({ index: 0, routes: [{ name: "Home" }] });
};
```

#### `src/helpers/__tests__/navigation.helper.test.ts`

```ts
// bunx jest src/helpers/__tests__/navigation.helper.test.ts

import { navigationRef, resetToHome } from "@/helpers/navigation.helper";

describe("navigation.helper", () => {
  afterEach(() => {
    jest.restoreAllMocks();
  });

  describe("resetToHome", () => {
    it("should do nothing before the navigator is ready", () => {
      jest.spyOn(navigationRef, "isReady").mockReturnValue(false);
      const reset = jest
        .spyOn(navigationRef, "reset")
        .mockImplementation(() => undefined);

      resetToHome();

      expect(reset).not.toHaveBeenCalled();
    });

    it("should reset the stack to Home once the navigator is ready", () => {
      jest.spyOn(navigationRef, "isReady").mockReturnValue(true);
      const reset = jest
        .spyOn(navigationRef, "reset")
        .mockImplementation(() => undefined);

      resetToHome();

      expect(reset).toHaveBeenCalledWith({
        index: 0,
        routes: [{ name: "Home" }],
      });
    });
  });
});
```

#### `src/stores/profile.store.ts`

```ts
// Modules
import { create } from "zustand";

// Global Types
import type { UserProfile } from "@/types/app.types";

// Types
type ProfileStore = {
  // State
  profile: UserProfile | null;

  // Actions
  setProfile: (profile: UserProfile | null) => void;
};

// Store
export const useProfileStore = create<ProfileStore>()((set) => ({
  // State
  profile: null,

  // Actions
  setProfile: (profile: UserProfile | null) => {
    return set(() => ({ profile }));
  },
}));
```

#### `src/stores/__tests__/profile.store.test.ts`

```ts
// bunx jest src/stores/__tests__/profile.store.test.ts

import { useProfileStore } from "@/stores/profile.store";
import type { UserProfile } from "@/types/app.types";

const profile: UserProfile = {
  uid: "user-1",
  fullName: "Ada Lovelace",
  avatarUrl: null,
};

describe("profile.store", () => {
  beforeEach(() => {
    useProfileStore.setState({ profile: null });
  });

  describe("setProfile", () => {
    it("should default the profile to null", () => {
      expect(useProfileStore.getState().profile).toBeNull();
    });

    it("should update the stored profile", () => {
      useProfileStore.getState().setProfile(profile);

      expect(useProfileStore.getState().profile).toEqual(profile);
    });

    it("should clear the profile when set to null", () => {
      useProfileStore.getState().setProfile(profile);

      useProfileStore.getState().setProfile(null);

      expect(useProfileStore.getState().profile).toBeNull();
    });
  });
});
```

#### `src/components/shared/if.shared.tsx`

The one component without a UI/Logic split: it is pure control flow.

```tsx
// Modules
import type React from "react";

// Types
type IfProps = {
  condition: boolean | unknown;
  renderWhenTrue?: React.ReactNode;
  renderWhenFalse?: React.ReactNode;
  children?: React.ReactNode;
};

// Component
export const If: React.FC<IfProps> = ({
  condition,
  renderWhenTrue = null,
  renderWhenFalse = null,
  children = null,
}): React.ReactNode => {
  if (children && condition) {
    return children;
  }

  if (condition) {
    return renderWhenTrue;
  }

  return renderWhenFalse;
};
```

#### `src/components/shared/__tests__/if.shared.test.tsx`

```tsx
// bunx jest src/components/shared/__tests__/if.shared.test.tsx

import { render } from "@testing-library/react-native";
import { Text } from "react-native";

import { If } from "@/components/shared/if.shared";

describe("if.shared", () => {
  describe("If", () => {
    it("should render renderWhenTrue when the condition is true", async () => {
      const { getByText } = await render(
        <If
          condition
          renderWhenTrue={<Text>true branch</Text>}
        />,
      );

      expect(getByText("true branch")).toBeTruthy();
    });

    it("should prefer children over renderWhenTrue when both are present", async () => {
      const { getByText, queryByText } = await render(
        <If
          condition
          renderWhenTrue={<Text>true branch</Text>}
        >
          <Text>child</Text>
        </If>,
      );

      expect(getByText("child")).toBeTruthy();
      expect(queryByText("true branch")).toBeNull();
    });

    it("should render renderWhenFalse when the condition is false", async () => {
      const { getByText, queryByText } = await render(
        <If
          condition={false}
          renderWhenTrue={<Text>true branch</Text>}
          renderWhenFalse={<Text>false branch</Text>}
        />,
      );

      expect(getByText("false branch")).toBeTruthy();
      expect(queryByText("true branch")).toBeNull();
    });

    it("should render nothing when false and no fallback is given", async () => {
      const { toJSON } = await render(<If condition={false} />);

      expect(toJSON()).toBeNull();
    });
  });
});
```

#### `src/components/shared/loading-state.shared.tsx`

```tsx
// Modules
import React from "react";
import { ActivityIndicator, View } from "react-native";

// Types
type LoadingStateUiProps = {
  size?: number | "small" | "large";
  color?: string;
};
type LoadingStateProps = LoadingStateUiProps;

// Component: UI
export const LoadingStateUi: React.FC<LoadingStateUiProps> = ({
  size,
  color,
}): React.ReactNode => {
  return (
    <View className="items-center justify-center">
      <ActivityIndicator
        accessibilityLabel="Loading"
        size={size}
        color={color}
      />
    </View>
  );
};

// Component: Logic
export const LoadingState: React.FC<LoadingStateProps> = ({
  size,
  color,
}): React.ReactNode => {
  return (
    <LoadingStateUi
      size={size}
      color={color}
    />
  );
};
```

#### `src/components/shared/__tests__/loading-state.shared.test.tsx`

```tsx
// bunx jest src/components/shared/__tests__/loading-state.shared.test.tsx

import { render } from "@testing-library/react-native";

import { LoadingState } from "@/components/shared/loading-state.shared";

describe("loading-state.shared", () => {
  describe("LoadingState", () => {
    it("should render an accessible spinner", async () => {
      const { getByLabelText } = await render(<LoadingState />);

      expect(getByLabelText("Loading")).toBeTruthy();
    });
  });
});
```

#### `src/components/shared/when-online.shared.tsx`

```tsx
// Modules
import React from "react";
import * as Network from "expo-network";

// Types
type WhenOnlineUiProps = {
  isOnline: boolean;
  children: React.ReactNode;
};
type WhenOnlineProps = {
  children: React.ReactNode;
};

// Component: UI
export const WhenOnlineUi: React.FC<WhenOnlineUiProps> = ({
  isOnline,
  children,
}): React.ReactNode => {
  if (isOnline) {
    return children;
  }

  return null;
};

// Component: Logic
export const WhenOnline: React.FC<WhenOnlineProps> = ({
  children,
}): React.ReactNode => {
  // Hooks
  const networkState = Network.useNetworkState();

  // Local Variables
  const isOnline = Boolean(
    networkState.type &&
    networkState.isConnected &&
    networkState.isInternetReachable,
  );

  // Render
  return <WhenOnlineUi isOnline={isOnline}>{children}</WhenOnlineUi>;
};
```

#### `src/components/shared/__tests__/when-online.shared.test.tsx`

```tsx
// bunx jest src/components/shared/__tests__/when-online.shared.test.tsx

import { render } from "@testing-library/react-native";
import { Text } from "react-native";
import * as Network from "expo-network";

import {
  WhenOnline,
  WhenOnlineUi,
} from "@/components/shared/when-online.shared";

jest.mock("expo-network", () => ({
  useNetworkState: jest.fn(),
}));

const mockNetwork = (state: Partial<Network.NetworkState>) => {
  (Network.useNetworkState as jest.Mock).mockReturnValue(state);
};

describe("when-online.shared", () => {
  describe("WhenOnlineUi", () => {
    it("should render children when online", async () => {
      const { getByText } = await render(
        <WhenOnlineUi isOnline>
          <Text>online content</Text>
        </WhenOnlineUi>,
      );

      expect(getByText("online content")).toBeTruthy();
    });

    it("should render nothing when offline", async () => {
      const { queryByText } = await render(
        <WhenOnlineUi isOnline={false}>
          <Text>online content</Text>
        </WhenOnlineUi>,
      );

      expect(queryByText("online content")).toBeNull();
    });
  });

  describe("WhenOnline", () => {
    it("should show children when the network is connected", async () => {
      mockNetwork({
        type: "WIFI" as Network.NetworkStateType,
        isConnected: true,
        isInternetReachable: true,
      });

      const { getByText } = await render(
        <WhenOnline>
          <Text>hello</Text>
        </WhenOnline>,
      );

      expect(getByText("hello")).toBeTruthy();
    });

    it("should hide children while the network state is unknown", async () => {
      mockNetwork({ type: undefined });

      const { queryByText } = await render(
        <WhenOnline>
          <Text>hello</Text>
        </WhenOnline>,
      );

      expect(queryByText("hello")).toBeNull();
    });
  });
});
```

#### `src/components/shared/when-offline.shared.tsx`

```tsx
// Modules
import React from "react";
import * as Network from "expo-network";

// Types
type WhenOfflineUiProps = {
  isOffline: boolean;
  children: React.ReactNode;
};
type WhenOfflineProps = {
  children: React.ReactNode;
};

// Component: UI
export const WhenOfflineUi: React.FC<WhenOfflineUiProps> = ({
  isOffline,
  children,
}): React.ReactNode => {
  if (isOffline) {
    return children;
  }

  return null;
};

// Component: Logic
export const WhenOffline: React.FC<WhenOfflineProps> = ({
  children,
}): React.ReactNode => {
  // Hooks
  const networkState = Network.useNetworkState();

  // Local Variables
  const isKnown = Boolean(networkState.type);
  const isOnline = Boolean(
    networkState.isConnected && networkState.isInternetReachable,
  );
  const isOffline = isKnown && !isOnline;

  // Render
  return <WhenOfflineUi isOffline={isOffline}>{children}</WhenOfflineUi>;
};
```

#### `src/components/shared/__tests__/when-offline.shared.test.tsx`

```tsx
// bunx jest src/components/shared/__tests__/when-offline.shared.test.tsx

import { render } from "@testing-library/react-native";
import { Text } from "react-native";
import * as Network from "expo-network";

import {
  WhenOffline,
  WhenOfflineUi,
} from "@/components/shared/when-offline.shared";

jest.mock("expo-network", () => ({
  useNetworkState: jest.fn(),
}));

const mockNetwork = (state: Partial<Network.NetworkState>) => {
  (Network.useNetworkState as jest.Mock).mockReturnValue(state);
};

describe("when-offline.shared", () => {
  describe("WhenOfflineUi", () => {
    it("should render children when offline", async () => {
      const { getByText } = await render(
        <WhenOfflineUi isOffline>
          <Text>offline content</Text>
        </WhenOfflineUi>,
      );

      expect(getByText("offline content")).toBeTruthy();
    });

    it("should render nothing when not offline", async () => {
      const { queryByText } = await render(
        <WhenOfflineUi isOffline={false}>
          <Text>offline content</Text>
        </WhenOfflineUi>,
      );

      expect(queryByText("offline content")).toBeNull();
    });
  });

  describe("WhenOffline", () => {
    it("should show children when the network is disconnected", async () => {
      mockNetwork({
        type: "WIFI" as Network.NetworkStateType,
        isConnected: false,
        isInternetReachable: false,
      });

      const { getByText } = await render(
        <WhenOffline>
          <Text>you are offline</Text>
        </WhenOffline>,
      );

      expect(getByText("you are offline")).toBeTruthy();
    });

    it("should hide children when the network is connected", async () => {
      mockNetwork({
        type: "WIFI" as Network.NetworkStateType,
        isConnected: true,
        isInternetReachable: true,
      });

      const { queryByText } = await render(
        <WhenOffline>
          <Text>you are offline</Text>
        </WhenOffline>,
      );

      expect(queryByText("you are offline")).toBeNull();
    });

    it("should hide children while the network state is unknown", async () => {
      mockNetwork({ type: undefined });

      const { queryByText } = await render(
        <WhenOffline>
          <Text>you are offline</Text>
        </WhenOffline>,
      );

      expect(queryByText("you are offline")).toBeNull();
    });
  });
});
```

#### `src/components/shared/page-footer.shared.tsx`

```tsx
// Modules
import React from "react";
import { Text, View } from "react-native";

// Shared
import { WhenOffline } from "@/components/shared/when-offline.shared";

// Types
type PageFooterUiProps = {};
type PageFooterProps = {};

// Component: UI
export const PageFooterUi: React.FC<
  PageFooterUiProps
> = (): React.ReactNode => {
  return (
    <View className="flex w-full flex-col bg-bg">
      {/* Offline Message */}
      <WhenOffline>
        <View className="flex w-full flex-row items-center justify-center bg-danger py-3">
          <Text
            allowFontScaling={false}
            className="-mt-[1px] text-sm text-white font-sans-regular"
          >
            You are offline
          </Text>
        </View>
      </WhenOffline>
    </View>
  );
};

// Component: Logic
export const PageFooter: React.FC<PageFooterProps> = (): React.ReactNode => {
  return <PageFooterUi />;
};
```

#### `src/components/shared/__tests__/page-footer.shared.test.tsx`

```tsx
// bunx jest src/components/shared/__tests__/page-footer.shared.test.tsx

import { render } from "@testing-library/react-native";
import * as Network from "expo-network";

import { PageFooter } from "@/components/shared/page-footer.shared";

jest.mock("expo-network", () => ({
  useNetworkState: jest.fn(),
}));

const mockNetwork = (state: Partial<Network.NetworkState>) => {
  (Network.useNetworkState as jest.Mock).mockReturnValue(state);
};

describe("page-footer.shared", () => {
  describe("PageFooter", () => {
    it("should show the offline banner when disconnected", async () => {
      mockNetwork({
        type: "WIFI" as Network.NetworkStateType,
        isConnected: false,
        isInternetReachable: false,
      });

      const { getByText } = await render(<PageFooter />);

      expect(getByText("You are offline")).toBeTruthy();
    });

    it("should hide the offline banner when connected", async () => {
      mockNetwork({
        type: "WIFI" as Network.NetworkStateType,
        isConnected: true,
        isInternetReachable: true,
      });

      const { queryByText } = await render(<PageFooter />);

      expect(queryByText("You are offline")).toBeNull();
    });
  });
});
```

#### `src/components/shared/page-header.shared.tsx`

```tsx
// Modules
import React from "react";
import { Text, View } from "react-native";

// Shared
import { If } from "@/components/shared/if.shared";

// Types
type PageHeaderUiProps = {
  title?: string;
  withDragHandle?: boolean;
  bottomComponent?: React.ReactNode;
  centerComponent?: React.ReactNode;
  rightComponent?: React.ReactNode;
  leftComponent?: React.ReactNode;
  shouldShowLeftComponent: boolean;
  shouldShowCenterComponent: boolean;
  shouldShowRightComponent: boolean;
  shouldShowBottomComponent: boolean;
};
type PageHeaderProps = {
  title?: string;
  withDragHandle?: boolean;
  bottomComponent?: React.ReactNode;
  centerComponent?: React.ReactNode;
  rightComponent?: React.ReactNode;
  leftComponent?: React.ReactNode;
};

// Component: UI
export const PageHeaderUi: React.FC<PageHeaderUiProps> = ({
  title,
  withDragHandle,
  bottomComponent,
  centerComponent,
  rightComponent,
  leftComponent,
  shouldShowLeftComponent,
  shouldShowCenterComponent,
  shouldShowRightComponent,
  shouldShowBottomComponent,
}): React.ReactNode => {
  return (
    <View className="flex w-full flex-col gap-y-4 bg-bg p-4">
      {/* Drag Handle */}
      <If condition={withDragHandle}>
        <View className="flex w-full items-center justify-center pt-2">
          <View className="h-1 w-12 rounded-full bg-line-strong" />
        </View>
      </If>

      <View className="flex w-full flex-row items-center justify-between">
        {/* Left */}
        <View className="flex w-20 flex-shrink-0 flex-row justify-start">
          <If condition={shouldShowLeftComponent}>{leftComponent}</If>
        </View>

        {/* Center */}
        <View className="flex w-auto flex-row items-center justify-center">
          <If
            condition={shouldShowCenterComponent}
            renderWhenTrue={centerComponent}
            renderWhenFalse={
              <If condition={title}>
                <Text
                  allowFontScaling={false}
                  className="text-xl text-text font-sans-semibold"
                >
                  {title}
                </Text>
              </If>
            }
          />
        </View>

        {/* Right */}
        <View className="flex w-20 flex-shrink-0 flex-row justify-end">
          <If condition={shouldShowRightComponent}>{rightComponent}</If>
        </View>
      </View>

      {/* Bottom */}
      <If condition={shouldShowBottomComponent}>
        <View className="w-full pt-4">{bottomComponent}</View>
      </If>
    </View>
  );
};

// Component: Logic
export const PageHeader: React.FC<PageHeaderProps> = ({
  title,
  withDragHandle,
  bottomComponent,
  centerComponent,
  rightComponent,
  leftComponent,
}): React.ReactNode => {
  // Local Variables
  const shouldShowLeftComponent = React.isValidElement(leftComponent);
  const shouldShowCenterComponent = React.isValidElement(centerComponent);
  const shouldShowRightComponent = React.isValidElement(rightComponent);
  const shouldShowBottomComponent = React.isValidElement(bottomComponent);

  // Render
  return (
    <PageHeaderUi
      title={title}
      withDragHandle={withDragHandle}
      bottomComponent={bottomComponent}
      centerComponent={centerComponent}
      rightComponent={rightComponent}
      leftComponent={leftComponent}
      shouldShowLeftComponent={shouldShowLeftComponent}
      shouldShowCenterComponent={shouldShowCenterComponent}
      shouldShowRightComponent={shouldShowRightComponent}
      shouldShowBottomComponent={shouldShowBottomComponent}
    />
  );
};
```

#### `src/components/shared/__tests__/page-header.shared.test.tsx`

```tsx
// bunx jest src/components/shared/__tests__/page-header.shared.test.tsx

import { render } from "@testing-library/react-native";
import { Text } from "react-native";

import { PageHeader } from "@/components/shared/page-header.shared";

describe("page-header.shared", () => {
  describe("PageHeader", () => {
    it("should render the title", async () => {
      const { getByText } = await render(<PageHeader title="Settings" />);

      expect(getByText("Settings")).toBeTruthy();
    });

    it("should render the left, right, and bottom components", async () => {
      const { getByText } = await render(
        <PageHeader
          title="Settings"
          withDragHandle
          leftComponent={<Text>left</Text>}
          rightComponent={<Text>right</Text>}
          bottomComponent={<Text>bottom</Text>}
        />,
      );

      expect(getByText("left")).toBeTruthy();
      expect(getByText("right")).toBeTruthy();
      expect(getByText("bottom")).toBeTruthy();
    });

    it("should render a center component instead of the title", async () => {
      const { getByText, queryByText } = await render(
        <PageHeader
          title="Settings"
          centerComponent={<Text>custom center</Text>}
        />,
      );

      expect(getByText("custom center")).toBeTruthy();
      expect(queryByText("Settings")).toBeNull();
    });
  });
});
```

#### `src/components/shared/page-wrapper.shared.tsx`

```tsx
// Modules
import React from "react";
import { View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";

// Shared
import { If } from "@/components/shared/if.shared";

// Types
type PageWrapperUiProps = {
  classes: string;
  shouldShowHeader: boolean;
  shouldShowFooter: boolean;
  headerComponent?: React.ReactNode;
  footerComponent?: React.ReactNode;
  children: React.ReactNode;
};
type PageWrapperProps = {
  extraClasses?: string;
  headerComponent?: React.ReactNode;
  footerComponent?: React.ReactNode;
  children: React.ReactNode;
};

// Component: UI
export const PageWrapperUi: React.FC<PageWrapperUiProps> = ({
  classes,
  shouldShowHeader,
  shouldShowFooter,
  headerComponent,
  footerComponent,
  children,
}): React.ReactNode => {
  return (
    <View className={classes}>
      {/* Header */}
      <If condition={shouldShowHeader}>
        <View className="flex-shrink-0 border-b border-line">
          <SafeAreaView className="bg-bg">{headerComponent}</SafeAreaView>
        </View>
      </If>

      {/* Content */}
      <View className="flex-1">{children}</View>

      {/* Footer */}
      <If condition={shouldShowFooter}>
        <View className="flex-shrink-0 bg-bg">
          <SafeAreaView>{footerComponent}</SafeAreaView>
        </View>
      </If>
    </View>
  );
};

// Component: Logic
export const PageWrapper: React.FC<PageWrapperProps> = ({
  extraClasses,
  headerComponent,
  footerComponent,
  children,
}): React.ReactNode => {
  // Local Variables
  let classes = `flex-1 bg-bg`;

  if (extraClasses) {
    classes = `${classes} ${extraClasses}`;
  }

  const shouldShowHeader = React.isValidElement(headerComponent);
  const shouldShowFooter = React.isValidElement(footerComponent);

  // Render
  return (
    <PageWrapperUi
      classes={classes}
      shouldShowHeader={shouldShowHeader}
      shouldShowFooter={shouldShowFooter}
      headerComponent={headerComponent}
      footerComponent={footerComponent}
    >
      {children}
    </PageWrapperUi>
  );
};
```

#### `src/components/shared/__tests__/page-wrapper.shared.test.tsx`

```tsx
// bunx jest src/components/shared/__tests__/page-wrapper.shared.test.tsx

import { render } from "@testing-library/react-native";
import { Text } from "react-native";

import { PageWrapper } from "@/components/shared/page-wrapper.shared";

describe("page-wrapper.shared", () => {
  describe("PageWrapper", () => {
    it("should render its children", async () => {
      const { getByText } = await render(
        <PageWrapper>
          <Text>page content</Text>
        </PageWrapper>,
      );

      expect(getByText("page content")).toBeTruthy();
    });

    it("should render the header and footer components", async () => {
      const { getByText } = await render(
        <PageWrapper
          extraClasses="px-4"
          headerComponent={<Text>header</Text>}
          footerComponent={<Text>footer</Text>}
        >
          <Text>page content</Text>
        </PageWrapper>,
      );

      expect(getByText("header")).toBeTruthy();
      expect(getByText("footer")).toBeTruthy();
      expect(getByText("page content")).toBeTruthy();
    });
  });
});
```

#### `src/components/shared/timeago.shared.tsx`

```tsx
// Modules
import React from "react";
import { Text } from "react-native";
import { DateTime } from "luxon";

// Types
type TimeagoUiProps = {
  value: string;
};
type TimeagoProps = {
  timestamp: number;
};

// Format Timeago
const formatTimeago = (timestamp: number): string => {
  let value = String(DateTime.fromMillis(timestamp).toRelative());

  if (/seconds ago/gi.test(value)) {
    value = "Just now";
  }

  if (/minute ago/gi.test(value)) {
    value = "a minute ago";
  }

  if (/^[2-4] minutes ago*/gi.test(value)) {
    value = "a few minutes ago";
  }

  if (/([\d]+) (days|month|months|year|years) ago/gi.test(value)) {
    value = DateTime.fromMillis(timestamp).toFormat("dd LLLL yyyy");
  }

  return value;
};

// Component: UI
export const TimeagoUi: React.FC<TimeagoUiProps> = ({
  value,
}): React.ReactNode => {
  return <Text className="font-sans-regular">{value}</Text>;
};

// Component: Logic
export const Timeago: React.FC<TimeagoProps> = ({
  timestamp,
}): React.ReactNode => {
  // State — a tick that forces a re-render each minute so relative time stays fresh.
  const [, setTick] = React.useState<number>(0);

  // Effects
  React.useEffect(() => {
    const interval = setInterval(() => {
      setTick((tick) => tick + 1);
    }, 60000);

    return () => {
      clearInterval(interval);
    };
  }, []);

  // Local Variables
  const value = formatTimeago(timestamp);

  // Render
  return <TimeagoUi value={value} />;
};
```

#### `src/components/shared/__tests__/timeago.shared.test.tsx`

```tsx
// bunx jest src/components/shared/__tests__/timeago.shared.test.tsx

import { act, render } from "@testing-library/react-native";

import { Timeago, TimeagoUi } from "@/components/shared/timeago.shared";

const secondsAgo = (seconds: number) => Date.now() - seconds * 1000;

describe("timeago.shared", () => {
  describe("TimeagoUi", () => {
    it("should render the provided value", async () => {
      const { getByText } = await render(<TimeagoUi value="Just now" />);

      expect(getByText("Just now")).toBeTruthy();
    });
  });

  describe("Timeago", () => {
    it("should show 'Just now' for a recent timestamp", async () => {
      const { getByText } = await render(<Timeago timestamp={secondsAgo(5)} />);

      expect(getByText("Just now")).toBeTruthy();
    });

    it("should show 'a minute ago' around one minute", async () => {
      const { getByText } = await render(
        <Timeago timestamp={secondsAgo(65)} />,
      );

      expect(getByText("a minute ago")).toBeTruthy();
    });

    it("should show 'a few minutes ago' for a few minutes", async () => {
      const { getByText } = await render(
        <Timeago timestamp={secondsAgo(3 * 60)} />,
      );

      expect(getByText("a few minutes ago")).toBeTruthy();
    });

    it("should keep the relative label for longer minute spans", async () => {
      const { getByText } = await render(
        <Timeago timestamp={secondsAgo(30 * 60)} />,
      );

      expect(getByText("30 minutes ago")).toBeTruthy();
    });

    it("should format an absolute date for spans of days or more", async () => {
      const { getByText } = await render(
        <Timeago timestamp={secondsAgo(10 * 24 * 60 * 60)} />,
      );

      expect(getByText(/^\d{2} \w+ \d{4}$/)).toBeTruthy();
    });

    it("should re-render on its one-minute interval", async () => {
      jest.useFakeTimers();

      try {
        const timestamp = Date.now() - 10 * 24 * 60 * 60 * 1000;
        const { getByText } = await render(<Timeago timestamp={timestamp} />);

        await act(async () => {
          jest.advanceTimersByTime(60000);
        });

        expect(getByText(/^\d{2} \w+ \d{4}$/)).toBeTruthy();
      } finally {
        jest.useRealTimers();
      }
    });
  });
});
```

#### `src/components/shared/status-page.shared.tsx`

The shared layout of the 404 and 500 pages.

```tsx
// Modules
import React from "react";
import { Pressable, Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";

// Types
type StatusPageUiProps = {
  code: string;
  title: string;
  message: string;
  actionLabel: string;
  onPressAction: () => void;
};
type StatusPageProps = StatusPageUiProps;

// Component: UI
export const StatusPageUi: React.FC<StatusPageUiProps> = ({
  code,
  title,
  message,
  actionLabel,
  onPressAction,
}): React.ReactNode => {
  return (
    <SafeAreaView className="flex-1 bg-bg">
      {/* Content */}
      <View className="flex-1 items-center justify-center px-6">
        <Text className="mb-4 text-6xl text-accent font-sans-black">
          {code}
        </Text>

        <Text className="mb-2 text-center text-2xl text-text font-sans-semibold">
          {title}
        </Text>

        <Text className="text-center text-base text-muted font-sans-regular">
          {message}
        </Text>
      </View>

      {/* Footer */}
      <View className="px-6 pb-6">
        <Pressable
          accessibilityRole="button"
          className="h-12 w-full items-center justify-center rounded-lg bg-accent active:opacity-80"
          onPress={onPressAction}
        >
          <Text className="text-accent-fg font-sans-semibold">
            {actionLabel}
          </Text>
        </Pressable>
      </View>
    </SafeAreaView>
  );
};

// Component: Logic
export const StatusPage: React.FC<StatusPageProps> = ({
  code,
  title,
  message,
  actionLabel,
  onPressAction,
}): React.ReactNode => {
  return (
    <StatusPageUi
      code={code}
      title={title}
      message={message}
      actionLabel={actionLabel}
      onPressAction={onPressAction}
    />
  );
};
```

#### `src/components/shared/__tests__/status-page.shared.test.tsx`

```tsx
// bunx jest src/components/shared/__tests__/status-page.shared.test.tsx

import { fireEvent, render } from "@testing-library/react-native";

import {
  StatusPage,
  StatusPageUi,
} from "@/components/shared/status-page.shared";

describe("status-page.shared", () => {
  describe("StatusPageUi", () => {
    it("should render the code, title, message and action", async () => {
      const onPressAction = jest.fn();

      const { getByText } = await render(
        <StatusPageUi
          code="418"
          title="Teapot"
          message="Short and stout."
          actionLabel="Pour"
          onPressAction={onPressAction}
        />,
      );

      expect(getByText("418")).toBeTruthy();
      expect(getByText("Teapot")).toBeTruthy();
      expect(getByText("Short and stout.")).toBeTruthy();

      fireEvent.press(getByText("Pour"));

      expect(onPressAction).toHaveBeenCalledTimes(1);
    });
  });

  describe("StatusPage", () => {
    it("should pass its props to the UI", async () => {
      const onPressAction = jest.fn();

      const { getByText } = await render(
        <StatusPage
          code="418"
          title="Teapot"
          message="Short and stout."
          actionLabel="Pour"
          onPressAction={onPressAction}
        />,
      );

      fireEvent.press(getByText("Pour"));

      expect(onPressAction).toHaveBeenCalledTimes(1);
    });
  });
});
```

#### `src/components/pages/home/home.tsx` (the Hello World page)

```tsx
// Modules
import React from "react";
import { Text, View } from "react-native";

// Common
import { appConfig } from "@/common/configs.common";

// Shared
import { PageHeader } from "@/components/shared/page-header.shared";
import { PageWrapper } from "@/components/shared/page-wrapper.shared";

// Types
type HomeUiProps = {
  appName: string;
};
type HomeProps = {};

// Component: UI
export const HomeUi: React.FC<HomeUiProps> = ({
  appName,
}): React.ReactNode => {
  return (
    <PageWrapper headerComponent={<PageHeader title={appName} />}>
      <View className="flex-1 items-center justify-center px-6">
        <Text className="text-3xl text-text font-sans-bold">Hello, world</Text>

        <Text className="mt-2 text-center text-base text-muted font-sans-regular">
          Edit src/components/pages/home/home.tsx to get started.
        </Text>
      </View>
    </PageWrapper>
  );
};

// Component: Logic
export const Home: React.FC<HomeProps> = (): React.ReactNode => {
  return <HomeUi appName={appConfig.name} />;
};
```

#### `src/components/pages/home/__tests__/home.test.tsx`

```tsx
// bunx jest src/components/pages/home/__tests__/home.test.tsx

import { render } from "@testing-library/react-native";

import { Home, HomeUi } from "@/components/pages/home/home";

describe("home", () => {
  describe("HomeUi", () => {
    it("should greet the world under the app name", async () => {
      const { getByText } = await render(<HomeUi appName="Acme" />);

      expect(getByText("Acme")).toBeTruthy();
      expect(getByText("Hello, world")).toBeTruthy();
    });
  });

  describe("Home", () => {
    it("should show the configured app name", async () => {
      const { getByText } = await render(<Home />);

      expect(getByText("{{APP_NAME}}")).toBeTruthy();
      expect(getByText("Hello, world")).toBeTruthy();
    });
  });
});
```

#### `src/components/pages/not-found/not-found.tsx` (404)

```tsx
// Modules
import React from "react";

// Helpers
import { resetToHome } from "@/helpers/navigation.helper";

// Shared
import { StatusPage } from "@/components/shared/status-page.shared";

// Types
type NotFoundUiProps = {
  onPressHome: () => void;
};
type NotFoundProps = {};

// Component: UI
export const NotFoundUi: React.FC<NotFoundUiProps> = ({
  onPressHome,
}): React.ReactNode => {
  return (
    <StatusPage
      code="404"
      title="Page not found"
      message="The page you're looking for doesn't exist or has moved."
      actionLabel="Go Home"
      onPressAction={onPressHome}
    />
  );
};

// Component: Logic
export const NotFound: React.FC<NotFoundProps> = (): React.ReactNode => {
  // Handlers: Logical
  const onPressHome = (): void => {
    resetToHome();
  };

  // Render
  return <NotFoundUi onPressHome={onPressHome} />;
};
```

#### `src/components/pages/not-found/__tests__/not-found.test.tsx`

```tsx
// bunx jest src/components/pages/not-found/__tests__/not-found.test.tsx

import { fireEvent, render } from "@testing-library/react-native";

import { NotFound, NotFoundUi } from "@/components/pages/not-found/not-found";
import { resetToHome } from "@/helpers/navigation.helper";

jest.mock("@/helpers/navigation.helper", () => ({
  resetToHome: jest.fn(),
}));

describe("not-found", () => {
  describe("NotFoundUi", () => {
    it("should explain the page is missing and call onPressHome", async () => {
      const onPressHome = jest.fn();

      const { getByText } = await render(
        <NotFoundUi onPressHome={onPressHome} />,
      );

      expect(getByText("404")).toBeTruthy();
      expect(getByText("Page not found")).toBeTruthy();

      fireEvent.press(getByText("Go Home"));

      expect(onPressHome).toHaveBeenCalledTimes(1);
    });
  });

  describe("NotFound", () => {
    it("should go back to Home when tapped", async () => {
      const { getByText } = await render(<NotFound />);

      fireEvent.press(getByText("Go Home"));

      expect(resetToHome).toHaveBeenCalledTimes(1);
    });
  });
});
```

#### `src/components/pages/server-error/server-error.tsx` (500)

Both the `/500` route and the error-boundary fallback. It must not use navigation hooks (see section 3).

```tsx
// Modules
import React from "react";

// Helpers
import { resetToHome } from "@/helpers/navigation.helper";

// Shared
import { StatusPage } from "@/components/shared/status-page.shared";

// Types
type ServerErrorUiProps = {
  onPressRetry: () => void;
};
type ServerErrorProps = {
  onReset?: () => void;
};

// Component: UI
export const ServerErrorUi: React.FC<ServerErrorUiProps> = ({
  onPressRetry,
}): React.ReactNode => {
  return (
    <StatusPage
      code="500"
      title="Something went wrong"
      message="An unexpected error occurred. Please try again."
      actionLabel="Try Again"
      onPressAction={onPressRetry}
    />
  );
};

// Component: Logic
export const ServerError: React.FC<ServerErrorProps> = ({
  onReset,
}): React.ReactNode => {
  // Handlers: Logical
  const onPressRetry = (): void => {
    if (onReset) {
      onReset();
    }

    resetToHome();
  };

  // Render
  return <ServerErrorUi onPressRetry={onPressRetry} />;
};
```

#### `src/components/pages/server-error/__tests__/server-error.test.tsx`

```tsx
// bunx jest src/components/pages/server-error/__tests__/server-error.test.tsx

import { fireEvent, render } from "@testing-library/react-native";

import {
  ServerError,
  ServerErrorUi,
} from "@/components/pages/server-error/server-error";
import { resetToHome } from "@/helpers/navigation.helper";

jest.mock("@/helpers/navigation.helper", () => ({
  resetToHome: jest.fn(),
}));

describe("server-error", () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  describe("ServerErrorUi", () => {
    it("should explain the error and call onPressRetry", async () => {
      const onPressRetry = jest.fn();

      const { getByText } = await render(
        <ServerErrorUi onPressRetry={onPressRetry} />,
      );

      expect(getByText("500")).toBeTruthy();
      expect(getByText("Something went wrong")).toBeTruthy();

      fireEvent.press(getByText("Try Again"));

      expect(onPressRetry).toHaveBeenCalledTimes(1);
    });
  });

  describe("ServerError", () => {
    it("should reset the error and go back to Home when tapped", async () => {
      const onReset = jest.fn();

      const { getByText } = await render(<ServerError onReset={onReset} />);

      fireEvent.press(getByText("Try Again"));

      expect(onReset).toHaveBeenCalledTimes(1);
      expect(resetToHome).toHaveBeenCalledTimes(1);
    });

    it("should go back to Home when shown as a route", async () => {
      const { getByText } = await render(<ServerError />);

      fireEvent.press(getByText("Try Again"));

      expect(resetToHome).toHaveBeenCalledTimes(1);
    });
  });
});
```

#### `src/components/app-interstitial.tsx`

```tsx
// Modules
import React from "react";
import { ActivityIndicator, View } from "react-native";

// Types
type AppInterstitialUiProps = {};
type AppInterstitialProps = {};

// Component: UI
export const AppInterstitialUi: React.FC<
  AppInterstitialUiProps
> = (): React.ReactNode => {
  return (
    <View className="flex-1 items-center justify-center bg-bg">
      <ActivityIndicator
        accessibilityLabel="Loading"
        color="#059669"
      />
    </View>
  );
};

// Component: Logic
export const AppInterstitial: React.FC<
  AppInterstitialProps
> = (): React.ReactNode => {
  return <AppInterstitialUi />;
};
```

#### `src/components/__tests__/app-interstitial.test.tsx`

```tsx
// bunx jest src/components/__tests__/app-interstitial.test.tsx

import { render } from "@testing-library/react-native";

import {
  AppInterstitial,
  AppInterstitialUi,
} from "@/components/app-interstitial";

describe("app-interstitial", () => {
  describe("AppInterstitialUi", () => {
    it("should render a loading spinner", async () => {
      const { getByLabelText } = await render(<AppInterstitialUi />);

      expect(getByLabelText("Loading")).toBeTruthy();
    });
  });

  describe("AppInterstitial", () => {
    it("should render its UI", async () => {
      const { getByLabelText } = await render(<AppInterstitial />);

      expect(getByLabelText("Loading")).toBeTruthy();
    });
  });
});
```

#### `src/components/app-error-boundary.tsx`

```tsx
// Modules
import React from "react";

// Helpers
import { captureError } from "@/helpers/analytics.helper";

// Pages
import { ServerError } from "@/components/pages/server-error/server-error";

// Types
type AppErrorBoundaryProps = {
  children: React.ReactNode;
};
type AppErrorBoundaryState = {
  shouldShowFallbackUi: boolean;
};

// Component: Logic
// A class, because only class components catch render errors. Its UI is the
// 500 page, which renders outside the navigator.
export class AppErrorBoundary extends React.Component<
  AppErrorBoundaryProps,
  AppErrorBoundaryState
> {
  // State
  state: AppErrorBoundaryState = {
    shouldShowFallbackUi: false,
  };

  static getDerivedStateFromError(): AppErrorBoundaryState {
    return {
      shouldShowFallbackUi: true,
    };
  }

  componentDidCatch(error: Error) {
    captureError(error);
  }

  // Handlers: Logical
  onReset = (): void => {
    this.setState({ shouldShowFallbackUi: false });
  };

  // Render
  render(): React.ReactNode {
    const { shouldShowFallbackUi } = this.state;
    const { children } = this.props;

    if (!shouldShowFallbackUi) {
      return children;
    }

    return <ServerError onReset={this.onReset} />;
  }
}
```

#### `src/components/__tests__/app-error-boundary.test.tsx`

```tsx
// bunx jest src/components/__tests__/app-error-boundary.test.tsx

import { fireEvent, render } from "@testing-library/react-native";
import { Text } from "react-native";

import { AppErrorBoundary } from "@/components/app-error-boundary";

describe("app-error-boundary", () => {
  describe("AppErrorBoundary", () => {
    it("should render its children when nothing throws", async () => {
      const { getByText } = await render(
        <AppErrorBoundary>
          <Text>safe content</Text>
        </AppErrorBoundary>,
      );

      expect(getByText("safe content")).toBeTruthy();
    });

    it("should show the 500 page on a render error and re-render on retry", async () => {
      const consoleSpy = jest
        .spyOn(console, "error")
        .mockImplementation(() => undefined);

      const Throwing = () => {
        throw new Error("boom");
      };

      const { getByText } = await render(
        <AppErrorBoundary>
          <Throwing />
        </AppErrorBoundary>,
      );

      expect(getByText("Something went wrong")).toBeTruthy();

      // Retry clears the fallback state and re-renders the (still-throwing)
      // subtree, which the boundary catches again.
      fireEvent.press(getByText("Try Again"));

      expect(getByText("Something went wrong")).toBeTruthy();

      consoleSpy.mockRestore();
    });
  });
});
```

#### `src/components/app-navigator.tsx`

```tsx
// Modules
import React from "react";
import { NavigationContainer } from "@react-navigation/native";
import { createNativeStackNavigator } from "@react-navigation/native-stack";

// Global Types
import type { RootStackParamList } from "@/types/app.types";

// Common
import { linking } from "@/common/linking.common";

// Helpers
import { navigationRef } from "@/helpers/navigation.helper";

// Elements
import { AppInterstitial } from "@/components/app-interstitial";

// Pages
import { Home } from "@/components/pages/home/home";
import { NotFound } from "@/components/pages/not-found/not-found";
import { ServerError } from "@/components/pages/server-error/server-error";

// Navigator
const Stack = createNativeStackNavigator<RootStackParamList>();

// Types
type AppNavigatorUiProps = {};
type AppNavigatorProps = {};

// Component: UI
export const AppNavigatorUi: React.FC<
  AppNavigatorUiProps
> = (): React.ReactNode => {
  return (
    <NavigationContainer
      ref={navigationRef}
      linking={linking}
      fallback={<AppInterstitial />}
    >
      <Stack.Navigator
        initialRouteName="Home"
        screenOptions={{ headerShown: false }}
      >
        <Stack.Screen
          name="Home"
          component={Home}
        />
        <Stack.Screen
          name="ServerError"
          component={ServerError}
        />
        <Stack.Screen
          name="NotFound"
          component={NotFound}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
};

// Component: Logic
export const AppNavigator: React.FC<
  AppNavigatorProps
> = (): React.ReactNode => {
  return <AppNavigatorUi />;
};
```

#### `src/components/__tests__/app-navigator.test.tsx`

```tsx
// bunx jest src/components/__tests__/app-navigator.test.tsx

import { act, render } from "@testing-library/react-native";

import { AppNavigator, AppNavigatorUi } from "@/components/app-navigator";
import { navigationRef } from "@/helpers/navigation.helper";

describe("app-navigator", () => {
  describe("AppNavigatorUi", () => {
    it("should open on the hello world page", async () => {
      const { findByText } = await render(<AppNavigatorUi />);

      expect(await findByText("Hello, world")).toBeTruthy();
    });

    it("should show the 404 page for the NotFound route", async () => {
      const { findByText } = await render(<AppNavigatorUi />);
      await findByText("Hello, world");

      await act(async () => {
        navigationRef.navigate("NotFound");
      });

      expect(await findByText("Page not found")).toBeTruthy();
    });

    it("should show the 500 page for the ServerError route", async () => {
      const { findByText } = await render(<AppNavigatorUi />);
      await findByText("Hello, world");

      await act(async () => {
        navigationRef.navigate("ServerError");
      });

      expect(await findByText("Something went wrong")).toBeTruthy();
    });
  });

  describe("AppNavigator", () => {
    it("should render its UI", async () => {
      const { findByText } = await render(<AppNavigator />);

      expect(await findByText("Hello, world")).toBeTruthy();
    });
  });
});
```

If `native-stack` does not render under Jest with the installed versions, follow React Navigation 7's testing guide (its versioned docs) for the mocks it needs and add them to `jest.setup.ts`. Do not exclude the file from coverage or delete the test.

#### `src/components/app-splash.tsx`

```tsx
// Modules
import React from "react";
import * as SplashScreen from "expo-splash-screen";
import { SafeAreaProvider } from "react-native-safe-area-context";
import { PersistQueryClientProvider } from "@tanstack/react-query-persist-client";
import {
  useFonts,
  DMSans_400Regular,
  DMSans_500Medium,
  DMSans_600SemiBold,
  DMSans_700Bold,
  DMSans_900Black,
} from "@expo-google-fonts/dm-sans";

// Helpers
import {
  QUERY_CACHE_MAX_AGE,
  queryClient,
  queryPersister,
} from "@/helpers/query-client.helper";

// Elements
import { AppErrorBoundary } from "@/components/app-error-boundary";
import { AppInterstitial } from "@/components/app-interstitial";
import { AppNavigator } from "@/components/app-navigator";

// Shared
import { If } from "@/components/shared/if.shared";

SplashScreen.preventAutoHideAsync();

// Types
type AppSplashUiProps = {
  isReady: boolean;
};
type AppSplashProps = {};

// Component: UI
export const AppSplashUi: React.FC<AppSplashUiProps> = ({
  isReady,
}): React.ReactNode => {
  return (
    <SafeAreaProvider>
      <PersistQueryClientProvider
        client={queryClient}
        persistOptions={{
          persister: queryPersister,
          maxAge: QUERY_CACHE_MAX_AGE,
        }}
      >
        <If
          condition={isReady}
          renderWhenTrue={
            <AppErrorBoundary>
              <AppNavigator />
            </AppErrorBoundary>
          }
          renderWhenFalse={<AppInterstitial />}
        />
      </PersistQueryClientProvider>
    </SafeAreaProvider>
  );
};

// Component: Logic
export const AppSplash: React.FC<AppSplashProps> = (): React.ReactNode => {
  // Fonts
  const [isReady] = useFonts({
    DMSans_400Regular,
    DMSans_500Medium,
    DMSans_600SemiBold,
    DMSans_700Bold,
    DMSans_900Black,
  });

  // Effects
  React.useEffect(() => {
    if (isReady) {
      SplashScreen.hideAsync();
    }
  }, [isReady]);

  // Render
  return <AppSplashUi isReady={isReady} />;
};
```

#### `src/components/__tests__/app-splash.test.tsx`

```tsx
// bunx jest src/components/__tests__/app-splash.test.tsx

import { render } from "@testing-library/react-native";
import * as SplashScreen from "expo-splash-screen";
import { useFonts as useSansFont } from "@expo-google-fonts/dm-sans";

import { AppSplash, AppSplashUi } from "@/components/app-splash";

jest.mock("expo-splash-screen", () => ({
  preventAutoHideAsync: jest.fn(),
  hideAsync: jest.fn(() => Promise.resolve()),
}));

jest.mock("@expo-google-fonts/dm-sans", () => ({
  useFonts: jest.fn(() => [true]),
  DMSans_400Regular: 0,
  DMSans_500Medium: 0,
  DMSans_600SemiBold: 0,
  DMSans_700Bold: 0,
  DMSans_900Black: 0,
}));

describe("app-splash", () => {
  describe("AppSplashUi", () => {
    it("should show the interstitial while not ready", async () => {
      const { getByLabelText } = await render(<AppSplashUi isReady={false} />);

      expect(getByLabelText("Loading")).toBeTruthy();
    });

    it("should render the hello world page once ready", async () => {
      const { findByText } = await render(<AppSplashUi isReady />);

      expect(await findByText("Hello, world")).toBeTruthy();
    });
  });

  describe("AppSplash", () => {
    it("should show the interstitial while fonts are loading", async () => {
      (useSansFont as jest.Mock).mockReturnValueOnce([false]);

      const { getByLabelText } = await render(<AppSplash />);

      expect(getByLabelText("Loading")).toBeTruthy();
    });

    it("should hide the splash once fonts load", async () => {
      const { findByText } = await render(<AppSplash />);

      expect(await findByText("Hello, world")).toBeTruthy();
      expect(SplashScreen.hideAsync).toHaveBeenCalled();
    });
  });
});
```

#### `src/app.tsx`

```tsx
// Styles
import "../global.css";

// Modules
import { registerRootComponent } from "expo";

// Helpers
import { initSentry } from "@/helpers/sentry.helper";

// Elements
import { AppSplash } from "@/components/app-splash";

// Error tracking starts before anything renders; a no-op without a DSN.
initSentry();

// Register the root component. The entry is package.json "main": "src/app.tsx".
registerRootComponent(AppSplash);
```

### Step 4: Supabase

Install the Supabase CLI if it is missing (`brew install supabase/tap/supabase`). The CLI is only needed by the user for the `supabase:*` scripts; the acceptance checks in section 5 don't need it.

#### `supabase/config.toml`

Generate the baseline with `supabase init` (answer "no" to the VS Code / IntelliJ prompts; if it creates a `supabase/.gitignore` or other files, replace them with the ones below), then **set exactly these values**. Everything else stays at the CLI default.

```toml
project_id = "{{APP_SLUG}}"

[api]
enabled = true
port = 54321
schemas = ["public", "graphql_public"]
extra_search_path = ["public", "extensions"]
max_rows = 1000

[db]
port = 54322
shadow_port = 54320
major_version = 17

[db.migrations]
enabled = true

# A seed is not a migration: nothing runs it automatically. It is applied by
# hand with `bun run supabase:db:seed`, and only against the dev database.
[db.seed]
enabled = false
sql_paths = ["./seed.sql"]

[storage]
enabled = true
file_size_limit = "50MiB"

[auth]
enabled = true
site_url = "http://127.0.0.1:3000"
additional_redirect_urls = ["https://127.0.0.1:3000"]
jwt_expiry = 3600
enable_refresh_token_rotation = true
refresh_token_reuse_interval = 10
enable_signup = true
enable_anonymous_sign_ins = false
minimum_password_length = 6

[auth.rate_limit]
email_sent = 2

[auth.email]
enable_signup = true
double_confirm_changes = true
enable_confirmations = false
secure_password_change = false
max_frequency = "1s"
otp_length = 6
otp_expiry = 3600

[edge_runtime]
enabled = true
policy = "per_worker"
inspector_port = 8083
deno_version = 2

# The health function is a public liveness check: it needs no caller identity,
# so platform JWT verification is off.
[functions.health]
verify_jwt = false
```

If the installed CLI rejects a key, keep the rest and tell the user which key was dropped.

**Per-function JWT rule (important):** every function that a client invokes via `supabase.functions.invoke` is declared here with `verify_jwt = false`, because platform JWT verification rejects a browser's CORS preflight (OPTIONS carries no Authorization header) and the same functions often serve a web client too. Each such function enforces auth itself with `userFromRequest()` and returns 401 without a valid user. Cron-fired functions authenticate with a shared secret header; webhooks with their signature. Record the decision in a comment above each `[functions.<name>]` block.

#### `supabase/.gitignore`

```gitignore
# Supabase
.branches
.temp

# dotenvx
.env.keys
.env.local
.env.*.local
```

#### `supabase/migrations/<timestamp>_init.sql`

Name it with the current UTC time, e.g. `20260101120000_init.sql` (`YYYYMMDDHHMMSS`). It sets up the `updated_at` helper, a `profiles` table created on sign-up, and **RLS in the same migration** (a table is never left open; owner-scoped access is the default).

```sql
-- Initial schema: updated_at helper and a profile row per auth user.
-- Every table ships with RLS in the same migration. Owner-scoped access is the
-- default: a row is visible and editable only to the user it belongs to.

-- Extensions
create extension if not exists "pgcrypto";

-- Updated-at trigger helper
create or replace function public.set_updated_at()
returns trigger
language plpgsql
set search_path = ''
as $$
begin
  new.updated_at = now();
  return new;
end;
$$;

-- =====================================================================
-- profiles: one row per auth user, created automatically on signup.
-- =====================================================================
create table public.profiles (
  id uuid primary key references auth.users (id) on delete cascade,
  full_name text,
  avatar_url text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create trigger profiles_set_updated_at
  before update on public.profiles
  for each row execute function public.set_updated_at();

alter table public.profiles enable row level security;

create policy "profiles_select_own"
  on public.profiles for select
  to authenticated
  using ((select auth.uid()) = id);

create policy "profiles_update_own"
  on public.profiles for update
  to authenticated
  using ((select auth.uid()) = id)
  with check ((select auth.uid()) = id);

-- Create a profile row whenever a new auth user is created. There is no insert
-- policy on purpose: only this trigger creates profiles.
create or replace function public.handle_new_user()
returns trigger
language plpgsql
security definer
set search_path = public
as $$
begin
  insert into public.profiles (id, full_name, avatar_url)
  values (
    new.id,
    new.raw_user_meta_data ->> 'full_name',
    new.raw_user_meta_data ->> 'avatar_url'
  );
  return new;
end;
$$;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_user();
```

**Pattern for every later table** (start owner-scoped; move to a tenant id such as `org_id` when the product has one):

```sql
create table public.things (
  id uuid primary key default gen_random_uuid(),
  owner_id uuid not null references auth.users (id) on delete cascade,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
create index things_owner_id_idx on public.things (owner_id);
alter table public.things enable row level security;
create policy "things_owner_all" on public.things for all to authenticated
  using ((select auth.uid()) = owner_id)
  with check ((select auth.uid()) = owner_id);
```

Never run destructive SQL (drop, truncate, delete without a where) without explicit approval from the user. A storage bucket ships with its `storage.objects` policies in the same migration.

#### `supabase/seed.sql`

Development database only. The guard refuses to run on anything not marked as dev. Mark the dev database once (never prod):

```sql
comment on database postgres is '{{APP_SLUG}}-environment:development';
```

```sql
-- Development seed.
--
-- DEVELOPMENT DATABASE ONLY. Migrations are shared by dev and prod, but a seed
-- is not a migration, so nothing runs it automatically: `[db.seed]` is disabled
-- in config.toml, and neither the GitHub integration nor deploy-migrations.sh
-- applies it. Run it by hand against the dev database:
--
--   bun run supabase:db:seed
--
-- The guard below is a second lock: it refuses to run unless the database says
-- it is the development one. Mark dev once (never on prod):
--
--   comment on database postgres is '{{APP_SLUG}}-environment:development';
--
-- (A database comment rather than `alter database ... set`: hosted Supabase does
-- not let the postgres role set custom parameters.)
--
-- Make seeds safe to re-run: skip rows that already exist.

do $$
begin
  if coalesce(
    shobj_description(
      (select oid from pg_database where datname = current_database()),
      'pg_database'
    ),
    ''
  ) <> '{{APP_SLUG}}-environment:development' then
    raise exception 'seed.sql is for the development database only (mark it with: comment on database postgres is ''{{APP_SLUG}}-environment:development'')';
  end if;
end $$;
```

#### `supabase/scripts/deploy-migrations.sh`

By-hand fallback when Supabase's GitHub integration fails. Make it executable (`chmod +x`).

```bash
#!/usr/bin/env bash
# Applies any pending migrations in supabase/migrations to the remote project.
# Extra arguments go straight to `supabase db push` (e.g. --dry-run).
set -euo pipefail

: "${SUPABASE_ACCESS_TOKEN:?SUPABASE_ACCESS_TOKEN is not set}"
: "${SUPABASE_PROJECT_REF:?SUPABASE_PROJECT_REF is not set}"
: "${SUPABASE_DB_PASSWORD:?SUPABASE_DB_PASSWORD is not set}"

cd "$(dirname "$0")/../.."

supabase link --project-ref "$SUPABASE_PROJECT_REF" --password "$SUPABASE_DB_PASSWORD"
supabase db push --password "$SUPABASE_DB_PASSWORD" "$@"
```

#### `supabase/scripts/deploy-functions.sh`

Make it executable (`chmod +x`).

```bash
#!/usr/bin/env bash
# Deploys edge functions to the remote project, honoring the per-function
# verify_jwt settings in supabase/config.toml. With no arguments every function
# under supabase/functions is deployed; pass names to deploy only those.
# Bundling happens server-side (--use-api), so Docker isn't needed.
set -euo pipefail

: "${SUPABASE_ACCESS_TOKEN:?SUPABASE_ACCESS_TOKEN is not set}"
: "${SUPABASE_PROJECT_REF:?SUPABASE_PROJECT_REF is not set}"

cd "$(dirname "$0")/../.."

supabase functions deploy "$@" --project-ref "$SUPABASE_PROJECT_REF" --use-api
```

#### Edge functions

Deno code, **single quotes, no semicolons** (outside the app's ESLint, Prettier and `tsc`). Each function lives in `supabase/functions/<name>/index.ts` and shares code through `_shared/`.

`supabase/functions/deno.json`:

```json
{
  "imports": {
    "@supabase/supabase-js": "npm:@supabase/supabase-js@^2"
  }
}
```

`supabase/functions/_shared/cors.ts`:

```ts
// Shared CORS headers. Native apps don't send a preflight, but a web client of
// the same project does, so every function allows it.
export const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers':
    'authorization, x-client-info, apikey, content-type',
  'Access-Control-Allow-Methods': 'POST, OPTIONS',
}

export function json(body: unknown, status = 200): Response {
  return new Response(JSON.stringify(body), {
    status,
    headers: { ...corsHeaders, 'Content-Type': 'application/json' },
  })
}
```

`supabase/functions/_shared/supabase.ts`:

```ts
// Supabase clients for edge functions.
// - `adminClient()` uses the service_role key and bypasses RLS. Never expose
//   the service_role key to a client.
// - `userFromRequest()` reads the caller's JWT (forwarded by
//   `supabase.functions.invoke`) and returns the authenticated user, so
//   functions act on behalf of the signed-in user only.
import { createClient, type User } from 'npm:@supabase/supabase-js@^2'

const SUPABASE_URL = Deno.env.get('SUPABASE_URL') ?? ''
const SERVICE_ROLE_KEY = Deno.env.get('SUPABASE_SERVICE_ROLE_KEY') ?? ''
const ANON_KEY = Deno.env.get('SUPABASE_ANON_KEY') ?? ''

export function adminClient() {
  return createClient(SUPABASE_URL, SERVICE_ROLE_KEY, {
    auth: { persistSession: false },
  })
}

export async function userFromRequest(req: Request): Promise<User | null> {
  const authHeader = req.headers.get('Authorization')
  if (!authHeader) {
    return null
  }
  const client = createClient(SUPABASE_URL, ANON_KEY, {
    global: { headers: { Authorization: authHeader } },
    auth: { persistSession: false },
  })
  const { data } = await client.auth.getUser()
  return data.user
}
```

`supabase/functions/_shared/sentry.ts` (reports from prod only; with an empty `{{EDGE_SENTRY_DSN}}` every helper only logs):

```ts
// Sentry error reporting for edge functions.
//
// Reports only from the production project: the DSN is fixed here (it is a
// public value) and used when SUPABASE_URL is prod's. Everywhere else every
// helper only logs, so the dev project and local `supabase functions serve`
// runs send nothing. Events carry `environment: 'edge-functions'` so they read
// apart from the app's events, plus a `function` tag naming the function that
// raised them.
//
// Same PII stance as the app (src/helpers/sentry.helper.ts): no request bodies,
// IPs or headers, identifiers only in context, and no tracing.
import * as Sentry from 'npm:@sentry/deno@^10'

// Supabase Edge Runtime global for keeping the worker alive to finish
// background work after the response has been returned. Absent when running
// outside that runtime (e.g. a local `deno` invocation).
declare const EdgeRuntime:
  | { waitUntil(promise: Promise<unknown>): void }
  | undefined

const PROD_SUPABASE_URL = '{{PROD_SUPABASE_URL}}'
const PROD_SENTRY_DSN = '{{EDGE_SENTRY_DSN}}'

const DSN =
  (Deno.env.get('SUPABASE_URL') ?? '').replace(/\/$/, '') === PROD_SUPABASE_URL
    ? PROD_SENTRY_DSN
    : ''

// Email providers echo recipient addresses back in their error messages.
const EMAIL = /[^\s@<>"'(),;:]+@[^\s@<>"'(),;:]+\.[^\s@<>"'(),;:]+/g

let initialized = false

type Handler = (req: Request) => Response | Promise<Response>

function scrub(value: string | undefined): string | undefined {
  return value?.replace(EMAIL, '[email]')
}

function init(fn: string) {
  if (!DSN || initialized) {
    return
  }
  Sentry.init({
    dsn: DSN,
    environment: 'edge-functions',
    // The Deno integrations hook process-level APIs the Edge Runtime does not
    // expose. Errors are reported explicitly through `reportError` instead.
    defaultIntegrations: false,
    sendDefaultPii: false,
    tracesSampleRate: 0,
    beforeSend(event) {
      event.message = scrub(event.message)
      for (const exception of event.exception?.values ?? []) {
        exception.value = scrub(exception.value)
      }
      return event
    },
  })
  // One function per isolate, so these are safe as global tags. Anything that
  // varies per request goes on a scope in `reportError`.
  Sentry.setTag('function', fn)
  Sentry.setTag('region', Deno.env.get('SB_REGION') ?? 'unknown')
  initialized = true
}

// Supabase's PostgrestError is a plain object, and some callers have no error
// at all, only a message. Sentry groups non-Error values badly, so those are
// wrapped. Only `code` and `message` are kept: PostgREST's `details` can quote
// row values.
function toError(message: string, error: unknown): Error {
  if (error instanceof Error) {
    return error
  }
  if (error && typeof error === 'object') {
    const { code, message: detail } = error as { code?: unknown; message?: unknown }
    const parts = [code, detail].filter((part) => typeof part === 'string' && part)
    return new Error(parts.length > 0 ? `${message}: ${parts.join(' ')}` : message)
  }
  if (typeof error === 'string' && error) {
    return new Error(`${message}: ${error}`)
  }
  return new Error(message)
}

// Logs and reports an error the function handled itself. `context` is attached
// as a named context block: keep it to identifiers, never entity contents.
export function reportError(
  message: string,
  error: unknown,
  context?: Record<string, unknown>
): void {
  console.error(message, ...(context ? [context] : []), error)
  if (!initialized) {
    return
  }
  Sentry.withScope((scope) => {
    scope.setContext('app', { message, ...context })
    Sentry.captureException(toError(message, error))
  })
  // Send without holding up the response; waitUntil keeps the worker alive
  // until the event is out.
  const flushed = Sentry.flush(2000)
  if (typeof EdgeRuntime !== 'undefined' && EdgeRuntime) {
    EdgeRuntime.waitUntil(flushed)
  }
}

// Wraps a `Deno.serve` handler: boots Sentry for this function and reports
// anything that escapes the handler before the runtime turns it into a 500.
export function withSentry(fn: string, handler: Handler): Handler {
  init(fn)
  return async (req) => {
    try {
      return await handler(req)
    } catch (err) {
      reportError(`${fn}: unhandled error`, err)
      throw err
    }
  }
}
```

`supabase/functions/health/index.ts`:

```ts
// health: a public liveness check. It proves the deploy pipeline works and
// shows the shape every function follows: CORS preflight, then the work, all
// wrapped in withSentry. Functions that act for a signed-in user also call
// userFromRequest() and return 401 without one (see _shared/supabase.ts).
import { corsHeaders, json } from '../_shared/cors.ts'
import { withSentry } from '../_shared/sentry.ts'

Deno.serve(
  withSentry('health', (req) => {
    if (req.method === 'OPTIONS') {
      return new Response('ok', { headers: corsHeaders })
    }
    return json({ ok: true })
  })
)
```

`supabase/functions/README.md`:

````markdown
# Edge functions

Deno functions that run on Supabase. The app invokes them through a service in
`src/services/` (`supabase.functions.invoke('<name>')`); anything needing the
service-role key or a third-party secret (payments, email, cron, cross-user
work) lives here, never in the app bundle.

## Functions

| Function | JWT | Purpose               |
| -------- | --- | --------------------- |
| `health` | no  | Public liveness check |

## Adding a function

1. Create `supabase/functions/<name>/index.ts`, wrapped in `withSentry`.
2. Add a `[functions.<name>]` block to `supabase/config.toml` with `verify_jwt = false`
   and a comment saying how the function authenticates (user JWT via
   `userFromRequest()`, a shared secret header, or a webhook signature).
3. List it in the table above and in `docs/guides/supabase.md`.
4. Call it from the app through a `src/services/<domain>.service.ts` that
   validates the response with Zod.

## Secrets

`SUPABASE_URL`, `SUPABASE_ANON_KEY` and `SUPABASE_SERVICE_ROLE_KEY` are injected
automatically. Set anything else per project:

```bash
supabase secrets set NAME=value
```

## Deploy

Pushing to `main` deploys: Supabase's GitHub integration applies new migrations
and deploys these functions. To the dev project: `bun run supabase:deploy`. From
a laptop to any project (fallback), export `SUPABASE_ACCESS_TOKEN` and
`SUPABASE_PROJECT_REF`, then:

```bash
./supabase/scripts/deploy-functions.sh health
```
````

### Step 5: Claude files

Claude Code reads `CLAUDE.md` and `MEMORY.md` at the start of every session. Don't create or commit a `.claude/` folder; Claude Code writes its own local state there, and the user-level auto-memory folder is managed by Claude Code itself.

#### `CLAUDE.md`

````markdown
# CLAUDE.md

Guidance for Claude Code (claude.ai/code) when working in this repo. Go through these rules before every session.

## Product

1. This is the **{{APP_NAME}}** mobile app (Expo, iOS and Android). Its backend is the Supabase project in `supabase/` (Postgres, Auth, Storage, edge functions), with the public anon key and RLS. There is no other server: anything the app can't do safely goes in an edge function in `supabase/functions/`.
2. Links into the app are **universal links / Android App Links** on the web app's host (`EXPO_PUBLIC_URL_APP`). Never add a custom URL scheme. See `docs/features/universal-links.md`.
3. The app is **light mode only** and uses **DM Sans only**.
4. No prices, plan names with prices, upgrade buttons or checkout links anywhere (App Store 3.1.1, Play billing rules), unless the project adopts in-app purchase.
5. If a task implies a new top-level area, propose the location first rather than inventing one.

## Tooling

6. Package manager is **bun** (`bun.lock`); install with `bun install`. Bun only: no npm, yarn, or pnpm. Install native/Expo modules with `bunx expo install` so versions stay aligned to the Expo SDK; pure JS libraries install at latest with `bun add`. Run scripts with `bun run <script>` (`bun test` is Bun's own runner, not the `test` script).
7. Bun installs peer dependencies automatically and doesn't hard-fail on the peer conflicts npm's strict resolver hits, so no `.npmrc`/`legacy-peer-deps` is needed.
8. Follow ESLint config exactly, down to the semicolon: it's strict; read it before writing code. Formatting is Prettier's job; run it on every file you change.
9. Checks: `bun run lint`, `bun run tsc`, `bun run test`. The Husky pre-push hook runs all three.
10. Respect the Husky hook (`.husky/`); never bypass with `--no-verify` unless asked.

## Git workflow

11. Work directly on `main`. No feature branches and no pull requests.
12. Before starting any new work, sync with `git pull --rebase`. DO NOT create merge commits; if a push is rejected, `git pull --rebase` and push again.
13. Commit at each logically complete unit of work, grouped by scope. Prefer several focused commits over one large one; don't bundle unrelated changes into one commit.
14. NEVER push without asking first. Confirm with the user before every push, even when an earlier push in the same session was approved. A push to `main` deploys Supabase migrations and edge functions (GitHub integration).
15. Prefix every message with `feat:`, `fix:`, `chore:`, `ci:`, or `docs:` per the change type, and keep it to a **single line**. If it needs more than one line, the change is too big; split it into multiple commits.

## Scope

16. Do only what's asked. Do not perform out-of-scope refactors; propose them instead.
17. If a task implies broader changes, flag it and wait rather than expanding the work unprompted.
18. State a better approach once if you see one, then do what was asked.

## Platform

19. This is an **Expo (React Native)** app, NOT a browser DOM SPA. Expo ships breaking changes every SDK release: before touching an Expo, EAS or React Native API, check the installed major in `package.json` and read the matching versioned docs (`https://docs.expo.dev/versions/v<major>.0.0/`); don't work from memory. Use React Native primitives (`View`, `Text`, `Pressable`, `SafeAreaView`, …), never DOM elements.
20. The `@/` alias maps to `src/`: enabled for Metro via `expo.experiments.tsconfigPaths` in `app.config.ts`, for TypeScript via `paths` in `tsconfig.json`, and for Jest via `moduleNameMapper`.
21. Native modules need a **development build** and won't run in Expo Go. Pushing to `main` builds no app: builds are made with EAS (`eas.json`), and a native change (new native package, config plugin, permission) needs a new store build.

## Environment Variables

22. Env vars use the **`EXPO_PUBLIC_`** prefix and live in committed, per-environment files: `.env.development` and `.env.production`. Expo CLI loads `.env.development` for dev commands; the `:dev`/`:prod` scripts select a file with `env-cmd -f <file> --`. EAS builds read the EAS environment named in `eas.json`. Every `EXPO_PUBLIC_*` value is inlined into the public bundle, so never place a real secret in one (see the Services & Secrets rules).
23. Read all env vars from one config module (`src/common/configs.common.ts`); never read `process.env` elsewhere (`app.config.ts` excepted). Reference each `process.env.EXPO_PUBLIC_*` key **explicitly**: Expo cannot inline a spread of the whole `process.env`.
24. When adding or removing an env var, update **both** `.env.development` and `.env.production`, its type in `src/types/declarations/env.d.ts`, `jest.setup.ts`, and the EAS environments.

## File & Folder Conventions

25. Files use `kebab-case` with role-suffixes:

- `*.shared.tsx`: reusable UI in `src/components/shared/`
- `*.store.ts`: Zustand state stores in `src/stores/`
- `*.helper.ts`: pure/side-effect helpers in `src/helpers/`
- `*.service.ts`: backend service calls (Supabase Edge Functions) in `src/services/`
- `*.common.ts`: shared config/constants in `src/common/`
- `*.types.ts`: type definitions in `src/types/`

26. Pages live under `src/components/pages/<feature>/`. App-shell components (`app-*.tsx`) live directly under `src/components/`.

## Imports

27. Group imports with section comments in this order: `// Styles`, `// Modules`, `// Global Types`, `// Common`, `// Helpers`, `// Services`, `// Stores`, `// Elements`, `// Shared`, `// Pages`, `// Types`. Match the surrounding file (omit any empty section).
    - `// Styles` are side-effect imports (`import "../global.css"`, polyfills).
    - `// Global Types` are shared types from `src/types/app.types.ts` and `src/types/db.ts`. Import shared app types from `app.types.ts`, never from the original source module.
    - `// Common` are shared config/constants from `*.common.ts`.
    - `// Elements` are app-shell components; `// Shared` are `*.shared.tsx`; `// Pages` are page components.
    - `// Types` are local types specific to the file.
28. Type imports MUST use the `type` keyword: `import type { Foo } from "..."`, or `import { type Foo, bar } from "..."` when mixed.
29. Import React as a namespace: `import React from "react"`, then use `React.useState`, `React.FC`, etc.

## Styling (NativeWind)

30. Style with **NativeWind**: Tailwind `className` on React Native components. Colours come from the **light palette tokens** in `tailwind.config.js` (`bg-bg`, `text-text`, `text-muted`, `border-line`, `bg-accent`, …); don't use the default Tailwind palette or hex literals in `className`, and don't add `dark:` variants. Fonts are the `font-sans-*` DM Sans families loaded in `app-splash.tsx`. `global.css` holds the Tailwind directives and is imported once in `src/app.tsx`. Import `SafeAreaView` from **`react-native-safe-area-context`**, not `react-native`. Do NOT use `StyleSheet` for layout; reserve it for the rare animated/computed style.

## React Component Pattern

31. **Every component uses the UI/Logic (Presentation/Logic) split**: a presentational `*Ui` and a logic container, both exported. The UI destructures its props inline (`({ label }) => ...`) and uses them directly (never `props.x`); the Logic component holds the hooks/state/handlers/derivations and passes **explicit** props to the UI (never spreads its own props). Even a static component gets a container that renders its `*Ui`. The exceptions are the [`If`](src/components/shared/if.shared.tsx) control-flow utility, which has no presentation of its own, and the `AppErrorBoundary` class, whose UI is the 500 page.

    ```tsx
    // Modules
    import React from "react";
    import { Text } from "react-native";
    // Types
    type GreetingUiProps = { label: string };
    type GreetingProps = {};
    // Component: UI
    export const GreetingUi: React.FC<GreetingUiProps> = ({ label }) => {
      return <Text className="text-text font-sans-semibold">{label}</Text>;
    };
    // Component: Logic
    export const Greeting: React.FC<GreetingProps> = () => {
      return <GreetingUi label="Hello" />;
    };
    ```

32. Order a component body with these section comments (omit any that are empty): `// Hooks`, `// Stores`, `// State`, `// Refs`, `// Handlers: Logical`, `// Handlers: Render Functions`, `// Effects`, `// Local Variables`, `// Render`.
33. Name `// Handlers: Logical` by interaction type: tap → `onPress*`; form submit → `on*` (e.g. `onLogin`); value change → `onChange*`; modals → `onOpen*`/`onClose*`.
34. Conditional rendering uses the [`If`](src/components/shared/if.shared.tsx) component (`condition` / `renderWhenTrue` / `renderWhenFalse` / `children`), not sprawling ternaries.

## Navigation (React Navigation)

35. Navigation is **React Navigation v7** (`@react-navigation/native` + `native-stack` + `bottom-tabs`); import from these, never `react-router`. Screens are registered in `src/components/app-navigator.tsx`, typed by `RootStackParamList` in `src/types/app.types.ts`, and mapped to paths in `src/common/linking.common.ts`. Screen paths mirror the web app's paths so a universal link or a push `url` maps to a screen 1:1; unknown paths land on the 404 page. Keep `headerShown: false` and drive chrome from the screens themselves.
36. Code outside a screen navigates through `src/helpers/navigation.helper.ts` (`navigationRef`, `resetToHome`). The 500 page doubles as the error-boundary fallback, which renders outside `NavigationContainer`, so it (and anything it renders) must not use navigation hooks.

## Data

37. **Server state** goes through TanStack Query (`src/helpers/query-client.helper.ts`), keyed by table name then owner or tenant id (`["things", ownerId, …]`). The cache is persisted to AsyncStorage for offline reads.
38. **Client state** lives in Zustand stores in `src/stores/` as `*.store.ts`, added and removed as features need them. Separate `// State` from `// Actions` in both the type and the implementation; each `set` returns explicitly.

    ```typescript
    // Store
    export const useProfileStore = create<ProfileStore>()((set) => ({
      // State
      profile: null,

      // Actions
      setProfile: (profile: UserProfile | null) => {
        return set(() => ({ profile }));
      },
    }));
    ```

39. Consume a store via its whole-store hook under a `// Stores` comment, assigned to a `<name>Store` variable: `const profileStore = useProfileStore();`.

## Supabase, Database & Migrations

40. The app talks to Supabase only through the typed client (`createClient<Database>`) in `src/helpers/supabase.helper.ts`. Never create a client anywhere else.
41. `supabase.helper.ts` is the **mapping boundary**: DB rows are `snake_case` (types in `src/types/db.ts`) and app types are `camelCase` ([app.types.ts](src/types/app.types.ts)). Always map rows through `map*` functions (e.g. `mapProfile`); never pass a raw row into a store or component. Add a row type to `src/types/db.ts` with every new table.
42. Schema changes go through Supabase migrations in `supabase/migrations/` (`YYYYMMDDHHMMSS_name.sql`); do not mutate schema ad hoc.
43. NEVER run destructive SQL (drop, truncate, delete without a where) without explicit approval.
44. Every new table and storage path ships with matching RLS/security rules in the same migration. Owner-scoped access (`owner_id = auth.uid()`) is the default; no table is left open.
45. The `supabase:*` scripts target the **dev** project. Production gets migrations and functions from a push to `main` (Supabase's GitHub integration). `supabase/seed.sql` runs on dev only, by hand (`bun run supabase:db:seed`).

## Services & Secrets

46. Anything shipped in the bundle is public: every `EXPO_PUBLIC_*` value is inlined at build time. Never put a service-role key or third-party secret in the app. The Supabase **anon key** and the Sentry DSN are the exceptions (public by design). Real secrets live in Supabase secrets (`supabase secrets set`).
47. Anything requiring a real secret goes through an edge function in `supabase/functions/`, called from a **service** in `src/services/` as `*.service.ts`, the only place that calls `supabase.functions.invoke(...)`. Validate the function's response with a **Zod** schema before returning it (external boundary). See [docs/decisions/calling-private-apis.md](docs/decisions/calling-private-apis.md).
48. Edge functions are Deno code (single quotes, no semicolons), outside the app's ESLint, Prettier and `tsc`. Every function is wrapped in `withSentry`, declared in `supabase/config.toml` with `verify_jwt = false` and a comment saying how it authenticates, and listed in `supabase/functions/README.md` and `docs/guides/supabase.md`.

## Helpers & Errors

49. Handle errors explicitly; no silent catches. Surface failures to the caller or the UI rather than swallowing them.
50. No `console.*` (lint-enforced): use [analytics.helper.ts](src/helpers/analytics.helper.ts) `captureEvent` (dev-only log) and `captureError` (dev log, plus Sentry when it is on). Sentry sends ids only: no PII. `no-alert` is on, so never call the global `alert()`; use React Native's `Alert.alert` for native dialogs.
51. No dead code and no commented-out blocks left behind.

## Testing

52. Tests run on **jest-expo** (`bun run test`) with **@testing-library/react-native**. Every new file with testable behavior MUST get a colocated test in a `__tests__/` folder, written in the **same change**: helpers, stores, common utils, mappers, and components (both the `*Ui` and logic halves, including app-shell and pages). Keep coverage at **100%**. (Only `src/app.tsx` and type declarations are excluded.)
53. Write **behavioral** tests, not snapshots:
    - **Components**: `render` (async in v14: `const { getByText } = await render(<Cmp />)`), then assert on what the user sees/does with queries (`getByText`, `queryByText`) and `fireEvent.press`. Assert behavior (label shown, handler called), not markup shape.
    - **Logic** (`*.common.ts`, `*.helper.ts`, `*.store.ts`, mappers): assertion-based unit tests on concrete return values/state.
54. Unit test files (`*.test.ts` / `*.test.tsx`) MUST follow this structure:
    - First line: a comment with the command to run that file: `// bunx jest <path>`.
    - Then imports (use the `@/` alias, sorted).
    - One top-level `describe` named after the module, one nested `describe` per exported unit, one `it` per behavior phrased `"should ..."`, arrange/act/assert separated by blank lines.
55. Native modules are mocked in `jest.setup.ts` (AsyncStorage, SafeAreaProvider passthrough, Sentry), which also injects `EXPO_PUBLIC_*` test env vars; mock other native/Expo modules per-test as needed.
56. Typecheck, lint and Jest are fine to run. NEVER start Metro, a simulator or a dev build unless asked, and don't kill existing ones. Leave testing on devices to the user.

## Memories

57. ALWAYS begin sessions by reading `MEMORY.md`.
58. `MEMORY.md` holds evolving context, decisions, and preferences. It supplements this file; it does NOT override the safety and infrastructure rules here (secrets, destructive SQL, RLS, git workflow). If `MEMORY.md` ever conflicts with those, this file wins and you flag the conflict.
59. Only add durable things to `MEMORY.md`: a decision, a standing preference, or a project fact worth remembering across sessions. Do NOT log one-off instructions, task-specific details, or conversational asides. Check for an existing entry on the topic and update it in place rather than appending a duplicate. Keep entries concise, one line where possible.

## Documentation (`docs/`)

60. `docs/` is the living internal wiki: keep it current in the **same change** as the code it describes. Add a doc for each feature, the tooling we use, and problems worth documenting; update it when behavior changes, delete it when the thing is removed. Stale docs are bugs.
61. `docs/README.md` is the table of contents: every doc MUST be linked from it. One topic per file, `kebab-case.md`, grouped by area (`docs/features/`, `docs/guides/`, `docs/decisions/`). Start each doc with an `#` H1 and keep it task-oriented.
62. Keep the two surfaces distinct; don't duplicate, cross-link instead:
    - **This file (`CLAUDE.md`)**: conventions only.
    - **`docs/`**: everything project-specific.
````

#### `MEMORY.md`

Write today's date in place of `<today>` (e.g. `7 Dec 2026`).

```markdown
# MEMORY.md

- Scaffolded on <today> from the Expo + Supabase build spec (`new-project-build-spec.md`). The app starts with a Hello World page, a 404 page and a 500 page; scaffold components and stores are there for code style and structure, added and removed as features land.
- Git: work goes straight to `main`: no branches, no PRs. NEVER push without asking first, every time. A push to `main` deploys Supabase migrations and edge functions; app builds go through EAS.
- Package manager is Bun only. The `supabase:*` scripts target the dev Supabase project (`{{DEV_SUPABASE_REF}}`); prod is deployed by pushing to `main`.
- No custom URL scheme: links into the app are universal links / App Links on the web app's host (`EXPO_PUBLIC_URL_APP`). The dev variant's link domain is the hosted dev web app, never localhost. See `docs/features/universal-links.md`.
- Light mode only, DM Sans only, colours from the palette tokens in `tailwind.config.js`.
- The 500 page is also the `AppErrorBoundary` fallback and renders outside `NavigationContainer`, so it must not use navigation hooks; it navigates through `navigation.helper.ts`.
- Env files are committed and hold public values only (anon key, Sentry DSN). Secrets live in Supabase secrets, never in the repo.
- Sentry sends ids only (`sendDefaultPii: false`), has no replay and no tracing, and strips query strings from breadcrumbs; it stays off while a DSN is empty. Don't loosen without asking.
```

### Step 6: Internal docs (`docs/`)

Per `CLAUDE.md`, docs are kept current with every structural change. Create these.

#### `docs/README.md`

```markdown
# Project Wiki

Internal documentation for the {{APP_NAME}} mobile app. This file is the table of contents:
every doc must be linked here. See the conventions in [CLAUDE.md](../CLAUDE.md)
("Documentation").

## Architecture

- [architecture.md](architecture.md): the stack, the folder layout, the boot sequence and navigation.

## Guides

- [guides/configuration.md](guides/configuration.md): build variants, the config module, environment variables and scripts.
- [guides/supabase.md](guides/supabase.md): migrations, RLS, seeds, edge functions and the `supabase:*` scripts.
- [guides/styling.md](guides/styling.md): NativeWind, the light palette, and DM Sans.
- [guides/testing.md](guides/testing.md): jest-expo + React Testing Library conventions.
- [guides/error-tracking.md](guides/error-tracking.md): Sentry rules and what's left to set up.

## Features

- [features/universal-links.md](features/universal-links.md): https links into the app instead of a URL scheme, and what the web host must serve.

## Decisions

- [decisions/calling-private-apis.md](decisions/calling-private-apis.md): why private/secret APIs go through services + Supabase Edge Functions.
```

#### `docs/architecture.md`

```markdown
# Architecture

How the app is wired together. For conventions and rules, see
[CLAUDE.md](../CLAUDE.md). For configuration, see
[guides/configuration.md](guides/configuration.md).

## Stack

- **Platform**: Expo SDK 58 (React Native 0.88, new architecture, always on) targeting iOS and Android. Path alias `@` → `src/`. Entry is `package.json` `"main": "src/app.tsx"`.
- **Navigation**: React Navigation v7 native stack in `src/components/app-navigator.tsx`, linked to universal links through `src/common/linking.common.ts`. `bottom-tabs` is installed for when the app needs tabs.
- **Styling**: NativeWind v4 (Tailwind `className`), light palette tokens, DM Sans only. See [guides/styling.md](guides/styling.md).
- **Server state**: TanStack Query (`src/helpers/query-client.helper.ts`), persisted to AsyncStorage for offline reads, keyed by table name then owner or tenant id.
- **Client state**: Zustand (`src/stores/`), added and removed as features need them.
- **Backend**: Supabase, in this repo's `supabase/`. A single typed client, `createClient<Database>`, in `src/helpers/supabase.helper.ts` (session via AsyncStorage); it is also the snake_case→camelCase mapping boundary. See [guides/supabase.md](guides/supabase.md).
- **Services**: `src/services/*.service.ts` wrap edge function calls for anything needing a real secret. See [decisions/calling-private-apis.md](decisions/calling-private-apis.md).
- **Errors**: Sentry, on wherever the environment has a DSN. See [guides/error-tracking.md](guides/error-tracking.md).
- **Icons**: `@tabler/icons-react-native` (SVG, via `react-native-svg`). SVG files import as components through `react-native-svg-transformer` (see `metro.config.js`).
- **Shared UI** (`src/components/shared/*.shared.tsx`): `PageWrapper`/`PageHeader`/`PageFooter` (layout), `StatusPage` (the 404/500 layout), `If` (conditional render), `LoadingState`, `Timeago`, and `WhenOnline`/`WhenOffline` (network-aware, via `expo-network`). Components follow the UI/Logic split.
- **Tests**: jest-expo + @testing-library/react-native, colocated in `__tests__/`. See [guides/testing.md](guides/testing.md).

> ESLint is pinned to v9, jest to v29 and Tailwind to v3: the current Expo/React Native lint and jest ecosystem does not yet support ESLint 10 / jest 30, and NativeWind v4 targets Tailwind 3.

## Layout

| Path                         | Holds                                                           |
| ---------------------------- | --------------------------------------------------------------- |
| `src/app.tsx`                | Entry: global CSS, Sentry, `registerRootComponent`              |
| `src/components/app-*.tsx`   | App shell: splash, error boundary, interstitial, navigator      |
| `src/components/pages/`      | One folder per screen                                           |
| `src/components/shared/`     | Reusable UI (`*.shared.tsx`)                                    |
| `src/common/`                | Config and constants (`*.common.ts`)                            |
| `src/helpers/`               | Helpers (`*.helper.ts`), including the Supabase client          |
| `src/services/`              | Edge function calls (`*.service.ts`)                            |
| `src/stores/`                | Zustand stores (`*.store.ts`)                                   |
| `src/types/`                 | `app.types.ts` (camelCase app types), `db.ts` (row types), declarations |
| `supabase/`                  | Config, migrations, seed, edge functions, deploy scripts        |

## Boot sequence

[src/app.tsx](../src/app.tsx) imports `global.css`, starts Sentry (`initSentry`, a no-op
without a DSN) and calls `registerRootComponent(AppSplash)` →
[AppSplash](../src/components/app-splash.tsx) loads DM Sans and holds the native splash
until it is ready, inside `SafeAreaProvider` and TanStack's `PersistQueryClientProvider`
→ [AppErrorBoundary](../src/components/app-error-boundary.tsx) (class component; renders
the 500 page on render errors and reports them through `captureError`) →
[AppNavigator](../src/components/app-navigator.tsx) (`NavigationContainer` with the
linking config, then the native stack). While fonts load,
[AppInterstitial](../src/components/app-interstitial.tsx) is shown.

## Screens

| Screen        | Path   | Component                                         |
| ------------- | ------ | ------------------------------------------------- |
| `Home`        | `/`    | `pages/home/home.tsx` (Hello World)               |
| `ServerError` | `/500` | `pages/server-error/server-error.tsx`             |
| `NotFound`    | `*`    | `pages/not-found/not-found.tsx` (any other path)  |

To add a screen: create `src/components/pages/<feature>/<feature>.tsx` (+ test), add it
to `RootStackParamList`, register it in `app-navigator.tsx`, and give it the web app's
path in `linking.common.ts`.

The 500 page is also the error-boundary fallback, which renders **outside**
`NavigationContainer`, so `ServerError` and `NotFound` navigate through
`resetToHome()` in `src/helpers/navigation.helper.ts` rather than navigation hooks.
```

#### `docs/guides/configuration.md`

````markdown
# Configuration

How configuration, build variants, environment variables and scripts are wired. For the
conventions that govern env vars, see "Environment Variables" in
[CLAUDE.md](../../CLAUDE.md).

## App config and variants

`app.config.ts` is the dynamic Expo config (no `app.json`). One switch picks the
variant: `EXPO_PUBLIC_APP_ENV`.

| `EXPO_PUBLIC_APP_ENV` | Name                 | Bundle id / package   | Link domain               |
| --------------------- | -------------------- | --------------------- | ------------------------- |
| `development`         | {{APP_NAME}} Dev     | `{{BUNDLE_ID}}.dev`   | host of `{{APP_URL_DEV}}` |
| `production`          | {{APP_NAME}}         | `{{BUNDLE_ID}}`       | host of `{{APP_URL_PROD}}` |

The dev variant installs beside the store app. The link domain is the host of
`EXPO_PUBLIC_URL_APP`, used for iOS `associatedDomains` and the Android App Link intent
filter (see [features/universal-links.md](../features/universal-links.md)). There is no
custom URL scheme. Both variants build from one Expo project (`owner`, `slug` and
`extra.eas.projectId` in `app.config.ts`).

Expo SDK 58 notes: the new architecture is always on (no `newArchEnabled`), and the
splash screen is configured through the `expo-splash-screen` plugin's options, not a
top-level `splash` key.

## Config module

`src/common/configs.common.ts` is the single source for runtime config, reading each
`process.env.EXPO_PUBLIC_*` value explicitly: `appConfig` (name, environment, website
and web app URLs), `supabaseConfig` and `sentryConfig`. Required values
(`readRequiredEnv`) throw at startup when missing; optional ones (`readOptionalEnv`)
read as empty.

## Environment variables

| Variable                        | Required | Purpose                                                    |
| ------------------------------- | -------- | ---------------------------------------------------------- |
| `EXPO_PUBLIC_APP_ENV`           | Yes      | `development` or `production`; picks the variant           |
| `EXPO_PUBLIC_SUPABASE_URL`      | Yes      | Supabase project URL                                       |
| `EXPO_PUBLIC_SUPABASE_ANON_KEY` | Yes      | Supabase publishable (anon) key                            |
| `EXPO_PUBLIC_URL_WEBSITE`       | Yes      | The marketing website                                      |
| `EXPO_PUBLIC_URL_APP`           | Yes      | The web app; its host is the universal link domain. In development, the hosted dev web app (a phone can't reach localhost) |
| `EXPO_PUBLIC_SENTRY_DSN`        | No       | The app's Sentry DSN; empty leaves error tracking off      |

Every `EXPO_PUBLIC_*` value is inlined into the bundle and is therefore **public**:
never store a real secret in one (see
[decisions/calling-private-apis.md](../decisions/calling-private-apis.md)).

### Which file loads

Expo SDK 58's CLI sets `NODE_ENV` itself for each command, so a `NODE_ENV=…` prefix
does not choose the env file:

- `expo start`, `expo run:*` (Debug), `expo config` and `expo prebuild` load
  `.env.development`.
- The `:dev` and `:prod` scripts run `env-cmd -f <file> -- expo …`. Variables already in
  the environment win over Expo's own `.env` loading, so `:prod` gets production values.
- `expo export` loads `.env.production` unless given `--dev`.
- **EAS builds** read the EAS environment named by each profile's `environment` in
  `eas.json` (`development` / `production`). Keep those in step with the files, e.g.
  `eas env:push --environment development --path .env.development`.

In tests, `jest.setup.ts` injects the `EXPO_PUBLIC_*` values before modules load.

When adding or removing an env var, update **both** env files, the `ProcessEnv`
interface in `src/types/declarations/env.d.ts`, `jest.setup.ts` and the EAS
environments.

## Scripts

| Script                                   | What it does                                                  |
| ---------------------------------------- | ------------------------------------------------------------- |
| `start`, `start:dev`, `start:prod`       | Metro (dev client) with the default / dev / prod env file     |
| `ios`, `ios:dev`, `ios:prod`             | Build and run on iOS (`expo run:ios`)                         |
| `android`, `android:dev`, `android:prod` | Build and run on Android (`expo run:android`)                 |
| `prebuild:dev`, `prebuild:prod`          | Generate `/ios` and `/android` (git-ignored)                  |
| `web`                                    | `expo start --web`                                            |
| `lint`, `tsc`, `test`, `format`          | ESLint, type-check, Jest with coverage, Prettier              |
| `supabase:*`                             | See [supabase.md](supabase.md)                                |

## Git hooks (Husky)

- **pre-commit**: `bunx lint-staged` (ESLint `--fix` + Prettier on staged `ts/tsx`;
  Prettier on `json/md/css/html`).
- **pre-push**: `bun run lint`, `bun run tsc`, `bun run test`.

## Versioning the build

`appVersion` and `buildNumber` at the top of `app.config.ts` set `version`,
`runtimeVersion`, iOS `buildNumber` and Android `versionCode`. EAS manages build numbers
remotely (`appVersionSource: "remote"`, `autoIncrement`), so bump `appVersion` for a
release and let EAS increment the build.
````

#### `docs/guides/supabase.md`

````markdown
# Supabase

The app's backend: Postgres, Auth, Storage and Deno edge functions, all in `supabase/`.
Conventions are in "Supabase, Database & Migrations" in [CLAUDE.md](../../CLAUDE.md).

## Projects

| Environment | Project ref            | Deployed by                                        |
| ----------- | ---------------------- | -------------------------------------------------- |
| Development | `{{DEV_SUPABASE_REF}}` | The `supabase:*` scripts                           |
| Production  | `{{PROD_SUPABASE_REF}}` | A push to `main` (Supabase GitHub integration)    |

## Scripts (dev project)

| Script               | What it does                                                         |
| -------------------- | -------------------------------------------------------------------- |
| `supabase:db:push`   | Applies pending migrations                                           |
| `supabase:db:reset`  | Resets the dev database and re-applies every migration (destructive) |
| `supabase:db:seed`   | Runs `supabase/seed.sql`                                             |
| `supabase:fn:deploy` | Deploys every edge function                                          |
| `supabase:deploy`    | `db:push` then `fn:deploy`                                           |
| `supabase:reset`     | `db:reset`, `db:seed`, then `fn:deploy` (destructive)                |

Fallbacks for any project: `supabase/scripts/deploy-migrations.sh` and
`supabase/scripts/deploy-functions.sh` (need `SUPABASE_ACCESS_TOKEN`,
`SUPABASE_PROJECT_REF`, and `SUPABASE_DB_PASSWORD` for migrations).

## Data model

Schema lives only in `supabase/migrations` (ordered `YYYYMMDDHHMMSS_name.sql`).

| Table      | Purpose                                                              |
| ---------- | -------------------------------------------------------------------- |
| `profiles` | One row per auth user, created by the `on_auth_user_created` trigger |

**RLS**: every table has RLS enabled in the migration that creates it, and no table is
left open. Owner-scoped access is the default (`owner_id = auth.uid()`; `profiles` uses
`id`). Use `(select auth.uid())` in policies so Postgres evaluates it once per
statement. Storage buckets ship their `storage.objects` policies in the same migration.
Anything needing to bypass RLS is an edge function using the service-role key.

**Triggers and helpers**: `set_updated_at()` keeps `updated_at` current (attach it as a
`before update` trigger on every table that has the column). `handle_new_user()`
(security definer) inserts the profile row on sign-up; there is deliberately no insert
policy on `profiles`.

**Seeds**: `supabase/seed.sql` is dev only. It refuses to run unless the database is
marked (`comment on database postgres is '{{APP_SLUG}}-environment:development'`, set
once on dev, never prod).

**Types**: row types are hand-written in `src/types/db.ts` and mapped to camelCase app
types in `src/helpers/supabase.helper.ts`. Add both with every new table.

## Edge functions

Deno functions in `supabase/functions/<name>/index.ts`, shared code in `_shared/`. The
how-to-add checklist is in `supabase/functions/README.md`.

| Function | JWT verified by platform | Auth inside the function | Purpose               |
| -------- | ------------------------ | ------------------------ | --------------------- |
| `health` | no                       | none (public)            | Public liveness check |

All functions run with `verify_jwt = false` and enforce their own auth:
`userFromRequest(req)` for user calls (401 without a user), a shared secret header for
cron, the provider's signature for webhooks.

| Module                | Purpose                                                              |
| --------------------- | -------------------------------------------------------------------- |
| `_shared/cors.ts`     | `corsHeaders` and the `json()` response helper                       |
| `_shared/supabase.ts` | `adminClient()` (service role, bypasses RLS) and `userFromRequest()` |
| `_shared/sentry.ts`   | `withSentry()` wrapper and `reportError()`; prod only, PII scrubbed  |

**Secrets**: `SUPABASE_URL`, `SUPABASE_ANON_KEY` and `SUPABASE_SERVICE_ROLE_KEY` are
injected. Set others with `supabase secrets set NAME=value`, and list each secret a
function needs here.
````

#### `docs/guides/styling.md`

```markdown
# Styling

The app styles with **NativeWind v4**: Tailwind utility classes via `className` on
React Native components. For the rule, see "Styling" in [CLAUDE.md](../../CLAUDE.md).
The app is **light mode only** (`userInterfaceStyle: "light"`) and uses **DM Sans only**.

## How it's wired

- `babel.config.js`: `babel-preset-expo` with `jsxImportSource: "nativewind"` plus the
  `nativewind/babel` preset, so `className` works on RN core components. The
  `react-native-worklets/plugin` is listed last: NativeWind's animation runtime
  (`react-native-css-interop`) requires `react-native-reanimated`, so both are installed.
- `metro.config.js`: `withNativeWind(config, { input: "./global.css" })`, and the SVG
  transformer for importing `.svg` files as components.
- `global.css`: the `@tailwind base/components/utilities` directives, imported once at
  the top of `src/app.tsx`.
- `tailwind.config.js`: uses `nativewind/preset`; `content` globs `./src/**/*.{ts,tsx}`.

## Design tokens

`theme.extend` in `tailwind.config.js` holds two sets of tokens:

- **Colours**: `bg-bg`, `bg-surface`, `bg-surface-2`, `bg-card`, `text-text`,
  `text-muted`, `border-line`, `border-line-strong`, `bg-accent` / `accent-dark` /
  `accent-soft` / `text-accent-fg`, and the `danger-*` and `warning-*` sets.
- **Fonts**: `font-sans-regular`/`-medium`/`-semibold`/`-bold`/`-black` (DM Sans).

Use the tokens, not the default Tailwind palette or hex literals. Where a component
takes a colour prop instead of a class (e.g. `ActivityIndicator`), use the token's hex
value. There are no `dark:` variants and no dark palette.

## Fonts

DM Sans is loaded via `@expo-google-fonts/dm-sans` in
[app-splash.tsx](../../src/components/app-splash.tsx); the native splash is held until
it finishes. The font-family names in `tailwind.config.js` must match the loaded font
constants (e.g. `DMSans_600SemiBold`).

## Don't

- Don't add a second typeface or a dark mode.
- Don't use `StyleSheet` for layout: reserve it for rare animated/computed styles.
- Don't import `SafeAreaView` from `react-native`: use `react-native-safe-area-context`.
```

#### `docs/guides/testing.md`

````markdown
# Testing

Tests run on **jest-expo** with **@testing-library/react-native**. For the conventions,
see "Testing" in [CLAUDE.md](../../CLAUDE.md).

## Running

- `bun run test`: runs Jest with coverage. One file: `bunx jest <path>` (each test file's
  first line says it). Colocate tests in `__tests__/` next to the code they cover.

## Style: behavioral, not snapshots

- **Components**: render and assert on what the user sees and does. `render` is **async**
  in @testing-library/react-native v14. Test both halves of the UI/Logic split: the `*Ui`
  half as a pure function of props, the logic half for its handlers and derivations:

  ```tsx
  const onPressRetry = jest.fn();
  const { getByText } = await render(
    <ServerErrorUi onPressRetry={onPressRetry} />,
  );
  fireEvent.press(getByText("Try Again"));
  expect(onPressRetry).toHaveBeenCalled();
  ```

  Assert behavior (label shown, handler fired, spinner while loading), not markup shape.

- **Logic** (`*.common.ts`, `*.helper.ts`, `*.store.ts`, mappers): plain assertion tests
  on return values / state.
- **Navigation**: render `AppNavigatorUi` and drive it through `navigationRef` inside
  `act`; screens that navigate are tested by mocking `@/helpers/navigation.helper`.

## Setup & mocks

- `jest.setup.ts` (a `setupFiles` entry) injects the `EXPO_PUBLIC_*` test env vars,
  mocks **AsyncStorage** (used by the Supabase client and the query cache) and
  **`@sentry/react-native`** (its native SDK can't load under Jest), and makes
  **SafeAreaProvider** a passthrough (it otherwise renders nothing without a native
  layout pass). Mock other native/Expo modules (e.g. `expo-network` for
  `WhenOnline`/`WhenOffline`) per-test with `jest.mock`.
- The `@/` alias resolves via `moduleNameMapper` in `jest.config.ts`.

## Coverage

The suite runs at **100%**. Only `src/app.tsx` (the `registerRootComponent` entry) and
type-only files are excluded via `collectCoverageFrom`; everything else (helpers, stores,
common utils, mappers, shared components, app shell and pages) is covered, both the
`*Ui` and logic halves of each component. Edge functions in `supabase/functions` are
Deno code outside Jest.
````

#### `docs/guides/error-tracking.md`

```markdown
# Error tracking

Errors go to **Sentry**: `@sentry/react-native` in the app, `@sentry/deno` in edge
functions.

## Rules

- **Ids only**: `sendDefaultPii: false`; no email, name or IP.
- **No tracing, no replay**: `tracesSampleRate: 0`.
- **No query strings in breadcrumbs**: PostgREST puts filter values in the URL, so
  `scrubBreadcrumb` strips everything after `?`. Console breadcrumbs are dropped.

## Wiring

- `src/helpers/sentry.helper.ts`: `initSentry()` (called once in `src/app.tsx`) and
  `reportError()`. Both are no-ops while `EXPO_PUBLIC_SENTRY_DSN` is empty.
- **DSNs**: each env file carries its own project's DSN; an empty one leaves Sentry off
  in that environment.
- `captureError` in `src/helpers/analytics.helper.ts` logs in dev and calls
  `reportError`. `AppErrorBoundary` reports render errors through it.
- **Edge functions**: `supabase/functions/_shared/sentry.ts` reports only when running
  on the production Supabase project, tagged `environment: 'edge-functions'` and
  `function: <name>`, with email addresses scrubbed.

## Not yet done

- **The EAS environments** need `EXPO_PUBLIC_SENTRY_DSN` set to the same values, since
  EAS builds read the EAS environment (see [configuration.md](configuration.md)).
- **Source maps and native debug files**: add the `@sentry/react-native/expo` config
  plugin (with the org and project) and `getSentryExpoConfig` in `metro.config.js`,
  plus a `SENTRY_AUTH_TOKEN` EAS secret. Without them, stack traces are minified. This
  is a native change, so it needs a new build.
- **User id**: once sign-in exists, set `Sentry.setUser({ id })` on auth changes.

## Analytics

There is no product analytics. `captureEvent` only logs in dev.
```

#### `docs/features/universal-links.md`

```markdown
# Universal links

Links into the app are **https links on the web app's host**: iOS universal links and
Android App Links. There is deliberately **no custom URL scheme** (`myapp://`): any app
can claim a scheme, while a verified domain can only be claimed by the app its owner
names.

## How it's wired

- `app.config.ts` reads the host of `EXPO_PUBLIC_URL_APP` and sets iOS
  `associatedDomains` (`applinks:` and `webcredentials:`) and an Android intent filter
  with `autoVerify: true`. Each variant uses its own environment's host.
- `src/common/linking.common.ts` maps the incoming path to a screen. Paths mirror the
  web app's, so the same URL opens the same thing on the web and in the app; unknown
  paths open the 404 page.

## What the web host must serve

Verification happens against files on the link domain, served over https with no
redirects:

- **iOS**: `/.well-known/apple-app-site-association` (JSON, no extension) listing the
  app id `<TEAM_ID>.<bundle id>` under `applinks` (and `webcredentials` for password
  autofill).
- **Android**: `/.well-known/assetlinks.json` listing the package name and the SHA-256
  fingerprint of the signing certificate (`eas credentials` shows it).

Each variant needs its own entries: the dev variant (`{{BUNDLE_ID}}.dev`) on the dev web
app's host and the store app (`{{BUNDLE_ID}}`) on production's.

## Checklist for a new path

1. Add the screen and its path in `linking.common.ts` (same path as the web app).
2. Make sure the web host's association files don't exclude the path.
3. Test on a device build (universal links don't open from Expo Go).
```

#### `docs/decisions/calling-private-apis.md`

````markdown
# Calling private APIs from the client

This app is an Expo (React Native) client bundle: **everything shipped is public.**
Any `EXPO_PUBLIC_*` value is inlined at build time, so a real secret placed in the
app is a leaked secret. Obfuscation does not help: secrets must never reach the client.

## Public vs. secret

- The Supabase **anon key** is public by design. It grants nothing on its own; access
  is enforced server-side by Row Level Security (RLS). It is safe in the bundle: use
  it directly (via `src/helpers/supabase.helper.ts`) for your own data.
- **True secrets** (Supabase service-role keys, payment provider keys, third-party API
  keys) stay server-side in Supabase secrets and never appear in the app.

## Pattern: services → Edge Functions

Anything requiring a real secret goes through a **Supabase Edge Function** in
`supabase/functions/` that holds the secret and calls the private API. The app reaches
it through a **service**:

- Services live in `src/services/` as `*.service.ts`, one file per domain (e.g.
  `ai.service.ts`).
- A service calls `supabase.functions.invoke("<fn>", { body })`. The user's auth JWT is
  attached automatically, so the function can authorize the request (with
  `userFromRequest()`) before using the secret.
- Validate the response with a Zod schema before returning it (external boundary).

Flow: **app → service → `functions.invoke` (JWT) → Edge Function (secret) → private API**

## Example

```ts
// src/services/ai.service.ts
// Modules
import { z } from "zod";

// Helpers
import { supabase } from "@/helpers/supabase.helper";

// Schema
const completionSchema = z.object({ text: z.string() });

// Get Completion
export const getCompletion = async (prompt: string) => {
  const { data, error } = await supabase.functions.invoke("ai-completion", {
    body: { prompt },
  });

  if (error) {
    throw error;
  }

  return completionSchema.parse(data);
};
```

## See also

- Conventions: "Supabase, Database & Migrations" and "Services & Secrets" in [CLAUDE.md](../../CLAUDE.md).
- [guides/supabase.md](../guides/supabase.md).
````

### Step 7: Optional modules to add later (NOT part of this build)

The reference project has these or plans them; the skeleton deliberately leaves them out. Build them only when the user asks:

- Sign-in (the reference signs in through its web app in the browser and returns via a universal link, because Supabase Auth has a captcha on) and a signed-in/signed-out navigator split
- Push notifications (Expo push tokens stored per device, sent from an edge function)
- Synced pure-TS files from a sibling web repo (`scripts/sync-shared.sh` + `scripts/shared-files.txt`, `bun run sync:shared` / `sync:check`)
- Sentry source maps (`@sentry/react-native/expo` plugin) and `Sentry.setUser`
- Billing, analytics and captcha ids mirrored from a web app

## 5. Acceptance checks (run once at the end of the bootstrap)

This is the one-time exception to the project's "leave testing on devices to the user" rule: you are verifying the scaffold you just wrote, not a feature.

1. `bun install` completes and creates `bun.lock` and `.husky/_`.
2. `bunx expo install --check` reports every Expo module aligned to SDK 58. If it lists a mismatch, report it; don't change versions unasked.
3. `bunx expo config --type public` evaluates `app.config.ts` without error (it loads `.env.development`), and shows the dev name, `{{BUNDLE_ID}}.dev` and the dev link host.
4. Normalize formatting: `bun run format`.
5. `bun run lint` passes with no errors.
6. `bun run tsc` passes.
7. `bun run test` passes with **100%** coverage on every file.

Fix failures in the generated files (not by loosening any config, excluding files from coverage, or disabling rules). Do not start Metro, a simulator or a dev build. If a check fails for a reason you can't fix without changing a pinned version or a config value, stop and report it.

## 6. Commit plan (local only)

Sync is unnecessary on a fresh repo. Commit in focused units, single-line messages, prefix per `CLAUDE.md`. Suggested units:

1. `chore: add tooling config, hooks, env files and EAS config` (root configs, `.husky`, env files, `package.json`, `bun.lock`, `app.config.ts`, `eas.json`, `assets/`)
2. `feat: add app shell with hello world, 404 and 500 pages` (`src/`)
3. `feat: add Supabase project, init migration and edge function scaffold` (`supabase/`)
4. `docs: add CLAUDE.md, MEMORY.md and internal docs` (`CLAUDE.md`, `MEMORY.md`, `docs/`)

Do not commit this spec file if it sits in the folder.

Then **ask the user before pushing**: create the GitHub repo `{{GITHUB_REPO}}`, add the remote, and push to `main`. Remind the user of the manual follow-ups:

- `eas init` (if `{{EAS_PROJECT_ID}}` was empty), then `eas env:push --environment development --path .env.development` and the same for production.
- Connect Supabase's GitHub integration to the repo for the production project, and mark the dev database for `seed.sql`.
- Serve `apple-app-site-association` and `assetlinks.json` on both web hosts (see `docs/features/universal-links.md`).
- Replace the placeholder images in `assets/`.

## 7. Differences from the reference project (deliberate)

| Reference project                                                       | This skeleton                                                                      |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Consumes a sibling web repo's Supabase project; no `supabase/` folder   | Owns its Supabase project in `supabase/`, with the web stack's `supabase:*` scripts |
| `:prod` scripts use `bun --env-file=.env.production run expo …`         | `env-cmd -f <file> -- expo …` for both `:dev` and `:prod`                          |
| Synced files (`src/lib/`, `src/types/db.ts`), `sync:*` scripts, `@/lib/supabase` alias | Hand-written `src/types/db.ts`; no sync (listed under optional modules) |
| Single blank screen, no navigator wired                                 | Native stack with Home (Hello World), `/500` and catch-all 404, linked to universal links |
| Error boundary has its own fallback UI                                  | Fallback is the 500 page (`ServerError`), shared layout in `StatusPage`            |
| Billing, web push, marketing and Turnstile env vars mirrored from the web | Only app env, Supabase, URLs and Sentry                                          |
| Sign-in via the web app's hand-off, push notifications (designed)       | Not included (optional modules)                                                    |
| Real bundle ids, EAS project and keys                                   | Placeholders, filled from the user's answers                                       |
