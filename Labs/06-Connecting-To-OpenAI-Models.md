# Lab 06 – Connecting to OpenAI and Groq Models

## 1. Context

Large language models such as GPT models can be accessed through hosted APIs. Instead of downloading and running a model locally, a .NET application sends a prompt over HTTPS and receives generated text.

OpenAI hosts GPT models at `https://api.openai.com`. Groq hosts an OpenAI-compatible chat API at `https://api.groq.com/openai/v1`. Both can be called from C# with the official OpenAI .NET SDK and `ChatClient`. The application authenticates with an API key and never stores that key in source code.

This lab builds two console applications:

1. `OpenAIIntegration` sends prompts to OpenAI.
2. `GroqIntegration` sends the same kind of prompts to Groq.

You will create keys, store them with .NET User Secrets, send a first prompt about order `ORD-1001`, reuse the client for more questions, try temperature and output-token settings, and handle common API errors.

The request-response flow is:

1. The user enters a prompt in the .NET application.
2. The application passes the prompt to the OpenAI SDK.
3. The SDK creates an HTTPS request and authenticates it with the API key.
4. The selected model generates a response.
5. The SDK returns the response, and the application displays it.

| Component | Responsibility |
| --- | --- |
| .NET application | Accepts user input and displays generated output |
| OpenAI SDK | Sends the request and reads the response |
| API key | Authenticates the request |
| Model | Processes the prompt and generates a response |
| Prompt | Contains the instruction or question |

## 2. Goal

Create two .NET 10 console applications:

- `OpenAIIntegration`, which calls OpenAI model `gpt-4.1-mini`
- `GroqIntegration`, which calls Groq model `openai/gpt-oss-20b`

When the matching key is configured, each application must accept a prompt and print a non-empty model reply.

When the OpenAI key is missing, `OpenAIIntegration` must stop with:

```text
OpenAI API key is not configured.
```

When the Groq key is missing, `GroqIntegration` must stop with:

```text
Groq API key is not configured.
```

## 3. Prerequisites

- Visual Studio 2022 or Visual Studio Code
- .NET 10 SDK
- Basic knowledge of C#, `async`/`await`, REST APIs, and JSON
- An OpenAI account with API access, a Groq account with API access, or both
- PowerShell or another terminal

```powershell
dotnet --version
```

Useful resources:

- OpenAI Platform: [https://platform.openai.com/](https://platform.openai.com/)
- OpenAI API keys: [https://platform.openai.com/api-keys](https://platform.openai.com/api-keys)
- OpenAI models: [https://platform.openai.com/docs/models](https://platform.openai.com/docs/models)
- Official OpenAI .NET SDK: [https://github.com/openai/openai-dotnet](https://github.com/openai/openai-dotnet)
- Groq Console: [https://console.groq.com/](https://console.groq.com/)
- Groq API keys: [https://console.groq.com/keys](https://console.groq.com/keys)
- Groq OpenAI-compatible API: [https://console.groq.com/docs/openai](https://console.groq.com/docs/openai)

Never share a key or commit it to source control. Treat it like a password. Rotate it if it is exposed.

This lab is self-contained apart from the hosted APIs. Complete Example 1 if you have an OpenAI key. Complete Example 2 if you have a Groq key. Complete both when you have both keys.

## 4. Step-by-Step Practice

## Example 1 – OpenAI

### Step 1 – Create an OpenAI account and API key

1. Open [https://platform.openai.com/](https://platform.openai.com/) and sign in or create an account.
2. Complete any required API billing or usage configuration.
3. Open the API Keys section.
4. Choose **Create new secret key** and give it a descriptive name, such as `IDCoder-GenerativeAI-Lab`.
5. Generate the key and copy it immediately to a secure location.

Expected result: you have an OpenAI API key available for local development.

### Step 2 – Create the OpenAI console application

```powershell
mkdir C:\LearnPath\Module05\Lab06
cd C:\LearnPath\Module05\Lab06
dotnet new console -n OpenAIIntegration -f net10.0
cd OpenAIIntegration
```

Expected project structure:

```text
OpenAIIntegration/
  OpenAIIntegration.csproj
  Program.cs
```

### Step 3 – Install the OpenAI .NET SDK

```powershell
dotnet add package OpenAI --version 2.15.0
dotnet add package Microsoft.Extensions.Configuration.UserSecrets --version 10.0.16
dotnet list package
```

The official SDK provides typed .NET APIs for communicating with OpenAI models. This avoids manually creating HTTP requests and deserializing JSON for the basic scenario.

### Step 4 – Configure the OpenAI API key with User Secrets

Do not place the API key in `Program.cs` or commit it in `appsettings.json`. For this local-development lab, use .NET User Secrets.

```powershell
dotnet user-secrets init
dotnet user-secrets set "OpenAI:ApiKey" "<your-openai-key>"
dotnet user-secrets list
```

Replace the placeholder with your real key. User Secrets stores development configuration outside the project tree. It is not an encrypted production secret store. `dotnet user-secrets list` prints the key, so do not paste that output into chat, tickets, or source control.

If you already set `OPENAI_API_KEY` in the current terminal, the application can also read that environment variable. User Secrets remain the preferred local setting for this lab.

### Step 5 – Configure the OpenAI client

Open `Program.cs` and add the required namespaces:

```csharp
using Microsoft.Extensions.Configuration;
using OpenAI.Chat;
```

Build configuration and read the secret:

```csharp
IConfiguration configuration = new ConfigurationBuilder()
    .AddUserSecrets<Program>()
    .Build();

string apiKey = configuration["OpenAI:ApiKey"]
    ?? Environment.GetEnvironmentVariable("OPENAI_API_KEY")
    ?? throw new InvalidOperationException("OpenAI API key is not configured.");
```

Create the chat client:

```csharp
ChatClient client = new(model: "gpt-4.1-mini", apiKey: apiKey);
```

`ChatClient` is the SDK client for chat completions. The model string selects the model, and the API key authenticates requests. Confirm that the selected model is available to your API account. Model names and availability can change.

### Step 6 – Send your first prompt

Add the following code after creating the client:

```csharp
Console.WriteLine("Enter your question:");
string prompt = Console.ReadLine() ?? string.Empty;
ChatCompletion completion = await client.CompleteChatAsync(prompt);
Console.WriteLine();
Console.WriteLine("OpenAI Response:");
Console.WriteLine(completion.Content[0].Text);
```

The SDK sends the prompt, waits asynchronously for the completion, and exposes the generated text through the completion content.

### Step 7 – Run the first OpenAI prompt

```powershell
dotnet run
```

Try this prompt:

```text
Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence.
```

Expected result: the console displays an AI-generated summary. The exact wording can vary between runs.

### Step 8 – Make the OpenAI prompt interaction reusable

Replace `Program.cs` with the following version. It accepts multiple prompts until the user types `exit`.

```csharp
using Microsoft.Extensions.Configuration;
using OpenAI.Chat;

IConfiguration configuration = new ConfigurationBuilder()
    .AddUserSecrets<Program>()
    .Build();

string apiKey = configuration["OpenAI:ApiKey"]
    ?? Environment.GetEnvironmentVariable("OPENAI_API_KEY")
    ?? throw new InvalidOperationException("OpenAI API key is not configured.");

ChatClient client = new(model: "gpt-4.1-mini", apiKey: apiKey);

while (true)
{
    Console.Write("Enter your question (exit to quit): ");
    string? prompt = Console.ReadLine();
    if (prompt is null || prompt.Equals("exit", StringComparison.OrdinalIgnoreCase))
    {
        break;
    }

    if (string.IsNullOrWhiteSpace(prompt))
    {
        Console.WriteLine("Please enter a valid question.");
        continue;
    }

    string response = await GetAIResponse(client, prompt);
    Console.WriteLine();
    Console.WriteLine("AI Response:");
    Console.WriteLine(response);
}

static async Task<string> GetAIResponse(ChatClient client, string prompt)
{
    ChatCompletion completion = await client.CompleteChatAsync(prompt);
    return completion.Content[0].Text;
}
```

Run `dotnet run` again and ask several questions. The client is created once and reused for each prompt.

### Step 9 – Experiment with OpenAI model parameters

Temperature influences the variability of generated output. Lower values generally produce more focused and consistent responses. Higher values can produce more varied responses. Not every model supports temperature configuration.

```csharp
ChatCompletionOptions options = new()
{
    Temperature = 0.2f
};

ChatCompletion completion = await client.CompleteChatAsync(
    "Explain microservices architecture.",
    options);
```

Change `Temperature` to `0.9f` and compare responses to the same prompt. Treat the values as illustrative settings, not guarantees of a particular writing style.

Maximum output tokens limit the amount of generated output. The output limit is not the same as the model's context window.

```csharp
ChatCompletionOptions options = new()
{
    MaxOutputTokenCount = 100
};

ChatCompletion completion = await client.CompleteChatAsync(
    "Explain dependency injection in ASP.NET Core.",
    options);
```

Try a larger output limit and compare response length. Check the model documentation for supported parameters and limits.

To try these settings in the reusable application, replace the `GetAIResponse` call with a `CompleteChatAsync` call that passes `ChatCompletionOptions`.

### Step 10 – Add OpenAI error handling

API calls can fail because of invalid credentials, permission problems, rate limits, quota or billing limits, invalid request parameters, service errors, or network issues.

| HTTP status / failure | Possible reason |
| --- | --- |
| 401 | Invalid or missing API key |
| 403 | Insufficient permissions or access |
| 429 | Rate limit or quota/billing limit |
| 400 | Invalid request or unsupported parameter |
| 5xx | Temporary server-side failure |
| Network exception | Connectivity, DNS, or timeout issue |

Update the reusable method with basic exception handling. Add `using System.ClientModel;` at the top of `Program.cs`.

```csharp
using System.ClientModel;

static async Task<string> GetAIResponse(ChatClient client, string prompt)
{
    try
    {
        ChatCompletion completion = await client.CompleteChatAsync(prompt);
        return completion.Content.Count > 0
            ? completion.Content[0].Text
            : "The model returned no text.";
    }
    catch (ClientResultException ex)
    {
        Console.WriteLine($"OpenAI API Error: {ex.Message}");
        return "Unable to process your request.";
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Unexpected Error: {ex.Message}");
        return "Something went wrong.";
    }
}
```

This is a starting point. Production applications should classify errors, avoid exposing internal details to end users, and apply carefully bounded retries for transient failures.

### Step 11 – Understand the OpenAI request and response

A simplified chat-completion request conceptually contains a model and a list of messages:

```json
{
  "model": "gpt-4.1-mini",
  "messages": [
    {
      "role": "user",
      "content": "Summarize order ORD-1001 for Northwind Retail. The total is 32.08."
    }
  ]
}
```

A simplified response contains generated assistant content:

```json
{
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": "ORD-1001 for Northwind Retail totals 32.08."
      }
    }
  ]
}
```

These JSON examples illustrate the concepts. The actual API response includes additional fields such as completion metadata and usage information. The SDK handles request serialization and response deserialization.

## Example 2 – Groq

Groq uses the same `ChatClient` type as OpenAI. The required changes are the API key, the model name, and the Groq endpoint `https://api.groq.com/openai/v1`.

### Step 12 – Create a Groq account and API key

1. Open [https://console.groq.com/](https://console.groq.com/) and sign in or create an account.
2. Open [https://console.groq.com/keys](https://console.groq.com/keys).
3. Create an API key and give it a descriptive name, such as `IDCoder-GenerativeAI-Lab`.
4. Copy the key immediately to a secure location.

Expected result: you have a Groq API key available for local development.

### Step 13 – Create the Groq console application

```powershell
cd C:\LearnPath\Module05\Lab06
dotnet new console -n GroqIntegration -f net10.0
cd GroqIntegration
```

Expected project structure:

```text
GroqIntegration/
  GroqIntegration.csproj
  Program.cs
```

### Step 14 – Install the OpenAI .NET SDK for Groq

```powershell
dotnet add package OpenAI --version 2.15.0
dotnet add package Microsoft.Extensions.Configuration.UserSecrets --version 10.0.16
dotnet list package
```

Groq exposes an OpenAI-compatible chat API, so the same SDK can call Groq after you set the Groq endpoint.

### Step 15 – Configure the Groq API key with User Secrets

```powershell
dotnet user-secrets init
dotnet user-secrets set "Groq:ApiKey" "<your-groq-key>"
dotnet user-secrets list
```

Replace the placeholder with your real key. Do not paste `dotnet user-secrets list` output into chat, tickets, or source control.

If you already set `GROQ_API_KEY` in the current terminal, the application can also read that environment variable.

### Step 16 – Configure the Groq client

Replace `Program.cs` with:

```csharp
using System.ClientModel;
using Microsoft.Extensions.Configuration;
using OpenAI;
using OpenAI.Chat;

IConfiguration configuration = new ConfigurationBuilder()
    .AddUserSecrets<Program>()
    .Build();

string apiKey = configuration["Groq:ApiKey"]
    ?? Environment.GetEnvironmentVariable("GROQ_API_KEY")
    ?? throw new InvalidOperationException("Groq API key is not configured.");

ChatClient client = new(
    model: "openai/gpt-oss-20b",
    credential: new ApiKeyCredential(apiKey),
    options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") });
```

The model string selects Groq model `openai/gpt-oss-20b`. The endpoint tells the SDK to send the request to Groq instead of OpenAI. Confirm that the selected model is available to your Groq account.

### Step 17 – Send your first Groq prompt

Add the following code after creating the client:

```csharp
Console.WriteLine("Enter your question:");
string prompt = Console.ReadLine() ?? string.Empty;
ChatCompletion completion = await client.CompleteChatAsync(prompt);
Console.WriteLine();
Console.WriteLine("Groq Response:");
Console.WriteLine(completion.Content[0].Text);
```

### Step 18 – Run the first Groq prompt

```powershell
dotnet run
```

Try this prompt:

```text
Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence.
```

Expected result: the console displays a Groq-generated summary. The exact wording can vary between runs.

### Step 19 – Make the Groq prompt interaction reusable

Replace `Program.cs` with the following version.

```csharp
using System.ClientModel;
using Microsoft.Extensions.Configuration;
using OpenAI;
using OpenAI.Chat;

IConfiguration configuration = new ConfigurationBuilder()
    .AddUserSecrets<Program>()
    .Build();

string apiKey = configuration["Groq:ApiKey"]
    ?? Environment.GetEnvironmentVariable("GROQ_API_KEY")
    ?? throw new InvalidOperationException("Groq API key is not configured.");

ChatClient client = new(
    model: "openai/gpt-oss-20b",
    credential: new ApiKeyCredential(apiKey),
    options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") });

while (true)
{
    Console.Write("Enter your question (exit to quit): ");
    string? prompt = Console.ReadLine();
    if (prompt is null || prompt.Equals("exit", StringComparison.OrdinalIgnoreCase))
    {
        break;
    }

    if (string.IsNullOrWhiteSpace(prompt))
    {
        Console.WriteLine("Please enter a valid question.");
        continue;
    }

    string response = await GetAIResponse(client, prompt);
    Console.WriteLine();
    Console.WriteLine("AI Response:");
    Console.WriteLine(response);
}

static async Task<string> GetAIResponse(ChatClient client, string prompt)
{
    ChatCompletion completion = await client.CompleteChatAsync(prompt);
    return completion.Content[0].Text;
}
```

Run `dotnet run` again and ask several questions. The Groq client is created once and reused for each prompt.

### Step 20 – Experiment with Groq model parameters

Use the same `ChatCompletionOptions` shown in Step 9. Pass the options to `CompleteChatAsync` and compare temperature `0.2f` with `0.9f`. Then compare `MaxOutputTokenCount = 100` with a larger limit.

```csharp
ChatCompletionOptions options = new()
{
    Temperature = 0.2f,
    MaxOutputTokenCount = 100
};

ChatCompletion completion = await client.CompleteChatAsync(
    "Explain dependency injection in ASP.NET Core.",
    options);
```

Not every Groq model supports every option. If the API returns `400`, remove the unsupported setting and retry.

### Step 21 – Add Groq error handling

Replace `GetAIResponse` with:

```csharp
static async Task<string> GetAIResponse(ChatClient client, string prompt)
{
    try
    {
        ChatCompletion completion = await client.CompleteChatAsync(prompt);
        return completion.Content.Count > 0
            ? completion.Content[0].Text
            : "The model returned no text.";
    }
    catch (ClientResultException ex)
    {
        Console.WriteLine($"Groq API Error: {ex.Message}");
        return "Unable to process your request.";
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Unexpected Error: {ex.Message}");
        return "Something went wrong.";
    }
}
```

The same status codes listed in Step 10 apply to Groq: `401` for a bad key, `429` for rate or quota limits, and `400` for an invalid request.

### Step 22 – Understand the Groq request and response

A simplified Groq chat-completion request uses the same message shape as OpenAI, with the Groq model name:

```json
{
  "model": "openai/gpt-oss-20b",
  "messages": [
    {
      "role": "user",
      "content": "Summarize order ORD-1001 for Northwind Retail. The total is 32.08."
    }
  ]
}
```

The SDK still reads the assistant text from the completion content. The application does not need to parse the JSON itself.

## 5. Execution

Run the OpenAI application:

```powershell
cd C:\LearnPath\Module05\Lab06\OpenAIIntegration
dotnet run
```

Enter:

```text
Summarize order ORD-1001 for Northwind Retail. The total is 32.08. Reply in one sentence.
```

Then type `exit`.

Run the Groq application:

```powershell
cd C:\LearnPath\Module05\Lab06\GroqIntegration
dotnet run
```

Enter the same `ORD-1001` prompt, then type `exit`.

To confirm the missing-key errors, run each application from a terminal that does not have the matching User Secret or environment variable.

## 6. Expected Output

The model text varies. Each configured provider must print a non-empty reply. A successful `ORD-1001` answer usually mentions the order, Northwind Retail, or the total `32.08`.

If the OpenAI key is missing, `OpenAIIntegration` throws `OpenAI API key is not configured.`

If the Groq key is missing, `GroqIntegration` throws `Groq API key is not configured.`

Variations and corner cases: after the first `ORD-1001` prompt, send a second prompt such as `What is the SKU-TEA price? Reply with 12.50.` Then send an empty prompt and confirm `Please enter a valid question.` Type `exit` to leave the loop.

## 7. Verification

1. Confirm `OpenAIIntegration` refuses to run when the OpenAI key is missing.
2. Confirm `GroqIntegration` refuses to run when the Groq key is missing.
3. Run the OpenAI example with a configured key and confirm the reply is not empty.
4. Run the Groq example with a configured key and confirm the reply is not empty.
5. Confirm the keys are read from User Secrets or environment variables, not from `Program.cs`.
6. Confirm `Program.cs` does not contain a real API key.
7. Ask one extra question in each reusable loop and confirm the same client answers again.
8. Clear or leave User Secrets only on your local machine. Do not commit them.
