Welcome to the react-spectrum-charts-capstone wiki!

# Venn Diagram

The `Venn` component is used to display a Venn diagram. You can define tooltips and on-click popovers using the `ChartToolTip` and `ChartPopover` components, respectively, as children. The Venn diagram does not aggregate any data; you need to describe the relationship between the sets.

## Examples

### 2 sets
```
const defaultChartProps: ChartProps = {
	data: [
	  { regions: ['A'], radius: 6, size: '100', percentage: '50%', label: "A" },
          { regions: ['B'], radius: 6, size: '100', percentage: '50%', label: "B" },
	  { regions: ['A', 'B'], radius: 1, size: '20', percentage: '20%' },
	],

	height: 350,
	width: 350,
};

const BasicVennStory: StoryFn<VennProps> = (args) => {
  const chartProps = useChartProps({ ...defaultChartProps });
  return (
        <Chart {...chartProps} debug>
	  <Venn {...args} orientation={Math.PI / 2} metric="radius" setField="regions">
	</Chart>
   );
};

```
![image](https://github.com/user-attachments/assets/30aaeba6-71da-42ee-be60-37982b9bd851)

