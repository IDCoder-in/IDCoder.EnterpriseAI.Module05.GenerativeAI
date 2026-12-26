# Lab 11 – Implementing Structured JSON Responses

## 1. Context

A warehouse integration cannot reliably parse a free-form sentence. A **structured response** asks the model to return JSON with known fields such as `orderId` and `total`.

OpenAI and Groq can request JSON with a JSON object response format. Ollama can request JSON with `"format": "json"`. The C# application then parses the reply with `JsonDocument`.

This lab asks Groq, OpenAI, or Ollama for JSON about `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `StructuredJson`.

When Groq, OpenAI, or Ollama is available, the application must parse the model reply as JSON and print `orderId` and `total`.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab11
cd C:\LearnPath\Module05\Lab11
dotnet new console -n StructuredJson -f net10.0
cd StructuredJson
dotnet add package OpenAI --version 2.15.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using System.Text;
using System.Text.Json;
using OpenAI;
using OpenAI.Chat;

string prompt = "Return JSON with fields orderId, customerName, and total for order ORD-1001, customer Northwind Retail, total 32.08.";
string json = await AskJsonAsync(prompt);

int start = json.IndexOf('{');
int end = json.LastIndexOf('}');
using JsonDocument order = JsonDocument.Parse(json[start..(end + 1)]);
string orderId = order.RootElement.GetProperty("orderId").ToString();
decimal total = order.RootElement.GetProperty("total").ValueKind == JsonValueKind.Number
    ? order.RootElement.GetProperty("total").GetDecimal()
    : decimal.Parse(order.RootElement.GetProperty("total").GetString()!);
Console.WriteLine($"orderId {orderId}");
Console.WriteLine($"total {total:0.00}");

static async Task<string> AskJsonAsync(string prompt)
{
    ChatCompletionOptions options = new() { ResponseFormat = ChatResponseFormat.CreateJsonObjectFormat() };

    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        ChatClient groq = new(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") });
        ChatCompletion completion = await groq.CompleteChatAsync([new UserChatMessage(prompt)], options);
        return completion.Content[0].Text;
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        ChatClient openAi = new(model: "gpt-4.1-mini", apiKey: openAiKey);
        ChatCompletion completion = await openAi.CompleteChatAsync([new UserChatMessage(prompt)], options);
        return completion.Content[0].Text;
    }

    HttpClient http = new() { BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(5) };
    var request = new
    {
        model = "llama3.2:1b",
        stream = false,
        format = "json",
        messages = new[] { new { role = "user", content = prompt } }
    };
    using StringContent content = new(JsonSerializer.Serialize(request), Encoding.UTF8, "application/json");
    using HttpResponseMessage response = await http.PostAsync("/api/chat", content);
    response.EnsureSuccessStatusCode();
    using JsonDocument envelope = JsonDocument.Parse(await response.Content.ReadAsStringAsync());
    return envelope.RootElement.GetProperty("message").GetProperty("content").GetString() ?? "{}";
}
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

```text
orderId ORD-1001
total 32.08
```

The application accepts `total` as either a JSON number or a JSON string.

## 7. Verification

1. Confirm the reply parses as JSON.
2. Confirm `orderId` is `ORD-1001`.
3. Confirm the printed total is `32.08`.
4. Remove `format: json` and observe that parsing can fail. Restore the JSON format.
