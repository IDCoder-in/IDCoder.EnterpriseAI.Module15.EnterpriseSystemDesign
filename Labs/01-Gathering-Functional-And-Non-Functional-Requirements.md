# Lab 01 – Gathering Functional and Non-Functional Requirements

## 1. Context

Northwind Retail needs an order platform that store systems, warehouse staff, and support agents can share. Design starts with requirements, not code.

A **functional requirement** states what the system must do. A **non-functional requirement** states how well it must do it: latency, availability, security, and scale.

This lab captures requirements for `ORD-1001`, `SKU-TEA`, and `SKU-MUG`, then validates them with a small C# program.

## 2. Goal

Create a .NET 10 console application named `RequirementsLab`.

The application must print at least three functional requirements and three non-functional requirements for the Northwind order platform, including `ORD-1001` and `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the requirements

Use these requirements as the design artifact for this lab.

**Functional requirements**

| ID | Requirement |
| --- | --- |
| FR-1 | A client can read order `ORD-1001` and receive customer `Northwind Retail` and total `32.08`. |
| FR-2 | A client can read catalog prices `SKU-TEA` `12.50` and `SKU-MUG` `7.08`. |
| FR-3 | Warehouse staff can see that `ORD-1001` ships from `WH-NORTH`. |
| FR-4 | Support can ask a grounded question about `ORD-1001` and receive `32.08`. |

**Non-functional requirements**

| ID | Requirement |
| --- | --- |
| NFR-1 | `GET /api/orders/ORD-1001` p95 latency is at most 200 ms when served from cache. |
| NFR-2 | The order API is available 99.9% of the time in a region. |
| NFR-3 | Tenant data for Northwind Retail is isolated from Contoso Cafe and Fabrikam Foods. |
| NFR-4 | Secrets and API keys are never stored in source control. |

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module15\Lab01
cd C:\LearnPath\Module15\Lab01
dotnet new console -n RequirementsLab -f net10.0
cd RequirementsLab
```

### Step 3 – Replace Program.cs

```csharp
var functional = new[]
{
    "FR-1 Read ORD-1001 total 32.08",
    "FR-2 Read SKU-TEA 12.50 and SKU-MUG 7.08",
    "FR-3 Warehouse WH-NORTH packs ORD-1001",
    "FR-4 Grounded support answer for ORD-1001 is 32.08"
};

var nonFunctional = new[]
{
    "NFR-1 Cached order read p95 <= 200 ms",
    "NFR-2 Order API availability 99.9%",
    "NFR-3 Tenant isolation for Northwind Retail",
    "NFR-4 No secrets in source control"
};

Console.WriteLine("Functional requirements");
foreach (string item in functional)
{
    Console.WriteLine(item);
}

Console.WriteLine("Non-functional requirements");
foreach (string item in nonFunctional)
{
    Console.WriteLine(item);
}

Console.WriteLine($"FunctionalCount: {functional.Length}");
Console.WriteLine($"NonFunctionalCount: {nonFunctional.Length}");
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
Functional requirements
FR-1 Read ORD-1001 total 32.08
FR-2 Read SKU-TEA 12.50 and SKU-MUG 7.08
FR-3 Warehouse WH-NORTH packs ORD-1001
FR-4 Grounded support answer for ORD-1001 is 32.08
Non-functional requirements
NFR-1 Cached order read p95 <= 200 ms
NFR-2 Order API availability 99.9%
NFR-3 Tenant isolation for Northwind Retail
NFR-4 No secrets in source control
FunctionalCount: 4
NonFunctionalCount: 4
```

## 7. Verification

1. Confirm at least three functional requirements are printed.
2. Confirm at least three non-functional requirements are printed.
3. Confirm the output contains `ORD-1001` and `32.08`.
