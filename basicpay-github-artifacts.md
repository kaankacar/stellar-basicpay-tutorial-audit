# BasicPay Tutorial — GitHub Issue & PR Artifacts

**Repo:** `stellar/stellar-docs`
**Reference fix guide:** `basicpay-tutorial-fixes.md`
**Audit date:** 2026-02-17

There are 3 logical groups of fixes, each tracked as one issue and one PR.
Work on them in order (Group 1 is highest severity, Group 3 is lowest).

---

## Group 1: Stellar JavaScript SDK Migration

**Issues covered:** #2, #7, #8, #9, #10, #11
**Severity:** 5 Critical + 1 Medium
**Files touched:** `overview.mdx`, `account-creation.mdx`, `querying-data.mdx`, `anchor-integration/sep1.mdx`, `anchor-integration/sep10.mdx`

---

### Issue

**Title:**
```
docs(basicpay): update stellar-sdk imports to @stellar/stellar-sdk and fix renamed APIs
```

**Body:**
```
## Problem

The BasicPay tutorial contains broken imports and API calls due to the `stellar-sdk`
→ `@stellar/stellar-sdk` package migration. Multiple pages will throw runtime errors
when followed as written.

Specifically:
- The tutorial installs `stellar-sdk` (deprecated since Aug 2023), which now prints a
  deprecation warning instead of working correctly. The repo uses `@stellar/stellar-sdk@^12.3.0`.
- Several API names were renamed in the new package:
  - `Server` (top-level) → `Horizon.Server`
  - `StellarTomlResolver` → `StellarToml.Resolver`
  - `Utils` → `WebAuth`
- A logic error was introduced in the `sep10.mdx` TOML validation condition when the
  code was partially updated.

## Affected pages

| Page | Issue | Broken since |
|------|-------|-------------|
| Overview | `npm install stellar-sdk` installs deprecated package | Aug 22, 2023 |
| Account Creation | `import ... from "stellar-sdk"` — deprecated path | Aug 22, 2023 |
| Querying Data | `new Server(url)` — `Server` is not a top-level export | Aug 22, 2023 |
| SEP-1 | `StellarTomlResolver.resolve()` — class was renamed | Aug 22, 2023 |
| SEP-10 | `Utils.readChallengeTx()` — namespace was renamed; logic error in validation | Aug 22, 2023 |

## Changes needed

Refer to `basicpay-tutorial-fixes.md` for exact BEFORE/AFTER per line.

- **overview.mdx** (Fix 1.3): `stellar-sdk` → `@stellar/stellar-sdk` in install command
- **account-creation.mdx** (Fix 2.6): `"stellar-sdk"` → `"@stellar/stellar-sdk"` in import
- **querying-data.mdx** (Fix 3.1–3.2): Add `Horizon` to import; change `new Server()` → `new Horizon.Server()`
- **anchor-integration/sep1.mdx** (Fix 4.1–4.2): `StellarTomlResolver` → `StellarToml`, update method call and prose
- **anchor-integration/sep10.mdx** (Fix 5.1–5.5): `Utils` → `WebAuth`, fix logic error in validation condition, add missing `error` import

## Verification

After applying fixes, confirm:
- `import { Horizon } from '@stellar/stellar-sdk'` → `new Horizon.Server(url)` instantiates correctly
- `import { StellarToml } from '@stellar/stellar-sdk'` → `StellarToml.Resolver.resolve()` works
- `import { WebAuth } from '@stellar/stellar-sdk'` → `WebAuth.readChallengeTx()` exists
- No `"stellar-sdk"` string (without `@stellar/` prefix) remains in the 5 affected files

## Notes

The i18n Spanish translations at `i18n/es/docusaurus-plugin-content-docs/current/build/apps/example-application-tutorial/`
need the same code-block changes applied in parallel.
```

---

### PR Description

**Title:**
```
docs(basicpay): update stellar-sdk imports to @stellar/stellar-sdk and fix renamed APIs
```

**Body:**
```
Fixes #<ISSUE_NUMBER>

## Summary

Updates the BasicPay tutorial to use `@stellar/stellar-sdk` (the current package)
instead of the deprecated `stellar-sdk`, and fixes three API renames that were
introduced when the package was migrated.

## Changes

### `docs/build/apps/example-application-tutorial/overview.mdx`
- Install command: `stellar-sdk` → `@stellar/stellar-sdk`

### `docs/build/apps/example-application-tutorial/account-creation.mdx`
- Import path: `"stellar-sdk"` → `"@stellar/stellar-sdk"`

### `docs/build/apps/example-application-tutorial/querying-data.mdx`
- Added `Horizon` to destructured import
- `new Server(horizonUrl)` → `new Horizon.Server(horizonUrl)`

### `docs/build/apps/example-application-tutorial/anchor-integration/sep1.mdx`
- Import: `StellarTomlResolver` → `StellarToml`
- Method call: `StellarTomlResolver.resolve()` → `StellarToml.Resolver.resolve()`
- Updated prose reference to match new name

### `docs/build/apps/example-application-tutorial/anchor-integration/sep10.mdx`
- Import: `Utils` → `WebAuth`
- Method call: `Utils.readChallengeTx()` → `WebAuth.readChallengeTx()`
- Fixed validation condition: `!A || !B || !C` → `!(A || B) || !C` (matches repo and SEP-10 spec)
- Added missing `error` import from `@sveltejs/kit` in `getChallengeTransaction` block
- Updated comment referencing `Utils`

### i18n
- Applied all code-block changes to the corresponding Spanish translation files under
  `i18n/es/docusaurus-plugin-content-docs/current/build/apps/example-application-tutorial/`

## Testing

Verified each changed import/API call against the actual `stellar/basic-payment-app`
repo source files at commit `<COMMIT_HASH>`.
```

---

## Group 2: Wallet SDK Migration

**Issues covered:** #3, #5, #6, #12, #15
**Severity:** 2 Critical + 2 Minor + 1 Medium
**Files touched:** `overview.mdx`, `account-creation.mdx`

---

### Issue

**Title:**
```
docs(basicpay): replace @stellar/wallet-sdk with @stellar/typescript-wallet-sdk-km and fix wallet imports
```

**Body:**
```
## Problem

The BasicPay tutorial references `@stellar/wallet-sdk` throughout the setup and
account creation pages, but this is the wrong package. The actual repo uses:
- `@stellar/typescript-wallet-sdk-km` for key management
- `@creit.tech/stellar-wallets-kit` for wallet connections

The API surface is different: the old package used `KeyManagerPlugins.ScryptEncrypter`
and `KeyManagerPlugins.LocalStorageKeyStore` as nested exports; the new package exports
them as top-level named exports (`ScryptEncrypter`, `LocalStorageKeyStore`).
Additionally, the method `confirmCorrectPincode` was renamed to `confirmPincode` in the
actual repo, which would cause a runtime "function not found" error.

## Affected pages

| Page | Issue | Details |
|------|-------|---------|
| Overview | Install command uses wrong package name | `@stellar/wallet-sdk` → `@stellar/typescript-wallet-sdk-km` + `@creit.tech/stellar-wallets-kit` |
| Overview | Prose describes "js-stellar-wallets SDK" which doesn't exist in repo | Minor — wrong package name in description |
| Overview | Doesn't mention `@creit.tech/stellar-wallets-kit` at all | Minor — missing package |
| Account Creation | Import uses old package with old API shape | `KeyManagerPlugins.X` → direct named exports |
| Account Creation | `confirmCorrectPincode` was renamed to `confirmPincode` | Runtime error |

## Changes needed

Refer to `basicpay-tutorial-fixes.md` for exact BEFORE/AFTER per line.

- **overview.mdx** (Fix 1.4): Replace `@stellar/wallet-sdk` with `@stellar/typescript-wallet-sdk-km` and add `@creit.tech/stellar-wallets-kit` in install command
- **overview.mdx** (Fix 1.5): Update prose to reference correct package names
- **overview.mdx** (Fix 1.6): Add mention of `@creit.tech/stellar-wallets-kit` in the dependency description
- **account-creation.mdx** (Fix 2.1–2.5): Update import from `@stellar/wallet-sdk` to `@stellar/typescript-wallet-sdk-km`; replace `KeyManagerPlugins.ScryptEncrypter` → `ScryptEncrypter` and `KeyManagerPlugins.LocalStorageKeyStore` → `LocalStorageKeyStore` throughout the file
- **account-creation.mdx** (Fix 2.8): `confirmCorrectPincode` → `confirmPincode`

## Verification

After applying fixes:
- `import { KeyManager, LocalStorageKeyStore, ScryptEncrypter, KeyType } from '@stellar/typescript-wallet-sdk-km'` resolves correctly
- No `KeyManagerPlugins` references remain in `account-creation.mdx`
- No `confirmCorrectPincode` references remain in `account-creation.mdx`
- Install command in `overview.mdx` no longer references `@stellar/wallet-sdk`

## Notes

The i18n Spanish translations need the same code-block changes applied.
```

---

### PR Description

**Title:**
```
docs(basicpay): replace @stellar/wallet-sdk with @stellar/typescript-wallet-sdk-km and fix wallet imports
```

**Body:**
```
Fixes #<ISSUE_NUMBER>

## Summary

Replaces the deprecated `@stellar/wallet-sdk` package with the packages the repo
actually uses, and updates all import paths and API calls in the account creation
tutorial to match.

## Changes

### `docs/build/apps/example-application-tutorial/overview.mdx`
- Install command: `@stellar/wallet-sdk` → `@stellar/typescript-wallet-sdk-km @creit.tech/stellar-wallets-kit`
- Updated prose description to reference correct package names (removed "js-stellar-wallets SDK")
- Added `@creit.tech/stellar-wallets-kit` to the list of dependencies the app uses

### `docs/build/apps/example-application-tutorial/account-creation.mdx`
- Import: `@stellar/wallet-sdk` → `@stellar/typescript-wallet-sdk-km`
- Import: `KeyManagerPlugins` removed; `ScryptEncrypter` and `LocalStorageKeyStore` are now direct named exports
- All usages of `KeyManagerPlugins.ScryptEncrypter` → `ScryptEncrypter`
- All usages of `KeyManagerPlugins.LocalStorageKeyStore` → `LocalStorageKeyStore`
- Method rename: `confirmCorrectPincode` → `confirmPincode`

### i18n
- Applied all code-block changes to the corresponding Spanish translation files under
  `i18n/es/docusaurus-plugin-content-docs/current/build/apps/example-application-tutorial/`

## Testing

Verified all import shapes and method names against `src/lib/stores/walletStore.js` in
the `stellar/basic-payment-app` repo at commit `<COMMIT_HASH>`.
```

---

## Group 3: Development Tooling and Code Drift

**Issues covered:** #1, #4, #13, #14, #16
**Severity:** 2 Critical + 2 Medium + 1 Minor
**Files touched:** `overview.mdx`, `querying-data.mdx`

---

### Issue

**Title:**
```
docs(basicpay): fix broken CLI commands, pin Tailwind v3, and sync vite.config.js with repo
```

**Body:**
```
## Problem

Several setup commands in the BasicPay tutorial fail on current tooling, and the
`vite.config.js` code block has significantly diverged from the actual repo. Developers
following the tutorial from the beginning will hit failures before writing any app code.

### Broken CLI commands

1. `npm create svelte@latest` — `create-svelte@7.0.0` (Oct 22, 2024) deprecated this
   command and replaced it with `npx sv create`. Running the old command prints a
   deprecation notice and exits without scaffolding the project.

2. `npm install tailwindcss` (no version pin) — installs Tailwind v4 (released Jan 21,
   2025), which removed the `init` command entirely. The tutorial then runs
   `npx tailwindcss init -p`, which fails with "Unknown command: init".

### Missing Svelte version guidance

`npx sv create` now defaults to Svelte 5 (released Oct 2024). The BasicPay tutorial
and its reference repo use Svelte 4. Without guidance to select Svelte 4 during setup,
developers will scaffold a Svelte 5 project and encounter incompatibilities.

### Diverged vite.config.js

The `vite.config.js` code block in `overview.mdx` has drifted significantly from the
repo. Key differences:
- `defineConfig` is imported from `"vite"` in the tutorial but from `"vitest/config"` in the repo
- The tutorial includes a `build.rollupOptions` block with `inject` that no longer exists in the repo
- `ssr.noExternal` lists `@stellar/wallet-sdk` and `@albedo-link/intent` but the repo
  uses `@creit.tech/stellar-wallets-kit`, `@stellar/freighter-api`, `@lobstrco/signer-extension-api`
- The `test` configuration block present in the repo is entirely missing from the tutorial

### fetchAccount behavior difference

`querying-data.mdx` shows a simplified `fetchAccount` that throws on 404 (unfunded account).
The actual repo has friendbot-retry logic: if the account is not found on testnet, it
automatically funds it via friendbot and retries. The tutorial version produces different
behavior for developers on testnet.

## Affected pages

| Page | Issue | Broken since |
|------|-------|-------------|
| Overview | `npm create svelte@latest` deprecated | Oct 22, 2024 |
| Overview | `tailwindcss` installs v4, breaks `init -p` | Jan 21, 2025 |
| Overview | No Svelte 4 pinning guidance | Oct 2024 |
| Overview | `vite.config.js` block differs from repo | ~mid-2024 (gradual drift) |
| Querying Data | `fetchAccount` missing friendbot-retry logic | Unknown (never matched) |

## Changes needed

Refer to `basicpay-tutorial-fixes.md` for exact BEFORE/AFTER per line.

- **overview.mdx** (Fix 1.1): `npm create svelte@latest` → `npx sv create`; update wizard prompt options to match `sv` interface; add Svelte 4 selection guidance
- **overview.mdx** (Fix 1.2): `tailwindcss` → `tailwindcss@3` in install command
- **overview.mdx** (Fix 2.7): Add note to select Svelte 4 during `sv create` setup
- **overview.mdx** (Fix 1.7): Sync entire `vite.config.js` block with repo — update `defineConfig` import, remove `build.rollupOptions`, update `ssr.noExternal`, add `test` config block
- **querying-data.mdx** (Fix 3.3–3.4): Replace simplified `fetchAccount` with the repo version that includes friendbot-retry logic for unfunded testnet accounts

## Verification

After applying fixes:
- `npx sv create` scaffolds the project successfully with Svelte 4 selected
- `npm install tailwindcss@3` installs v3; `npx tailwindcss init -p` generates config files
- `vite.config.js` block matches `stellar/basic-payment-app` repo source exactly
- `fetchAccount` in the tutorial matches `src/lib/stellar/horizonQueries.js` in the repo

## Notes

The i18n Spanish translations need the same code-block changes applied. Prose changes
(descriptions of the `sv` command and Svelte 4 guidance) will need translation.
```

---

### PR Description

**Title:**
```
docs(basicpay): fix broken CLI commands, pin Tailwind v3, and sync vite.config.js with repo
```

**Body:**
```
Fixes #<ISSUE_NUMBER>

## Summary

Fixes three setup commands that break on current tooling versions, adds missing Svelte 4
version guidance, syncs the `vite.config.js` code block with the actual repo, and updates
`fetchAccount` to match the repo's friendbot-retry implementation.

## Changes

### `docs/build/apps/example-application-tutorial/overview.mdx`

**SvelteKit scaffolding:**
- `npm create svelte@latest my-basic-payment-app` → `npx sv create my-basic-payment-app`
- Updated wizard prompt options to match the `sv` CLI interface
- Added instruction to select Svelte 4 during the setup wizard (repo uses Svelte 4; `sv create` now defaults to Svelte 5)

**Tailwind CSS:**
- `tailwindcss` → `tailwindcss@3` in the install command (Tailwind v4 removed the `init` command)

**vite.config.js:**
- `import { defineConfig } from "vite"` → `import { defineConfig } from "vitest/config"`
- Removed `inject` and `path` imports (no longer used in repo)
- Removed `build.rollupOptions` block (removed from repo)
- Updated `ssr.noExternal` to match repo: `@creit.tech/stellar-wallets-kit`, `@stellar/freighter-api`, `@lobstrco/signer-extension-api`
- Added `test` configuration block (present in repo, was missing from tutorial)

### `docs/build/apps/example-application-tutorial/querying-data.mdx`

**fetchAccount:**
- Replaced simplified throw-on-404 implementation with the repo's friendbot-retry version
- On testnet: if account not found, fund via friendbot and retry fetch
- Matches `src/lib/stellar/horizonQueries.js` in the repo

### i18n
- Applied all code-block changes to the corresponding Spanish translation files under
  `i18n/es/docusaurus-plugin-content-docs/current/build/apps/example-application-tutorial/`
- Prose changes (sv command description, Svelte 4 guidance) flagged for translation

## Testing

Verified CLI command behavior and `vite.config.js` contents against:
- `npm` registry timestamps confirming deprecation dates
- `stellar/basic-payment-app` repo source at commit `<COMMIT_HASH>`
```
