# Lab 06 – Connecting to OpenAI and Groq Models

## 1. Context

Hosted models are reached through an ordinary **HTTPS API**. There is no magic: you send JSON with your question, and JSON with the answer comes back.

```text
Your C# app ── POST /chat/completions + API key ──▶ Provider ──▶ Model
            ◀──────── JSON with the answer ────────
```

Every call needs four things:

| Part | Meaning | Example |
|---|---|---|
| Endpoint | *Where* to send it | `https://api.openai.com/v1` |
| API key | *Who* is paying | `sk-...` (a secret) |
| Model | *Which* brain | `gpt-4.1-mini` |
| Messages | *What* you want | "Write a greeting" |

> **Concept – SDK.** A Software Development Kit is a library that writes the HTTP and JSON code for you. In this lab you make one call **without** the SDK, so you know what it hides, and then use the SDK.

Groq and Ollama copied OpenAI's request format. They are called **OpenAI-compatible**. That is why one SDK can talk to all three.

## 2. Goal

- Create an API key and store it safely.
- Make the same call with raw HTTP and with the SDK.
- Switch provider by changing three values.
- Use the three message roles: system, user and assistant.
- Recognise the most common errors by their status code.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal
- **One** AI provider: local Ollama (free, used for the outputs in this lab), a Groq API key, or an OpenAI API key

Local setup with Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b
```

To use a hosted provider instead, set its key in the terminal. Never write a key in a source file.

```powershell
$env:GROQ_API_KEY = "<your-groq-key>"
# or
$env:OPENAI_API_KEY = "<your-openai-key>"
```

This lab stands alone. You do not need code from any other lab.

**No key yet?** You can still do the whole lab. Ollama answers in the same format, so parts 1–3 run locally. Part 4 needs only an internet connection.

## 4. Step-by-Step Practice

### Step 1 – Create an API key (optional)

| | OpenAI | Groq |
|---|---|---|
| Sign in | <https://platform.openai.com/> | <https://console.groq.com/> |
| Create a key | <https://platform.openai.com/api-keys> | <https://console.groq.com/keys> |
| Payment | API billing is separate from a ChatGPT subscription | See the console for current free limits |

Copy the key when it is shown, because you cannot see it again.

> **Concept – a key is a credit card.** Anyone who has it can spend your money. Never put it in source code, screenshots, chat or Git. If it leaks, delete it in the console and create a new one.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab06
cd C:\LearnPath\Module05\Lab06
dotnet new console -n ConnectToHosted -f net10.0
cd ConnectToHosted
dotnet add package OpenAI --version 2.15.0
dotnet add package Microsoft.Extensions.Configuration.UserSecrets --version 10.0.16
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

Store the key with **User Secrets**. This keeps it in your Windows profile, outside the project folder, so it cannot be committed by accident:

```powershell
dotnet user-secrets init
dotnet user-secrets set "Groq:ApiKey" "<your-groq-key>"
dotnet user-secrets set "OpenAI:ApiKey" "<your-openai-key>"
```

User Secrets are for development only. They are not encrypted. In production use a secret store such as Azure Key Vault.

**Create:** `Provider.cs`

```csharp
using System.Reflection;
using Microsoft.Extensions.Configuration;

// Everything that differs between providers fits in one small record.
public sealed record Provider(string Name, string Endpoint, string Model, string ApiKey)
{
    public static Provider Pick()
    {
        IConfiguration config = new ConfigurationBuilder()
            .AddUserSecrets(Assembly.GetExecutingAssembly(), optional: true)
            .Build();

        string? groq = config["Groq:ApiKey"] ?? Environment.GetEnvironmentVariable("GROQ_API_KEY");
        string? openAi = config["OpenAI:ApiKey"] ?? Environment.GetEnvironmentVariable("OPENAI_API_KEY");

        if (!string.IsNullOrWhiteSpace(groq))
            return new("Groq", "https://api.groq.com/openai/v1", "openai/gpt-oss-20b", groq);
        if (!string.IsNullOrWhiteSpace(openAi))
            return new("OpenAI", "https://api.openai.com/v1", "gpt-4.1-mini", openAi);
        return new("Ollama (no key found)", "http://localhost:11434/v1", "qwen2.5:3b", "ollama");
    }
}
```

### Step 3 – Without the SDK: see the real request

**Create:** `RawHttp.cs`

```csharp
using System.Net.Http.Headers;
using System.Net.Http.Json;
using System.Text.Json;

public static class RawHttp
{
    public static async Task RunAsync()
    {
        Provider p = Provider.Pick();
        Console.WriteLine($"Provider: {p.Name}, POST {p.Endpoint}/chat/completions");

        using HttpClient http = new() { Timeout = TimeSpan.FromMinutes(3) };
        http.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", p.ApiKey);

        var request = new
        {
            model = p.Model,
            temperature = 0,
            messages = new[] { new { role = "user", content = "Name one kind of tea. Reply with the name only." } }
        };
        using HttpResponseMessage response = await http.PostAsJsonAsync($"{p.Endpoint}/chat/completions", request);
        response.EnsureSuccessStatusCode();

        using JsonDocument json = JsonDocument.Parse(await response.Content.ReadAsStringAsync());
        JsonElement choice = json.RootElement.GetProperty("choices")[0];
        Console.WriteLine($"Status : {(int)response.StatusCode}");
        Console.WriteLine($"Answer : {choice.GetProperty("message").GetProperty("content").GetString()}");
        Console.WriteLine($"Finish : {choice.GetProperty("finish_reason").GetString()}");
        Console.WriteLine($"Usage  : {json.RootElement.GetProperty("usage").GetProperty("total_tokens")} tokens");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await RawHttp.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Provider: Ollama (no key found), POST http://localhost:11434/v1/chat/completions
Status : 200
Answer : Green Tea
Finish : stop
Usage  : 44 tokens
```

You had to know the URL, the header, the JSON field names, and the path `choices[0].message.content`. A typo in any of them shows up only at run time.

### Step 4 – With the SDK: the same call

**Create:** `WithSdk.cs`

```csharp
using System.ClientModel;
using OpenAI;
using OpenAI.Chat;

public static class WithSdk
{
    public static ChatClient CreateClient(Provider p) => new(
        model: p.Model,
        credential: new ApiKeyCredential(p.ApiKey),
        options: new OpenAIClientOptions { Endpoint = new Uri(p.Endpoint), NetworkTimeout = TimeSpan.FromMinutes(3) });

    public static async Task RunAsync()
    {
        ChatClient client = CreateClient(Provider.Pick());   // create once, reuse for every question

        foreach (string question in new[]
        {
            "Name one kind of tea. Reply with the name only.",
            "Translate 'good morning' to Spanish. Reply with the translation only.",
            "   "
        })
        {
            if (string.IsNullOrWhiteSpace(question))
            {
                Console.WriteLine("(empty question: not sent, so nothing to pay for)");
                continue;
            }
            ChatCompletion reply = await client.CompleteChatAsync(
                [new UserChatMessage(question)], new ChatCompletionOptions { Temperature = 0 });
            Console.WriteLine($"{question}\n  -> {reply.Content[0].Text.Trim()} ({reply.Usage.TotalTokenCount} tokens)");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await WithSdk.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Name one kind of tea. Reply with the name only.
  -> Green Tea (44 tokens)
Translate 'good morning' to Spanish. Reply with the translation only.
  -> buenos días (48 tokens)
(empty question: not sent, so nothing to pay for)
```

**With or without the SDK?** The HTTP request is the same. The SDK gives you typed objects, automatic retries for temporary errors, and IntelliSense. Notice also that `CreateClient` never mentions a provider name. To move from OpenAI to Groq you change the endpoint, the model and the key.

### Step 5 – The three message roles

> **Concept.** A chat request is a **list** of messages, and each has a role:
>
> - **system**: instructions from *you, the developer*. The user does not see them.
> - **user**: what the person typed.
> - **assistant**: what the model said earlier.

**Create:** `Roles.cs`

```csharp
using OpenAI.Chat;

public static class Roles
{
    private static async Task AskAsync(string label, params ChatMessage[] messages)
    {
        ChatCompletion reply = await WithSdk.CreateClient(Provider.Pick())
            .CompleteChatAsync(messages, new ChatCompletionOptions { Temperature = 0 });
        Console.WriteLine($"[{label}]\n{reply.Content[0].Text.Trim()}\n");
    }

    public static async Task RunAsync()
    {
        const string question = "My tea arrived cold.";

        await AskAsync("no system message", new UserChatMessage(question));

        await AskAsync("system message added",
            new SystemChatMessage("You work for a tea shop. Reply in one short, friendly sentence and offer a replacement."),
            new UserChatMessage(question));

        await AskAsync("no history", new UserChatMessage("What did I just tell you about my name?"));

        await AskAsync("history added",
            new UserChatMessage("My name is Asha."),
            new AssistantChatMessage("Nice to meet you, Asha."),
            new UserChatMessage("What did I just tell you about my name?"));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Roles.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
[no system message]
I'm sorry to hear that your tea arrived cold. It sounds like a disappointing experience. Here are a few suggestions to help you:

1. Contact the delivery service: If you ordered the tea through a delivery service, you might want to reach out to them to express your dissatisfaction and request a replacement or refund.

2. Check the packaging: If you prepared the tea yourself, ensure that the packaging was properly sealed and that the tea was kept in a cool, dry place to prevent it from cooling down.

3. Try to enjoy it: If you've already received the cold tea, you can still enjoy it. You can add some hot water to warm it up, or you can try adding some lemon or honey to enhance its flavor.

4. Consider a different brand or type of tea: If this happens frequently, you might want to consider trying a different brand or type of tea that you know is known for its quality and freshness.

I hope these suggestions help you. If you need further assistance, feel free to ask.

[system message added]
I'm sorry to hear that your tea arrived cold. Let's make sure it's perfect this time.

[no history]
You just told me that your name is Qwen.

[history added]
You just told me that your name is Asha.
```

**Read the output.**

- The **system** message changed the length, the tone and the purpose of the answer. The user's text was the same.
- The API has **no memory**. Without the history, our model did not even say "I do not know". It invented an answer. It "remembers" Asha only because you sent the earlier messages again. Every chat application works this way.

### Step 6 – What errors look like

> **Concept.** The status code tells you *whose* problem it is. **4xx**: fix your request, because repeating it will not help (429 is the exception: wait and try again). **5xx**: the provider has a problem, so try again later.

This part sends a **deliberately wrong key**, so it costs nothing.

**Create:** `Errors.cs`

```csharp
using System.ClientModel;
using OpenAI.Chat;

public static class Errors
{
    private static async Task TryAsync(string label, Provider provider)
    {
        try
        {
            await WithSdk.CreateClient(provider).CompleteChatAsync([new UserChatMessage("Hi")]);
            Console.WriteLine($"{label,-15}: worked");
        }
        catch (ClientResultException ex)          // the server answered with an error
        {
            Console.WriteLine($"{label,-15}: HTTP {ex.Status} -> {Advice(ex.Status)}");
        }
        catch (Exception ex)                      // the server was never reached
        {
            Console.WriteLine($"{label,-15}: {ex.GetType().Name} -> check the address and the network");
        }
    }

    private static string Advice(int status) => status switch
    {
        400 => "the request is invalid, read the message",
        401 => "the key is wrong or missing",
        403 => "the key has no access to this",
        404 => "the model or address does not exist",
        429 => "too many requests or no credit, wait or check billing",
        >= 500 => "provider problem, try again later",
        _ => "read the message"
    };

    public static async Task RunAsync()
    {
        await TryAsync("OpenAI bad key", new("OpenAI", "https://api.openai.com/v1", "gpt-4.1-mini", "wrong-key"));
        await TryAsync("Groq bad key", new("Groq", "https://api.groq.com/openai/v1", "openai/gpt-oss-20b", "wrong-key"));
        await TryAsync("Unknown model", new("Ollama", "http://localhost:11434/v1", "no-such-model", "ollama"));
        await TryAsync("Server is off", new("Nobody", "http://localhost:9/v1", "any", "any"));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Errors.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
OpenAI bad key : HTTP 401 -> the key is wrong or missing
Groq bad key   : HTTP 401 -> the key is wrong or missing
Unknown model  : HTTP 404 -> the model or address does not exist
Server is off  : AggregateException -> check the address and the network
```

## 5. Execution

Run every part in order:

```powershell
dotnet run
```

Or run one part, for example part 2:

```powershell
dotnet run -- 2
```

Your finished `Program.cs`:

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";

if (only is "all" or "1") await RawHttp.RunAsync();
if (only is "all" or "2") await WithSdk.RunAsync();
if (only is "all" or "3") await Roles.RunAsync();
if (only is "all" or "4") await Errors.RunAsync();
```

## 6. Expected Output

| | Raw HTTP | SDK |
|---|---|---|
| Lines of code per call | About 15 | About 3 |
| Field-name typo | Found when it runs | Found by the compiler |
| Retries for temporary errors | You write them | Built in |
| Good for | Learning, debugging | Real projects |

The model's wording will differ. The status codes in part 4 should match.

## 7. Verification

1. Parts 1 and 2 print an answer to the same tea question.
2. The two "my name" questions in part 3 get different answers. Explain why.
3. Part 4 prints HTTP 401 for both wrong keys.
4. Search your project folder for your key. It must not be found.
5. **Try it.** Change the system message to "You are a pirate." Which part of the reply changes?
6. **Try it.** With both keys set, force OpenAI instead of Groq. Which lines did you have to change?

**Key takeaways**

- A model call is an HTTPS request with an endpoint, a key, a model and messages.
- The API is stateless. You send the history every time.
- OpenAI-compatible providers differ only in endpoint, key and model name.

Next: [Lab 07 – Connecting to Azure OpenAI](07-Connecting-To-Azure-OpenAI.md)
