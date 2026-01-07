# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

```bash
dotnet build                    # Debug build
dotnet build -c Release         # Release build
```

The project targets `net8.0-windows` and requires Windows Forms and WPF support. It has project references to ITS, OrionX2, and OrionX2.ConfigInfo projects.

## Architecture Overview

This is a .NET 8 data visualization/charting library (Orion.DataVisualization.Charting) ported from the Microsoft Chart Controls. The main entry point is the `Chart` class in `WinForm/ChartWinControl.cs`.

### Core Components

**Registry Pattern**: The library uses registries to manage extensible components:
- `ChartTypeRegistry` (`Common/ChartTypes/ChartTypeRegistry.cs`) - Manages all chart types via `IChartType` interface
- `FormulaRegistry` (`Common/Formulas/FormulaRegistry.cs`) - Manages formula modules for financial/statistical calculations

**Rendering Engine**: Abstracted via `IChartRenderingEngine` interface (`Common/General/IChartRenderingEngine.cs`) supporting:
- GDI+ (`RenderGDI.cs`)
- PDF (`RenderPDF.cs`)
- PostScript (`RenderPS.cs`)

**Data Management**: `DataManager` class manages `SeriesCollection` containing `DataPoint` objects. Data binding is handled through `ChartImage.DataSource`.

### Directory Structure

- `Common/ChartTypes/` - Chart implementations: Area, Bar, Column, Line, Pie, Stock, Radar, Funnel, etc.
- `Common/General/` - Core classes: Axis, ChartArea, ChartGraphics, Legend, Title, etc.
- `Common/Annotation/` - Annotation types: Text, Arrow, Callout, Rectangle, Polygon
- `Common/Formulas/` - Financial indicators: Oscillators, Price Indicators, Volume Indicators, Statistical Analysis
- `Common/DataManager/` - DataPoint, DataSeries, data binding
- `Options/Svg/` - SVG path parsing and export

### Conditional Compilation

The codebase uses `Microsoft_CONTROL` and `WINFORMS_CONTROL` defines to switch between WinForms (`Orion.DataVisualization.Charting`) and ASP.NET (`System.Web.UI.DataVisualization.Charting`) namespaces. The current build is configured for WinForms.

### Adding New Chart Types

Implement `IChartType` interface and register via `ChartTypeRegistry.Register(name, type)`. See existing implementations in `Common/ChartTypes/` for reference.
