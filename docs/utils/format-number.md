### format-number

- **fNumber(input, options?)**: Format number with Intl.NumberFormat.
- **fCurrency(input, options?)**: Format currency using default USD locale (override via options).
- **fPercent(input, options?)**: Format percentage (expects 0-100, outputs 0-100%).
- **fShortenNumber(input, options?)**: Compact notation (1.2k, 3.4m).

```ts
import { fNumber, fCurrency, fPercent, fShortenNumber } from 'src/utils/format-number';

fNumber(1234.567) // "1,234.57"
fCurrency(1234.5) // "$1,234.5"
fPercent(23) // "23%"
fShortenNumber(12345) // "12.35k"
```

Notes:
- Accepts string | number | null | undefined. Nullish or NaN returns empty string.
- Use Intl.NumberFormat options to customize fraction digits, currency, etc.
