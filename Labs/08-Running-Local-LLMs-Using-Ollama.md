# Lab 08 – Running Local LLMs Using Ollama

## 1. Context

**Ollama** runs open models locally and exposes them on `http://localhost:11434`. A .NET application can call that OpenAI-compatible endpoint with the dummy key `ollama`. No hosted API key is required.

This lab asks local `llama3.2:1b` to describe `ORD-1001`, name the `SKU-MUG` price, and identify warehouse `WH-NORTH`. An empty prompt is rejected before any HTTP call. The lab also probes an unreachable address with a short timeout so a stopped container cannot hang the process forever.

If you want to inspect the raw HTTP request from PowerShell, write the JSON to a file and post it with `curl.exe --data-binary`. Do not paste a here-string directly into `Invoke-RestMethod` on Windows PowerShell.

## 2. Goal

Create a .NET 10 console application named `OllamaChat`.

When Ollama is running, the application must print non-empty replies for three prompts, reject an empty prompt, and print an unreachable message for a closed local port.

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
docker exec learnpath-ollama ollama pull llama3.2:1b
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab08
cd C:\LearnPath\Module05\Lab08
dotnet new console -n OllamaChat -f net10.0
cd OllamaChat
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

IChatClient chat = new ChatClient(
    model: "llama3.2:1b",
    credential: new ApiKeyCredential("ollama"),
    options: new OpenAIClientOptions
    {
        Endpoint = new Uri("http://localhost:11434/v1"),
        NetworkTimeout = TimeSpan.FromMinutes(3)
    })
    .AsIChatClient();

Console.WriteLine("Local model: llama3.2:1b");
await AskAsync(chat, "Describe order ORD-1001 with total 32.08 in one sentence.");
await AskAsync(chat, "What is the SKU-MUG price? Reply with 7.08 in one sentence.");
await AskAsync(chat, "Which warehouse packed ORD-1001? Reply with WH-NORTH in one sentence.");
await AskAsync(chat, "   ");
await ProbeUnreachableAsync();

static async Task AskAsync(IChatClient chat, string prompt)
{
    if (string.IsNullOrWhiteSpace(prompt))
    {
        Console.WriteLine("Prompt '': rejected");
        return;
    }

    ChatResponse response = await chat.GetResponseAsync(
        prompt,
        new ChatOptions { MaxOutputTokens = 60, Temperature = 0.2f });
    string text = string.IsNullOrWhiteSpace(response.Text) ? "(empty)" : response.Text.Trim();
    Console.WriteLine($"Prompt: {prompt}");
    Console.WriteLine($"Reply: {text}");
}

static async Task ProbeUnreachableAsync()
{
    using HttpClient http = new() { Timeout = TimeSpan.FromSeconds(2) };
    try
    {
        using HttpResponseMessage response = await http.GetAsync("http://127.0.0.1:1/api/tags");
        Console.WriteLine($"Unreachable probe status: {(int)response.StatusCode}");
    }
    catch (Exception)
    {
        Console.WriteLine("Ollama: unreachable");
    }
}
```

The three prompts stay on the local model. The empty prompt never leaves the process. The unreachable probe uses a 2-second timeout against `127.0.0.1:1`, so the lab can show the failure message without stopping the real Ollama container.

Optional PowerShell inspection of the native Ollama API:

```powershell
@'
{"model":"llama3.2:1b","stream":false,"messages":[{"role":"user","content":"Describe order ORD-1001 with total 32.08 in one sentence."}]}
'@ | Set-Content -Encoding utf8 C:\LearnPath\Module05\Lab08\ollama-chat.json
curl.exe --data-binary "@C:\LearnPath\Module05\Lab08\ollama-chat.json" -H "Content-Type: application/json" http://localhost:11434/api/chat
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

The model text varies. The output must look similar to:

```text
Local model: llama3.2:1b
Prompt: Describe order ORD-1001 with total 32.08 in one sentence.
Reply: ORD-1001 is a Northwind Retail order totaling 32.08.
Prompt: What is the SKU-MUG price? Reply with 7.08 in one sentence.
Reply: SKU-MUG is 7.08.
Prompt: Which warehouse packed ORD-1001? Reply with WH-NORTH in one sentence.
Reply: ORD-1001 was packed at WH-NORTH.
Prompt '': rejected
Ollama: unreachable
```

## 7. Verification

1. Confirm the model line is `llama3.2:1b`.
2. Confirm all three replies are not empty.
3. Confirm the empty prompt is rejected.
4. Confirm the unreachable probe prints `Ollama: unreachable` within a few seconds.
5. Confirm the request uses local Ollama, not a hosted key.
