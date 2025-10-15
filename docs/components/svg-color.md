### SvgColor

- **SvgColor(props)**: Renders a `span` with CSS mask to color external SVG source via `currentColor`.
- **types**:
  - `SvgColorProps = React.ComponentProps<'span'> & { src: string; sx? }`

```tsx
import { SvgColor } from 'src/components/svg-color';

<SvgColor src="/assets/icons/glass/ic-glass-bag.svg" style={{ color: '#00A76F', width: 40, height: 40 }} />
```

Notes:
- Uses CSS `mask`/`-webkit-mask` to colorize external SVGs.
