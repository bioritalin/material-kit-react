### Label

- **Label(props)**: Status-like inline label with color and variant styles
- **types**:
  - `LabelColor = 'default'|'primary'|'secondary'|'info'|'success'|'warning'|'error'`
  - `LabelVariant = 'filled'|'outlined'|'soft'|'inverted'`
  - `LabelProps` extends `React.ComponentProps<'span'>` with `{ sx?, disabled?, color?, variant?, startIcon?, endIcon? }`

```tsx
import { Label } from 'src/components/label';

<Label color="success">active</Label>
<Label color="warning" variant="outlined" startIcon={<span>!</span>}>
  pending
</Label>
```

Notes:
- String children are automatically upper-cased first letter via `upperFirst`.
