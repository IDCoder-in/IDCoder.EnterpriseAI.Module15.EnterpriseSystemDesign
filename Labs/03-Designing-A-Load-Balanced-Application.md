# Lab 03 – Designing a Load-Balanced Application

## 1. Context

One order API instance cannot absorb a traffic spike. A load balancer accepts client requests and forwards each request to a healthy instance.

This lab designs a two-instance Northwind order tier behind one public endpoint and validates the design with a C# program.

## 2. Goal

Create a .NET 10 console application named `LoadBalanceDesignLab`.

The application must print the public endpoint, two backend instances, the health path, and a simulated `ORD-1001` total of `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the load-balancing design

```mermaid
flowchart LR
    Client --> LB[Load balancer]
    LB --> A[Order API A]
    LB --> B[Order API B]
    A --> Cache[(Redis)]
    B --> Cache
```

**Design decisions**

- Public path: `https://orders.northwind.local/api/v1/orders/ORD-1001`
- Backends: `order-api-a` and `order-api-b`
- Policy: round robin across healthy instances
- Health probe: `GET /health`
- Session state stays out of process memory; order totals come from cache or the database
- A failed instance is removed until `/health` succeeds again

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module15\Lab03
cd C:\LearnPath\Module15\Lab03
dotnet new console -n LoadBalanceDesignLab -f net10.0
cd LoadBalanceDesignLab
```

### Step 3 – Replace Program.cs

```csharp
string[] backends = ["order-api-a", "order-api-b"];
Console.WriteLine("PublicPath: /api/v1/orders/ORD-1001");
Console.WriteLine("Policy: RoundRobin");
Console.WriteLine("HealthPath: /health");

for (int i = 0; i < 4; i++)
{
    string backend = backends[i % backends.Length];
    Console.WriteLine($"Request {i + 1}: {backend} ORD-1001 32.08");
}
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
PublicPath: /api/v1/orders/ORD-1001
Policy: RoundRobin
HealthPath: /health
Request 1: order-api-a ORD-1001 32.08
Request 2: order-api-b ORD-1001 32.08
Request 3: order-api-a ORD-1001 32.08
Request 4: order-api-b ORD-1001 32.08
```

## 7. Verification

1. Confirm both backends appear in the output.
2. Confirm the health path is `/health`.
3. Confirm each request line contains `32.08`.
