# Lab 11 – Implementing Structured JSON Responses

## 1. Context

A person can read *"Sure! The order is for two teas and it's quite urgent."* A program cannot. It needs fields:

```json
{ "product": "tea", "quantity": 2, "urgent": true }
```

**Structured output** means that the model replies with data in a shape your program expects.

> **Concept – a form instead of a letter.** Free text is a letter: friendly, but someone has to read it. JSON is a filled-in form: every answer is in a known box.

There are three levels of strictness. In this lab you try all three on the same inputs:

| Level | How | What it guarantees |
|---|---|---|
| 1. Ask in the prompt | "Reply with JSON" | Nothing |
| 2. JSON mode | `ResponseFormat = Json` | Valid JSON, but *any* fields |
| 3. JSON schema | `ResponseFormat = ForJsonSchema(...)` | Valid JSON with *your* fields and types |

None of them guarantees that the **values are true**. That check is always your job.

## 2. Goal

- See why free text breaks a program.
- Compare prompt-only JSON, JSON mode and a JSON schema.
- Convert the reply into a C# object safely.
- Reject replies that are valid JSON but wrong for the business.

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

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab11
cd C:\LearnPath\Module05\Lab11
dotnet new console -n StructuredJson -f net10.0
cd StructuredJson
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

### Step 2 – Without structure: free text

**Create:** `FreeText.cs`

```csharp
using System.Text.Json;

public static class FreeText
{
    public static readonly string[] Messages =
    [
        "Hi, please send me two boxes of green tea. I need them by tomorrow!",
        "One mug, no hurry.",
        "What time do you open?"                    // not an order at all
    ];

    public static async Task RunAsync()
    {
        string reply = await Ai.AskAsync($"Which product and quantity does the customer order, and is it urgent?\n{Messages[0]}");
        Console.WriteLine(reply);
        try
        {
            JsonDocument.Parse(reply);
            Console.WriteLine("=> the program can read it");
        }
        catch (JsonException)
        {
            Console.WriteLine("=> the program cannot read it");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await FreeText.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
The customer orders two boxes of green tea, and the order is urgent, as it needs to be delivered by the next day.
=> the program cannot read it
```

The answer is correct and useless to a program. You could search the text for a number, but the next reply will be worded differently.

### Step 3 – Level 1: ask for JSON in the prompt

**Create:** `AskForJson.cs`

```csharp
public static class AskForJson
{
    public static async Task RunAsync()
    {
        foreach (string message in FreeText.Messages)
            Console.WriteLine(await Ai.AskAsync($"Extract the order from this message as JSON.\n{message}") + "\n---");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await AskForJson.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

````text
Here is the extracted order as JSON:

```json
{
  "items": [
    {
      "product": "green tea",
      "quantity": 2
    }
  ],
  "delivery_date": "tomorrow"
}
```
---
Here is the extracted order as JSON:

```json
{
  "item": "mug",
  "urgency": "no hurry"
}
```
---
It seems like there might be a misunderstanding in your request. The message "What time do you open?" does not contain any order information or a structured format that can be extracted into JSON. This message appears to be a question asking about the opening hours of a service or establishment.

If you meant to provide a JSON structure for the opening hours, here is an example of how you could format it:

```json
{
  "hours": {
    "Monday": "09:00-18:00",
    "Tuesday": "09:00-18:00",
    "Wednesday": "09:00-18:00",
    "Thursday": "09:00-18:00",
    "Friday": "09:00-18:00",
    "Saturday": "09:00-18:00",
    "Sunday": "Closed"
  }
---
````

**Read the output.** Look for these typical problems:

- The JSON is wrapped in a Markdown fence (three backticks) and surrounded by extra sentences. `JsonDocument.Parse` fails on both.
- The field names were never agreed. The first reply has `items` and `delivery_date`, the second has `item` and `urgency`.
- The third message is not an order. The model invented a table of opening hours that nobody gave it.

### Step 4 – Level 2: JSON mode

> **Concept.** JSON mode is a switch in the API. The provider makes sure the reply is valid JSON: no fence, no extra sentence. It does **not** know which fields you want, so you describe them in the prompt.

**Create:** `JsonMode.cs`

```csharp
using Microsoft.Extensions.AI;

public static class JsonMode
{
    private static async Task AskAsync(string label, string prompt)
    {
        ChatOptions options = Ai.Options();
        options.ResponseFormat = ChatResponseFormat.Json;      // the switch
        ChatResponse r = await Ai.Chat.GetResponseAsync(prompt, options);
        Console.WriteLine($"[{label}] {r.Text.Trim()}\n");
    }

    public static async Task RunAsync()
    {
        string message = FreeText.Messages[0];
        await AskAsync("fields not described", $"Extract the order as JSON.\n{message}");
        await AskAsync("fields described", $"""
            Extract the order as JSON with the fields product (text), quantity (number) and urgent (true or false).
            {message}
            """);
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await JsonMode.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
[fields not described] {
  "order": {
    "items": [
      {"product": "green tea", "quantity": 1},
      {"product": "green tea", "quantity": 1}
    ],
    "delivery_date": "tomorrow"
  }
}

[fields described] {
  "product": "green tea",
  "quantity": 2,
  "urgent": true
}
```

Both replies are valid JSON. Only the second has predictable field names, and even that depends on the model following your description.

### Step 5 – Level 3: JSON schema

> **Concept.** A **JSON schema** is a formal description of the form: field names, types, required fields and allowed values. You do not have to write it by hand. .NET generates it from a C# record. The model is then *restricted* while it writes, so it can produce only text that fits the schema.

**Create:** `WithSchema.cs`

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;
using Microsoft.Extensions.AI;

public enum MessageKind { Order, Question }

public sealed record Order(MessageKind Kind, string? Product, int Quantity, bool Urgent);

public static class WithSchema
{
    public static readonly JsonSerializerOptions Json = new(JsonSerializerDefaults.Web)
    {
        Converters = { new JsonStringEnumConverter() }        // write "Order" instead of 0
    };

    public static async Task<string> ExtractAsync(string message)
    {
        ChatOptions options = Ai.Options();
        options.ResponseFormat = ChatResponseFormat.ForJsonSchema<Order>(Json);
        ChatResponse r = await Ai.Chat.GetResponseAsync($"""
            Extract the data from the customer message.
            kind is Order if the customer wants to buy something, otherwise Question.
            For a Question, product is null and quantity is 0.
            Message: {message}
            """, options);
        return r.Text.Trim();
    }

    public static async Task RunAsync()
    {
        foreach (string message in FreeText.Messages)
        {
            string json = await ExtractAsync(message);
            Order order = JsonSerializer.Deserialize<Order>(json, Json)!;
            Console.WriteLine($"{message}\n  json  : {json.ReplaceLineEndings(" ")}\n  object: {order.Kind}, {order.Quantity} x {order.Product ?? "-"}, urgent: {order.Urgent}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await WithSchema.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Hi, please send me two boxes of green tea. I need them by tomorrow!
  json  : {   "kind": "Order",   "product": "green tea",   "quantity": 2,   "urgent": true }
  object: Order, 2 x green tea, urgent: True
One mug, no hurry.
  json  : {   "kind": "Question",   "product": null,   "quantity": 0,   "urgent": false }
  object: Question, 0 x -, urgent: False
What time do you open?
  json  : {   "kind": "Question",   "product": null,   "quantity": 0,   "urgent": false }
  object: Question, 0 x -, urgent: False
```

**What changed?** All three replies have the same four fields, and `Kind` is always one of two values. The text became a normal C# object that you can use in an `if`. Because we added the `Question` kind, the model has an honest way to say "this is not an order", and it used it for the opening hours. **Always give the model a way to say "nothing here".**

**Look at the second message.** "One mug, no hurry." is an order, but our small model called it a `Question`. The *shape* is perfect and the *content* is wrong. A schema cannot prevent this. A stronger model, an example in the prompt (Lab 10), or a check can. That is the topic of the next step.

### Step 6 – Valid JSON can still be wrong

> **Concept – two checks.** First: *is it the right shape?* (parsing). Second: *does it make sense?* (business rules). A schema helps with the first only.

This part uses fixed replies, so the result is the same every time.

**Create:** `CheckReply.cs`

```csharp
using System.Text.Json;

public static class CheckReply
{
    private static readonly HashSet<string> Catalog = new(StringComparer.OrdinalIgnoreCase) { "green tea", "mug" };

    private static string Check(string reply)
    {
        Order? order;
        try { order = JsonSerializer.Deserialize<Order>(reply, WithSchema.Json); }
        catch (JsonException) { return "REJECTED: not valid JSON for an order"; }

        if (order is null) return "REJECTED: empty reply";
        if (order.Kind == MessageKind.Question) return "OK: a question, nothing to order";
        if (order.Product is null || !Catalog.Contains(order.Product)) return $"REJECTED: we do not sell '{order.Product}'";
        if (order.Quantity is < 1 or > 100) return $"REJECTED: quantity {order.Quantity} is not realistic";
        return $"ACCEPTED: {order.Quantity} x {order.Product}";
    }

    public static Task RunAsync()
    {
        foreach (string reply in new[]
        {
            """{"kind":"Order","product":"green tea","quantity":2,"urgent":true}""",
            """Sure! {"kind":"Order","product":"mug","quantity":1,"urgent":false}""",
            """{"kind":"Order","product":"mug","quantity":"two","urgent":false}""",
            """{"kind":"Order","product":"mug","quantity":""",
            """{"kind":"Order","product":"laptop","quantity":1,"urgent":false}""",
            """{"kind":"Order","product":"mug","quantity":9000,"urgent":false}""",
            """{"kind":"Question","product":null,"quantity":0,"urgent":false}"""
        })
            Console.WriteLine($"{Check(reply)}\n    {reply}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await CheckReply.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
ACCEPTED: 2 x green tea
    {"kind":"Order","product":"green tea","quantity":2,"urgent":true}
REJECTED: not valid JSON for an order
    Sure! {"kind":"Order","product":"mug","quantity":1,"urgent":false}
REJECTED: not valid JSON for an order
    {"kind":"Order","product":"mug","quantity":"two","urgent":false}
REJECTED: not valid JSON for an order
    {"kind":"Order","product":"mug","quantity":
REJECTED: we do not sell 'laptop'
    {"kind":"Order","product":"laptop","quantity":1,"urgent":false}
REJECTED: quantity 9000 is not realistic
    {"kind":"Order","product":"mug","quantity":9000,"urgent":false}
OK: a question, nothing to order
    {"kind":"Question","product":null,"quantity":0,"urgent":false}
```

**Read the output.** Replies 2 to 4 have the wrong shape. Reply 4 was cut off, which is what happens when max tokens is too small (Lab 04). Replies 5 and 6 have a perfect shape and are still wrong for our shop. Only your own rules can catch those.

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

if (only is "all" or "1") await FreeText.RunAsync();
if (only is "all" or "2") await AskForJson.RunAsync();
if (only is "all" or "3") await JsonMode.RunAsync();
if (only is "all" or "4") await WithSchema.RunAsync();
if (only is "all" or "5") await CheckReply.RunAsync();
```

## 6. Expected Output

| | Free text | Prompt only | JSON mode | JSON schema |
|---|---|---|---|---|
| Valid JSON | No | Often | Yes | Yes |
| Your field names | – | Sometimes | Only if described | Yes |
| Your types and allowed values | – | No | No | Yes |
| True values | Not guaranteed | Not guaranteed | Not guaranteed | Not guaranteed |

Not every model supports schemas. If a provider returns HTTP 400 for the schema, use JSON mode and describe the fields in the prompt.

## 7. Verification

1. Part 1 ends with "the program cannot read it".
2. In part 4, all replies have the fields `kind`, `product`, `quantity` and `urgent`.
3. Part 5 accepts one order, reports one question and rejects five replies.
4. **Try it.** Add `string? Color` to the `Order` record and the message "Two red mugs please". Did you have to change the prompt?
5. **Try it.** Set `maxTokens: 10` in `ExtractAsync`. What exception do you get, and which check from part 5 would catch it?

**Key takeaways**

- Programs need fields, not sentences.
- Prefer a JSON schema. Fall back to JSON mode, and use prompt-only JSON last.
- Check shape first, then business rules. Good JSON is not the same as true data.

Next: [Lab 12 – Understanding Function Calling and Tool Calling](12-Understanding-Function-Calling-And-Tool-Calling.md)
