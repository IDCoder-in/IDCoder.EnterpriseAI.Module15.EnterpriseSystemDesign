# Lab 07 – Designing a Microservices-Based Application

## 1. Context

A modular monolith can later split into services with clear ownership. Northwind needs order, catalog, warehouse, and support services behind one gateway.

This lab designs the service boundaries and validates them with a C# program.

## 2. Goal

Create a .NET 10 console application named `MicroservicesDesignLab`.

The application must print the gateway and the four services, plus the `ORD-1001` total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the microservices design

```mermaid
flowchart LR
    Client --> Gateway
    Gateway --> Orders
    Gateway --> Catalog
    Gateway --> Warehouse
    Gateway --> Support
    Orders --> OrderDb[(Order DB)]
    Catalog --> CatalogDb[(Catalog DB)]
```

| Service | Owns | Example |
| --- | --- | --- |
| Gateway | routing, auth, rate limits | `/api/v1/orders/ORD-1001` |
| Orders | order writes and totals | `ORD-1001` `32.08` |
| Catalog | SKU prices | `SKU-TEA` `12.50` |
| Warehouse | packing location | `WH-NORTH` |
| Support | grounded questions | answer `32.08` |

Each service owns its data. Services communicate with HTTP for queries and events for completed orders.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module15\Lab07
cd C:\LearnPath\Module15\Lab07
dotnet new console -n MicroservicesDesignLab -f net10.0
cd MicroservicesDesignLab
```

### Step 3 – Replace Program.cs

```csharp
Console.WriteLine("Gateway: northwind-gateway");
Console.WriteLine("Service: Orders owns ORD-1001 32.08");
Console.WriteLine("Service: Catalog owns SKU-TEA 12.50");
Console.WriteLine("Service: Warehouse owns WH-NORTH");
Console.WriteLine("Service: Support answers 32.08");
Console.WriteLine("DataRule: each service owns its database");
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
Gateway: northwind-gateway
Service: Orders owns ORD-1001 32.08
Service: Catalog owns SKU-TEA 12.50
Service: Warehouse owns WH-NORTH
Service: Support answers 32.08
DataRule: each service owns its database
```

## 7. Verification

1. Confirm the gateway is printed.
2. Confirm Orders, Catalog, Warehouse, and Support are printed.
3. Confirm the Orders line contains `32.08`.
