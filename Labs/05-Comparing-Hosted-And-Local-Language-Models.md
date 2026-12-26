# Lab 05 – Comparing Hosted and Local Language Models

## 1. Context

A **hosted** model runs in a provider cloud such as OpenAI, Groq, or Azure OpenAI. You send an API key and pay for usage. A **local** model runs on your machine or in a container, for example with Ollama. Local models keep data on your network and do not need a hosted key, but they use your CPU, memory, and disk.

Northwind Retail might use a hosted model for high-quality customer replies and a local model for warehouse notes that must stay on site.

This lab calls the local Ollama model, reports whether hosted keys are present, and calls Groq or OpenAI when a matching key is set.

## 2. Goal

Create a .NET 10 console application named `HostedVsLocal`.

When Ollama is running with `llama3.2:1b`, the application must:

- Print `Local model: llama3.2:1b`
- Print a non-empty local response
- Print whether `OPENAI_API_KEY` and `GROQ_API_KEY` are present
- Print a non-empty hosted reply when `GROQ_API_KEY` or `OPENAI_API_KEY` is set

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
dotnet add package OpenAI --version 2.15.0
```

### Step 3 – Replace Program.cs

```csharp
using System.ClientModel;
using System.Text;
using System.Text.Json;
using OpenAI;
using OpenAI.Chat;

string prompt = "Reply with one short sentence: what is order ORD-1001?";

HttpClient http = new() { BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(5) };
var payload = new
{
    model = "llama3.2:1b",
    stream = false,
    messages = new[]
    {
        new { role = "user", content = prompt }
    }
};

using StringContent content = new(JsonSerializer.Serialize(payload), Encoding.UTF8, "application/json");
using HttpResponseMessage response = await http.PostAsync("/api/chat", content);
response.EnsureSuccessStatusCode();
using JsonDocument document = JsonDocument.Parse(await response.Content.ReadAsStringAsync());
string localText = document.RootElement.GetProperty("message").GetProperty("content").GetString() ?? string.Empty;

Console.WriteLine("Local model: llama3.2:1b");
Console.WriteLine($"Local response: {localText.Trim()}");
Console.WriteLine($"OpenAI key present: {!string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("OPENAI_API_KEY"))}");
Console.WriteLine($"Groq key present: {!string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("GROQ_API_KEY"))}");

string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
if (!string.IsNullOrWhiteSpace(groqKey))
{
    ChatClient groq = new(
        model: "openai/gpt-oss-20b",
        credential: new ApiKeyCredential(groqKey),
        options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") });
    ChatCompletion completion = await groq.CompleteChatAsync(prompt);
    Console.WriteLine($"Groq response: {completion.Content[0].Text}");
}

string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
if (!string.IsNullOrWhiteSpace(openAiKey))
{
    ChatClient openAi = new(model: "gpt-4.1-mini", apiKey: openAiKey);
    ChatCompletion completion = await openAi.CompleteChatAsync(prompt);
    Console.WriteLine($"OpenAI response: {completion.Content[0].Text}");
}
```

The local call uses Ollama's HTTP API. Hosted calls use the OpenAI .NET SDK. Groq is OpenAI-compatible, so the same `ChatClient` works after the endpoint and key change.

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
OpenAI key present: False
Groq key present: True
Groq response: ORD-1001 is a Northwind Retail order.
```

## 7. Verification

1. Confirm the local response is not empty.
2. Confirm the OpenAI and Groq key lines match the environment.
3. Set `GROQ_API_KEY` and confirm the Groq response is not empty.
4. Stop the Ollama container and rerun. The application must fail to connect.
5. Start Ollama again.
