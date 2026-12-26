# Lab 02 – Designing a Scalable REST API

## 1. Context

A scalable order API uses stable resource URLs, versioning, pagination, and idempotent writes. Clients should read `ORD-1001` without knowing which server instance answered.

This lab designs the Northwind order API contract and validates the contract with a small C# program.

## 2. Goal

Create a .NET 10 console application named `RestApiDesignLab`.

The application must print the API version, the `ORD-1001` resource path, and the designed total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the API design

**Base path:** `/api/v1`

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/v1/orders/{orderId}` | Read one order |
| GET | `/api/v1/orders?customerId=&page=&pageSize=` | List orders |
| POST | `/api/v1/orders` | Create an order; require `Idempotency-Key` |
| GET | `/api/v1/products/{sku}` | Read `SKU-TEA` or `SKU-MUG` |

**Sample response for `GET /api/v1/orders/ORD-1001`**

```json
{
  "orderId": "ORD-1001",
  "customer": "Northwind Retail",
  "status": "Completed",
  "total": 32.08
}
```

**Scale rules**

- Keep handlers stateless so any instance can serve the request.
- Return `ETag` for cacheable reads.
- Use `pageSize` no larger than 100.
- Reject a repeated create when the same `Idempotency-Key` is reused.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module15\Lab02
cd C:\LearnPath\Module15\Lab02
dotnet new console -n RestApiDesignLab -f net10.0
cd RestApiDesignLab
```

### Step 3 – Replace Program.cs

```csharp
Console.WriteLine("ApiVersion: v1");
Console.WriteLine("OrderPath: /api/v1/orders/ORD-1001");
Console.WriteLine("ProductTea: /api/v1/products/SKU-TEA");
Console.WriteLine("ProductMug: /api/v1/products/SKU-MUG");
Console.WriteLine("CreateHeader: Idempotency-Key");
Console.WriteLine("MaxPageSize: 100");
Console.WriteLine("SampleTotal: 32.08");
Console.WriteLine("Customer: Northwind Retail");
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
ApiVersion: v1
OrderPath: /api/v1/orders/ORD-1001
ProductTea: /api/v1/products/SKU-TEA
ProductMug: /api/v1/products/SKU-MUG
CreateHeader: Idempotency-Key
MaxPageSize: 100
SampleTotal: 32.08
Customer: Northwind Retail
```

## 7. Verification

1. Confirm the versioned order path is printed.
2. Confirm `Idempotency-Key` is printed.
3. Confirm the sample total is `32.08`.
