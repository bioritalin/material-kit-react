### Chart components

Exports from `src/components/chart`:
- **Chart(props)**: Lazy wrapper around `react-apexcharts`, fills container.
- **useChart(options?)**: Returns merged `ChartOptions` with theme-driven defaults.
- **ChartLegends(props)**: Render legends list matching chart series.
- **ChartLoading(props)**: Skeleton fallback based on chart type.
- **types**:
  - `ChartOptions = ApexProps['options']`
  - `ChartProps = React.ComponentProps<'div'> & Pick<ApexProps, 'type'|'series'|'options'> & { sx?; slotProps?: { loading?: SxProps } }`

```tsx
import { Chart, useChart } from 'src/components/chart';

const options = useChart({
  xaxis: { categories: ['Jan', 'Feb', 'Mar'] },
});

<Chart type="line" series={[{ name: 'A', data: [10, 20, 15] }]} options={options} style={{ height: 320 }} />
```

```tsx
import { ChartLegends } from 'src/components/chart';

<ChartLegends labels={["A","B"]} colors={["#00A76F","#FF5630"]} values={["10","20"]} />
```

Notes:
- SSR-safe: lazy loads chart and shows `ChartLoading` until client-side.
- The container should have explicit height.
