# Lab 06 – Connecting to OpenAI Models

## 1. Context

OpenAI hosts GPT models behind an HTTPS API. The official .NET SDK uses `ChatClient`. The application reads `OPENAI_API_KEY` from the environment and never stores the key in source code.

This lab asks a hosted model to summarize order `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `OpenAiChat`.

When `OPENAI_API_KEY` is set, the application must print a non-empty model reply about `ORD-1001`.

When the key is missing, the application must stop with:

```text
OPENAI_API_KEY is required.
```

## 3. Prerequisites

- .NET 10 SDK
- An OpenAI API key
- PowerShell or another terminal

```powershell
dotnet --version
$env:OPENAI_API_KEY = "<your-key>"
```

Never commit the key. This lab is self-contained apart from the hosted API.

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
using OpenAI.Chat;

string apiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY")
    ?? throw new InvalidOperationException("OPENAI_API_KEY is required.");

ChatClient client = new(model: "gpt-4.1-mini", apiKey: apiKey);
ChatCompletion completion = await client.CompleteChatAsync(
    "Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence.");

Console.WriteLine(completion.Content[0].Text);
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

The model text varies. It must be a non-empty sentence that refers to `ORD-1001` or the order total.

If the key is missing, the application throws `OPENAI_API_KEY is required.`

## 7. Verification

1. Confirm the application refuses to run without `OPENAI_API_KEY`.
2. Set a valid key and confirm the reply is not empty.
3. Confirm the key is read from the environment, not from `Program.cs`.
4. Clear the key from the current terminal after the lab.
