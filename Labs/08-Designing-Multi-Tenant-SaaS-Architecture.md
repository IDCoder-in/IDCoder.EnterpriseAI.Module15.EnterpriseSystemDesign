# Lab 08 – Designing Multi-Tenant SaaS Architecture

## 1. Context

Northwind Retail, Contoso Cafe, and Fabrikam Foods can share one platform only if tenant data stays isolated. Every request must carry a tenant identity, and every query must filter by that tenant.

This lab designs tenant isolation and validates it with a C# program.

## 2. Goal

Create a .NET 10 console application named `TenantDesignLab`.

The application must print three tenants and show that a Northwind query returns `ORD-1001` `32.08` while a Contoso query does not see that order.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the tenant design

| Tenant ID | Name |
| --- | --- |
| `northwind` | Northwind Retail |
| `contoso` | Contoso Cafe |
| `fabrikam` | Fabrikam Foods |

**Isolation rules**

- Resolve tenant from the authenticated token, not from a client-supplied body field alone.
- Store `TenantId` on orders, documents, cache keys, and events.
- Cache key example: `northwind:order:ORD-1001`.
- Reject a request whose token tenant does not match the resource tenant.
- Prefer shared database with tenant filters for this platform; keep a path to dedicated databases for large tenants.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module15\Lab08
cd C:\LearnPath\Module15\Lab08
dotnet new console -n TenantDesignLab -f net10.0
cd TenantDesignLab
```

### Step 3 – Replace Program.cs

```csharp
var orders = new[]
{
    new { TenantId = "northwind", OrderId = "ORD-1001", Total = 32.08m },
    new { TenantId = "contoso", OrderId = "ORD-2001", Total = 18.40m }
};

Console.WriteLine("Tenant: northwind Northwind Retail");
Console.WriteLine("Tenant: contoso Contoso Cafe");
Console.WriteLine("Tenant: fabrikam Fabrikam Foods");

foreach (var order in orders.Where(o => o.TenantId == "northwind"))
{
    Console.WriteLine($"NorthwindQuery: {order.OrderId} {order.Total}");
}

bool contosoSeesNorthwind = orders.Any(o => o.TenantId == "contoso" && o.OrderId == "ORD-1001");
Console.WriteLine($"ContosoSeesOrd1001: {contosoSeesNorthwind}");
Console.WriteLine("CacheKey: northwind:order:ORD-1001");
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
Tenant: northwind Northwind Retail
Tenant: contoso Contoso Cafe
Tenant: fabrikam Fabrikam Foods
NorthwindQuery: ORD-1001 32.08
ContosoSeesOrd1001: False
CacheKey: northwind:order:ORD-1001
```

## 7. Verification

1. Confirm all three tenants are printed.
2. Confirm the Northwind query returns `ORD-1001` and `32.08`.
3. Confirm Contoso does not see `ORD-1001`.
