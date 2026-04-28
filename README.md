# lovable-qa

> A Claude skill for QA testing of apps built with [Lovable](https://lovable.dev) — React + Vite + Supabase + Shadcn/ui.

## What it does

When installed, this skill turns Claude into a QA engineer specialized in Lovable apps. Give it a URL, and it will:

1. **Probe** the deployed app (detect routes, auth, features)
2. **Propose** a prioritized QA plan for your approval
3. **Generate** a complete Playwright test suite (or Vitest for component tests)
4. **Deliver** an HTML dashboard that auto-opens after every test run

All interactions happen in the **user's language** — French, English, Spanish, Arabic, Portuguese, German, Italian, Dutch, and more.

---

## Installation

### Via Claude.ai Skills (recommended)

1. Download [`lovable-qa.skill`](./lovable-qa.skill) from the [Releases](../../releases) page
2. In Claude.ai → Settings → Skills → Upload skill
3. Done — the skill activates automatically when you mention testing a Lovable app

### Manual (Claude Code / API)

```bash
git clone https://github.com/your-org/lovable-qa
# Point your Claude config to the SKILL.md
```

---

## Usage

Just describe what you want in any supported language:

```
# French
QA mon app Lovable : https://my-app.lovable.app

# English
Test my Lovable app at https://my-app.lovable.app, login: user@test.com / pass123

# Spanish
Prueba mi app: https://my-app.lovable.app — es una app de gestión de tareas
```

Claude will ask for anything missing and walk you through the full flow.

---

## Three modes

| Mode | When | Output |
|---|---|---|
| **A — Live App QA** | App is deployed, you give a URL | Playwright tests run against the live URL |
| **B — Code QA** | You've exported to GitHub | Vitest + RTL component tests |
| **C — Generate & Ship** | App returns 403 (Lovable IP block) | Full test suite to run locally |

> Most users start with **Mode A**. Mode C is triggered automatically when Lovable blocks server access.

---

## Generated test suite structure

```
e2e/
├── fixtures/
│   ├── auth.setup.ts        ← login once, session saved to disk
│   └── auth.fixtures.ts     ← named authedPage fixture
├── auth.spec.ts             ← sign in, wrong password, redirect
├── [feature].spec.ts        ← one file per main feature
scripts/
└── dashboard.js             ← HTML dashboard generator
playwright.config.ts         ← canonical config with JSON reporter
package.json
.env.test                    ← credentials (gitignored)
```

### Running tests

```bash
npm install
npx playwright install chromium

npm run test:dashboard   # run tests → open dashboard automatically
npm run test:ui          # Playwright visual mode (great for debugging)
npm run dashboard        # regenerate dashboard from last run
npm run report           # open full Playwright HTML report
```

---

## Dashboard

After each run, `qa-dashboard.html` is generated and opened automatically. It shows:

- **Overall status** banner (PASS / FAIL / PARTIAL)
- **6 stat cards** — total, passed, failed, skipped, pass rate, duration
- **Colour-coded progress bar**
- **Results by feature** — with inline error messages and retry counts
- **Localised** labels and date format matching the user's language

Set the language at the top of `scripts/dashboard.js`:
```js
const LANG = 'fr'; // 'fr' | 'en' | 'es' | 'de' | 'pt' | 'it' | 'nl' | 'ar'
```

---

## Supported languages

| Code | Language | RTL |
|---|---|---|
| `en` | English | No |
| `fr` | French | No |
| `es` | Spanish | No |
| `de` | German | No |
| `pt` | Portuguese (BR) | No |
| `it` | Italian | No |
| `nl` | Dutch | No |
| `ar` | Arabic | Yes |

---

## Skill file structure

```
lovable-qa/
├── SKILL.md                          ← main skill (loaded when triggered)
└── references/
    ├── supabase-patterns.md          ← advanced Supabase mock patterns
    ├── shadcn-testing.md             ← Shadcn/ui component test patterns
    ├── coverage-strategy.md          ← Vitest thresholds + CI setup
    └── dashboard-template.js         ← full dashboard generator source
```

Reference files are loaded **on demand** — only when Claude needs them during test generation. The main `SKILL.md` stays under 400 lines.

---

## Stack coverage

| Layer | Tech | Testing tool |
|---|---|---|
| UI components | React + Shadcn/ui + Tailwind | Playwright / Vitest + RTL |
| State / data | TanStack Query | Vitest + MSW |
| Backend / auth | Supabase | Playwright (E2E) / vi.mock (unit) |
| Routing | React Router v6 | MemoryRouter in unit tests |
| E2E | Full deployed app | Playwright |

---

## Common Lovable bugs this skill tests for

| Symptom | Root cause |
|---|---|
| Data loads then disappears | RLS kicks in after async auth resolves |
| Form submits silently | Missing `.error` handler on Supabase mutation |
| Protected page flashes content | Auth guard races the initial render |
| "Failed to fetch" on prod only | Env vars not set in Lovable Project Settings |
| Dialog won't close after save | State not reset after mutation |
| Realtime updates missing | RLS blocks the channel subscription |
| CRUD tests pollute the DB | No cleanup after `insert` in tests |

---

## Contributing

PRs welcome for:
- New language translations in `dashboard-template.js`
- Additional Shadcn/ui component patterns in `references/shadcn-testing.md`
- New Supabase mock patterns in `references/supabase-patterns.md`
- Bug pattern additions

---

## License

MIT
