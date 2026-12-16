---
title: Chart control for WinUI apps
description: Learn how to create and configure experimental WinUI charts with data sources, axes, series, styling, live updates, and accessibility.
author: GrantMeStrength
ms.author: jken
ms.date: 12/16/2026
ms.topic: how-to
ms.localizationpriority: medium
---

# Chart control for WinUI apps

> [!IMPORTANT]
> The `Chart` control is available starting in [Windows App SDK 2.5.4-experimental](../../../windows-app-sdk/release-notes/windows-app-sdk-2-0.md?pivots=experimental#version-25-experimental-254-experimental). The APIs are marked experimental and might change or be removed in a future release. Don't use them in production apps.

Use the experimental [`Chart`](/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.charts.chart?view=windows-app-sdk-2.0-experimental) control to visualize related data as line, area, or bar series. You can let the control create axes automatically or configure numeric, category, and date-time axes explicitly. A chart can also display a legend, data labels, data markers, grid lines, and presentation overrides for individual data points.

To try the control, install the Windows App SDK 2.6.6-experimental package and matching runtime. For download links and setup information, see [Latest Windows App SDK downloads](../../../windows-app-sdk/downloads.md#experimental-release).

> [!div class="checklist"]
>
> - Important APIs: [Chart class](/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.charts.chart?view=windows-app-sdk-2.0-experimental&preserve-view=true), [LineSeries class](/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.charts.lineseries?view=windows-app-sdk-2.0-experimental&preserve-view=true), [AreaSeries class](/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.charts.areaseries?view=windows-app-sdk-2.0-experimental&preserve-view=true), [BarSeries class](/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.charts.barseries?view=windows-app-sdk-2.0-experimental&preserve-view=true), [XamlChartsResources class](/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.charts.xamlchartsresources?view=windows-app-sdk-2.0-experimental&preserve-view=true)

> [!div class="nextstepaction"]
> [Open the WinUI 3 Gallery app and see the Chart in action](winui3gallery://item/Chart)

[!INCLUDE [winui-3-gallery](../../../../includes/winui-3-gallery.md)]

The WinUI 3 Gallery includes an experimental Chart sample. You can also view the [Chart sample source code](https://github.com/microsoft/WinUI-Gallery/tree/main/WinUIGallery/Samples/Chart) on GitHub.

## Is this the right control?

Use a chart when you want to:

- Show trends or changes over time.
- Compare values across categories.
- Display multiple related data series on shared axes.
- Update a visualization when an observable data collection changes.

Don't use a chart as the only way to communicate important values. Assistive technologies don't inspect individual plotted points in the experimental control. Provide an accessible summary and expose the underlying data in another form when users need exact values.

## Understand the chart model

A chart uses three collections:

| Collection | Contains |
|---|---|
| `Chart.Data` | `Samples` objects that reference your data collections. |
| `Chart.Axes` | Explicitly configured axes. This collection is optional. |
| `Chart.Series` | The line, area, or bar series that the chart plots. |

`Chart.Series` is the content property, so you can add series directly inside a `Chart` element. Use property-element syntax for the `Data` and `Axes` collections.

A series references `Samples` and axis objects by object identity, not by a string key. In XAML, use `{x:Bind}` with the object's `x:Name`. In code, assign the object directly.

## Add Chart to your app

Chart requires theme resources that aren't included in `XamlControlsResources`. In *App.xaml*, merge [`XamlChartsResources`](/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.charts.xamlchartsresources?view=windows-app-sdk-2.0-experimental&preserve-view=true) into your app resources after `XamlControlsResources`. For an example, see [Theme a chart](#theme-a-chart).

If you don't merge these resources, your app throws a XAML parse exception when it first displays a Chart. The exception message includes `Cannot find a Resource with the Name/Key ChartsControlBackgroundBrush`.

> [!TIP]
> Starting in Windows App SDK 2.6.6-experimental, if `XamlChartsResources` isn't merged when a Chart is created, Chart writes a message that starts with `Chart setup:` to the Visual Studio **Output** window.
> The message shows the entry to add to *App.xaml*.
> To see it, debug with native or mixed-mode debugging.
> In a C# project, select **Enable native code debugging** in the project's debug launch profile.

## Create a line chart

Add the [Charts namespace](/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.charts?view=windows-app-sdk-2.0-experimental) to your page:

```xaml
xmlns:charts="using:Microsoft.UI.Xaml.Controls.Charts"
```

The following example creates data handles for month names and profit values, then binds them to a line series. Because the series doesn't specify axes, the chart creates the required axes.

```xaml
<charts:Chart
    AutomationProperties.Name="Monthly profit chart"
    AutomationProperties.HelpText="Profit rises from 18 in January to 52 in June.">
    <charts:Chart.Data>
        <charts:Samples
            x:Name="Month"
            ItemsSource="{x:Bind Months, Mode=OneTime}" />
        <charts:Samples
            x:Name="Profit"
            ItemsSource="{x:Bind Profits, Mode=OneTime}" />
    </charts:Chart.Data>

    <charts:LineSeries
        Title="Profit"
        XValues="{x:Bind Month, Mode=OneTime}"
        YValues="{x:Bind Profit, Mode=OneTime}" />
</charts:Chart>
```

Provide the collections in your page or view model:

```csharp
public ObservableCollection<string> Months { get; } =
[
    "January",
    "February",
    "March",
    "April",
    "May",
    "June"
];

public ObservableCollection<double> Profits { get; } =
[
    18,
    24,
    29,
    35,
    43,
    52
];
```

:::image type="content" source="images/charts/chart-line-basic.png" alt-text="A line chart that plots monthly profit values from January through June.":::

## Supply chart data

A `Samples` object doesn't store chart values. Its `ItemsSource` property points to a collection that contains numeric, date-time, or string values.

Common .NET collections work without an adapter, including:

- `double[]`
- `List<double>`
- `ObservableCollection<double>`
- `string[]`
- `List<DateTimeOffset>`

Use an observable collection when the chart must react to changes. The experimental control observes `IObservableVector<T>` and its non-generic equivalent. Other supported collection interfaces provide the initial data but don't notify the chart when the collection changes. A source that provides only `IIterable<T>` is read once into a snapshot when it is bound.

```csharp
var readings = new ObservableCollection<double>();
var profit = new Samples { ItemsSource = readings };
series.YValues = profit;

// Appending to the source redraws the chart.
readings.Add(42.0);
```

For C++/WinRT, use an observable WinRT vector to receive live updates:

```cpp
using namespace winrt::Microsoft::UI::Xaml::Controls::Charts;

auto readings =
    winrt::single_threaded_observable_vector<double>({ 12.0, 38.0, 21.0 });

auto samples = Samples();
samples.ItemsSource(readings);

auto series = LineSeries();
series.YValues(samples);
```

The x dimension represents categories, and the y dimension represents values:

| Data type | X dimension | Y dimension |
|---|---|---|
| Numeric | Supported as numeric category values. | Supported. |
| Date-time | Supported. Use a `DateTimeAxis` to display dates. | Accepted as numeric values, but not typically useful. |
| String | Supported as named categories. | Not supported. |

Use x and y collections of equal length. If their lengths differ, the experimental control treats unavailable numeric entries as missing values. Line and bar series don't plot points whose required numeric value is missing. An area series plots a missing y value as zero.

If the chart can't use an assigned collection, the assignment doesn't throw. The dimension remains unbound, and the control writes a diagnostic to the debug output.

## Configure axes

You can omit axes to use automatic configuration. Add axes when you need to:

- Set a numeric range or interval.
- Sort categories.
- Format date-time labels.
- Show ticks or grid lines.
- Apply axis colors.
- Share one scale across multiple series.

The x and y properties identify data slots, not physical screen edges:

| Slot | Purpose | Supported axis types |
|---|---|---|
| `XAxis` | Categories | `CategoryAxis`, `DateTimeAxis` |
| `YAxis` | Values | `LinearAxis` |

The following example creates a category axis and a bounded numeric axis with major grid lines.

```xaml
<charts:Chart ShowLegend="True" LegendTitle="Revenue">
    <charts:Chart.Data>
        <charts:Samples
            x:Name="Month"
            ItemsSource="{x:Bind Months, Mode=OneTime}" />
        <charts:Samples
            x:Name="Profit"
            ItemsSource="{x:Bind Profits, Mode=OneTime}" />
    </charts:Chart.Data>

    <charts:Chart.Axes>
        <charts:CategoryAxis
            x:Name="MonthAxis"
            Label="Month" />
        <charts:LinearAxis
            x:Name="ProfitAxis"
            Label="Profit"
            Minimum="0"
            Maximum="100"
            Spacing="25"
            GridLines="Major" />
    </charts:Chart.Axes>

    <charts:LineSeries
        Title="2026"
        XAxis="{x:Bind MonthAxis, Mode=OneTime}"
        YAxis="{x:Bind ProfitAxis, Mode=OneTime}"
        XValues="{x:Bind Month, Mode=OneTime}"
        YValues="{x:Bind Profit, Mode=OneTime}" />
</charts:Chart>
```

An axis belongs to one chart at a time. A shared axis must serve the same data dimension and physical layout for each series that uses it. Assigning an incompatible axis or removing an axis that a series still references is rejected.

### Create a date-time axis

Use a `DateTimeAxis` for date-time values in the x dimension. You can configure its interval and label format.

```csharp
var dates = new Samples { ItemsSource = dailyDates };
var readings = new Samples { ItemsSource = dailyReadings };

var dateAxis = new DateTimeAxis
{
    Label = "Date",
    IntervalType = DateTimeIntervalType.Week,
    LabelFormat = "month day"
};

chart.Data.Add(dates);
chart.Data.Add(readings);
chart.Axes.Add(dateAxis);
chart.Series.Add(new AreaSeries
{
    XAxis = dateAxis,
    XValues = dates,
    YValues = readings
});
```

:::image type="content" source="images/charts/chart-datetime.png" alt-text="An area chart that plots a set of readings against a date-time axis.":::

## Configure series presentation

Line, area, and bar series share presentation properties for stroke, labels, and markers. Area and bar series also provide a fill brush. A bar series can use a horizontal or vertical orientation.

```xaml
<charts:LineSeries
    Title="Target"
    XValues="{x:Bind Month, Mode=OneTime}"
    YValues="{x:Bind Target, Mode=OneTime}"
    Stroke="Firebrick"
    StrokeThickness="2"
    StrokeDashStyle="Dash"
    ShowDataMarkers="True"
    MarkerShape="Plus"
    DataMarkerBrush="Goldenrod" />
```

Leave a stroke, fill, or marker brush unset to use a color from the chart palette. Data labels instead inherit `Chart.Foreground`.

The experimental renderer reads a single color from each brush. Use `SolidColorBrush` values. Gradients, images, opacity masks, and other brush content aren't rendered in the plot.

### Override an individual point

Use the `DataLabelOverrides` and `DataMarkerOverrides` maps to customize a point by its zero-based index. These maps are code-only and can't be populated in XAML.

```csharp
var labelBrush = new SolidColorBrush(Colors.DarkSlateBlue);
var markerBrush = new SolidColorBrush(Colors.Firebrick);

series.DataLabelOverrides[7] =
    new DataLabelOverride("Peak", labelBrush);
series.DataMarkerOverrides[7] =
    new DataMarkerOverride(MarkerShape.Diamond, markerBrush);
```

Point indices aren't renumbered when data is inserted or removed. Update the override maps when collection changes shift the data that an override should identify.

:::image type="content" source="images/charts/chart-all-adornments.png" alt-text="A chart with area, bar, and line series, a legend, axes, grid lines, labels, markers, and one highlighted point.":::

## Theme a chart

Merge `XamlChartsResources` into your application resources to load chart-specific theme resources. You can override individual resource keys after the merged dictionaries.

```xaml
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <XamlControlsResources xmlns="using:Microsoft.UI.Xaml.Controls" />
            <XamlChartsResources
                xmlns="using:Microsoft.UI.Xaml.Controls.Charts" />
        </ResourceDictionary.MergedDictionaries>

        <ResourceDictionary.ThemeDictionaries>
            <ResourceDictionary x:Key="Default">
                <SolidColorBrush
                    x:Key="ChartsGridLineMajorBrush"
                    Color="SlateGray" />
                <SolidColorBrush
                    x:Key="ChartsTickLabelBrush"
                    Color="Gainsboro" />
            </ResourceDictionary>
            <ResourceDictionary x:Key="Light">
                <SolidColorBrush
                    x:Key="ChartsGridLineMajorBrush"
                    Color="SlateGray" />
                <SolidColorBrush
                    x:Key="ChartsTickLabelBrush"
                    Color="Black" />
            </ResourceDictionary>
            <ResourceDictionary x:Key="HighContrast">
                <SolidColorBrush
                    x:Key="ChartsGridLineMajorBrush"
                    Color="{ThemeResource SystemColorWindowTextColor}" />
                <SolidColorBrush
                    x:Key="ChartsTickLabelBrush"
                    Color="{ThemeResource SystemColorWindowTextColor}" />
            </ResourceDictionary>
        </ResourceDictionary.ThemeDictionaries>
    </ResourceDictionary>
</Application.Resources>
```

Use `Chart.Foreground` for legend text, legend titles, axis titles, and data labels. Tick labels use the axis `TickLabelBrush` or the `ChartsTickLabelBrush` theme resource.

> [!IMPORTANT]
> In this experimental version, axis brush colors don't automatically refresh when `ActualTheme` changes or when you change an existing `SolidColorBrush.Color` in place. The dictionaries above provide initial theme values, not automatic axis updates during a theme switch. For runtime theme changes, use explicit axes and assign new `SolidColorBrush` instances to their tick-label and grid-line brush properties for the active theme, including high contrast.

## Make a chart accessible

The experimental `Chart` control doesn't expose plotted series, axes, legends, or data points as separate automation elements. Add a concise accessible name and a summary that communicates the chart's purpose and most important conclusion.

```xaml
<charts:Chart
    AutomationProperties.Name="Monthly revenue chart"
    AutomationProperties.HelpText="Revenue rose from 18 in January to 52 in June." />
```

When exact values matter, provide the same data in an accessible table, list, or text summary near the chart. Don't rely on color alone to distinguish series. Combine color with series titles, dash styles, marker shapes, or adjacent text.

The experimental control doesn't provide chart-specific keyboard interaction.

## See also

- [Microsoft.UI.Xaml.Controls.Charts namespace](/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.charts?view=windows-app-sdk-2.0-experimental)
- [Windows App SDK 2.5.4-experimental release notes](../../../windows-app-sdk/release-notes/windows-app-sdk-2-0.md?pivots=experimental#version-25-experimental-254-experimental)
- [Charts API specification](https://github.com/microsoft/microsoft-ui-xaml/pull/11769)
- [Data binding overview](/windows/apps/develop/data-binding/data-binding-overview)
- [Accessibility overview](/windows/apps/design/accessibility/accessibility-overview)
