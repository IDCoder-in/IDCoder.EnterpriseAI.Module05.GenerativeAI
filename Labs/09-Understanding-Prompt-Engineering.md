# Lab 09 – Understanding Prompt Engineering

## 1. Context

A **prompt** is the instruction you send to the model. Small wording changes can change the answer. Useful prompts usually include:

- The role, such as warehouse assistant
- The facts, such as `ORD-1001` and total `32.08`
- The output shape, such as one sentence

A weak prompt such as `ORD-1001?` leaves the model to guess the customer, the total, and the warehouse. A structured prompt names Northwind Retail, `SKU-TEA` at `12.50`, `SKU-MUG` at `7.08`, and `WH-NORTH`.

This lab sends a weak prompt and a structured prompt for two orders, then shows a missing-fact corner case. If the application is asked about `ORD-9999`, the fact pack has no total, so the lab prints `Missing fact: ORD-9999` instead of inventing one. An empty prompt is rejected.

Chat uses Groq, then OpenAI, then Ollama.

## 2. Goal

Create a .NET 10 console application named `PromptEngineering`.

When Groq, OpenAI, or Ollama is available, the application must print non-empty replies for the weak and structured prompts, reject an empty prompt, and reject `ORD-9999` as a missing fact.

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
mkdir C:\LearnPath\Module05\Lab09
cd C:\LearnPath\Module05\Lab09
dotnet new console -n PromptEngineering -f net10.0
cd PromptEngineering
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

Dictionary<string, string> facts = new()
{
    ["ORD-1001"] = "Order ORD-1001 belongs to Northwind Retail and totals 32.08. It contains SKU-TEA 12.50 and SKU-MUG 7.08, packed at WH-NORTH.",
    ["ORD-1002"] = "Order ORD-1002 belongs to Contoso Cafe and totals 12.50. It contains SKU-TEA 12.50, packed at WH-NORTH."
};

IChatClient chat = CreateChatClient();
await AskAsync(chat, facts, "ORD-1001?", orderId: "ORD-1001", structured: false);
await AskAsync(chat, facts, "Summarize the order.", orderId: "ORD-1001", structured: true);
await AskAsync(chat, facts, "Summarize the order.", orderId: "ORD-1002", structured: true);
await AskAsync(chat, facts, "Summarize the order.", orderId: "ORD-9999", structured: true);
await AskAsync(chat, facts, "   ", orderId: "ORD-1001", structured: true);

static async Task AskAsync(
    IChatClient chat,
    Dictionary<string, string> facts,
    string prompt,
    string orderId,
    bool structured)
{
    if (string.IsNullOrWhiteSpace(prompt))
    {
        Console.WriteLine("Prompt '': rejected");
        return;
    }

    if (structured && !facts.ContainsKey(orderId))
    {
        Console.WriteLine($"Missing fact: {orderId}");
        return;
    }

    string finalPrompt = structured
        ? $"You are a Northwind Retail assistant. {facts[orderId]} Reply with one sentence that includes the order ID and total."
        : prompt;

    ChatResponse response = await chat.GetResponseAsync(
        finalPrompt,
        new ChatOptions { MaxOutputTokens = 80, Temperature = 0.2f });
    string text = string.IsNullOrWhiteSpace(response.Text) ? "(empty)" : response.Text.Trim();
    Console.WriteLine(structured ? $"Structured {orderId}: {text}" : $"Weak {orderId}: {text}");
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

The weak prompt asks only `ORD-1001?`. The structured prompts add the role, the stored facts, and a one-sentence output shape. `ORD-1002` shows the same pattern for Contoso Cafe. `ORD-9999` is missing from the fact pack, so the lab refuses to ask the model to invent a total.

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
Weak ORD-1001: ORD-1001 is an order.
Structured ORD-1001: ORD-1001 for Northwind Retail totals 32.08.
Structured ORD-1002: ORD-1002 for Contoso Cafe totals 12.50.
Missing fact: ORD-9999
Prompt '': rejected
```

The structured `ORD-1001` reply should mention `ORD-1001` or `32.08`. The structured `ORD-1002` reply should mention `ORD-1002` or `12.50`.

## 7. Verification

1. Confirm the weak reply is not empty.
2. Confirm both structured replies are not empty.
3. Confirm the structured prompts include the order ID, customer, total, and output shape.
4. Confirm `ORD-9999` prints `Missing fact: ORD-9999`.
5. Confirm the empty prompt is rejected.
