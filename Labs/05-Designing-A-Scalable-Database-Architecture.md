# Lab 05 – Designing a Scalable Database Architecture

## 1. Context

Order writes and catalog reads have different scale patterns. A scalable design separates the write model from read replicas, indexes the lookup keys, and keeps tenant data isolated.

This lab designs the Northwind order database and validates the design with a C# program.

## 2. Goal

Create a .NET 10 console application named `DatabaseDesignLab`.

The application must print the primary store, a read replica, the `ORD-1001` lookup key, and total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the database design

```mermaid
flowchart LR
    Api[Order API] --> Primary[(SQL primary)]
    Api --> Replica[(SQL read replica)]
    Primary --> Replica
```

**Tables**

| Table | Key | Notes |
| --- | --- | --- |
| Orders | `OrderId` | `ORD-1001`, customer, status, total `32.08` |
| OrderLines | `OrderId`, `Sku` | `SKU-TEA` `12.50`, `SKU-MUG` `7.08` |
| Products | `Sku` | catalog prices |
| Tenants | `TenantId` | Northwind Retail, Contoso Cafe, Fabrikam Foods |

**Scale rules**

- Writes go to the primary.
- Order reads may use a replica when a short delay is acceptable.
- Index `Orders(TenantId, OrderId)` and `OrderLines(OrderId)`.
- Keep the tenant ID on every business row.
- Use connection pooling; do not open a new connection per query without a pool.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module15\Lab05
cd C:\LearnPath\Module15\Lab05
dotnet new console -n DatabaseDesignLab -f net10.0
cd DatabaseDesignLab
```

### Step 3 – Replace Program.cs

```csharp
Console.WriteLine("Primary: sql-primary");
Console.WriteLine("Replica: sql-replica");
Console.WriteLine("Lookup: Orders(TenantId, OrderId)");
Console.WriteLine("Tenant: Northwind Retail");
Console.WriteLine("OrderId: ORD-1001");
Console.WriteLine("Line: SKU-TEA 12.50");
Console.WriteLine("Line: SKU-MUG 7.08");
Console.WriteLine("Total: 32.08");
Console.WriteLine("WriteTarget: sql-primary");
Console.WriteLine("ReadTarget: sql-replica");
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
Primary: sql-primary
Replica: sql-replica
Lookup: Orders(TenantId, OrderId)
Tenant: Northwind Retail
OrderId: ORD-1001
Line: SKU-TEA 12.50
Line: SKU-MUG 7.08
Total: 32.08
WriteTarget: sql-primary
ReadTarget: sql-replica
```

## 7. Verification

1. Confirm primary and replica names are printed.
2. Confirm the lookup includes `OrderId`.
3. Confirm the total is `32.08`.
