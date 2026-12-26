# Lab 07 – Connecting to Azure OpenAI

## 1. Context

Azure OpenAI hosts OpenAI models in an Azure resource. The application needs:

- `AZURE_OPENAI_ENDPOINT`, such as `https://<resource>.openai.azure.com/`
- `AZURE_OPENAI_API_KEY`
- `AZURE_OPENAI_DEPLOYMENT`, the deployment name you created in Azure

`AzureOpenAIClient` uses those values and then exposes the same `ChatClient` used by the OpenAI SDK.

This lab asks the Azure deployment to summarize `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `AzureOpenAiChat`.

When the three Azure variables are set, the application must print a non-empty reply.

When any value is missing, the application must stop with a clear error that names the missing variable.

## 3. Prerequisites

- .NET 10 SDK
- An Azure OpenAI resource, key, and chat deployment
- PowerShell or another terminal

```powershell
dotnet --version
$env:AZURE_OPENAI_ENDPOINT = "https://<resource>.openai.azure.com/"
$env:AZURE_OPENAI_API_KEY = "<your-key>"
$env:AZURE_OPENAI_DEPLOYMENT = "<deployment-name>"
```

Never commit the key. This lab is self-contained apart from the Azure resource.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab07
cd C:\LearnPath\Module05\Lab07
dotnet new console -n AzureOpenAiChat -f net10.0
cd AzureOpenAiChat
dotnet add package Azure.AI.OpenAI --version 2.1.0
```

### Step 2 – Replace Program.cs

```csharp
using Azure;
using Azure.AI.OpenAI;
using OpenAI.Chat;

string endpoint = Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT")
    ?? throw new InvalidOperationException("AZURE_OPENAI_ENDPOINT is required.");
string apiKey = Environment.GetEnvironmentVariable("AZURE_OPENAI_API_KEY")
    ?? throw new InvalidOperationException("AZURE_OPENAI_API_KEY is required.");
string deployment = Environment.GetEnvironmentVariable("AZURE_OPENAI_DEPLOYMENT")
    ?? throw new InvalidOperationException("AZURE_OPENAI_DEPLOYMENT is required.");

AzureOpenAIClient azureClient = new(new Uri(endpoint), new AzureKeyCredential(apiKey));
ChatClient chatClient = azureClient.GetChatClient(deployment);
ChatCompletion completion = await chatClient.CompleteChatAsync(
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

The model text varies. It must be a non-empty sentence.

If a required variable is missing, the application throws an error that names that variable.

## 7. Verification

1. Confirm the application fails when `AZURE_OPENAI_ENDPOINT` is missing.
2. Set valid Azure values and confirm the reply is not empty.
3. Confirm the deployment name comes from `AZURE_OPENAI_DEPLOYMENT`.
4. Clear the key from the current terminal after the lab.
