---
name: "lovable-qa"
description: >
  QA specialist for apps built with Lovable (React + Vite + Supabase + Shadcn/ui).
  ALWAYS use this skill when the user mentions testing, bugs, quality, or coverage
  in the context of a Lovable or vibe-coded project. Triggers on: "QA my app",
  "test my Lovable app", "run QA on", "write tests", "test this app", "my app has
  a bug", "check quality", "add E2E tests", "set up Playwright", "mock Supabase",
  "test my auth", "test my forms", "test my hooks", "improve coverage",
  "tester mon app", "faire des tests", "QA mon appli", "prueba mi app",
  or any mention of testing/quality for a Lovable/vibe-coded project.
  ALWAYS start with Phase 0. Never skip the QA plan validation step.
---

# Lovable QA Engineer

QA strategy and test generation for **Lovable apps** — deployed React + Vite + Supabase + Shadcn/ui SPAs.

---

## Phase 0 — Discovery (ALWAYS first, no exceptions)

**Do not write a single line of test code before completing this phase.**

### 0-A — Detect language + collect inputs

**Language first:** Identify the language the user is writing in. Respond in that language for the entire session — all questions, plans, findings, and summaries. If ambiguous, ask once. Supported: FR, EN, ES, AR, PT, DE, NL, IT, ZH, JA. Default to EN if unclear.

Then, if the user hasn't provided these, ask in **their language** in one message:
- 🌐 App URL (deployed Lovable app)
- 🔑 Test credentials (email + password) — skip if they said "public" or no auth is visible
- 📝 What does the app do? (one sentence)

### 0-B — Probe the app

Lovable apps are React SPAs — `web_fetch` returns a near-empty `<div id="root">` shell.
Do not infer UI from HTML body. Do this instead:

**Step 1 — 403 check (do this first):**
Fetch the root URL. If response contains `"Host not in allowlist"` or status 403 → immediately announce it in the user's language, mark it as a Critical finding, and set mode to **C**. Do not attempt further fetches.

**Step 2 — If accessible:**
Extract `<title>`, `<meta name="description">`, `og:` tags. Then probe: `/login`, `/signup`, `/dashboard`, `/app`, `/settings`, `/profile` — note which respond vs 404.

**Step 3 — Build App Profile:**
Show the user (in their language) for confirmation before building the plan:

```
🔍 [App Name]
────────────────────────────────
Description:   [from user]
Auth:          yes (email+password | magic link | OAuth) | no
Routes found:  [list]
Main features: [inferred from description + routes]
Mode:          A | B | C
Language:      [detected]
────────────────────────────────
[Confirmation question in user's language]
```

### 0-C — QA Plan

Derive test items from the real app profile — never copy example items verbatim.
Present the plan **in the user's language**. Always include:
- Auth tests if the app has auth (Critical priority)
- One happy path + one error/edge case per main feature (High)
- Form validation, network errors (Medium)
- Mobile/responsive (Low)

```
📋 [App Name] — QA Plan
Mode: A | B | C
[Scope in user's language]

 #   Test                                 Type    Priority
────────────────────────────────────────────────────────
 1   [Auth — sign in valid]               E2E     🔴 Critical
 2   [Auth — wrong password]              E2E     🔴 Critical
 3   [Auth — unauthed redirect]           E2E     🔴 Critical
 4   [Feature 1 — happy path]             E2E     🟠 High
 5   [Feature 1 — empty state]            E2E     🟠 High
 6   [Feature 2 — CRUD]                  E2E     🟠 High
 7   [Form validation]                    E2E     🟡 Medium
 8   [Network error handled]              E2E     🟡 Medium
 9   [Mobile responsive]                  E2E     🟢 Low

Estimated: ~[N] files, ~[N] tests

[Confirmation question in user's language]
```

### 0-D — Gate

Stop. Do not proceed until the user confirms or requests changes. Never skip this gate.

---

## Phase 1 — Pre-Test Manual Check (Mode A only)

Use `web_fetch` on Critical + High URLs. Report findings in the user's language:

```
🔎 [Pre-Test Findings label in user's language]
────────────────────────────────────────────────
GET /         → 200 ✅  "[Page title]"
GET /login    → 200 ✅
GET /settings → 404 ⚠️  [skip or verify]
────────────────────────────────────────────────
[N issue(s) found]
```

**Mode C:** Skip this phase entirely. Instead output in the user's language:
```
⛔ [403 finding label] — "Host not in allowlist"
[Explanation in user's language: Lovable blocks server IPs.
 Generating local test suite instead. Run time: ~3 min.]
```

---

## Phase 2 — Generate Test Files

Work Critical → High → Medium → Low. Announce each: `[1/9] ...`

**Test names: always in English** (Playwright convention, universal tooling).
**Comments and `describe()` labels: in user's language.**

### File structure

```
e2e/
├── fixtures/
│   ├── auth.setup.ts        ← login once, save session
│   └── auth.fixtures.ts     ← named fixture with stored session
├── auth.spec.ts
├── [feature].spec.ts
└── scripts/
    └── dashboard.js         ← always included (see Phase 3)
playwright.config.ts
package.json
.env.test                    ← TEST_EMAIL / TEST_PASSWORD (gitignored)
```

### `playwright.config.ts` — canonical version (use this always)

```ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: false,          // false when using auth setup dependency
  retries: 1,
  reporter: [
    ['list'],
    ['html',  { open: 'never', outputFolder: 'playwright-report' }],
    ['json',  { outputFile: 'playwright-results.json' }],  // required for dashboard
  ],
  use: {
    baseURL: 'https://your-app.lovable.app',
    screenshot: 'only-on-failure',
    video:      'retain-on-failure',
    actionTimeout: 10_000,
  },
  projects: [
    { name: 'setup', testMatch: /auth\.setup\.ts/ },
    {
      name: 'authenticated',
      dependencies: ['setup'],
      use: { storageState: 'e2e/fixtures/.auth-state.json' },
    },
    {
      name: 'public',           // tests that must run without a session
      use: { storageState: { cookies: [], origins: [] } },
    },
  ],
});
```

### Auth fixtures

```ts
// e2e/fixtures/auth.setup.ts
import { test as setup, expect } from '@playwright/test';
const authFile = 'e2e/fixtures/.auth-state.json';

setup('authenticate', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel(/email/i).fill(process.env.TEST_EMAIL!);
  await page.getByLabel(/password/i).fill(process.env.TEST_PASSWORD!);
  await page.getByRole('button', { name: /sign in|connexion|entrar/i }).click();
  await expect(page).toHaveURL(/dashboard|app|home/, { timeout: 15_000 });
  await page.context().storageState({ path: authFile });
});
```

```ts
// e2e/fixtures/auth.fixtures.ts
import { test as base, Page } from '@playwright/test';

// Named fixture — does NOT override built-in `page`
export const test = base.extend<{ authedPage: Page }>({
  authedPage: async ({ page }, use) => {
    await page.goto('/dashboard');
    await use(page);
  },
});
export { expect } from '@playwright/test';
```

`.env.test` (add to `.gitignore`):
```
TEST_EMAIL=test@yourapp.com
TEST_PASSWORD=YourStrongPassword1!
```

Load env in tests: add `require('dotenv').config({ path: '.env.test' })` to a `global-setup.ts`, or use `dotenv-cli`:
```bash
npm install -D dotenv-cli
# then: npx dotenv -e .env.test -- playwright test
```

### Auth test pattern (add to `public` project)

```ts
// e2e/auth.spec.ts  (runs in 'public' project — no stored session)
import { test, expect } from '@playwright/test';

test('signs in with valid credentials', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel(/email/i).fill(process.env.TEST_EMAIL!);
  await page.getByLabel(/password/i).fill(process.env.TEST_PASSWORD!);
  await page.getByRole('button', { name: /sign in|connexion/i }).click();
  await expect(page).toHaveURL(/dashboard|app|home/, { timeout: 15_000 });
});

test('shows error with wrong password', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel(/email/i).fill('user@example.com');
  await page.getByLabel(/password/i).fill('wrong-password');
  await page.getByRole('button', { name: /sign in|connexion/i }).click();
  await expect(page.getByText(/invalid|incorrect|error|erreur/i)).toBeVisible();
});

test('unauthenticated user is redirected', async ({ page }) => {
  await page.goto('/dashboard');
  await expect(page).toHaveURL(/login|signin|connexion/);
});
```

### Feature test pattern (add to `authenticated` project)

```ts
// e2e/[feature].spec.ts
import { test, expect } from './fixtures/auth.fixtures';

test('creates a new item', async ({ authedPage: page }) => {
  await page.getByRole('button', { name: /new|create|add|nouveau|crear/i }).click();
  await page.getByLabel(/name|title|nom|titre/i).fill('Test Item QA');
  await page.getByRole('button', { name: /save|submit|enregistrer|guardar/i }).click();
  await expect(page.getByText('Test Item QA')).toBeVisible();
  // Cleanup: delete the created item to avoid data pollution
  await page.getByText('Test Item QA').locator('..').getByRole('button', { name: /delete|supprimer/i }).click();
});

test('shows empty state correctly', async ({ authedPage: page }) => {
  // Do NOT use a conditional assertion — always assert something
  const items = page.locator('[class*="card"], article, [data-testid*="item"]');
  const emptyMsg = page.getByText(/no .* yet|aucun|vide|empty|sin resultado/i);
  // One of these must be visible — fail clearly if neither is
  await expect(items.or(emptyMsg).first()).toBeVisible({ timeout: 8_000 });
});
```

### Mode B — Vitest (only after GitHub export)

```bash
npm install -D vitest @vitest/ui jsdom @testing-library/react \
  @testing-library/jest-dom @testing-library/user-event msw dotenv-cli
```

`vite.config.ts` — test block:
```ts
test: {
  globals: true, environment: 'jsdom',
  setupFiles: ['./src/test/setup.ts'],
  coverage: {
    provider: 'v8',
    exclude: ['src/components/ui/**', 'src/integrations/**', '**/*.d.ts'],
  },
}
```

See `references/supabase-patterns.md` for mock patterns, RLS, Storage, Realtime.
See `references/shadcn-testing.md` for Dialog, Select, Combobox, Toast, DataTable.

---

## Phase 3 — Dashboard (always include)

Every suite must ship with `scripts/dashboard.js`. See `references/dashboard-template.js` for the full source.

### `package.json` scripts (always use this exact set)

```json
{
  "scripts": {
    "test":           "playwright test",
    "test:ui":        "playwright test --ui",
    "test:dashboard": "playwright test; node scripts/dashboard.js",
    "dashboard":      "node scripts/dashboard.js",
    "report":         "playwright show-report"
  }
}
```

> Note: use `;` not `&&` — dashboard should generate even when tests fail.

The dashboard reads `playwright-results.json` (generated by the JSON reporter) and produces `qa-dashboard.html` with:
- Overall PASS/FAIL/PARTIAL banner
- Stat cards: total / passed / failed / skipped / pass rate / duration
- Colour-coded progress bar
- Results grouped by feature file
- Inline error messages for failures
- Labels and date format adapted to the detected language

Pass the language to the dashboard via a config line at the top of `dashboard.js`:
```js
const LANG = 'fr'; // ← set to detected language: 'fr' | 'en' | 'es' | 'ar' | 'pt' | 'de'
```

### Conversation summary (after Phase 2, in user's language)

```
✅ QA [Complete / Terminé / Completado] — [App Name]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 [File]                        [Tests]  [Covers]
──────────────────────────────────────────────
 e2e/auth.spec.ts                 3     [Auth]
 e2e/[feature].spec.ts            4     [Feature]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 Total: [N] tests · [N] files · dashboard ✓

▶ npm run test:dashboard
▶ npm run test:ui

⚠️  [Findings / Problèmes] : [list or "none"]
📌 [Next steps in user's language]
```

---

## Common Lovable Bug Patterns

| Symptom | Likely cause | Test approach |
|---|---|---|
| Data loads then disappears | RLS kicks in post-auth | Assert data visible 2s after load |
| Form submits silently, nothing changes | Missing `.error` handler on mutation | Mode B: mock Supabase error, assert toast |
| Protected page flashes then redirects | Auth guard is async, render races it | Assert redirect completes before asserting content |
| "Failed to fetch" on prod only | Env vars missing in Lovable Settings | Check Lovable dashboard → Project Settings → Env |
| Dialog won't close after save | State not reset after mutation | Click confirm → assert dialog gone + data changed |
| Realtime updates not appearing | RLS blocks the channel subscription | Open two pages, mutate one, `expect()` update in other |
| CRUD tests pollute the database | No cleanup after create | Always delete created items at end of test |

---

## Reference Files

| File | Read when |
|---|---|
| `references/supabase-patterns.md` | Chained queries, RLS, Storage, Edge Functions, Realtime mocks |
| `references/shadcn-testing.md` | Dialog, Select, Combobox, Toast (Sonner), DatePicker, DataTable |
| `references/coverage-strategy.md` | Vitest coverage thresholds, CI/GitHub Actions, what to exclude |
| `references/dashboard-template.js` | Full source of the QA dashboard generator script |
