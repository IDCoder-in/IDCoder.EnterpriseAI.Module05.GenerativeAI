# Lab 10 – Implementing Zero-Shot and Few-Shot Prompting

## 1. Context

**Zero-shot** prompting asks the model to do a task with no examples. **Few-shot** prompting includes a few examples so the model can copy the pattern.

Northwind Retail wants statuses classified as `Open` or `Closed`. A few-shot prompt can show:

- `Received -> Open`
- `Completed -> Closed`

This lab sends both prompt styles to Groq, OpenAI, or Ollama.

## 2. Goal

Create a .NET 10 console application named `ShotPrompting`.

When Groq, OpenAI, or Ollama is available, the application must print a non-empty zero-shot reply and a non-empty few-shot reply for status `Packed`.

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
mkdir C:\LearnPath\Module05\Lab10
cd C:\LearnPath\Module05\Lab10
dotnet new console -n ShotPrompting -f net10.0
cd ShotPrompting
dotnet add package OpenAI --version 2.15.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using System.Text;
using System.Text.Json;
using OpenAI;
using OpenAI.Chat;

string zeroShot = "Classify the order status Packed as Open or Closed. Reply with one word.";
string fewShot = """
Classify the order status as Open or Closed. Reply with one word.
Examples:
Received -> Open
Completed -> Closed
Status: Packed
""";

Console.WriteLine($"Zero-shot: {await AskAsync(zeroShot)}");
Console.WriteLine($"Few-shot: {await AskAsync(fewShot)}");

static async Task<string> AskAsync(string prompt)
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        ChatClient groq = new(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") });
        ChatCompletion completion = await groq.CompleteChatAsync(prompt);
        return completion.Content[0].Text.Trim();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        ChatClient openAi = new(model: "gpt-4.1-mini", apiKey: openAiKey);
        ChatCompletion completion = await openAi.CompleteChatAsync(prompt);
        return completion.Content[0].Text.Trim();
    }

    HttpClient http = new() { BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(5) };
    var request = new
    {
        model = "llama3.2:1b",
        stream = false,
        messages = new[] { new { role = "user", content = prompt } }
    };
    using StringContent content = new(JsonSerializer.Serialize(request), Encoding.UTF8, "application/json");
    using HttpResponseMessage response = await http.PostAsync("/api/chat", content);
    response.EnsureSuccessStatusCode();
    using JsonDocument document = JsonDocument.Parse(await response.Content.ReadAsStringAsync());
    return (document.RootElement.GetProperty("message").GetProperty("content").GetString() ?? string.Empty).Trim();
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

The model text varies. Both `Zero-shot:` and `Few-shot:` lines must contain a non-empty reply.

## 7. Verification

1. Confirm both replies are non-empty.
2. Confirm the few-shot prompt contains at least two examples.
3. Change the status to `Completed` and confirm the few-shot reply is still non-empty.
4. Restore `Packed`.
