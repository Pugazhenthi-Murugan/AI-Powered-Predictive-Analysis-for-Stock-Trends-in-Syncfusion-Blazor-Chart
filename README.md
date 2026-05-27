# AI-Powered Predictive Analysis for Stock Trends in Blazor Chart

A cutting-edge Blazor application that harnesses the power of generative AI to predict stock market trends. This project seamlessly integrates Azure OpenAI with Blazor's interactive [candlestick chart](https://www.syncfusion.com/blazor-components/blazor-charts) component to deliver real-time AI-generated predictions and comprehensive historical analysis in a single, intuitive interface.

## Overview

Stock market analysis requires both historical context and forward-looking insights. This application combines the best of both worlds by visualizing historical OHLC (Open, High, Low, Close) data using Blazor's powerful candlestick chart, while leveraging Azure OpenAI to generate realistic 45-day predictions based on recent market patterns. The interactive chart allows seamless navigation through 1, 3, and 6-month periods with zoom and pan capabilities, while AI-driven predictions stream in real-time to provide forward-looking market insights.

## Features

- **Candlestick Chart Visualization**: Interactive charts displaying open, high, low, and close prices with responsive zoom and pan controls
- **AI Prediction Engine**: Uses Azure OpenAI to generate realistic OHLC predictions based on historical market data
- **Time Range Selection**: Toggle between 1, 3, and 6-month historical data views
- **Live Data Streaming**: Watch predictions populate the chart in real-time as the AI generates them
- **Responsive Design**: Works seamlessly across desktop and tablet devices
- **Built with Blazor**: Full C# stack with interactive server-side rendering

## Prerequisites

- [.NET SDK 8.0](https://dotnet.microsoft.com/download/dotnet/8.0) or later
- [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) or later
- [Visual Studio Code](https://code.visualstudio.com/)

## Getting Started

### Clone the repository

```bash
git clone https://github.com/SyncfusionExamples/AI-Powered-Predictive-Analysis-for-Stock-Trends-in-Syncfusion-Blazor-Chart.git
cd AI-Powered-Predictive-Analysis-for-Stock-Trends-in-Syncfusion-Blazor-Chart
```

### Run with Visual Studio

1. Open the solution file using Visual Studio 2022 or later.
2. Restore the NuGet packages by rebuilding the solution.
3. Build the project to ensure there are no compilation errors.
4. Run the project.

### Run with .NET CLI

```bash
# Restore dependencies
dotnet restore

# Run the project
dotnet run
```

## References

- Documentation: https://blazor.syncfusion.com/documentation/chart/chart-types/candle
- Demo: https://blazor.syncfusion.com/demos/chart/candle-stick
- Azure AI Services: https://azure.microsoft.com/en-us/products/ai-services/

