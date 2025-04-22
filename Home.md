Welcome to the React-Spectrum-Charts-Capstone wiki!

# Venn Diagram

The `Venn` component is used to display a Venn diagram. You can define tooltips and on-click popovers using the `ChartToolTip` and `ChartPopover` components, respectively, as children. The Venn diagram does not aggregate any data, you need to describe the relationship between the sets.

## Adding tooltips and popovers
When creating a custom `ChartToolTip` or `ChartPopover` to the original data provided will be available in `datum.table_data`. This is because of the transformations required to render the Venn diagram. 

## Inputting data

When inputting your data, there are two components: 
* **The circles**: the objects in the data array with the "setField" of length 1, the metric field will determine the size of the circle.
* **The intersections**: the objects in the data array with a "setField" of length greater than one describe the relationship between the circles. The metric in this case is how much overlap the circles have

Take a look at how the relationship between circles A and B is set up below


## Examples

### 2 sets
```
const defaultChartProps: ChartProps = {
	data: [
	  { regions: ['A'], radius: 6 },
          { regions: ['B'], radius: 6 },
	  { regions: ['A', 'B'], radius: 1 },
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



## Props

name | type | default | description
-- | -- | -- | --
children | ChartTooltip \| ChartPopover \| – | Optional elements that can be rendered within the chart.
orientation | number | 0 | orientation of the diagram in radians.
setField | string | 'sets' | key in data that is used for reading the sets of the Venn.
metric | string | 'size' | key in data that is used for the size of the circles or the size of the overlap between the circles.
label | string | 'label' | key in data that is used for labels inside the sets and intersections.
style | ` { fontSize?: number; color?: string; intersectionFill?: string \| undefined; fontWeight?: "normal" \| "lighter" \| "bolder" \| undefined; padding?: number \| undefined; } \| undefined ` | `{ fontSize: 16, padding: 0, fontWeight: 'normal', intersectionFill: 'static-blue', color: 'white', }` | Optional styles for venn diagram

