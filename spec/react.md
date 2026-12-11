# Build spec: new React (Vite) + Supabase project

Give this file to Claude Code in an **empty folder** to scaffold a new project
with a fixed stack, tooling, structure, configuration and Claude setup. It
produces a working skeleton with three pages: a hello world home page, a 404
page and a 500 page, plus a Supabase folder with one migration and one edge
function.

The skeleton has no product features: no auth screens, no data pages. Add those
later as features of the new project. Every file is inlined below.

---

## 0. Instructions for Claude Code

1. Before writing anything, ask the user for these values, all in one message.
   Then replace every placeholder in this spec with them:

   | Placeholder                  | Meaning                                                        | Example                                |
   | ---------------------------- | -------------------------------------------------------------- | -------------------------------------- |
   | `{{PROJECT_SLUG}}`           | npm package name and Supabase `project_id`, kebab-case         | `acme-app`                             |
   | `{{PROJECT_NAME}}`           | Display name used in titles and copy                           | `Acme`                                 |
   | `{{PROJECT_DESCRIPTION}}`    | One-line description for the meta and social tags              | `Scheduling for small clinics.`         |
   | `{{URL_APP_DEV}}`            | This app's URL in development                                  | `http://localhost:5173`                |
   | `{{URL_APP}}`                | This app's production URL, no trailing slash                   | `https://app.acme.com`                 |
   | `{{URL_WEBSITE_DEV}}`        | The marketing website's URL in development                     | `http://localhost:4321`                |
   | `{{URL_WEBSITE}}`            | The marketing website's production URL, no trailing slash      | `https://acme.com`                     |
   | `{{THEME_KEY}}`              | Prefix for the theme localStorage key                          | `acme`                                 |
   | `{{DEV_SUPABASE_REF}}`       | Dev Supabase project ref                                        | `abcdefghijklmnopqrst`                 |
   | `{{DEV_SUPABASE_URL}}`       | `https://{{DEV_SUPABASE_REF}}.supabase.co`                     |                                        |
   | `{{DEV_SUPABASE_ANON_KEY}}`  | Dev publishable (anon) key                                     | `sb_publishable_...`                   |
   | `{{PROD_SUPABASE_URL}}`      | `https://<prod ref>.supabase.co`                               |                                        |
   | `{{PROD_SUPABASE_ANON_KEY}}` | Prod publishable (anon) key                                    | `sb_publishable_...`                   |
   | `{{SENTRY_DSN_DEV}}`         | Sentry DSN for the dev project (may be empty: Sentry stays off) |                                        |
   | `{{SENTRY_DSN_PROD}}`        | Sentry DSN for the prod project (may be empty: Sentry stays off) |                                       |

   If the user doesn't have a value yet (Supabase keys, Sentry DSNs), leave it as
   an empty string, never as `{{...}}`, and list what is missing at the end.
   Never invent keys. If the project has no marketing website, use the app's
   own URLs for the two website values.

2. Create every file in section 4 **with exactly the content shown**, with the
   placeholders filled in. Do not "improve" the configs: every setting is
   deliberate.
3. Run the commands in section 5 in order.
4. Do not start a dev server, and do not run the build or the checks. The user
   runs the acceptance checks in section 6.
5. Commit the scaffold as described in section 5. **Do not push.**

Versions are pinned by `package.json`. Do not "upgrade" them while
bootstrapping. ESLint stays on 8 with `.eslintrc.json` and `@typescript-eslint`
7. If a range fails to resolve, stop and tell the user; don't swap packages.

---

## 1. Stack

| Concern         | Choice                                                                                |
| --------------- | ------------------------------------------------------------------------------------- |
| Framework       | React 19, client-only SPA, built with Vite 8 (`@vitejs/plugin-react`)                 |
| Hosting         | Vercel, static `dist/` with an SPA rewrite (`vercel.json`)                            |
| Language        | TypeScript 6 (project references, `verbatimModuleSyntax`), `@/*` alias → `src/*`      |
| Styling         | Tailwind CSS v4 via `@tailwindcss/vite`, tokens in `src/index.css`                    |
| Font / icons    | `@fontsource-variable/dm-sans`, `@tabler/icons-react`                                 |
| Routing         | React Router 7 (`react-router-dom`)                                                   |
| Server state    | TanStack Query 5                                                                      |
| Backend         | Supabase: Postgres + Auth + Storage + Deno edge functions, in this repo's `supabase/` |
| Errors          | Sentry (`@sentry/react` in the app, `@sentry/deno` in edge functions)                 |
| Tests           | Vitest 5 + React Testing Library, jsdom, 95% coverage **per file**                    |
| Lint / format   | ESLint 8 (`.eslintrc.json`) + Prettier 3, Husky 9 + lint-staged                       |
| Package manager | Bun 1.4.4 (`bun.lock`, `packageManager` field). Never npm, pnpm or yarn               |
| Env loading     | `env-cmd` with `.env.development` / `.env.production`, both committed                 |
| Theming         | Class-driven dark mode (`.dark` on `<html>`) set by an inline, blocking script        |
| Updates         | Build id in `/version.json`; an open tab is prompted to reload onto a new deploy      |

---

## 2. Final structure

```
.
├── .claude/
│   └── settings.local.json        (gitignored)
├── .editorconfig
├── .env.development               (committed)
├── .env.production                (committed)
├── .eslintignore
├── .eslintrc.json
├── .gitignore
├── .husky/
│   ├── pre-commit
│   └── pre-push
├── .prettierignore
├── .prettierrc
├── CLAUDE.md
├── MEMORY.md
├── bun.lock                       (generated by bun install)
├── docs/
│   ├── README.md
│   ├── architecture.md
│   ├── theming.md
│   └── tooling.md
├── index.html
├── package.json
├── public/
│   └── robots.txt                 (favicon.png, apple-touch-icon.png, og.png go here)
├── src/
│   ├── app.tsx
│   ├── config.ts
│   ├── index.css
│   ├── main.tsx
│   ├── vite-env.d.ts
│   ├── components/
│   │   ├── error-boundary.tsx
│   │   ├── page-title.tsx
│   │   ├── theme-toggle.tsx
│   │   ├── update-banner.tsx
│   │   ├── wordmark.tsx
│   │   └── ui.tsx
│   ├── context/
│   │   ├── app-update-context.tsx
│   │   └── theme-context.tsx
│   ├── lib/
│   │   ├── query-client.ts
│   │   ├── sentry.ts
│   │   ├── supabase.ts
│   │   └── theme.ts
│   ├── pages/
│   │   ├── home.tsx
│   │   ├── not-found.tsx
│   │   └── server-error.tsx
│   ├── test/
│   │   ├── render.tsx
│   │   ├── setup.ts
│   │   └── supabase-mock.ts
│   └── types/
│       └── db.ts
├── supabase/
│   ├── .gitignore
│   ├── config.toml
│   ├── functions/
│   │   ├── README.md
│   │   ├── deno.json
│   │   ├── _shared/
│   │   │   ├── cors.ts
│   │   │   ├── sentry.ts
│   │   │   └── supabase.ts
│   │   └── health/
│   │       └── index.ts
│   ├── migrations/
│   │   └── <timestamp>_init.sql
│   ├── scripts/
│   │   ├── deploy-functions.sh
│   │   └── deploy-migrations.sh
│   └── seed.sql
├── tsconfig.app.json
├── tsconfig.json
├── tsconfig.node.json
├── vercel.json
├── vite.config.ts
└── vitest.config.ts
```

Every `.ts`/`.tsx` file under `src/` except `main.tsx`, `vite-env.d.ts`,
`types/` and `test/` has a colocated `<name>.test.ts(x)` beside it (not shown in
the tree).

Designated homes for every kind of file. Add new files to the matching folder,
and don't scatter them:

| Area                    | Location                                                 |
| ----------------------- | -------------------------------------------------------- |
| Pages (one per route)   | `src/pages/`, wired in `src/app.tsx`                     |
| Components              | `src/components/` (shared primitives in `ui.tsx`)        |
| Context providers       | `src/context/`                                           |
| Cross-cutting hooks     | `src/hooks/`                                             |
| Data access and helpers | `src/lib/`                                               |
| App-wide constants      | `src/config.ts`                                          |
| Row and DB types        | `src/types/db.ts`                                        |
| Tests                   | Beside the file they cover; shared helpers in `src/test/` |
| Schema and RLS          | `supabase/migrations/`                                   |
| Edge functions          | `supabase/functions/<name>/`, shared code in `_shared/`  |
| Static files            | `public/`                                                |
| Internal docs           | `docs/`                                                  |

---

## 3. Rules that are not obvious from the files

- ESLint is **strict**: `no-console` and `no-alert` are errors, `max-params` 3,
  `max-depth` 3, `no-plusplus`, `no-inline-comments`, `prefer-destructuring`,
  `prefer-template`, `curly`, and `@typescript-eslint/consistent-type-imports`
  with separate `import type` statements. Write code that passes without
  disabling rules.
- `supabase/functions` is excluded from ESLint, Prettier and `tsc`: it is Deno
  code with its own style (single quotes, no semicolons).
- **Coverage is per file**: every file needs 95% lines, statements, functions
  and branches, and `pre-push` runs the suite with coverage. Every new file with
  behaviour needs a colocated test in the same change.
- **The 500 page is also the error-boundary fallback**, and `ErrorBoundary`
  sits **outside** `BrowserRouter`. So `ServerError` never uses `Link` or a
  router hook: it links with plain `<a href="/">`.
- **jsdom has no `matchMedia`.** Tests that render the real `ThemeProvider`
  stub it (see `theme-context.test.tsx`); page tests mock `@/context/theme-context`.
- **Every `VITE_*` value is public** (inlined into the bundle). The Supabase
  anon key and Sentry DSNs are public by design; anything secret lives in
  Supabase secrets and is reached through an edge function.
- `bun run dev` loads **no** env file. Use `bun run start:dev` for a dev server
  wired to the dev Supabase project.

---

## 4. Files

### `package.json`

```json
{
  "name": "{{PROJECT_SLUG}}",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "preview": "vite preview",
    "start:dev": "env-cmd -f .env.development vite",
    "start:prod": "env-cmd -f .env.production vite",
    "build": "tsc -b && vite build",
    "build:dev": "tsc -b && env-cmd -f .env.development vite build",
    "build:prod": "tsc -b && env-cmd -f .env.production vite build",
    "lint": "eslint . --ext ts,tsx",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage",
    "supabase:fn:deploy": "supabase functions deploy",
    "supabase:db:push": "supabase db push --remote={{DEV_SUPABASE_REF}}",
    "supabase:db:reset": "supabase db reset --remote={{DEV_SUPABASE_REF}}",
    "supabase:db:seed": "supabase db query --remote={{DEV_SUPABASE_REF}} -f supabase/seed.sql",
    "supabase:reset": "bun run supabase:db:reset; bun run supabase:db:seed; bun run supabase:fn:deploy",
    "supabase:deploy": "bun run supabase:db:push; bun run supabase:fn:deploy",
    "tsc": "tsc -b",
    "postinstall": "husky"
  },
  "dependencies": {
    "@fontsource-variable/dm-sans": "^5.3.0",
    "@sentry/react": "^10.70.0",
    "@supabase/supabase-js": "^2.111.0",
    "@tabler/icons-react": "^3.46.0",
    "@tanstack/react-query": "^5.105.0",
    "react": "^19.2.7",
    "react-dom": "^19.2.7",
    "react-router-dom": "^7.18.2"
  },
  "devDependencies": {
    "@tailwindcss/vite": "^4.3.0",
    "@testing-library/dom": "^10.4.2",
    "@testing-library/jest-dom": "^7.0.1",
    "@testing-library/react": "^16.3.3",
    "@testing-library/user-event": "^14.6.8",
    "@types/node": "^24.13.2",
    "@types/react": "^19.2.17",
    "@types/react-dom": "^19.2.3",
    "@typescript-eslint/eslint-plugin": "^7.18.0",
    "@typescript-eslint/parser": "^7.18.0",
    "@vitejs/plugin-react": "^6.0.3",
    "@vitest/coverage-v8": "^5.1.0",
    "env-cmd": "^11.0.0",
    "eslint": "^8.57.1",
    "eslint-config-prettier": "^9.1.0",
    "eslint-plugin-prettier": "^5.5.4",
    "eslint-plugin-react": "^7.37.5",
    "husky": "^9.1.7",
    "jsdom": "^31.0.0",
    "lint-staged": "^17.3.0",
    "prettier": "^3.6.2",
    "tailwindcss": "^4.3.0",
    "typescript": "~6.0.2",
    "vite": "^8.1.1",
    "vitest": "^5.1.0"
  },
  "lint-staged": {
    "*.{ts,tsx,css}": "prettier --write"
  },
  "packageManager": "bun@1.4.4"
}
```

### `.editorconfig`

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
indent_style = space
indent_size = 2
```

### `.gitignore`

```gitignore
# Logs
logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*
lerna-debug.log*

node_modules
dist
dist-ssr
*.local

# Editor directories and files
.vscode/*
!.vscode/extensions.json
.idea
.DS_Store
*.suo
*.ntvs*
*.njsproj
*.sln
*.sw?

# Agents
.claude

# Deno lockfile written by local `deno check`; functions are bundled by Supabase
supabase/functions/deno.lock
coverage
```

### `.env.development`

```dotenv
# development environment variables
# Vite only exposes vars prefixed with VITE_ to client code.
VITE_APP_ENV="development"

# Supabase
VITE_SUPABASE_URL="{{DEV_SUPABASE_URL}}"
VITE_SUPABASE_ANON_KEY="{{DEV_SUPABASE_ANON_KEY}}"

# URLs
VITE_URL_WEBSITE="{{URL_WEBSITE_DEV}}"
VITE_URL_APP="{{URL_APP_DEV}}"

# Sentry error tracking. The DSN is public by design (it only permits
# writing events) so it lives here rather than in a secret. Dev and prod are
# separate Sentry projects; `bun run dev` loads no env file, so it reports
# nothing. Empty means error tracking stays off.
VITE_SENTRY_DSN="{{SENTRY_DSN_DEV}}"
```

### `.env.production`

```dotenv
# production environment variables
# Vite only exposes vars prefixed with VITE_ to client code.
VITE_APP_ENV="production"

# Supabase
VITE_SUPABASE_URL="{{PROD_SUPABASE_URL}}"
VITE_SUPABASE_ANON_KEY="{{PROD_SUPABASE_ANON_KEY}}"

# URLs
VITE_URL_WEBSITE="{{URL_WEBSITE}}"
VITE_URL_APP="{{URL_APP}}"

# Sentry error tracking. The DSN is public by design (it only permits
# writing events) so it lives here rather than in a secret. Dev and prod are
# separate Sentry projects; `bun run dev` loads no env file, so it reports
# nothing. Empty means error tracking stays off.
VITE_SENTRY_DSN="{{SENTRY_DSN_PROD}}"
```

### `.eslintrc.json`

ESLint 8 reads this file as JSON with comments. Keep the comments.

```jsonc
{
  "root": true,
  "extends": ["prettier"],
  "plugins": ["@typescript-eslint", "prettier", "react"],
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaVersion": 2021,
    "sourceType": "module",
    "ecmaFeatures": {
      "jsx": true
    }
  },
  "env": {
    "es6": true,
    "browser": true,
    "node": false
  },
  "globals": {
    // Build id baked in by vite.config.ts.
    "__APP_VERSION__": "readonly",
    // Jest
    "it": "readonly",
    "expect": "readonly",
    "describe": "readonly",
    "jest": "readonly",

    // Node
    "module": "readonly",
    "require": "readonly",
    "process": "readonly",

    // Vite
    "__dirname": "readonly"
  },
  "settings": {
    "react": {
      "pragma": "React",
      "version": "detect"
    }
  },
  "rules": {
    // ESLint Rules
    // https://eslint.org/docs/rules/
    // Possible Errors
    "no-await-in-loop": "error",
    "no-debugger": "error",
    "no-dupe-args": "error",
    "no-dupe-else-if": "error",
    "no-dupe-keys": "error",
    "no-duplicate-case": "error",
    "no-empty": "error",
    "no-extra-semi": "error",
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
    "no-multi-spaces": "error",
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
    "no-undef": "error",
    "no-undef-init": "error",
    "no-unused-vars": "off",
    "no-use-before-define": "error",

    // Common JS
    "callback-return": "warn",
    "handle-callback-err": "warn",

    // Stylistic
    "linebreak-style": ["error", "unix"],
    "max-depth": ["error", 3],
    "max-params": ["error", 3],
    "no-inline-comments": "error",
    "no-lonely-if": "error",
    "no-mixed-spaces-and-tabs": "error",
    "no-multiple-empty-lines": "error",
    "no-plusplus": "error",
    "no-tabs": "error",
    "no-trailing-spaces": "error",
    "no-unneeded-ternary": "error",
    "prefer-arrow-callback": "error",
    "prefer-destructuring": "error",
    "prefer-spread": "error",

    // ES6
    "no-confusing-arrow": "warn",
    "no-const-assign": "error",
    "no-useless-computed-key": "error",
    "no-var": "error",
    "prefer-const": "error",
    "prefer-template": "error",

    // React
    "react/jsx-uses-react": "error",
    "react/jsx-uses-vars": "error",

    // Typescript
    "@typescript-eslint/no-unused-vars": "warn",
    "@typescript-eslint/consistent-type-imports": [
      "error",
      {
        "prefer": "type-imports",
        "fixStyle": "separate-type-imports"
      }
    ]
  }
}
```

### `.eslintignore`

```gitignore
dist
node_modules
# Supabase edge functions run on Deno, not the app's browser/Node lint config.
supabase/functions
```

### `.prettierrc`

```json
{
  "arrowParens": "always",
  "bracketSpacing": true,
  "bracketSameLine": false,
  "htmlWhitespaceSensitivity": "css",
  "jsxSingleQuote": false,
  "objectWrap": "preserve",
  "printWidth": 80,
  "proseWrap": "preserve",
  "trailingComma": "all",
  "singleQuote": false,
  "semi": true,
  "singleAttributePerLine": true,
  "quoteProps": "consistent",
  "tabWidth": 2,
  "useTabs": false
}
```

### `.prettierignore`

```gitignore
dist
node_modules
# Supabase edge functions run on Deno, not the app's Prettier config.
supabase/functions
```

### `.husky/pre-commit`

Formats staged files with Prettier through `lint-staged` (configured in `package.json`).

```sh
bunx lint-staged
```

### `.husky/pre-push`

```sh
CI=true bun run lint
CI=true bun run tsc
CI=true bun run test:coverage
```

### `tsconfig.json`

```json
{
  "files": [],
  "references": [
    { "path": "./tsconfig.app.json" },
    { "path": "./tsconfig.node.json" }
  ]
}
```

### `tsconfig.app.json`

```json
{
  "compilerOptions": {
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.app.tsbuildinfo",
    "target": "es2023",
    "lib": ["ES2023", "DOM"],
    "module": "esnext",
    "types": ["vite/client"],
    "allowArbitraryExtensions": true,
    "skipLibCheck": true,

    /* Bundler mode */
    "moduleResolution": "bundler",
    "paths": {
      "@/*": ["./src/*"]
    },
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "moduleDetection": "force",
    "noEmit": true,
    "jsx": "react-jsx",

    /* Linting */
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "erasableSyntaxOnly": true,
    "noFallthroughCasesInSwitch": true
  },
  "include": ["src"]
}
```

### `tsconfig.node.json`

```json
{
  "compilerOptions": {
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.node.tsbuildinfo",
    "target": "es2023",
    "lib": ["ES2023"],
    "types": ["node"],
    "skipLibCheck": true,

    /* Bundler mode */
    "module": "nodenext",
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "moduleDetection": "force",
    "noEmit": true,

    /* Linting */
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "erasableSyntaxOnly": true,
    "noFallthroughCasesInSwitch": true
  },
  "include": ["vite.config.ts", "vitest.config.ts"]
}
```

### `vite.config.ts`

```ts
import { fileURLToPath, URL } from "node:url";
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";
import type { Plugin } from "vite";

// One id per build. Vercel provides the commit; local builds fall back to the
// build time. The app compares its own copy against /version.json to spot a
// newer deploy (see AppUpdateProvider).
const appVersion = process.env.VERCEL_GIT_COMMIT_SHA ?? Date.now().toString(36);

/** Bakes the build id into the bundle and publishes it as /version.json. */
function versionFile(): Plugin {
  return {
    name: "version-file",
    config: () => ({
      define: { __APP_VERSION__: JSON.stringify(appVersion) },
    }),
    generateBundle() {
      this.emitFile({
        type: "asset",
        fileName: "version.json",
        source: JSON.stringify({ version: appVersion }),
      });
    },
  };
}

// https://vite.dev/config/
export default defineConfig({
  plugins: [react(), tailwindcss(), versionFile()],
  resolve: {
    alias: {
      "@": fileURLToPath(new URL("./src", import.meta.url)),
    },
  },
});
```

### `vitest.config.ts`

```ts
import { fileURLToPath, URL } from "node:url";
import react from "@vitejs/plugin-react";
import { defineConfig } from "vitest/config";

// A zone west of UTC, where date-only strings parsed as UTC drift a day back.
process.env.TZ = "America/Los_Angeles";

// Kept apart from vite.config.ts so tests skip the Tailwind and version-file
// plugins.
export default defineConfig({
  plugins: [react()],
  define: { __APP_VERSION__: JSON.stringify("test") },
  resolve: {
    alias: {
      "@": fileURLToPath(new URL("./src", import.meta.url)),
    },
  },
  test: {
    environment: "jsdom",
    setupFiles: ["./src/test/setup.ts"],
    include: ["src/**/*.test.{ts,tsx}"],
    css: false,
    env: {
      VITE_SUPABASE_URL: "http://localhost:54321",
      VITE_SUPABASE_ANON_KEY: "test-anon-key",
      VITE_URL_WEBSITE: "https://www.example.test",
      VITE_URL_APP: "https://app.example.test",
    },
    coverage: {
      provider: "v8",
      include: ["src/**/*.{ts,tsx}"],
      exclude: [
        "src/**/*.test.{ts,tsx}",
        "src/test/**",
        "src/types/**",
        "src/**/*.d.ts",
        "src/main.tsx",
      ],
      reporter: ["text-summary", "json-summary", "html"],
      thresholds: {
        perFile: true,
        lines: 95,
        statements: 95,
        functions: 95,
        branches: 95,
      },
    },
  },
});
```

### `vercel.json`

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "framework": "vite",
  "installCommand": "bun install --frozen-lockfile",
  "outputDirectory": "dist",
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }],
  "headers": [
    {
      "source": "/version.json",
      "headers": [{ "key": "Cache-Control", "value": "no-cache" }]
    },
    {
      "source": "/assets/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}
```

### `index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link
      rel="icon"
      type="image/png"
      href="/favicon.png"
    />
    <!-- maximum-scale/user-scalable prevent iOS Safari from auto-zooming when
         a sub-16px input is focused. -->
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"
    />
    <meta
      name="theme-color"
      content="#faf8f2"
    />

    <!-- Theme bootstrap. Resolves the saved preference (or, unset, the OS
         setting) onto <html> before the bundle loads, so the app never paints
         light and then flips. It deliberately restates the few lines in
         src/lib/theme.ts, which owns this from React onwards: that module ships
         in the bundle, which is far too late to avoid the flash. The storage
         key, the `dark` class and the theme-color meta are the contract between
         the two — see docs/theming.md. -->
    <script>
      (function () {
        var preference;
        try {
          preference = localStorage.getItem("{{THEME_KEY}}.theme");
        } catch (error) {
          // Storage throws outright in private-mode Safari and wherever it is
          // blocked. Someone who can't persist a choice should still get the
          // OS preference rather than an exception before first paint.
          preference = null;
        }
        var dark =
          preference === "dark" ||
          (preference !== "light" &&
            window.matchMedia("(prefers-color-scheme: dark)").matches);
        document.documentElement.classList.toggle("dark", dark);
        document
          .querySelector('meta[name="theme-color"]')
          .setAttribute("content", dark ? "#17150f" : "#faf8f2");
      })();
    </script>
    <title>{{PROJECT_NAME}}</title>
    <meta
      name="description"
      content="{{PROJECT_DESCRIPTION}}"
    />

    <!-- Open Graph / social sharing. og:image must be an absolute URL, so it's
         pinned to the production origin. -->
    <meta
      property="og:type"
      content="website"
    />
    <meta
      property="og:site_name"
      content="{{PROJECT_NAME}}"
    />
    <meta
      property="og:title"
      content="{{PROJECT_NAME}}"
    />
    <meta
      property="og:description"
      content="{{PROJECT_DESCRIPTION}}"
    />
    <meta
      property="og:url"
      content="{{URL_APP}}"
    />
    <meta
      property="og:image"
      content="{{URL_APP}}/og.png"
    />

    <meta
      name="twitter:card"
      content="summary_large_image"
    />
    <meta
      name="twitter:title"
      content="{{PROJECT_NAME}}"
    />
    <meta
      name="twitter:description"
      content="{{PROJECT_DESCRIPTION}}"
    />
    <meta
      name="twitter:image"
      content="{{URL_APP}}/og.png"
    />

    <!-- Icon for a Home Screen bookmark on iOS. -->
    <link
      rel="apple-touch-icon"
      href="/apple-touch-icon.png"
    />
  </head>
  <body>
    <div id="root"></div>
    <script
      type="module"
      src="/src/main.tsx"
    ></script>
  </body>
</html>
```

### `public/robots.txt`

```text
User-agent: *
Disallow: /
```

### `public/`

Besides `robots.txt`, ask the user for `favicon.png`, `apple-touch-icon.png` and `og.png` (1200×630). Until they are added, those links return 404, which is harmless.

### `src/vite-env.d.ts`

```ts
/// <reference types="vite/client" />

/** The build id, also published as /version.json (see vite.config.ts). */
declare const __APP_VERSION__: string;

interface ImportMetaEnv {
  readonly VITE_APP_ENV: string;
  readonly VITE_SUPABASE_URL: string;
  readonly VITE_SUPABASE_ANON_KEY: string;
  readonly VITE_URL_WEBSITE: string;
  readonly VITE_URL_APP: string;
  // Sentry DSN. Absent or empty means error tracking stays off (e.g.
  // `bun run dev`, which loads no env file).
  readonly VITE_SENTRY_DSN?: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

### `src/index.css`

```css
@import "tailwindcss";

@import "@fontsource-variable/dm-sans";

/*
 * Dark mode is class-driven, not media-driven. Tailwind's default `dark:`
 * variant keys off the OS `prefers-color-scheme` directly, which would ignore
 * an explicit light/dark choice; pointing it at a `.dark` ancestor instead lets
 * the bootstrap script in `index.html` decide what the OS preference means.
 * See docs/theming.md.
 */
@custom-variant dark (&:where(.dark, .dark *));

@theme {
  /* Fonts */
  --font-sans:
    "DM Sans Variable", ui-sans-serif, system-ui, -apple-system, sans-serif;
  --font-display: "DM Sans Variable", system-ui, sans-serif;

  /* Colors */
  --color-bg: var(--palette-bg);
  --color-surface: var(--palette-surface);
  --color-surface-2: var(--palette-surface-2);
  --color-card: var(--palette-card);
  --color-text: var(--palette-text);
  --color-muted: var(--palette-muted);
  --color-line: var(--palette-line);
  --color-line-strong: var(--palette-line-strong);
  --color-accent: var(--palette-accent);
  --color-accent-dark: var(--palette-accent-dark);
  --color-accent-soft: var(--palette-accent-soft);
  /* Text/icon colour on an `accent` surface. A token rather than a literal
     `text-white` because in dark mode the accent lightens, so its foreground
     has to darken to stay legible. */
  --color-accent-fg: var(--palette-accent-fg);

  /* Destructive actions and error states. */
  --color-danger: var(--palette-danger);
  --color-danger-strong: var(--palette-danger-strong);
  --color-danger-soft: var(--palette-danger-soft);
  --color-danger-line: var(--palette-danger-line);

  /* Caution amber. */
  --color-warning: var(--palette-warning);
  --color-warning-strong: var(--palette-warning-strong);
  --color-warning-soft: var(--palette-warning-soft);

  /* The dimming layer behind modals and drawers. Its own token because it
     can't be `text`: in dark mode that is near-white, so the scrim would
     brighten the page instead of dimming it. */
  --color-scrim: #17150f;

  /* Effects. The colour of each stop is a `--shadow-tint-*` variable rather
     than a literal: Tailwind inlines a theme shadow's *value* into the utility
     at build time, so redefining `--shadow-card` under `:root.dark` would have
     no effect on `shadow-card`. Referencing a plain custom property from inside
     the value keeps that half resolving at use time, which is what makes the
     shadows themeable. Geometry stays fixed; only the tint changes. */
  --shadow-xs: 0 1px 2px var(--shadow-tint-xs);
  --shadow-card:
    0 1px 2px var(--shadow-tint-card-near),
    0 6px 20px -12px var(--shadow-tint-card-far);
  --shadow-pop:
    0 2px 6px -2px var(--shadow-tint-pop-near),
    0 16px 44px -14px var(--shadow-tint-pop-far);
  --shadow-float:
    0 2px 4px var(--shadow-tint-float-near),
    0 24px 60px -20px var(--shadow-tint-float-far);

  /* Radii */
  --radius-xl: 0.875rem;
  --radius-2xl: 1.125rem;
}

/*
 * The light palette, and the only place its values are written. `@theme` above
 * declares the token *names* Tailwind builds utilities from and points each at
 * one of these; the `.dark` block below swaps the values underneath.
 */
:root {
  --palette-bg: #faf8f2;
  --palette-surface: #f3f0e7;
  --palette-surface-2: #eae6d9;
  --palette-card: #ffffff;
  --palette-text: #17150f;
  --palette-muted: #6b6558;
  --palette-line: #e7e2d4;
  --palette-line-strong: #d9d3c2;
  --palette-accent: #059669;
  --palette-accent-dark: #047857;
  --palette-accent-soft: #ecfdf5;
  --palette-accent-fg: #ffffff;

  --palette-danger: #dc2626;
  --palette-danger-strong: #b91c1c;
  --palette-danger-soft: #fef2f2;
  --palette-danger-line: #fecaca;

  --palette-warning: #d97706;
  --palette-warning-strong: #b45309;
  --palette-warning-soft: #fffbeb;

  /* Warm near-black shadow tints, at the weight a cream page can carry. */
  --shadow-tint-xs: rgba(20, 18, 12, 0.05);
  --shadow-tint-card-near: rgba(20, 18, 12, 0.04);
  --shadow-tint-card-far: rgba(20, 18, 12, 0.14);
  --shadow-tint-pop-near: rgba(20, 18, 12, 0.1);
  --shadow-tint-pop-far: rgba(20, 18, 12, 0.22);
  --shadow-tint-float-near: rgba(10, 10, 10, 0.04);
  --shadow-tint-float-far: rgba(5, 150, 105, 0.22);
}

/*
 * Dark palette. Not a second stylesheet: every surface resolves through the
 * `--color-*` tokens above, so the dark theme is a remap of them. Only reach
 * for a `dark:` utility where a colour genuinely can't be one token in both
 * themes. See docs/theming.md.
 *
 * The luminance *ordering* of the surfaces is preserved from the light theme —
 * `card` brightest, then `bg`, then `surface`, then `surface-2` — so every
 * hover (`hover:bg-surface/60`) still shifts in the same direction rather than
 * inverting its meaning.
 *
 * Two tokens deliberately flip: `accent-dark` becomes *lighter* than `accent`,
 * and `danger-strong` lighter than `danger`. On a dark ground, emphasis and
 * hover read as brighter, not darker. They keep their names because the name
 * describes the role — the stronger accent — not the lightness.
 */
:root.dark {
  --palette-bg: #17150f;
  --palette-surface: #13110d;
  --palette-surface-2: #0f0e0b;
  --palette-card: #201d17;
  --palette-text: #f6f3ec;
  --palette-muted: #a49d8d;
  --palette-line: #2e2a21;
  --palette-line-strong: #3d382c;
  --palette-accent: #34d399;
  --palette-accent-dark: #6ee7b7;
  --palette-accent-soft: #10281f;
  --palette-accent-fg: #04231a;

  --palette-danger: #f87171;
  --palette-danger-strong: #fca5a5;
  --palette-danger-soft: #2a1414;
  --palette-danger-line: #4d2222;

  --palette-warning: #f59e0b;
  --palette-warning-strong: #fcd34d;
  --palette-warning-soft: #241b09;

  /* Pure black, so the scrim still darkens a page that is already near-black. */
  --color-scrim: #000000;

  /*
   * A cream page can carry a soft warm-grey shadow; a near-black one can't —
   * it just tints the surface. Every stop goes to plain black at several times
   * the opacity so elevation still reads, and `float` drops its emerald cast,
   * which on a dark ground reads as a glow rather than a shadow.
   */
  --shadow-tint-xs: rgba(0, 0, 0, 0.4);
  --shadow-tint-card-near: rgba(0, 0, 0, 0.4);
  --shadow-tint-card-far: rgba(0, 0, 0, 0.7);
  --shadow-tint-pop-near: rgba(0, 0, 0, 0.5);
  --shadow-tint-pop-far: rgba(0, 0, 0, 0.8);
  --shadow-tint-float-near: rgba(0, 0, 0, 0.4);
  --shadow-tint-float-far: rgba(0, 0, 0, 0.75);
}

@layer base {
  /*
   * Lock the document to the viewport: html fills the screen and never
   * scrolls itself. Scrolling is opt-in — only real scroll containers (the
   * route column in app.tsx, drawers, dropdowns) enable overflow. This kills
   * the stacked html + inner scrollbars.
   */
  html {
    width: 100vw;
    height: 100vh;
    overflow: hidden;
    font-family: var(--font-sans);
    /*
     * Hands the theme to the UA so native form controls and any browser-drawn
     * surface match the page. Declared in CSS rather than by the bootstrap
     * script so it is right even if that script never runs.
     */
    color-scheme: light;
    @apply bg-bg text-text antialiased;
  }

  :root.dark {
    color-scheme: dark;
  }

  body {
    height: 100%;
    margin: 0;
    overflow: hidden;
    -webkit-font-smoothing: antialiased;
  }

  /* Fallback scroll container. App renders the update banner and, under it,
     the scroll column that holds every route, so #root itself rarely scrolls. */
  #root {
    height: 100%;
    overflow-y: auto;
  }

  a,
  button {
    @apply cursor-pointer;
  }

  ::selection {
    background: color-mix(in srgb, var(--color-accent) 22%, transparent);
  }
}

/*
 * Warm, slim scrollbars. Kept in @layer base so a utility (in the utilities
 * layer) reliably overrides it — unlayered rules would beat every utility.
 */
@layer base {
  * {
    scrollbar-width: thin;
    scrollbar-color: var(--color-line-strong) transparent;
  }
  *::-webkit-scrollbar {
    width: 10px;
    height: 10px;
  }
  *::-webkit-scrollbar-thumb {
    background-color: var(--color-line-strong);
    border-radius: 9999px;
    border: 3px solid transparent;
    background-clip: content-box;
  }
  *::-webkit-scrollbar-thumb:hover {
    background-color: color-mix(in srgb, var(--color-muted) 45%, transparent);
    background-clip: content-box;
  }
}

/* Hide scrollbars while keeping the element scrollable */
@utility scrollbar-hide {
  scrollbar-width: none;
  &::-webkit-scrollbar {
    display: none;
  }
}

/*
 * iOS Safari gives `datetime-local`/`time` inputs a fixed intrinsic width from
 * their native control and ignores `width: 100%`, so they spill out of their
 * field. Dropping the native appearance lets them size to the container again;
 * the value pseudo-element then needs an explicit left alignment because
 * WebKit centres it inside the now-wider box.
 */
@layer base {
  input[type="datetime-local"],
  input[type="time"] {
    -webkit-appearance: none;
    appearance: none;
    display: block;
    min-width: 0;
  }
  input[type="datetime-local"]::-webkit-date-and-time-value,
  input[type="time"]::-webkit-date-and-time-value {
    text-align: left;
  }
}
```

### `src/main.tsx`

Excluded from coverage: it only mounts providers.

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import { QueryClientProvider } from "@tanstack/react-query";
import "@/index.css";
import { App } from "@/app";
import { ErrorBoundary } from "@/components/error-boundary";
import { AppUpdateProvider } from "@/context/app-update-context";
import { ThemeProvider } from "@/context/theme-context";
import { queryClient } from "@/lib/query-client";
import { initErrorTracking } from "@/lib/sentry";

// Error tracking boots first so anything that throws while the rest of the
// app wires itself up is still reported.
initErrorTracking();

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <ErrorBoundary>
      <ThemeProvider>
        <QueryClientProvider client={queryClient}>
          <BrowserRouter>
            <AppUpdateProvider>
              <App />
            </AppUpdateProvider>
          </BrowserRouter>
        </QueryClientProvider>
      </ThemeProvider>
    </ErrorBoundary>
  </StrictMode>,
);
```

### `src/app.tsx`

```tsx
import { Route, Routes } from "react-router-dom";
import { UpdateBanner } from "@/components/update-banner";
import { Home } from "@/pages/home";
import { NotFound } from "@/pages/not-found";
import { ServerError } from "@/pages/server-error";

/**
 * The route table. The update banner sits above every route, and the routes
 * scroll in the column beneath it, so the banner never scrolls away. New
 * routes go here, one page per route under `src/pages`.
 */
export function App() {
  return (
    <div className="flex h-full flex-col">
      <UpdateBanner />
      <div className="min-h-0 flex-1 overflow-y-auto">
        <Routes>
          <Route
            path="/"
            element={<Home />}
          />
          <Route
            path="/500"
            element={<ServerError />}
          />
          <Route
            path="*"
            element={<NotFound />}
          />
        </Routes>
      </div>
    </div>
  );
}
```

### `src/app.test.tsx`

```tsx
import { screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { App } from "@/app";
import { renderWithProviders } from "@/test/render";

vi.mock("@/context/app-update-context", () => ({
  useAppUpdate: () => ({ needRefresh: false, update: vi.fn() }),
}));
vi.mock("@/context/theme-context", () => ({
  useTheme: () => ({
    preference: "system",
    resolved: "light",
    storageBlocked: false,
    setPreference: vi.fn(),
  }),
}));

describe("App routes", () => {
  it("renders the home page at /", () => {
    renderWithProviders(<App />);
    expect(
      screen.getByRole("heading", { name: "Hello, world." }),
    ).toBeInTheDocument();
  });

  it("renders the 500 page at /500", () => {
    renderWithProviders(<App />, { route: "/500" });
    expect(
      screen.getByRole("heading", { name: "Something went wrong" }),
    ).toBeInTheDocument();
  });

  it("renders the 404 page for anything else", () => {
    renderWithProviders(<App />, { route: "/does-not-exist" });
    expect(
      screen.getByRole("heading", { name: "Page not found" }),
    ).toBeInTheDocument();
  });
});
```

### `src/config.ts`

```ts
// App-wide constants. Product copy that appears in more than one place lives
// here; URLs come from the env files (see docs/tooling.md#environments).

export const APP_NAME = "{{PROJECT_NAME}}";

/** The marketing website, e.g. for "back to the site" links. */
export const URL_WEBSITE: string = import.meta.env.VITE_URL_WEBSITE;

/** This app's own origin, e.g. for links that leave the browser. */
export const URL_APP: string = import.meta.env.VITE_URL_APP;
```

### `src/config.test.ts`

```ts
import { describe, expect, it } from "vitest";
import { APP_NAME, URL_APP, URL_WEBSITE } from "@/config";

describe("config", () => {
  it("names the app", () => {
    expect(APP_NAME).not.toBe("");
  });

  it("reads the URLs from the env", () => {
    expect(URL_WEBSITE).toBe("https://www.example.test");
    expect(URL_APP).toBe("https://app.example.test");
  });
});
```

### `src/types/db.ts`

```ts
// Application-facing row types and a minimal Database type for the Supabase
// client. Hand-written to match `supabase/migrations`; can later be replaced by
// `supabase gen types typescript`. Add a row type here in the same change as
// the migration that creates its table.

export type Profile = {
  id: string;
  full_name: string | null;
  avatar_url: string | null;
  created_at: string;
  updated_at: string;
};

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

### `src/lib/supabase.ts`

```ts
import { createClient } from "@supabase/supabase-js";
import type { Database } from "@/types/db";

const url = import.meta.env.VITE_SUPABASE_URL;
const anonKey = import.meta.env.VITE_SUPABASE_ANON_KEY;

if (!url || !anonKey) {
  throw new Error(
    "Missing Supabase credentials. Set VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY in your .env file.",
  );
}

/** The one Supabase client. Import it from here; never create another. */
export const supabase = createClient<Database>(url, anonKey);
```

### `src/lib/supabase.test.ts`

```ts
import { afterEach, describe, expect, it, vi } from "vitest";

describe("supabase client", () => {
  afterEach(() => {
    vi.unstubAllEnvs();
    vi.resetModules();
  });

  it("creates the shared client from env", async () => {
    const { supabase } = await import("@/lib/supabase");
    expect(supabase.auth).toBeDefined();
  });

  it("throws at startup without credentials", async () => {
    vi.stubEnv("VITE_SUPABASE_URL", "");
    vi.resetModules();
    await expect(import("@/lib/supabase")).rejects.toThrow(
      "Missing Supabase credentials",
    );
  });
});
```

### `src/lib/query-client.ts`

```ts
import { QueryClient } from "@tanstack/react-query";

// Shared cache for page data. Cached results show instantly on revisit while a
// background refetch (staleTime 0) brings them up to date.
export const queryClient = new QueryClient({
  defaultOptions: {
    queries: { refetchOnWindowFocus: false },
  },
});
```

### `src/lib/query-client.test.ts`

```ts
import { describe, expect, it } from "vitest";
import { queryClient } from "@/lib/query-client";

describe("queryClient", () => {
  it("does not refetch on window focus", () => {
    expect(queryClient.getDefaultOptions().queries?.refetchOnWindowFocus).toBe(
      false,
    );
  });
});
```

### `src/lib/sentry.ts`

```ts
import * as Sentry from "@sentry/react";

const DSN = import.meta.env.VITE_SENTRY_DSN as string | undefined;

// Error tracking is keyed purely off the DSN. Each env file carries its own
// (dev and prod are separate Sentry projects), so `bun run dev` — which loads no
// env file at all — sends nothing, and every helper here is a no-op.
const isEnabled = Boolean(DSN);

let initialized = false;

// Noise we never want to see. ResizeObserver warnings are benign browser
// chatter, and the fetch failures below are what a dropped connection looks
// like from the inside — on a phone that is expected behaviour, not a bug
// worth an issue.
const IGNORED_ERRORS = [
  "ResizeObserver loop limit exceeded",
  "ResizeObserver loop completed with undelivered notifications",
  "Failed to fetch",
  "NetworkError when attempting to fetch resource",
  "Load failed",
  "AbortError",
];

// Errors thrown inside browser extensions surface as page errors but are not
// ours to fix.
const DENIED_URLS = [
  /^chrome-extension:\/\//i,
  /^moz-extension:\/\//i,
  /^safari-(web-)?extension:\/\//i,
];

// PostgREST puts filter values straight into the query string — a lookup
// reads `?name=ilike.*Acme*`, a profile read `?email=eq.a@b.com`. Left alone,
// HTTP breadcrumbs would ship names and addresses to Sentry as a side effect
// of recording that a request happened. The path alone tells us
// which table was hit, which is all a stack trace needs.
function stripQuery(url: string): string {
  const cut = url.indexOf("?");
  return cut === -1 ? url : url.slice(0, cut);
}

// Boot Sentry once. Safe to call unconditionally; a no-op without a DSN.
export function initErrorTracking(): void {
  if (!isEnabled || initialized) {
    return;
  }

  Sentry.init({
    dsn: DSN,
    environment: import.meta.env.VITE_APP_ENV,
    // No IP addresses, cookies, or request bodies. Everything Sentry learns
    // about who hit an error is set deliberately in `setSentryUser`.
    sendDefaultPii: false,
    ignoreErrors: IGNORED_ERRORS,
    denyUrls: DENIED_URLS,
    // Tracing and Session Replay are both off: replay would record whatever
    // is on screen verbatim, and there is no performance question that needs
    // tracing yet.
    tracesSampleRate: 0,
    beforeBreadcrumb: (breadcrumb) => {
      // Third-party libraries log freely and we cannot vet what ends up in
      // those strings, so console output never becomes a breadcrumb.
      if (breadcrumb.category === "console") {
        return null;
      }
      const url = breadcrumb.data?.url;
      if (typeof url === "string") {
        breadcrumb.data = { ...breadcrumb.data, url: stripQuery(url) };
      }
      return breadcrumb;
    },
  });

  initialized = true;
}

// Attach (or clear, on sign-out) the identity behind an error. Deliberately
// the Supabase user id only — no email, no name. The uuid is enough to find
// the account in Supabase when someone reports a problem, and keeping contact
// details out of a third-party store means a deletion request never has to be
// chased across two systems.
export function setSentryUser(userId: string | null): void {
  if (!initialized) {
    return;
  }
  Sentry.setUser(userId ? { id: userId } : null);
}

// Report an error we caught ourselves. `context` is attached as a named
// context block — keep it to identifiers and flags, never entity contents.
export function captureError(
  error: unknown,
  context?: Record<string, unknown>,
): void {
  if (!initialized) {
    return;
  }
  Sentry.captureException(error, context ? { contexts: { app: context } } : {});
}
```

### `src/lib/sentry.test.ts`

```ts
import * as Sentry from "@sentry/react";
import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";

vi.mock("@sentry/react", () => ({
  init: vi.fn(),
  setUser: vi.fn(),
  captureException: vi.fn(),
}));

async function load(dsn: string) {
  vi.resetModules();
  vi.stubEnv("VITE_SENTRY_DSN", dsn);
  vi.stubEnv("VITE_APP_ENV", "production");
  return import("@/lib/sentry");
}

beforeEach(() => vi.clearAllMocks());
afterEach(() => vi.unstubAllEnvs());

describe("without a DSN", () => {
  it("does nothing", async () => {
    const sentry = await load("");
    sentry.initErrorTracking();
    sentry.setSentryUser("u1");
    sentry.captureError(new Error("x"));
    expect(Sentry.init).not.toHaveBeenCalled();
    expect(Sentry.setUser).not.toHaveBeenCalled();
    expect(Sentry.captureException).not.toHaveBeenCalled();
  });
});

describe("with a DSN", () => {
  it("does nothing before init", async () => {
    const sentry = await load("https://dsn");
    sentry.setSentryUser("u1");
    sentry.captureError(new Error("x"));
    expect(Sentry.setUser).not.toHaveBeenCalled();
    expect(Sentry.captureException).not.toHaveBeenCalled();
  });

  it("initialises once, without PII, tracing or replay", async () => {
    const sentry = await load("https://dsn");
    sentry.initErrorTracking();
    sentry.initErrorTracking();
    expect(Sentry.init).toHaveBeenCalledOnce();
    const options = vi.mocked(Sentry.init).mock.calls[0][0]!;
    expect(options).toMatchObject({
      dsn: "https://dsn",
      environment: "production",
      sendDefaultPii: false,
      tracesSampleRate: 0,
    });
    expect(options.ignoreErrors).toContain("Failed to fetch");
    const denied = options.denyUrls as RegExp[];
    expect(denied.some((r) => r.test("chrome-extension://abc"))).toBe(true);
    expect(denied.some((r) => r.test("https://app.example.com"))).toBe(false);
  });

  it("drops console breadcrumbs and strips query strings", async () => {
    const sentry = await load("https://dsn");
    sentry.initErrorTracking();
    const before = vi.mocked(Sentry.init).mock.calls[0][0]!.beforeBreadcrumb!;
    expect(before({ category: "console" }, {})).toBeNull();
    expect(
      before(
        {
          category: "fetch",
          data: {
            url: "https://x/rest/clients?name=ilike.*Acme*",
            method: "GET",
          },
        },
        {},
      ),
    ).toEqual({
      category: "fetch",
      data: { url: "https://x/rest/clients", method: "GET" },
    });
    expect(
      before({ category: "fetch", data: { url: "https://x/rest/clients" } }, {})
        ?.data?.url,
    ).toBe("https://x/rest/clients");
    const noUrl = { category: "ui.click" };
    expect(before(noUrl, {})).toBe(noUrl);
  });

  it("identifies by id only and clears on sign-out", async () => {
    const sentry = await load("https://dsn");
    sentry.initErrorTracking();
    sentry.setSentryUser("u1");
    expect(Sentry.setUser).toHaveBeenCalledWith({ id: "u1" });
    sentry.setSentryUser(null);
    expect(Sentry.setUser).toHaveBeenLastCalledWith(null);
  });

  it("reports caught errors with optional context", async () => {
    const sentry = await load("https://dsn");
    sentry.initErrorTracking();
    const error = new Error("x");
    sentry.captureError(error);
    expect(Sentry.captureException).toHaveBeenCalledWith(error, {});
    sentry.captureError(error, { componentStack: "stack" });
    expect(Sentry.captureException).toHaveBeenLastCalledWith(error, {
      contexts: { app: { componentStack: "stack" } },
    });
  });
});
```

### `src/lib/theme.ts`

```ts
// Reads, writes and applies the light/dark theme. `ThemeProvider` holds the
// React state and `ThemeToggle` renders the control; this module is the logic
// behind both, and the only place that touches `<html>`.
//
// The preference is device-local (localStorage), not a profile column: it has
// to be readable before the bundle loads — see the bootstrap script in
// `index.html` — and "dark on my laptop, light on my phone" is the behaviour
// people expect anyway. Storage is wrapped everywhere because it throws
// outright in private-mode Safari and wherever site storage is blocked.

/** What the user chose. `system` means "follow the OS", the default. */
export type ThemePreference = "light" | "dark" | "system";

/** What that choice resolves to right now. */
export type ResolvedTheme = "light" | "dark";

export const THEME_STORAGE_KEY = "{{THEME_KEY}}.theme";

// Kept in step with `--color-bg` in `index.css` and with the bootstrap script
// in `index.html`. Used for the browser chrome (the mobile address bar), which
// is painted by the UA and so can't read a CSS variable.
const CHROME_COLOR: Record<ResolvedTheme, string> = {
  light: "#faf8f2",
  dark: "#17150f",
};

const DARK_QUERY = "(prefers-color-scheme: dark)";

const isPreference = (value: string | null): value is ThemePreference =>
  value === "light" || value === "dark" || value === "system";

/** The stored preference, or `system` when unset or unreadable. */
export const readTheme = (): ThemePreference => {
  try {
    const stored = window.localStorage.getItem(THEME_STORAGE_KEY);
    return isPreference(stored) ? stored : "system";
  } catch {
    return "system";
  }
};

/**
 * Persist the preference. `system` clears the key rather than storing a value,
 * so the OS is genuinely back in charge. Returns false when storage is blocked,
 * so the caller can say the choice won't survive a reload instead of pretending
 * it stuck.
 */
export const writeTheme = (preference: ThemePreference): boolean => {
  try {
    if (preference === "system") {
      window.localStorage.removeItem(THEME_STORAGE_KEY);
    } else {
      window.localStorage.setItem(THEME_STORAGE_KEY, preference);
    }
    return true;
  } catch {
    return false;
  }
};

export const resolveTheme = (preference: ThemePreference): ResolvedTheme => {
  if (preference !== "system") {
    return preference;
  }
  return window.matchMedia(DARK_QUERY).matches ? "dark" : "light";
};

/**
 * Stamp the resolved theme onto the document. The `dark` class is what the
 * `:root.dark` token block and every `dark:` utility key off; `color-scheme`
 * follows from it in CSS.
 */
export const applyTheme = (preference: ThemePreference): ResolvedTheme => {
  const resolved = resolveTheme(preference);
  document.documentElement.classList.toggle("dark", resolved === "dark");
  document
    .querySelector('meta[name="theme-color"]')
    ?.setAttribute("content", CHROME_COLOR[resolved]);
  return resolved;
};

/**
 * Follow the OS appearance while it changes. Callers are responsible for only
 * acting on it while the preference is `system`.
 */
export const watchSystemTheme = (
  onChange: (resolved: ResolvedTheme) => void,
): (() => void) => {
  const query = window.matchMedia(DARK_QUERY);
  const listener = (event: MediaQueryListEvent) => {
    onChange(event.matches ? "dark" : "light");
  };
  query.addEventListener("change", listener);
  return () => query.removeEventListener("change", listener);
};
```

### `src/lib/theme.test.ts`

```ts
import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
import {
  THEME_STORAGE_KEY,
  applyTheme,
  readTheme,
  resolveTheme,
  watchSystemTheme,
  writeTheme,
} from "@/lib/theme";

type Listener = (event: MediaQueryListEvent) => void;
let darkOs = false;
let listeners: Listener[] = [];

beforeEach(() => {
  darkOs = false;
  listeners = [];
  window.matchMedia = vi.fn(() => ({
    get matches() {
      return darkOs;
    },
    addEventListener: (_: string, l: Listener) => listeners.push(l),
    removeEventListener: (_: string, l: Listener) => {
      listeners = listeners.filter((x) => x !== l);
    },
  })) as unknown as typeof window.matchMedia;
});
afterEach(() => {
  window.localStorage.clear();
  document.head.innerHTML = "";
  document.documentElement.className = "";
  vi.restoreAllMocks();
});

describe("readTheme / writeTheme", () => {
  it("defaults to system", () => {
    expect(readTheme()).toBe("system");
  });

  it("round-trips light and dark", () => {
    expect(writeTheme("dark")).toBe(true);
    expect(readTheme()).toBe("dark");
    writeTheme("light");
    expect(readTheme()).toBe("light");
  });

  it("clears the key for system", () => {
    writeTheme("dark");
    writeTheme("system");
    expect(window.localStorage.getItem(THEME_STORAGE_KEY)).toBeNull();
  });

  it("ignores garbage in storage", () => {
    window.localStorage.setItem(THEME_STORAGE_KEY, "purple");
    expect(readTheme()).toBe("system");
  });

  it("copes with blocked storage", () => {
    vi.spyOn(Storage.prototype, "getItem").mockImplementation(() => {
      throw new Error("blocked");
    });
    vi.spyOn(Storage.prototype, "setItem").mockImplementation(() => {
      throw new Error("blocked");
    });
    expect(readTheme()).toBe("system");
    expect(writeTheme("dark")).toBe(false);
  });
});

describe("resolveTheme", () => {
  it("returns explicit choices as is", () => {
    expect(resolveTheme("light")).toBe("light");
    expect(resolveTheme("dark")).toBe("dark");
  });

  it("follows the OS for system", () => {
    expect(resolveTheme("system")).toBe("light");
    darkOs = true;
    expect(resolveTheme("system")).toBe("dark");
  });
});

describe("applyTheme", () => {
  it("toggles the dark class and the browser chrome colour", () => {
    document.head.innerHTML = '<meta name="theme-color" content="">';
    expect(applyTheme("dark")).toBe("dark");
    expect(document.documentElement.classList.contains("dark")).toBe(true);
    expect(
      document
        .querySelector('meta[name="theme-color"]')
        ?.getAttribute("content"),
    ).toBe("#17150f");
    expect(applyTheme("light")).toBe("light");
    expect(document.documentElement.classList.contains("dark")).toBe(false);
    expect(
      document
        .querySelector('meta[name="theme-color"]')
        ?.getAttribute("content"),
    ).toBe("#faf8f2");
  });

  it("works without a theme-color meta tag", () => {
    expect(() => applyTheme("dark")).not.toThrow();
  });
});

describe("watchSystemTheme", () => {
  it("reports OS changes until stopped", () => {
    const onChange = vi.fn();
    const stop = watchSystemTheme(onChange);
    listeners[0]({ matches: true } as MediaQueryListEvent);
    listeners[0]({ matches: false } as MediaQueryListEvent);
    expect(onChange.mock.calls).toEqual([["dark"], ["light"]]);
    stop();
    expect(listeners).toHaveLength(0);
  });
});
```

### `src/context/theme-context.tsx`

```tsx
import {
  createContext,
  useCallback,
  useContext,
  useEffect,
  useMemo,
  useState,
} from "react";
import type { ReactNode } from "react";
import {
  applyTheme,
  readTheme,
  resolveTheme,
  watchSystemTheme,
  writeTheme,
} from "@/lib/theme";
import type { ResolvedTheme, ThemePreference } from "@/lib/theme";

/**
 * Owns the light/dark theme for the running app. The bootstrap script in
 * `index.html` puts the right class on `<html>` before first paint; from mount
 * onwards this provider is the only thing that changes it.
 *
 * It lives at the root rather than inside the toggle because the OS-appearance
 * listener has to run whether or not the control is on screen — someone sitting
 * on the dashboard at sunset should watch the app follow their Mac.
 */
interface ThemeState {
  /** What the user chose. `system` is the default and means "follow the OS". */
  preference: ThemePreference;
  /** What that choice currently resolves to. */
  resolved: ResolvedTheme;
  /** True when the last change couldn't be persisted (storage blocked), so the
   *  theme applies to this session but won't survive a reload. */
  storageBlocked: boolean;
  setPreference: (preference: ThemePreference) => void;
}

const ThemeContext = createContext<ThemeState | undefined>(undefined);

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [preference, setPreferenceState] = useState<ThemePreference>(readTheme);
  const [resolved, setResolved] = useState<ResolvedTheme>(() =>
    resolveTheme(readTheme()),
  );
  const [storageBlocked, setStorageBlocked] = useState(false);

  const setPreference = useCallback((next: ThemePreference) => {
    setPreferenceState(next);
    setResolved(applyTheme(next));
    setStorageBlocked(!writeTheme(next));
  }, []);

  // Follow the OS for as long as no explicit choice is in force. Bound
  // unconditionally and gated on `preference` so the app starts following again
  // the moment someone picks "System" back.
  useEffect(() => {
    if (preference !== "system") {
      return;
    }
    return watchSystemTheme(() => {
      setResolved(applyTheme("system"));
    });
  }, [preference]);

  const value = useMemo<ThemeState>(
    () => ({ preference, resolved, storageBlocked, setPreference }),
    [preference, resolved, storageBlocked, setPreference],
  );

  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
}

export function useTheme(): ThemeState {
  const ctx = useContext(ThemeContext);
  if (!ctx) {
    throw new Error("useTheme must be used within a ThemeProvider");
  }
  return ctx;
}
```

### `src/context/theme-context.test.tsx`

```tsx
import { act, renderHook } from "@testing-library/react";
import type { ReactNode } from "react";
import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
import { ThemeProvider, useTheme } from "@/context/theme-context";

type Listener = (event: MediaQueryListEvent) => void;
let darkOs = false;
let listeners: Listener[] = [];

const wrapper = ({ children }: { children: ReactNode }) => (
  <ThemeProvider>{children}</ThemeProvider>
);

beforeEach(() => {
  darkOs = false;
  listeners = [];
  window.matchMedia = vi.fn(() => ({
    get matches() {
      return darkOs;
    },
    addEventListener: (_: string, l: Listener) => listeners.push(l),
    removeEventListener: (_: string, l: Listener) => {
      listeners = listeners.filter((x) => x !== l);
    },
  })) as unknown as typeof window.matchMedia;
});
afterEach(() => {
  window.localStorage.clear();
  document.documentElement.className = "";
  vi.restoreAllMocks();
});

describe("ThemeProvider", () => {
  it("starts on the stored preference", () => {
    window.localStorage.setItem("{{THEME_KEY}}.theme", "dark");
    const { result } = renderHook(() => useTheme(), { wrapper });
    expect(result.current.preference).toBe("dark");
    expect(result.current.resolved).toBe("dark");
  });

  it("defaults to following the OS", () => {
    darkOs = true;
    const { result } = renderHook(() => useTheme(), { wrapper });
    expect(result.current.preference).toBe("system");
    expect(result.current.resolved).toBe("dark");
  });

  it("applies and persists an explicit choice", () => {
    const { result } = renderHook(() => useTheme(), { wrapper });
    act(() => result.current.setPreference("dark"));
    expect(result.current.resolved).toBe("dark");
    expect(document.documentElement.classList.contains("dark")).toBe(true);
    expect(window.localStorage.getItem("{{THEME_KEY}}.theme")).toBe("dark");
    expect(result.current.storageBlocked).toBe(false);
  });

  it("flags blocked storage", () => {
    vi.spyOn(Storage.prototype, "setItem").mockImplementation(() => {
      throw new Error("blocked");
    });
    const { result } = renderHook(() => useTheme(), { wrapper });
    act(() => result.current.setPreference("light"));
    expect(result.current.storageBlocked).toBe(true);
  });

  it("follows the OS only while on system", () => {
    const { result } = renderHook(() => useTheme(), { wrapper });
    expect(listeners).toHaveLength(1);
    darkOs = true;
    act(() => listeners[0]({ matches: true } as MediaQueryListEvent));
    expect(result.current.resolved).toBe("dark");

    act(() => result.current.setPreference("light"));
    expect(listeners).toHaveLength(0);
    expect(result.current.resolved).toBe("light");

    act(() => result.current.setPreference("system"));
    expect(listeners).toHaveLength(1);
  });

  it("throws outside the provider", () => {
    vi.spyOn(console, "error").mockImplementation(() => undefined);
    expect(() => renderHook(() => useTheme())).toThrow(
      "useTheme must be used within a ThemeProvider",
    );
  });
});
```

### `src/context/app-update-context.tsx`

```tsx
import { createContext, useContext, useEffect, useMemo, useState } from "react";
import type { ReactNode } from "react";

interface AppUpdateState {
  /** True once a deploy newer than the running bundle is live. */
  needRefresh: boolean;
  /** Reload onto the new version. */
  update: () => void;
}

/** How often an open tab checks for a new deploy, besides on refocus. */
export const UPDATE_CHECK_INTERVAL_MS = 5 * 60 * 1000;

const AppUpdateContext = createContext<AppUpdateState | undefined>(undefined);

/** Whether /version.json names a build other than the one running. */
async function newerVersionLive(): Promise<boolean> {
  const response = await fetch("/version.json", { cache: "no-store" });
  if (!response.ok) {
    return false;
  }
  const body = (await response.json()) as { version?: unknown };
  return typeof body.version === "string" && body.version !== __APP_VERSION__;
}

/**
 * Watches for a new deploy and shares whether one is live. The build writes
 * its id into the bundle and into /version.json; a tab compares the two when
 * it regains focus and every few minutes. Nothing reloads until the user
 * accepts, so an open session never swaps mid-edit. Production only: the dev
 * server has no version file.
 */
export function AppUpdateProvider({ children }: { children: ReactNode }) {
  const [needRefresh, setNeedRefresh] = useState(false);

  useEffect(() => {
    if (!import.meta.env.PROD || needRefresh) {
      return;
    }
    const check = () => {
      newerVersionLive().then(setNeedRefresh, () => {
        // Offline or a flaky network: there is nothing to show, and the next
        // focus or tick checks again.
      });
    };
    const onVisible = () => {
      if (document.visibilityState === "visible") {
        check();
      }
    };
    check();
    const timer = window.setInterval(check, UPDATE_CHECK_INTERVAL_MS);
    document.addEventListener("visibilitychange", onVisible);
    return () => {
      window.clearInterval(timer);
      document.removeEventListener("visibilitychange", onVisible);
    };
  }, [needRefresh]);

  const value = useMemo<AppUpdateState>(
    () => ({
      needRefresh,
      update: () => window.location.reload(),
    }),
    [needRefresh],
  );

  return (
    <AppUpdateContext.Provider value={value}>
      {children}
    </AppUpdateContext.Provider>
  );
}

export function useAppUpdate(): AppUpdateState {
  const ctx = useContext(AppUpdateContext);
  if (!ctx) {
    throw new Error("useAppUpdate must be used within an AppUpdateProvider");
  }
  return ctx;
}
```

### `src/context/app-update-context.test.tsx`

```tsx
import { act, renderHook, waitFor } from "@testing-library/react";
import type { ReactNode } from "react";
import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
import {
  AppUpdateProvider,
  UPDATE_CHECK_INTERVAL_MS,
  useAppUpdate,
} from "@/context/app-update-context";

const wrapper = ({ children }: { children: ReactNode }) => (
  <AppUpdateProvider>{children}</AppUpdateProvider>
);

const fetchMock = vi.fn();

function serves(body: unknown, ok = true) {
  fetchMock.mockResolvedValue({ ok, json: () => Promise.resolve(body) });
}

beforeEach(() => {
  vi.stubEnv("PROD", true);
  vi.stubGlobal("fetch", fetchMock);
  fetchMock.mockReset();
});

afterEach(() => {
  vi.unstubAllEnvs();
  vi.unstubAllGlobals();
  vi.useRealTimers();
});

describe("AppUpdateProvider", () => {
  it("flags a newer deploy", async () => {
    serves({ version: "newer" });
    const { result } = renderHook(() => useAppUpdate(), { wrapper });
    await waitFor(() => expect(result.current.needRefresh).toBe(true));
    expect(fetchMock).toHaveBeenCalledWith("/version.json", {
      cache: "no-store",
    });
  });

  it("stays quiet on the same build", async () => {
    serves({ version: __APP_VERSION__ });
    const { result } = renderHook(() => useAppUpdate(), { wrapper });
    await waitFor(() => expect(fetchMock).toHaveBeenCalled());
    expect(result.current.needRefresh).toBe(false);
  });

  it("ignores a missing or malformed version file", async () => {
    serves({}, false);
    const first = renderHook(() => useAppUpdate(), { wrapper });
    await waitFor(() => expect(fetchMock).toHaveBeenCalled());
    expect(first.result.current.needRefresh).toBe(false);

    serves({ version: 3 });
    const second = renderHook(() => useAppUpdate(), { wrapper });
    await waitFor(() => expect(fetchMock).toHaveBeenCalledTimes(2));
    expect(second.result.current.needRefresh).toBe(false);
  });

  it("survives a failed request", async () => {
    fetchMock.mockRejectedValue(new Error("offline"));
    const { result } = renderHook(() => useAppUpdate(), { wrapper });
    await waitFor(() => expect(fetchMock).toHaveBeenCalled());
    expect(result.current.needRefresh).toBe(false);
  });

  it("checks again on refocus and on a timer", async () => {
    vi.useFakeTimers();
    serves({ version: __APP_VERSION__ });
    renderHook(() => useAppUpdate(), { wrapper });
    expect(fetchMock).toHaveBeenCalledTimes(1);

    Object.defineProperty(document, "visibilityState", {
      configurable: true,
      value: "hidden",
    });
    act(() => {
      document.dispatchEvent(new Event("visibilitychange"));
    });
    expect(fetchMock).toHaveBeenCalledTimes(1);

    Object.defineProperty(document, "visibilityState", {
      configurable: true,
      value: "visible",
    });
    act(() => {
      document.dispatchEvent(new Event("visibilitychange"));
    });
    expect(fetchMock).toHaveBeenCalledTimes(2);

    act(() => {
      vi.advanceTimersByTime(UPDATE_CHECK_INTERVAL_MS);
    });
    expect(fetchMock).toHaveBeenCalledTimes(3);
  });

  it("does not check outside production", () => {
    vi.stubEnv("PROD", false);
    renderHook(() => useAppUpdate(), { wrapper });
    expect(fetchMock).not.toHaveBeenCalled();
  });

  it("reloads on update", () => {
    vi.stubEnv("PROD", false);
    // jsdom can't navigate, and its location can't be replaced; it reports
    // the reload as unimplemented, which is the call this test needs.
    vi.spyOn(console, "error").mockImplementation(() => undefined);
    const { result } = renderHook(() => useAppUpdate(), { wrapper });
    expect(() => act(() => result.current.update())).not.toThrow();
  });

  it("throws outside the provider", () => {
    vi.spyOn(console, "error").mockImplementation(() => undefined);
    expect(() => renderHook(() => useAppUpdate())).toThrow(
      "useAppUpdate must be used within an AppUpdateProvider",
    );
  });
});
```

### `src/components/ui.tsx`

```tsx
import type { ButtonHTMLAttributes } from "react";

/* Shared UI primitives. Each one is small, styled only with the design tokens
   (see docs/theming.md), and used everywhere that control appears, so the app
   has one button rather than a dozen near-copies. */

export type ButtonVariant = "primary" | "secondary";

const BUTTON_BASE =
  "inline-flex items-center justify-center gap-2 rounded-xl px-4 py-2 text-sm font-semibold transition disabled:cursor-not-allowed disabled:opacity-60";

const BUTTON_VARIANTS: Record<ButtonVariant, string> = {
  primary: "bg-accent text-accent-fg shadow-xs hover:bg-accent-dark",
  secondary: "border border-line bg-card text-text shadow-xs hover:bg-surface",
};

/**
 * The button classes on their own, for a link that should look like a button.
 * A `<button>` inside an `<a>` is invalid HTML, so links take the classes
 * rather than wrapping a `Button`.
 */
export function buttonClasses({
  variant = "primary",
  className = "",
}: { variant?: ButtonVariant; className?: string } = {}): string {
  return `${BUTTON_BASE} ${BUTTON_VARIANTS[variant]} ${className}`.trim();
}

export function Button({
  variant = "primary",
  className = "",
  type = "button",
  ...props
}: ButtonHTMLAttributes<HTMLButtonElement> & { variant?: ButtonVariant }) {
  return (
    <button
      type={type}
      className={buttonClasses({ variant, className })}
      {...props}
    />
  );
}
```

### `src/components/ui.test.tsx`

```tsx
import { fireEvent, render, screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { Button, buttonClasses } from "@/components/ui";

describe("buttonClasses", () => {
  it("defaults to the primary variant", () => {
    expect(buttonClasses()).toContain("bg-accent");
  });

  it("applies the variant and extra classes", () => {
    const classes = buttonClasses({ variant: "secondary", className: "mt-6" });
    expect(classes).toContain("bg-card");
    expect(classes).toContain("mt-6");
  });
});

describe("Button", () => {
  it("is a plain button by default, so it never submits a form by accident", () => {
    const onClick = vi.fn();
    render(<Button onClick={onClick}>Save</Button>);
    const button = screen.getByRole("button", { name: "Save" });
    expect(button.getAttribute("type")).toBe("button");
    fireEvent.click(button);
    expect(onClick).toHaveBeenCalledOnce();
  });

  it("passes the type and variant through", () => {
    render(
      <Button
        type="submit"
        variant="secondary"
      >
        Send
      </Button>,
    );
    const button = screen.getByRole("button", { name: "Send" });
    expect(button.getAttribute("type")).toBe("submit");
    expect(button.className).toContain("bg-card");
  });
});
```

### `src/components/wordmark.tsx`

```tsx
import { APP_NAME } from "@/config";

/** The product name as a logotype, in the display face with an accent dot. */
export function Wordmark({ className = "" }: { className?: string }) {
  return (
    <span
      className={`font-display font-black tracking-tight text-text select-none ${className}`}
    >
      {APP_NAME}
      <span className="text-accent">.</span>
    </span>
  );
}
```

### `src/components/wordmark.test.tsx`

```tsx
import { render } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { Wordmark } from "@/components/wordmark";
import { APP_NAME } from "@/config";

describe("Wordmark", () => {
  it("renders the app name with extra classes", () => {
    const { container } = render(<Wordmark className="text-2xl" />);
    expect(container.textContent).toBe(`${APP_NAME}.`);
    expect(container.firstElementChild?.className).toContain("text-2xl");
  });

  it("renders without extra classes", () => {
    const { container } = render(<Wordmark />);
    expect(container.firstElementChild?.className).toContain("font-display");
  });
});
```

### `src/components/page-title.tsx`

```tsx
import { APP_NAME } from "@/config";

/**
 * Sets the document title for the current page. Relies on React 19's built-in
 * hoisting of `<title>` into `<head>`, so no head-management library is
 * needed. Titles are suffixed with the app name for a consistent format, e.g.
 * "Settings · {{PROJECT_NAME}}".
 */
export function PageTitle({ title }: { title?: string }) {
  return <title>{title ? `${title} · ${APP_NAME}` : APP_NAME}</title>;
}
```

### `src/components/page-title.test.tsx`

```tsx
import { render } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { PageTitle } from "@/components/page-title";
import { APP_NAME } from "@/config";

describe("PageTitle", () => {
  it("suffixes the page title with the app name", () => {
    render(<PageTitle title="Settings" />);
    expect(document.title).toBe(`Settings · ${APP_NAME}`);
  });

  it("uses the app name alone without a title", () => {
    render(<PageTitle />);
    expect(document.title).toBe(APP_NAME);
  });
});
```

### `src/components/theme-toggle.tsx`

```tsx
import { IconDeviceDesktop, IconMoon, IconSun } from "@tabler/icons-react";
import type { Icon } from "@tabler/icons-react";
import { useTheme } from "@/context/theme-context";
import type { ThemePreference } from "@/lib/theme";

const OPTIONS: { value: ThemePreference; label: string; icon: Icon }[] = [
  { value: "light", label: "Light", icon: IconSun },
  { value: "dark", label: "Dark", icon: IconMoon },
  { value: "system", label: "System", icon: IconDeviceDesktop },
];

/** Shown when the choice couldn't be persisted, so nobody is told a setting
 *  stuck when it will be gone on the next load. */
function StorageBlockedNote() {
  return (
    <p
      role="status"
      aria-live="polite"
      className="mt-2 text-xs leading-5 text-danger"
    >
      We couldn&apos;t save your choice — your browser is blocking site storage,
      so this resets when you reload.
    </p>
  );
}

/**
 * Three-way appearance control — light / dark / system. Renders the *choice*,
 * not the resolved theme, so "System" stays lit while it is what's in force
 * rather than silently reading as whichever half the OS happens to be on.
 *
 * A radio group rather than a switch: three states, exactly one active.
 */
export function ThemeToggle() {
  const { preference, storageBlocked, setPreference } = useTheme();

  return (
    <div>
      <div
        role="radiogroup"
        aria-label="Appearance"
        className="inline-flex w-full gap-1 rounded-xl border border-line bg-surface p-1 sm:w-auto"
      >
        {OPTIONS.map((option) => {
          const selected = preference === option.value;
          return (
            <button
              key={option.value}
              type="button"
              role="radio"
              aria-checked={selected}
              onClick={() => setPreference(option.value)}
              className={`flex flex-1 items-center justify-center gap-1.5 rounded-lg px-3 py-1.5 text-xs font-medium transition sm:flex-none ${
                selected
                  ? "bg-card text-text shadow-xs"
                  : "text-muted hover:text-text"
              }`}
            >
              <option.icon
                size={15}
                stroke={1.9}
              />
              {option.label}
            </button>
          );
        })}
      </div>
      {storageBlocked ? <StorageBlockedNote /> : null}
    </div>
  );
}
```

### `src/components/theme-toggle.test.tsx`

```tsx
import { fireEvent, render, screen } from "@testing-library/react";
import { beforeEach, describe, expect, it, vi } from "vitest";
import { ThemeToggle } from "@/components/theme-toggle";
import { useTheme } from "@/context/theme-context";

vi.mock("@/context/theme-context", () => ({ useTheme: vi.fn() }));
const setPreference = vi.fn();

const theme = (
  preference: "light" | "dark" | "system",
  storageBlocked = false,
) =>
  vi.mocked(useTheme).mockReturnValue({
    preference,
    resolved: "light",
    storageBlocked,
    setPreference,
  });

beforeEach(() => vi.clearAllMocks());

describe("ThemeToggle", () => {
  it("marks the chosen preference, not the resolved one", () => {
    theme("system");
    render(<ThemeToggle />);
    expect(
      screen
        .getByRole("radio", { name: "System" })
        .getAttribute("aria-checked"),
    ).toBe("true");
    expect(
      screen.getByRole("radio", { name: "Light" }).getAttribute("aria-checked"),
    ).toBe("false");
  });

  it("changes the preference", () => {
    theme("light");
    render(<ThemeToggle />);
    fireEvent.click(screen.getByRole("radio", { name: "Dark" }));
    expect(setPreference).toHaveBeenCalledWith("dark");
  });

  it("warns when storage is blocked", () => {
    theme("light", true);
    render(<ThemeToggle />);
    expect(screen.getByRole("status").textContent).toContain(
      "couldn't save your choice",
    );
  });

  it("says nothing otherwise", () => {
    theme("light");
    render(<ThemeToggle />);
    expect(screen.queryByRole("status")).toBeNull();
  });
});
```

### `src/components/update-banner.tsx`

```tsx
import { APP_NAME } from "@/config";
import { useAppUpdate } from "@/context/app-update-context";

/**
 * Mandatory "new version available" strip, rendered above every route. It has
 * no dismiss: a new deploy is a required update, so it stays until the user
 * updates.
 */
export function UpdateBanner() {
  const { needRefresh, update } = useAppUpdate();
  if (!needRefresh) {
    return null;
  }

  return (
    <div
      role="status"
      className="relative z-30 bg-accent text-accent-fg"
    >
      <div className="mx-auto flex w-full max-w-[1280px] items-center justify-center gap-3 px-6 py-2 text-sm sm:px-8">
        <p className="font-medium">A new version of {APP_NAME} is ready.</p>
        <button
          type="button"
          onClick={update}
          className="shrink-0 rounded-md bg-accent-fg px-3 py-1 text-xs font-semibold text-accent shadow-xs transition hover:opacity-90"
        >
          Update now
        </button>
      </div>
    </div>
  );
}
```

### `src/components/update-banner.test.tsx`

```tsx
import { fireEvent, render, screen } from "@testing-library/react";
import { beforeEach, describe, expect, it, vi } from "vitest";
import { UpdateBanner } from "@/components/update-banner";
import { useAppUpdate } from "@/context/app-update-context";

vi.mock("@/context/app-update-context", () => ({ useAppUpdate: vi.fn() }));
const update = vi.fn();

beforeEach(() => vi.clearAllMocks());

describe("UpdateBanner", () => {
  it("is hidden until a new version is waiting", () => {
    vi.mocked(useAppUpdate).mockReturnValue({ needRefresh: false, update });
    const { container } = render(<UpdateBanner />);
    expect(container.firstChild).toBeNull();
  });

  it("offers a mandatory update", () => {
    vi.mocked(useAppUpdate).mockReturnValue({ needRefresh: true, update });
    render(<UpdateBanner />);
    expect(screen.getByRole("status").textContent).toContain(
      "A new version of {{PROJECT_NAME}} is ready.",
    );
    fireEvent.click(screen.getByRole("button", { name: "Update now" }));
    expect(update).toHaveBeenCalledOnce();
    expect(screen.queryByRole("button", { name: /dismiss|close/i })).toBeNull();
  });
});
```

### `src/components/error-boundary.tsx`

```tsx
import { Component, type ErrorInfo, type ReactNode } from "react";
import { captureError } from "@/lib/sentry";
import { ServerError } from "@/pages/server-error";

type Props = { children: ReactNode };
type State = { error: Error | null };

/**
 * A top-level boundary that catches render-time errors anywhere in the tree
 * and shows the 500 page instead of a blank white screen. It sits outside the
 * router (see main.tsx), so its fallback must not use router hooks or `Link`.
 */
export class ErrorBoundary extends Component<Props, State> {
  state: State = { error: null };

  static getDerivedStateFromError(error: Error): State {
    return { error };
  }

  // React swallows the error once a boundary handles it, so this is the only
  // chance to report it. The component stack is what makes these traces
  // readable — it names the subtree that blew up, not just the throw site.
  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    captureError(error, { componentStack: errorInfo.componentStack });
  }

  render() {
    if (!this.state.error) {
      return this.props.children;
    }
    return <ServerError />;
  }
}
```

### `src/components/error-boundary.test.tsx`

```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { ErrorBoundary } from "@/components/error-boundary";
import { captureError } from "@/lib/sentry";

vi.mock("@/lib/sentry", () => ({ captureError: vi.fn() }));

function Boom(): never {
  throw new Error("boom");
}

describe("ErrorBoundary", () => {
  it("renders its children when nothing throws", () => {
    render(
      <ErrorBoundary>
        <p>All good</p>
      </ErrorBoundary>,
    );
    expect(screen.getByText("All good")).toBeInTheDocument();
  });

  it("shows the 500 page and reports the error when a child throws", () => {
    vi.spyOn(console, "error").mockImplementation(() => undefined);
    render(
      <ErrorBoundary>
        <Boom />
      </ErrorBoundary>,
    );
    expect(
      screen.getByRole("heading", { name: "Something went wrong" }),
    ).toBeInTheDocument();
    expect(captureError).toHaveBeenCalledWith(
      expect.objectContaining({ message: "boom" }),
      expect.objectContaining({ componentStack: expect.any(String) }),
    );
  });
});
```

### `src/pages/home.tsx`

```tsx
import { PageTitle } from "@/components/page-title";
import { ThemeToggle } from "@/components/theme-toggle";
import { Wordmark } from "@/components/wordmark";

export function Home() {
  return (
    <main className="flex min-h-full flex-col items-center justify-center bg-bg px-4 py-10 text-center">
      <PageTitle />
      <Wordmark className="text-2xl" />
      <h1 className="mt-8 font-display text-4xl font-black tracking-tight text-text">
        Hello, world.
      </h1>
      <p className="mt-2 max-w-sm text-sm text-muted">
        The skeleton is running. Build the first feature from here.
      </p>
      <div className="mt-8">
        <ThemeToggle />
      </div>
    </main>
  );
}
```

### `src/pages/home.test.tsx`

```tsx
import { screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { Home } from "@/pages/home";
import { APP_NAME } from "@/config";
import { renderWithProviders } from "@/test/render";

vi.mock("@/context/theme-context", () => ({
  useTheme: () => ({
    preference: "system",
    resolved: "light",
    storageBlocked: false,
    setPreference: vi.fn(),
  }),
}));

describe("Home", () => {
  it("says hello and offers the theme control", () => {
    renderWithProviders(<Home />);
    expect(
      screen.getByRole("heading", { name: "Hello, world." }),
    ).toBeInTheDocument();
    expect(screen.getByRole("radiogroup", { name: "Appearance" })).toBeTruthy();
    expect(document.title).toBe(APP_NAME);
  });
});
```

### `src/pages/not-found.tsx`

```tsx
import { Link } from "react-router-dom";
import { PageTitle } from "@/components/page-title";
import { Wordmark } from "@/components/wordmark";
import { buttonClasses } from "@/components/ui";

export function NotFound() {
  return (
    <main className="flex min-h-full flex-col items-center justify-center bg-bg px-4 py-10 text-center">
      <PageTitle title="Page not found" />
      <Link
        to="/"
        className="mb-8 flex items-center"
      >
        <Wordmark className="text-2xl" />
      </Link>
      <p className="font-display text-6xl font-black tracking-tight text-text">
        404
      </p>
      <h1 className="mt-4 font-display text-2xl font-black tracking-tight text-text">
        Page not found
      </h1>
      <p className="mt-1 max-w-sm text-sm text-muted">
        The page you&apos;re looking for doesn&apos;t exist or may have moved.
      </p>
      <Link
        to="/"
        className={buttonClasses({ className: "mt-6" })}
      >
        Back to home
      </Link>
    </main>
  );
}
```

### `src/pages/not-found.test.tsx`

```tsx
import { screen } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { NotFound } from "@/pages/not-found";
import { renderWithProviders } from "@/test/render";

describe("NotFound", () => {
  it("explains the page is missing and links home", () => {
    renderWithProviders(<NotFound />, { route: "/nowhere" });
    expect(
      screen.getByRole("heading", { name: "Page not found" }),
    ).toBeInTheDocument();
    expect(
      screen.getByRole("link", { name: "Back to home" }).getAttribute("href"),
    ).toBe("/");
  });
});
```

### `src/pages/server-error.tsx`

```tsx
import { PageTitle } from "@/components/page-title";
import { Wordmark } from "@/components/wordmark";
import { buttonClasses } from "@/components/ui";

/**
 * The 500 page, also the error boundary's fallback. The boundary sits outside
 * the router, so this page uses plain `<a href="/">` links, never `Link` or a
 * router hook. A full page load is also what clears the boundary's error.
 */
export function ServerError() {
  return (
    <main className="flex min-h-full flex-col items-center justify-center bg-bg px-4 py-10 text-center">
      <PageTitle title="Something went wrong" />
      <a
        href="/"
        className="mb-8 flex items-center"
      >
        <Wordmark className="text-2xl" />
      </a>
      <p className="font-display text-6xl font-black tracking-tight text-text">
        500
      </p>
      <h1 className="mt-4 font-display text-2xl font-black tracking-tight text-text">
        Something went wrong
      </h1>
      <p className="mt-1 max-w-sm text-sm text-muted">
        An unexpected error occurred. Try reloading the app — if the problem
        keeps happening, please get in touch.
      </p>
      <a
        href="/"
        className={buttonClasses({ className: "mt-6" })}
      >
        Reload app
      </a>
    </main>
  );
}
```

### `src/pages/server-error.test.tsx`

```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { ServerError } from "@/pages/server-error";

describe("ServerError", () => {
  it("renders without a router and reloads through a plain link", () => {
    render(<ServerError />);
    expect(
      screen.getByRole("heading", { name: "Something went wrong" }),
    ).toBeInTheDocument();
    expect(
      screen.getByRole("link", { name: "Reload app" }).getAttribute("href"),
    ).toBe("/");
  });
});
```

### `src/test/setup.ts`

```ts
import "@testing-library/jest-dom/vitest";
import { cleanup } from "@testing-library/react";
import { afterEach, vi } from "vitest";

// jsdom has no layout engine, so it never implemented scrolling into view.
if (typeof Element !== "undefined") {
  Element.prototype.scrollIntoView = vi.fn();
}

// RTL only unmounts between tests on its own when test globals are enabled.
afterEach(() => {
  cleanup();
});
```

### `src/test/render.tsx`

```tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { render, type RenderOptions } from "@testing-library/react";
import type { ReactElement, ReactNode } from "react";
import { MemoryRouter } from "react-router-dom";

/** Renders inside a router and a fresh, non-retrying query client. */
export function renderWithProviders(
  ui: ReactElement,
  { route = "/", ...options }: RenderOptions & { route?: string } = {},
) {
  const client = new QueryClient({
    defaultOptions: { queries: { retry: false, gcTime: 0 } },
  });
  function Wrapper({ children }: { children: ReactNode }) {
    return (
      <QueryClientProvider client={client}>
        <MemoryRouter initialEntries={[route]}>{children}</MemoryRouter>
      </QueryClientProvider>
    );
  }
  return { client, ...render(ui, { wrapper: Wrapper, ...options }) };
}
```

### `src/test/supabase-mock.ts`

```ts
import { vi } from "vitest";

/** The loose shape of a Supabase reply, so tests can queue any `{ data, error }`. */
export type Reply = Record<string, unknown>;

export type QueryResult = {
  data?: unknown;
  error?: unknown;
  count?: number | null;
};

/**
 * A stand-in for a PostgREST query builder. Every builder method returns the
 * same chain, and awaiting the chain resolves to `result`, so any query shape
 * (`.select().eq().order()`, `.single()`, `.maybeSingle()`) works. The builder
 * methods are `vi.fn`s, so tests assert on what was called.
 */
export function queryChain(result: QueryResult = { data: null, error: null }) {
  const methods = new Map<string, ReturnType<typeof vi.fn>>();
  const chain: Record<string, unknown> = new Proxy(
    {},
    {
      get(_target, prop: string) {
        if (prop === "then") {
          return (resolve: (value: QueryResult) => unknown) =>
            Promise.resolve({ data: null, error: null, ...result }).then(
              resolve,
            );
        }
        let fn = methods.get(prop);
        if (!fn) {
          fn = vi.fn(() => chain);
          methods.set(prop, fn);
        }
        return fn;
      },
    },
  );
  return chain as Record<string, ReturnType<typeof vi.fn>> &
    PromiseLike<QueryResult>;
}

/** A mocked `supabase` client. Queue per-table results with `from.mockReturnValueOnce(queryChain(...))`. */
export function createSupabaseMock() {
  return {
    from: vi.fn(() => queryChain()),
    rpc: vi.fn((): Promise<Reply> =>
      Promise.resolve({ data: null, error: null }),
    ),
    functions: {
      invoke: vi.fn((): Promise<Reply> =>
        Promise.resolve({ data: null, error: null }),
      ),
    },
    storage: { from: vi.fn() },
    auth: {
      getUser: vi.fn((): Promise<Reply> =>
        Promise.resolve({ data: { user: { id: "user-1" } }, error: null }),
      ),
      getSession: vi.fn((): Promise<Reply> =>
        Promise.resolve({ data: { session: null }, error: null }),
      ),
      onAuthStateChange: vi.fn(() => ({
        data: { subscription: { unsubscribe: vi.fn() } },
      })),
      signInWithPassword: vi.fn(),
      signInWithPasskey: vi.fn(),
      updateUser: vi.fn((): Promise<Reply> =>
        Promise.resolve({ data: {}, error: null }),
      ),
      resetPasswordForEmail: vi.fn((): Promise<Reply> =>
        Promise.resolve({ data: {}, error: null }),
      ),
      resend: vi.fn((): Promise<Reply> =>
        Promise.resolve({ data: {}, error: null }),
      ),
      signUp: vi.fn(),
      signOut: vi.fn((): Promise<Reply> => Promise.resolve({ error: null })),
    },
    channel: vi.fn(),
    removeChannel: vi.fn(),
  };
}
```

### `supabase/config.toml`

Write exactly this file; do not run `supabase init`. Everything not listed stays at the CLI default.

**Per-function JWT rule (important):** every function is declared here with `verify_jwt = false`, because platform JWT verification rejects the browser's CORS preflight (OPTIONS carries no Authorization header). Each function enforces auth itself: `userFromRequest()` (401 without a user), a shared secret header for cron, or a signature for webhooks. Record the decision in a comment above each `[functions.<name>]` block.

```toml
project_id = "{{PROJECT_SLUG}}"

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

# health is a public liveness check: it needs no caller identity, so platform
# JWT verification is off.
[functions.health]
verify_jwt = false
```

### `supabase/.gitignore`

```gitignore
# Supabase
.branches
.temp

# dotenvx
.env.keys
.env.local
.env.*.local
```

### `supabase/migrations/<timestamp>_init.sql`

Name it with the current UTC time, e.g. `20260101120000_init.sql` (`YYYYMMDDHHMMSS`). It sets up the `updated_at` helper, a `profiles` table created on sign-up, and **RLS in the same migration**. `src/types/db.ts` mirrors this table.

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

### `supabase/seed.sql`

Development database only. The guard refuses to run on anything not marked as dev. The user marks the dev database once (never prod):

```sql
comment on database postgres is '{{PROJECT_SLUG}}-environment:development';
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
--   comment on database postgres is '{{PROJECT_SLUG}}-environment:development';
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
  ) <> '{{PROJECT_SLUG}}-environment:development' then
    raise exception 'seed.sql is for the development database only (mark it with: comment on database postgres is ''{{PROJECT_SLUG}}-environment:development'')';
  end if;
end $$;
```

### `supabase/scripts/deploy-migrations.sh`

By-hand fallback when Supabase's GitHub integration fails. Make it executable (section 5).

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

### `supabase/scripts/deploy-functions.sh`

Make it executable (section 5).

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

### `supabase/functions/deno.json`

```json
{
  "imports": {
    "@supabase/supabase-js": "npm:@supabase/supabase-js@^2"
  }
}
```

### `supabase/functions/_shared/cors.ts`

```ts
// Shared CORS headers for browser-invoked functions. The app calls these via
// `supabase.functions.invoke(...)` from the SPA, so preflight must be allowed.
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

### `supabase/functions/_shared/supabase.ts`

```ts
// Supabase clients for edge functions.
// - `adminClient()` uses the service_role key and bypasses RLS. Never expose
//   the service_role key to the browser.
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

### `supabase/functions/_shared/sentry.ts`

Reports from production only. With an empty `{{SENTRY_DSN_PROD}}` every helper only logs.

```ts
// Sentry error reporting for edge functions.
//
// Reports only from the production project: the DSN is fixed here (it is a
// public value, the same one the app's production build ships) and used when
// SUPABASE_URL is prod's. Everywhere else every helper only logs, so the dev
// project and local `supabase functions serve` runs send nothing. Events carry
// `environment: 'edge-functions'` so they read apart from the app's events
// (which use VITE_APP_ENV), plus a `function` tag naming the function that
// raised them.
//
// Same PII stance as the app (src/lib/sentry.ts): no request bodies, IPs or
// headers, identifiers only in context, and no tracing.
import * as Sentry from 'npm:@sentry/deno@^10'

// Supabase Edge Runtime global for keeping the worker alive to finish
// background work after the response has been returned. Absent when running
// outside that runtime (e.g. a local `deno` invocation).
declare const EdgeRuntime:
  | { waitUntil(promise: Promise<unknown>): void }
  | undefined

const PROD_SUPABASE_URL = '{{PROD_SUPABASE_URL}}'
const PROD_SENTRY_DSN = '{{SENTRY_DSN_PROD}}'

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

### `supabase/functions/health/index.ts`

A public liveness check that shows the shape every function follows.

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

### `supabase/functions/README.md`

````markdown
# Edge functions

Deno functions that run on Supabase. The app invokes them with
`supabase.functions.invoke('<name>')`; anything needing the service-role key or
a third-party secret (payments, email, cron, cross-user work) lives here, never
in the browser bundle.

Deno code, outside the app's ESLint, Prettier and `tsc`: single quotes, no
semicolons.

## Functions

| Function | JWT | Purpose               |
| -------- | --- | --------------------- |
| `health` | no  | Public liveness check |

## Adding a function

1. Create `supabase/functions/<name>/index.ts`, wrapped in `withSentry`.
2. Add a `[functions.<name>]` block to `supabase/config.toml` with
   `verify_jwt = false` and a comment saying how the function authenticates
   (user JWT via `userFromRequest()`, a shared secret header, or a webhook
   signature). Platform JWT verification rejects the browser's CORS preflight
   (OPTIONS carries no Authorization header), so every function checks the
   caller itself and returns 401 without a valid one.
3. List it in the table above.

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
supabase/scripts/deploy-functions.sh
```
````

### `CLAUDE.md`

```markdown
# CLAUDE.md

Go through these rules before every session:

## Stack

1. This is the {{PROJECT_NAME}} web app: a client-only **React 19** SPA built with **Vite**, styled with **Tailwind CSS v4**, talking directly to **Supabase** (Postgres + Auth + Storage + Deno edge functions), deployed on **Vercel**.
2. Routing is React Router 7, server state TanStack Query 5, errors Sentry. Use these before reaching for a new library, and propose any new dependency first.

## Code Style

1. TypeScript is strict; no any unless justified with a comment. Prefer explicit types on exported functions and component props.
2. Use named exports; avoid default exports except where a framework requires them.
3. One component per file; colocate component-specific hooks and helpers with it.
4. Instantiate the Supabase client once in a shared module (`src/lib/supabase.ts`); never create clients ad hoc inside components.
5. Handle errors explicitly; no silent catches. Surface failures to the caller or the UI rather than swallowing them.
6. Beyond linter rules: no dead code, no commented-out blocks left behind, no console logs in committed code.
7. Style against the design tokens in `src/index.css` (`bg-bg`, `text-muted`, `bg-accent`…), never literal colours; reach for `dark:` only when one token can't cover both themes. See `docs/theming.md`.
8. ALWAYS honor ESLINT and Prettier configurations
9. Use kebab-case for filenames (for example, `error-boundary.tsx`); preserve extensions and `.test` suffixes.

## Architecture

1. Read `docs/architecture.md` before structural work; keep it current when you add or move things.
2. Respect the existing structure: pages, components, contexts, Supabase queries and helpers, shared types, and edge functions each live in their designated place. Do not scatter files.
3. If a task implies a new top-level area, propose the location first rather than inventing one.

## Database & migrations

1. Schema changes go through Supabase migrations; do not mutate schema ad hoc.
2. NEVER run destructive SQL (drop, truncate, delete without a where) without explicit approval.
3. Every new table and storage path ships with matching RLS/security rules in the same change. Owner-scoped access (`owner_id == auth.uid()`) is the default; no table is left open.
4. Add the row type to `src/types/db.ts` in the same change as the migration that creates the table.

## Scope

1. Do only what's asked. Do not perform out-of-scope refactors; propose them instead.
2. If a task implies broader changes, flag it and wait rather than expanding the work unprompted.
3. State a better approach once if you see one, then do what was asked.

## Tooling

1. Respect the Husky hooks (`.husky/`); never bypass with `--no-verify` unless asked. `pre-commit` formats staged files with Prettier; `pre-push` runs lint, `tsc` and the tests with coverage.
2. Package manager is **Bun** (`bun.lock`); install with `bun install` and run scripts with `bun run <script>` (`bun test` is Bun's own runner, not the `test` script). No other package manager.
3. Coverage is enforced **per file** at 95%: every new file with behaviour gets a colocated `<file>.test.ts(x)` in the same change, or the push is blocked.

## Git workflow

1. Work directly on `main`. No feature branches and no pull requests.
2. Before starting any new work, sync with `git pull --rebase` so you're on top of the latest `main`. DO NOT create merge commits; if a push is rejected, `git pull --rebase` and push again.
3. Commit at each logically complete unit of work, grouped by scope. Don't commit after every file save, and don't bundle unrelated changes into one commit. Prefer several focused commits over one large one.
4. NEVER push without asking first. Confirm with the user before every push, even when an earlier push in the same session was approved. Pushes go straight to `main`, and every push to `main` deploys.
5. Prefix every message with `feat:`, `fix:`, `chore:`, `ci:`, or `docs:` per the change type.
6. Keep each message to a single line. If it needs more than one line, the change is too big; split it into multiple commits.

## Deploys

1. Every push to `main` deploys the app: Vercel's GitHub integration builds it, and Supabase's GitHub integration applies new migrations and deploys edge functions from the same push. There is no CI workflow (`.github/workflows`) and there are no versioned releases.

## Testing

1. Leave all the testing and verifications to the user. Your job is to make the changes not testing.
2. NEVER spin up any dev servers for testing or try to kill existing ones
3. REFRAIN from testing unless specifically asked.
4. Do not spend too much time trying to test something.

## Memories

1. ALWAYS begin sessions by reading `MEMORY.md`.
2. `MEMORY.md` holds evolving context, decisions, and preferences. It supplements this file; it does NOT override the safety and infrastructure rules here (secrets, destructive SQL, RLS, git workflow). If `MEMORY.md` ever conflicts with those, this file wins and you flag the conflict.
3. Only add durable things to `MEMORY.md`: a decision, a standing preference, or a project fact worth remembering across sessions. Do NOT log one-off instructions, task-specific details, or conversational asides.
4. Before adding, check `MEMORY.md` for an existing entry on the topic; update it in place rather than appending a duplicate.
5. Keep entries concise, one line where possible. `MEMORY.md` is a reference, not a transcript.

## Documentation

1. We want to maintain an internal documentation for the project at `docs/`.
2. Write markdown files for each feature, the tooling we use, problems worth documenting about.
3. Keep the matching doc updated in the same change as the code it describes.
```

### `MEMORY.md`

```markdown
# MEMORY.md

- Project docs live in `docs/` — start from `docs/README.md` each session to learn what each module does before touching code. Keep the relevant doc updated in the same change.
- `.env.development` and `.env.production` are intentionally committed: every value in them is public (`VITE_*` is inlined into the bundle). Do NOT propose gitignoring them. Secrets live in Supabase secrets and are reached through an edge function.
- Sentry sends ids only — Supabase user id, `sendDefaultPii: false`, no email/IP, query strings stripped from breadcrumbs (PostgREST puts filter values in the URL), no Session Replay. Deliberate; see `docs/tooling.md` before loosening.
- Dark mode is a `--color-*` token remap under `:root.dark`, defaulting to the OS with a device-local override (`{{THEME_KEY}}.theme`). Style against tokens, not literals; `dark:` only where no single token works. See `docs/theming.md`.
- **Git:** work goes straight to `main`: no branches, no PRs. NEVER push without asking first, every time. Every push to `main` deploys. See the Git workflow section in `CLAUDE.md`.
```

### `.claude/settings.local.json`

This folder is gitignored, so this file stays on the user's machine.

```json
{
  "permissions": {
    "allow": ["Bash(git pull *)"]
  }
}
```

### `docs/README.md`

```markdown
# {{PROJECT_NAME}} — internal docs

Documentation for the {{PROJECT_NAME}} web app: a client-only React SPA on Supabase. **Start here each session** — these docs are meant to answer "what does what" without spelunking the code.

If you change how something works, update the matching doc in the same change (per `CLAUDE.md`).

## Reference

| Doc                                | What's in it                                                                                               |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [architecture.md](architecture.md) | The big picture — layout, request flow, routing, where new things go. **Read before structural work.**     |
| [tooling.md](tooling.md)           | Stack, scripts, environments, testing, TypeScript/ESLint/Prettier, Husky, updates, errors, deployment.     |
| [theming.md](theming.md)           | Design tokens, light/dark mode, and the rules for adding new markup.                                       |

Edge function runbooks live beside the code in `supabase/functions/README.md`.

## Features

Add a `features/<area>.md` per feature as the app grows, and list it here.

## Recurring patterns worth knowing

- **One Supabase client** — `src/lib/supabase.ts`, typed by the hand-written `Database` in `src/types/db.ts`. [architecture.md](architecture.md)
- **RLS on every table** — a migration that creates a table ships its policies too; owner-scoped by default. [architecture.md](architecture.md#where-to-put-new-things)
- **Own auth per edge function** — all functions run `verify_jwt = false` and enforce their own auth (user JWT, shared secret, or webhook signature). `supabase/functions/README.md`
- **Prompted updates** — a new deploy never swaps under an open tab; the app compares its build id with `/version.json` and asks the user to reload. [tooling.md](tooling.md#updates)
```

### `docs/architecture.md`

````markdown
# Architecture

> Read this before any structural work, and keep it current when you add or move things (per `CLAUDE.md`).

{{PROJECT_NAME}} is a **client-only React SPA** talking directly to **Supabase** (Postgres + Auth + Storage), with **Deno edge functions** for anything the browser can't or shouldn't do directly (payments, email, cron, anything needing a secret).

There is no custom application server. Business rules live in three places: the React data layer (`src/lib`), Postgres (RLS policies, triggers, constraints), and the edge functions.

## Top-level layout

```
src/
  app.tsx            Route table; the update banner above every route
  main.tsx           React root; mounts providers
  config.ts          App-wide constants (app name, URLs from env)
  context/           React context providers (theme, app updates)
  pages/             One file (or folder) per route
  components/        Shared UI + cross-cutting components (ui.tsx holds the primitives)
  lib/               Data access + pure helpers (supabase, queryClient, sentry, theme)
  types/db.ts        Hand-written row types + the Supabase `Database` type
  test/              Shared test setup and helpers; tests sit beside the file they cover
  index.css          Tailwind entry + design tokens (light + dark; see theming.md)
supabase/
  migrations/        Ordered SQL schema + RLS (source of truth for schema)
  functions/         Deno edge functions + _shared modules
  scripts/           Deploy scripts for migrations + functions (by-hand fallback)
  config.toml        Local dev + per-function JWT config
  seed.sql           Dev-only seed, run by hand
docs/                This documentation
```

Path alias `@/*` → `src/*` (configured in `tsconfig.app.json`, `vite.config.ts` and `vitest.config.ts`).

## Boot sequence

`src/main.tsx` calls `initErrorTracking()` first, so anything that throws while the app wires itself up is still reported, then renders:

```
ErrorBoundary            catches render errors, reports them, shows the 500 page
  ThemeProvider          light/dark state; follows the OS unless overridden
    QueryClientProvider  the shared TanStack Query cache (src/lib/query-client.ts)
      BrowserRouter
        AppUpdateProvider  watches /version.json for a newer deploy
          App            the route table
```

`ErrorBoundary` sits **outside** the router, so its fallback (`ServerError`) never uses `Link` or a router hook; it links with plain `<a href="/">`, and the full page load is also what clears the error.

## Routes

| Path   | Page          | Notes                                        |
| ------ | ------------- | -------------------------------------------- |
| `/`    | `Home`        | Hello world and the theme control            |
| `/500` | `ServerError` | Also the error boundary's fallback           |
| `*`    | `NotFound`    | Everything else                              |

`vercel.json` rewrites every path to `index.html`, so deep links reach the router.

## Request flow

```
React component
  → src/lib/* helper (or supabase.from(...) directly)
    → @supabase/supabase-js (single shared client, src/lib/supabase.ts)
      → Supabase PostgREST / Auth / Storage   [RLS enforced per request]
      → or supabase.functions.invoke(...)      → Deno edge function
```

The browser only ever holds the **anon** key. Every read and write is authorized by Row-Level Security keyed to the signed-in user. Anything needing the service-role key or a third-party secret is an edge function (see `supabase/functions/README.md`).

## Data

- **Schema:** `supabase/migrations/`. The initial migration creates `profiles` (one row per auth user, created by a trigger on sign-up) with owner-only RLS.
- **Types:** hand-written in `src/types/db.ts` rather than generated; add a row type in the same change as its migration.
- **Server state:** TanStack Query. Cached results show instantly on revisit while a background refetch brings them up to date; `refetchOnWindowFocus` is off.

## Where to put new things

- New route → a file under `src/pages`, wired in `app.tsx`.
- New shared query or logic → a module in `src/lib`; keep pure helpers separate from server wrappers.
- New table → a Supabase migration that ships its RLS policies in the same change; add the row type to `src/types/db.ts`.
- New server-side capability needing a secret → an edge function under `supabase/functions`, with its JWT decision recorded in `config.toml`.

If a task implies a new top-level area, propose the location first rather than inventing one.
````

### `docs/tooling.md`

```markdown
# Tooling

The build stack, scripts, environments, and conventions for the {{PROJECT_NAME}} web app.

## Stack

| Layer        | Choice                                                                    |
| ------------ | ------------------------------------------------------------------------- |
| Language     | TypeScript (strict), React 19                                             |
| Build tool   | Vite 8 (`@vitejs/plugin-react`)                                           |
| Styling      | Tailwind CSS 4 via `@tailwindcss/vite`                                    |
| Routing      | React Router 7 (`react-router-dom`)                                       |
| Server state | TanStack Query 5                                                          |
| Backend      | Supabase (Postgres + Auth + Storage + Edge Functions)                     |
| Icons        | `@tabler/icons-react`                                                     |
| Fonts        | DM Sans (`@fontsource-variable/dm-sans`)                                  |
| Errors       | Sentry (`@sentry/react`, `@sentry/deno`) — separate dev and prod projects |
| Tests        | Vitest + React Testing Library, jsdom, 95% per-file coverage              |
| Package mgr  | **Bun** (`bun.lock`) — do not use npm/pnpm/yarn                           |
| Hosting      | Vercel                                                                    |

## Scripts

| Command                     | What it does                                                   |
| --------------------------- | -------------------------------------------------------------- |
| `bun run dev`               | Vite dev server (no env file loaded)                           |
| `bun run start:dev`         | Dev server with `.env.development`                             |
| `bun run start:prod`        | Dev server with `.env.production`                              |
| `bun run build`             | `tsc -b` then `vite build`                                     |
| `bun run build:dev`         | Type-check + build with `.env.development`                     |
| `bun run build:prod`        | Type-check + build with `.env.production` (used in deployment) |
| `bun run preview`           | Serve the built `dist/`                                        |
| `bun run lint`              | `eslint . --ext ts,tsx`                                        |
| `bun run tsc`               | `tsc -b` (type-check only, no emit)                            |
| `bun run test`              | Vitest, single run                                             |
| `bun run test:coverage`     | Vitest with coverage; fails if any file is under 95%           |
| `bun run test:watch`        | Vitest in watch mode                                           |
| `bun run supabase:db:push`  | Apply pending migrations to the **dev** project                |
| `bun run supabase:db:reset` | Reset the **dev** database                                     |
| `bun run supabase:db:seed`  | Run `supabase/seed.sql` against the **dev** database           |
| `bun run supabase:fn:deploy`| Deploy edge functions to the linked project                    |
| `bun run supabase:reset`    | Reset, seed and redeploy dev                                   |
| `bun run supabase:deploy`   | Push migrations and deploy functions to dev                    |

Env files are selected with `env-cmd`; Vite only exposes variables prefixed with `VITE_` to client code. The `supabase:*` scripts target the **dev** project only; production is deployed by pushing to `main`.

## Environments

Two Supabase projects, selected by env file:

- `.env.development` → the dev Supabase project, `{{URL_APP_DEV}}`
- `.env.production` → the prod Supabase project, `{{URL_APP}}`

| Variable                 | Purpose                                                   |
| ------------------------ | --------------------------------------------------------- |
| `VITE_APP_ENV`           | `development` or `production`; Sentry's `environment`     |
| `VITE_SUPABASE_URL`      | The project's `https://<ref>.supabase.co`                 |
| `VITE_SUPABASE_ANON_KEY` | The project's publishable (anon) key                      |
| `VITE_URL_WEBSITE`       | The marketing website (`URL_WEBSITE` in `src/config.ts`)  |
| `VITE_URL_APP`           | This app's origin (`URL_APP` in `src/config.ts`)          |
| `VITE_SENTRY_DSN`        | Sentry DSN; empty means error tracking stays off          |

Both env files are **committed**: every value in them is public by design. Add a variable to both files and to `src/vite-env.d.ts` together. Values are baked in at build time, so a change needs a rebuild.

The Supabase client (`src/lib/supabase.ts`) throws at startup if `VITE_SUPABASE_URL` or `VITE_SUPABASE_ANON_KEY` are missing. It is instantiated **once** and imported everywhere — never create ad-hoc clients.

## Testing

Vitest + React Testing Library (`@testing-library/react`, `jest-dom`, `user-event`) in a jsdom environment. Config lives in `vitest.config.ts` (separate from `vite.config.ts` so tests skip the Tailwind and version-file plugins and define `__APP_VERSION__` as `"test"`; the `@` alias is mirrored). `src/test/setup.ts` registers the jest-dom matchers and unmounts after each test. Test globals are off: import `describe`, `it`, `expect` and `vi` from `vitest`.

Name tests `<file>.test.ts(x)` and colocate them with the file they cover. Mock modules with `vi.mock` (the shared Supabase client throws without env vars, so mock `@/lib/supabase` in anything that imports it). jsdom has no `matchMedia`: stub it in tests that render the real `ThemeProvider`, or mock `@/context/theme-context`.

### Coverage

`bun run test:coverage` runs the suite with V8 coverage over `src/**/*.{ts,tsx}` (tests, `src/test/`, `src/types/` and `main.tsx` are excluded). Thresholds are **per file**: every file needs at least 95% of lines, statements, functions and branches, so one well-covered file can't hide another. The run prints a summary and writes an HTML report to `coverage/` (git-ignored). Prefer removing a branch that can't happen over testing around it.

Tests run in the `America/Los_Angeles` zone (set in `vitest.config.ts`), a zone west of UTC where a date-only string parsed as UTC drifts back a day, so those bugs surface here.

### Test helpers (`src/test/`)

| File              | Use                                                                                                                                              |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `supabase-mock.ts` | `createSupabaseMock()` for `vi.mock("@/lib/supabase")`; `queryChain({ data, error, count })` is a thenable query builder whose methods are spies |
| `render.tsx`      | `renderWithProviders` wraps a component in a router and a non-retrying query client                                                              |

## TypeScript

Project-references setup: `tsconfig.json` → `tsconfig.app.json` (app, `src/`) + `tsconfig.node.json` (Vite and Vitest configs). App config has `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`, `verbatimModuleSyntax`, `erasableSyntaxOnly`, and bundler module resolution. Path alias `@/*` → `src/*`.

## Lint & format

- **ESLint 8** (`.eslintrc.json`) extends `prettier`; the custom rule set is strict (`no-console` and `no-alert` are errors, `max-params` 3, `max-depth` 3, `no-plusplus`, `no-inline-comments`, `prefer-destructuring`, `prefer-template`, enforced `consistent-type-imports` with separate `import type` statements). Ignores: `dist`, `node_modules`, and `supabase/functions` (Deno code).
- **Prettier 3** (`.prettierrc`): 2-space indent, `printWidth` 80, double quotes, semicolons, `trailingComma: all`, `singleAttributePerLine`. `supabase/functions` is excluded.

## Git hooks (Husky)

- `.husky/pre-commit` runs `lint-staged`, which formats staged `ts`, `tsx` and `css` files with Prettier.
- `.husky/pre-push` runs `CI=true bun run lint`, `CI=true bun run tsc`, then `CI=true bun run test:coverage`. A push is blocked if any fails, including a file dropping under the 95% coverage threshold.
- Never bypass with `--no-verify` unless explicitly asked.

## Updates

A new deploy never swaps under an open session:

- The `versionFile()` plugin in `vite.config.ts` bakes a build id (`VERCEL_GIT_COMMIT_SHA`, or the build time locally) into the bundle as `__APP_VERSION__` and writes the same id to `dist/version.json`. `vercel.json` serves that file `no-cache`.
- `AppUpdateProvider` (`src/context/app-update-context.tsx`, mounted in `main.tsx`) fetches `/version.json` on load, when the tab becomes visible again, and every 5 minutes, in production only. A different id sets `needRefresh`.
- `UpdateBanner` reads it and renders a mandatory accent strip above every route with an **Update now** button that reloads the page. It has no dismiss.

## Error tracking

Sentry via `@sentry/react`, wired in `src/lib/sentry.ts`.

- **Keyed off the DSN, not the environment.** `VITE_SENTRY_DSN` is set in both env files and each points at its own Sentry project. `bun run dev` loads no env file, so it reports nothing and every helper is a no-op.
- `initErrorTracking()` runs in `src/main.tsx` before render, so a crash while the providers wire themselves up is still caught.
- `ErrorBoundary.componentDidCatch` reports render-time crashes with the React component stack. React swallows the error once a boundary handles it, so this is the only chance to see it.
- Call `setSentryUser(userId)` on sign-in and `setSentryUser(null)` on sign-out once auth exists.
- `captureError(error, context)` is there for errors you catch yourself. Pass identifiers and flags only — never entity contents.

What is sent, and why it stays that way:

| Sent                                      | Not sent                                     |
| ----------------------------------------- | -------------------------------------------- |
| Supabase user id (uuid) as `user.id`      | Email, name, phone, or any profile field     |
| Page URL, browser/OS, stack traces        | IP address, cookies, request/response bodies |
| HTTP breadcrumbs — **method + path only** | Query strings on any request                 |

- **`sendDefaultPii: false`.** Sentry's opt-in extras buy nothing a stack trace doesn't already give.
- **Ids, not emails.** The uuid resolves to the account in Supabase in one query; an email would only copy contact details into a second store that an erasure request would have to be chased across.
- **Query strings are stripped from breadcrumbs.** PostgREST puts filter values straight into the URL (`?email=eq.a@b.com`). Console breadcrumbs are dropped entirely.
- **No Session Replay, no tracing** (`tracesSampleRate: 0`).
- **No source maps** are built or uploaded. If minified traces become painful, `@sentry/vite-plugin` is the fix; it needs a Sentry auth token as a build secret, never in the committed env files.

Edge functions report through `@sentry/deno` (`supabase/functions/_shared/sentry.ts`): production only, with the prod DSN fixed in that file, `environment: edge-functions` and a `function` tag, flushed through `EdgeRuntime.waitUntil`. Wrap every handler in `withSentry(name, handler)` and call `reportError(message, error, context)` where a function handles an error itself.

## Deployment

- **Frontend:** Vercel's GitHub integration builds `main` and serves `dist/`, configured in `vercel.json`. Set the Vercel project's build command to `bun run build:prod`, so the build loads the committed `.env.production`; no Vercel env vars are needed. A catch-all rewrite to `/index.html` provides the SPA fallback, and hashed files under `/assets/` are served `immutable`. Bun is pinned via `packageManager` (`bun@1.4.4`) and installs from `bun.lock` with `--frozen-lockfile`.
- **Backend:** link the Supabase project to the GitHub repo; **Supabase's GitHub integration** then applies new migrations in `supabase/migrations` and deploys the edge functions in `supabase/functions` on every push to `main`.
- **CI:** there is **no CI workflow**. Lint, type-check and the tests run in the Husky `pre-push` hook, the only check before `main`.
- **Deploying Supabase from a laptop** (fallback, e.g. when the integration fails): export `SUPABASE_ACCESS_TOKEN`, `SUPABASE_PROJECT_REF` and `SUPABASE_DB_PASSWORD`, then run `./supabase/scripts/deploy-migrations.sh --dry-run` to list pending migrations, and without the flag to apply them. `./supabase/scripts/deploy-functions.sh <name>` deploys only the functions you name.
```

### `docs/theming.md`

```markdown
# Theming

The app ships light and dark themes. Dark mode **follows the operating system**
by default; the three-way `ThemeToggle` overrides that, and the choice persists
on the device.

Almost none of this is a second stylesheet. Every colour in the app resolves
through a `--color-*` token, so the dark theme is a remap of those tokens in
`src/index.css`.

## How the theme is decided

| Choice             | `localStorage["{{THEME_KEY}}.theme"]` | Result                                                                           |
| ------------------ | ------------------------------------- | -------------------------------------------------------------------------------- |
| System _(default)_ | _(unset)_                             | Follows `prefers-color-scheme`, and keeps following it as the OS setting changes |
| Light / Dark       | `"light"` / `"dark"`                  | That theme, on every reload                                                      |

Picking **System** removes the stored value, so the OS is genuinely back in
charge rather than being shadowed by a snapshot of what it said at the time.

The resolved theme is stamped on `<html>` as `class="dark"` — what the
`:root.dark` token block and every `dark:` utility key off. `color-scheme`
follows from it in CSS, which is what makes native controls and the scrollbars
match.

The preference is **device-local, not a database column**. It has to be
readable before the bundle loads (see below), and "dark on my laptop, light on
my phone" is what people expect anyway.

## The two halves

**`index.html`** carries a small inline `<script>` in the `<head>`. It reads the
stored preference and puts the class on `<html>` before the bundle loads, so the
app never paints light and then flips. It has to be inline and blocking: a
module script — including `src/main.tsx` — runs after first paint.

**`src/lib/theme.ts`** owns the same logic in TypeScript and takes over from
mount onwards. The duplication between the two is deliberate and is the price of
not having a flash; the storage key, the `dark` class and the `theme-color` meta
tag are the contract between them. Change one, change the other.

Every `localStorage` access on both sides is wrapped. Storage throws outright in
private-mode Safari and wherever site storage is blocked; someone who can't
persist a choice must still get the OS preference, not an exception before first
paint. When a write fails, `ThemeToggle` says so rather than implying the choice
stuck.

**`src/context/theme-context.tsx`** holds the React state and is mounted at the
root in `main.tsx`, outside the router. It lives there rather than inside the
toggle because the OS-appearance listener has to run whether or not the control
is on screen. The listener is gated on the preference, so an explicit choice
wins and picking **System** starts following again immediately.

**`src/components/theme-toggle.tsx`** is the control — a radio group, because
there are three states with exactly one active. It renders the _choice_, not the
resolved theme, so "System" stays lit while it is what's in force.

## Tokens

| Token                                                      | Use                                                                                                                      |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `bg` / `surface` / `surface-2` / `card`                    | Page, recessed areas, deeper recesses, raised cards                                                                      |
| `text` / `muted`                                           | Body text, secondary text                                                                                                |
| `line` / `line-strong`                                     | Borders and dividers                                                                                                     |
| `accent` / `accent-dark` / `accent-soft`                   | Primary actions, their hover, tinted backgrounds                                                                         |
| `accent-fg`                                                | Text and icons on an `accent` surface. In dark mode `accent` lightens, so its foreground has to _darken_ to stay legible |
| `danger` / `danger-strong` / `danger-soft` / `danger-line` | Destructive actions and errors                                                                                           |
| `warning` / `warning-strong` / `warning-soft`              | Caution states                                                                                                           |
| `scrim`                                                    | The dimming layer behind modals and drawers. Not `text`: in dark mode that is near-white and would brighten the page    |

Two tokens deliberately **flip role** in dark mode: `accent-dark` becomes
_lighter_ than `accent`, and `danger-strong` lighter than `danger`. On a dark
ground, emphasis and hover read as brighter, not darker.

The dark surfaces preserve the light theme's luminance _ordering_ (`card`
brightest, then `bg`, then `surface`, then `surface-2`), so a hover such as
`hover:bg-surface/60` shifts in the same direction in both themes.

The light values live once, in the `:root` palette block (`--palette-*`);
`@theme` points each `--color-*` token at one of them and `:root.dark` swaps
the values underneath.

## Shadows

`--shadow-xs` / `-card` / `-pop` / `-float` name their _colour_ stops as
`--shadow-tint-*` custom properties instead of writing the colour inline. This
is not stylistic: **Tailwind inlines a theme shadow's value into the utility at
build time**, so redefining `--shadow-card` under `:root.dark` has no effect on
`shadow-card`. Referencing a plain custom property from inside the value keeps
that half resolving at use time, which is what makes the shadows themeable.
Colour tokens don't have this problem — `bg-*`/`text-*` utilities emit
`var(--color-…)` and follow a remap on their own.

## Adding new markup

Use the tokens and it works in both themes for free. Two rules:

1. **No literal colours.** No `bg-white`, no `text-black`, no `border-black/10`,
   no palette shades like `text-red-600`. Reach for the token.
2. **Reach for `dark:` only when one token genuinely can't cover both themes**,
   such as a set of decorative hues that must stay apart from each other.

`dark:` is wired to a `.dark` ancestor rather than the OS media query
(`@custom-variant` at the top of `index.css`), so a stray `dark:` utility only
fires when the app is actually in dark mode — not on any dark-mode machine.

## Checking your work

- Pick light or dark, then reload — the choice should survive with no flash of
  the wrong theme.
- Pick **System** again — the stored choice should clear and the app should go
  back to following the OS.
- With **System** selected, change the OS appearance — the app should follow
  live, without a reload.
```

---

## 5. Bootstrap commands

Run in the new, empty project folder, after writing the files in section 4:

```bash
git init -b main
```

`git init` must come before `bun install`, because the `postinstall` script runs
`husky`, which needs a git repository.

```bash
bun install
```

This writes `bun.lock` and sets `core.hooksPath` to `.husky/_`.

```bash
chmod +x supabase/scripts/deploy-migrations.sh supabase/scripts/deploy-functions.sh
```

The Supabase CLI (`brew install supabase/tap/supabase`) is only needed for the
`supabase:*` scripts; nothing in this bootstrap or in the acceptance checks uses
it. If a `supabase:*` script later errors because the installed CLI doesn't
accept a flag (`--remote`, `db query -f`), run `supabase <command> --help`,
report the mismatch to the user, and don't silently rewrite the script.

Then commit the scaffold in focused, single-line commits, for example:

1. `chore: scaffold React app with Vite, Tailwind and Bun`
   (package.json, bun.lock, tsconfigs, vite and vitest configs, vercel.json,
   index.html, env files, .gitignore, .editorconfig, public/, src/)
2. `chore: add ESLint, Prettier and Husky hooks`
3. `feat: add Supabase config, initial migration and health function`
4. `docs: add CLAUDE.md, MEMORY.md and internal docs`

Do not push. If the user wants a remote, they add it and push themselves.

Finally, tell the user which placeholders were left empty, and that the Vercel
project's build command must be set to `bun run build:prod`.

---

## 6. Acceptance checks (the user runs these)

```bash
bun run lint
```

```bash
bun run tsc
```

```bash
bun run test:coverage
```

```bash
bun run build:dev
```

```bash
bun run start:dev
```

Expected:

- Lint and type-check pass with no errors.
- Every test passes, and coverage is 100% (the threshold is 95% per file).
- The build writes `dist/` with `index.html`, `version.json`, `robots.txt` and
  hashed files under `dist/assets/`.
- `http://localhost:5173/` shows "Hello, world." and the theme control, follows
  the OS light/dark setting, and remembers a choice across reloads with no flash.
  `/500` shows the 500 page, and an unknown path shows the 404 page.
- A `git commit` formats staged files, and a `git push` runs lint, `tsc` and the
  tests with coverage first.
