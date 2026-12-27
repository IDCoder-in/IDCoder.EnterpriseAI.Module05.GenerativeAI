# Lab 07 – Connecting to Azure OpenAI

## 1. Context

Azure OpenAI hosts OpenAI models in an Azure resource. The application needs:

- `AZURE_OPENAI_ENDPOINT`, such as `https://<resource>.openai.azure.com/`
- `AZURE_OPENAI_API_KEY`
- `AZURE_OPENAI_DEPLOYMENT`, the deployment name you created in Azure

`AzureOpenAIClient` uses those values and then exposes a chat client. This LearnPath also keeps a local path so the lab can run on a laptop. When the Azure variables are missing, the application uses Groq, then OpenAI, then Ollama, and prints `Provider: local-groq`, `Provider: local-openai`, or `Provider: local-ollama`.

The lab asks two Northwind questions: one about `ORD-1001` and one about `SKU-TEA`. An empty prompt is rejected. Passing `--require-azure` with a missing endpoint throws `AZURE_OPENAI_ENDPOINT is required.`

## 2. Goal

Create a .NET 10 console application named `AzureOpenAiChat`.

When Azure is configured, the application must print `Provider: azure-openai` and non-empty replies for two prompts.

When Azure is not configured, the application must use the local fallback and still answer both prompts.

When the application is forced into Azure mode with a missing endpoint, it must stop with an error that names `AZURE_OPENAI_ENDPOINT`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- Optional Azure OpenAI resource, key, and chat deployment
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-ollama
$env:GROQ_API_KEY = "<your-groq-key>"
$env:AZURE_OPENAI_ENDPOINT = "https://<resource>.openai.azure.com/"
$env:AZURE_OPENAI_API_KEY = "<your-azure-openai-key>"
$env:AZURE_OPENAI_DEPLOYMENT = "<deployment-name>"
```

If the Ollama container does not exist yet:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

Never commit a key. Leave the Azure variables unset to use the local path.

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab07
cd C:\LearnPath\Module05\Lab07
dotnet new console -n AzureOpenAiChat -f net10.0
cd AzureOpenAiChat
dotnet add package Azure.AI.OpenAI --version 2.1.0
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Azure;
using Azure.AI.OpenAI;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

string? endpoint = Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT");
string? apiKey = Environment.GetEnvironmentVariable("AZURE_OPENAI_API_KEY");
string? deployment = Environment.GetEnvironmentVariable("AZURE_OPENAI_DEPLOYMENT");
bool azureReady = !string.IsNullOrWhiteSpace(endpoint)
    && !string.IsNullOrWhiteSpace(apiKey)
    && !string.IsNullOrWhiteSpace(deployment);

IChatClient chat;
if (azureReady)
{
    Console.WriteLine("Provider: azure-openai");
    AzureOpenAIClient azureClient = new(new Uri(endpoint!), new AzureKeyCredential(apiKey!));
    chat = azureClient.GetChatClient(deployment!).AsIChatClient();
}
else
{
    chat = CreateLocalChatClient();
}

await AskAsync(chat, "Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence.");
await AskAsync(chat, "What is the SKU-TEA price for Northwind Retail? Reply with 12.50 in one sentence.");
await AskAsync(chat, "   ");

if (args.Contains("--require-azure") && string.IsNullOrWhiteSpace(endpoint))
{
    throw new InvalidOperationException("AZURE_OPENAI_ENDPOINT is required.");
}

if (args.Contains("--require-azure") && string.IsNullOrWhiteSpace(apiKey))
{
    throw new InvalidOperationException("AZURE_OPENAI_API_KEY is required.");
}

if (args.Contains("--require-azure") && string.IsNullOrWhiteSpace(deployment))
{
    throw new InvalidOperationException("AZURE_OPENAI_DEPLOYMENT is required.");
}

static async Task AskAsync(IChatClient chat, string prompt)
{
    if (string.IsNullOrWhiteSpace(prompt))
    {
        Console.WriteLine("Prompt '': rejected");
        return;
    }

    ChatResponse response = await chat.GetResponseAsync(
        prompt,
        new ChatOptions { MaxOutputTokens = 80, Temperature = 0.2f });
    string text = string.IsNullOrWhiteSpace(response.Text) ? "(empty)" : response.Text.Trim();
    Console.WriteLine($"Prompt: {prompt}");
    Console.WriteLine($"Reply: {text}");
}

static IChatClient CreateLocalChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        Console.WriteLine("Provider: local-groq");
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        Console.WriteLine("Provider: local-openai");
        return new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
    }

    Console.WriteLine("Provider: local-ollama");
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

Azure is used only when all three variables are set. Otherwise the lab follows the LearnPath chat order: Groq, OpenAI, then Ollama. `--require-azure` is a separate corner case that names the first missing Azure variable.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

Local path:

```powershell
dotnet run
```

Azure required-variable corner case:

```powershell
dotnet run -- --require-azure
```

## 6. Expected Output

The model text varies. With Azure unset and no hosted key, the output must look similar to:

```text
Provider: local-ollama
Prompt: Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence.
Reply: ORD-1001 for Northwind Retail totals 32.08.
Prompt: What is the SKU-TEA price for Northwind Retail? Reply with 12.50 in one sentence.
Reply: SKU-TEA is 12.50.
Prompt '': rejected
```

If Azure is configured, the provider line is `Provider: azure-openai` and both prompts still print a reply.

If you pass `--require-azure` without `AZURE_OPENAI_ENDPOINT`, the application throws `AZURE_OPENAI_ENDPOINT is required.`

## 7. Verification

1. Run without Azure variables and confirm the provider is `local-ollama`, `local-groq`, or `local-openai`.
2. Confirm both prompts print a non-empty reply.
3. Confirm the empty prompt is rejected.
4. Run `dotnet run -- --require-azure` with Azure variables unset and confirm the named endpoint error.
5. If you have Azure OpenAI, set the three variables and confirm `Provider: azure-openai`.
