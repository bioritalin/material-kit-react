### Iconify

- **Iconify(props)**: Thin wrapper over `@iconify/react` with SSR-friendly styling and local icon registration.
- **types**:
  - `IconifyProps` extends MUI `styled(Icon)` props and `@iconify/react` props, with `icon: IconifyName`.

```tsx
import { Iconify } from 'src/components/iconify';

<Iconify icon="eva:search-fill" width={20} />
```

Notes:
- Calls `registerIcons()` to register local icon sets. If icon not registered, it warns and loads online.
