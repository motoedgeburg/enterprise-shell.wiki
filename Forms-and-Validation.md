# Forms and Validation

## How forms work

Forms use **React Final Form**. The `<Form>` component manages all form state internally — you do not keep form values in `useState` or Redux. The only things that come from outside the form are initial values and the submit handler.

```jsx
import { Form } from 'react-final-form';

const MyForm = () => (
  <Form
    onSubmit={(values) => saveRecord(values)}
    initialValues={{ name: '', email: '' }}
    render={({ handleSubmit, hasValidationErrors, submitting }) => (
      <form onSubmit={handleSubmit}>
        {/* fields go here */}
        <Button htmlType="submit" disabled={hasValidationErrors || submitting}>
          Save
        </Button>
      </form>
    )}
  />
);
```

---

## Field components

Every form field is a wrapper component in `src/components/fields/`. They bridge React Final Form's `<Field>` to Ant Design inputs and handle:
- Connecting to form state (value, onChange, onBlur)
- Displaying validation errors when the field is touched
- Forwarding a `validate` prop to Final Form

**Never use Ant Design inputs directly inside a form.** Always use the field components.

| Component | Use for |
|---|---|
| `TextField` | Any plain text input |
| `EmailField` | Email addresses |
| `PhoneField` | Phone numbers — auto-formats to `(NXX) NXX-XXXX` as the user types |
| `SsnField` | SSNs — masked, auto-formats to `XXX-XX-XXXX` |
| `SelectField` | Dropdowns — pass `options: [{ value, label }]` |
| `TextAreaField` | Multi-line text — pass `rows` |
| `DateField` | Dates — stores as ISO string in form state |
| `RadioGroupField` | Radio buttons |
| `CheckboxGroupField` | Multiple checkboxes — stores `string[]` |
| `SwitchField` | Boolean toggle |

```jsx
import { TextField, EmailField, SelectField } from '../../components/fields';

<TextField name="firstName" label="First Name" />
<EmailField name="email" label="Email" />
<SelectField name="department" label="Department" options={departments} />
```

---

## Validation

### The `useValidators` hook

Validators live in `src/utils/validators.js` as pure functions. The `useValidators()` hook wires them to localized error messages via `react-intl`.

Always use the hook — never import validators directly from `validators.js` in a component, because you would lose the localized messages.

```jsx
import { useValidators } from '../../hooks/useValidators';

const MyForm = () => {
  const { required, email, minLength, composeValidators } = useValidators();

  return (
    <Form ...>
      {/* Single validator */}
      <TextField name="name" label="Name" validate={required()} />

      {/* Multiple validators composed together */}
      <EmailField
        name="email"
        label="Email"
        validate={composeValidators(required(), email())}
      />

      {/* Validator with argument */}
      <TextField
        name="bio"
        label="Bio"
        validate={maxLength(500)}
      />
    </Form>
  );
};
```

### Available validators

| Validator | Usage |
|---|---|
| `required()` | Field must have a value |
| `email()` | Must be a valid email format |
| `phone()` | Must match `(NXX) NXX-XXXX` |
| `ssn()` | Must match `XXX-XX-XXXX` |
| `url()` | Must be a valid URL |
| `minLength(n)` | Minimum character count |
| `maxLength(n)` | Maximum character count |
| `pastDate()` | Date must be in the past |
| `composeValidators(...validators)` | Run multiple validators — first failure wins |

### Adding a new validator

Add the pure function to `src/utils/validators.js`:

```js
export const noSpaces = (msg) => (value) =>
  value && /\s/.test(value) ? msg : undefined;
```

Add the message to `src/utils/validatorMessages.js`:

```js
NO_SPACES: {
  id: 'validation.noSpaces',
  defaultMessage: 'Must not contain spaces',
},
```

Wire it into `src/hooks/useValidators.js`:

```js
noSpaces: () => noSpaces(intl.formatMessage(validatorMessages.NO_SPACES)),
```

Now it is available to every component via `const { noSpaces } = useValidators()`.

---

## Lookups in select fields

Reference data (departments, statuses, employment types, etc.) is fetched once on app load and cached in Redux. Use `useLookups()` to access it — do not fetch it again inside a component.

```jsx
const { departments, statuses } = useLookups();

<SelectField
  name="department"
  label="Department"
  options={departments}  // already formatted as [{ value, label }]
/>
```

---

## Cross-field business rules

When one field's value should lock or change another field's value, use `useFormState()` to read and `useForm()` to write. This keeps the logic inside the component that owns it, without lifting state up or passing callbacks as props.

```jsx
import { useFormState, useForm } from 'react-final-form';

const WorkInfoSection = () => {
  const { values } = useFormState();
  const form = useForm();

  // When status is inactive, force accessLevel to read-only
  useEffect(() => {
    if (values.status === 'inactive') {
      form.change('accessLevel', 'read-only');
    }
  }, [values.status, form]);

  // ...
};
```

When a rule is active, show an inline `Alert` in the affected section explaining why the field is locked. Users should never see a disabled field with no explanation.
