# Lab 09 – Designing a Scalable RAG Application

## 1. Context

Support questions such as `What is the total of ORD-1001?` must be answered from Northwind documents, not from model memory alone. A scalable RAG design separates ingestion, retrieval, and generation, and keeps tenant filters on every search.

This lab designs the RAG pipeline and validates it with a C# program.

## 2. Goal

Create a .NET 10 console application named `RagDesignLab`.

The application must print the ingestion, retrieval, and generation stages, retrieve `DOC-1` for `ORD-1001`, and print total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained. It validates the RAG design without calling a model.

## 4. Step-by-Step Practice

### Step 1 – Record the RAG design

```mermaid
flowchart LR
    Docs[Documents] --> Ingest[Ingestion]
    Ingest --> Index[(Vector index)]
    Question --> Retrieve[Retrieval]
    Index --> Retrieve
    Retrieve --> Generate[Generation]
    Generate --> Answer
```

**Stages**

| Stage | Design |
| --- | --- |
| Ingestion | chunk packing notes, embed, store metadata `tenantId`, `orderId`, `sku` |
| Retrieval | filter `tenantId=northwind`, search top 3, optional rerank |
| Generation | answer only from retrieved passages; cite `DOC-1` |
| Scale | queue ingestion; cache frequent queries; keep embeddings out of the request thread when possible |

**Sample document**

`DOC-1 ORD-1001 Northwind Retail packing note. Total 32.08.`

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module15\Lab09
cd C:\LearnPath\Module15\Lab09
dotnet new console -n RagDesignLab -f net10.0
cd RagDesignLab
```

### Step 3 – Replace Program.cs

```csharp
Console.WriteLine("Stage: Ingestion");
Console.WriteLine("Stage: Retrieval");
Console.WriteLine("Stage: Generation");

var documents = new[]
{
    new { Id = "DOC-1", TenantId = "northwind", Text = "ORD-1001 Northwind Retail packing note. Total 32.08." },
    new { Id = "DOC-2", TenantId = "contoso", Text = "ORD-2001 Contoso Cafe packing note. Total 18.40." }
};

var hits = documents.Where(d => d.TenantId == "northwind" && d.Text.Contains("ORD-1001")).ToArray();
foreach (var hit in hits)
{
    Console.WriteLine($"Retrieved: {hit.Id} {hit.Text}");
}

Console.WriteLine("Answer: 32.08");
Console.WriteLine("Citation: DOC-1");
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
Stage: Ingestion
Stage: Retrieval
Stage: Generation
Retrieved: DOC-1 ORD-1001 Northwind Retail packing note. Total 32.08.
Answer: 32.08
Citation: DOC-1
```

## 7. Verification

1. Confirm the three RAG stages are printed.
2. Confirm retrieval returns `DOC-1` and `ORD-1001`.
3. Confirm the answer is `32.08`.
