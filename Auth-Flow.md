# Auth Flow

This page explains what happens at each stage of authentication so you know where to look when something goes wrong.

---

## Startup — what happens before the user does anything

When the app loads, `AuthInitializer` (mounted in `App.jsx`) runs a `useEffect` that:

1. Subscribes to Okta's `authStateManager` — this is the listener that fires whenever auth state changes
2. Calls `oktaAuth.start()` — this tells Okta to evaluate the current session

`oktaAuth.start()` checks for an existing Okta session (e.g. the user already logged in earlier and the session is still valid). Once it finishes evaluating, it fires the subscriber with the result.

While this is happening, `auth.isInitializing` is `true` in Redux. `ProtectedRoute` renders nothing during this time — no redirect, no flash — it just waits.

**Key file:** `src/components/AuthInitializer.jsx`

```
App loads
  └── AuthInitializer mounts
        ├── authStateManager.subscribe(handleAuthState)
        └── oktaAuth.start()
              ├── session found   → handleAuthState({ isAuthenticated: true, ... })
              │                       → dispatch(setCredentials)   → isInitializing: false
              └── no session      → handleAuthState({ isAuthenticated: false, ... })
                                      → dispatch(clearCredentials) → isInitializing: false
```

---

## Login — user clicks "Sign in with Okta"

`LoginPage` has a single button. When clicked it calls `useAuth().login()`, which calls `oktaAuth.signInWithRedirect()`. The browser navigates away to Okta's login page. Nothing else happens in the app at this point.

**Key file:** `src/pages/LoginPage/LoginPage.jsx`, `src/hooks/useAuth.js`

---

## Callback — Okta redirects back

After the user authenticates at Okta, the browser is redirected to `/login/callback` (the `VITE_OKTA_REDIRECT_URI`). The `OktaCallback` page handles this:

1. Calls `handleCallback()` from `useAuth()`
2. `handleCallback()` calls `oktaAuth.token.parseFromUrl()` — this exchanges the authorization code for tokens via Okta's `/token` endpoint
3. User claims (`sub`, `email`, `name`, `groups`) are extracted from the ID token
4. `dispatch(setCredentials({ accessToken, user }))` stores everything in Redux
5. `navigate('/dashboard')` sends the user to the app

If token exchange fails (wrong issuer, expired code, network error), the error is dispatched via `setAuthError` and an error message is shown on the callback page.

**Key file:** `src/pages/OktaCallback/OktaCallback.jsx`

```
Browser lands on /login/callback
  └── OktaCallback mounts
        └── handleCallback()
              ├── success → dispatch(setCredentials) → navigate('/dashboard')
              └── failure → dispatch(setAuthError)   → error shown on page
```

---

## Token renewal — while the user is active

The Okta SDK manages token renewal transparently. When a token is about to expire, Okta fires a new auth state event through `authStateManager`. The `AuthInitializer` subscriber picks this up and calls `dispatch(setCredentials)` with the new token.

One important guard: while renewal is in progress, Okta fires the subscriber with `isPending: true`. The handler ignores this event to avoid incorrectly clearing credentials mid-renewal.

**Key file:** `src/components/AuthInitializer.jsx` — the `if (authState.isPending) return;` line

---

## Logout

`useAuth().logout()` does two things in order:

1. `dispatch(clearCredentials())` — clears Redux state immediately
2. `oktaAuth.signOut()` — redirects the browser to Okta's logout endpoint, which then redirects to `VITE_OKTA_POST_LOGOUT_URI`

**Key file:** `src/hooks/useAuth.js`

---

## Protected routes

`ProtectedRoute` wraps all authenticated pages. It reads from the Redux `auth` slice and makes one of three decisions:

| State | What happens |
|---|---|
| `isInitializing: true` | Renders nothing — waits for Okta to finish evaluating |
| `isAuthenticated: false` | Redirects to `/login`, preserving the original destination in location state |
| `isAuthenticated: true` | Renders the child routes normally |

The original destination is preserved so that after login the user lands where they were trying to go, not always on `/dashboard`.

**Key file:** `src/routes/ProtectedRoute.jsx`

---

## Axios — automatic token injection

Every API call made via `axiosInstance` automatically has the `Authorization: Bearer <token>` header attached. This is done in a request interceptor that reads `accessToken` from the Redux store at the time of each request.

If the server returns a `401`, the response interceptor clears Redux credentials and redirects to Okta login.

You never need to manually attach a token to an API call.

**Key file:** `src/api/axiosInstance.js`

---

## Where to look when something goes wrong

| Symptom | Where to look |
|---|---|
| Blank screen on startup | `AuthInitializer` — `oktaAuth.start()` may have failed; check the console for `[AuthInitializer]` errors |
| Redirected to `/login` immediately | `ProtectedRoute` — `isAuthenticated` is false; check if `AuthInitializer` is mounted and `oktaAuth.start()` completed |
| 400 error on Okta redirect | `VITE_OKTA_REDIRECT_URI` — must include the full path (`/login/callback`), not just the origin |
| 401 on token exchange | `VITE_OKTA_ISSUER` — must match the Okta org that owns the Client ID |
| Error shown on `/login/callback` | `OktaCallback` — check the console for `[OktaCallback]` errors; the `authError` in Redux will contain the message |
| User logged out unexpectedly during use | `AuthInitializer` — check if `isPending` guard is in place; token renewal may have been misread as a logout |
