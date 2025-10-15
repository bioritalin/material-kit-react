### Theme exports

Exports from `src/theme`:
- **core**: `palette`, `typography`, `components`, `customShadows` and helpers.
- **types**: `ThemeOptions`, `ThemeColorScheme`, `ThemeCssVariables`.
- **theme-config**: `themeConfig` with colors, fonts, class prefix.
- **ThemeProvider(props)**: Wrap your app with MUI CSS variables theme.

```tsx
import { ThemeProvider } from 'src/theme';

<ThemeProvider>
  <App />
</ThemeProvider>
```

Notes:
- `ThemeProvider` accepts `themeOverrides` to merge into base theme.
