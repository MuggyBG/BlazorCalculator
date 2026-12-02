# Blazor Calculator

Blazor Calculator is a small C# and Blazor Server experiment that demonstrates interactive Razor components, event handling, and basic data binding.

The application provides a simple calculator interface with support for addition, subtraction, multiplication, division, and modulo operations.

## Features

- Enter two numeric values
- Choose an arithmetic operation
- Calculate and display the result
- Interactive Blazor Server UI
- Built-in sample pages for a counter and weather data

## Supported Operations

| Operation | Symbol |
|---|---|
| Addition | `+` |
| Subtraction | `-` |
| Multiplication | `*` |
| Division | `/` |
| Modulo | `%` |

## Technology

- C#
- .NET 10
- Blazor Server
- ASP.NET Core Razor components
- Bootstrap

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)

### Run locally

From the repository root:

```powershell
dotnet run --project "BlazorCalc.csproj"
```

The default development URLs are:

- HTTP: `http://localhost:5044`
- HTTPS: `https://localhost:7065`

Open `/calculator` to use the calculator.

### Build

```powershell
dotnet build
```

## Project Structure

```text
BlazorCalculator/
├── Components/
│   ├── Layout/       # Application layout and navigation
│   └── Pages/        # Calculator and sample pages
├── Properties/       # Launch settings
├── wwwroot/          # Static styles and assets
├── appsettings.json
├── BlazorCalc.csproj
└── Program.cs
```

## Calculator Route

The calculator is available at:

```text
/calculator
```
