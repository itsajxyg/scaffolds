# Build Spec — Web

**Hand this file to Claude Code in an empty directory and say "follow this build spec exactly."**
It reconstructs an opinionated React 19 + Vite + Supabase SPA starter: strict conventions,
Zod-validated env, Zustand, Tailwind v4, Vitest at 100% coverage, Husky hooks, and a
`.docs/` wiki. Dependencies install at **latest** — the structure, config, and conventions
are fixed; only version numbers float.

## Ground rules for the agent

- **Package manager: bun.** No npm/yarn/pnpm.
- **Install dependencies at `@latest`.** Do not copy version numbers from this spec (there are none in the install commands).
- **Adapt, don't fight, newer majors.** If a latest dependency changed a config API (ESLint flat config, Tailwind, Vite, react-router, etc.), adjust that config file to the new API while preserving the *intent* and the conventions. The finish line is: `bun run lint`, `bun run tsc`, and `bun run test` all pass clean.
- **Reproduce every file below verbatim** (except where a newer major forces a change).
- **Do the verification step.** It also generates the test snapshots.
- Work top to bottom; the ordering matters (`package.json` before install, git before husky).

---

## Step 1 — Initialize git

```bash
git init
```

## Step 2 — Package manager (bun)

This starter uses **bun**. Bun installs peer dependencies automatically and doesn't hard-fail on the peer conflicts npm's strict resolver hits, so no `.npmrc`/`legacy-peer-deps` file is needed. The lockfile is `bun.lock` — commit it.

## Step 3 — `package.json` (metadata, scripts, lint-staged)

Create `package.json` with this. Leave `dependencies`/`devDependencies` out for now — Step 4 fills them at latest.

```json
{
  "name": "app",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "preview": "vite preview",
    "start:dev": "env-cmd -f .env.development -- vite",
    "build:dev": "env-cmd -f .env.development -- vite build",
    "start:prod": "env-cmd -f .env.production -- vite",
    "build:prod": "env-cmd -f .env.production -- vite build",
    "test": "vitest --coverage",
    "prepare": "husky",
    "lint": "eslint .",
    "tsc": "tsc"
  },
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md,css,html}": "prettier --write"
  }
}
```

## Step 4 — Install dependencies (latest)

```bash
# Runtime
bun add @supabase/supabase-js @tailwindcss/vite luxon nanoid react react-dom react-router tailwindcss zod zustand

# Dev
bun add -d @testing-library/dom @testing-library/jest-dom @testing-library/react @types/luxon @types/node @types/react @types/react-dom @typescript-eslint/eslint-plugin @typescript-eslint/parser @vitejs/plugin-react @vitest/coverage-v8 autoprefixer env-cmd eslint eslint-config-prettier eslint-plugin-prettier eslint-plugin-react globals husky jsdom lint-staged prettier typescript vite vitest
```

> The `prepare` script runs `husky` on install; that's fine even before hooks exist. Husky hooks are written in Step 9.

## Step 5 — Config files

### `vite.config.ts`

```ts
// Modules
import path from "path";
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "src"),
    },
  },
  test: {
    globals: true,
    environment: "jsdom",
    env: {
      VITE_APP_SUPABASE_PROJECT_URL: "https://test.supabase.co",
      VITE_APP_SUPABASE_PROJECT_KEY: "test-key",
    },
    coverage: {
      enabled: true,
      include: ["src/**/*.{ts,tsx}"],
      exclude: ["src/main.tsx", "src/**/*.d.ts", "src/types/**"],
      reporter: ["text", "json", "html"],
      provider: "v8",
    },
  },
});
```

### `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "useDefineForClassFields": true,
    "lib": ["DOM", "DOM.Iterable", "ESNext"],
    "allowJs": false,
    "skipLibCheck": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "ESNext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "paths": {
      "@/*": ["./src/*"]
    },
    "types": ["vitest/globals"]
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

### `tsconfig.node.json`

```json
{
  "compilerOptions": {
    "composite": true,
    "module": "ESNext",
    "moduleResolution": "bundler",
    "allowSyntheticDefaultImports": true
  },
  "include": ["vite.config.ts"]
}
```

### `eslint.config.js`

```js
// Modules
import tsParser from "@typescript-eslint/parser";
import tsPlugin from "@typescript-eslint/eslint-plugin";
import react from "eslint-plugin-react";
import prettier from "eslint-plugin-prettier";
import prettierConfig from "eslint-config-prettier";
import globals from "globals";

export default [
  {
    ignores: ["dist", "coverage", "node_modules"],
  },
  {
    files: ["**/*.{ts,tsx}"],
    languageOptions: {
      parser: tsParser,
      ecmaVersion: 2021,
      sourceType: "module",
      parserOptions: {
        ecmaFeatures: { jsx: true },
      },
      globals: {
        ...globals.browser,
        ...globals.es2021,
        ...globals.node,
        // Vitest
        describe: "readonly",
        it: "readonly",
        test: "readonly",
        expect: "readonly",
        vi: "readonly",
        beforeAll: "readonly",
        beforeEach: "readonly",
        afterAll: "readonly",
        afterEach: "readonly",
      },
    },
    plugins: {
      "@typescript-eslint": tsPlugin,
      react,
      prettier,
    },
    settings: {
      react: { pragma: "React", version: "detect" },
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
      "no-undef": "error",
      "no-undef-init": "error",
      "no-unused-vars": "off",
      "no-use-before-define": "error",

      // Stylistic (non-formatting; formatting is left to Prettier)
      "max-depth": ["error", 3],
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

      // Typescript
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

### `prettier.config.js`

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

### `.editorconfig`

```
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
indent_style = space
indent_size = 2
```

### `.nvmrc`

```
24
```

### `.gitattributes`

```
# Normalize line endings to LF on checkin (matches .editorconfig + ESLint `linebreak-style: unix`)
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

### `.gitignore`

```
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
yarn.lock

coverage

.env
.env.local

# Editor directories and files
.vscode/*
!.vscode/extensions.json
!.vscode/snippets.code-snippets
.idea
.DS_Store
*.suo
*.ntvs*
*.njsproj
*.sln
*.sw?
```

### `.env.development`

```
# Environment
VITE_APP_ENVIRONMENT="development"

# Supabase
VITE_APP_SUPABASE_PROJECT_URL=""
VITE_APP_SUPABASE_PROJECT_KEY=""
```

### `.env.production`

```
# Environment
VITE_APP_ENVIRONMENT="production"

# Supabase
VITE_APP_SUPABASE_PROJECT_URL=""
VITE_APP_SUPABASE_PROJECT_KEY=""
```

### `vercel.json`

SPA fallback for react-router's `BrowserRouter`: Vercel serves real files first (the built
assets, `index.html`), and rewrites every other path to `index.html` so client-side routes
resolve on hard refresh and deep links instead of 404ing.

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

### `index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <title>Starter</title>

    <!-- Favicon -->
    <link
      rel="favicon"
      href="/assets/images/favicon.png"
    />
    <link
      rel="shortcut icon"
      href="/assets/images/favicon.png"
    />
    <link
      rel="bookmark"
      href="/assets/images/favicon.png"
    />

    <!-- Fonts -->
    <link
      rel="preconnect"
      href="https://fonts.googleapis.com"
    />
    <link
      rel="preconnect"
      href="https://fonts.gstatic.com"
      crossorigin
    />
    <link
      rel="stylesheet"
      href="https://fonts.googleapis.com/css2?family=DM+Sans:400,600,800&display=swap"
    />
    <link
      rel="stylesheet"
      href="https://fonts.googleapis.com/css2?family=Fraunces:400,600,800&display=swap"
    />

    <!-- Headers -->
    <meta charset="utf-8" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1, shrink-to-fit=no"
    />
  </head>
  <body>
    <!-- No JS -->
    <noscript>You need to enable JavaScript to run this app.</noscript>

    <!-- App -->
    <div id="root"></div>

    <!-- Scripts -->
    <script
      type="module"
      src="/src/main.tsx"
    ></script>
  </body>
</html>
```

## Step 6 — Source tree

### `src/main.tsx`

```tsx
// Modules
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router";

// Styles
import "./main.css";

// Components
import { AppRouter } from "@/components/app-router";

// Create Root
const app = createRoot(document.getElementById("root") as HTMLElement);

// Render
app.render(
  <BrowserRouter>
    <AppRouter />
  </BrowserRouter>,
);
```

### `src/main.css`

```css
@import "tailwindcss";

@theme {
  /* Fonts */
  --font-sans: "DM Sans", sans-serif;
  --font-display: "Fraunces", sans-serif;
}
```

### `src/components/app-router.tsx`

```tsx
// Modules
import React from "react";
import { Route, Routes } from "react-router";

// Common
import { appConfig } from "@/common/configs.common";

// Stores
import { useAuthStore } from "@/stores/auth.store";

// Types
type AppRouterUiProps = {
  isAppReady: boolean;
  isLoggedIn: boolean;
};
type AppRouterProps = {};

// Component: UI
export const AppRouterUi: React.FC<AppRouterUiProps> = ({
  isAppReady,
  isLoggedIn,
}) => {
  // Render
  if (!isAppReady) {
    return (
      <div className="w-dvw h-dvh flex items-center justify-center">
        <div className="w-48 flex flex-col items-center justify-center">
          <p className="mb-6">{appConfig.appName}</p>
        </div>
      </div>
    );
  }

  if (!isLoggedIn) {
    return (
      <div className="w-dvw h-dvh flex">
        <Routes>
          <Route
            path="/"
            element="Public Page"
          />
        </Routes>
      </div>
    );
  }

  return (
    <div className="w-dvw h-dvh flex">
      <Routes>
        <Route
          path="/"
          element="Protected Page"
        />
      </Routes>
    </div>
  );
};

// Component: Logic
export const AppRouter: React.FC<AppRouterProps> = () => {
  // Stores
  const authStore = useAuthStore();

  // Effects
  React.useEffect(() => {
    setTimeout(() => {
      authStore.setIsAppReady(true);
      authStore.setIsLoggedIn(true);
    }, 1000);
  }, []);

  // Render
  return (
    <AppRouterUi
      isAppReady={authStore.isAppReady}
      isLoggedIn={authStore.isLoggedIn}
    />
  );
};
```

### `src/components/shared/if.shared.tsx`

```tsx
// Modules
import React from "react";

// Types
type IfProps = {
  condition: boolean;
  renderWhenTrue?: React.ReactNode;
  renderWhenFalse?: React.ReactNode;
  children?: React.ReactNode;
};

// Component
export const If: React.FC<IfProps> = ({
  condition,
  renderWhenTrue,
  renderWhenFalse,
  children,
}) => {
  // Render
  if (condition) {
    return <>{renderWhenTrue ?? children}</>;
  }

  return <>{renderWhenFalse}</>;
};
```

### `src/common/configs.common.ts`

```ts
// Modules
import { z } from "zod";

// Schema
const envSchema = z.object({
  VITE_APP_SUPABASE_PROJECT_URL: z.string().url(),
  VITE_APP_SUPABASE_PROJECT_KEY: z.string().min(1),
});

export const env = envSchema.parse(import.meta.env);

// App
export const appConfig = {
  appName: "Starter",
};

// Supabase
export const supabaseConfig = {
  projectKey: env.VITE_APP_SUPABASE_PROJECT_KEY,
  projectUrl: env.VITE_APP_SUPABASE_PROJECT_URL,
};
```

### `src/common/utils.common.ts`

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
```

### `src/helpers/supabase.helper.ts`

```ts
// Modules
import { createClient } from "@supabase/supabase-js";

// Common
import { supabaseConfig } from "@/common/configs.common";

// Supabase
export const supabase = createClient(
  supabaseConfig.projectUrl,
  supabaseConfig.projectKey,
);
```

### `src/helpers/analytics.helper.ts`

```ts
// Capture Error
export const captureError = (...args: unknown[]): void => {
  // eslint-disable-next-line no-console
  console.error(...args);
};

// Event
export const captureEvent = (...args: unknown[]): void => {
  // eslint-disable-next-line no-console
  console.log(...args);
};
```

### `src/stores/auth.store.ts`

```ts
// Modules
import { create } from "zustand";

// Types
type AuthStore = {
  // State
  isAppReady: boolean;
  isLoggedIn: boolean;

  // Actions
  setIsAppReady: (isAppReady: boolean) => void;
  setIsLoggedIn: (isLoggedIn: boolean) => void;
};

// Store
export const useAuthStore = create<AuthStore>()((set) => ({
  // State
  isAppReady: false,
  isLoggedIn: false,

  // Actions
  setIsAppReady: (isAppReady: boolean) => {
    return set(() => ({ isAppReady }));
  },
  setIsLoggedIn: (isLoggedIn: boolean) => {
    return set(() => ({ isLoggedIn }));
  },
}));
```

### `src/types/app.types.ts`

```ts
// Types
```

### `src/types/declarations/vite-env.d.ts`

```ts
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_APP_ENVIRONMENT: string;
  readonly VITE_APP_SUPABASE_PROJECT_URL: string;
  readonly VITE_APP_SUPABASE_PROJECT_KEY: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

### Empty-folder placeholders

Create these so the convention folders exist:

```bash
mkdir -p src/services src/components/pages
touch src/services/.gitkeep src/components/pages/.gitkeep
```

## Step 7 — Tests

Snapshots (`__snapshots__/*.snap`) are NOT written here — they generate on the first `bun run test` in Step 10.

### `src/common/__tests__/configs.common.test.ts`

```ts
// bunx vitest run src/common/__tests__/configs.common.test.ts

import { appConfig, supabaseConfig } from "@/common/configs.common";

describe("configs.common", () => {
  describe("appConfig", () => {
    it("should expose the app name", () => {
      expect(appConfig.appName).toBe("Starter");
    });
  });

  describe("supabaseConfig", () => {
    it("should expose the validated Supabase project url", () => {
      expect(supabaseConfig.projectUrl).toBe("https://test.supabase.co");
    });

    it("should expose the validated Supabase project key", () => {
      expect(supabaseConfig.projectKey).toBe("test-key");
    });
  });
});
```

### `src/common/__tests__/utils.common.test.ts`

```ts
// bunx vitest run src/common/__tests__/utils.common.test.ts

import { getRandomId, getUtcTimestamp } from "@/common/utils.common";

describe("utils.common", () => {
  describe("getUtcTimestamp", () => {
    it("should return a number", () => {
      expect(typeof getUtcTimestamp()).toBe("number");
    });

    it("should return a UTC millisecond timestamp close to now", () => {
      const before = Date.now();
      const result = getUtcTimestamp();
      const after = Date.now();

      expect(result).toBeGreaterThanOrEqual(before);
      expect(result).toBeLessThanOrEqual(after);
    });
  });

  describe("getRandomId", () => {
    it("should return a string", () => {
      expect(typeof getRandomId()).toBe("string");
    });

    it("should default to a length of 6", () => {
      expect(getRandomId()).toHaveLength(6);
    });

    it("should respect a custom length", () => {
      expect(getRandomId(12)).toHaveLength(12);
      expect(getRandomId(1)).toHaveLength(1);
    });

    it("should return an empty string for a length of 0", () => {
      expect(getRandomId(0)).toBe("");
    });

    it("should only contain lowercase alphabet characters", () => {
      expect(getRandomId(100)).toMatch(/^[a-z]+$/);
    });

    it("should produce unique values across many calls", () => {
      const ids = new Set(Array.from({ length: 100 }, () => getRandomId(10)));

      expect(ids.size).toBe(100);
    });
  });
});
```

### `src/components/__tests__/app-router.test.tsx`

```tsx
// bunx vitest run src/components/__tests__/app-router.test.tsx

import { act, render } from "@testing-library/react";
import React from "react";

import { AppRouter, AppRouterUi } from "@/components/app-router";
import { useAuthStore } from "@/stores/auth.store";

vi.mock("react-router", () => ({
  Routes: (props: { children: React.ReactNode }) => props.children,
  Route: (props: { element: React.ReactNode }) => props.element,
}));

describe("app-router", () => {
  describe("AppRouterUi", () => {
    it("should render the loading screen when the app is not ready", () => {
      const { asFragment } = render(
        <AppRouterUi
          isAppReady={false}
          isLoggedIn={false}
        />,
      );

      expect(asFragment()).toMatchSnapshot();
    });

    it("should render the public page when ready and logged out", () => {
      const { asFragment } = render(
        <AppRouterUi
          isAppReady
          isLoggedIn={false}
        />,
      );

      expect(asFragment()).toMatchSnapshot();
    });

    it("should render the protected page when ready and logged in", () => {
      const { asFragment } = render(
        <AppRouterUi
          isAppReady
          isLoggedIn
        />,
      );

      expect(asFragment()).toMatchSnapshot();
    });
  });

  describe("AppRouter", () => {
    beforeEach(() => {
      useAuthStore.setState({ isAppReady: false, isLoggedIn: false });
    });

    it("should flip to ready and logged in after the startup timeout", () => {
      vi.useFakeTimers();

      render(<AppRouter />);

      act(() => {
        vi.advanceTimersByTime(1000);
      });

      expect(useAuthStore.getState().isAppReady).toBe(true);
      expect(useAuthStore.getState().isLoggedIn).toBe(true);

      vi.useRealTimers();
    });
  });
});
```

### `src/components/shared/__tests__/if.shared.test.tsx`

```tsx
// bunx vitest run src/components/shared/__tests__/if.shared.test.tsx

import { render } from "@testing-library/react";

import { If } from "@/components/shared/if.shared";

describe("if.shared", () => {
  describe("If", () => {
    it("should render renderWhenTrue when the condition is true", () => {
      const { asFragment } = render(
        <If
          condition
          renderWhenTrue={<span>true branch</span>}
        />,
      );

      expect(asFragment()).toMatchSnapshot();
    });

    it("should render children when the condition is true and no renderWhenTrue is given", () => {
      const { asFragment } = render(
        <If condition>
          <span>child</span>
        </If>,
      );

      expect(asFragment()).toMatchSnapshot();
    });

    it("should prefer renderWhenTrue over children when both are given", () => {
      const { asFragment } = render(
        <If
          condition
          renderWhenTrue={<span>true branch</span>}
        >
          <span>child</span>
        </If>,
      );

      expect(asFragment()).toMatchSnapshot();
    });

    it("should render renderWhenFalse when the condition is false", () => {
      const { asFragment } = render(
        <If
          condition={false}
          renderWhenTrue={<span>true branch</span>}
          renderWhenFalse={<span>false branch</span>}
        />,
      );

      expect(asFragment()).toMatchSnapshot();
    });

    it("should render nothing when the condition is false and no renderWhenFalse is given", () => {
      const { asFragment } = render(<If condition={false} />);

      expect(asFragment()).toMatchSnapshot();
    });
  });
});
```

### `src/helpers/__tests__/analytics.helper.test.ts`

```ts
// bunx vitest run src/helpers/__tests__/analytics.helper.test.ts

import { captureError, captureEvent } from "@/helpers/analytics.helper";

describe("analytics.helper", () => {
  describe("captureError", () => {
    it("should forward its arguments to console.error", () => {
      const spy = vi
        .spyOn(console, "error")
        .mockImplementation(() => undefined);

      captureError("boom", 42);

      expect(spy).toHaveBeenCalledWith("boom", 42);

      spy.mockRestore();
    });
  });

  describe("captureEvent", () => {
    it("should forward its arguments to console.log", () => {
      const spy = vi.spyOn(console, "log").mockImplementation(() => undefined);

      captureEvent("event", { id: 1 });

      expect(spy).toHaveBeenCalledWith("event", { id: 1 });

      spy.mockRestore();
    });
  });
});
```

### `src/helpers/__tests__/supabase.helper.test.ts`

```ts
// bunx vitest run src/helpers/__tests__/supabase.helper.test.ts

import { createClient } from "@supabase/supabase-js";

import { supabaseConfig } from "@/common/configs.common";
import { supabase } from "@/helpers/supabase.helper";

vi.mock("@supabase/supabase-js", () => ({
  createClient: vi.fn(() => ({ from: vi.fn() })),
}));

describe("supabase.helper", () => {
  describe("supabase", () => {
    it("should create the client from the supabase config", () => {
      expect(createClient).toHaveBeenCalledWith(
        supabaseConfig.projectUrl,
        supabaseConfig.projectKey,
      );
    });

    it("should export the created client", () => {
      expect(supabase).toBeDefined();
    });
  });
});
```

### `src/stores/__tests__/auth.store.test.ts`

```ts
// bunx vitest run src/stores/__tests__/auth.store.test.ts

import { useAuthStore } from "@/stores/auth.store";

describe("auth.store", () => {
  describe("useAuthStore", () => {
    beforeEach(() => {
      useAuthStore.setState({ isAppReady: false, isLoggedIn: false });
    });

    it("should default isAppReady and isLoggedIn to false", () => {
      const state = useAuthStore.getState();

      expect(state.isAppReady).toBe(false);
      expect(state.isLoggedIn).toBe(false);
    });

    it("should set isAppReady", () => {
      useAuthStore.getState().setIsAppReady(true);

      expect(useAuthStore.getState().isAppReady).toBe(true);
    });

    it("should set isLoggedIn", () => {
      useAuthStore.getState().setIsLoggedIn(true);

      expect(useAuthStore.getState().isLoggedIn).toBe(true);
    });
  });
});
```

## Step 8 — Conventions & docs

Create the conventions file at **`.ai/claude.md`** and the `.docs/` wiki. These are reproduced in
[Appendix A](#appendix-a--aiclaudemd) and [Appendix B](#appendix-b--docs) at the end (they contain
fenced code blocks, so they're kept separate for clean copying).

## Step 9 — Husky hooks

Git is already initialized (Step 1), so husky can install its hook path:

```bash
bunx husky init
```

Then set the hook contents exactly:

**`.husky/pre-commit`**

```
bunx lint-staged
```

**`.husky/pre-push`**

```
CI=true bun run lint
CI=true bun run tsc
CI=true bun run test
```

> `bunx husky init` may append a duplicate `prepare` script or a sample `pre-commit` — ensure `package.json`'s `prepare` stays `"husky"` and the two hook files match the above.

## Step 10 — Verify & finalize

```bash
bun run lint     # must pass clean
bun run tsc      # must pass clean
bun run test     # runs Vitest with coverage; WRITES the snapshots on first run
```

All three must be green (tests: 100% coverage across statements/branches/functions/lines).
Fix any drift caused by newer dependency majors before continuing.

Then:

1. **Reconcile version numbers in docs.** `.docs/architecture.md` names specific majors ("Vite 8", "React 19", "react-router v8"). Update those to whatever actually installed, since deps floated to latest.
2. **Initial commit** (single line, no AI attribution — per rule 6):

```bash
git add -A
git commit -m "chore: scaffold project from build spec"
```

The project is now at the baseline. From here, follow `.ai/claude.md` for all conventions.

---

## Appendix A — `.ai/claude.md`

Create `.ai/claude.md` with **exactly** this content:

````markdown
# CLAUDE.md

Guidance for Claude Code (claude.ai/code) when working in this repo.

# The Basics

ALWAYS follow these unless told otherwise:

## Tooling

1. Package manager is **bun** (`bun.lock`); install with `bun install`. Bun only — no npm, yarn, or pnpm.
2. Follow ESLint config exactly, down to the semicolon — it's strict; read it before writing code.
3. Run Prettier on every file you change (if config exists).
4. Run lint, tsc, and unit tests (where available) before `git push`.
5. Respect the Husky hook (`.husky/`); never bypass with `--no-verify` unless asked.
6. Commit after any meaningful change; do NOT push unless asked. Commit message rules:
   - Prefix every message with `feat:`, `fix:`, `chore:`, `ci:`, or `docs:` per the change type.
   - Keep each message to a **single line** — if it needs more than one line, split the work into multiple commits instead.
   - NEVER add a `Co-authored-by` trailer or any Claude/AI attribution.
   - When a lot has changed, group the work into sensible, scoped commits — prefer several focused commits over one large one.

## Keeping Conventions & Docs Current

7. This file specifies **conventions only** — the rules for working in this repo. Keep it current: whenever you add or change a project-wide convention (tooling, structure, patterns, testing, etc.), update the relevant rule in the **same change**. It is the source of truth for conventions; if a change makes a rule stale, fix it here.
8. Everything project-specific — stack, architecture and data flow, configuration, auth/routing, features, guides, decisions — lives in the `.docs/` wiki, NOT in this file (see "Documentation Wiki (`.docs`)"). When a change touches any of that, update the relevant `.docs/` file in the **same change**.

## Environment Variables

9. `.env.development` and `.env.production` are committed, per-environment env files — keep both current. The scripts load them directly via `env-cmd`: `start:dev`/`build:dev` read `.env.development`, `start:prod`/`build:prod` read `.env.production`. There is no separate gitignored `.env` to copy.
10. Read all env vars from one config module (`src/common/configs.common.ts`), where they are validated with a **Zod** schema that fails fast on missing/invalid values; never read `import.meta.env`/`process.env` elsewhere. Zod is the standard for runtime validation at external boundaries (env, Supabase responses, forms).
11. When adding or removing an env var, update **both** `.env.development` and `.env.production`, and its type in the `ImportMetaEnv` interface in `src/types/declarations/vite-env.d.ts`.

## File & Folder Conventions

12. Files use `kebab-case` with role-suffixes:

- `*.shared.tsx` — reusable UI in `src/components/shared/`
- `*.store.ts` — state stores
- `*.helper.ts` — pure helpers
- `*.service.ts` — backend service calls (Supabase Edge Functions) in `src/services/`
- `*.common.ts` — shared config/constants
- `*.types.ts` — type definitions

13. Pages live under `src/components/pages/<feature>/`; services live under `src/services/`.

## Imports

14. Group imports with section comments in this order: `// Modules`, `// Styles`, `// Global Types`, `// Common`, `// Helpers`, `// Services`, `// Stores`, `// Components`, `// Shared`, `// Pages`, `// Types`. Match the surrounding file (omit any empty section).
    - `// Styles` are CSS side-effect imports (e.g. `import "./main.css"`).
    - `// Global Types` come from `src/types/app.types.ts`. Define/re-export shared types there and import from there — never from the original source module.
    - `// Common` are shared config/constants from `*.common.ts` (e.g. `@/common/configs.common`).
    - `// Types` are local types specific to the file or feature.
15. Type imports MUST use the `type` keyword: `import type { Foo } from "..."`, or `import { type Foo, bar } from "..."` when mixed.
16. Import React as a namespace: `import React from "react"` — use `React.useState`, `React.FC`, etc.

## React Component Pattern

17. Components SHOULD use the UI/Logic split pattern. The UI destructures its props inline in the parameter signature (`({ label }) => ...`) and uses the values directly (never `props.x`). The Logic component passes explicit props to the UI — never spread its own props (`{...props}`).

```tsx
// Modules
import React from "react";
// Types
type ComponentNameUiProps = {
  label: string;
};
type ComponentNameProps = {};
// Component: UI
export const ComponentNameUi: React.FC<ComponentNameUiProps> = ({ label }) => {
  return <p>{label}</p>;
};
// Component: Logic
export const ComponentName: React.FC<ComponentNameProps> = () => {
  return <ComponentNameUi label="..." />;
};
```

18. Order a component body with these section comments (omit any that are empty): `// Hooks`, `// Stores`, `// State`, `// Handlers: Logical`, `// Handlers: Render Functions`, `// Effects`, `// Local Variables`, `// Render`.

19. Name `// Handlers: Logical` by interaction type:
    - Button / tap: `onPress*` (e.g. `onPressSubmit`)
    - Form submit: `on*` (e.g. `onLogin`)
    - Value change: `onChange*` (e.g. `onChangeEmail`)
    - Modals: `onOpen*Modal` / `onClose*Modal` (e.g. `onOpenFilterModal`)

## Zustand Store Pattern

20. Stores live in `src/stores/` as `*.store.ts`. Separate `// State` from `// Actions` in both the type and the implementation; each `set` returns explicitly.

```typescript
// Modules
import { create } from "zustand";

// Types
type AuthStore = {
  // State
  isLoggedIn: boolean;

  // Actions
  setIsLoggedIn: (isLoggedIn: boolean) => void;
};

// Store
export const useAuthStore = create<AuthStore>()((set) => ({
  // State
  isLoggedIn: false,

  // Actions
  setIsLoggedIn: (isLoggedIn: boolean) => {
    return set(() => ({ isLoggedIn }));
  },
}));
```

21. Consume a store via its whole-store hook under a `// Stores` comment, assigned to a `<name>Store` variable:

```tsx
// Stores
import { useAuthStore } from "@/stores/auth.store";

// Stores
const authStore = useAuthStore();
```

## Testing

22. Every new file with testable behavior MUST get a colocated test in a `__tests__/` folder, written in the **same change** as the file — stores (`*.store.ts`), helpers (`*.helper.ts`), services, common utils (`*.common.ts`), and components (`*.shared.tsx` and page components). Aim for **≥95% coverage**, and verify with `bun run test` before pushing. (Files with nothing to exercise — pure type declarations, re-export barrels — are exempt.)
23. Pick the test style by what's under test:
    - **Components** (`*.shared.tsx`, page components): snapshot testing — render with Testing Library and assert against a snapshot, one per rendered state: `expect(asFragment()).toMatchSnapshot()`.
    - **Logic** (`*.common.ts`, `*.helper.ts`, `*.store.ts`, etc.): normal assertion-based unit tests — assert concrete return values/state, e.g. `expect(...).toBe(...)`.
24. Unit test files (`*.test.ts` / `*.test.tsx`) MUST follow this structure:
    - First line: a comment with the command to run that file: `// bunx vitest run <path>`.
    - Then imports (use the `@/` alias, sorted).
    - One top-level `describe` named after the module (e.g. `"utils.common"`).
    - One nested `describe` per exported unit, named after it.
    - One `it` per behavior, phrased `"should ..."`, with arrange/act/assert separated by blank lines.

```typescript
// bunx vitest run src/common/__tests__/utils.common.test.ts

import { getRandomId, getUtcTimestamp } from "@/common/utils.common";

describe("utils.common", () => {
  describe("getUtcTimestamp", () => {
    it("should return a number", () => {
      expect(typeof getUtcTimestamp()).toBe("number");
    });
  });

  describe("getRandomId", () => {
    it("should default to a length of 6", () => {
      expect(getRandomId()).toHaveLength(6);
    });
  });
});
```

## Supabase

25. This repo only **consumes** Supabase through the client in `src/helpers/supabase.helper.ts` — the sole backend access. Do NOT add a `supabase/` folder, `config.toml`, schema, or migration files here.
26. Supabase config, schema, and migrations live in a **separate repo** — make any database or project-config change there, never from this repo.

## Services

27. A static SPA cannot hold secrets — anything in the bundle is public (every `VITE_*` value is inlined at build time). Never put a service-role key or any third-party secret in this repo. The Supabase **anon key** is the exception: it is public by design and safe in the bundle because access is enforced server-side by Row Level Security.
28. Anything requiring a real secret goes through a **service** in `src/services/` as `*.service.ts` (one file per domain, e.g. `ai.service.ts`). A service is the ONLY place that calls a Supabase Edge Function via `supabase.functions.invoke(...)` — the function holds the secret server-side and lives in the separate Supabase repo. Validate the function's response with a **Zod** schema before returning it (external boundary — see rule 10). See [.docs/decisions/calling-private-apis.md](../.docs/decisions/calling-private-apis.md).

## Documentation Wiki (`.docs`)

29. `.docs/` is a living internal wiki — keep it current in the **same change** as the code it describes. Add a doc when you introduce something worth explaining (a feature, module, integration, workflow, or notable decision), update the relevant doc when behavior changes, and delete a doc when the thing it documents is removed. Stale docs are treated as bugs.
30. `.docs/index.md` is the wiki's table of contents. Every doc MUST be linked from it under a sensible heading; add, rename, or remove its entry whenever you add, rename, or remove a doc.
31. One topic per file, named `kebab-case.md`, grouped into subfolders by area (e.g. `.docs/features/`, `.docs/guides/`). Start each doc with an `#` H1 title and keep it concise and task-oriented.
32. Keep the two doc surfaces distinct — don't duplicate; cross-link instead:
    - **This file (`claude.md`)** — conventions only: the rules for working in the repo.
    - **`.docs/`** — everything project-specific: stack, architecture and data flow, configuration, how features work, how-to guides, and decisions.
````

---

## Appendix B — `.docs/`

### `.docs/index.md`

```markdown
# Project Wiki

Internal documentation for this project. This file is the table of contents — every
doc must be linked here. See the conventions in [.ai/claude.md](../.ai/claude.md)
("Documentation Wiki").

## Architecture

- [architecture.md](architecture.md) — stack, entry/wiring, auth & routing.

## Guides

- [guides/configuration.md](guides/configuration.md) — config module and environment variables.

## Features

_No feature docs yet._

## Decisions

- [decisions/calling-private-apis.md](decisions/calling-private-apis.md) — why private/secret APIs go through services + Supabase Edge Functions.
```

### `.docs/architecture.md`

> After install, update the version majors below ("Vite 8", "React 19", "react-router v8") to whatever actually installed.

```markdown
# Architecture

How the app is wired together. For conventions and rules, see
[.ai/claude.md](../.ai/claude.md). For configuration and environment variables, see
[guides/configuration.md](guides/configuration.md).

## Stack

- **Build/dev**: Vite 8 + `@vitejs/plugin-react` (oxc transformer). Alias `@` → `src/`.
- **UI**: React 19, **react-router v8** — import from `react-router`, NOT `react-router-dom`. `BrowserRouter` wraps `<AppRouter />` in `src/main.tsx`.
- **Styling**: Tailwind v4 via `@tailwindcss/vite`. Theme in `src/main.css` under `@theme` — fonts `--font-sans` (DM Sans) and `--font-display` (Fraunces), loaded via `<link>` tags in `index.html`.
- **State**: Zustand (`src/stores/`).
- **Validation**: Zod — env vars are validated in `src/common/configs.common.ts`; use it for any runtime boundary validation.
- **Backend**: Supabase (`@supabase/supabase-js`). Client in `src/helpers/supabase.helper.ts` — the only backend access; no REST/Axios layer. This repo only consumes Supabase; project config, schema, and migrations live in a **separate repo**.
- **Services**: `src/services/*.service.ts` wrap Supabase Edge Function calls (`functions.invoke`) for anything needing a real secret — secrets stay server-side. See [decisions/calling-private-apis.md](decisions/calling-private-apis.md).
- **Tests**: Vitest + Testing Library + jsdom, colocated in `__tests__/` folders. `bun run test` runs with coverage.

## Entry & Wiring

- `src/main.tsx` creates the React root and renders `<BrowserRouter><AppRouter /></BrowserRouter>`, importing `main.css` for global styles.

## Auth & Routing

- `src/components/app-router.tsx` gates on `useAuthStore`: while `!isAppReady`, shows a loading screen; once ready, public routes when logged out, protected routes when logged in.
- Auth is a placeholder — a `setTimeout` flips `isAppReady`/`isLoggedIn`. Wire to Supabase auth for real login.
```

### `.docs/guides/configuration.md`

```markdown
# Configuration

How configuration and environment variables are wired. For the conventions that
govern env vars, see rules 9–11 in [.ai/claude.md](../../.ai/claude.md).

## Config module

- `src/common/configs.common.ts` is the single source for config. It validates
  `import.meta.env` with a Zod schema (fails fast on missing/invalid values) and
  exposes `appConfig` and `supabaseConfig`. Never read `import.meta.env` elsewhere.

## Environment variables

- Required Supabase env vars: `VITE_APP_SUPABASE_PROJECT_URL`, `VITE_APP_SUPABASE_PROJECT_KEY`.
- `.env.development` and `.env.production` are committed, per-environment env files
  loaded directly by the scripts via `env-cmd`:
  - `start:dev` / `build:dev` → `.env.development`
  - `start:prod` / `build:prod` → `.env.production`
  - `preview` serves the last build; `test` runs Vitest with coverage.
- When adding or removing an env var, update both templates and the `ImportMetaEnv`
  interface in `src/types/declarations/vite-env.d.ts`.
```

### `.docs/decisions/calling-private-apis.md`

Create this file with the content below (it contains fenced code, so it's wrapped in a 4-backtick block here):

````markdown
# Calling private APIs from the static SPA

This app is a static, client-only React bundle: **everything shipped is public.**
Any `VITE_*` value is inlined at build time, so a real secret placed in the frontend
is a leaked secret. Obfuscation does not help — secrets must never reach the client.

## Public vs. secret

- The Supabase **anon key** is public by design. It grants nothing on its own; access
  is enforced server-side by Row Level Security (RLS). It is safe in the bundle — use
  it directly (via `src/helpers/supabase.helper.ts`) for your own data.
- **True secrets** — Supabase service-role keys, Stripe keys, third-party API keys —
  must stay server-side and never appear in this repo.

## Pattern: services → Edge Functions

Anything requiring a real secret goes through a **Supabase Edge Function** that holds
the secret and calls the private API. The SPA reaches it through a **service**:

- Services live in `src/services/` as `*.service.ts`, one file per domain (e.g.
  `ai.service.ts`).
- A service calls `supabase.functions.invoke("<fn>", { body })`. The user's auth JWT is
  attached automatically, so the function can authorize the request before using the
  secret.
- Validate the response with a Zod schema before returning it (external boundary).

Flow: **SPA → service → `functions.invoke` (JWT) → Edge Function (secret) → private API**

The Edge Functions themselves — along with Supabase config, schema, and migrations —
live in the **separate Supabase repo**, not here.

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

- Conventions: rules 25–28 in [.ai/claude.md](../../.ai/claude.md) (Supabase, Services).
- [architecture.md](../architecture.md).
````

---

## Final structure (sanity check)

```
.ai/claude.md
.docs/index.md
.docs/architecture.md
.docs/guides/configuration.md
.docs/decisions/calling-private-apis.md
.husky/pre-commit
.husky/pre-push
.editorconfig
.env.development
.env.production
.gitattributes
.gitignore
.nvmrc
eslint.config.js
index.html
package.json
prettier.config.js
tsconfig.json
tsconfig.node.json
vercel.json
vite.config.ts
src/main.tsx
src/main.css
src/common/configs.common.ts
src/common/utils.common.ts
src/common/__tests__/configs.common.test.ts
src/common/__tests__/utils.common.test.ts
src/components/app-router.tsx
src/components/__tests__/app-router.test.tsx
src/components/pages/.gitkeep
src/components/shared/if.shared.tsx
src/components/shared/__tests__/if.shared.test.tsx
src/helpers/analytics.helper.ts
src/helpers/supabase.helper.ts
src/helpers/__tests__/analytics.helper.test.ts
src/helpers/__tests__/supabase.helper.test.ts
src/services/.gitkeep
src/stores/auth.store.ts
src/stores/__tests__/auth.store.test.ts
src/types/app.types.ts
src/types/declarations/vite-env.d.ts
```

Snapshots under `src/**/__tests__/__snapshots__/*.snap` are generated by the first test run.
