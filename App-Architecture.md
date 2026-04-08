# App Architecture

## Folder structure

```
src/
├── api/          # Axios instance + service functions (one file per resource)
├── components/   # Shared UI: AppLayout, AuthInitializer, form field components
├── hooks/        # Custom hooks — the primary way components access data
├── mocks/        # MSW handlers and in-memory data (dev/test only)
├── pages/        # One folder per screen, co-located with its tests
├── routes/       # Route tree and ProtectedRoute guard
├── store/        # Redux store and slices (auth, lookups)
└── utils/        # Pure validator functions and their i18n messages
```

Each page folder owns everything related to that screen:

```
pages/
└── Search/
    ├── SearchPage.jsx
    ├── messages.js        ← all strings for this screen
    └── tests/
        └── SearchPage.test.jsx
```

---

## The hooks-first pattern

Components in this project **do not receive data as props**. They pull what they need directly from hooks.

### Old approach (prop drilling)
```jsx
// Parent passes everything down manually
<RecordForm
  user={user}
  departments={departments}
  statuses={statuses}
  onSubmit={handleSubmit}
  isLoading={isLoading}
  error={error}
  // ... 20 more props
/>
```

### New approach (hooks)
```jsx
// Component owns its data — no props needed
const RecordForm = () => {
  const { user } = useAuth();
  const { departments, statuses } = useLookups();
  // ...
};
```

This keeps components self-contained and eliminates the need to thread data through intermediate components that don't use it.

---

## How data flows through the app

```
Redux Store
  ├── auth slice      → useAuth() / useAppSelector(state => state.auth)
  └── lookups slice   → useLookups() / useAppSelector(state => state.lookups)

Okta (external)
  └── AuthInitializer → dispatches setCredentials / clearCredentials into auth slice

Backend API
  └── axiosInstance   → automatically attaches Bearer token from auth slice
      ├── lookupsService  → dispatched via fetchLookups thunk → lookups slice
      └── recordsService  → called directly from page components
```

The key rule: **components never call the API directly**. They call service functions (`recordsService.getRecord(id)`) and dispatch results to Redux or keep them in local state.

---

## Redux slices

There are two slices:

| Slice | What it holds | Who writes to it |
|---|---|---|
| `auth` | `accessToken`, `user`, `isAuthenticated`, `isInitializing`, `error` | `AuthInitializer`, `OktaCallback`, `useAuth` |
| `lookups` | `departments`, `statuses`, `employmentTypes`, etc. | `fetchLookups` async thunk |

Neither slice should grow beyond its current concern. If you need new global state, discuss before adding a slice — most per-screen state belongs in local `useState`, not Redux.

---

## Mock mode

When `VITE_ENABLE_MOCKS=true`, the app:
- Skips Okta entirely — auth state is set directly in Redux with a mock user
- Intercepts all API calls via MSW and returns data from `src/mocks/data.js`
- Bypasses `ProtectedRoute` so you can navigate freely without logging in

This is the mode used during development when you don't have a backend or Okta credentials available. All tests also run in mock mode.
