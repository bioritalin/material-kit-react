### format-time

- **DatePickerFormat**: `Dayjs | Date | string | number | null | undefined`
- **formatPatterns**: Common date/time masks used by helpers
- **fDateTime(date, template?)**: Format as date+time
- **fDate(date, template?)**: Format as date
- **fToNow(date)**: Relative time, e.g., "a few seconds", "2 years"

```ts
import { fDate, fDateTime, fToNow, formatPatterns } from 'src/utils/format-time';

fDateTime(new Date()) // "17 Apr 2022 12:00 am"
fDate('2022-04-17')   // "17 Apr 2022"
fToNow(Date.now()-1000*60) // "a minute"

// Custom pattern
fDate(new Date(), 'YYYY/MM/DD')
```

Notes:
- Invalid inputs return "Invalid date".
- Relies on dayjs with `duration` and `relativeTime` plugins.
