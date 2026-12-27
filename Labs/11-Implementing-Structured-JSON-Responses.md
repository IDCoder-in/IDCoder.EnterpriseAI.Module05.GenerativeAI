# Lab 11 – Implementing Structured JSON Responses

## 1. Context

A warehouse integration cannot reliably parse a free-form sentence. A **structured response** asks the model to return JSON with known fields such as `orderId` and `total`.

OpenAI, Groq, and Ollama can be asked for a JSON object. The C# application then parses the reply. `ORD-1001` should yield total `32.08`. Contoso Cafe order `ORD-1002` should yield total `12.50`. If the text is not JSON, the parser must reject it. An empty prompt is rejected before the model call.

This lab asks Groq, OpenAI, or Ollama for JSON about two orders, then feeds the parser a deliberately invalid string.

## 2. Goal

Create a .NET 10 console application named `StructuredJson`.

When Groq, OpenAI, or Ollama is available, the application must parse model replies as JSON for two orders, reject an empty prompt, and reject invalid JSON.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

If the container does not exist yet:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab11
cd C:\LearnPath\Module05\Lab11
dotnet new console -n StructuredJson -f net10.0
cd StructuredJson
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using System.Text.Json;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

IChatClient chat = CreateChatClient();
await AskOrderAsync(chat, "ORD-1001", "Northwind Retail", 32.08m);
await AskOrderAsync(chat, "ORD-1002", "Contoso Cafe", 12.50m);
await AskOrderAsync(chat, "ORD-1001", "Northwind Retail", 32.08m, promptOverride: "   ");
ParseOrReject("not-json");
ParseOrReject("""{"orderId":"ORD-1001"}""");

static async Task AskOrderAsync(
    IChatClient chat,
    string orderId,
    string customerName,
    decimal total,
    string? promptOverride = null)
{
    string prompt = promptOverride ??
        $"Return JSON with fields orderId, customerName, and total for order {orderId}, customer {customerName}, total {total:0.00}. Reply with JSON only.";

    if (string.IsNullOrWhiteSpace(prompt))
    {
        Console.WriteLine("Prompt '': rejected");
        return;
    }

    ChatResponse response = await chat.GetResponseAsync(
        prompt,
        new ChatOptions
        {
            MaxOutputTokens = 80,
            Temperature = 0.1f,
            ResponseFormat = Microsoft.Extensions.AI.ChatResponseFormat.Json
        });

    ParseOrReject(response.Text ?? string.Empty, expectedOrderId: orderId);
}

static void ParseOrReject(string json, string? expectedOrderId = null)
{
    int start = json.IndexOf('{');
    int end = json.LastIndexOf('}');
    if (start < 0 || end <= start)
    {
        Console.WriteLine("Invalid JSON: rejected");
        return;
    }

    try
    {
        using JsonDocument order = JsonDocument.Parse(json[start..(end + 1)]);
        if (!order.RootElement.TryGetProperty("orderId", out JsonElement orderIdElement) ||
            !order.RootElement.TryGetProperty("total", out JsonElement totalElement))
        {
            Console.WriteLine("Invalid JSON: rejected");
            return;
        }

        string orderId = orderIdElement.ToString();
        decimal total = totalElement.ValueKind == JsonValueKind.Number
            ? totalElement.GetDecimal()
            : decimal.Parse(totalElement.GetString()!);
        Console.WriteLine($"orderId {orderId}");
        Console.WriteLine($"total {total:0.00}");
        if (expectedOrderId is not null && orderId != expectedOrderId)
        {
            Console.WriteLine($"orderId mismatch {expectedOrderId}");
        }
    }
    catch (Exception)
    {
        Console.WriteLine("Invalid JSON: rejected");
    }
}

static IChatClient CreateChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        Console.WriteLine("Provider: groq");
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        Console.WriteLine("Provider: openai");
        return new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
    }

    Console.WriteLine("Provider: ollama");
    return new ChatClient(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions
        {
            Endpoint = new Uri("http://localhost:11434/v1"),
            NetworkTimeout = TimeSpan.FromMinutes(3)
        })
        .AsIChatClient();
}
```

The parser accepts `total` as either a JSON number or a JSON string. It extracts the first JSON object if the model wraps the object in extra text. The strings `not-json` and a JSON object with no `total` are rejected in the same run.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

With a well-behaved model, the output must look similar to:

```text
Provider: ollama
orderId ORD-1001
total 32.08
orderId ORD-1002
total 12.50
Prompt '': rejected
Invalid JSON: rejected
Invalid JSON: rejected
```

If a small local model omits a required field, that model reply prints `Invalid JSON: rejected`. The hardcoded invalid cases must still print `Invalid JSON: rejected`.

## 7. Verification

1. Confirm the first successful reply parses as JSON with `orderId` `ORD-1001` and total `32.08`.
2. Confirm the second successful reply uses `ORD-1002` and total `12.50`.
3. Confirm the empty prompt is rejected.
4. Confirm `not-json` is rejected.
5. Confirm JSON without `total` is rejected.
