# Lab 05 – Comparing Hosted and Local Language Models

## 1. Context

A **hosted** model runs in a provider cloud such as OpenAI or Azure OpenAI. You send an API key and pay for usage. A **local** model runs on your machine or in a container, for example with Ollama. Local models keep data on your network and do not need a hosted key, but they use your CPU, memory, and disk.

Northwind Retail might use a hosted model for high-quality customer replies and a local model for warehouse notes that must stay on site.

This lab calls the local Ollama model and reports whether a hosted OpenAI key is present.

## 2. Goal

Create a .NET 10 console application named `HostedVsLocal`.

When Ollama is running with `llama3.2:1b`, the application must:

- Print `Local model: llama3.2:1b`
- Print a non-empty local response
- Print `Hosted key present: False` when `OPENAI_API_KEY` is not set

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- PowerShell or another terminal

```powershell
dotnet --version
docker --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Start Ollama and pull the model

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

If the container already exists, start it with `docker start learnpath-ollama`.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab05
cd C:\LearnPath\Module05\Lab05
dotnet new console -n HostedVsLocal -f net10.0
cd HostedVsLocal
```

### Step 3 – Replace Program.cs

```csharp
using System.Text;
using System.Text.Json;

HttpClient http = new() { BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(5) };
var payload = new
{
    model = "llama3.2:1b",
    stream = false,
    messages = new[]
    {
        new { role = "user", content = "Reply with one short sentence: what is order ORD-1001?" }
    }
};

using StringContent content = new(JsonSerializer.Serialize(payload), Encoding.UTF8, "application/json");
using HttpResponseMessage response = await http.PostAsync("/api/chat", content);
response.EnsureSuccessStatusCode();
using JsonDocument document = JsonDocument.Parse(await response.Content.ReadAsStringAsync());
string localText = document.RootElement.GetProperty("message").GetProperty("content").GetString() ?? string.Empty;

Console.WriteLine("Local model: llama3.2:1b");
Console.WriteLine($"Local response: {localText.Trim()}");
Console.WriteLine($"Hosted key present: {!string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("OPENAI_API_KEY"))}");
```

The local call uses Ollama's HTTP API. A hosted call would send the same prompt to OpenAI with `OPENAI_API_KEY`. This lab only checks whether that key exists.

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The local response text varies. The output must look similar to:

```text
Local model: llama3.2:1b
Local response: ORD-1001 is a Northwind Retail order.
Hosted key present: False
```

## 7. Verification

1. Confirm the local response is not empty.
2. Confirm `Hosted key present` matches whether `OPENAI_API_KEY` is set.
3. Stop the Ollama container and rerun. The application must fail to connect.
4. Start Ollama again.
