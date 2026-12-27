# Lab 10 – Implementing Zero-Shot and Few-Shot Prompting

## 1. Context

**Zero-shot** prompting asks the model to do a task with no examples. **Few-shot** prompting includes a few examples so the model can copy the pattern.

Northwind Retail wants warehouse statuses classified as `Open` or `Closed`. A few-shot prompt can show:

- `Received -> Open`
- `Completed -> Closed`

Then the model can classify `Packed` for `ORD-1001` and `Completed` for a finished Contoso Cafe order. An unknown status such as `Teleported` is outside the allowed labels, so the lab rejects it before calling the model. An empty status is also rejected.

This lab sends both prompt styles to Groq, OpenAI, or Ollama.

## 2. Goal

Create a .NET 10 console application named `ShotPrompting`.

When Groq, OpenAI, or Ollama is available, the application must print non-empty zero-shot and few-shot replies for more than one status, reject an unknown status, and reject an empty status.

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
mkdir C:\LearnPath\Module05\Lab10
cd C:\LearnPath\Module05\Lab10
dotnet new console -n ShotPrompting -f net10.0
cd ShotPrompting
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

IChatClient chat = CreateChatClient();
await ClassifyAsync(chat, "Packed");
await ClassifyAsync(chat, "Completed");
await ClassifyAsync(chat, "Received");
await ClassifyAsync(chat, "Teleported");
await ClassifyAsync(chat, "   ");

static async Task ClassifyAsync(IChatClient chat, string status)
{
    if (string.IsNullOrWhiteSpace(status))
    {
        Console.WriteLine("Status '': rejected");
        return;
    }

    HashSet<string> known = ["Packed", "Completed", "Received", "Cancelled"];
    if (!known.Contains(status))
    {
        Console.WriteLine($"Status '{status}': unknown");
        return;
    }

    string zeroShot = $"Classify the Northwind Retail order status {status} as Open or Closed. Reply with one word.";
    string fewShot = $"""
        Classify the order status as Open or Closed. Reply with one word.
        Examples:
        Received -> Open
        Packed -> Open
        Completed -> Closed
        Cancelled -> Closed
        Status: {status}
        """;

    string zero = await AskAsync(chat, zeroShot);
    string few = await AskAsync(chat, fewShot);
    Console.WriteLine($"Zero-shot {status}: {zero}");
    Console.WriteLine($"Few-shot {status}: {few}");
}

static async Task<string> AskAsync(IChatClient chat, string prompt)
{
    ChatResponse response = await chat.GetResponseAsync(
        prompt,
        new ChatOptions { MaxOutputTokens = 20, Temperature = 0.1f });
    return string.IsNullOrWhiteSpace(response.Text) ? "(empty)" : response.Text.Trim();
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

Zero-shot classification relies on the label names alone. Few-shot classification shows the mapping first, including `Packed -> Open` and `Completed -> Closed`. The lab still prints whatever the model returns, because a small local model can miss the one-word format. The unknown and empty statuses never reach the model.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The model text varies. With Ollama, the output must look similar to:

```text
Provider: ollama
Zero-shot Packed: Open
Few-shot Packed: Open
Zero-shot Completed: Closed
Few-shot Completed: Closed
Zero-shot Received: Open
Few-shot Received: Open
Status 'Teleported': unknown
Status '': rejected
```

Each zero-shot and few-shot line must contain a non-empty reply.

## 7. Verification

1. Confirm every zero-shot and few-shot reply is not empty.
2. Confirm the few-shot prompt contains at least two examples.
3. Confirm `Packed`, `Completed`, and `Received` are all classified.
4. Confirm `Teleported` prints `unknown`.
5. Confirm the empty status is rejected.
