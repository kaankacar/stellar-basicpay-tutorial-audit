# BasicPay Tutorial — Comprehensive Fix Guide

**Repository:** `stellar/stellar-docs`
**Branch:** `main` (verified up-to-date as of 2026-02-17)
**Reference repo:** `stellar/basic-payment-app` (latest main, builds successfully)

This document provides exact, line-by-line fixes for every issue identified in the audit. Each fix references the specific file path, line number, the exact text to change, and what it should be changed to. Fixes are grouped by file for efficient PR authoring.

---

## File 1: `docs/build/apps/example-application-tutorial/overview.mdx`

This file has the most issues (5 of the 13 total). It's the first page developers see.

### Fix 1.1 — `npm create svelte@latest` is deprecated (Issue #1)

**Line 77:**
```
BEFORE: npm create svelte@latest my-basic-payment-app
AFTER:  npx sv create my-basic-payment-app
```

**Context:** `create-svelte@7.0.0` (Oct 22, 2024) outputs a deprecation message instead of scaffolding. The replacement is `sv`, first published as `sv@0.5.0` on Oct 11, 2024.

**Lines 80-84 — Update the SvelteKit creation prompts:**
The `sv create` wizard has different prompts than `create-svelte`. The options need to be updated to match the new tool's interface. The current text says:

```
BEFORE:
This will walk you through the SvelteKit creation process, asking you about
the various options. We've chosen the following options:

- **Which Svelte app template?** Skeleton project
- **Are you type checking with TypeScript?** Yes, using JavaScript with JSDoc comments
- **Select additional options** Add ESLint for code linting; Add Prettier for code formatting
```

This should be verified against the current `npx sv create` prompts and updated accordingly. The `sv` tool uses a different interactive flow. At minimum, add a note about Svelte version:

```
AFTER:
This will walk you through the SvelteKit creation process. When prompted for
the Svelte version, **select Svelte 4** to match this tutorial. We've chosen
the following options:

- **Template:** SvelteKit minimal (skeleton project)
- **Type checking:** Yes, using JavaScript with JSDoc comments
- **Additional options:** Add ESLint for code linting; Add Prettier for code formatting
```

**Additional note on Line 74:**
```
BEFORE: The first thing we'll need to do is create a SvelteKit app, using `npm`, we are using v18.x of nodejs.
AFTER:  The first thing we'll need to do is create a SvelteKit app. We are using Node.js v18.x or later.
```

### Fix 1.2 — `npx tailwindcss init -p` fails with Tailwind v4 (Issue #4)

**Lines 90-93 — Pin Tailwind CSS to v3:**

The install command currently does not pin Tailwind CSS, so `npm install tailwindcss` gets v4+ which removed the `init` command entirely (Jan 21, 2025).

```
BEFORE:
npm install --save-dev svelte-preprocess tailwindcss autoprefixer postcss @sveltejs/adapter-static \
    @tailwindcss/typography \
    daisyui svelte-feather-icons

AFTER:
npm install --save-dev svelte-preprocess tailwindcss@3 autoprefixer postcss @sveltejs/adapter-static \
    @tailwindcss/typography \
    daisyui svelte-feather-icons
```

The change is `tailwindcss` → `tailwindcss@3`. This ensures the `npx tailwindcss init -p` command on lines 97-98 continues to work.

**Lines 97-98 — No change needed** (as long as Tailwind v3 is pinned above). The `npx tailwindcss init -p` command works fine with v3.

### Fix 1.3 — `stellar-sdk` package is deprecated (Issue #2)

**Lines 196-197:**
```
BEFORE:
# Stellar SDKs
npm install --save-dev stellar-sdk @stellar/wallet-sdk

AFTER:
# Stellar SDKs
npm install --save-dev @stellar/stellar-sdk @stellar/typescript-wallet-sdk-km
```

This single line fix addresses both Issue #2 (`stellar-sdk` → `@stellar/stellar-sdk`) and Issue #3 (`@stellar/wallet-sdk` → `@stellar/typescript-wallet-sdk-km`).

### Fix 1.4 — `@stellar/wallet-sdk` in vite.config.js SSR config (Issue #3 related)

**Line 251:**
```
BEFORE: noExternal: ["@stellar/wallet-sdk", "@albedo-link/intent"],
AFTER:  noExternal: ["@stellar/typescript-wallet-sdk-km", "@albedo-link/intent"],
```

### Fix 1.5 — Overview text references wrong SDK names (Issues #5, #12)

**Line 8:**
```
BEFORE:
This tutorial walks through how to build an application with the [`js-stellar-sdk`],

AFTER:
This tutorial walks through how to build an application with the [`@stellar/stellar-sdk`],
```

**Line 31:**
```
BEFORE:
- A way to interact with the user's keypair: we're using the [`js-stellar-wallets` SDK], but you can opt to use an existing wallet.

AFTER:
- A way to interact with the user's keypair: we're using [`@stellar/typescript-wallet-sdk-km`] for key management and [`@creit.tech/stellar-wallets-kit`] for browser wallet integration.
```

**Line 203:**
```
BEFORE: We will use a `window.js` file to inject Buffer into our client-side code, since that's required by some parts of the `stellar-sdk`.
AFTER:  We will use a `window.js` file to inject Buffer into our client-side code, since that's required by some parts of the `@stellar/stellar-sdk`.
```

**Lines 264-265 — Update link definitions:**
```
BEFORE:
[`js-stellar-sdk`]: https://github.com/stellar/js-stellar-sdk
[`js-stellar-wallets` sdk]: https://github.com/stellar/js-stellar-wallets

AFTER:
[`@stellar/stellar-sdk`]: https://github.com/stellar/js-stellar-sdk
[`@stellar/typescript-wallet-sdk-km`]: https://www.npmjs.com/package/@stellar/typescript-wallet-sdk-km
[`@creit.tech/stellar-wallets-kit`]: https://github.com/AntBachmann/creit-stellar-wallets-kit
```

### Fix 1.6 — Add version pinning note (Issue #13)

After line 86 (after the SvelteKit creation options), add a note:

```markdown
:::caution

This tutorial was built with **Svelte 4**. If `sv create` defaults to Svelte 5, select Svelte 4 when prompted. Svelte 5 introduced breaking changes to the reactivity model that are incompatible with this tutorial's code.

:::
```

---

## File 2: `docs/build/apps/example-application-tutorial/account-creation.mdx`

### Fix 2.1 — Wrong wallet SDK import (Issue #6)

**Line 42:**
```
BEFORE: import { KeyManager, KeyManagerPlugins, KeyType } from "@stellar/wallet-sdk";
AFTER:  import { KeyManager, LocalStorageKeyStore, ScryptEncrypter, KeyType } from "@stellar/typescript-wallet-sdk-km";
```

### Fix 2.2 — Deprecated `stellar-sdk` import (Issue #7)

**Line 43:**
```
BEFORE: import { TransactionBuilder } from "stellar-sdk";
AFTER:  import { TransactionBuilder } from "@stellar/stellar-sdk";
```

### Fix 2.3 — `KeyManagerPlugins.ScryptEncrypter.name` usage (Issue #6 related)

**Line 77:**
```
BEFORE: encrypterName: KeyManagerPlugins.ScryptEncrypter.name,
AFTER:  encrypterName: ScryptEncrypter.name,
```

### Fix 2.4 — `KeyManagerPlugins.LocalStorageKeyStore` usage (Issue #6 related)

**Line 150:**
```
BEFORE: const localKeyStore = new KeyManagerPlugins.LocalStorageKeyStore();
AFTER:  const localKeyStore = new LocalStorageKeyStore();
```

### Fix 2.5 — `KeyManagerPlugins.ScryptEncrypter` registration (Issue #6 related)

**Line 164:**
```
BEFORE: keyManager.registerEncrypter(KeyManagerPlugins.ScryptEncrypter);
AFTER:  keyManager.registerEncrypter(ScryptEncrypter);
```

### Fix 2.6 — Prose references to `js-stellar-wallets` (Issue #5 related)

**Line 20:**
```
BEFORE: ...their pincode to encrypt their secret key before it gets saved to their browser's `localStorage` (this is handled by the [`js-stellar-wallets` SDK]).
AFTER:  ...their pincode to encrypt their secret key before it gets saved to their browser's `localStorage` (this is handled by [`@stellar/typescript-wallet-sdk-km`]).
```

**Line 30:**
```
BEFORE: We will create a Svelte `store` to interact with our user's randomly generated keypair. The store will take advantage of some of the `js-stellar-wallets` SDK to encrypt/decrypt the keypair, as well as sign transactions.
AFTER:  We will create a Svelte `store` to interact with our user's randomly generated keypair. The store will take advantage of `@stellar/typescript-wallet-sdk-km` to encrypt/decrypt the keypair, as well as sign transactions.
```

### Fix 2.7 — Link definition at bottom of file

**Line 193:**
```
BEFORE: [`js-stellar-wallets` sdk]: https://github.com/stellar/js-stellar-wallets
AFTER:  [`@stellar/typescript-wallet-sdk-km`]: https://www.npmjs.com/package/@stellar/typescript-wallet-sdk-km
```

---

## File 3: `docs/build/apps/example-application-tutorial/querying-data.mdx`

### Fix 3.1 — Wrong package import and missing `Horizon` namespace (Issue #8)

**Lines 19-27 — Replace entire import block:**
```
BEFORE:
import { error } from "@sveltejs/kit";
import {
  Server,
  TransactionBuilder,
  Networks,
  StrKey,
  Asset,
} from "stellar-sdk";

AFTER:
import { error } from "@sveltejs/kit";
import {
  TransactionBuilder,
  Networks,
  StrKey,
  Asset,
  Horizon,
} from "@stellar/stellar-sdk";
```

Note: `Server` is removed from the import and replaced with `Horizon`. There is no top-level `Server` export in `@stellar/stellar-sdk` — it must be accessed as `Horizon.Server`.

### Fix 3.2 — `new Server(horizonUrl)` → `new Horizon.Server(horizonUrl)` (Issue #8)

**Line 29:**
```
BEFORE: const server = new Server(horizonUrl);
AFTER:  const server = new Horizon.Server(horizonUrl);
```

### Fix 3.3 — All `@typedef` imports reference wrong package (Issue #8 related)

**Lines 41-47 — Update all type imports:**
```
BEFORE:
/** @typedef {import('stellar-sdk').ServerApi.AccountRecord} AccountRecord */
/** @typedef {import('stellar-sdk').Horizon.ErrorResponseData} ErrorResponseData */
/** @typedef {import('stellar-sdk').ServerApi.PaymentOperationRecord} PaymentOperationRecord */
/** @typedef {import('stellar-sdk').Horizon.BalanceLine} BalanceLine */
/** @typedef {import('stellar-sdk').Horizon.BalanceLineAsset} BalanceLineAsset */
/** @typedef {import('stellar-sdk').Transaction} Transaction */
/** @typedef {import('stellar-sdk').ServerApi.PaymentPathRecord} PaymentPathRecord */

AFTER:
/** @typedef {import('@stellar/stellar-sdk').ServerApi.AccountRecord} AccountRecord */
/** @typedef {import('@stellar/stellar-sdk').Horizon.ErrorResponseData} ErrorResponseData */
/** @typedef {import('@stellar/stellar-sdk').ServerApi.PaymentOperationRecord} PaymentOperationRecord */
/** @typedef {import('@stellar/stellar-sdk').Horizon.BalanceLine} BalanceLine */
/** @typedef {import('@stellar/stellar-sdk').Horizon.BalanceLineAsset} BalanceLineAsset */
/** @typedef {import('@stellar/stellar-sdk').Transaction} Transaction */
/** @typedef {import('@stellar/stellar-sdk').ServerApi.PaymentPathRecord} PaymentPathRecord */
```

### Fix 3.4 — `fetchAccount` function diverges from repo

The tutorial's `fetchAccount` on lines 65-85 differs from the actual repo code. The repo version auto-funds unfunded accounts via Friendbot (since this is testnet). The tutorial version just throws a 404 error. This is a functional divergence — the tutorial code will fail for new accounts that haven't been funded yet.

**Lines 65-85 — Update to match repo:**
```
BEFORE:
export async function fetchAccount(publicKey) {
  if (StrKey.isValidEd25519PublicKey(publicKey)) {
    try {
      let account = await server.accounts().accountId(publicKey).call();
      return account;
    } catch (err) {
      // @ts-ignore
      if (err.response?.status === 404) {
        throw error(404, "account not funded on network");
      } else {
        // @ts-ignore
        throw error(err.response?.status ?? 400, {
          // @ts-ignore
          message: `${err.response?.title} - ${err.response?.detail}`,
        });
      }
    }
  } else {
    throw error(400, { message: "invalid public key" });
  }
}

AFTER:
export async function fetchAccount(publicKey) {
  if (StrKey.isValidEd25519PublicKey(publicKey)) {
    try {
      let account = await server.accounts().accountId(publicKey).call();
      return account;
    } catch (err) {
      // @ts-ignore
      if (err.response?.status === 404) {
        try {
          await fundWithFriendbot(publicKey);
          let account = await server.accounts().accountId(publicKey).call();
          return account;
        } catch (err) {
          throw error(500, {
            message: `Unable to fund account ${publicKey}: ${err.message}`,
          });
        }
      } else {
        // @ts-ignore
        throw error(err.response?.status ?? 400, {
          // @ts-ignore
          message: `${err.response?.title} - ${err.response?.detail}`,
        });
      }
    }
  } else {
    throw error(400, { message: "invalid public key" });
  }
}
```

---

## File 4: `docs/build/apps/example-application-tutorial/anchor-integration/sep1.mdx`

### Fix 4.1 — `StellarTomlResolver` renamed to `StellarToml` (Issue #9)

**Line 13 — Import statement:**
```
BEFORE: import { StellarTomlResolver } from "stellar-sdk";
AFTER:  import { StellarToml } from "@stellar/stellar-sdk";
```

**Line 17 — Method call:**
```
BEFORE: let stellarToml = await StellarTomlResolver.resolve(domain);
AFTER:  let stellarToml = await StellarToml.Resolver.resolve(domain);
```

### Fix 4.2 — Prose reference to `StellarTomlResolver` (Issue #9 related)

**Line 24:**
```
BEFORE:
Strictly speaking, the `StellarTomlResolver` function from the JavaScript SDK is the only function we _need_ to retrieve and use the information provided by the anchor (heck, we could even just write our own `fetch`-based function, and bypass the SDK altogether).

AFTER:
Strictly speaking, the `StellarToml.Resolver` from the JavaScript SDK is the only function we _need_ to retrieve and use the information provided by the anchor (heck, we could even just write our own `fetch`-based function, and bypass the SDK altogether).
```

---

## File 5: `docs/build/apps/example-application-tutorial/anchor-integration/sep10.mdx`

### Fix 5.1 — `Utils` renamed to `WebAuth` (Issue #10)

**Line 117 — Import statement:**
```
BEFORE: import { Utils } from "stellar-sdk";
AFTER:  import { WebAuth } from "@stellar/stellar-sdk";
```

### Fix 5.2 — `Utils.readChallengeTx` → `WebAuth.readChallengeTx` (Issue #10)

**Line 172:**
```
BEFORE: let results = Utils.readChallengeTx(
AFTER:  let results = WebAuth.readChallengeTx(
```

### Fix 5.3 — Logic error in TOML validation (Issue #11)

**Line 128:**
```
BEFORE: if (!WEB_AUTH_ENDPOINT || !TRANSFER_SERVER || !SIGNING_KEY) {
AFTER:  if (!(WEB_AUTH_ENDPOINT || TRANSFER_SERVER) || !SIGNING_KEY) {
```

**Explanation:** The original condition `!A || !B || !C` requires ALL three fields to be present. The corrected condition `!(A || B) || !C` requires at least one of `WEB_AUTH_ENDPOINT` or `TRANSFER_SERVER`, AND requires `SIGNING_KEY`. This matches the actual repo code and the SEP-10 specification: the web auth endpoint can fall back to the transfer server, but a signing key is always required.

### Fix 5.4 — Comment referencing `Utils` (Issue #10 related)

**Lines 170-171:**
```
BEFORE:
    // Use the `readChallengeTx` function from Stellar SDK to read and
    // verify most of the challenge transaction information

AFTER:
    // Use the `readChallengeTx` function from the Stellar SDK's WebAuth
    // module to read and verify most of the challenge transaction information
```

### Fix 5.5 — Missing `error` import

The `getChallengeTransaction` function uses `throw error(500, ...)` but the tutorial code block starting at line 116 doesn't import `error` from `@sveltejs/kit`. The actual repo file imports it.

**Line 118 — Add missing import:**
```
BEFORE:
import { Utils } from "stellar-sdk";
import { fetchStellarToml } from "$lib/stellar/sep1";

AFTER:
import { WebAuth } from "@stellar/stellar-sdk";
import { error } from "@sveltejs/kit";
import { fetchStellarToml } from "$lib/stellar/sep1";
```

Note: The `error` import is already present in the `submitChallengeTransaction` code block later in the file (line 253 area), but is missing from the `getChallengeTransaction` block where it's also used.

---

## File 1 (continued): `overview.mdx` — New Issue #14

### Fix 1.7 — `vite.config.js` code block substantially differs from repo (Issue #14)

The entire `vite.config.js` code block (lines 220-253) has diverged from the repo. Key differences:

**Line 222 — `defineConfig` import source:**
```
BEFORE: import { defineConfig } from "vite";
AFTER:  import { defineConfig } from "vitest/config";
```

**Lines 223-225 — Remove `inject` and `path` imports (no longer used in repo):**
```
BEFORE:
import { NodeGlobalsPolyfillPlugin } from "@esbuild-plugins/node-globals-polyfill";
import inject from "@rollup/plugin-inject";
import path from "path";

AFTER:
import { NodeGlobalsPolyfillPlugin } from "@esbuild-plugins/node-globals-polyfill";
```

**Lines 241-248 — Remove entire `build.rollupOptions` block (no longer in repo):**
```
BEFORE:
  build: {
    rollupOptions: {
      plugins: [
        inject({
          window: path.resolve("src/lib/window.js"),
        }),
      ],
    },
  },

AFTER:
(delete this entire block — the repo no longer uses rollup inject)
```

**Line 251 — Update `ssr.noExternal` array:**
```
BEFORE: noExternal: ["@stellar/wallet-sdk", "@albedo-link/intent"],
AFTER:  noExternal: ["@creit.tech/stellar-wallets-kit", "@stellar/freighter-api", "@lobstrco/signer-extension-api"],
```

**Add `test` section (present in repo, missing from tutorial):**
After the `ssr` block, add:
```js
  test: {
    include: ['src/**/*.{test,spec}.{js,ts}'],
    environment: 'jsdom',
    globals: true,
    setupFiles: './src/setupTest.js',
  },
```

The complete corrected `vite.config.js` block should be:
```js title="/vite.config.js"
import { sveltekit } from "@sveltejs/kit/vite";
import { defineConfig } from "vitest/config";
import { NodeGlobalsPolyfillPlugin } from "@esbuild-plugins/node-globals-polyfill";

export default defineConfig({
  plugins: [sveltekit()],
  optimizeDeps: {
    esbuildOptions: {
      define: {
        global: "globalThis",
      },
      plugins: [
        NodeGlobalsPolyfillPlugin({
          buffer: true,
        }),
      ],
    },
  },
  ssr: {
    noExternal: [
      "@creit.tech/stellar-wallets-kit",
      "@stellar/freighter-api",
      "@lobstrco/signer-extension-api",
    ],
  },
  test: {
    include: ["src/**/*.{test,spec}.{js,ts}"],
    environment: "jsdom",
    globals: true,
    setupFiles: "./src/setupTest.js",
  },
});
```

---

## File 2 (continued): `account-creation.mdx` — New Issue #15

### Fix 2.8 — `confirmCorrectPincode` renamed to `confirmPincode` (Issue #15)

**Line 98:**
```
BEFORE: confirmCorrectPincode: async ({
AFTER:  confirmPincode: async ({
```

This is a method name change. The repo's `walletStore.js` line 96 uses `confirmPincode`. Any other code in the tutorial or repo calling `walletStore.confirmCorrectPincode(...)` would throw a runtime error ("walletStore.confirmCorrectPincode is not a function").

---

## File 3 (continued): `querying-data.mdx` — New Issue #16

### Fix 3.5 — `fetchAccount` missing auto-friendbot-funding logic (Issue #16)

This was already included as Fix 3.4 above (the `fetchAccount` replacement block). The fix replaces the simple 404 throw with the repo's friendbot-retry logic. No additional changes needed — Fix 3.4 already covers this.

---

## Summary of Changes by File

| File | Fixes | Lines Changed |
|------|-------|---------------|
| `overview.mdx` | 7 fixes | ~25 lines modified, ~10 lines added |
| `account-creation.mdx` | 8 fixes | ~12 lines modified |
| `querying-data.mdx` | 4 fixes | ~25 lines modified |
| `anchor-integration/sep1.mdx` | 2 fixes | ~3 lines modified |
| `anchor-integration/sep10.mdx` | 5 fixes | ~6 lines modified |
| **Total** | **26 fixes across 16 issues** | **~81 lines** |

> **Note on "issues" vs "fixes":** There are 16 distinct *problems* but 26 individual *line changes*. A single issue (like Issue #6, wrong wallet SDK) requires multiple edits: the import line, plus every usage of `KeyManagerPlugins.X` throughout the file.

---

## Verification Checklist

After applying all fixes, verify by:

1. [ ] Run `npm create svelte@latest` → confirm it's been replaced with `npx sv create`
2. [ ] Run `npm install tailwindcss@3` → confirm v3 installs
3. [ ] Run `npx tailwindcss init -p` → confirm it generates config files
4. [ ] Run `npm install @stellar/stellar-sdk` → confirm no deprecation warning
5. [ ] Run `npm install @stellar/typescript-wallet-sdk-km` → confirm it installs
6. [ ] Verify `import { StellarToml } from '@stellar/stellar-sdk'` → `StellarToml.Resolver.resolve` works
7. [ ] Verify `import { WebAuth } from '@stellar/stellar-sdk'` → `WebAuth.readChallengeTx` works
8. [ ] Verify `import { Horizon } from '@stellar/stellar-sdk'` → `new Horizon.Server(url)` works
9. [ ] Verify `import { KeyManager, LocalStorageKeyStore, ScryptEncrypter, KeyType } from '@stellar/typescript-wallet-sdk-km'` works
10. [ ] Cross-check every code block against the actual repo source files:
    - `src/lib/stores/walletStore.js`
    - `src/lib/stellar/horizonQueries.js`
    - `src/lib/stellar/sep1.js`
    - `src/lib/stellar/sep10.js`
    - `src/lib/stellar/transactions.js`

---

## Files That Do NOT Need Changes

The following tutorial pages were verified as correct and require no modifications:

- `confirmation-modal.mdx` — No code imports; conceptual content is accurate
- `contacts-list.mdx` — Minimal code; patterns match the repo
- `manage-trust.mdx` — Already uses correct `@stellar/stellar-sdk` and `@stellar/stellar-sdk/rpc` imports
- `payment.mdx` — Already uses correct imports
- `path-payment.mdx` — Already uses correct imports
- `anchor-integration/README.mdx` — Index page, no code
- `anchor-integration/setup.mdx` — Conceptual page, minimal code matches repo
- `anchor-integration/sep6.mdx` — Code examples consistent with repo
- `anchor-integration/sep24.mdx` — Conceptual with correct patterns

---

## Recommended PR Strategy

**Option A: Single PR (recommended)**
One PR titled "Fix BasicPay tutorial: update deprecated packages, imports, and APIs" that applies all 26 fixes (16 issues) across 5 files. This is the cleanest approach since the fixes are all related and interdependent (e.g., changing the install command in overview.mdx is meaningless without also changing the import in account-creation.mdx).

**Option B: Two PRs**
1. "Fix Stellar SDK references in BasicPay tutorial" — covers issues #2, #7, #8, #9, #10, #11 (SDK-related)
2. "Fix tooling, wallet SDK, and code divergence in BasicPay tutorial" — covers issues #1, #3, #4, #5, #6, #12, #13, #14, #15, #16 (tooling and repo-docs divergence)

**Do not** split into per-page PRs. The audit showed that partial fixes (Oct 2024) created the current inconsistency where some pages are correct and others aren't. All fixes should land atomically.

---

## Spanish Translations (i18n)

All 14 tutorial files have corresponding Spanish translations at:
```
i18n/es/docusaurus-plugin-content-docs/current/build/apps/example-application-tutorial/
```

The same code fixes (package names, imports, API calls) must be applied to the Spanish versions. The prose changes (descriptions of packages) will need translation. If translation resources are not immediately available, at minimum apply the code-block fixes to the Spanish files since code is language-agnostic.
