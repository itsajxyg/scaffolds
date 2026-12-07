# Build spec: new Astro project

Give this file to Claude Code in an **empty folder** to scaffold a new project
with a fixed stack, tooling, structure, configuration and Claude setup. It
produces a working skeleton with three pages: a hello world home page, a 404
page and a 500 page.

The skeleton has no content or product features. Add those later as features of
the new project. There is no Supabase setup.

---

## 0. Instructions for Claude Code

1. Before writing anything, ask the user for these values. Then replace every
   placeholder in this spec with them:

   | Placeholder           | Meaning                                         | Example                    |
   | --------------------- | ----------------------------------------------- | -------------------------- |
   | `{{PROJECT_SLUG}}`    | npm package name, kebab-case                    | `acme-website`             |
   | `{{PROJECT_NAME}}`    | Display name used in titles and copy            | `Acme`                     |
   | `{{URL_WEBSITE_DEV}}` | This site's URL in development                  | `http://localhost:4321`    |
   | `{{URL_WEBSITE}}`     | This site's production URL, no trailing slash   | `https://www.acme.com`     |
   | `{{URL_APP_DEV}}`     | Companion app URL in dev (leave blank if none)  | `http://localhost:3000`    |
   | `{{URL_APP}}`         | Companion app URL in prod (leave blank if none) | `https://app.acme.com`     |
   | `{{THEME_KEY}}`       | Prefix for the theme localStorage key and event | `acme`                     |

   If the project has no companion app, drop `PUBLIC_URL_APP` from the env files,
   `env.d.ts` and `config.ts`.

2. Create every file in section 3 **with exactly the content shown**, with the
   placeholders filled in. Do not "improve" the configs: every setting is
   deliberate.
3. Run the commands in section 4 in order.
4. Do not start a dev server, and do not run the build or the checks. The user
   runs the acceptance checks in section 5.
5. Commit the scaffold as described in section 4. **Do not push.**

---

## 1. Stack

| Concern         | Choice                                                                             |
| --------------- | ---------------------------------------------------------------------------------- |
| Framework       | Astro 6, `output: "static"`, `trailingSlash: "never"`                              |
| Hosting         | Vercel, via the `@astrojs/vercel` adapter (Build Output API, `.vercel/output/`)    |
| Styling         | Tailwind CSS v4 via `@tailwindcss/vite`, tokens in `src/styles/global.css`         |
| Language        | TypeScript, `astro/tsconfigs/strict`, `@/*` alias → `src/*`                        |
| Font            | `@fontsource-variable/dm-sans`, imported in `global.css`                           |
| Sitemap         | `@astrojs/sitemap`, trailing slashes stripped, 404/500 excluded                    |
| Package manager | Bun 1.4.4 (`bun.lock`, `packageManager` field, `bunfig.toml` with `env = false`)   |
| Env loading     | `env-cmd` with `.env.development` / `.env.production`, both committed               |
| Lint            | ESLint 8 (`.eslintrc.json`) + `@typescript-eslint` + `eslint-config-prettier`      |
| Format          | Prettier 2, default options (no config file), `.editorconfig` for the editor       |
| Git hooks       | Husky 9: `pre-push` runs lint and `tsc`                                            |
| Theming         | Class-driven dark mode (`.dark` on `<html>`) set by an inline, blocking script     |
| Navigation      | Astro `<ClientRouter />` view transitions with a root fade                         |

---

## 2. Final structure

```
.
├── .claude/
│   └── settings.local.json        (gitignored)
├── .editorconfig
├── .env.development               (committed)
├── .env.production                (committed)
├── .eslintrc.json
├── .gitignore
├── .husky/
│   └── pre-push
├── CLAUDE.md
├── MEMORY.md
├── astro.config.mjs
├── bunfig.toml
├── docs/
│   ├── README.md
│   ├── architecture.md
│   └── build-deploy-env.md
├── package.json
├── public/
│   └── images/                    (favicon.png, apple-touch-icon.png, og.png go here)
├── src/
│   ├── components/
│   │   ├── container.astro
│   │   ├── footer.astro
│   │   ├── header.astro
│   │   ├── page.astro
│   │   ├── theme.astro
│   │   └── layouts/
│   │       └── base.layout.astro
│   ├── config.ts
│   ├── pages/
│   │   ├── 404.astro
│   │   ├── 500.astro
│   │   ├── index.astro
│   │   └── robots.txt.ts
│   ├── styles/
│   │   └── global.css
│   └── types/
│       └── declarations/
│           ├── env.d.ts
│           └── theme.d.ts
└── tsconfig.json
```

Designated homes for every kind of file. Add new files to the
matching folder, and don't scatter them:

| Area                  | Location                                               |
| --------------------- | ------------------------------------------------------ |
| Components            | `src/components/` (layouts in `src/components/layouts/`) |
| Pages and endpoints   | `src/pages/`                                           |
| Content collections   | `src/content/` (schemas in `src/content.config.ts`)    |
| Legal documents       | `src/documents/*.doc.md`                               |
| Data files            | `src/data/` (one single source of truth per feature)   |
| Remark/build plugins  | `src/plugins/`                                         |
| Shared config         | `src/config.ts`                                        |
| Types                 | `src/types/` (ambient declarations in `declarations/`) |
| Build-optimised images | `src/assets/images/`                                  |
| Static files          | `public/`                                              |
| Internal docs         | `docs/`                                                |

---

## 3. Files

### `package.json`

```json
{
  "name": "{{PROJECT_SLUG}}",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "astro": "astro",
    "start:dev": "env-cmd -f .env.development astro dev",
    "start:prod": "env-cmd -f .env.production astro dev",
    "build:dev": "env-cmd -f .env.development astro build",
    "build:prod": "env-cmd -f .env.production astro build",
    "lint": "eslint . --ext ts,tsx",
    "postinstall": "husky",
    "tsc": "tsc"
  },
  "dependencies": {
    "@astrojs/sitemap": "^3.7.3",
    "@astrojs/vercel": "^10.0.8",
    "@fontsource-variable/dm-sans": "^5.2.5",
    "astro": "^6.3.3",
    "env-cmd": "^11.0.0"
  },
  "devDependencies": {
    "@tailwindcss/vite": "^4.3.0",
    "@types/node": "^25.9.0",
    "@typescript-eslint/eslint-plugin": "^8.18.1",
    "@typescript-eslint/parser": "^8.18.1",
    "eslint": "^8.16.0",
    "eslint-config-prettier": "^8.5.0",
    "eslint-plugin-prettier": "^4.0.0",
    "eslint-plugin-react": "^7.32.2",
    "husky": "^9.1.7",
    "prettier": "^2.6.2",
    "tailwindcss": "^4.3.0",
    "typescript": "^5.7.2"
  },
  "packageManager": "bun@1.4.4"
}
```

### `bunfig.toml`

```toml
# Env files are loaded per environment by env-cmd (see package.json scripts and
# docs/build-deploy-env.md). Stop Bun auto-loading .env files on its own, so a
# prod-only value in .env.production can never leak into a dev run.
env = false
```

### `.env.development`

```sh
# Public
# ------------------

# Application
PUBLIC_URL_WEBSITE={{URL_WEBSITE_DEV}}
PUBLIC_URL_APP={{URL_APP_DEV}}
```

### `.env.production`

```sh
# Public
# ------------------

# Application
PUBLIC_URL_WEBSITE={{URL_WEBSITE}}
PUBLIC_URL_APP={{URL_APP}}
```

Both env files are committed on purpose. `.gitignore` excludes only `.env` and
`.env.local`. Put a value only in `.env.production` to make it prod-only (for
example an analytics ID).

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
pnpm-debug.log*
lerna-debug.log*

node_modules
dist
dist-ssr
*.local

.astro
.netlify

coverage

.env
.env.local

# Editor directories and files
.vscode/*
!.vscode/extensions.json
!.vscode/snippets.code-snippets
.DS_Store
*.suo
*.ntvs*
*.njsproj
*.sln
*.sw?

# Agents
.claude

# vercel
.vercel
```

### `.husky/pre-push`

```sh
CI=true bun run lint
CI=true bun run tsc
```

There is no pre-commit hook.

### `.eslintrc.json`

ESLint 8 reads this file as JSON with comments. Keep the comments.

```jsonc
{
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

Notes on lint and format:

- `bun run lint` checks `.js`, `.ts` and `.tsx` files only. `.astro` files are not
  linted, but their frontmatter should still follow these rules.
- Things the rules enforce that are easy to miss: no inline (end-of-line)
  comments, at most 3 parameters per function, at most 3 levels of nesting, no
  `++`, template literals instead of string concatenation, and `import type` for
  type-only imports.
- There is **no Prettier config file**, so Prettier 2 defaults apply: double
  quotes, semicolons, 2-space indent, 80-column width and `trailingComma: "es5"`.
  `eslint-plugin-prettier` is loaded, but `prettier/prettier` is not turned on as
  a rule, so format with Prettier from the editor.

### `tsconfig.json`

```json
{
  "jsx": "react-jsx",
  "jsxImportSource": "react",
  "extends": "astro/tsconfigs/strict",
  "include": [".astro/types.d.ts", "**/*"],
  "exclude": ["dist"],
  "compilerOptions": {
    "noEmit": true,
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

### `astro.config.mjs`

```js
import { defineConfig } from "astro/config";
import tailwindcss from "@tailwindcss/vite";
import sitemap from "@astrojs/sitemap";
import vercel from "@astrojs/vercel";

// The canonical site URL feeds both absolute links and the sitemap. It's
// per-env (env-cmd loads .env.{development,production} before the build), so
// read it from process.env with the prod domain as a fallback.
const site = process.env.PUBLIC_URL_WEBSITE ?? "{{URL_WEBSITE}}";

// https://astro.build/config
// Fully static build (no SSR routes), deployed to Vercel. The Vercel adapter
// writes the prerendered pages plus routing config to `.vercel/output/`.
export default defineConfig({
  output: "static",
  adapter: vercel(),
  site,

  // Canonical URLs have no trailing slash. The adapter turns this into a
  // Vercel routing rule that redirects `/foo/` to `/foo`.
  trailingSlash: "never",

  // Redirects become Vercel routing rules (a real HTTP redirect, not a page).
  // Add entries as { "/old": { status: 301, destination: "/new" } }.
  redirects: {},

  // @astrojs/sitemap emits `sitemap-index.xml` (+ `sitemap-0.xml`) over every
  // built page. Exclude the error pages.
  integrations: [
    sitemap({
      filter: (page) => !/\/(404|500)\/?$/.test(page),

      // The integration can emit URLs with a trailing slash, but the pages
      // canonicalise to the no-slash form (which is also what every internal
      // link uses, and the host redirects `/foo/` there). Strip it so the
      // sitemap and the canonical tags name the same URL; the root stays `/`.
      serialize: (item) => {
        const url = new URL(item.url);
        if (url.pathname !== "/") {
          url.pathname = url.pathname.replace(/\/$/, "");
        }
        return { ...item, url: url.href };
      },

      // Drop the unused news, video and xhtml namespace declarations from the
      // XML.
      namespaces: { news: false, video: false, xhtml: false, image: true },
    }),
  ],

  vite: {
    plugins: [tailwindcss()],
  },
});
```

### `src/types/declarations/env.d.ts`

```ts
interface ImportMetaEnv {
  // Allow dynamic string-keyed access (see getVariable in config.ts)
  readonly [key: string]: string | undefined;

  // Public
  readonly PUBLIC_URL_WEBSITE: string;
  readonly PUBLIC_URL_APP: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

### `src/types/declarations/theme.d.ts`

```ts
// The theme is bootstrapped by an inline script in the <head>
// (src/components/theme.astro) so it lands before first paint. That script is
// the only writer; it hands the rest of the site this one entry point.
declare global {
  interface Window {
    /**
     * Applies and persists a theme. Pass `null` to clear the saved choice and
     * fall back to the operating system's preference.
     */
    __setTheme: (theme: "light" | "dark" | null) => void;
    /** Guards the head script's one-time listener binding across transitions. */
    __themeBound?: boolean;
  }
}

export {};
```

### `src/config.ts`

```ts
// Get Variable
// Reads from process.env first (runtime) and falls back to import.meta.env
// (build-time). Every value read here is public; no secret belongs in this file.
// Returns `any` on purpose: callers narrow it with `??` and an explicit type.
const getVariable = (key: string): any => {
  if (typeof process !== "undefined") {
    const value = process.env[key];
    if (value !== undefined) {
      return value;
    }
  }
  return import.meta.env[key];
};

// Site URLs, sourced from env (see .env.development / .env.production).
// Read via getVariable so they resolve at runtime (process.env) and build-time.
export const URL_WEBSITE: string =
  getVariable("PUBLIC_URL_WEBSITE") ?? "{{URL_WEBSITE}}";
export const URL_APP: string = getVariable("PUBLIC_URL_APP") ?? "{{URL_APP}}";

// Product name, for titles and copy. Import it rather than retyping it.
export const SITE_NAME = "{{PROJECT_NAME}}";
```

### `src/styles/global.css`

The token names and the light/dark remap pattern are fixed.
The colour values are a starting palette: change the values, keep the names.

```css
@import "@fontsource-variable/dm-sans";

@import "tailwindcss";

/* Dark mode is class-driven, not media-driven: an inline script in the base
   layout resolves the OS preference and any saved choice into a `dark` class on
   <html> before first paint. That keeps `prefers-color-scheme` as the default
   while still letting a toggle override it. */
@custom-variant dark (&:where(.dark, .dark *));

@theme {
  /* Fonts */
  --font-sans: "DM Sans Variable", system-ui, sans-serif;
  --font-display: "DM Sans Variable", system-ui, sans-serif;

  /* Colors */
  --color-bg: #faf8f2;
  --color-card: #ffffff;
  --color-surface: #f3f0e7;
  --color-surface-2: #eae6d9;
  --color-text: #17150f;
  --color-muted: #6b6558;
  --color-line: #e7e2d4;
  --color-accent: #059669;
  --color-accent-dark: #047857;
  --color-accent-soft: #ecfdf5;
  /* Text/icon colour on an `accent` surface. A token rather than a literal
     `text-white` because in dark mode the accent lightens, so its foreground
     has to darken to stay legible. */
  --color-accent-fg: #ffffff;

  /* Caution amber */
  --color-warning: #d97706;
  --color-warning-dark: #78350f;
  --color-warning-soft: #fffbeb;

  /* Error states */
  --color-danger: #dc2626;
  --color-danger-soft: #fef2f2;
  --color-danger-line: #fecaca;

  /* Inverted panels that sit against the page. They can't be `bg-text`,
     because in dark mode `text` is near-white and the panel would vanish into
     its own foreground. */
  --color-invert: #17150f;
  --color-invert-fg: #ffffff;

  /* Effects */
  --shadow-card: 0 1px 2px rgba(10, 10, 10, 0.04),
    0 8px 24px -12px rgba(10, 10, 10, 0.12);
  --shadow-float: 0 2px 4px rgba(10, 10, 10, 0.04),
    0 24px 60px -20px rgba(5, 150, 105, 0.22);
}

/* ── Dark palette ──────────────────────────────────────────────────────────
   Dark mode is a token remap, not a second stylesheet: every utility resolves
   through these `--color-*` variables, so redefining them here is enough. Only
   add a `dark:` utility where a colour genuinely can't be expressed as one
   token in both themes.

   The luminance ordering of the surfaces is preserved from the light theme
   (`card` brightest, then `bg`, then `surface`, then `surface-2`), so hovers
   still lift rather than invert. `accent-dark` and `warning-dark` become
   lighter than their base: they name the role (the stronger accent), not the
   lightness. */
:root.dark {
  --color-bg: #17150f;
  --color-card: #201d17;
  --color-surface: #13110d;
  --color-surface-2: #0f0e0b;
  --color-text: #f6f3ec;
  --color-muted: #a49d8d;
  --color-line: #2e2a21;

  --color-accent: #34d399;
  --color-accent-dark: #6ee7b7;
  --color-accent-soft: #10281f;
  --color-accent-fg: #04231a;

  --color-warning: #f59e0b;
  --color-warning-dark: #fcd34d;
  --color-warning-soft: #241b09;

  --color-danger: #f87171;
  --color-danger-soft: #2a1414;
  --color-danger-line: #4d2222;

  --color-invert: #2b2720;
  --color-invert-fg: #f6f3ec;

  --shadow-card: 0 1px 2px rgba(0, 0, 0, 0.4),
    0 8px 24px -12px rgba(0, 0, 0, 0.7);
  --shadow-float: 0 2px 4px rgba(0, 0, 0, 0.4),
    0 24px 60px -20px rgba(0, 0, 0, 0.75);
}

html {
  @apply bg-bg text-text font-sans antialiased;
  scroll-behavior: smooth;
  /* Hands the theme to the UA so scrollbars and native form controls match.
     Set here rather than only in the inline script so it's correct even
     before that runs. */
  color-scheme: light;
  /* `clip`, not `hidden`: it doesn't create a scroll container, so sticky
     elements keep working. */
  overflow-x: clip;
}

:root.dark {
  color-scheme: dark;
}
```

### `src/components/theme.astro`

```astro
---
// Theme bootstrap.
//
// Belongs in the <head> of every layout, above any painted markup: it resolves
// the visitor's theme and stamps it on <html> before first paint, so the page
// never renders light and then flips. Inline (`is:inline`) rather than a
// bundled script for the same reason: a module script would load too late.
//
// It also exposes `window.__setTheme(theme)` for a theme toggle, which is the
// only thing that should write the choice.
---

<!-- Browser chrome colour; kept in step with the theme by the script below. -->
<meta name="theme-color" content="#faf8f2" />

<script is:inline>
  (() => {
    const KEY = "{{THEME_KEY}}-theme";

    // The single source of truth for what's on <html>. `theme` is "dark",
    // "light", or null/undefined meaning "follow the OS".
    const apply = (theme) => {
      const dark =
        theme === "dark" ||
        (theme !== "light" &&
          window.matchMedia("(prefers-color-scheme: dark)").matches);

      document.documentElement.classList.toggle("dark", dark);
      document.documentElement.dataset.theme = theme ?? "system";

      // Match the browser chrome (the mobile address bar) to the page.
      document
        .querySelector('meta[name="theme-color"]')
        ?.setAttribute("content", dark ? "#17150f" : "#faf8f2");
    };

    // `localStorage` throws in Safari's private mode and wherever storage is
    // blocked outright. A visitor who can't persist a choice should still get
    // the OS preference rather than an exception before first paint.
    const read = () => {
      try {
        return localStorage.getItem(KEY);
      } catch {
        return null;
      }
    };

    apply(read());

    // Bound once: this inline script re-runs on every view transition.
    if (!window.__themeBound) {
      window.__themeBound = true;

      window.__setTheme = (theme) => {
        try {
          if (theme) localStorage.setItem(KEY, theme);
          else localStorage.removeItem(KEY);
        } catch {
          // Not persistable: still honour the choice for this page view.
        }
        apply(theme);
        // Let a toggle re-render its label and pressed state.
        window.dispatchEvent(new CustomEvent("{{THEME_KEY}}:themechange"));
      };

      // Follow the OS for as long as the visitor hasn't chosen explicitly.
      window
        .matchMedia("(prefers-color-scheme: dark)")
        .addEventListener("change", () => {
          if (!read()) {
            apply(null);
            window.dispatchEvent(new CustomEvent("{{THEME_KEY}}:themechange"));
          }
        });

      // Astro's view transitions swap in the incoming page's <html>
      // attributes, which drops the class. Put it back before the new page
      // paints.
      document.addEventListener("astro:after-swap", () => apply(read()));
    }
  })();
</script>
```

### `src/components/layouts/base.layout.astro`

```astro
---
// Modules
import { ClientRouter, fade } from "astro:transitions";

// Styles
import "@/styles/global.css";

// Components
import Theme from "@/components/theme.astro";

// Config
import { SITE_NAME, URL_WEBSITE } from "@/config";

export interface Props {
  title: string;
  seo?: {
    description?: string;
    keywords?: string;
    noindex?: boolean;
    path?: string;
    image?: string;
  };
}

const { title, seo = {} } = Astro.props;

// Social share image: per-page override via `seo.image`, else the default OG
// card. Absolute URL so scrapers can resolve it.
const ogImage = `${URL_WEBSITE}${seo.image ?? "/images/og.png"}`;

// Canonical URL, also used for `og:url`. Every page passes `seo.path`; a page
// that doesn't simply gets no canonical tag, which is safer than one pointing
// at the wrong URL.
const canonical = seo.path ? `${URL_WEBSITE}${seo.path}` : "";
---

<!doctype html>
<html
  lang="en"
  transition:animate={fade({ duration: "0.25s" })}
  transition:name="root"
>
  <head>
    <title>{title}</title>

    <!-- Theme (dark mode): must come before any painted markup -->
    <Theme />

    <!-- Favicon -->
    <link rel="icon" type="image/png" href="/images/favicon.png" />
    <link rel="apple-touch-icon" href="/images/apple-touch-icon.png" />

    <!-- Headers -->
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />

    <!-- Canonical: the no-slash form, matching internal links and the sitemap -->
    {canonical && <link rel="canonical" href={canonical} />}

    <!-- SEO -->
    {seo.description && <meta name="description" content={seo.description} />}
    {seo.keywords && <meta name="keywords" content={seo.keywords} />}
    {
      seo.noindex ? (
        <meta name="robots" content="noindex" />
      ) : (
        <meta name="robots" content="max-image-preview:large" />
      )
    }

    {
      seo.description && (
        <>
          <meta property="og:type" content="website" />
          <meta property="og:site_name" content={SITE_NAME} />
          <meta property="og:locale" content="en_GB" />
          <meta property="og:title" content={title} />
          <meta property="og:description" content={seo.description} />
          <meta property="og:url" content={canonical} />
          <meta property="og:image" content={ogImage} />
          <meta name="twitter:card" content="summary_large_image" />
          <meta name="twitter:title" content={title} />
          <meta name="twitter:description" content={seo.description} />
          <meta name="twitter:image" content={ogImage} />
        </>
      )
    }

    <!-- Per-page <head> extras, e.g. JSON-LD -->
    <slot name="head" />
  </head>
  <body>
    <slot />

    <ClientRouter />
  </body>
</html>
```

### `src/components/page.astro`

```astro
---
// Components
import Header from "@/components/header.astro";
import Footer from "@/components/footer.astro";

export interface Props {
  withHeader?: boolean;
  withFooter?: boolean;
}

const { withHeader = false, withFooter = false } = Astro.props;
---

<div class="w-full flex flex-col">
  {withHeader && <Header />}

  <main
    class="max-w-[1280px] w-full flex flex-col mx-auto px-6 sm:px-8 pt-12 md:pt-16 pb-8 md:pb-12 space-y-24 md:space-y-36"
  >
    <slot />

    {withFooter && <Footer />}
  </main>
</div>
```

### `src/components/container.astro`

```astro
<div class="max-w-[1280px] w-full flex flex-col mx-auto px-6 sm:px-8 space-y-8">
  <slot />
</div>
```

### `src/components/header.astro`

```astro
---
// Components
import Container from "@/components/container.astro";

// Config
import { SITE_NAME } from "@/config";
---

<header class="w-full border-b border-line">
  <Container>
    <nav class="flex items-center justify-between py-4">
      <a href="/" class="font-display font-black text-xl tracking-tight">
        {SITE_NAME}
      </a>
    </nav>
  </Container>
</header>
```

### `src/components/footer.astro`

```astro
---
// Config
import { SITE_NAME } from "@/config";

const year = new Date().getFullYear();
---

<footer class="border-t border-line pt-8 text-sm text-muted">
  <p>© {year} {SITE_NAME}</p>
</footer>
```

### `src/pages/index.astro`

```astro
---
// Layouts
import BaseLayout from "@/components/layouts/base.layout.astro";

// Partials
import Page from "@/components/page.astro";

// Config
import { SITE_NAME } from "@/config";

const seo = {
  path: "/",
  description: `${SITE_NAME}: hello world.`,
};
---

<BaseLayout title={SITE_NAME} seo={seo}>
  <Page withHeader withFooter>
    <section class="flex flex-col items-start gap-6">
      <h1 class="font-display font-black text-3xl md:text-5xl tracking-tight">
        Hello, world.
      </h1>
      <p class="text-muted text-lg max-w-140">
        {SITE_NAME} is up and running.
      </p>
    </section>
  </Page>
</BaseLayout>
```

### `src/pages/404.astro`

```astro
---
// Layouts
import BaseLayout from "@/components/layouts/base.layout.astro";

// Partials
import Page from "@/components/page.astro";

// Config
import { SITE_NAME } from "@/config";

const seo = { path: "/404", noindex: true };
---

<BaseLayout title={`${SITE_NAME} — page not found`} seo={seo}>
  <Page withHeader withFooter>
    <section class="flex flex-col items-start gap-6">
      <p class="font-medium text-accent text-sm tracking-[0.2em]">404</p>
      <h1 class="font-display font-black text-3xl md:text-5xl tracking-tight">
        Page not found.
      </h1>
      <p class="text-muted text-lg max-w-140">
        The page you are looking for does not exist or has moved.
      </p>
      <a
        href="/"
        class="rounded-lg bg-accent text-accent-fg font-medium px-6 py-3 hover:opacity-90 transition-opacity"
      >
        Back home
      </a>
    </section>
  </Page>
</BaseLayout>
```

### `src/pages/500.astro`

```astro
---
// Layouts
import BaseLayout from "@/components/layouts/base.layout.astro";

// Partials
import Page from "@/components/page.astro";

// Config
import { SITE_NAME } from "@/config";

const seo = { path: "/500", noindex: true };
---

<BaseLayout title={`${SITE_NAME} — something went wrong`} seo={seo}>
  <Page withHeader withFooter>
    <section class="flex flex-col items-start gap-6">
      <p class="font-medium text-danger text-sm tracking-[0.2em]">500</p>
      <h1 class="font-display font-black text-3xl md:text-5xl tracking-tight">
        Something went wrong.
      </h1>
      <p class="text-muted text-lg max-w-140">
        We hit an error loading this page. Try again in a moment.
      </p>
      <a
        href="/"
        class="rounded-lg bg-accent text-accent-fg font-medium px-6 py-3 hover:opacity-90 transition-opacity"
      >
        Back home
      </a>
    </section>
  </Page>
</BaseLayout>
```

In a fully static build, Astro prerenders this page to `/500`, but Vercel only
serves it for errors in on-demand (SSR) routes. It is in place for when such a
route is added, and that needs approval (see `CLAUDE.md`).

### `src/pages/robots.txt.ts`

```ts
// Modules
import type { APIRoute } from "astro";

// Config
import { URL_WEBSITE } from "@/config";

export const prerender = true;

export const GET: APIRoute = () => {
  const body = `User-agent: *
Allow: /

Sitemap: ${URL_WEBSITE}/sitemap-index.xml
`;

  return new Response(body, {
    headers: {
      "Content-Type": "text/plain; charset=utf-8",
    },
  });
};
```

### `public/images/`

Create the folder. Ask the user for `favicon.png`, `apple-touch-icon.png` and
`og.png` (1200×630). Until they are added, those links return 404, which is
harmless.

### `CLAUDE.md`

````markdown
# CLAUDE.md

Go through these rules before every session:

## Stack

1. This is the {{PROJECT_NAME}} website: **Astro** (static `output: "static"`) + **Tailwind CSS v4** + **TypeScript**, deployed on **Vercel** via the `@astrojs/vercel` adapter.
2. Blog posts and legal documents are Astro **content collections**: markdown lives under `src/content/` and `src/documents/`. Add content there, not as ad hoc pages.
3. Fonts come from `@fontsource-variable/dm-sans`; use the existing font setup rather than pulling in new families.

## Code Style

1. TypeScript is strict; no `any` unless justified with a comment. Prefer explicit types on exported functions and component props.
2. Use named exports; avoid default exports except where a framework requires them.
3. One component per file; colocate component-specific helpers with it.
4. Style with Tailwind utility classes; reuse the tokens and patterns already in `src/styles/`. Don't introduce a parallel styling approach.
5. Handle errors explicitly; no silent catches. Surface failures to the caller or the UI rather than swallowing them.
6. Beyond linter rules: no dead code, no commented-out blocks left behind, no console logs in committed code.
7. ALWAYS honor ESLINT and Prettier configurations

## Architecture

1. Read `docs/architecture.md` before structural work; keep it current when you add or move things.
2. Respect the existing structure: components (`src/components/`, layouts under `layouts/`), pages and API routes (`src/pages/`), content (`src/content/`, `src/documents/`), shared config (`src/config.ts`), and types (`src/types/`) each live in their designated place. Do not scatter files.
3. If a task implies a new top-level area, propose the location first rather than inventing one.

## Environment & config

1. Env is loaded per-environment via `env-cmd`: `bun run start:dev` / `bun run start:prod` to run, `bun run build:dev` / `bun run build:prod` to build. Do not hardcode env-specific values.
2. Deploy is a static build on Vercel (`@astrojs/vercel` adapter, `output: "static"`); do not change the build output mode or add SSR routes without approval.

## Scope

1. Do only what's asked. Do not perform out-of-scope refactors; propose them instead.
2. If a task implies broader changes, flag it and wait rather than expanding the work unprompted.
3. State a better approach once if you see one, then do what was asked.

## Tooling

1. Respect the Husky hook (`.husky/`); never bypass with `--no-verify` unless asked. `pre-push` runs `bun run lint` and `bun run tsc`.
2. Package manager is **Bun** (`bun.lock`); install with `bun install`. No other package manager.

## Git workflow

1. Work directly on `main`. No feature branches and no pull requests.
2. Before starting any new work, sync with `git pull --rebase` so you're on top of the latest `main`. DO NOT create merge commits; if a push is rejected, `git pull --rebase` and push again.
3. Commit at each logically complete unit of work, grouped by scope. Don't commit after every file save, and don't bundle unrelated changes into one commit. Prefer several focused commits over one large one.
4. NEVER push without asking first. Confirm with the user before every push, even when an earlier push in the same session was approved. Pushes go straight to `main`, and every push to `main` deploys.
5. Prefix every message with `feat:`, `fix:`, `chore:`, `ci:`, or `docs:` per the change type.
6. Keep each message to a single line. If it needs more than one line, the change is too big; split it into multiple commits.

## Testing

1. Leave all the testing and verifications to the user. Your job is to make the changes not testing.
2. NEVER spin up any dev servers for testing or try to kill existing ones.
3. REFRAIN from testing unless specifically asked.
4. Do not spend too much time trying to test something.

## Memories

1. ALWAYS begin sessions by reading `MEMORY.md`.
2. `MEMORY.md` holds evolving context, decisions, and preferences. It supplements this file; it does NOT override the safety and infrastructure rules here (secrets, env/deploy config, git workflow). If `MEMORY.md` ever conflicts with those, this file wins and you flag the conflict.
3. Only add durable things to `MEMORY.md`: a decision, a standing preference, or a project fact worth remembering across sessions. Do NOT log one-off instructions, task-specific details, or conversational asides.
4. Before adding, check `MEMORY.md` for an existing entry on the topic; update it in place rather than appending a duplicate.
5. Keep entries concise, one line where possible. `MEMORY.md` is a reference, not a transcript.

## Documentation

1. We want to maintain an internal documentation for the project at `docs/`.
2. Write markdown files for each feature, the tooling we use, problems worth documenting about.
````

### `MEMORY.md`

```markdown
# Memory.md

## Environment & config
- `.env*` files (`.env.development`, `.env.production`) are intentionally tracked/committed. Do NOT propose gitignoring them; commit env changes like any other file.
- Prod builds run `bun run build:prod` → `env-cmd -f .env.production`, so the committed `.env.production` IS the prod env source. To gate something to prod, set its var only in `.env.production`.

## Product & messaging

## Tools & features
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
# {{PROJECT_NAME}} website — documentation

Internal documentation for the {{PROJECT_NAME}} website. Start here, then read the
file that matches what you're working on. Keep these docs current when you change
what they describe (see [CLAUDE.md](../CLAUDE.md) → Documentation).

Stack: **Astro** (static, `output: "static"`) + **Tailwind CSS v4** + **TypeScript**,
deployed on **Vercel** (`@astrojs/vercel` adapter). Package manager is **Bun** (`bun.lock`).

## Documentation index

| Doc                                        | Read it when…                                                                  |
| ------------------------------------------ | ------------------------------------------------------------------------------ |
| [architecture.md](architecture.md)         | You need the big picture: directory layout, rendering model, layouts, routing. |
| [build-deploy-env.md](build-deploy-env.md) | Running locally, env config, the Vercel build, or the Husky pre-push hook.     |

## Conventions at a glance

- **Import alias:** `@/*` → `src/*` (see `tsconfig.json`). Astro files group imports
  under `// Modules`, `// Components`, `// Layouts`, `// Partials`, `// Config`, `// Data` comments.
- **One component per file**; colocate component-specific helpers with it.
- **Styling is Tailwind-only**, driving CSS variables defined in
  `src/styles/global.css`. Don't introduce a parallel styling approach.
- **Config is centralised** in `src/config.ts` (URLs, product name, copy constants).
- See [CLAUDE.md](../CLAUDE.md) for code-style and git workflow rules.
```

### `docs/architecture.md`

````markdown
# Architecture

Read this before any structural work, and keep it current when you add or move
things (per [CLAUDE.md](../CLAUDE.md)).

## Directory layout

```
src/
  components/            Reusable .astro components
    layouts/             Full-page <html> shells
      base.layout.astro  General pages: <head>, SEO meta, canonical, theme, view transitions
    theme.astro          Dark-mode bootstrap: inline, blocking, head of every layout
    page.astro           Inner wrapper: optional Header/Footer + <main> container
    container.astro      Bare max-width centring wrapper
    header.astro         Site header
    footer.astro         Site footer
  config.ts              Central config: URLs, product name
  pages/                 Routes (see "Routing" below)
  styles/
    global.css           Tailwind import + design tokens + shared CSS
  types/declarations/
    env.d.ts             import.meta.env typings
    theme.d.ts           window.__setTheme typings
public/
  images/                Static assets served as-is (favicon, OG card)
```

Designated homes for things not created yet: `src/content/` (content collections,
schemas in `src/content.config.ts`), `src/documents/` (legal `*.doc.md`),
`src/data/` (single-source-of-truth data files), `src/plugins/` (remark/build
plugins), `src/assets/images/` (build-optimised images). If a task implies a new
top-level area, propose the location first.

## Rendering model

`output: "static"` with the `@astrojs/vercel` adapter: every route is prerendered
at build time and served by Vercel. There are no SSR routes; adding one needs
approval.

`src/config.ts` reads env vars through `getVariable`, which checks `process.env`
first and falls back to `import.meta.env`. Every value it exposes is public.

## Page composition

1. **Layout** (`base.layout.astro`) owns `<html>` and `<head>`: title, favicon,
   canonical link, SEO and Open Graph meta (from an optional `seo` prop:
   `{ description, keywords, noindex, path, image }`), the theme bootstrap, a
   `head` named slot, and `<ClientRouter />`.
2. **`page.astro`** renders `<main>`; `withHeader` / `withFooter` toggle the
   shared header and footer.
3. **Page content**: the route file's own markup.

```astro
<BaseLayout title="… — {{PROJECT_NAME}}" seo={seo}>
  <Page withHeader withFooter>
    <!-- sections -->
  </Page>
</BaseLayout>
```

## Routing

| Route                                  | File            | Notes                                                    |
| -------------------------------------- | --------------- | -------------------------------------------------------- |
| `/`                                    | `index.astro`   | Hello world.                                             |
| `/404`                                 | `404.astro`     | `noindex`; Vercel serves it for unknown paths.           |
| `/500`                                 | `500.astro`     | `noindex`; only served for errors in on-demand routes.   |
| `/robots.txt`                          | `robots.txt.ts` | Points at the sitemap.                                   |
| `/sitemap-index.xml`, `/sitemap-0.xml` | `@astrojs/sitemap` | Generated; 404/500 excluded, trailing slashes stripped. |

## Cross-cutting behaviours

- **View transitions:** the layout renders `<ClientRouter />` and fades the root.
  Client scripts run on `astro:page-load` (first load and every client-side
  navigation), not `DOMContentLoaded`.
- **Dark mode:** `theme.astro` sets `.dark` on `<html>` before first paint and
  re-applies it on `astro:after-swap`. Colours are a token remap in
  `global.css` (`:root.dark`), so use the tokens (`bg-bg`, `text-muted`,
  `bg-accent`…) rather than raw colours. `window.__setTheme("light" | "dark" | null)`
  is the only way to change the theme.
- **Canonical URLs** have no trailing slash (`trailingSlash: "never"`); every
  page passes `seo.path`.
````

### `docs/build-deploy-env.md`

````markdown
# Build, deploy & environment

## Package manager

**Bun** only (`bun.lock`), declared via `packageManager` (`bun@1.4.4`). Install
with `bun install`; run scripts with `bun run <script>`.

`bunfig.toml` sets `env = false`, so Bun never auto-loads `.env*` files itself.
`env-cmd` is the only thing that loads them, which keeps prod-only values in
`.env.production` out of dev runs.

## Scripts (`package.json`)

| Script               | What it does                                                          |
| -------------------- | --------------------------------------------------------------------- |
| `bun run start:dev`  | `env-cmd -f .env.development astro dev`: local dev server (port 4321). |
| `bun run start:prod` | Dev server with production env.                                       |
| `bun run build:dev`  | `astro build` with development env.                                   |
| `bun run build:prod` | `astro build` with production env; used by the Vercel build.          |
| `bun run lint`       | `eslint . --ext ts,tsx`.                                              |
| `bun run tsc`        | Type-check only (`noEmit`).                                           |
| `bun run astro`      | Passthrough to the Astro CLI.                                         |

`postinstall` runs `husky`, which installs the git hooks.

## Environment variables

Read centrally in `src/config.ts` through `getVariable(key)`. Typings are in
`src/types/declarations/env.d.ts`; add a var there when you add it to the env files.

| Var                  | Scope  | Purpose                                         |
| -------------------- | ------ | ----------------------------------------------- |
| `PUBLIC_URL_WEBSITE` | public | This site's base URL (canonical/OG, sitemap).   |
| `PUBLIC_URL_APP`     | public | The companion app's URL.                        |

`.env.development` and `.env.production` are **intentionally committed**
(`.gitignore` excludes only `.env` and `.env.local`). To make a value prod-only,
set it only in `.env.production`.

## Deploy (Vercel)

- Static build (`output: "static"`) with the `@astrojs/vercel` adapter, which
  writes `.vercel/output/` (Build Output API).
- In the Vercel project, set the build command to `bun run build:prod`. There is
  no plain `build` script. Vercel detects Bun from `bun.lock`.
- No Vercel env vars are needed: the build loads the committed `.env.production`.
- `trailingSlash: "never"` makes the adapter redirect `/foo/` to `/foo`. Unknown
  paths get `404.html` with a 404 status.
- Redirects go in the Astro config's `redirects` and become Vercel routing rules.
- Every push to `main` deploys.

## Git hooks (Husky)

`.husky/pre-push` runs `bun run lint` and `bun run tsc` (with `CI=true`). A push
fails if either fails. Don't bypass with `--no-verify` unless asked. There is no
pre-commit hook and no CI workflow.
````

---

## 4. Bootstrap commands

Run in the new, empty project folder, after writing the files in section 3:

```bash
git init -b main
```

`git init` must come before `bun install`, because the `postinstall` script runs
`husky`, which needs a git repository.

```bash
bun install
```

This writes `bun.lock` and sets `core.hooksPath` to `.husky/_`.

Then commit the scaffold in focused, single-line commits, for example:

1. `chore: scaffold Astro project with Bun, Tailwind and Vercel adapter`
   (package.json, bun.lock, bunfig.toml, astro.config.mjs, tsconfig.json,
   .gitignore, .editorconfig, env files, src/)
2. `chore: add ESLint config and Husky pre-push hook`
3. `docs: add CLAUDE.md, MEMORY.md and internal docs`

Do not push. If the user wants a remote, they add it and push themselves.

---

## 5. Acceptance checks (the user runs these)

```bash
bun run lint
```

```bash
bun run tsc
```

```bash
bun run build:dev
```

```bash
bun run start:dev
```

Expected:

- Lint and type-check pass with no errors.
- The build writes `.vercel/output/` with `index.html`, `404.html`, `500.html`,
  `robots.txt`, `sitemap-index.xml` and `sitemap-0.xml`.
- `http://localhost:4321/` shows "Hello, world.", follows the OS light/dark
  setting, and an unknown path shows the 404 page.
- A `git push` runs the pre-push hook (lint + tsc) first.
