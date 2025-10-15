### Auth layout

Exports from `src/layouts/auth`:
- **AuthLayout(props)**: Auth pages shell with predefined header content and background.
- **AuthContent(props)**: Inner content container with card-like styling.

```tsx
import { AuthLayout } from 'src/layouts/auth';

<AuthLayout>
  <YourSignInForm />
</AuthLayout>
```

Key props:
- `AuthLayout`: `layoutQuery?`, `slotProps?` to customize header/main/content.
