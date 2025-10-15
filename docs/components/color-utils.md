### Color utilities

Exports from `src/components/color-utils`:
- **ColorPreview(props)**: Displays a row of color dots, showing "+N" when exceeding limit.
- **ColorPicker(props)**: Select one or multiple colors from a set.

```tsx
import { ColorPreview, ColorPicker } from 'src/components/color-utils';

<ColorPreview colors={["#00A76F", "#FF5630", "#FFC107", "#2065D1"]} limit={3} />

<ColorPicker
  options={["#00A76F", "#FF5630", "#FFC107", "#2065D1"]}
  value="#00A76F"
  onChange={(value) => console.log(value)}
/>

<ColorPicker
  options={["#00A76F", "#FF5630", "#FFC107", "#2065D1"]}
  value={["#00A76F"]}
  onChange={(values) => console.log(values)}
/>
```

Notes:
- `ColorPicker` supports single or multiple selection based on the type of `value`.
