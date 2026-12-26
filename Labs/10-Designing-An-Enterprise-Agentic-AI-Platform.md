# Lab 10 – Designing an Enterprise Agentic AI Platform

## 1. Context

An enterprise agent platform hosts many agents, tools, and approval steps. Northwind needs a supervisor, specialist agents, MCP tools, and human approval for refunds.

This lab designs that platform and validates it with a C# program.

## 2. Goal

Create a .NET 10 console application named `AgentPlatformDesignLab`.

The application must print the platform roles, the MCP tool, and a refund path that requires approval for `ORD-1001`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the agent platform design

```mermaid
flowchart LR
    User --> Supervisor
    Supervisor --> Billing
    Supervisor --> Warehouse
    Billing --> Mcp[Order MCP]
    Supervisor --> Approval[Human approval]
```

| Component | Responsibility |
| --- | --- |
| Supervisor | route `ORD-1001` work |
| Billing agent | read total `32.08` |
| Warehouse agent | confirm `WH-NORTH` |
| MCP server | expose `get_order_total` |
| Approval | required before a refund |
| Audit | record tool calls and approvals |

Agents receive tenant context. Tools enforce authorization. Long workflows persist state.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module15\Lab10
cd C:\LearnPath\Module15\Lab10
dotnet new console -n AgentPlatformDesignLab -f net10.0
cd AgentPlatformDesignLab
```

### Step 3 – Replace Program.cs

```csharp
Console.WriteLine("Role: Supervisor");
Console.WriteLine("Role: BillingAgent");
Console.WriteLine("Role: WarehouseAgent");
Console.WriteLine("Tool: get_order_total");
Console.WriteLine("Order: ORD-1001");
Console.WriteLine("Total: 32.08");
Console.WriteLine("Warehouse: WH-NORTH");
Console.WriteLine("RefundRequiresApproval: True");
Console.WriteLine("Audit: tool calls and approvals");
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
Role: Supervisor
Role: BillingAgent
Role: WarehouseAgent
Tool: get_order_total
Order: ORD-1001
Total: 32.08
Warehouse: WH-NORTH
RefundRequiresApproval: True
Audit: tool calls and approvals
```

## 7. Verification

1. Confirm supervisor and specialist roles are printed.
2. Confirm the MCP tool name is printed.
3. Confirm refund approval is required and the total is `32.08`.
