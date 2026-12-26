# Lab 06 – Designing an Event-Driven Application

## 1. Context

When `ORD-1001` is completed, billing, warehouse, and notification work should not block the HTTP request. The order API publishes an event. Other services subscribe and react.

This lab designs the Northwind order events and validates the design with a C# program.

## 2. Goal

Create a .NET 10 console application named `EventDesignLab`.

The application must print the `OrderCompleted` event for `ORD-1001` and the subscribers that handle it.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the event design

```mermaid
flowchart LR
    Api[Order API] --> Bus[Event bus]
    Bus --> Billing
    Bus --> Warehouse
    Bus --> Notify[Notification]
```

**Event: `OrderCompleted`**

```json
{
  "eventType": "OrderCompleted",
  "orderId": "ORD-1001",
  "tenantId": "northwind",
  "total": 32.08,
  "warehouse": "WH-NORTH"
}
```

**Rules**

- Publish after the order write commits.
- Include a correlation ID on every event.
- Consumers must be idempotent: handling `ORD-1001` twice must not pack it twice.
- Failed consumers retry, then move the message to a dead-letter queue.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module15\Lab06
cd C:\LearnPath\Module15\Lab06
dotnet new console -n EventDesignLab -f net10.0
cd EventDesignLab
```

### Step 3 – Replace Program.cs

```csharp
var evt = new
{
    EventType = "OrderCompleted",
    OrderId = "ORD-1001",
    TenantId = "northwind",
    Total = 32.08m,
    Warehouse = "WH-NORTH",
    CorrelationId = "corr-1001"
};

string[] subscribers = ["Billing", "Warehouse", "Notification"];

Console.WriteLine($"EventType: {evt.EventType}");
Console.WriteLine($"OrderId: {evt.OrderId}");
Console.WriteLine($"Total: {evt.Total}");
Console.WriteLine($"Warehouse: {evt.Warehouse}");
Console.WriteLine($"CorrelationId: {evt.CorrelationId}");
foreach (string subscriber in subscribers)
{
    Console.WriteLine($"Subscriber: {subscriber}");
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
EventType: OrderCompleted
OrderId: ORD-1001
Total: 32.08
Warehouse: WH-NORTH
CorrelationId: corr-1001
Subscriber: Billing
Subscriber: Warehouse
Subscriber: Notification
```

## 7. Verification

1. Confirm the event type is `OrderCompleted`.
2. Confirm the order ID is `ORD-1001` and the total is `32.08`.
3. Confirm three subscribers are printed.
