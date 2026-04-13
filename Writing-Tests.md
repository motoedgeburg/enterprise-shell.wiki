# Writing Tests

Tests use **Vitest** (replaces Jest) and **React Testing Library**. The API is almost identical to Jest — `describe`, `it`, `expect`, `beforeEach`, `vi.fn()` instead of `jest.fn()`, `vi.mock()` instead of `jest.mock()`. If you know Jest, you already know Vitest.

Tests are **co-located** with their source files:

```
src/pages/Reports/
├── ReportsPage.jsx
└── tests/
    └── ReportsPage.test.jsx
```

---

## The test helper — `renderUtils.jsx`

`src/renderUtils.jsx` provides everything you need to render a component in tests:

```js
import { renderWithProviders, buildStore, MOCK_USER, AUTHED_STATE } from '../../../renderUtils';
```

| Export | What it does |
|---|---|
| `renderWithProviders(ui, options)` | Renders with Redux store, IntlProvider, MemoryRouter, and MSW active |
| `buildStore(authOverrides)` | Creates a Redux store; pass partial auth state to override defaults |
| `MOCK_USER` | A fake user object (`sub`, `email`, `name`, `groups`) |
| `AUTHED_STATE` | Pre-built auth slice state with `isAuthenticated: true` and `MOCK_USER` |

---

## Basic page test

```jsx
import { screen } from '@testing-library/react';
import { renderWithProviders } from '../../../renderUtils';
import ReportsPage from '../ReportsPage';

describe('ReportsPage', () => {
  it('renders the page title', () => {
    renderWithProviders(<ReportsPage />);
    expect(screen.getByText('Reports')).toBeInTheDocument();
  });
});
```

---

## Testing with auth state

By default `renderWithProviders` starts with an authenticated user. To test unauthenticated or initializing states, pass a custom store:

```jsx
import { buildStore } from '../../../renderUtils';

it('redirects to login when not authenticated', () => {
  const store = buildStore({ isAuthenticated: false, isInitializing: false });
  renderWithProviders(<ProtectedRoute />, { store });
  expect(screen.getByText('Sign in with Okta')).toBeInTheDocument();
});

it('renders nothing while auth is initializing', () => {
  const store = buildStore({ isInitializing: true });
  const { container } = renderWithProviders(<ProtectedRoute />, { store });
  expect(container).toBeEmptyDOMElement();
});
```

---

## Testing API calls (MSW)

MSW intercepts all requests automatically in tests — you do not need to mock `axios` or `fetch`. The handlers in `src/mocks/handlers.js` apply to all tests.

To override a handler for a specific test, use `server.use()`:

```jsx
import { server } from '../../../mocks/server';
import { http, HttpResponse } from 'msw';

it('shows an error when the API fails', async () => {
  server.use(
    http.get('/api/reports', () => HttpResponse.json({ error: 'Server error' }, { status: 500 }))
  );

  renderWithProviders(<ReportsPage />);
  expect(await screen.findByText('Something went wrong')).toBeInTheDocument();
});
```

The override lasts only for that test — MSW resets handlers between tests automatically.

---

## How MSW works under the hood

Understanding the full request interception chain helps when debugging test failures or writing new handlers.

### Bootstrap chain

When Vitest starts, `setupTests.js` runs before any test file:

```
setupTests.js
  ├─ polyfills (TextEncoder, TextDecoder, ReadableStream, etc.)
  ├─ configures Axios to use the fetch adapter (critical — see below)
  ├─ server.listen({ onUnhandledRequest: 'error' })   ← MSW starts intercepting
  ├─ afterEach → server.resetHandlers()                ← clears per-test overrides
  └─ afterAll  → server.close()                        ← stops interception
```

`server` is created in `src/mocks/server.js` — it just calls `setupServer(...handlers)` with the handler array from `src/mocks/handlers.js`.

### Request interception flow

When a component calls a service (e.g. `recordsService.search()`), here is what actually happens:

```
Component
  → recordsService.search(filters)
    → axios.get('/api/records/search', { params })
      → fetch('http://localhost:3000/api/records/search?name=...')   ← Axios fetch adapter
        → MSW intercepts the fetch call (never hits the network)
          → matched handler in handlers.js runs
            → handler reads from db (src/mocks/data.js)
              → returns HttpResponse.json(data)
            → response flows back through fetch → Axios → service → component
```

**Key point:** no real HTTP request ever leaves the process. MSW patches the global `fetch` function so all requests are intercepted in-memory.

### What's real vs. what's mocked

| Layer | Real or mocked? |
|---|---|
| Component code | Real — your actual JSX and hooks run |
| Service layer (`recordsService`, `lookupsService`) | Real — your actual Axios calls execute |
| Axios | Real — it builds the request and parses the response |
| Network / `fetch()` | **Mocked** — MSW intercepts here |
| Backend API | **Mocked** — `handlers.js` acts as a fake Spring Boot controller |
| Database | **Mocked** — `data.js` provides an in-memory store with seed data |

This means your tests exercise the full frontend stack (component → hook → service → Axios) with only the network boundary faked.

### The mock data layer (`src/mocks/data.js`)

`data.js` exports a `db` object that simulates a database with seed records. The handlers use it like a real backend would use a repository:

| `db` method | Spring Boot equivalent |
|---|---|
| `db.findAll()` | `repository.findAll()` |
| `db.findById(id)` | `repository.findById(id)` |
| `db.search(filters)` | `repository.findAll(spec)` with filter predicates |
| `db.create(body)` | `repository.save(new Entity(...))` — generates a UUID |
| `db.update(id, body)` | `repository.save(existing.merge(body))` |

Seed records are defined at the top of `data.js` and loaded into memory when the module is first imported. Each test gets a fresh copy because `server.resetHandlers()` runs after every test.

### Why the fetch adapter matters

Axios defaults to `XMLHttpRequest` in browser-like environments (jsdom). MSW v2 intercepts `fetch`, not `XMLHttpRequest`. Without the fetch adapter, Axios requests would bypass MSW entirely and fail with network errors.

This is configured in `setupTests.js`:

```js
import fetchAdapter from '@haverstack/axios-fetch-adapter';
axios.defaults.adapter = fetchAdapter;
```

If you ever see `Network Error` or `ECONNREFUSED` in tests, the first thing to check is whether the fetch adapter is configured.

---

## Testing forms and validation

Test the user's experience, not the internal form state. Use `fireEvent` or `userEvent` to interact with fields and check what appears on screen.

```jsx
import { screen, fireEvent } from '@testing-library/react';

it('shows a validation error when email is empty', async () => {
  renderWithProviders(<MyForm />);

  // Touch the field without entering a value
  fireEvent.blur(screen.getByLabelText('Email'));

  expect(await screen.findByText('Required')).toBeInTheDocument();
});

it('disables the submit button when the form is invalid', () => {
  renderWithProviders(<MyForm />);
  expect(screen.getByRole('button', { name: 'Save' })).toBeDisabled();
});
```

For Ant Design `Select`, `Switch`, and `CheckboxGroup` — these components do not work well with jsdom. The field wrapper components (`SelectField`, `SwitchField`, `CheckboxGroupField`) are mocked in tests with simple native equivalents. You can find these mocks in `src/renderUtils.jsx`. Just use `renderWithProviders` and they are applied automatically.

---

## Testing mock mode vs real mode (`IS_MOCK_MODE`)

Some modules behave differently based on `VITE_ENABLE_MOCKS`. To test the real-mode branch in isolation, use a separate `*.mock.test.jsx` file with `vi.stubEnv` and `vi.resetModules`:

```jsx
// useAuth.mock.test.jsx
describe('useAuth — mock mode', () => {
  beforeEach(async () => {
    vi.stubEnv('VITE_ENABLE_MOCKS', 'true');
    vi.resetModules();
    // dynamically import AFTER stubbing the env
    const { useAuth } = await import('../useAuth');
    // ...
  });
});
```

This pattern is needed because Vite evaluates `import.meta.env` at module load time, not at call time. Resetting modules forces a fresh evaluation with the new env value.

---

## Mocking Okta

Okta is mocked with `vi.mock` using a class constructor so `new OktaAuth()` returns the mock instance correctly under Vitest's ESM module system. Use `vi.hoisted()` to declare the mock object so it is available inside the factory:

```jsx
const oktaMock = vi.hoisted(() => ({
  authStateManager: {
    subscribe: vi.fn(),
    unsubscribe: vi.fn(),
  },
  start: vi.fn().mockResolvedValue(undefined),
  stop: vi.fn(),
  signInWithRedirect: vi.fn().mockResolvedValue(undefined),
}));

vi.mock('@okta/okta-auth-js', () => ({
  OktaAuth: class {
    constructor() { return oktaMock; }
  },
}));
```

See `src/components/tests/AuthInitializer.test.jsx` for a complete example.

---

## What to test

Focus on **behavior**, not implementation:

| Test this | Not this |
|---|---|
| The page title appears | The component called `useIntl` |
| An error message shows when the API fails | The component called `setError(true)` |
| The submit button is disabled when the form is invalid | The form's internal `hasValidationErrors` value |
| Clicking Save calls the service with the right data | The component's internal `handleSubmit` function |

A good test describes what the user sees or does, not how the code is structured.
