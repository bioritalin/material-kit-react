### Core layout building blocks

Exports from `src/layouts/core`:
- **LayoutSection(props)**: Page shell with optional `headerSection`, `sidebarSection`, `footerSection`. Applies global CSS vars.
- **HeaderSection(props)**: App bar with slot-based areas and offset shadow behavior.
- **MainSection(props)**: Flexible main content container.
- **css-vars**: `layoutSectionVars(theme)` returns CSS vars for layout.
- **classes**: `layoutClasses` exposes BEM-like class names.

```tsx
import { LayoutSection, HeaderSection, MainSection } from 'src/layouts/core';

<LayoutSection headerSection={<HeaderSection />}>
  <MainSection>Content</MainSection>
</LayoutSection>
```

Key props:
- `HeaderSection`: `layoutQuery`, `disableOffset`, `disableElevation`, `slots`, `slotProps`.
- `LayoutSection`: `cssVars`, `headerSection`, `sidebarSection`, `footerSection`.
