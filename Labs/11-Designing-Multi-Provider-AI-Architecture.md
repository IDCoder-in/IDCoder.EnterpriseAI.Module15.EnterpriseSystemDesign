# Lab 11 – Designing Multi-Provider AI Architecture

## 1. Context

A production assistant should not depend on one model host. Northwind prefers Groq, then OpenAI, then local Ollama. Embeddings prefer OpenAI when a key exists, otherwise Ollama `nomic-embed-text`.

This lab designs provider selection and failover, then validates the design with a C# program.

## 2. Goal

Create a .NET 10 console application named `MultiProviderDesignLab`.

The application must print the chat provider order and select Groq when `GROQ_API_KEY` is set, otherwise the next available provider.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- Optional: a Groq API key, an OpenAI API key, or Ollama

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
```

Never commit the key. This lab is self-contained. It selects a provider name and does not call the model.

## 4. Step-by-Step Practice

### Step 1 – Record the provider design

| Priority | Chat provider | Configuration |
| --- | --- | --- |
| 1 | Groq | `GROQ_API_KEY`, endpoint `https://api.groq.com/openai/v1`, model `openai/gpt-oss-20b` |
| 2 | OpenAI | `OPENAI_API_KEY`, model `gpt-4.1-mini` |
| 3 | Ollama | `http://localhost:11434/v1`, model `llama3.2:1b` |

| Priority | Embedding provider | Configuration |
| --- | --- | --- |
| 1 | OpenAI | `OPENAI_API_KEY`, model `text-embedding-3-small` |
| 2 | Ollama | model `nomic-embed-text` |

Failover happens when the selected provider times out or returns an error. The application logs the provider name and never logs the key.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module15\Lab11
cd C:\LearnPath\Module15\Lab11
dotnet new console -n MultiProviderDesignLab -f net10.0
cd MultiProviderDesignLab
```

### Step 3 – Replace Program.cs

```csharp
Console.WriteLine("ChatOrder: Groq, OpenAI, Ollama");
Console.WriteLine("EmbeddingOrder: OpenAI, Ollama");

string chatProvider =
    !string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("GROQ_API_KEY")) ? "Groq" :
    !string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("OPENAI_API_KEY")) ? "OpenAI" :
    "Ollama";

string embeddingProvider =
    !string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("OPENAI_API_KEY")) ? "OpenAI" : "Ollama";

Console.WriteLine($"SelectedChat: {chatProvider}");
Console.WriteLine($"SelectedEmbedding: {embeddingProvider}");
Console.WriteLine("Failover: timeout or error moves to the next provider");
Console.WriteLine("SampleOrder: ORD-1001 32.08");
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

The selected chat provider is `Groq` when `GROQ_API_KEY` is set, `OpenAI` when only `OPENAI_API_KEY` is set, otherwise `Ollama`.

```text
ChatOrder: Groq, OpenAI, Ollama
EmbeddingOrder: OpenAI, Ollama
SelectedChat: Groq
SelectedEmbedding: Ollama
Failover: timeout or error moves to the next provider
SampleOrder: ORD-1001 32.08
```

## 7. Verification

1. Confirm the chat and embedding provider orders are printed.
2. Confirm `SelectedChat` is Groq, OpenAI, or Ollama.
3. Confirm the sample order line contains `32.08`.
