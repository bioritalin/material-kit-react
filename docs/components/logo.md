### Logo

- **Logo(props)**: The brand logo as a link, with single or full variants.
- **types**:
  - `LogoProps = LinkProps & { isSingle?: boolean; disabled?: boolean }`

```tsx
import { Logo } from 'src/components/logo';

<Logo />
<Logo isSingle={false} href="/dashboard" />
```

Notes:
- Inherits color from theme; uses gradients derived from theme palette.
