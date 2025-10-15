### Scrollbar

- **Scrollbar(props)**: Wrapper over `simplebar-react` with systemized slots to style inner wrappers.
- **types**:
  - `ScrollbarProps = SimplebarProps & React.ComponentProps<'div'> & { sx?, fillContent?: boolean, slotProps?: { wrapperSx?, contentSx?, contentWrapperSx? } }`

```tsx
import { Scrollbar } from 'src/components/scrollbar';

<Scrollbar style={{ height: 360 }} slotProps={{ contentSx: { p: 2 }}}>
  <div>Content...</div>
</Scrollbar>
```

Notes:
- When `fillContent` is true (default), the content fills the available height.
