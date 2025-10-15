### Routing helpers

Exports from `src/routes`:
- **RouterLink(props)**: Wrapper over `react-router` `Link` using `href` instead of `to`.
- **ErrorBoundary()**: Full-page error UI for router errors.
- **Hooks**:
  - `useRouter()` with `{ back, forward, refresh, push, replace }`
  - `usePathname()` returning current pathname

```tsx
import { RouterLink } from 'src/routes/components';
import { useRouter, usePathname } from 'src/routes/hooks';

const router = useRouter();
router.push('/dashboard');

<Link component={RouterLink} href="/products">Products</Link>
```
