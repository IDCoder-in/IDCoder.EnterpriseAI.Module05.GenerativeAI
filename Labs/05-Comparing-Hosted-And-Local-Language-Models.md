# Lab 05 – Comparing Hosted and Local Language Models

## 1. Context

A model is a very large file of numbers. Somebody's computer has to load it and do the calculations. The question in this lab is: **whose computer?**

- **Hosted**: the provider's computer (Groq, OpenAI, Azure). You send text over the internet and pay per token.
- **Local**: your own computer, for example with Ollama. The text never leaves your machine.

> **Concept – restaurant or home cooking.** A hosted model is a restaurant: skilled chefs, a big menu, no washing up, and you pay for each meal. A local model is home cooking: private, no bill per meal, but you are limited by your own kitchen.

| | Hosted | Local |
|---|---|---|
| Where the text goes | To the provider | Stays on your machine |
| Cost | Per token | Hardware and electricity |
| Model size | Very large models available | Limited by your memory |
| Works offline | No | Yes |
| Who fixes outages | The provider | You |

> **Concept – parameters and "3b".** The "3b" in `qwen2.5:3b` means about 3 billion learned numbers. More numbers usually means better answers, but also more memory and slower replies. As a rough guide, a compressed local model needs about 0.6–0.8 GB of memory per billion.

## 2. Goal

- Ask a small and a larger model the same questions, and compare quality and speed.
- Add a hosted model to the comparison if you have a key.
- See that both kinds are called with the same C# code.
- Choose hosted or local from requirements, not from habit.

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

This lab also compares a smaller local model:

```powershell
docker exec learnpath-ollama ollama pull llama3.2:1b
```

A Groq or OpenAI key is optional. Without one, you compare two local models of different sizes, and you still learn how to compare models.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab05
cd C:\LearnPath\Module05\Lab05
dotnet new console -n HostedVsLocal -f net10.0
cd HostedVsLocal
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

### Step 2 – One list of models, one way to call them

> **Concept.** Groq, OpenAI and Ollama all accept the same request format. So a "model" in our code is only three values: an **address**, a **key** and a **model name**.

**Create:** `Models.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public sealed record ModelInfo(string Name, string Place, IChatClient Client);

public static class Models
{
    public static List<ModelInfo> Available()
    {
        List<ModelInfo> models =
        [
            Create("llama3.2:1b", "local", "http://localhost:11434/v1", "ollama"),
            Create("qwen2.5:3b", "local", "http://localhost:11434/v1", "ollama")
        ];

        string? groq = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        if (!string.IsNullOrWhiteSpace(groq))
            models.Add(Create("openai/gpt-oss-20b", "hosted", "https://api.groq.com/openai/v1", groq));

        string? openAi = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAi))
            models.Add(Create("gpt-4.1-mini", "hosted", "https://api.openai.com/v1", openAi));

        return models;
    }

    private static ModelInfo Create(string name, string place, string address, string key)
    {
        OpenAIClientOptions options = new() { Endpoint = new Uri(address), NetworkTimeout = TimeSpan.FromMinutes(3) };
        return new(name, place, new OpenAIClient(new ApiKeyCredential(key), options).GetChatClient(name).AsIChatClient());
    }

    public static Task RunAsync()
    {
        foreach (ModelInfo m in Available()) Console.WriteLine($"{m.Place,-7} {m.Name}");
        if (Available().All(m => m.Place == "local")) Console.WriteLine("hosted  (skipped: no GROQ_API_KEY or OPENAI_API_KEY)");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Models.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
local   llama3.2:1b
local   qwen2.5:3b
hosted  (skipped: no GROQ_API_KEY or OPENAI_API_KEY)
```

The only difference between hosted and local in this file is the address and the key. Ollama ignores the key, so `"ollama"` is a placeholder and not a secret.

### Step 3 – Compare quality with questions that have a known answer

> **Concept.** "This model feels better" is not a comparison. Use questions where you **know** the right answer, keep the prompt the same, and set temperature to 0. A list of such questions is called an **evaluation set**.

**Create:** `Quality.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Quality
{
    private static readonly (string Skill, string Prompt, string Expected)[] Tests =
    [
        ("Follow format", "Reply with the single word READY and nothing else.", "READY"),
        ("Classify", "Classify the ticket as OrderStatus, Product or Other. Reply with the label only.\nTicket: Do you sell green mugs?", "Product"),
        ("Use facts", "Facts: tea costs 12.50, a mug costs 7.08.\nWhat does a mug cost? Reply with the number only.", "7.08"),
        ("Calculate", "Tea costs 12.50 and a mug costs 7.08. What do 2 teas and 1 mug cost? Reply with the number only.", "32.08")
    ];

    public static async Task RunAsync()
    {
        foreach (ModelInfo model in Models.Available())
        {
            int passed = 0;
            Console.WriteLine($"=== {model.Name} ({model.Place}) ===");
            foreach (var (skill, prompt, expected) in Tests)
            {
                ChatResponse r = await model.Client.GetResponseAsync(prompt,
                    new ChatOptions { Temperature = 0, MaxOutputTokens = model.Place == "hosted" ? 1000 : 60 });
                string answer = r.Text.Trim().ReplaceLineEndings(" ");
                bool ok = answer.TrimEnd('.') == expected;
                if (ok) passed++;
                Console.WriteLine($"{(ok ? "PASS" : "FAIL")} {skill,-13} expected {expected,-8} got: {answer}");
            }
            Console.WriteLine($"Score {passed}/{Tests.Length}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Quality.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
=== llama3.2:1b (local) ===
FAIL Follow format expected READY    got: No
FAIL Classify      expected Product  got: OrderStatus
FAIL Use facts     expected 7.08     got: $7.08
FAIL Calculate     expected 32.08    got: 15.58
Score 0/4

=== qwen2.5:3b (local) ===
PASS Follow format expected READY    got: READY
PASS Classify      expected Product  got: Product
PASS Use facts     expected 7.08     got: 7.08
FAIL Calculate     expected 32.08    got: 25.06
Score 3/4
```

**Read the output.** Compare the scores line by line, not only the totals. In our run the small model even failed "Use facts" only because it wrote `$7.08` instead of `7.08`. That matters when a program reads the answer. Both models failed the calculation. If your task is only classification, a small model may be all you need. Four questions are enough to learn the method; a real decision needs many more, taken from your own data.

> Never let a language model do your arithmetic. Calculate in C# and let the model explain the result (Module 07, Lab 09).

### Step 4 – Compare speed

> **Concept.** Two numbers matter. **Total time** is how long the user waits. **Tokens per second** is how fast text is produced. The first call to a local model is slower because the model must be loaded into memory (a **cold start**).

**Create:** `Speed.cs`

```csharp
using System.Diagnostics;
using Microsoft.Extensions.AI;

public static class Speed
{
    public static async Task RunAsync()
    {
        foreach (ModelInfo model in Models.Available())
        {
            foreach (string attempt in new[] { "first call", "second call" })
            {
                Stopwatch watch = Stopwatch.StartNew();
                ChatResponse r = await model.Client.GetResponseAsync(
                    "Describe masala tea in two sentences.",
                    new ChatOptions { Temperature = 0, MaxOutputTokens = model.Place == "hosted" ? 1000 : 60 });
                double seconds = watch.Elapsed.TotalSeconds;
                long tokens = r.Usage?.OutputTokenCount ?? 0;
                Console.WriteLine($"{model.Name,-20} {attempt,-11} {seconds,5:0.0} s  {tokens,3} tokens  {tokens / seconds,5:0.0} tokens/s");
            }
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Speed.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
llama3.2:1b          first call    5.6 s   60 tokens   10.8 tokens/s
llama3.2:1b          second call   4.9 s   60 tokens   12.4 tokens/s
qwen2.5:3b           first call   11.5 s   56 tokens    4.9 tokens/s
qwen2.5:3b           second call  11.0 s   52 tokens    4.7 tokens/s
```

These numbers come from a laptop **without a GPU**. Yours will differ. Compare the two models first: the smaller one writes more than twice as fast. Then compare the first and second call. Here both models were already in memory, so the difference is small. Run `docker restart learnpath-ollama` and then part 3 again to see a real cold start.

### Step 5 – Decide from requirements

> **Concept.** Start with the rules you cannot break (privacy, offline use), then look at quality, then cost.

**Create:** `Chooser.cs`

```csharp
public static class Chooser
{
    private static string Choose(bool dataMustStayInside, bool worksOffline, bool needsTopQuality) =>
        (dataMustStayInside || worksOffline, needsTopQuality) switch
        {
            (true, true)  => "LOCAL, with a larger model and a strong GPU. Test the quality first",
            (true, false) => "LOCAL",
            (false, true) => "HOSTED",
            _             => "EITHER. Start hosted for a quick start, and compare the cost later"
        };

    public static Task RunAsync()
    {
        Console.WriteLine("Hospital notes that may not leave the building : " + Choose(true, false, true));
        Console.WriteLine("Warehouse scanner without internet             : " + Choose(false, true, false));
        Console.WriteLine("Legal contract review, cloud allowed           : " + Choose(false, false, true));
        Console.WriteLine("Sorting support tickets                        : " + Choose(false, false, false));
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Chooser.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Hospital notes that may not leave the building : LOCAL, with a larger model and a strong GPU. Test the quality first
Warehouse scanner without internet             : LOCAL
Legal contract review, cloud allowed           : HOSTED
Sorting support tickets                        : EITHER. Start hosted for a quick start, and compare the cost later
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

if (only is "all" or "1") await Models.RunAsync();
if (only is "all" or "2") await Quality.RunAsync();
if (only is "all" or "3") await Speed.RunAsync();
if (only is "all" or "4") await Chooser.RunAsync();
```

## 6. Expected Output

Wording, scores and times depend on your models and hardware. These patterns should hold:

- The larger model scores the same or better than the smaller one, and is slower.
- After a restart, the first call to a local model is clearly slower than the second.
- With a hosted key, two or more extra rows appear, and no code changes.

## 7. Verification

1. Part 1 lists two local models, plus a hosted one if you set a key.
2. In part 2, find a question where the two models differ. Which one would you use for that task?
3. **Try it.** Add your own test to `Tests` with a clear expected answer.
4. **Try it.** Turn off Wi-Fi and run part 2. Which models still work?
5. **Think.** A free local model needs a server that costs 300 per month. A hosted model costs 0.001 per request. At how many requests per month do they cost the same? (300 / 0.001 = 300,000.)

**Common mistakes**

| Mistake | Better |
|---|---|
| Comparing models with different prompts or temperatures | Change one thing at a time |
| Judging a local model by its first call | Warm it up, then measure |
| Choosing the biggest model "to be safe" | Choose the smallest model that passes *your* tests |

**Key takeaways**

- Hosted or local is a decision about privacy, quality, cost and operations.
- The C# code is the same. Only the address, key and model name change.
- Compare with known answers, not with feelings.

Next: [Lab 06 – Connecting to OpenAI and Groq Models](06-Connecting-To-OpenAI-Models.md)
