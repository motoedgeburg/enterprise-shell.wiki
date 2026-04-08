# Adding a New Screen

This is a concrete walkthrough of every step required to add a new screen to the app. The example screen is a **Reports** page at `/reports`.

---

## 1. Create the page folder and files

```
src/pages/Reports/
├── ReportsPage.jsx
├── messages.js
└── tests/
    └── ReportsPage.test.jsx
```

**`messages.js`** — all strings for this screen live here, never hardcoded in the component:

```js
import { defineMessages } from 'react-intl';

export default defineMessages({
  PAGE_TITLE: {
    id: 'reports.pageTitle',
    defaultMessage: 'Reports',
  },
  NO_DATA: {
    id: 'reports.noData',
    defaultMessage: 'No reports available.',
  },
});
```

**`ReportsPage.jsx`** — pull everything from hooks, nothing from props:

```jsx
import { Typography } from 'antd';
import { useIntl } from 'react-intl';

import messages from './messages';

const { Title } = Typography;

const ReportsPage = () => {
  const intl = useIntl();

  return (
    <div>
      <Title level={2}>{intl.formatMessage(messages.PAGE_TITLE)}</Title>
    </div>
  );
};

export default ReportsPage;
```

---

## 2. Add the route

Open `src/routes/index.jsx`. Add a lazy import at the top and a `<Route>` inside the protected zone:

```jsx
const ReportsPage = lazy(() => import('../pages/Reports/ReportsPage.jsx'));
```

```jsx
<Route element={<ProtectedRoute />}>
  <Route element={<AppLayout />}>
    <Route path="/dashboard" element={<Dashboard />} />
    <Route path="/reports" element={<ReportsPage />} />   {/* add this */}
    {/* ... */}
  </Route>
</Route>
```

The route is automatically protected — `ProtectedRoute` wraps everything inside that block.

---

## 3. Add the nav item

Open `src/components/AppLayout.jsx`. Find the `items` array passed to the `<Menu>` and add an entry:

```jsx
{
  key: '/reports',
  icon: <BarChartOutlined />,
  label: intl.formatMessage(messages.NAV_REPORTS),
}
```

Add the corresponding message to `src/components/messages.js`:

```js
NAV_REPORTS: {
  id: 'appLayout.navReports',
  defaultMessage: 'Reports',
},
```

---

## 4. Fetch data (if needed)

If the screen needs data from the API, call the service function directly inside the component using a `useEffect` and local state. Do not put per-screen API data in Redux.

```jsx
import { useEffect, useState } from 'react';
import { getReports } from '../../api/reportsService';

const ReportsPage = () => {
  const [reports, setReports] = useState([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    setLoading(true);
    getReports()
      .then(setReports)
      .finally(() => setLoading(false));
  }, []);

  // ...
};
```

The Axios instance handles the Bearer token automatically — you do not need to pass it.

If your screen needs reference data (departments, statuses, etc.), use `useLookups()` — it is already fetched and cached in Redux by the time the user reaches any protected page.

```jsx
const { departments } = useLookups();
```

---

## 5. Add an MSW handler (for dev and tests)

Open `src/mocks/handlers.js` and add a handler for the new endpoint:

```js
http.get('/api/reports', () => {
  return HttpResponse.json({ data: [] });
}),
```

If you need seed data, add it to `src/mocks/data.js`.

---

## 6. Write the test

See [Writing Tests](Writing-Tests) for full patterns. The minimum for a new screen:

```jsx
import { screen } from '@testing-library/react';
import { renderWithProviders } from '../../../renderUtils';
import ReportsPage from '../ReportsPage';

describe('ReportsPage', () => {
  it('renders the page title', async () => {
    renderWithProviders(<ReportsPage />);
    expect(screen.getByText('Reports')).toBeInTheDocument();
  });
});
```

---

## Checklist

- [ ] `src/pages/Reports/ReportsPage.jsx` created
- [ ] `src/pages/Reports/messages.js` created — no hardcoded strings in the component
- [ ] Route added in `src/routes/index.jsx` (lazy import + `<Route>`)
- [ ] Nav item added in `src/components/AppLayout.jsx`
- [ ] MSW handler added in `src/mocks/handlers.js`
- [ ] Test file created at `src/pages/Reports/tests/ReportsPage.test.jsx`
