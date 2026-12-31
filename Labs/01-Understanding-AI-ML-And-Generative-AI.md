# Lab 01 – Understanding AI, Machine Learning and Generative AI

## 1. Context

People use "AI", "ML" and "Generative AI" as if they were the same word. They are not. They are three circles, one inside the other:

```text
┌───────────────────────────────────────────────┐
│ Artificial Intelligence: software that makes  │
│ decisions that normally need a human          │
│   ┌───────────────────────────────────────┐   │
│   │ Machine Learning: the program learns  │   │
│   │ its rules from examples               │   │
│   │   ┌───────────────────────────────┐   │   │
│   │   │ Generative AI: a learned model│   │   │
│   │   │ that creates NEW content      │   │   │
│   │   └───────────────────────────────┘   │   │
│   └───────────────────────────────────────┘   │
└───────────────────────────────────────────────┘
```

> **Concept – a kitchen analogy.** A **rule-based** cook follows a printed recipe exactly. A **machine learning** cook has tasted 1,000 soups and can tell you "this one is too salty". A **generative** cook invents a new soup when you describe what you like.

| | Who writes the rules? | What comes out? | Example |
|---|---|---|---|
| Rule-based AI | The programmer | A fixed decision | "If the text contains *refund*, send to Billing" |
| Machine learning | Learned from labelled examples | A label, score or number | "This ticket looks 80% like Billing" |
| Generative AI | Learned from huge amounts of text | New text, code or images | A polite reply to the customer |

In this lab you solve the **same problem** (a customer ticket arrives) in all three ways, and see where each one succeeds and fails.

## 2. Goal

- Build a tiny rule-based router, a tiny learned classifier and a generative reply.
- See an input that breaks the rules but not the learned model.
- See that only Generative AI produces new content, and that it can also be wrong.
- Choose the right kind of AI for a new problem.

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
mkdir C:\LearnPath\Module05\Lab01
cd C:\LearnPath\Module05\Lab01
dotnet new console -n ThreeKindsOfAi -f net10.0
cd ThreeKindsOfAi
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

### Step 2 – Rule-based AI: the programmer writes the rules

> **Concept.** A rule-based system contains explicit `if` statements. It is fast, free, and easy to explain to an auditor. Its weakness: it knows only the words you thought of.

**Create:** `RuleBased.cs`

```csharp
public static class RuleBased
{
    public static string Route(string ticket)
    {
        string text = ticket.ToLowerInvariant();
        if (text.Contains("refund") || text.Contains("invoice")) return "Billing";
        if (text.Contains("delivery") || text.Contains("parcel")) return "Shipping";
        return "Unknown";
    }

    public static Task RunAsync()
    {
        Console.WriteLine("--- Rule-based ---");
        string[] tickets =
        [
            "I want a refund for my tea",          // contains a known word
            "Where is my parcel?",                 // contains a known word
            "You charged my card twice",           // same meaning as billing, but no known word
            "I do not want a refund, just a mug"   // known word, opposite meaning
        ];
        foreach (string ticket in tickets)
            Console.WriteLine($"{Route(ticket),-9} <- {ticket}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await RuleBased.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
--- Rule-based ---
Billing   <- I want a refund for my tea
Shipping  <- Where is my parcel?
Unknown   <- You charged my card twice
Billing   <- I do not want a refund, just a mug
```

**Read the output.** Tickets 1 and 2 are correct. Ticket 3 is clearly about billing, but nobody wrote a rule for "charged", so it is `Unknown`. Ticket 4 is sent to Billing only because the word "refund" appears. Rules match **words**, not **meaning**.

### Step 3 – Machine learning: the program learns from examples

> **Concept.** In machine learning you do not write the rules. You give examples with the right answer (**training data**), and the program works out which words point to which label. Using the learned result on new text is called **prediction**.

Our model is as small as possible: it counts how often each word appears under each label. Real models are far larger, but the idea is the same: *examples in, rules out*.

**Create:** `LearnedModel.cs`

```csharp
public static class LearnedModel
{
    // Training data: text plus the correct answer.
    private static readonly (string Text, string Label)[] Examples =
    [
        ("i was charged twice on my card", "Billing"),
        ("please refund my payment", "Billing"),
        ("the invoice amount is wrong", "Billing"),
        ("my card was charged the wrong amount", "Billing"),
        ("where is my parcel", "Shipping"),
        ("the delivery is late", "Shipping"),
        ("my package has not arrived", "Shipping"),
        ("the driver left the package outside", "Shipping")
    ];

    private static string[] Words(string text) =>
        text.ToLowerInvariant().Split([' ', '?', '.', ',', '!'], StringSplitOptions.RemoveEmptyEntries);

    // Training = counting which words appear under which label.
    private static Dictionary<(string Word, string Label), int> Train(int exampleCount) =>
        Examples.Take(exampleCount)
            .SelectMany(e => Words(e.Text).Distinct().Select(word => (word, e.Label)))
            .GroupBy(pair => pair)
            .ToDictionary(group => group.Key, group => group.Count());

    public static (string Label, double Confidence) Predict(string ticket, int exampleCount = 8)
    {
        var counts = Train(exampleCount);
        double Score(string label) => Words(ticket).Sum(word =>
        {
            int here = counts.GetValueOrDefault((word, label));
            int total = counts.GetValueOrDefault((word, "Billing")) + counts.GetValueOrDefault((word, "Shipping"));
            return total == 0 ? 0 : (double)here / total;   // a word seen under only one label counts most
        });

        double billing = Score("Billing"), shipping = Score("Shipping");
        if (billing + shipping == 0) return ("Unknown", 0);
        double best = Math.Max(billing, shipping);
        return (billing >= shipping ? "Billing" : "Shipping", best / (billing + shipping));
    }

    public static Task RunAsync()
    {
        Console.WriteLine("--- Learned from 8 examples ---");
        foreach (string ticket in new[]
        {
            "You charged my card twice",      // the ticket that beat the rules
            "The package never arrived",      // no rule word at all
            "Bonjour, avez-vous des tasses"   // nothing like the training data
        })
        {
            var (label, confidence) = Predict(ticket);
            Console.WriteLine($"{label,-9} {confidence,4:P0} <- {ticket}");
        }

        Console.WriteLine("--- Same ticket, fewer examples ---");
        foreach (int count in new[] { 0, 4, 8 })
        {
            var (label, confidence) = Predict("My package is late", count);
            Console.WriteLine($"{count} examples: {label} {confidence:P0}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await LearnedModel.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
--- Learned from 8 examples ---
Billing    90% <- You charged my card twice
Shipping   83% <- The package never arrived
Unknown     0% <- Bonjour, avez-vous des tasses
--- Same ticket, fewer examples ---
0 examples: Unknown 0%
4 examples: Billing 100%
8 examples: Shipping 77%
```

**Read the output.**

- "You charged my card twice" now works, although we never wrote a rule for it. The examples taught the program that *charged* and *card* point to Billing.
- The French ticket is `Unknown`. A model knows only what its training data covered.
- The last block is the most important one. With only the 4 billing examples, the model answers **Billing** with full confidence for a shipping ticket. The code did not change. Only the **data** changed. In ML, poor data gives confident wrong answers.

### Step 4 – Generative AI: the program creates new content

> **Concept.** The first two systems can only pick from labels you defined. A generative model writes something that did not exist before. It was trained on so much text that you can use it straight away by describing the task in plain language (a **prompt**).

**Create:** `Generative.cs`

```csharp
public static class Generative
{
    public static async Task RunAsync()
    {
        Console.WriteLine("--- Generative ---");
        const string ticket = "You charged my card twice";

        // Use 1: create new text.
        Console.WriteLine("Reply  : " + await Ai.AskAsync(
            $"Write a one-sentence polite reply to this customer: {ticket}"));

        // Use 2: the same model also classifies, with no training examples from us.
        foreach (string text in new[] { ticket, "I do not want a refund, just a mug" })
            Console.WriteLine("Label  : " + await Ai.AskAsync(
                $"Answer with one word, Billing, Shipping or Sales. What does this customer need? {text}") + $" <- {text}");

        // Use 3: a fact the model cannot know.
        Console.WriteLine("Fact?  : " + await Ai.AskAsync(
            "In one sentence, what did Northwind Retail charge for order ORD-1001?"));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Generative.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
--- Generative ---
Reply  : I apologize for the inconvenience. I mistakenly charged your card twice. I will correct this immediately.
Label  : Billing <- You charged my card twice
Label  : Sales <- I do not want a refund, just a mug
Fact?  : Northwind Retail charged for order ORD-1001 based on the items ordered and their respective prices, which would have resulted in a specific total cost.
```

**Read the output.**

- The reply is new text. Neither earlier system could write it.
- The same model also classifies, with no training examples from us. Check the "just a mug" line yourself: did the model understand the *meaning*, where the rules failed?
- The last line asks for a private fact the model has never seen. Notice that it did not say "I do not know". It wrote a smooth sentence with no real answer in it, and on another run or another model you may get an invented price. A confident invention is called a **hallucination**. Labs 09 and 12 show how to prevent it.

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

if (only is "all" or "1") await RuleBased.RunAsync();
if (only is "all" or "2") await LearnedModel.RunAsync();
if (only is "all" or "3") await Generative.RunAsync();
```

## 6. Expected Output

You saw each part's output in its step. Side by side:

| Input | Rules | Learned model | Generative AI |
|---|---|---|---|
| "I want a refund for my tea" | Billing | Billing | Billing, and can write the reply |
| "You charged my card twice" | **Unknown** | Billing | Billing, and can write the reply |
| French sentence | Unknown | **Unknown** | Can usually read it |
| Cost per call | None | Very small | Highest |
| Same answer every time? | Yes | Yes | Not guaranteed |
| Can invent facts? | No | No | **Yes** |

## 7. Verification

1. Part 1 prints `Unknown` for "You charged my card twice". Part 2 prints `Billing` for the same text.
2. Part 2 with 4 examples prints `Billing 100%` for a shipping ticket. Explain why in one sentence.
3. **Try it.** Add the rule `text.Contains("charged")` to `RuleBased.Route`. Now test "Is there an extra charge for express?". Is the rule still right?
4. **Try it.** Add three French examples to `LearnedModel.Examples` and run part 2 again. What changed, code or data?
5. **Choose the right tool.** Decide first, then check:

   | Problem | Best fit | Why |
   |---|---|---|
   | Add 18% tax to an invoice | Plain code | There is one exact answer |
   | Predict next month's tea sales | Machine learning | It learns a number from past data |
   | Block orders above a credit limit | Rules | The policy must be exact and explainable |
   | Draft a product description | Generative AI | It creates new text |

**Key takeaways**

- Rules are written by people. ML rules are learned from data. Generative AI creates new content.
- Use the simplest kind that solves the problem.
- Generative AI is the most flexible, and the only one of the three that can invent facts.

Next: [Lab 02 – Understanding LLMs and Transformers](02-Understanding-LLMs-And-Transformers.md)
