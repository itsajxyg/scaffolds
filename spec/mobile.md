# Build Spec — Mobile

**Hand this file to Claude Code in an empty directory and say "follow this build spec exactly."**
It reconstructs an opinionated **Expo (React Native) + TypeScript** app starter: strict
conventions, React Navigation, NativeWind (Tailwind), Zustand, Supabase, a UI/Logic
component split, jest-expo at 100% coverage, Husky hooks, EAS, and a
`.docs/` wiki. Dependencies install at **latest** (native modules via `expo install`, so
they stay SDK-aligned) — the structure, config, and conventions are fixed; only version
numbers float.

## Ground rules for the agent

- **Package manager: bun.** No npm/yarn/pnpm. Node 24 is the runtime (Expo/Metro run on Node).
- **Native/Expo modules install via `bunx expo install`** so their versions match the Expo SDK. Pure JS libraries install at `@latest` with `bun add`.
- **Adapt, don't fight, newer majors.** If a latest dependency changed a config API (ESLint flat config, NativeWind, reanimated, react-navigation, etc.), adjust that config file to the new API while preserving the *intent* and the conventions. The finish line is: `bun run lint`, `bun run tsc`, and `bun run test` all pass clean, and the app bundles (`bunx expo export`).
- **A few deps are intentionally pinned** because the current Expo/React-Native ecosystem lags: **ESLint `^9`** (10 breaks `eslint-plugin-react`), **jest `^29`** (jest-expo is built on 29), **tailwindcss `^3`** (NativeWind v4 targets Tailwind 3). Keep these majors.
- **Reproduce every file below verbatim** (except where a newer major forces a change).
- **Do the verification step.**
- Work top to bottom; the ordering matters (scaffold before installs, git before husky).

---

## Step 1 — Scaffold the Expo app

Create the app with the blank-TypeScript template (this also generates the `assets/`
icons and `git init`s):

```bash
bunx create-expo-app@latest . --template blank-typescript
```

Then remove the files this spec replaces (keep the generated `assets/`):

```bash
rm -f App.tsx index.ts app.json AGENTS.md CLAUDE.md LICENSE
```

- `App.tsx` / `index.ts` → replaced by `src/app.tsx` (Step 6).
- `app.json` → replaced by `app.config.ts` (Step 5).
- `AGENTS.md` / `CLAUDE.md` → not used; the conventions live in `.ai/claude.md` (Step 8).
- `LICENSE` → removed; add your own license later if you need one.

## Step 2 — Package manager (bun)

This starter uses **bun**. Bun installs peer dependencies automatically and doesn't hard-fail on the peer conflicts npm's strict resolver hits (e.g. `jest-expo`'s `@react-native/jest-preset`), so no `.npmrc`/`legacy-peer-deps` file is needed. The lockfile is `bun.lock` — commit it.

## Step 3 — `package.json` (metadata, scripts, lint-staged)

Overwrite the generated `package.json` scripts + add `lint-staged`. Keep `main` pointing at
the new entry. Leave `dependencies`/`devDependencies` for Step 4.

```json
{
  "name": "expo-template",
  "version": "1.0.0",
  "main": "src/app.tsx",
  "private": true,
  "scripts": {
    "start": "expo start",
    "start:dev": "NODE_ENV=development expo start",
    "start:prod": "NODE_ENV=production expo start",
    "web": "expo start --web",
    "ios": "expo run:ios",
    "android": "expo run:android",
    "ios:dev": "NODE_ENV=development expo run:ios",
    "android:dev": "NODE_ENV=development expo run:android",
    "prebuild:dev": "NODE_ENV=development expo prebuild",
    "prebuild:prod": "NODE_ENV=production expo prebuild",
    "test": "jest",
    "lint": "eslint .",
    "tsc": "tsc --noEmit",
    "format": "prettier --write .",
    "prepare": "husky"
  },
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md,css,html}": "prettier --write"
  }
}
```

## Step 4 — Install dependencies

```bash
# Native / Expo modules (expo install keeps them SDK-aligned)
bunx expo install \
  @react-navigation/native @react-navigation/native-stack @react-navigation/bottom-tabs \
  react-native-screens react-native-safe-area-context react-native-svg react-native-url-polyfill \
  @react-native-async-storage/async-storage \
  @expo-google-fonts/dm-sans @expo-google-fonts/fraunces \
  expo-splash-screen expo-network expo-build-properties expo-image expo-system-ui \
  nativewind react-native-reanimated react-native-worklets

# Pure JS runtime
bun add @supabase/supabase-js @tabler/icons-react-native luxon nanoid zod zustand

# jest-expo + babel-preset-expo (SDK-aligned, dev)
bunx expo install --dev jest-expo babel-preset-expo

# Dev tooling (bun). Note the pins: eslint ^9, jest ^29, tailwindcss ^3.
bun add -d \
  eslint@^9 jest@^29 tailwindcss@^3.4 \
  @react-native/jest-preset \
  @testing-library/react-native react-test-renderer test-renderer \
  @types/jest @types/luxon @types/node \
  @typescript-eslint/eslint-plugin @typescript-eslint/parser \
  eslint-config-expo eslint-config-prettier eslint-plugin-prettier eslint-plugin-react globals \
  husky lint-staged prettier prettier-plugin-tailwindcss \
  react-native-svg-transformer ts-node
```

> **Why these:** `nativewind` (Tailwind for RN) pulls `react-native-css-interop`, whose
> runtime `require()`s `react-native-reanimated` — so reanimated **and** its
> `react-native-worklets` companion must be installed (and wired in babel, Step 5).
> `@react-native/jest-preset` is a peer of `jest-expo` that bun installs
> automatically. `test-renderer` (`^1`) is a peer of `@testing-library/react-native` v14.
> `ts-node` lets Jest read the TypeScript `jest.config.ts`. Match `react-test-renderer` to
> your installed React version.

> The `prepare` script runs `husky` on install; that's fine even before hooks exist. Hooks
> are written in Step 9.

## Step 5 — Config files

### `.nvmrc`

```
24
```

### `babel.config.js`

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

### `metro.config.js`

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

### `tailwind.config.js`

```js
/** @type {import('tailwindcss').Config} */

module.exports = {
  content: ["./src/**/*.{ts,tsx}"],
  presets: [require("nativewind/preset")],
  theme: {
    extend: {
      fontFamily: {
        "sans-regular": ["DMSans_400Regular"],
        "sans-medium": ["DMSans_500Medium"],
        "sans-semibold": ["DMSans_600SemiBold"],
        "sans-bold": ["DMSans_700Bold"],
        "sans-black": ["DMSans_900Black"],
        "display-black": ["Fraunces_900Black"],
      },
    },
  },
  plugins: [],
};
```

### `global.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### `nativewind-env.d.ts`

NativeWind generates this at the repo root; keep it committed.

```ts
/// <reference types="nativewind/types" />

// NOTE: This file should not be edited and should be committed with your source code. It is generated by NativeWind.
```

### `tsconfig.json`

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
  "include": ["**/*.ts", "**/*.tsx", "nativewind-env.d.ts"]
}
```

### `eslint.config.mjs`

```js
// Modules
import expoConfig from "eslint-config-expo/flat.js";
import prettier from "eslint-plugin-prettier";
import prettierConfig from "eslint-config-prettier";

export default [
  ...expoConfig,
  {
    ignores: ["dist", "coverage", "node_modules", ".expo"],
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

### `prettier.config.mjs`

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

### `.gitattributes`

```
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

### `.gitignore`

Keep the generated Expo `.gitignore` and add a `coverage/` entry. Full file:

```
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
```

### `.env.development`

```
# Environment
EXPO_PUBLIC_APP_ENVIRONMENT="development"

# Supabase
EXPO_PUBLIC_SUPABASE_PROJECT_URL=""
EXPO_PUBLIC_SUPABASE_PROJECT_KEY=""
```

### `.env.production`

```
# Environment
EXPO_PUBLIC_APP_ENVIRONMENT="production"

# Supabase
EXPO_PUBLIC_SUPABASE_PROJECT_URL=""
EXPO_PUBLIC_SUPABASE_PROJECT_KEY=""
```

### `app.config.ts` (replaces `app.json`)

```ts
// Versioning
const appVersion = "0.1.0";
const buildNumber = 1;

export default {
  expo: {
    version: appVersion,
    runtimeVersion: appVersion,
    name: "Starter",
    slug: "expo-template",
    scheme: "starter",
    orientation: "portrait",
    icon: "./assets/icon.png",
    userInterfaceStyle: "light",
    newArchEnabled: true,
    splash: {
      backgroundColor: "#0c0c0c",
      image: "./assets/splash-icon.png",
      resizeMode: "contain",
    },
    ios: {
      buildNumber: String(buildNumber),
      supportsTablet: false,
      bundleIdentifier: "com.starter.app",
      infoPlist: {
        ITSAppUsesNonExemptEncryption: false,
      },
    },
    android: {
      versionCode: buildNumber,
      package: "com.starter.app",
      adaptiveIcon: {
        foregroundImage: "./assets/android-icon-foreground.png",
        backgroundColor: "#0c0c0c",
      },
      permissions: [
        "android.permission.RECORD_AUDIO",
        "android.permission.CAMERA",
      ],
    },
    plugins: ["expo-build-properties", "expo-image", "expo-splash-screen"],
    experiments: {
      tsconfigPaths: true,
    },
  },
};
```

### `eas.json`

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

### `jest.config.ts`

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
    "node_modules/(?!((jest-)?react-native|@react-native(-community)?|expo(nent)?|@expo(nent)?/.*|@expo-google-fonts/.*|react-navigation|@react-navigation/.*|@unimodules/.*|unimodules|sentry-expo|native-base|react-native-svg|react-native-url-polyfill|nativewind|react-native-css-interop|react-native-reanimated|react-native-worklets|@tabler/icons-react-native|@supabase/.*|nanoid|zustand))",
  ],
};

export default config;
```

### `jest.setup.ts`

```ts
// Test environment variables — injected before modules load so the config in
// src/common/configs.common.ts reads sane values during tests.
// `process.env` is typed readonly for app code, so widen it here to assign.
const testEnv = process.env as Record<string, string>;

testEnv.EXPO_PUBLIC_APP_ENVIRONMENT = "test";
testEnv.EXPO_PUBLIC_SUPABASE_PROJECT_URL = "https://test.supabase.co";
testEnv.EXPO_PUBLIC_SUPABASE_PROJECT_KEY = "test-key";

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
```

## Step 6 — Source tree

### `src/app.tsx`

```tsx
// Styles
import "../global.css";

// Modules
import { registerRootComponent } from "expo";

// Components
import { AppSplash } from "@/components/app-splash";

// Register the root component. The entry is package.json "main": "src/app.tsx".
registerRootComponent(AppSplash);
```

### `src/common/configs.common.ts`

```ts
// App Config
export const appConfig = {
  name: "Starter",
  developerName: "Mono",
  developerUrl: "https://workwithmono.com",
};

// Supabase Config
// Fall back to a placeholder when unset so `createClient` doesn't throw at import
// time (which would crash app startup). Set real values in `.env.<mode>` to connect.
export const supabaseConfig = {
  projectUrl:
    process.env.EXPO_PUBLIC_SUPABASE_PROJECT_URL ||
    "https://placeholder.supabase.co",
  projectKey:
    process.env.EXPO_PUBLIC_SUPABASE_PROJECT_KEY ||
    "public-anon-placeholder-key",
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

// Get First Name From Display Name
export const getFirstNameFromDisplayName = (displayName: string): string => {
  return displayName.trim().split(" ")[0];
};
```

### `src/helpers/analytics.helper.ts`

```ts
// Capture Event
export const captureEvent = (event: unknown): void => {
  if (__DEV__) {
    // eslint-disable-next-line no-console
    console.log(event);
  }
};

// Capture Error
export const captureError = (error: unknown): void => {
  if (__DEV__) {
    // eslint-disable-next-line no-console
    console.error(error);
  }
};
```

### `src/helpers/supabase.helper.ts`

```ts
// Modules
import "react-native-url-polyfill/auto";
import { createClient } from "@supabase/supabase-js";
import AsyncStorage from "@react-native-async-storage/async-storage";

// Global Types
import type { UserProfile } from "@/types/app.types";

// Common
import { supabaseConfig } from "@/common/configs.common";

// Client — the single backend access point. Session persists via AsyncStorage.
export const supabase = createClient(
  supabaseConfig.projectUrl,
  supabaseConfig.projectKey,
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
// DB Row Types (snake_case from Postgres)
// ==================

export type ProfileRow = {
  id: string;
  display_name: string;
  bio: string;
  avatar_url: string;
  avatar_ref: string;
  is_verified: boolean;
  is_onboarded: boolean;
  is_account_disabled: boolean;
  created_at: string;
};

// ==================
// Mappers (DB row → app type). Never pass a raw row into a store or component.
// ==================

export const mapProfile = (row: ProfileRow): UserProfile => ({
  uid: row.id,
  displayName: row.display_name,
  bio: row.bio,
  avatarUrl: row.avatar_url,
  avatarRef: row.avatar_ref,
  isVerified: row.is_verified ?? false,
  isOnboarded: row.is_onboarded ?? false,
  isAccountDisabled: row.is_account_disabled ?? false,
});
```

### `src/stores/profile.store.ts`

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

### `src/types/app.types.ts`

```ts
// User
export interface User {
  uid: string;
}

// User Profile
export interface UserProfile extends User {
  displayName: string;
  bio: string;
  avatarUrl: string;
  avatarRef: string;
  isVerified: boolean;
  isOnboarded: boolean;
  isAccountDisabled: boolean;
}
```

### `src/types/declarations/app.d.ts`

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

### `src/types/declarations/env.d.ts`

```ts
// Ambient typing for the app's public runtime env vars.
// Expo inlines any `EXPO_PUBLIC_*` variable into the bundle at build time.
declare namespace NodeJS {
  interface ProcessEnv {
    readonly EXPO_PUBLIC_APP_ENVIRONMENT: string;
    readonly EXPO_PUBLIC_SUPABASE_PROJECT_URL: string;
    readonly EXPO_PUBLIC_SUPABASE_PROJECT_KEY: string;
  }
}
```

### `src/components/app-interstitial.tsx`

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
    <View className="flex-1 items-center justify-center bg-neutral-950">
      <ActivityIndicator
        accessibilityLabel="Loading"
        color="#fb923c"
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

### `src/components/app-error-boundary.tsx`

```tsx
// Modules
import React from "react";
import { Pressable, Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";

// Helpers
import { captureError } from "@/helpers/analytics.helper";

// Types
type AppErrorBoundaryFallbackUiProps = {
  onPressRetry: () => void;
};
type AppErrorBoundaryProps = {
  children: React.ReactNode;
};
type AppErrorBoundaryState = {
  shouldShowFallbackUi: boolean;
};

// Component: UI
export const AppErrorBoundaryFallbackUi: React.FC<
  AppErrorBoundaryFallbackUiProps
> = ({ onPressRetry }): React.ReactNode => {
  return (
    <SafeAreaView className="flex-1 bg-neutral-950">
      {/* Content */}
      <View className="flex-1 items-center justify-center px-6">
        <Text className="mb-6 text-5xl">🚧</Text>

        <Text className="mb-2 text-center text-2xl text-white font-sans-semibold">
          Something went wrong
        </Text>

        <Text className="text-center text-base text-white/50 font-sans-regular">
          An unexpected error occurred. The developers have been notified.
        </Text>
      </View>

      {/* Footer */}
      <View className="px-6 pb-6">
        <Pressable
          accessibilityRole="button"
          className="h-12 w-full items-center justify-center rounded-lg bg-orange-400 active:opacity-80"
          onPress={onPressRetry}
        >
          <Text className="text-white font-sans-semibold">Try Again</Text>
        </Pressable>
      </View>
    </SafeAreaView>
  );
};

// Component: Logic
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
  onPressRetry = (): void => {
    this.setState({ shouldShowFallbackUi: false });
  };

  // Render
  render(): React.ReactNode {
    const { shouldShowFallbackUi } = this.state;
    const { children } = this.props;

    if (!shouldShowFallbackUi) {
      return children;
    }

    return <AppErrorBoundaryFallbackUi onPressRetry={this.onPressRetry} />;
  }
}
```

### `src/components/app-tab-bar.tsx`

```tsx
// Modules
import React from "react";
import { Pressable, Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { IconHome, IconUserCircle } from "@tabler/icons-react-native";

// Global Types
import type { BottomTabBarProps } from "@react-navigation/bottom-tabs";

// Types
type TabItem = {
  key: string;
  label: string;
  isActive: boolean;
  icon: React.ReactNode;
  onPress: () => void;
};
type AppTabBarUiProps = {
  items: TabItem[];
};

// Get Tab Icon
const getTabIcon = (name: string, color: string): React.ReactNode => {
  const props = { size: 22, color, strokeWidth: 2 };

  if (name === "Profile") {
    return <IconUserCircle {...props} />;
  }

  return <IconHome {...props} />;
};

// Component: UI
export const AppTabBarUi: React.FC<AppTabBarUiProps> = ({
  items,
}): React.ReactNode => {
  return (
    <SafeAreaView
      edges={["bottom"]}
      className="border-t border-neutral-800 bg-neutral-950"
    >
      <View className="h-16 w-full flex-row items-center justify-between px-6">
        {items.map((item) => {
          const labelClasses = item.isActive
            ? "text-xs font-sans-regular pt-[6px] text-orange-400"
            : "text-xs font-sans-regular pt-[6px] text-white/40";

          return (
            <Pressable
              key={item.key}
              accessibilityRole="button"
              accessibilityState={{ selected: item.isActive }}
              className="flex-1 flex-col items-center pt-[2px]"
              onPress={item.onPress}
              hitSlop={12}
            >
              {item.icon}

              <Text
                allowFontScaling={false}
                className={labelClasses}
              >
                {item.label}
              </Text>
            </Pressable>
          );
        })}
      </View>
    </SafeAreaView>
  );
};

// Component: Logic
export const AppTabBar: React.FC<BottomTabBarProps> = ({
  state,
  navigation,
}): React.ReactNode => {
  // Local Variables
  const items: TabItem[] = state.routes.map((route, index) => {
    const isActive = state.index === index;
    const color = isActive ? "#fb923c" : "rgba(255, 255, 255, 0.4)";

    const onPress = () => {
      const event = navigation.emit({
        type: "tabPress",
        target: route.key,
        canPreventDefault: true,
      });

      if (!isActive && !event.defaultPrevented) {
        navigation.navigate(route.name);
      }
    };

    return {
      key: route.key,
      label: route.name,
      isActive,
      icon: getTabIcon(route.name, color),
      onPress,
    };
  });

  // Render
  return <AppTabBarUi items={items} />;
};
```

### `src/components/app-router.tsx`

```tsx
// Modules
import React from "react";
import { NavigationContainer } from "@react-navigation/native";
import { createNativeStackNavigator } from "@react-navigation/native-stack";
import { createBottomTabNavigator } from "@react-navigation/bottom-tabs";
import type { BottomTabBarProps } from "@react-navigation/bottom-tabs";
import type { Session } from "@supabase/supabase-js";

// Helpers
import { supabase, mapProfile } from "@/helpers/supabase.helper";
import type { ProfileRow } from "@/helpers/supabase.helper";
import { captureError } from "@/helpers/analytics.helper";

// Stores
import { useProfileStore } from "@/stores/profile.store";

// Elements
import { AppTabBar } from "@/components/app-tab-bar";
import { AppInterstitial } from "@/components/app-interstitial";

// Shared
import { If } from "@/components/shared/if.shared";

// Pages
import { Auth } from "@/components/pages/auth/auth";
import { Home } from "@/components/pages/home/home";
import { Profile } from "@/components/pages/profile/profile";

// Types
type AppRouterUiProps = {
  isAppReady: boolean;
  isLoggedIn: boolean;
};
type AppRouterProps = {};

// Navigators
const Tab = createBottomTabNavigator();
const Stack = createNativeStackNavigator();

// Default Screen Configuration
const screenConfig = {
  headerShown: false,
};

// Tabs
const Tabs = (): React.ReactElement => {
  const renderTabBar = (props: BottomTabBarProps) => <AppTabBar {...props} />;

  return (
    <Tab.Navigator
      tabBar={renderTabBar}
      initialRouteName="Home"
      screenOptions={{ headerShown: false }}
    >
      <Tab.Screen
        name="Home"
        component={Home}
      />
      <Tab.Screen
        name="Profile"
        component={Profile}
      />
    </Tab.Navigator>
  );
};

// Component: UI
export const AppRouterUi: React.FC<AppRouterUiProps> = ({
  isAppReady,
  isLoggedIn,
}): React.ReactNode => {
  // Render
  if (!isAppReady) {
    return <AppInterstitial />;
  }

  return (
    <NavigationContainer>
      <If
        condition={isLoggedIn}
        renderWhenTrue={
          <Stack.Navigator screenOptions={screenConfig}>
            <Stack.Screen
              name="Tabs"
              component={Tabs}
            />
          </Stack.Navigator>
        }
        renderWhenFalse={
          <Stack.Navigator
            screenOptions={{ ...screenConfig, animation: "fade" }}
          >
            <Stack.Screen
              name="Auth"
              component={Auth}
            />
          </Stack.Navigator>
        }
      />
    </NavigationContainer>
  );
};

// Component: Logic
export const AppRouter: React.FC<AppRouterProps> = (): React.ReactNode => {
  // Stores
  const profileStore = useProfileStore();

  // State
  const [isAppReady, setIsAppReady] = React.useState<boolean>(false);
  const [isLoggedIn, setIsLoggedIn] = React.useState<boolean>(false);

  // Handlers: Logical
  const handleAuthStateChange = async (
    session: Session | null,
  ): Promise<void> => {
    try {
      if (!session) {
        setIsLoggedIn(false);
        setIsAppReady(true);
        return;
      }

      const { data } = await supabase
        .from("profiles")
        .select("*")
        .eq("id", session.user.id)
        .single();

      if (data) {
        profileStore.setProfile(mapProfile(data as ProfileRow));
      }

      setIsLoggedIn(true);
      setIsAppReady(true);
    } catch (error) {
      captureError(error);
      setIsAppReady(true);
    }
  };

  // Effects
  React.useEffect(() => {
    const { data: authListener } = supabase.auth.onAuthStateChange(
      (_event, session) => {
        handleAuthStateChange(session);
      },
    );

    return () => {
      authListener.subscription.unsubscribe();
    };
  }, []);

  // Render
  return (
    <AppRouterUi
      isAppReady={isAppReady}
      isLoggedIn={isLoggedIn}
    />
  );
};
```

### `src/components/app-splash.tsx`

```tsx
// Modules
import React from "react";
import * as SplashScreen from "expo-splash-screen";
import { SafeAreaProvider } from "react-native-safe-area-context";
import {
  useFonts as useDisplayFont,
  Fraunces_900Black,
} from "@expo-google-fonts/fraunces";
import {
  useFonts as useSansFont,
  DMSans_400Regular,
  DMSans_500Medium,
  DMSans_600SemiBold,
  DMSans_700Bold,
  DMSans_900Black,
} from "@expo-google-fonts/dm-sans";

// Elements
import { AppRouter } from "@/components/app-router";
import { AppErrorBoundary } from "@/components/app-error-boundary";
import { AppInterstitial } from "@/components/app-interstitial";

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
      <If
        condition={isReady}
        renderWhenTrue={
          <AppErrorBoundary>
            <AppRouter />
          </AppErrorBoundary>
        }
        renderWhenFalse={<AppInterstitial />}
      />
    </SafeAreaProvider>
  );
};

// Component: Logic
export const AppSplash: React.FC<AppSplashProps> = (): React.ReactNode => {
  // Fonts
  const [isSansFontLoaded] = useSansFont({
    DMSans_400Regular,
    DMSans_500Medium,
    DMSans_600SemiBold,
    DMSans_700Bold,
    DMSans_900Black,
  });
  const [isDisplayFontLoaded] = useDisplayFont({
    Fraunces_900Black,
  });

  // Local Variables
  const isReady = isSansFontLoaded && isDisplayFontLoaded;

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

### `src/components/pages/auth/auth.tsx`

```tsx
// Modules
import React from "react";
import { Pressable, Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";

// Common
import { appConfig } from "@/common/configs.common";

// Helpers
import { captureEvent } from "@/helpers/analytics.helper";

// Types
type AuthUiProps = {
  appName: string;
  onPressGetStarted: () => void;
};
type AuthProps = {};

// Component: UI
export const AuthUi: React.FC<AuthUiProps> = ({
  appName,
  onPressGetStarted,
}): React.ReactNode => {
  return (
    <SafeAreaView className="flex-1 bg-neutral-950">
      <View className="flex-1 items-center justify-center px-6">
        <Text className="mb-2 text-4xl text-white font-display-black">
          {appName}
        </Text>

        <Text className="text-base text-white/50 font-sans-regular">
          Your app starts here.
        </Text>
      </View>

      <View className="px-6 pb-6">
        <Pressable
          accessibilityRole="button"
          className="h-12 w-full items-center justify-center rounded-lg bg-orange-400 active:opacity-80"
          onPress={onPressGetStarted}
        >
          <Text className="text-base text-white font-sans-semibold">
            Get Started
          </Text>
        </Pressable>
      </View>
    </SafeAreaView>
  );
};

// Component: Logic
export const Auth: React.FC<AuthProps> = (): React.ReactNode => {
  // Handlers: Logical
  const onPressGetStarted = () => {
    captureEvent("auth:get-started");
  };

  // Render
  return (
    <AuthUi
      appName={appConfig.name}
      onPressGetStarted={onPressGetStarted}
    />
  );
};
```

### `src/components/pages/home/home.tsx`

```tsx
// Modules
import React from "react";
import { Text, View } from "react-native";

// Shared
import { PageWrapper } from "@/components/shared/page-wrapper.shared";
import { PageHeader } from "@/components/shared/page-header.shared";
import { PageFooter } from "@/components/shared/page-footer.shared";

// Types
type HomeUiProps = {};
type HomeProps = {};

// Component: UI
export const HomeUi: React.FC<HomeUiProps> = (): React.ReactNode => {
  return (
    <PageWrapper
      headerComponent={<PageHeader title="Home" />}
      footerComponent={<PageFooter />}
    >
      <View className="flex-1 items-center justify-center px-6">
        <Text className="text-2xl text-white font-sans-bold">Home</Text>

        <Text className="mt-2 text-white/50 font-sans-regular">
          Edit src/components/pages/home/home.tsx
        </Text>
      </View>
    </PageWrapper>
  );
};

// Component: Logic
export const Home: React.FC<HomeProps> = (): React.ReactNode => {
  return <HomeUi />;
};
```

### `src/components/pages/profile/profile.tsx`

```tsx
// Modules
import React from "react";
import { Pressable, Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";

// Helpers
import { supabase } from "@/helpers/supabase.helper";
import { captureError } from "@/helpers/analytics.helper";

// Stores
import { useProfileStore } from "@/stores/profile.store";

// Types
type ProfileUiProps = {
  displayName: string;
  onPressSignOut: () => void;
};
type ProfileProps = {};

// Component: UI
export const ProfileUi: React.FC<ProfileUiProps> = ({
  displayName,
  onPressSignOut,
}): React.ReactNode => {
  return (
    <SafeAreaView className="flex-1 bg-neutral-950">
      <View className="flex-1 items-center justify-center px-6">
        <Text className="text-2xl text-white font-sans-bold">
          {displayName}
        </Text>
      </View>

      <View className="px-6 pb-6">
        <Pressable
          accessibilityRole="button"
          className="h-12 w-full items-center justify-center rounded-lg bg-red-500 active:bg-red-600"
          onPress={onPressSignOut}
        >
          <Text className="text-base text-white font-sans-semibold">
            Sign Out
          </Text>
        </Pressable>
      </View>
    </SafeAreaView>
  );
};

// Component: Logic
export const Profile: React.FC<ProfileProps> = (): React.ReactNode => {
  // Stores
  const profileStore = useProfileStore();

  // Handlers: Logical
  const onPressSignOut = async () => {
    try {
      await supabase.auth.signOut();
    } catch (error) {
      captureError(error);
    }
  };

  // Local Variables
  const { profile } = profileStore;

  // Render
  return (
    <ProfileUi
      displayName={profile?.displayName ?? "Profile"}
      onPressSignOut={onPressSignOut}
    />
  );
};
```

### `src/components/shared/if.shared.tsx`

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

### `src/components/shared/loading-state.shared.tsx`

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

### `src/components/shared/page-footer.shared.tsx`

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
    <View className="flex w-full flex-col bg-neutral-950">
      {/* Offline Message */}
      <WhenOffline>
        <View className="flex w-full flex-row items-center justify-center bg-rose-500 py-3">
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

### `src/components/shared/page-header.shared.tsx`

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
    <View className="flex w-full flex-col gap-y-4 bg-neutral-950 p-4">
      {/* Drag Handle */}
      <If condition={withDragHandle}>
        <View className="flex w-full items-center justify-center pt-2">
          <View className="h-1 w-12 rounded-full bg-neutral-800" />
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
                  className="text-xl text-white font-sans-semibold"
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

### `src/components/shared/page-wrapper.shared.tsx`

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
        <View className="flex-shrink-0 border-b border-neutral-800">
          <SafeAreaView className="bg-neutral-950">
            {headerComponent}
          </SafeAreaView>
        </View>
      </If>

      {/* Content */}
      <View className="flex-1">{children}</View>

      {/* Footer */}
      <If condition={shouldShowFooter}>
        <View className="flex-shrink-0 bg-neutral-950">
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
  let classes = `flex-1 bg-neutral-950`;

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

### `src/components/shared/timeago.shared.tsx`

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

### `src/components/shared/when-online.shared.tsx`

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

### `src/components/shared/when-offline.shared.tsx`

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

### Empty-folder placeholder

Create the `services/` convention folder so it exists:

```bash
mkdir -p src/services && touch src/services/.gitkeep
```

## Step 7 — Tests

Behavioral tests on **jest-expo + @testing-library/react-native** (v14 `render` is
**async** — `await render(...)`). Reproduce each file below. Every component is tested via
both its `*Ui` (presentation) and logic halves; only `src/app.tsx` and type declarations are
excluded from coverage.

### `src/common/__tests__/configs.common.test.ts`

```ts
// bunx jest src/common/__tests__/configs.common.test.ts

import { appConfig, supabaseConfig } from "@/common/configs.common";

describe("configs.common", () => {
  describe("appConfig", () => {
    it("should expose the app name", () => {
      expect(appConfig.name).toBe("Starter");
    });
  });

  describe("supabaseConfig", () => {
    it("should read the Supabase project url from the environment", () => {
      expect(supabaseConfig.projectUrl).toBe("https://test.supabase.co");
    });

    it("should read the Supabase project key from the environment", () => {
      expect(supabaseConfig.projectKey).toBe("test-key");
    });

    it("should fall back to placeholders when the env is unset", () => {
      const env = process.env as Record<string, string | undefined>;
      const prevUrl = env.EXPO_PUBLIC_SUPABASE_PROJECT_URL;
      const prevKey = env.EXPO_PUBLIC_SUPABASE_PROJECT_KEY;
      delete env.EXPO_PUBLIC_SUPABASE_PROJECT_URL;
      delete env.EXPO_PUBLIC_SUPABASE_PROJECT_KEY;

      let reloaded:
        | { supabaseConfig: { projectUrl: string; projectKey: string } }
        | undefined;
      jest.isolateModules(() => {
        // eslint-disable-next-line @typescript-eslint/no-require-imports
        reloaded = require("@/common/configs.common");
      });

      expect(reloaded?.supabaseConfig.projectUrl).toBe(
        "https://placeholder.supabase.co",
      );
      expect(reloaded?.supabaseConfig.projectKey).toBe(
        "public-anon-placeholder-key",
      );

      env.EXPO_PUBLIC_SUPABASE_PROJECT_URL = prevUrl;
      env.EXPO_PUBLIC_SUPABASE_PROJECT_KEY = prevKey;
    });
  });
});
```

### `src/common/__tests__/utils.common.test.ts`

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

### `src/helpers/__tests__/analytics.helper.test.ts`

```ts
// bunx jest src/helpers/__tests__/analytics.helper.test.ts

import { captureError, captureEvent } from "@/helpers/analytics.helper";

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

### `src/helpers/__tests__/supabase.helper.test.ts`

```ts
// bunx jest src/helpers/__tests__/supabase.helper.test.ts

import { mapProfile, supabase } from "@/helpers/supabase.helper";
import type { ProfileRow } from "@/helpers/supabase.helper";

describe("supabase.helper", () => {
  describe("supabase", () => {
    it("should create the client", () => {
      expect(supabase).toBeDefined();
      expect(typeof supabase.from).toBe("function");
    });
  });

  describe("mapProfile", () => {
    it("should map a snake_case row to a camelCase profile", () => {
      const row: ProfileRow = {
        id: "user-1",
        display_name: "Ada Lovelace",
        bio: "Mathematician",
        avatar_url: "https://example.com/a.png",
        avatar_ref: "avatars/user-1.png",
        is_verified: true,
        is_onboarded: true,
        is_account_disabled: false,
        created_at: "2024-01-01T00:00:00Z",
      };

      expect(mapProfile(row)).toEqual({
        uid: "user-1",
        displayName: "Ada Lovelace",
        bio: "Mathematician",
        avatarUrl: "https://example.com/a.png",
        avatarRef: "avatars/user-1.png",
        isVerified: true,
        isOnboarded: true,
        isAccountDisabled: false,
      });
    });

    it("should default missing booleans to false", () => {
      const row = {
        id: "user-2",
        display_name: "Grace",
        bio: "",
        avatar_url: "",
        avatar_ref: "",
        created_at: "2024-01-01T00:00:00Z",
      } as ProfileRow;

      const profile = mapProfile(row);

      expect(profile.isVerified).toBe(false);
      expect(profile.isOnboarded).toBe(false);
      expect(profile.isAccountDisabled).toBe(false);
    });
  });
});
```

### `src/stores/__tests__/profile.store.test.ts`

```ts
// bunx jest src/stores/__tests__/profile.store.test.ts

import { useProfileStore } from "@/stores/profile.store";
import type { UserProfile } from "@/types/app.types";

const profile: UserProfile = {
  uid: "user-1",
  displayName: "Ada Lovelace",
  bio: "",
  avatarUrl: "",
  avatarRef: "",
  isVerified: false,
  isOnboarded: true,
  isAccountDisabled: false,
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

### `src/components/shared/__tests__/if.shared.test.tsx`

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

### `src/components/shared/__tests__/loading-state.shared.test.tsx`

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

### `src/components/shared/__tests__/timeago.shared.test.tsx`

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

### `src/components/shared/__tests__/when-online.shared.test.tsx`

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

### `src/components/shared/__tests__/when-offline.shared.test.tsx`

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

### `src/components/shared/__tests__/page-header.shared.test.tsx`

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

### `src/components/shared/__tests__/page-footer.shared.test.tsx`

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

### `src/components/shared/__tests__/page-wrapper.shared.test.tsx`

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

### `src/components/__tests__/app-interstitial.test.tsx`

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

### `src/components/__tests__/app-error-boundary.test.tsx`

```tsx
// bunx jest src/components/__tests__/app-error-boundary.test.tsx

import { fireEvent, render } from "@testing-library/react-native";
import { Text } from "react-native";

import {
  AppErrorBoundary,
  AppErrorBoundaryFallbackUi,
} from "@/components/app-error-boundary";

describe("app-error-boundary", () => {
  describe("AppErrorBoundaryFallbackUi", () => {
    it("should render the fallback and call onPressRetry when tapped", async () => {
      const onPressRetry = jest.fn();

      const { getByText } = await render(
        <AppErrorBoundaryFallbackUi onPressRetry={onPressRetry} />,
      );

      expect(getByText("Something went wrong")).toBeTruthy();

      fireEvent.press(getByText("Try Again"));

      expect(onPressRetry).toHaveBeenCalledTimes(1);
    });
  });

  describe("AppErrorBoundary", () => {
    it("should render its children when nothing throws", async () => {
      const { getByText } = await render(
        <AppErrorBoundary>
          <Text>safe content</Text>
        </AppErrorBoundary>,
      );

      expect(getByText("safe content")).toBeTruthy();
    });

    it("should show the fallback on a render error and re-render on retry", async () => {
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

### `src/components/__tests__/app-tab-bar.test.tsx`

```tsx
// bunx jest src/components/__tests__/app-tab-bar.test.tsx

import { fireEvent, render } from "@testing-library/react-native";
import { Text } from "react-native";

import { AppTabBar, AppTabBarUi } from "@/components/app-tab-bar";
import type { BottomTabBarProps } from "@react-navigation/bottom-tabs";

const makeProps = (
  index: number,
  emitResult: { defaultPrevented: boolean } = { defaultPrevented: false },
) => {
  const navigate = jest.fn();
  const emit = jest.fn(() => emitResult);

  const props = {
    state: {
      index,
      routes: [
        { key: "home-1", name: "Home" },
        { key: "profile-1", name: "Profile" },
      ],
    },
    navigation: { emit, navigate },
    descriptors: {},
    insets: { top: 0, bottom: 0, left: 0, right: 0 },
  } as unknown as BottomTabBarProps;

  return { props, navigate, emit };
};

describe("app-tab-bar", () => {
  describe("AppTabBarUi", () => {
    it("should render tab labels and call a tab's onPress when tapped", async () => {
      const onPress = jest.fn();

      const { getByText } = await render(
        <AppTabBarUi
          items={[
            {
              key: "home-1",
              label: "Home",
              isActive: true,
              icon: <Text>home-icon</Text>,
              onPress,
            },
          ]}
        />,
      );

      fireEvent.press(getByText("Home"));

      expect(onPress).toHaveBeenCalledTimes(1);
    });
  });

  describe("AppTabBar", () => {
    it("should navigate to an inactive tab when pressed", async () => {
      const { props, navigate, emit } = makeProps(0);

      const { getByText } = await render(<AppTabBar {...props} />);

      fireEvent.press(getByText("Profile"));

      expect(emit).toHaveBeenCalled();
      expect(navigate).toHaveBeenCalledWith("Profile");
    });

    it("should not navigate when the active tab is pressed", async () => {
      const { props, navigate } = makeProps(0);

      const { getByText } = await render(<AppTabBar {...props} />);

      fireEvent.press(getByText("Home"));

      expect(navigate).not.toHaveBeenCalled();
    });

    it("should not navigate when the tab press is prevented", async () => {
      const { props, navigate } = makeProps(0, { defaultPrevented: true });

      const { getByText } = await render(<AppTabBar {...props} />);

      fireEvent.press(getByText("Profile"));

      expect(navigate).not.toHaveBeenCalled();
    });
  });
});
```

### `src/components/__tests__/app-splash.test.tsx`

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

jest.mock("@expo-google-fonts/fraunces", () => ({
  useFonts: jest.fn(() => [true]),
  Fraunces_900Black: 0,
}));

// Rendered once fonts load; stubbed to null to avoid the navigation cascade.
jest.mock("@/components/app-router", () => ({
  AppRouter: () => null,
}));

describe("app-splash", () => {
  describe("AppSplashUi", () => {
    it("should show the interstitial while not ready", async () => {
      const { getByLabelText } = await render(<AppSplashUi isReady={false} />);

      expect(getByLabelText("Loading")).toBeTruthy();
    });

    it("should render the app (no interstitial) once ready", async () => {
      const { queryByLabelText } = await render(<AppSplashUi isReady />);

      expect(queryByLabelText("Loading")).toBeNull();
    });
  });

  describe("AppSplash", () => {
    it("should show the interstitial while fonts are loading", async () => {
      (useSansFont as jest.Mock).mockReturnValueOnce([false]);

      const { getByLabelText } = await render(<AppSplash />);

      expect(getByLabelText("Loading")).toBeTruthy();
    });

    it("should hide the splash once fonts load", async () => {
      const { queryByLabelText } = await render(<AppSplash />);

      expect(queryByLabelText("Loading")).toBeNull();
      expect(SplashScreen.hideAsync).toHaveBeenCalled();
    });
  });
});
```

### `src/components/__tests__/app-router.test.tsx`

```tsx
// bunx jest src/components/__tests__/app-router.test.tsx

import { render, waitFor } from "@testing-library/react-native";

import { AppRouter, AppRouterUi } from "@/components/app-router";
import { supabase } from "@/helpers/supabase.helper";

jest.mock("expo-network", () => ({
  useNetworkState: jest.fn(() => ({
    type: "WIFI",
    isConnected: true,
    isInternetReachable: true,
  })),
}));

jest.mock("@/helpers/supabase.helper", () => ({
  supabase: {
    auth: { onAuthStateChange: jest.fn() },
    from: jest.fn(),
  },
  mapProfile: (row: { id: string; display_name: string }) => ({
    uid: row.id,
    displayName: row.display_name,
    isOnboarded: true,
  }),
}));

const mockOnAuthStateChange = supabase.auth.onAuthStateChange as jest.Mock;
const mockFrom = supabase.from as jest.Mock;

const subscription = { data: { subscription: { unsubscribe: jest.fn() } } };

const makeQuery = (data: unknown) => {
  const single = jest.fn().mockResolvedValue({ data });
  const eq = jest.fn(() => ({ single }));
  const select = jest.fn(() => ({ eq }));

  return { select };
};

beforeEach(() => {
  mockOnAuthStateChange.mockReset().mockReturnValue(subscription);
  mockFrom.mockReset();
});

describe("app-router", () => {
  describe("AppRouterUi", () => {
    it("should show the interstitial while the app is not ready", async () => {
      const { getByLabelText } = await render(
        <AppRouterUi
          isAppReady={false}
          isLoggedIn={false}
        />,
      );

      expect(getByLabelText("Loading")).toBeTruthy();
    });

    it("should show the Auth screen when ready and logged out", async () => {
      const { getByText } = await render(
        <AppRouterUi
          isAppReady
          isLoggedIn={false}
        />,
      );

      expect(getByText("Get Started")).toBeTruthy();
    });

    it("should show the tabs when ready and logged in", async () => {
      const { getAllByText } = await render(
        <AppRouterUi
          isAppReady
          isLoggedIn
        />,
      );

      expect(getAllByText("Home").length).toBeGreaterThan(0);
    });
  });

  describe("AppRouter", () => {
    it("should render the Auth screen when there is no session", async () => {
      mockOnAuthStateChange.mockImplementation((cb) => {
        cb("SIGNED_OUT", null);
        return subscription;
      });

      const { getByText } = await render(<AppRouter />);

      await waitFor(() => {
        expect(getByText("Get Started")).toBeTruthy();
      });
    });

    it("should log in and load the profile when a session exists", async () => {
      mockFrom.mockReturnValue(makeQuery({ id: "u1", display_name: "Ada" }));
      mockOnAuthStateChange.mockImplementation((cb) => {
        cb("SIGNED_IN", { user: { id: "u1" } });
        return subscription;
      });

      const { getAllByText } = await render(<AppRouter />);

      await waitFor(() => {
        expect(getAllByText("Home").length).toBeGreaterThan(0);
      });
    });

    it("should still become ready when the session has no profile row", async () => {
      mockFrom.mockReturnValue(makeQuery(null));
      mockOnAuthStateChange.mockImplementation((cb) => {
        cb("SIGNED_IN", { user: { id: "u1" } });
        return subscription;
      });

      const { getAllByText } = await render(<AppRouter />);

      await waitFor(() => {
        expect(getAllByText("Home").length).toBeGreaterThan(0);
      });
    });

    it("should capture an error when the profile fetch throws", async () => {
      const consoleSpy = jest
        .spyOn(console, "error")
        .mockImplementation(() => undefined);
      mockFrom.mockImplementation(() => {
        throw new Error("db down");
      });
      mockOnAuthStateChange.mockImplementation((cb) => {
        cb("SIGNED_IN", { user: { id: "u1" } });
        return subscription;
      });

      const { getByText } = await render(<AppRouter />);

      await waitFor(() => {
        expect(getByText("Get Started")).toBeTruthy();
      });
      expect(consoleSpy).toHaveBeenCalled();

      consoleSpy.mockRestore();
    });

    it("should unsubscribe from auth changes on unmount", async () => {
      const unsubscribe = jest.fn();
      mockOnAuthStateChange.mockReturnValue({
        data: { subscription: { unsubscribe } },
      });

      const { unmount } = await render(<AppRouter />);
      await unmount();

      expect(unsubscribe).toHaveBeenCalled();
    });
  });
});
```

### `src/components/pages/auth/__tests__/auth.test.tsx`

```tsx
// bunx jest src/components/pages/auth/__tests__/auth.test.tsx

import { fireEvent, render } from "@testing-library/react-native";

import { Auth, AuthUi } from "@/components/pages/auth/auth";
import { captureEvent } from "@/helpers/analytics.helper";

jest.mock("@/helpers/analytics.helper", () => ({
  captureEvent: jest.fn(),
}));

describe("auth", () => {
  describe("AuthUi", () => {
    it("should render the app name and call onPressGetStarted when tapped", async () => {
      const onPressGetStarted = jest.fn();

      const { getByText } = await render(
        <AuthUi
          appName="Starter"
          onPressGetStarted={onPressGetStarted}
        />,
      );

      expect(getByText("Starter")).toBeTruthy();

      fireEvent.press(getByText("Get Started"));

      expect(onPressGetStarted).toHaveBeenCalledTimes(1);
    });
  });

  describe("Auth", () => {
    it("should capture an event when Get Started is pressed", async () => {
      const { getByText } = await render(<Auth />);

      fireEvent.press(getByText("Get Started"));

      expect(captureEvent).toHaveBeenCalledWith("auth:get-started");
    });
  });
});
```

### `src/components/pages/home/__tests__/home.test.tsx`

```tsx
// bunx jest src/components/pages/home/__tests__/home.test.tsx

import { render } from "@testing-library/react-native";
import * as Network from "expo-network";

import { Home, HomeUi } from "@/components/pages/home/home";

jest.mock("expo-network", () => ({
  useNetworkState: jest.fn(),
}));

beforeEach(() => {
  (Network.useNetworkState as jest.Mock).mockReturnValue({
    type: "WIFI",
    isConnected: true,
    isInternetReachable: true,
  });
});

describe("home", () => {
  describe("HomeUi", () => {
    it("should render the home heading", async () => {
      const { getAllByText } = await render(<HomeUi />);

      expect(getAllByText("Home").length).toBeGreaterThan(0);
    });
  });

  describe("Home", () => {
    it("should render its UI", async () => {
      const { getAllByText } = await render(<Home />);

      expect(getAllByText("Home").length).toBeGreaterThan(0);
    });
  });
});
```

### `src/components/pages/profile/__tests__/profile.test.tsx`

```tsx
// bunx jest src/components/pages/profile/__tests__/profile.test.tsx

import { fireEvent, render, waitFor } from "@testing-library/react-native";

import { Profile, ProfileUi } from "@/components/pages/profile/profile";
import { supabase } from "@/helpers/supabase.helper";
import { useProfileStore } from "@/stores/profile.store";
import type { UserProfile } from "@/types/app.types";

const profile: UserProfile = {
  uid: "user-1",
  displayName: "Ada Lovelace",
  bio: "",
  avatarUrl: "",
  avatarRef: "",
  isVerified: false,
  isOnboarded: true,
  isAccountDisabled: false,
};

describe("profile", () => {
  describe("ProfileUi", () => {
    it("should render the display name and call onPressSignOut when tapped", async () => {
      const onPressSignOut = jest.fn();

      const { getByText } = await render(
        <ProfileUi
          displayName="Ada Lovelace"
          onPressSignOut={onPressSignOut}
        />,
      );

      expect(getByText("Ada Lovelace")).toBeTruthy();

      fireEvent.press(getByText("Sign Out"));

      expect(onPressSignOut).toHaveBeenCalledTimes(1);
    });
  });

  describe("Profile", () => {
    beforeEach(() => {
      useProfileStore.setState({ profile: null });
    });

    it("should fall back to 'Profile' when there is no stored profile", async () => {
      const { getByText } = await render(<Profile />);

      expect(getByText("Profile")).toBeTruthy();
    });

    it("should show the stored display name and sign out on press", async () => {
      useProfileStore.setState({ profile });
      const signOutSpy = jest
        .spyOn(supabase.auth, "signOut")
        .mockResolvedValue({ error: null });

      const { getByText } = await render(<Profile />);

      expect(getByText("Ada Lovelace")).toBeTruthy();

      fireEvent.press(getByText("Sign Out"));

      await waitFor(() => {
        expect(signOutSpy).toHaveBeenCalled();
      });

      signOutSpy.mockRestore();
    });

    it("should capture an error when sign out fails", async () => {
      useProfileStore.setState({ profile });
      const signOutSpy = jest
        .spyOn(supabase.auth, "signOut")
        .mockRejectedValue(new Error("network down"));
      const consoleSpy = jest
        .spyOn(console, "error")
        .mockImplementation(() => undefined);

      const { getByText } = await render(<Profile />);

      fireEvent.press(getByText("Sign Out"));

      await waitFor(() => {
        expect(consoleSpy).toHaveBeenCalled();
      });

      signOutSpy.mockRestore();
      consoleSpy.mockRestore();
    });
  });
});
```

## Step 8 — Conventions & docs

Create the conventions file at **`.ai/claude.md`** and the `.docs/` wiki, reproduced in
[Appendix A](#appendix-a--aiclaudemd) and [Appendix B](#appendix-b--docs) (they contain
fenced code blocks, so they're kept separate for clean copying).

## Step 9 — Husky hooks

Git already exists (Step 1), so husky can install its hook path:

```bash
bunx husky init
```

**`.husky/pre-commit`**

```
bunx lint-staged
```

**`.husky/pre-push`**

```
CI=true bun run tsc
CI=true bun run lint
CI=true bun run test
```

> `bunx husky init` may append a sample `pre-commit` or a duplicate `prepare` script — ensure `package.json`'s `prepare` stays `"husky"` and the two hook files match the above.

## Step 10 — Verify & finalize

```bash
bun run tsc      # must pass clean
bun run lint     # must pass clean
bun run test     # jest-expo with coverage — must be 100% (statements/branches/functions/lines)
```

All three must be green. Then confirm the app actually **bundles** (this catches native
resolution issues like NativeWind → reanimated that `tsc`/`test` don't):

```bash
bunx expo export --platform ios --output-dir /tmp/expo-export-check && rm -rf /tmp/expo-export-check
```

Fix any drift caused by newer dependency majors before continuing.

Then:

1. **Reconcile version numbers in docs.** `.docs/architecture.md` names specific majors ("Expo SDK 57", "React Native 0.86", "React Navigation v7") and an ESLint/jest pin note. Update those to whatever actually installed.
2. **Initial commit** (single line, no AI attribution — per convention 6):

```bash
git add -A
git commit -m "chore: scaffold project from build spec"
```

The project is now at the baseline. From here, follow `.ai/claude.md` for all conventions.

> **Running it:** native modules (reanimated, worklets) require the **new architecture**
> (already enabled) and a **dev build** — use `bun run ios` / `bun run android`, not Expo
> Go. The app boots to the Auth screen with placeholder Supabase config; set real
> `EXPO_PUBLIC_SUPABASE_*` values in `.env.<mode>` and restart Metro with `bunx expo start -c`.

---

## Appendix A — `.ai/claude.md`

Create `.ai/claude.md` with **exactly** this content:

```markdown
# CLAUDE.md

Guidance for Claude Code (claude.ai/code) when working in this repo.

# The Basics

ALWAYS follow these unless told otherwise:

## Tooling

1. Package manager is **bun** (`bun.lock`); install with `bun install`. Bun only — no npm, yarn, or pnpm. Install native/Expo modules with `bunx expo install` so versions stay aligned to the Expo SDK; pure JS libraries can install at latest with `bun add`.
2. Bun installs peer dependencies automatically and doesn't hard-fail on the peer conflicts npm's strict resolver hits, so no `.npmrc`/`legacy-peer-deps` is needed.
3. Follow ESLint config exactly, down to the semicolon — it's strict; read it before writing code. Formatting is Prettier's job; run it on every file you change.
4. Run `bun run tsc`, `bun run lint`, and `bun run test` before `git push` (the Husky pre-push hook enforces this).
5. Respect the Husky hook (`.husky/`); never bypass with `--no-verify` unless asked.
6. Commit after any meaningful change; do NOT push unless asked. Commit message rules:
   - Prefix every message with `feat:`, `fix:`, `chore:`, `ci:`, or `docs:` per the change type.
   - Keep each message to a **single line** — if it needs more than one line, split the work into multiple commits instead.
   - NEVER add a `Co-authored-by` trailer or any Claude/AI attribution.
   - When a lot has changed, group the work into sensible, scoped commits — prefer several focused commits over one large one.

## Platform

7. This is an **Expo (React Native)** app targeting iOS, Android, and web via Metro — NOT a browser DOM SPA. Read the exact versioned Expo docs for the installed SDK (<https://docs.expo.dev/versions/latest/>) before writing platform code. Use React Native primitives (`View`, `Text`, `Pressable`, `SafeAreaView`, …), never DOM elements.
8. The `@/` alias maps to `src/` — enabled for Metro via `expo.experiments.tsconfigPaths` in `app.config.ts`, for TypeScript via `paths` in `tsconfig.json`, and for Jest via `moduleNameMapper`.
9. Native modules that need a **development build** won't run in Expo Go — use `bun run ios` / `bun run android` (or `prebuild`) for a dev client.

## Keeping Conventions & Docs Current

10. This file specifies **conventions only** — the rules for working in this repo. Keep it current: whenever you add or change a project-wide convention, update the relevant rule in the **same change**.
11. Everything project-specific — stack, architecture, configuration, auth/routing, features, guides, decisions — lives in the `.docs/` wiki, NOT in this file. When a change touches any of that, update the relevant `.docs/` file in the **same change**.

## Environment Variables

12. Env vars use the **`EXPO_PUBLIC_`** prefix and live in committed, per-environment files — `.env.development` and `.env.production` — selected by `NODE_ENV`. The `start:dev`/`ios:dev`/etc. scripts set `NODE_ENV=development`; the `:prod` scripts set `production`. Expo loads the matching `.env.<mode>` and inlines each `EXPO_PUBLIC_*` value into the bundle at build time. Because they ship in the public bundle, never place a real secret in one (see rules 28–31).
13. Read all env vars from one config module (`src/common/configs.common.ts`); never read `process.env` elsewhere. Reference each `process.env.EXPO_PUBLIC_*` key **explicitly** — Expo cannot inline a spread of the whole `process.env`.
14. When adding or removing an env var, update **both** `.env.development` and `.env.production`, and its type in the `ProcessEnv` interface in `src/types/declarations/env.d.ts`.

## File & Folder Conventions

15. Files use `kebab-case` with role-suffixes:

- `*.shared.tsx` — reusable UI in `src/components/shared/`
- `*.store.ts` — Zustand state stores in `src/stores/`
- `*.helper.ts` — pure/side-effect helpers in `src/helpers/`
- `*.service.ts` — backend service calls (Supabase Edge Functions) in `src/services/`
- `*.common.ts` — shared config/constants in `src/common/`
- `*.types.ts` — type definitions in `src/types/`

16. Pages live under `src/components/pages/<feature>/`. App-shell components (`app-*.tsx`: `app-splash`, `app-router`, `app-error-boundary`, `app-tab-bar`, `app-interstitial`) live directly under `src/components/`.

## Imports

17. Group imports with section comments in this order: `// Styles`, `// Modules`, `// Global Types`, `// Common`, `// Helpers`, `// Services`, `// Stores`, `// Elements`, `// Shared`, `// Pages`, `// Types`. Match the surrounding file (omit any empty section).
    - `// Styles` are side-effect imports (`import "../global.css"`, polyfills).
    - `// Global Types` are shared types from `src/types/app.types.ts` (and DB row types / navigation prop types). Import shared app types from `app.types.ts`, never from the original source module.
    - `// Common` are shared config/constants from `*.common.ts`.
    - `// Elements` are app-shell components; `// Shared` are `*.shared.tsx`; `// Pages` are page components.
    - `// Types` are local types specific to the file.
18. Type imports MUST use the `type` keyword: `import type { Foo } from "..."`, or `import { type Foo, bar } from "..."` when mixed.
19. Import React as a namespace: `import React from "react"` — use `React.useState`, `React.FC`, etc.

## Styling (NativeWind)

20. Style with **NativeWind** — Tailwind `className` on React Native components. The only custom tokens in `tailwind.config.js` are the `sans-*`/`display-black` **font families** (DM Sans + Fraunces, loaded in `app-splash.tsx`); use the **default Tailwind palette** for colors (this template's dark surfaces use `neutral-950`, accents use `orange-400`). `global.css` holds the Tailwind directives and is imported once in `src/app.tsx`. Import `SafeAreaView` from **`react-native-safe-area-context`**, not `react-native`. Do NOT use `StyleSheet` for layout; reserve it for the rare animated/computed style.

## React Component Pattern

21. **Every component uses the UI/Logic (Presentation/Logic) split** — a presentational `*Ui` and a logic container, both exported. The UI destructures its props inline (`({ label }) => ...`) and uses them directly (never `props.x`); the Logic component holds the hooks/state/handlers/derivations and passes **explicit** props to the UI (never spreads its own props). Even a static component gets a container that renders its `*Ui`. The only exception is the [`If`](../src/components/shared/if.shared.tsx) control-flow utility, which has no presentation of its own.

    ```tsx
    // Modules
    import React from "react";
    import { Text } from "react-native";
    // Types
    type GreetingUiProps = { label: string };
    type GreetingProps = {};
    // Component: UI
    export const GreetingUi: React.FC<GreetingUiProps> = ({ label }) => {
      return <Text className="text-white font-sans-semibold">{label}</Text>;
    };
    // Component: Logic
    export const Greeting: React.FC<GreetingProps> = () => {
      return <GreetingUi label="Hello" />;
    };
    ```

22. Order a component body with these section comments (omit any that are empty): `// Hooks`, `// Stores`, `// State`, `// Refs`, `// Handlers: Logical`, `// Handlers: Render Functions`, `// Effects`, `// Local Variables`, `// Render`.
23. Name `// Handlers: Logical` by interaction type: tap → `onPress*`; form submit → `on*` (e.g. `onLogin`); value change → `onChange*`; modals → `onOpen*`/`onClose*`.
24. Conditional rendering uses the [`If`](../src/components/shared/if.shared.tsx) component (`condition` / `renderWhenTrue` / `renderWhenFalse` / `children`), not sprawling ternaries — this is how the auth/navigation tree in `app-router.tsx` branches.

## Navigation (React Navigation)

25. Navigation is **React Navigation v7** (`@react-navigation/native` + `native-stack` + `bottom-tabs`) — import from these, never `react-router`. `app-router.tsx` owns the `NavigationContainer` and gates on auth state from `supabase.auth.onAuthStateChange`: logged-out → an `Auth` stack; logged-in → `Tabs`. Tabs render a **custom tab bar** (`app-tab-bar.tsx`, typed `BottomTabBarProps`). Add screens as `Stack.Screen`/`Tab.Screen`; keep `headerShown: false` and drive chrome from the screens themselves.

## Zustand Store Pattern

26. Stores live in `src/stores/` as `*.store.ts`. Separate `// State` from `// Actions` in both the type and the implementation; each `set` returns explicitly. See [profile.store.ts](../src/stores/profile.store.ts).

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

27. Consume a store via its whole-store hook under a `// Stores` comment, assigned to a `<name>Store` variable: `const profileStore = useProfileStore();`.

## Supabase

28. This repo only **consumes** Supabase through the client in `src/helpers/supabase.helper.ts` — the sole backend access (session persists via AsyncStorage). Do NOT add a `supabase/` folder, `config.toml`, schema, or migration files here; those live in a **separate repo**.
29. `supabase.helper.ts` is the **mapping boundary**: DB rows are `snake_case` (`*Row` types) and app types are `camelCase` ([app.types.ts](../src/types/app.types.ts)). Always map rows through `map*` functions (e.g. `mapProfile`); never pass a raw row into a store or component.

## Services & Secrets

30. Anything shipped in the bundle is public — every `EXPO_PUBLIC_*` value is inlined at build time. Never put a service-role key or third-party secret in this repo. The Supabase **anon key** is the exception (public by design; RLS enforces access server-side).
31. Anything requiring a real secret goes through a **service** in `src/services/` as `*.service.ts` — the only place that calls a Supabase Edge Function via `supabase.functions.invoke(...)`. Validate the function's response with a **Zod** schema before returning it (external boundary). See [.docs/decisions/calling-private-apis.md](../.docs/decisions/calling-private-apis.md).

## Helpers & Alerts

32. No `console.*` (lint-enforced) — use [analytics.helper.ts](../src/helpers/analytics.helper.ts) `captureEvent`/`captureError` (dev-only logging). `no-alert` is on, so never call the global `alert()`; use React Native's `Alert.alert` for native dialogs.

## Testing

33. Tests run on **jest-expo** (`bun run test`) with **@testing-library/react-native**. Every new file with testable behavior MUST get a colocated test in a `__tests__/` folder, written in the **same change** — helpers, stores, common utils, mappers, and components (both the `*Ui` and logic halves, including app-shell and pages). Aim for **100% coverage**; verify before pushing. (Only `src/app.tsx` — the `registerRootComponent` entry point — and type declarations are excluded from coverage.)
34. Write **behavioral** tests, not snapshots:
    - **Components**: `render` (async in v14 — `const { getByText } = await render(<Cmp />)`), then assert on what the user sees/does with queries (`getByText`, `queryByText`) and `fireEvent.press`. Assert behavior (label shown, handler called), not markup shape.
    - **Logic** (`*.common.ts`, `*.helper.ts`, `*.store.ts`, mappers): assertion-based unit tests on concrete return values/state.
35. Unit test files (`*.test.ts` / `*.test.tsx`) MUST follow this structure:
    - First line: a comment with the command to run that file: `// bunx jest <path>`.
    - Then imports (use the `@/` alias, sorted).
    - One top-level `describe` named after the module, one nested `describe` per exported unit, one `it` per behavior phrased `"should ..."`, arrange/act/assert separated by blank lines.
36. Native modules are mocked in `jest.setup.ts` (AsyncStorage, SafeAreaProvider passthrough) which also injects `EXPO_PUBLIC_*` test env vars; mock other native/Expo modules per-test as needed (e.g. `expo-network` for `WhenOnline`/`WhenOffline`).

## Documentation Wiki (`.docs`)

37. `.docs/` is a living internal wiki — keep it current in the **same change** as the code it describes. Add a doc for anything worth explaining, update it when behavior changes, delete it when the thing is removed. Stale docs are bugs.
38. `.docs/index.md` is the table of contents — every doc MUST be linked from it. One topic per file, `kebab-case.md`, grouped by area (`.docs/features/`, `.docs/guides/`). Start each doc with an `#` H1 and keep it task-oriented.
39. Keep the two surfaces distinct — don't duplicate; cross-link instead:
    - **This file (`claude.md`)** — conventions only.
    - **`.docs/`** — everything project-specific.
```

---

## Appendix B — `.docs/`

### `.docs/index.md`

```markdown
# Project Wiki

Internal documentation for this project. This file is the table of contents — every
doc must be linked here. See the conventions in [.ai/claude.md](../.ai/claude.md)
("Documentation Wiki").

## Architecture

- [architecture.md](architecture.md) — stack, entry/boot sequence, navigation, auth.

## Guides

- [guides/configuration.md](guides/configuration.md) — config module and environment variables.
- [guides/styling.md](guides/styling.md) — NativeWind, design tokens, and fonts.
- [guides/testing.md](guides/testing.md) — jest-expo + React Testing Library conventions.

## Features

_No feature docs yet._

## Decisions

- [decisions/calling-private-apis.md](decisions/calling-private-apis.md) — why private/secret APIs go through services + Supabase Edge Functions.
```

### `.docs/architecture.md`

> After install, update the version majors below ("Expo SDK 57", "React Native 0.86", "React Navigation v7") and the ESLint/jest pin note to whatever actually installed.

```markdown
# Architecture

How the app is wired together. For conventions and rules, see
[.ai/claude.md](../.ai/claude.md). For configuration, see
[guides/configuration.md](guides/configuration.md).

## Stack

- **Platform**: Expo SDK 57 (React Native 0.86, new architecture) targeting iOS, Android, and web via Metro. Path alias `@` → `src/`. Entry is `package.json` `"main": "src/app.tsx"`.
- **Navigation**: React Navigation v7 — `@react-navigation/native` + `native-stack` + `bottom-tabs`. Import from `react-navigation`, NOT `react-router`.
- **Styling**: NativeWind v4 (Tailwind `className`) via `babel-preset-expo` `jsxImportSource` + `nativewind/babel`, wired through `metro.config.js` (`withNativeWind`, input `global.css`). Tokens in `tailwind.config.js`. See [guides/styling.md](guides/styling.md).
- **State**: Zustand (`src/stores/`).
- **Backend**: Supabase (`@supabase/supabase-js`). Single client in `src/helpers/supabase.helper.ts` (session via AsyncStorage); it is also the snake_case→camelCase mapping boundary. Project config, schema, and migrations live in a **separate repo**.
- **Services**: `src/services/*.service.ts` wrap Supabase Edge Function calls for anything needing a real secret. See [decisions/calling-private-apis.md](decisions/calling-private-apis.md).
- **Icons**: `@tabler/icons-react-native` (SVG, via `react-native-svg`). SVG files import as components through `react-native-svg-transformer` (see `metro.config.js`).
- **Shared UI** (`src/components/shared/*.shared.tsx`): `PageWrapper`/`PageHeader`/`PageFooter` (layout), `If` (conditional render), `LoadingState`, `Timeago`, and `WhenOnline`/`WhenOffline` (network-aware, via `expo-network`). Components follow the UI/Logic split — a presentational `*Ui` plus a logic container — per rule 21 in [.ai/claude.md](../.ai/claude.md).
- **Tests**: jest-expo + @testing-library/react-native, colocated in `__tests__/`. See [guides/testing.md](guides/testing.md).

> ESLint is pinned to v9 and jest to v29 — the current Expo/react-native lint and jest ecosystem does not yet support ESLint 10 / jest 30.

## Boot sequence

`registerRootComponent(AppSplash)` (in [src/app.tsx](../src/app.tsx), which also imports `global.css`) →
[AppSplash](../src/components/app-splash.tsx) loads the DM Sans + Fraunces fonts and holds
the native splash until ready → [AppErrorBoundary](../src/components/app-error-boundary.tsx)
(class component; renders a fallback on render errors) → [AppRouter](../src/components/app-router.tsx).
While not ready, [AppInterstitial](../src/components/app-interstitial.tsx) is shown.

## Navigation & Auth

[app-router.tsx](../src/components/app-router.tsx) owns the `NavigationContainer` and gates
on Supabase auth via `supabase.auth.onAuthStateChange`:

- **Logged out** → an `Auth` native-stack.
- **Logged in** → `Tabs` (a bottom-tab navigator rendering the custom [AppTabBar](../src/components/app-tab-bar.tsx)), with `Home` and `Profile` tabs.

Branching between these trees uses the [`If`](../src/components/shared/if.shared.tsx) component.
On login the router fetches the user's `profiles` row, maps it with `mapProfile`, and stores it
in `useProfileStore`. Extend the tree by adding `Stack.Screen`/`Tab.Screen` entries.
```

### `.docs/guides/configuration.md`

```markdown
# Configuration

How configuration and environment variables are wired. For the conventions that
govern env vars, see rules 12–14 in [.ai/claude.md](../../.ai/claude.md).

## App config

- `app.config.ts` is the dynamic Expo config (replaces `app.json`). It sets the app
  name, scheme, icons, the `expo-splash-screen` plugin, and enables the `@/` path alias
  via `experiments.tsconfigPaths`.

## Config module

- `src/common/configs.common.ts` is the single source for config. It exposes `appConfig`
  and `supabaseConfig`, reading each `process.env.EXPO_PUBLIC_*` value explicitly. Never
  read `process.env` elsewhere. The Supabase values fall back to a placeholder when unset
  so `createClient` doesn't throw at startup.

## Environment variables

- Committed, per-environment files: `.env.development` and `.env.production`. Expo
  selects one by `NODE_ENV`, set by the scripts:
  - `start:dev` / `ios:dev` / `android:dev` / `prebuild:dev` → `.env.development`
  - `start:prod` / `prebuild:prod` → `.env.production`
- Every `EXPO_PUBLIC_*` value is inlined into the bundle and is therefore **public** —
  never store a real secret in one (see [decisions/calling-private-apis.md](../decisions/calling-private-apis.md)).
- Supabase reads `EXPO_PUBLIC_SUPABASE_PROJECT_URL` and `EXPO_PUBLIC_SUPABASE_PROJECT_KEY`.
  These ship empty (the app boots with a placeholder); set real values to connect, then
  restart Metro with `bunx expo start -c`.
- In tests, `jest.setup.ts` injects the `EXPO_PUBLIC_*` values before modules load.
- When adding or removing an env var, update **both** env files and the `ProcessEnv`
  interface in `src/types/declarations/env.d.ts`.
```

### `.docs/guides/styling.md`

```markdown
# Styling

The app styles with **NativeWind v4** — Tailwind utility classes via `className` on
React Native components. For the rule, see rule 20 in [.ai/claude.md](../../.ai/claude.md).

## How it's wired

- `babel.config.js` — `babel-preset-expo` with `jsxImportSource: "nativewind"` plus the
  `nativewind/babel` preset, so `className` works on RN core components. The
  `react-native-worklets/plugin` is listed last — NativeWind's animation runtime
  (`react-native-css-interop`) requires `react-native-reanimated`, so both are installed.
- `metro.config.js` — `withNativeWind(config, { input: "./global.css" })`, and the SVG
  transformer for importing `.svg` files as components.
- `global.css` — the `@tailwind base/components/utilities` directives, imported once at
  the top of `src/app.tsx`.
- `tailwind.config.js` — uses `nativewind/preset`; `content` globs `./src/**/*.{ts,tsx}`.

## Design tokens

The only custom tokens under `theme.extend` in `tailwind.config.js` are the font
families:

- **Fonts**: `font-sans-regular`/`-medium`/`-semibold`/`-bold`/`-black` (DM Sans) and
  `font-display-black` (Fraunces).

For **colors**, use the default Tailwind palette — there are no custom color tokens.
This template's dark surfaces use `bg-neutral-950`, borders use `border-neutral-800`,
and accents use `orange-400` (e.g. `bg-orange-400`, `text-orange-400`). Add a color
token to `theme.extend.colors` only if a brand color needs to be reused widely.

## Fonts

DM Sans and Fraunces are loaded via `@expo-google-fonts/*` in
[app-splash.tsx](../../src/components/app-splash.tsx); the native splash is held until
they finish. The font-family names in `tailwind.config.js` must match the loaded font
constants (e.g. `DMSans_600SemiBold`).

## Don't

- Don't use `StyleSheet` for layout — reserve it for rare animated/computed styles.
- Don't import `SafeAreaView` from `react-native` — use `react-native-safe-area-context`.
```

### `.docs/guides/testing.md`

````markdown
# Testing

Tests run on **jest-expo** with **@testing-library/react-native**. For the conventions,
see rules 33–36 in [.ai/claude.md](../../.ai/claude.md).

## Running

- `bun run test` — runs Jest with coverage. Colocate tests in `__tests__/` next to the
  code they cover.

## Style: behavioral, not snapshots

- **Components**: render and assert on what the user sees and does. `render` is **async**
  in @testing-library/react-native v14. Prefer testing the presentational `*Ui` half of
  the UI/Logic split — it's a pure function of props:

  ```tsx
  const onPressGetStarted = jest.fn();
  const { getByText } = await render(
    <AuthUi
      appName="Starter"
      onPressGetStarted={onPressGetStarted}
    />,
  );
  fireEvent.press(getByText("Get Started"));
  expect(onPressGetStarted).toHaveBeenCalled();
  ```

  Assert behavior (label shown, handler fired, spinner while loading) — not markup shape.

- **Logic** (`*.common.ts`, `*.helper.ts`, `*.store.ts`, mappers): plain assertion tests
  on return values / state.

## Setup & mocks

- `jest.setup.ts` (a `setupFiles` entry) injects the `EXPO_PUBLIC_*` test env vars and
  mocks **AsyncStorage** (used by the Supabase client) and makes **SafeAreaProvider** a
  passthrough (it otherwise renders nothing without a native layout pass). Mock other
  native/Expo modules (e.g. `expo-network` for `WhenOnline`/`WhenOffline`) per-test with
  `jest.mock`.
- The `@/` alias resolves via `moduleNameMapper` in the Jest config (`jest.config.ts`).

## Coverage

- The suite runs at **100%**. Only `src/app.tsx` (the `registerRootComponent` entry) and
  type-only files are excluded via `collectCoverageFrom`; everything else — helpers,
  stores, common utils, mappers, shared components, app-shell, and pages — is covered
  (both the `*Ui` and logic halves of each component).
````

### `.docs/decisions/calling-private-apis.md`

Create this file with the content below (it contains fenced code, so it's wrapped in a 4-backtick block here):

````markdown
# Calling private APIs from the client

This app is an Expo (React Native) client bundle: **everything shipped is public.**
Any `EXPO_PUBLIC_*` value is inlined at build time, so a real secret placed in the
app is a leaked secret. Obfuscation does not help — secrets must never reach the client.

## Public vs. secret

- The Supabase **anon key** is public by design. It grants nothing on its own; access
  is enforced server-side by Row Level Security (RLS). It is safe in the bundle — use
  it directly (via `src/helpers/supabase.helper.ts`) for your own data.
- **True secrets** — Supabase service-role keys, Stripe keys, third-party API keys —
  must stay server-side and never appear in this repo.

## Pattern: services → Edge Functions

Anything requiring a real secret goes through a **Supabase Edge Function** that holds
the secret and calls the private API. The app reaches it through a **service**:

- Services live in `src/services/` as `*.service.ts`, one file per domain (e.g.
  `ai.service.ts`).
- A service calls `supabase.functions.invoke("<fn>", { body })`. The user's auth JWT is
  attached automatically, so the function can authorize the request before using the
  secret.
- Validate the response with a Zod schema before returning it (external boundary).

Flow: **app → service → `functions.invoke` (JWT) → Edge Function (secret) → private API**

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

- Conventions: rules 28–31 in [.ai/claude.md](../../.ai/claude.md) (Supabase, Services & Secrets).
- [architecture.md](../architecture.md).
````

---

## Final structure (sanity check)

```
.ai/claude.md
.docs/index.md
.docs/architecture.md
.docs/guides/configuration.md
.docs/guides/styling.md
.docs/guides/testing.md
.docs/decisions/calling-private-apis.md
.husky/pre-commit
.husky/pre-push
.editorconfig
.env.development
.env.production
.gitattributes
.gitignore
.nvmrc
app.config.ts
babel.config.js
eas.json
eslint.config.mjs
global.css
jest.config.ts
jest.setup.ts
metro.config.js
nativewind-env.d.ts
package.json
prettier.config.mjs
tailwind.config.js
tsconfig.json
assets/… (icons + splash, from create-expo-app)
src/app.tsx
src/common/configs.common.ts
src/common/utils.common.ts
src/common/__tests__/configs.common.test.ts
src/common/__tests__/utils.common.test.ts
src/components/app-error-boundary.tsx
src/components/app-interstitial.tsx
src/components/app-router.tsx
src/components/app-splash.tsx
src/components/app-tab-bar.tsx
src/components/__tests__/app-error-boundary.test.tsx
src/components/__tests__/app-interstitial.test.tsx
src/components/__tests__/app-router.test.tsx
src/components/__tests__/app-splash.test.tsx
src/components/__tests__/app-tab-bar.test.tsx
src/components/pages/auth/auth.tsx
src/components/pages/auth/__tests__/auth.test.tsx
src/components/pages/home/home.tsx
src/components/pages/home/__tests__/home.test.tsx
src/components/pages/profile/profile.tsx
src/components/pages/profile/__tests__/profile.test.tsx
src/components/shared/if.shared.tsx
src/components/shared/loading-state.shared.tsx
src/components/shared/page-footer.shared.tsx
src/components/shared/page-header.shared.tsx
src/components/shared/page-wrapper.shared.tsx
src/components/shared/timeago.shared.tsx
src/components/shared/when-offline.shared.tsx
src/components/shared/when-online.shared.tsx
src/components/shared/__tests__/if.shared.test.tsx
src/components/shared/__tests__/loading-state.shared.test.tsx
src/components/shared/__tests__/page-footer.shared.test.tsx
src/components/shared/__tests__/page-header.shared.test.tsx
src/components/shared/__tests__/page-wrapper.shared.test.tsx
src/components/shared/__tests__/timeago.shared.test.tsx
src/components/shared/__tests__/when-offline.shared.test.tsx
src/components/shared/__tests__/when-online.shared.test.tsx
src/helpers/analytics.helper.ts
src/helpers/supabase.helper.ts
src/helpers/__tests__/analytics.helper.test.ts
src/helpers/__tests__/supabase.helper.test.ts
src/services/.gitkeep
src/stores/profile.store.ts
src/stores/__tests__/profile.store.test.ts
src/types/app.types.ts
src/types/declarations/app.d.ts
src/types/declarations/env.d.ts
```
