# Lab 06 – Connecting to OpenAI and Groq Models

## 1. Context

OpenAI hosts GPT models behind an HTTPS API. Groq hosts an OpenAI-compatible chat API at `https://api.groq.com/openai/v1`. The official .NET SDK uses `ChatClient` for both. The application reads `OPENAI_API_KEY` or `GROQ_API_KEY` from the environment and never stores a key in source code.

This lab asks a hosted model to summarize order `ORD-1001`. If both keys are set, the application calls Groq first and then OpenAI.

## 2. Goal

Create a .NET 10 console application named `OpenAiChat`.

When `GROQ_API_KEY` or `OPENAI_API_KEY` is set, the application must print a non-empty model reply about `ORD-1001`.

When neither key is set, the application must stop with:

```text
OPENAI_API_KEY or GROQ_API_KEY is required.
```

## 3. Prerequisites

- .NET 10 SDK
- An OpenAI API key, a Groq API key, or both
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
$env:OPENAI_API_KEY = "<your-openai-key>"
```

Never commit a key. This lab is self-contained apart from the hosted API.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab06
cd C:\LearnPath\Module05\Lab06
dotnet new console -n OpenAiChat -f net10.0
cd OpenAiChat
dotnet add package OpenAI --version 2.15.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using OpenAI;
using OpenAI.Chat;

string prompt = "Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence.";
bool called = false;

string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
if (!string.IsNullOrWhiteSpace(groqKey))
{
    ChatClient groq = new(
        model: "openai/gpt-oss-20b",
        credential: new ApiKeyCredential(groqKey),
        options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") });
    ChatCompletion groqCompletion = await groq.CompleteChatAsync(prompt);
    Console.WriteLine($"Groq: {groqCompletion.Content[0].Text}");
    called = true;
}

string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
if (!string.IsNullOrWhiteSpace(openAiKey))
{
    ChatClient openAi = new(model: "gpt-4.1-mini", apiKey: openAiKey);
    ChatCompletion openAiCompletion = await openAi.CompleteChatAsync(prompt);
    Console.WriteLine($"OpenAI: {openAiCompletion.Content[0].Text}");
    called = true;
}

if (!called)
{
    throw new InvalidOperationException("OPENAI_API_KEY or GROQ_API_KEY is required.");
}
```

Groq uses the same `ChatClient` type as OpenAI. The only required changes are the key, the model name, and the Groq endpoint.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The model text varies. Each configured provider must print a non-empty sentence that refers to `ORD-1001` or the order total.

If neither key is set, the application throws `OPENAI_API_KEY or GROQ_API_KEY is required.`

## 7. Verification

1. Confirm the application refuses to run when both keys are missing.
2. Set `GROQ_API_KEY` and confirm the Groq reply is not empty.
3. Set `OPENAI_API_KEY` when you have one and confirm the OpenAI reply is not empty.
4. Confirm the keys are read from the environment, not from `Program.cs`.
5. Clear the keys from the current terminal after the lab.
