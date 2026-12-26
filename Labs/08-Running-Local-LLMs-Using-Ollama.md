# Lab 08 – Running Local LLMs Using Ollama

## 1. Context

**Ollama** runs open models locally and exposes them on `http://localhost:11434`. A .NET application can call that HTTP API with `HttpClient`. No hosted API key is required.

This lab asks the local `llama3.2:1b` model to describe order `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `OllamaChat`.

When Ollama is running, the application must print a non-empty local model reply.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

If the container does not exist yet:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab08
cd C:\LearnPath\Module05\Lab08
dotnet new console -n OllamaChat -f net10.0
cd OllamaChat
```

### Step 2 – Replace Program.cs

```csharp
using System.Text;
using System.Text.Json;

HttpClient http = new() { BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(5) };
var request = new
{
    model = "llama3.2:1b",
    stream = false,
    messages = new[]
    {
        new { role = "system", content = "You are a warehouse assistant for Northwind Retail." },
        new { role = "user", content = "Describe order ORD-1001 with total 32.08 in one sentence." }
    }
};

using StringContent content = new(JsonSerializer.Serialize(request), Encoding.UTF8, "application/json");
using HttpResponseMessage response = await http.PostAsync("/api/chat", content);
response.EnsureSuccessStatusCode();

using JsonDocument document = JsonDocument.Parse(await response.Content.ReadAsStringAsync());
string reply = document.RootElement.GetProperty("message").GetProperty("content").GetString() ?? string.Empty;
Console.WriteLine(reply.Trim());
```

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The model text varies. The application must print a non-empty sentence.

## 7. Verification

1. Confirm the reply is not empty.
2. Confirm the request uses model `llama3.2:1b`.
3. Stop Ollama and rerun. The application must fail to connect.
4. Start Ollama again.
