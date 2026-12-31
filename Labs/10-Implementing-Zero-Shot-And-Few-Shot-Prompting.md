# Lab 10 – Implementing Zero-Shot and Few-Shot Prompting

## 1. Context

You can explain a task to a person in two ways: **describe** it, or **show** an example. The same is true for a model.

> **Concept – "shot" means "example".** The number tells you how many solved examples are in the prompt.

| Type | Examples in the prompt | Like telling a new colleague |
|---|---|---|
| **Zero-shot** | 0 | "Sort these letters by topic." |
| **One-shot** | 1 | "Sort them. Here is one I did." |
| **Few-shot** | about 2 to 8 | "Sort them. Here are five I did, including a tricky one." |

> **Concept – this is not training.** The examples do not change the model. They are only text in this one prompt. In the next call the model has forgotten them, so you send them (and pay for them) **every time**.

When do examples help? When the rule is **yours** and the model cannot guess it: your own categories, your house style, your special codes.

## 2. Goal

- Use zero-shot for a task the model already knows.
- Use one example to teach a format.
- Use several examples to teach a private rule.
- See how bad examples teach the wrong thing.
- Compare the token cost.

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
mkdir C:\LearnPath\Module05\Lab10
cd C:\LearnPath\Module05\Lab10
dotnet new console -n ZeroAndFewShot -f net10.0
cd ZeroAndFewShot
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

### Step 2 – Zero-shot: the model already knows the task

**Create:** `ZeroShot.cs`

```csharp
public static class ZeroShot
{
    public static async Task RunAsync()
    {
        foreach (string review in new[]
        {
            "The tea is delicious!",
            "The mug broke on the first day.",
            "The parcel contains one box."
        })
        {
            string label = await Ai.AskAsync(
                $"Classify the sentiment as Positive, Negative or Neutral. Reply with one word.\nReview: {review}");
            Console.WriteLine($"{label,-9} <- {review}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await ZeroShot.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Positive  <- The tea is delicious!
Negative  <- The mug broke on the first day.
Neutral   <- The parcel contains one box.
```

No example was needed. "Sentiment" is a common idea that the model met many times in training. **Always try zero-shot first.** It is the shortest and cheapest prompt.

### Step 3 – One-shot: show the format once

> **Concept.** Some formats are easier to show than to describe. One example fixes the layout, the order and the punctuation.

**Create:** `OneShot.cs`

```csharp
public static class OneShot
{
    public static async Task RunAsync()
    {
        const string task = "Turn the order sentence into our short warehouse code.";
        string[] orders = ["Asha wants three boxes of green tea.", "Please send Omar 1 blue mug."];

        foreach (string order in orders)
        {
            Console.WriteLine($"Order    : {order}");
            Console.WriteLine("Zero-shot: " + await Ai.AskAsync($"{task} Reply with the code only.\nOrder: {order}\nCode:", maxTokens: 40));
            Console.WriteLine("One-shot : " + await Ai.AskAsync($"""
                {task} Reply with the code only.

                Order: Mia needs two boxes of black tea.
                Code: MIA|2|BLACK-TEA

                Order: {order}
                Code:
                """, maxTokens: 40) + "\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await OneShot.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Order    : Asha wants three boxes of green tea.
Zero-shot: Asha3Gtea
One-shot : Asha|3|GREEN-TEA

Order    : Please send Omar 1 blue mug.
Zero-shot: OmarB1
One-shot : OMAR|1|BLUE-MUG
```

**What changed?** In zero-shot, the model cannot know what "our short warehouse code" looks like, so it invents something. One example is enough to show `NAME|NUMBER|PRODUCT`.

### Step 4 – Few-shot: teach a private rule

> **Concept.** Our support team uses its own queues with names that mean nothing to an outsider: **Amber**, **Blue** and **Green**. No model can guess the rule. Several examples let it work out the pattern.
>
> The rule (which we do **not** write in the prompt): *Amber* = something is damaged. *Blue* = question about money. *Green* = everything about delivery time.

> **Two ways to write examples.** You can write them as text in the prompt (Step 3), or as **earlier chat turns**: the ticket as a `User` message and the correct queue as an `Assistant` message. The model then believes that it has already answered this way, and continues. When we tested this lab, the small local model scored 2 of 6 with examples as text and 5 of 6 with chat turns. So try both.

**Create:** `FewShot.cs`

```csharp
using Microsoft.Extensions.AI;

public static class FewShot
{
    public static readonly (string Ticket, string Queue)[] Tests =
    [
        ("The lid of my teapot is cracked.", "Amber"),
        ("I paid twice for one mug.", "Blue"),
        ("When will my parcel come?", "Green"),
        ("The box was wet and the tea is ruined.", "Amber"),
        ("Can I get an invoice with my company name?", "Blue"),
        ("Tracking has not moved for 3 days.", "Green")
    ];

    private static readonly (string Ticket, string Queue)[] Examples =
    [
        ("My mug arrived in pieces.", "Amber"),
        ("Why was my card charged 12.50?", "Blue"),
        ("My order is two days late.", "Green"),
        ("The handle fell off.", "Amber"),
        ("I need a refund for the second payment.", "Blue"),
        ("Is my package on its way?", "Green")
    ];

    public static async Task ScoreAsync(string name, (string Ticket, string Queue)[] examples)
    {
        int correct = 0;
        Console.WriteLine($"=== {name} ===");
        foreach (var (ticket, expected) in Tests)
        {
            List<ChatMessage> messages =
                [new(ChatRole.System, "Put each support ticket in one queue: Amber, Blue or Green. Reply with the queue name only.")];
            foreach (var (question, answer) in examples)                  // each example looks like an earlier conversation
            {
                messages.Add(new(ChatRole.User, question));
                messages.Add(new(ChatRole.Assistant, answer));
            }
            messages.Add(new(ChatRole.User, ticket));                     // the real ticket comes last

            ChatResponse r = await Ai.Chat.GetResponseAsync(messages, Ai.Options(maxTokens: 10));
            string got = r.Text.Trim().Trim('.').ReplaceLineEndings(" ");
            if (got == expected) correct++;
            Console.WriteLine($"{(got == expected ? "OK   " : "WRONG")} got '{got}', expected {expected} <- {ticket}");
        }
        Console.WriteLine($"Correct: {correct} of {Tests.Length}\n");
    }

    public static async Task RunAsync()
    {
        await ScoreAsync("Zero-shot (no examples)", []);
        await ScoreAsync("Few-shot (6 examples)", Examples);
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await FewShot.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
=== Zero-shot (no examples) ===
WRONG got 'Blue', expected Amber <- The lid of my teapot is cracked.
OK    got 'Blue', expected Blue <- I paid twice for one mug.
WRONG got 'This query does not relate to any of the support', expected Green <- When will my parcel come?
WRONG got 'Blue', expected Amber <- The box was wet and the tea is ruined.
WRONG got 'This query does not relate to any of the support', expected Blue <- Can I get an invoice with my company name?
WRONG got 'Blue', expected Green <- Tracking has not moved for 3 days.
Correct: 1 of 6

=== Few-shot (6 examples) ===
OK    got 'Amber', expected Amber <- The lid of my teapot is cracked.
OK    got 'Blue', expected Blue <- I paid twice for one mug.
OK    got 'Green', expected Green <- When will my parcel come?
OK    got 'Amber', expected Amber <- The box was wet and the tea is ruined.
WRONG got 'Green', expected Blue <- Can I get an invoice with my company name?
OK    got 'Green', expected Green <- Tracking has not moved for 3 days.
Correct: 5 of 6
```

**What changed?** Without examples the queue names are meaningless, so the model guesses. With six examples it recognises the pattern for most tickets, although none of the test tickets appear in the examples. It is still not perfect, so measure your own prompts. Test tickets must always be *different* from the examples, otherwise you only test copying.

### Step 5 – Bad examples teach bad habits

> **Concept.** The model copies **everything** it sees in your examples, including mistakes and imbalance. If almost all examples have one label, the model leans towards that label.

**Create:** `BadExamples.cs`

```csharp
public static class BadExamples
{
    // The same six tickets, but every one is labelled Blue.
    private static readonly (string, string)[] Wrong =
    [
        ("My mug arrived in pieces.", "Blue"),
        ("Why was my card charged 12.50?", "Blue"),
        ("My order is two days late.", "Blue"),
        ("The handle fell off.", "Blue"),
        ("I need a refund for the second payment.", "Blue"),
        ("Is my package on its way?", "Blue")
    ];

    public static async Task RunAsync() => await FewShot.ScoreAsync("Few-shot with bad examples", Wrong);
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await BadExamples.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
=== Few-shot with bad examples ===
WRONG got 'Blue', expected Amber <- The lid of my teapot is cracked.
OK    got 'Blue', expected Blue <- I paid twice for one mug.
WRONG got 'Blue', expected Green <- When will my parcel come?
WRONG got 'Blue', expected Amber <- The box was wet and the tea is ruined.
OK    got 'Blue', expected Blue <- Can I get an invoice with my company name?
WRONG got 'Blue', expected Green <- Tracking has not moved for 3 days.
Correct: 2 of 6
```

Compare with part 3. The number of examples is the same, but the model now answers `Blue` for everything, and is right only when Blue happens to be correct. It copied the habit perfectly. Good examples are **correct**, **balanced** across the labels, and include a **difficult case**.

### Step 6 – What do examples cost?

**Create:** `Cost.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Cost
{
    public static async Task RunAsync()
    {
        const string example = "Ticket: My mug arrived in pieces.\nQueue: Amber\n\n";
        foreach (int count in new[] { 0, 1, 6, 30 })
        {
            string prompt = "Put the ticket in one queue: Amber, Blue or Green. Reply with the queue name only.\n\n"
                + string.Concat(Enumerable.Repeat(example, count)) + "Ticket: When will my parcel come?\nQueue:";
            ChatResponse r = await Ai.Chat.GetResponseAsync(prompt, Ai.Options(maxTokens: 10));
            Console.WriteLine($"{count,2} examples: {r.Usage?.InputTokenCount,4} input tokens per call");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await Cost.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
 0 examples:   59 input tokens per call
 1 examples:   71 input tokens per call
 6 examples:  131 input tokens per call
30 examples:  419 input tokens per call
```

You pay for the examples in every call. Start with 3 to 6 good ones and add more only if your test score improves.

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

if (only is "all" or "1") await ZeroShot.RunAsync();
if (only is "all" or "2") await OneShot.RunAsync();
if (only is "all" or "3") await FewShot.RunAsync();
if (only is "all" or "4") await BadExamples.RunAsync();
if (only is "all" or "5") await Cost.RunAsync();
```

## 6. Expected Output

Exact answers depend on the model. The pattern should hold: zero-shot works for sentiment and fails for the private queues, few-shot is clearly better there, and wrong examples lower the score.

| Situation | Use |
|---|---|
| Common task: sentiment, translation, summary | Zero-shot |
| You need an exact layout | One-shot |
| Your own categories, codes or style | Few-shot |
| Many hundreds of labelled examples | Consider a trained classifier (Lab 01, part 2) |

## 7. Verification

1. Part 3: few-shot has a higher score than zero-shot.
2. Part 4: the score is lower than in part 3. Which tickets are wrong now, and why?
3. **Try it.** Remove examples from part 3 one at a time. How many do you need to keep the score?
4. **Try it.** *Describe* the rule instead of showing it: "Amber = damaged, Blue = money, Green = delivery time." Use no examples. Compare the score and the length of the prompt. (A clear rule is often as good as examples, and shorter.)
5. **Think.** Your examples contain real customer names and addresses. What is the problem? (That data goes to the provider in every call. Use invented examples.)

**Key takeaways**

- Shots are examples inside the prompt. They do not train the model.
- Try zero-shot first, one-shot for format, and few-shot for private rules.
- The quality and balance of the examples matter more than their number.
- Measure with test inputs that are not in the examples.

Next: [Lab 11 – Implementing Structured JSON Responses](11-Implementing-Structured-JSON-Responses.md)
