# Coverage Strategy for Lovable Apps

## Recommended thresholds (vitest)

```ts
// vite.config.ts
test: {
  coverage: {
    provider: 'v8',
    thresholds: {
      lines: 70,
      branches: 65,
      functions: 70,
    },
    exclude: [
      'src/integrations/**',   // Supabase generated types — don't test
      'src/components/ui/**',  // Shadcn primitives — don't test (tested upstream)
      'src/lib/utils.ts',      // cn() utility — don't test
      '**/*.d.ts',
      '**/*.config.*',
    ],
  },
},
```

## What to test vs. skip

| Always test | Usually skip |
|---|---|
| Custom hooks with logic | Shadcn/ui primitives |
| Auth flows | Supabase client setup |
| Form validation | Generated type files |
| Business logic | CSS/Tailwind utilities |
| Data transforms | Static landing pages |
| Error states | Simple layout wrappers |

## GitHub Actions CI setup

```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm run test:coverage
      - run: npx playwright install --with-deps
      - run: npx playwright test
        env:
          VITE_SUPABASE_URL: ${{ secrets.SUPABASE_URL }}
          VITE_SUPABASE_ANON_KEY: ${{ secrets.SUPABASE_ANON_KEY }}
```

## Lovable-specific: testing with real Supabase (optional)

For integration tests that hit real Supabase, use a test project:

```ts
// src/test/supabase-test-client.ts
import { createClient } from '@supabase/supabase-js';

export const testSupabase = createClient(
  import.meta.env.VITE_SUPABASE_TEST_URL,
  import.meta.env.VITE_SUPABASE_TEST_ANON_KEY
);
```

Create a separate Supabase project for tests, with RLS policies mirroring production.
Run `supabase db reset` before each test run to start clean.
