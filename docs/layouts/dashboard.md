### Dashboard layout

Exports from `src/layouts/dashboard`:
- **DashboardLayout(props)**: App shell with vertical nav and header; wires mock data providers.
- **DashboardContent(props)**: Container with responsive paddings and widths.

```tsx
import { DashboardLayout, DashboardContent } from 'src/layouts/dashboard';

<DashboardLayout>
  <DashboardContent>Page content</DashboardContent>
</DashboardLayout>
```

Key props:
- `DashboardLayout`: `layoutQuery?`, `slotProps?` to customize header and main.
- `DashboardContent`: `layoutQuery?`, `disablePadding?`, `maxWidth?`.
