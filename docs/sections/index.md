### Sections (feature views)

This project ships example feature views demonstrating components and layouts:
- **OverviewAnalyticsView**: Dashboard widgets and charts
- **BlogView**: Blog listing with search/sort
- **UserView**: Users table with filtering, pagination

Usage in routes:
```tsx
import { OverviewAnalyticsView } from 'src/sections/overview/view';
import { BlogView } from 'src/sections/blog/view';
import { UserView } from 'src/sections/user/view';
```

These are reference implementations, not a public API surface meant for reuse as-is.
