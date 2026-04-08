# Enterprise Shell — Developer Wiki

This wiki is the reference guide for developers working on this project. It explains how the app is structured, how things work behind the scenes, and how to get things done correctly — from adding a new screen to debugging an Okta issue.

---

## Pages

- [App Architecture](App-Architecture) — folder structure, the hooks-first pattern, and how data flows through the app
- [Auth Flow](Auth-Flow) — what happens at every stage: startup, login, callback, token renewal, logout, and errors
- [Adding a New Screen](Adding-a-New-Screen) — step-by-step walkthrough from file creation to navigation to tests
- [Forms and Validation](Forms-and-Validation) — field components, the validation hook, and how to compose rules
- [Writing Tests](Writing-Tests) — test structure, patterns used in this project, and how to test a new screen

---

## The most important shift from the old project

In the old project, data was passed down through component props — sometimes 20 or 30 props deep. In this project, **components own nothing and receive nothing as props**. Every piece of data a component needs comes from a hook:

- Auth state → `useAuth()`
- Lookups (departments, statuses, etc.) → `useLookups()`
- Form validation → `useValidators()`
- Redux store → `useAppSelector()`

If you find yourself passing more than one or two props to a component, stop — there is almost certainly a hook or selector that should own that data instead.
