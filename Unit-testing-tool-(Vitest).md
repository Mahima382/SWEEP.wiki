<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Testing Tool — Vitest</h1>
<p><strong>Prepared By:</strong> Lamia Tabassum Disha</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#1-what-is-vitest">What is Vitest?</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#2-why-vitest-for-sweep">Why Vitest for SWEEP</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#3-vitest-vs-jest">Vitest vs Jest</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#4-installation">Installation</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#5-configuration">Configuration</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#6-writing-unit-tests">Writing Unit Tests</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#7-writing-integration-tests">Writing Integration Tests</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#8-running-tests">Running Tests</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#9-coverage-report">Coverage Report</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#10-test-file-structure">Test File Structure</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#11-references">References</a></li>
</ol>
<hr>
<h2>1. What is Vitest?</h2>
<p><strong>Vitest</strong> is a JavaScript testing framework built by the Vite team. It runs unit and
integration tests using the same transformation pipeline that Vite already uses to build
the application.</p>
<blockquote>
<p>Because SWEEP's frontend is built with <strong>Vite</strong>, Vitest reuses the existing build
configuration. There is no separate transform layer to configure and no duplicate
settings to keep in sync.</p>
</blockquote>

Property | Detail
-- | --
Developer | Vite team (VoidZero)
Version used | Vitest 4.1.11
Language | JavaScript / TypeScript
Type | Unit + integration testing framework
API | Jest-compatible (describe, test, expect, beforeEach)
License | MIT (free and open source)


<hr>
<h2>11. References</h2>
<ol>
<li>https://vitest.dev/guide/</li>
<li>https://vitest.dev/guide/projects</li>
<li>https://vitest.dev/config/</li>
<li>https://testing-library.com/docs/react-testing-library/intro</li>
<li>https://github.com/ladjs/supertest</li>
</ol></body></html><!--EndFragment-->
</body>
</html># Testing Tool — Vitest

**Prepared By:** Lamia Tabassum Disha

---

## Table of Contents

1. [[What is Vitest?](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#1-what-is-vitest)](#1-what-is-vitest)
2. [[Why Vitest for SWEEP](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#2-why-vitest-for-sweep)](#2-why-vitest-for-sweep)
3. [[Vitest vs Jest](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#3-vitest-vs-jest)](#3-vitest-vs-jest)
4. [[Installation](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#4-installation)](#4-installation)
5. [[Configuration](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#5-configuration)](#5-configuration)
6. [[Writing Unit Tests](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#6-writing-unit-tests)](#6-writing-unit-tests)
7. [[Writing Integration Tests](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#7-writing-integration-tests)](#7-writing-integration-tests)
8. [[Running Tests](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#8-running-tests)](#8-running-tests)
9. [[Coverage Report](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#9-coverage-report)](#9-coverage-report)
10. [[Test File Structure](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#10-test-file-structure)](#10-test-file-structure)
11. [[References](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#11-references)](#11-references)

---

## 1. What is Vitest?

**Vitest** is a JavaScript testing framework built by the Vite team. It runs unit and
integration tests using the same transformation pipeline that Vite already uses to build
the application.

> Because SWEEP's frontend is built with **Vite**, Vitest reuses the existing build
> configuration. There is no separate transform layer to configure and no duplicate
> settings to keep in sync.

| Property | Detail |
|----------|--------|
| **Developer** | Vite team (VoidZero) |
| **Version used** | Vitest 4.1.11 |
| **Language** | JavaScript / TypeScript |
| **Type** | Unit + integration testing framework |
| **API** | Jest-compatible (`describe`, `test`, `expect`, `beforeEach`) |
| **License** | MIT (free and open source) |

---

## 2. Why Vitest for SWEEP

SWEEP uses **React 18 + Vite** on the frontend and **Express.js + MySQL** on the backend.
Vitest covers both from a single configuration file.

**1. Native fit with the Vite frontend**
The frontend is a Vite project. Vitest reads the same `vite.config.js`, so JSX and module
resolution work with no extra setup. A Jest setup would need Babel, `babel-jest`, a
`babel.config.js`, and `moduleNameMapper` entries for CSS and image imports.

**2. One tool for frontend and backend**
Using the `projects` option, one `npm test` command runs React component tests in a
`jsdom` environment and Express/model tests in a `node` environment — reported together.

**3. Jest-compatible API**
`describe`, `test`, `expect`, `beforeEach`, and `afterEach` behave identically. Only mock
helpers differ: `vi.fn()` replaces `jest.fn()`.

**4. Works with Supertest for integration testing**
Express routes are tested by sending real HTTP requests through Supertest without
starting the server manually.

**5. Built-in coverage**
`vitest run --coverage` produces statement, branch, function, and line coverage using the
V8 provider. This supports **NFR-31**, which requires documentation and quality coverage
across critical modules.

**6. Fast**
Test files run in parallel and reuse Vite's transform cache, so the suite stays quick as
the project grows.

---

## 3. Vitest vs Jest

Both were evaluated. Jest is the more established tool, but it was designed before
Vite existed and assumes a CommonJS-first, Babel-based pipeline.

| Criteria | Vitest ✅ Selected | Jest |
|----------|-------------------|------|
| Works with Vite frontend | ✅ Shares `vite.config.js` | ⚠️ Needs Babel + `babel-jest` |
| Config files required | 1 (`vitest.config.js`) | 3–4 (jest config, babel config, mocks) |
| JSX transform | ✅ Built in via Vite | ⚠️ Requires `@babel/preset-react` |
| CSS / asset imports in tests | ✅ Handled by Vite | ⚠️ Requires `moduleNameMapper` stubs |
| Frontend + backend in one command | ✅ `projects` option | ⚠️ Requires multiple Jest configs |
| Supertest integration tests | ✅ Supported | ✅ Supported |
| Coverage built in | ✅ V8 provider | ✅ Istanbul |
| API familiarity | ✅ Same as Jest | ✅ Industry standard |
| Ecosystem maturity | ⚠️ Newer | ✅ Larger |

> **Decision:** Vitest was selected because SWEEP's frontend is a Vite project. Choosing
> Jest would mean maintaining a second, parallel build configuration purely for tests.

---

## 4. Installation

Run from the project root (`SWEEP/`):

```bash
npm install --save-dev vitest jsdom @vitest/coverage-v8
npm install --save-dev @testing-library/react @testing-library/jest-dom
npm install --save-dev supertest
```

| Package | Purpose |
|---------|---------|
| `vitest` | Test runner |
| `jsdom` | Simulates a browser DOM for React component tests |
| `@vitest/coverage-v8` | Coverage reporting |
| `@testing-library/react` | Renders React components in tests |
| `@testing-library/jest-dom` | Extra DOM matchers (`toBeInTheDocument`, `toHaveTextContent`) |
| `supertest` | Sends HTTP requests to the Express app for integration tests |

---

## 5. Configuration

### `vitest.config.js` (project root)

```js
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  test: {
    globals: true,
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
      include: ['frontend/src/**/*.jsx', 'backend/**/*.js'],
    },
    projects: [
      {
        test: {
          name: 'backend',
          environment: 'node',
          include: ['backend/**/*.test.js'],
          globals: true,
        },
      },
      {
        plugins: [react()],
        test: {
          name: 'frontend',
          environment: 'jsdom',
          setupFiles: ['./vitest.setup.js'],
          include: ['frontend/src/**/*.test.{js,jsx}'],
          globals: true,
        },
      },
    ],
  },
});
```

### `vitest.setup.js` (project root)

```js
import '@testing-library/jest-dom';
```

### `package.json` scripts

```json
"scripts": {
  "test":          "vitest run",
  "test:watch":    "vitest",
  "test:coverage": "vitest run --coverage"
}
```

> **Note on `projects` vs `workspace`:** older tutorials use a separate
> `vitest.workspace.js` file. That option was deprecated in Vitest 3.2 and replaced by the
> `projects` array inside the root config, shown above. Both are functionally the same,
> but `projects` is the current supported form.

---

## 6. Writing Unit Tests

### JavaScript class — `backend/maxfinder.test.js`

```js
import { describe, test, expect, beforeEach } from 'vitest';
import MaxFinder from './maxfinder';

let finder;

beforeEach(() => {
  finder = new MaxFinder('test');
});

describe('MaxFinder', () => {
  test('findMax returns larger of two numbers', () => {
    expect(finder.findMax(10, 25)).toBe(25);
  });

  test('findMaxOfThree returns largest', () => {
    expect(finder.findMaxOfThree(5, 12, 8)).toBe(12);
  });

  test('findMaxFromArray returns max', () => {
    expect(finder.findMaxFromArray([3, 7, 1, 9, 4])).toBe(9);
  });
});
```

> The backend uses CommonJS (`module.exports`). Vitest resolves this correctly — an
> `import` statement in the test file works against a `module.exports` source file.

### React component — `frontend/src/components/StatusBadge.test.jsx`

```jsx
import { describe, test, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import StatusBadge from './StatusBadge';

describe('StatusBadge', () => {
  test('renders the status text', () => {
    render(<StatusBadge status="Completed" />);
    expect(screen.getByTestId('badge')).toHaveTextContent('Completed');
  });
});
```

### Mocking

Vitest uses `vi` where Jest uses `jest`:

```js
import { vi, test, expect } from 'vitest';

test('calls the handler once when clicked', () => {
  const handleClick = vi.fn();
  handleClick();
  expect(handleClick).toHaveBeenCalledTimes(1);
});
```

| Jest | Vitest |
|------|--------|
| `jest.fn()` | `vi.fn()` |
| `jest.mock()` | `vi.mock()` |
| `jest.spyOn()` | `vi.spyOn()` |
| `jest.clearAllMocks()` | `vi.clearAllMocks()` |

---

## 7. Writing Integration Tests

Express routes are tested with **Supertest**, which sends real HTTP requests to the app
without binding a port.

### `backend/auth.test.js` — FR-02 Login

```js
import { describe, test, expect } from 'vitest';
import request from 'supertest';
import app from './app';

describe('POST /api/auth/login', () => {
  test('returns 200 and a token for valid credentials', async () => {
    const res = await request(app)
      .post('/api/auth/login')
      .send({ email: 'house@sweep.eco', password: 'Password1!' });

    expect(res.status).toBe(200);
    expect(res.body).toHaveProperty('token');
    expect(res.body.role).toBe('household');
  });

  test('returns 401 for invalid credentials', async () => {
    const res = await request(app)
      .post('/api/auth/login')
      .send({ email: 'wrong@sweep.eco', password: 'nope' });

    expect(res.status).toBe(401);
  });
});
```

> For this to work, `app.js` must export the Express app and `server.js` must be the only
> file that calls `app.listen()`. This separation is already part of the project structure.

---

## 8. Running Tests

### Run everything once

```bash
npm test
```

**Output:**

```
 RUN  v4.1.11

 ✓  backend   backend/auth.test.js (2 tests) 43ms
 ✓  backend   backend/maxfinder.test.js (3 tests) 5ms
 ✓  frontend  frontend/src/components/StatusBadge.test.jsx (1 test) 49ms

 Test Files  3 passed (3)
      Tests  6 passed (6)
   Duration  2.26s
```

Each line is tagged with its project name (`backend` / `frontend`), so it is clear which
environment a test ran in.

### Watch mode

```bash
npm run test:watch
```

Re-runs only the affected tests when a file is saved.

### Run a single project

```bash
npx vitest run --project backend
npx vitest run --project frontend
```

---

## 9. Coverage Report

```bash
npm run test:coverage
```

**Output:**

```
-------------------|---------|----------|---------|---------|
File               | % Stmts | % Branch | % Funcs | % Lines |
-------------------|---------|----------|---------|---------|
All files          |   94.11 |    83.33 |   85.71 |     100 |
 backend           |   93.75 |    83.33 |   83.33 |     100 |
  app.js           |    90.9 |      100 |      50 |     100 |
  maxfinder.js     |     100 |       50 |     100 |     100 |
 ...src/components |     100 |      100 |     100 |     100 |
  StatusBadge.jsx  |     100 |      100 |     100 |     100 |
-------------------|---------|----------|---------|---------|
```

| Column | Meaning |
|--------|---------|
| **% Stmts** | Statements executed during tests |
| **% Branch** | `if` / `else` branches exercised |
| **% Funcs** | Functions called |
| **% Lines** | Lines covered |

An HTML report is also written to `coverage/index.html` for a line-by-line view.

---

## 10. Test File Structure

Test files sit next to the source files they cover and end in `.test.js` or `.test.jsx`.

```
SWEEP/
├── vitest.config.js
├── vitest.setup.js
│
├── backend/
│   ├── maxfinder.js
│   ├── maxfinder.test.js              ← unit test
│   ├── app.js
│   ├── auth.test.js                   ← integration test (Supertest)
│   ├── controllers/
│   │   ├── wasteController.js
│   │   └── wasteController.test.js
│   └── models/
│       ├── Listing.js
│       └── Listing.test.js
│
└── frontend/src/
    ├── components/
    │   ├── ui.jsx
    │   └── ui.test.jsx
    ├── views/
    │   ├── CollectorDashboard.jsx
    │   └── CollectorDashboard.test.jsx
    └── hooks/
        ├── useWasteListings.js
        └── useWasteListings.test.js
```

### Naming convention

| Source file | Test file |
|-------------|-----------|
| `maxfinder.js` | `maxfinder.test.js` |
| `StatusBadge.jsx` | `StatusBadge.test.jsx` |
| `wasteController.js` | `wasteController.test.js` |

---

## 11. References

1. https://vitest.dev/guide/
2. https://vitest.dev/guide/projects
3. https://vitest.dev/config/
4. https://testing-library.com/docs/react-testing-library/intro
5. https://github.com/ladjs/supertest