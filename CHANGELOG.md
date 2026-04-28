# Changelog

All notable changes to this skill are documented here.
Format: [Semantic Versioning](https://semver.org) — Added / Changed / Fixed / Removed.

---

## [1.3.0] — 2025-01-28

### Added
- **Multilingual support** — all Claude outputs (plan, findings, summary) now in the user's detected language
- **8 languages in dashboard** — FR, EN, ES, DE, PT, IT, NL, AR (with RTL layout for Arabic)
- Localised date formatting per locale
- Language detection step in Phase 0-A (before any question is asked)
- `LANG` config variable at top of `dashboard-template.js`
- Multilingual auth button locators: `/sign in|connexion|entrar/i`

### Changed
- `references/dashboard-template.js` now ships as a dedicated reference file (was inline in skill body)
- Description triggers now include French and Spanish phrases

### Fixed
- Dashboard `LANG` variable documented and wired to i18n labels

---

## [1.2.0] — 2025-01-27

### Added
- **Dashboard generator** (`scripts/dashboard.js`) — HTML report auto-opens after test run
- `npm run test:dashboard` script — runs tests then generates dashboard in one command
- Stat cards: total / passed / failed / skipped / pass rate / duration
- Colour-coded progress bar in dashboard
- Inline error messages per failing test

### Changed
- `playwright.config.ts` now includes JSON reporter by default (required for dashboard)
- `package.json` ships with 5 standard scripts: test, test:ui, test:dashboard, dashboard, report

### Fixed
- `test:dashboard` uses `;` instead of `&&` — dashboard generates even when tests fail

---

## [1.1.0] — 2025-01-26

### Added
- **Mode C — Generate & Ship** for apps that return `403 "Host not in allowlist"` (Lovable IP block)
- 403 detection as the **first step** of Phase 0-B (not buried in Phase 1)
- `public` project in Playwright config — tests that must run without a stored session
- `authenticated` project — separate from `public`, inherits auth state
- `dotenv-cli` documented and added to install command
- Test data cleanup pattern — CRUD tests now delete created items

### Changed
- `fullyParallel` set to `false` (was `true`) — prevents race conditions with auth setup dependency
- `auth.fixtures.ts` uses named `authedPage` fixture — no longer overrides built-in `page`
- Empty state test uses `items.or(emptyMsg).first()` — eliminates false-positive conditional assertion
- Phase 1-C merged into Phase 1 as a Mode C branch — no more orphaned phase

### Fixed
- `playwright.config.ts` inconsistency between Phase 2 (`reporter: 'html'`) and Phase 3 (JSON) — now one canonical config
- Auth fixture type error — `authedPage: Page` properly typed in `base.extend<>`

---

## [1.0.0] — 2025-01-25

### Added
- Initial skill release
- Phase 0: Discovery (URL probe, App Profile, QA Plan, approval gate)
- Phase 1: Manual QA via web_fetch (pre-test findings)
- Phase 2: Playwright test generation (auth flows, features, mobile)
- Phase 3: Summary table
- Mode A (live app) and Mode B (code/Vitest) support
- Supabase mock patterns (vi.mock + MSW)
- Shadcn/ui component testing patterns
- React Query hook testing
- Auth fixture with `storageState` session reuse
- References: supabase-patterns.md, shadcn-testing.md, coverage-strategy.md
