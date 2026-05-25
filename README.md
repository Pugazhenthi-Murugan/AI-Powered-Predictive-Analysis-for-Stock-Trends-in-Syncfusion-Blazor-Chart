# AI-Powered Predictive Analysis for Stock Trends

A cutting-edge Blazor application that harnesses the power of generative AI to predict stock market trends. This project integrates Azure OpenAI with interactive charting to deliver real-time predictions and historical analysis in a single, intuitive interface.

## Overview

Stock market analysis requires both historical context and forward-looking insights. This application combines the best of both worlds by visualizing historical OHLC (Open, High, Low, Close) data while leveraging Azure OpenAI to generate realistic 45-day predictions based on recent market patterns.

Built with Blazor and powered by Azure's AI capabilities, the application provides:
- **Interactive visualization** of historical stock data with candlestick charts
- **AI-powered predictions** that analyze the last 10 trading days to forecast future trends
- **Flexible time-range selection** to examine data over 1, 3, or 6-month periods
- **Real-time streaming** of predicted data points to the chart as they're generated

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

## Key Technologies

- **[Blazor](https://dotnet.microsoft.com/en-us/apps/aspnet/web-apps/blazor)**: Interactive web UI with C#
- **[.NET 9](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)**: Modern, high-performance runtime
- **[Azure OpenAI Service](https://azure.microsoft.com/en-us/products/ai-services/openai-service/)**: Generative AI for predictions
- **[Charting Component](https://www.syncfusion.com/blazor-components/blazor-charts)**: Professional data visualization

## References

- **Azure AI Services**: https://azure.microsoft.com/en-us/products/ai-services/
- **Blazor Web App Template**: https://github.com/dotnet/blazor-samples
- **Stock Market Data**: https://finance.yahoo.com/

