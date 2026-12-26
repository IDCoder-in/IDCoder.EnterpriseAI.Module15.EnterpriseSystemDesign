# Lab 12 – Performing AI System Capacity and Cost Estimation

## 1. Context

Before production, Northwind needs a capacity and cost estimate for order reads and RAG questions. The estimate uses request volume, cache hit rate, token usage, and provider price.

This lab calculates a simple monthly estimate and validates it with a C# program.

## 2. Goal

Create a .NET 10 console application named `CapacityCostLab`.

The application must print daily order reads, RAG questions, estimated tokens, and a monthly cost for the Northwind assistant.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained. Prices are planning values, not a live invoice.

## 4. Step-by-Step Practice

### Step 1 – Record the estimate

| Input | Value |
| --- | --- |
| Order reads per day | 100000 |
| Cache hit rate | 0.80 |
| RAG questions per day | 2000 |
| Average tokens per RAG question | 800 |
| Planning price per 1 million tokens | 0.15 |
| Days per month | 30 |

**Calculations**

- Database reads per day = `100000 * (1 - 0.80) = 20000`
- Monthly RAG tokens = `2000 * 800 * 30 = 48000000`
- Monthly token cost = `48 * 0.15 = 7.20`

These numbers are for design discussion. Replace the price with the current provider price before a budget review.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module15\Lab12
cd C:\LearnPath\Module15\Lab12
dotnet new console -n CapacityCostLab -f net10.0
cd CapacityCostLab
```

### Step 3 – Replace Program.cs

```csharp
int orderReadsPerDay = 100_000;
double cacheHitRate = 0.80;
int ragQuestionsPerDay = 2_000;
int tokensPerQuestion = 800;
decimal pricePerMillion = 0.15m;
int days = 30;

int databaseReadsPerDay = (int)Math.Round(orderReadsPerDay * (1 - cacheHitRate));
long monthlyTokens = (long)ragQuestionsPerDay * tokensPerQuestion * days;
decimal monthlyCost = monthlyTokens / 1_000_000m * pricePerMillion;

Console.WriteLine($"OrderReadsPerDay: {orderReadsPerDay}");
Console.WriteLine($"DatabaseReadsPerDay: {databaseReadsPerDay}");
Console.WriteLine($"RagQuestionsPerDay: {ragQuestionsPerDay}");
Console.WriteLine($"MonthlyTokens: {monthlyTokens}");
Console.WriteLine($"MonthlyTokenCost: {monthlyCost:0.00}");
Console.WriteLine("SampleOrder: ORD-1001 32.08");
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
OrderReadsPerDay: 100000
DatabaseReadsPerDay: 20000
RagQuestionsPerDay: 2000
MonthlyTokens: 48000000
MonthlyTokenCost: 7.20
SampleOrder: ORD-1001 32.08
```

## 7. Verification

1. Confirm daily order reads and RAG questions are printed.
2. Confirm monthly tokens equal `48000000`.
3. Confirm monthly token cost equals `7.20`.
