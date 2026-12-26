# Lab 04 – Designing a Distributed Caching Solution

## 1. Context

Repeated reads of `ORD-1001` should not hit SQL Server every time. A distributed cache such as Redis stores the serialized order so every API instance can reuse it.

This lab designs cache keys, TTL, and invalidation for Northwind orders and products, then validates the design with a C# program.

## 2. Goal

Create a .NET 10 console application named `CacheDesignLab`.

The application must print the cache keys for `ORD-1001` and `SKU-TEA`, the TTL, and a cache hit that returns `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained. Redis is optional because this lab validates the design, not a live cache.

## 4. Step-by-Step Practice

### Step 1 – Record the cache design

| Item | Design |
| --- | --- |
| Store | Redis, shared by all order API instances |
| Order key | `order:ORD-1001` |
| Product key | `product:SKU-TEA` |
| TTL | 60 seconds for orders, 300 seconds for products |
| Read path | cache first, then database, then populate cache |
| Invalidation | delete `order:ORD-1001` when the order changes |
| Stampede control | one instance rebuilds a missing key; others wait briefly |

Do not cache authorization decisions or secrets.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module15\Lab04
cd C:\LearnPath\Module15\Lab04
dotnet new console -n CacheDesignLab -f net10.0
cd CacheDesignLab
```

### Step 3 – Replace Program.cs

```csharp
var cache = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase);

string orderKey = "order:ORD-1001";
string productKey = "product:SKU-TEA";
cache[orderKey] = "32.08";
cache[productKey] = "12.50";

Console.WriteLine($"OrderKey: {orderKey}");
Console.WriteLine($"ProductKey: {productKey}");
Console.WriteLine("OrderTtlSeconds: 60");
Console.WriteLine("ProductTtlSeconds: 300");

if (cache.TryGetValue(orderKey, out string? total))
{
    Console.WriteLine($"CacheHit: {orderKey} {total}");
}

cache.Remove(orderKey);
Console.WriteLine($"Invalidated: {orderKey}");
Console.WriteLine($"CacheMiss: {!cache.ContainsKey(orderKey)}");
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
OrderKey: order:ORD-1001
ProductKey: product:SKU-TEA
OrderTtlSeconds: 60
ProductTtlSeconds: 300
CacheHit: order:ORD-1001 32.08
Invalidated: order:ORD-1001
CacheMiss: True
```

## 7. Verification

1. Confirm the order and product cache keys are printed.
2. Confirm the cache hit returns `32.08`.
3. Confirm invalidation produces a cache miss.
