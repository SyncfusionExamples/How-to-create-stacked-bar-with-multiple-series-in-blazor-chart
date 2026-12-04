# How to Create Stacked bar with Multiple Series in Blazor Chart

## Overview

This sample demonstrates how to create multiple stacked bar groups using Syncfusion [Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts). The implementation renders four stacking bar series and separates them into two independent stack groups by using the `StackingGroup` property.

By default, stacked series are combined into a single stack. This sample shows how multiple stacking groups can be displayed side by side for the same category, making it easier to compare related datasets while preserving individual stack totals. The example uses a categorical X-axis and binds data from an in-memory collection to multiple chart series.

## Features

- **Stacked Bar Chart visualization** - Demonstrates how to create stacked bar charts for comparing multiple data series within the same category.
- **Multiple series support** - Displays multiple data series stacked together to show both individual contributions and cumulative totals.
- **Comparative data analysis** - Enables easy comparison of category-wise values and their composition across different series.
- **Data contribution breakdown** - Highlights how each series contributes to the overall value of a category.
- **Data binding support** - Binds multiple series to a data source and dynamically renders stacked bar segments.
- **Customizable Chart appearance** - Supports configuring colors, axes, titles, legends, data labels, and other visual elements.
- **Interactive data exploration** - Enhances user engagement with chart features such as tooltips, legends, and selection capabilities.
- **Improved data readability** - Presents complex multi-series data in a clear and organized format for better interpretation.
- **Syncfusion Chart integration** - Showcases the configuration and usage of the Syncfusion Blazor Chart component for rendering stacked bar charts.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`MultipleStackingSeries.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `MultipleStackingSeries.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

**Home.razor**:

```cshtml

@using Syncfusion.Blazor.Charts

<SfChart>

    <ChartPrimaryXAxis ValueType="Syncfusion.Blazor.Charts.ValueType.Category"></ChartPrimaryXAxis>

    <ChartSeriesCollection>
        <ChartSeries DataSource="@DataSource" StackingGroup="Group1" XName="X" YName="YValue" Type="ChartSeriesType.StackingBar">
        </ChartSeries>
        <ChartSeries DataSource="@DataSource" StackingGroup="Group1" XName="X" YName="YValue1" Type="ChartSeriesType.StackingBar">
        </ChartSeries>
        <ChartSeries DataSource="@DataSource" StackingGroup="Group2" XName="X" YName="YValue2" Type="ChartSeriesType.StackingBar">
        </ChartSeries>
        <ChartSeries DataSource="@DataSource" StackingGroup="Group2" XName="X" YName="YValue3" Type="ChartSeriesType.StackingBar">
        </ChartSeries>
    </ChartSeriesCollection>
    
</SfChart>

@code {

    public class ChartData
    {
        public string X { get; set; }
        public double YValue { get; set; }
        public double YValue1 { get; set; }
        public double YValue2 { get; set; }
        public double YValue3 { get; set; }
    }

    public List<ChartData> DataSource = new List<ChartData>
    {
        new ChartData { X= "USA", YValue= 46, YValue1=56, YValue2=26,YValue3=50},
        new ChartData { X= "GBR", YValue= 27, YValue1=17, YValue2=37,YValue3=20},
        new ChartData { X= "CHN", YValue= 26, YValue1=36, YValue2=56,YValue3=26},
        new ChartData { X= "UK", YValue= 56,  YValue1=16, YValue2=36,YValue3=16},
        new ChartData { X= "AUS", YValue= 12, YValue1=46, YValue2=26,YValue3=20},
        new ChartData { X= "IND", YValue= 26, YValue1=16, YValue2=76,YValue3=25},
        new ChartData { X= "DEN", YValue= 26, YValue1=12, YValue2=42,YValue3=20},
        new ChartData { X= "MEX", YValue= 34, YValue1=32, YValue2=82,YValue3=35},
    };
}

```

The following screenshot illustrates the output of the above code.

**Output:**

![](/multiple-stacked-bar.png)

## Conclusion

We hope you enjoyed learning how to create stacked bar with multiple series in Blazor Chart component.

You can refer to our [Blazor Chart feature tour](https://www.syncfusion.com/blazor-components/blazor-charts) page to know about its other groundbreaking feature representations and [documentation](https://help.syncfusion.com/chart-sdk/blazor/charts/getting-started), and how to quickly get started for configuration specifications. You can also explore our [Blazor Chart example](https://blazor.syncfusion.com/demos/chart/line?theme=fluent2) to understand how to create and manipulate data.

For current customers, you can check out our components from the [License and Downloads](https://www.syncfusion.com/sales/pricing?category=ui-components) page. If you are new to Syncfusion, you can try our 30-day [free trial](https://www.syncfusion.com/downloads/blazor) to check out our other controls.

If you have any queries or require clarifications, please let us know in the comments section below. You can also contact us through our [support forums](https://www.syncfusion.com/forums), [support portal](https://support.syncfusion.com/support/tickets/create), or [feedback portal](https://www.syncfusion.com/feedback/chart-sdk). We are always happy to assist you!
