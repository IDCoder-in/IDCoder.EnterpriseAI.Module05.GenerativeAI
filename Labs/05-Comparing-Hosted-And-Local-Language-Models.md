# Lab 05 – Comparing Hosted and Local Language Models

## 1. Context

A **hosted** model runs in a provider cloud such as Groq or OpenAI. You send an API key and pay for usage. A **local** model runs on your machine or in a container, for example with Ollama. Local models keep warehouse notes on your network and do not need a hosted key, but they use your CPU, memory, and disk.

Northwind Retail might use a hosted model for high-quality customer replies about `ORD-1001` and a local model for packing notes that must stay on site at `WH-NORTH`. The same two prompts should be asked of both sides so you can compare availability, not just one lucky sentence.

This lab always runs the local Ollama model. If `GROQ_API_KEY` or `OPENAI_API_KEY` is set, it also runs the hosted model. If neither hosted key is set, it prints `Hosted: skipped` and still finishes the local variations.

## 2. Goal

Create a .NET 10 console application named `HostedVsLocal`.

When Ollama is running with `llama3.2:1b`, the application must print a local provider line, non-empty local replies for two prompts, reject an empty prompt, and either print hosted replies or `Hosted: skipped`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- Ollama with `llama3.2:1b`
- Optional Groq or OpenAI API key
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
$env:GROQ_API_KEY = "<your-groq-key>"
```

If the container does not exist yet:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

Never commit a key. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab05
cd C:\LearnPath\Module05\Lab05
dotnet new console -n HostedVsLocal -f net10.0
cd HostedVsLocal
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

IChatClient local = CreateLocalClient();
await AskAsync("Local", local, "Reply with one short sentence: what is order ORD-1001 with total 32.08?");
await AskAsync("Local", local, "Reply with one short sentence: what is the SKU-TEA price?");
await AskAsync("Local", local, "   ");

IChatClient? hosted = CreateHostedClient();
if (hosted is null)
{
    Console.WriteLine("Hosted: skipped");
}
else
{
    await AskAsync("Hosted", hosted, "Reply with one short sentence: what is order ORD-1001 with total 32.08?");
    await AskAsync("Hosted", hosted, "Reply with one short sentence: which warehouse packed ORD-1001?");
}

static async Task AskAsync(string side, IChatClient client, string prompt)
{
    if (string.IsNullOrWhiteSpace(prompt))
    {
        Console.WriteLine("Prompt '': rejected");
        return;
    }

    ChatResponse response = await client.GetResponseAsync(
        prompt,
        new ChatOptions { MaxOutputTokens = 60, Temperature = 0.2f });
    string text = string.IsNullOrWhiteSpace(response.Text) ? "(empty)" : response.Text.Trim();
    Console.WriteLine($"{side} prompt: {prompt}");
    Console.WriteLine($"{side} response: {text}");
}

static IChatClient CreateLocalClient()
{
    Console.WriteLine("Local model: llama3.2:1b");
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

static IChatClient? CreateHostedClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        Console.WriteLine("Hosted provider: groq");
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        Console.WriteLine("Hosted provider: openai");
        return new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
    }

    return null;
}
```

The local call uses Ollama's OpenAI-compatible endpoint at `http://localhost:11434/v1` with the dummy key `ollama`. Hosted chat prefers Groq model `openai/gpt-oss-20b`, then OpenAI model `gpt-4.1-mini`. The dummy local key is not a real secret.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The model text varies. With no hosted key, the output must look similar to:

```text
Local model: llama3.2:1b
Local prompt: Reply with one short sentence: what is order ORD-1001 with total 32.08?
Local response: ORD-1001 is a Northwind Retail order totaling 32.08.
Local prompt: Reply with one short sentence: what is the SKU-TEA price?
Local response: SKU-TEA is priced at 12.50.
Prompt '': rejected
Hosted: skipped
```

If a hosted key is set, the application prints `Hosted provider: groq` or `Hosted provider: openai` and two hosted replies instead of `Hosted: skipped`.

## 7. Verification

1. Confirm the local model line is `llama3.2:1b`.
2. Confirm both local replies are not empty.
3. Confirm the empty prompt is rejected.
4. Confirm `Hosted: skipped` when neither hosted key is set.
5. If you set `GROQ_API_KEY` or `OPENAI_API_KEY`, confirm two hosted replies are not empty.
