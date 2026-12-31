# Lab 12 – Understanding Function Calling and Tool Calling

## 1. Context

A model only knows its training text and your prompt. It cannot look into your database, check today's date or send an email. **Tool calling** (also called **function calling**) closes this gap: you describe your C# methods, and the model can *ask* you to run one.

> **Concept – the model never runs your code.** Think of a customer on the phone and a librarian. The customer (model) says: "Please look up order ORD-1001." The librarian (your program) goes to the shelf and reads the answer aloud. The customer never enters the archive.

```text
1. You    ─▶ question + list of tools ─▶ Model
2. Model  ─▶ "please call GetOrderTotal(orderId = ORD-1001)"
3. You    ─▶ run the C# method, get 32.08
4. You    ─▶ send 32.08 back ─▶ Model
5. Model  ─▶ "The total of order ORD-1001 is 32.08."
```

A tool description has three parts, and the model reads all of them: the **name**, the **description** and the **parameters**. The description is part of your prompt, so write it carefully.

## 2. Goal

- See what the model answers without a tool.
- Look at a tool request before anything is executed.
- Write the complete loop by hand.
- Let the model choose between two tools, or no tool.
- Handle an unknown order and an invented tool name safely.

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

> Small models are less reliable with tools. `qwen2.5:3b` handles this lab. A 1-billion model often sends broken arguments.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab12
cd C:\LearnPath\Module05\Lab12
dotnet new console -n ToolCalling -f net10.0
cd ToolCalling
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

**Create:** `Ai.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Ai
{
    public static string Provider { get; private set; } = "";
    public static IChatClient Chat { get; } = CreateChatClient();

    // Sends one prompt (plus an optional system message) and returns the reply text.
    public static async Task<string> AskAsync(
        string prompt, string? system = null, float temperature = 0f, int maxTokens = 200)
    {
        List<ChatMessage> messages = [];
        if (system is not null) messages.Add(new ChatMessage(ChatRole.System, system));
        messages.Add(new ChatMessage(ChatRole.User, prompt));

        ChatResponse response = await Chat.GetResponseAsync(messages, Options(temperature, maxTokens));
        return response.Text.Trim();
    }

    // The Groq model "thinks" before it answers, and thinking uses output tokens too.
    public static ChatOptions Options(float temperature = 0f, int maxTokens = 200) => new()
    {
        Temperature = temperature,
        MaxOutputTokens = Provider == "Groq" ? maxTokens + 1000 : maxTokens
    };

    private static IChatClient CreateChatClient()
    {
        string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        if (!string.IsNullOrWhiteSpace(groqKey))
            return Connect("Groq", "openai/gpt-oss-20b", groqKey, "https://api.groq.com/openai/v1");

        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
            return Connect("OpenAI", "gpt-4.1-mini", openAiKey, "https://api.openai.com/v1");

        string localModel = Environment.GetEnvironmentVariable("OLLAMA_MODEL") ?? "qwen2.5:3b";
        return Connect("Ollama", localModel, "ollama", "http://localhost:11434/v1");
    }

    private static IChatClient Connect(string provider, string model, string key, string endpoint)
    {
        Provider = provider;
        OpenAIClientOptions options = new()
        {
            Endpoint = new Uri(endpoint),
            NetworkTimeout = TimeSpan.FromMinutes(3)
        };
        return new OpenAIClient(new ApiKeyCredential(key), options).GetChatClient(model).AsIChatClient();
    }
}
```

`Ai.cs` is plumbing, not the lesson. It picks a provider (Groq, then OpenAI, then local Ollama) and gives you `Ai.AskAsync(prompt)`, which sends one prompt and returns the text. Temperature is `0` by default, so that two runs differ because of **your change**, not because of chance.

### Step 2 – Without a tool

**Create:** `NoTool.cs`

```csharp
public static class NoTool
{
    public static async Task RunAsync() =>
        Console.WriteLine(await Ai.AskAsync("What is the total of order ORD-1001? Answer in one sentence."));
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await NoTool.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
I'm sorry, I don't have the specific information for the total of order ORD-1001 as it depends on the data that isn't provided in our current context.
```

The model has never seen our orders. It cannot give the real answer (32.08), whatever it writes here.

### Step 3 – Describe a tool and look at the request

> **Concept.** `AIFunctionFactory.Create` reads a C# method and builds the description for the model. The `[Description]` texts are what the model uses to decide **when** to call the tool and **what** to pass.

**Create:** `Tools.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

public static class Tools
{
    [Description("Returns the total price of an existing order.")]
    public static string GetOrderTotal([Description("The order number, for example ORD-1001")] string orderId) => orderId switch
    {
        "ORD-1001" => "32.08",
        "ORD-1002" => "12.50",
        _ => $"No order with number {orderId} exists."
    };

    [Description("Returns how many pieces of a product are in stock.")]
    public static string GetStock([Description("The product name: tea or mug")] string product) => product.ToLowerInvariant() switch
    {
        "tea" => "140",
        "mug" => "0",
        _ => $"We do not sell {product}."
    };

    public static readonly AIFunction[] All = [AIFunctionFactory.Create(GetOrderTotal), AIFunctionFactory.Create(GetStock)];
}
```

**Create:** `SeeRequest.cs`

```csharp
using System.Text.Json;
using Microsoft.Extensions.AI;

public static class SeeRequest
{
    public static async Task RunAsync()
    {
        Console.WriteLine($"The model sees: {Tools.All[0].Name} - {Tools.All[0].Description}");

        ChatOptions options = Ai.Options();
        options.Tools = [Tools.All[0]];
        ChatResponse r = await Ai.Chat.GetResponseAsync("What is the total of order ORD-1001?", options);

        Console.WriteLine($"Text        : '{r.Text}'");
        Console.WriteLine($"Finish      : {r.FinishReason}");
        foreach (FunctionCallContent call in r.Messages.SelectMany(m => m.Contents).OfType<FunctionCallContent>())
            Console.WriteLine($"Tool request: {call.Name}({JsonSerializer.Serialize(call.Arguments)})");
        Console.WriteLine("Nothing was executed. This is only a request.");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await SeeRequest.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
The model sees: GetOrderTotal - Returns the total price of an existing order.
Text        : ''
Finish      : tool_calls
Tool request: GetOrderTotal({"orderId":"ORD-1001"})
Nothing was executed. This is only a request.
```

**Read the output.** The reply has no text. The finish reason is `tool_calls`, and the reply contains a *request* with a name and arguments. The model took `ORD-1001` out of the question by itself. If your program stops here, the user gets no answer.

### Step 4 – The complete loop

> **Concept.** The loop is: ask, run the requested tools, add the results to the conversation, ask again. Repeat until the model answers with text. A **limit** on the number of rounds protects you from an endless loop.

**Create:** `ToolLoop.cs`

```csharp
using System.Text.Json;
using Microsoft.Extensions.AI;

public static class ToolLoop
{
    public static async Task<string> AskAsync(string question)
    {
        List<ChatMessage> messages =
        [
            new(ChatRole.System, "You are a shop assistant. Answer in one short sentence. Use a tool when you need shop data."),
            new(ChatRole.User, question)
        ];
        ChatOptions options = Ai.Options();
        options.Tools = [.. Tools.All];

        for (int round = 1; round <= 5; round++)
        {
            ChatResponse response = await Ai.Chat.GetResponseAsync(messages, options);
            messages.AddRange(response.Messages);              // the model must see its own request later

            var calls = response.Messages.SelectMany(m => m.Contents).OfType<FunctionCallContent>().ToList();
            if (calls.Count == 0) return response.Text.Trim(); // text means we are finished

            foreach (FunctionCallContent call in calls)
            {
                string result = await RunToolAsync(call);
                Console.WriteLine($"  [tool] {call.Name}({JsonSerializer.Serialize(call.Arguments)}) -> {result}");
                messages.Add(new ChatMessage(ChatRole.Tool, [new FunctionResultContent(call.CallId, result)]));
            }
        }
        return "Stopped: too many tool rounds.";
    }

    // Never trust the request: the name or the arguments can be wrong.
    public static async Task<string> RunToolAsync(FunctionCallContent call)
    {
        AIFunction? tool = Tools.All.FirstOrDefault(t => t.Name == call.Name);
        if (tool is null) return $"Error: there is no tool named {call.Name}.";
        try
        {
            object? result = await tool.InvokeAsync(new AIFunctionArguments(call.Arguments));
            return result?.ToString() ?? "";
        }
        catch (Exception ex)
        {
            return $"Error: {ex.Message}";
        }
    }

    public static async Task RunAsync()
    {
        foreach (string question in new[] { "What is the total of order ORD-1001?", "What is the total of order ORD-9999?" })
            Console.WriteLine($"Q: {question}\nA: {await AskAsync(question)}\n");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await ToolLoop.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
  [tool] GetOrderTotal({"orderId":"ORD-1001"}) -> 32.08
Q: What is the total of order ORD-1001?
A: The total of order ORD-1001 is $32.08.

  [tool] GetOrderTotal({"orderId":"ORD-9999"}) -> No order with number ORD-9999 exists.
Q: What is the total of order ORD-9999?
A: There is no order with the number ORD-9999. Please check the order number and try again.
```

**What changed?** Compare this with part 1. The answer now contains the **real** total from our C# method. For the unknown order, the tool returned a clear sentence instead of an exception or `0`. A `0` would be dangerous: the model would happily report "The total is 0".

### Step 5 – The model chooses the tool

**Create:** `ChooseTool.cs`

```csharp
public static class ChooseTool
{
    public static async Task RunAsync()
    {
        foreach (string question in new[]
        {
            "Do you have mugs in stock?",                         // GetStock
            "How much is order ORD-1002?",                        // GetOrderTotal
            "Say good morning in French."                         // no tool needed
        })
            Console.WriteLine($"Q: {question}\nA: {await ToolLoop.AskAsync(question)}\n");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await ChooseTool.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
  [tool] GetStock({"product":"mug"}) -> 0
Q: Do you have mugs in stock?
A: I'm sorry, we don't have any mugs in stock at the moment.

  [tool] GetOrderTotal({"orderId":"ORD-1002"}) -> 12.50
Q: How much is order ORD-1002?
A: The total price of order ORD-1002 is $12.50.

Q: Say good morning in French.
A: "Bonne matinée"
```

**Read the output.** You wrote no `if` statement to choose the tool. The model matched each question with the tool descriptions. For the greeting, no tool line should appear. If a small model calls a tool that is not needed, or picks the wrong one, improve the **description** first.

### Step 6 – Bad requests must be harmless

This part uses requests written by hand, so the result is always the same.

**Create:** `BadRequests.cs`

```csharp
using Microsoft.Extensions.AI;

public static class BadRequests
{
    public static async Task RunAsync()
    {
        (string Label, FunctionCallContent Call)[] requests =
        [
            ("invented tool", new("1", "DeleteAllOrders", new Dictionary<string, object?>())),
            ("missing argument", new("2", "GetOrderTotal", new Dictionary<string, object?>())),
            ("unknown value", new("3", "GetStock", new Dictionary<string, object?> { ["product"] = "laptop" })),
            ("correct", new("4", "GetStock", new Dictionary<string, object?> { ["product"] = "Tea" }))
        ];
        foreach (var (label, call) in requests)
            Console.WriteLine($"{label,-17}: {await ToolLoop.RunToolAsync(call)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await BadRequests.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
invented tool    : Error: there is no tool named DeleteAllOrders.
missing argument : Error: The arguments dictionary is missing a value for the required parameter 'orderId'. (Parameter 'arguments')
unknown value    : We do not sell laptop.
correct          : 140
```

The program keeps running in every case, and the model receives a readable error that it can react to.

> **Security rule.** Offer the model only tools that you would let the *current user* call. For actions that change something (refund, delete, send), check permissions in the tool and ask a person to confirm.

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

if (only is "all" or "1") await NoTool.RunAsync();
if (only is "all" or "2") await SeeRequest.RunAsync();
if (only is "all" or "3") await ToolLoop.RunAsync();
if (only is "all" or "4") await ChooseTool.RunAsync();
if (only is "all" or "5") await BadRequests.RunAsync();
```

## 6. Expected Output

| | Without a tool | With a tool |
|---|---|---|
| Source of the total | The model's imagination | Your C# method |
| Unknown order | May invent a number | "No order with number ... exists" |
| Model calls per question | 1 | 2 or more (slower, more tokens) |

The wording of the answers varies. The `[tool]` lines show what was really executed.

## 7. Verification

1. Part 2 prints a request and an empty text.
2. Part 3 answers with `32.08` for `ORD-1001`, and gives no total for `ORD-9999`.
3. Part 5 prints an error for the invented tool, and nothing is deleted.
4. **Try it.** Change the description of `GetStock` to "Does something." and run part 4. Does the model still choose correctly?
5. **Try it.** Add a tool `GetToday()` that returns the date. Ask "What day is it?" with and without it.
6. **Think.** Why does the loop have a limit of five rounds?

**Key takeaways**

- The model requests. Your code decides and executes.
- The description is what the model uses to choose, so write it for the model.
- Return clear text for errors, and never trust a tool name or its arguments.

In Module 06, Lab 12, a library runs this loop for you. Now you know what it does.

Next: [Lab 13 – Generating Embeddings](13-Generating-Embeddings.md)
