# Lab 04 – Exploring LLM Parameters and Model Inference

## 1. Context

**Inference** means using a trained model to produce an answer. At every step the model gives each possible next token a probability, and one token is picked. **Parameters** are the settings that control that pick, and when to stop.

| Parameter | Simple meaning | Everyday comparison |
|---|---|---|
| `temperature` | How adventurous the pick is | Always ordering your usual dish, or trying something new |
| `top_p` | Ignore unlikely options | "Only show me the popular dishes" |
| `max tokens` | The longest reply allowed | "You have 30 seconds to answer" |
| `stop` | Stop when this text appears | "Stop when you reach the full stop" |

> **Important.** Parameters do not make a model smarter. They change *how it picks*, not *what it knows*.

## 2. Goal

- See with real numbers how temperature and top-p change the probabilities.
- Run the same prompt at low and high temperature and compare.
- See a reply cut off by max tokens, and detect it in code.
- Use a stop sequence.
- Choose sensible settings for different tasks.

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
mkdir C:\LearnPath\Module05\Lab04
cd C:\LearnPath\Module05\Lab04
dotnet new console -n ModelParameters -f net10.0
cd ModelParameters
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

### Step 2 – Temperature on paper: watch the probabilities move

> **Concept.** The model gives every candidate token a raw score. Temperature divides the scores before they become percentages. A **low** temperature makes the favourite even stronger. A **high** temperature makes the candidates more equal.

**Create:** `TemperatureMath.cs`

```csharp
public static class TemperatureMath
{
    // Raw scores for the next word after "I would like a cup of ..."
    public static readonly (string Word, double Score)[] Candidates =
        [("tea", 3.0), ("coffee", 2.5), ("cocoa", 1.0), ("gravel", -2.0)];

    public static (string Word, double P)[] Probabilities(double temperature)
    {
        double[] powers = Candidates.Select(c => Math.Exp(c.Score / temperature)).ToArray();
        return Candidates.Select((c, i) => (c.Word, powers[i] / powers.Sum())).ToArray();
    }

    public static Task RunAsync()
    {
        Console.WriteLine("temperature  " + string.Join("  ", Candidates.Select(c => $"{c.Word,-7}")));
        foreach (double t in new[] { 0.2, 0.7, 1.0, 2.0 })
            Console.WriteLine($"{t,-11:0.0}  " + string.Join("  ", Probabilities(t).Select(p => $"{p.P,-7:P1}")));
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await TemperatureMath.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
temperature  tea      coffee   cocoa    gravel 
0.2          92.4%    7.6%     0.0%     0.0%   
0.7          64.6%    31.6%    3.7%     0.1%   
1.0          57.2%    34.7%    7.7%     0.4%   
2.0          44.9%    34.9%    16.5%    3.7%   
```

**Read the output.** At `0.2`, "tea" wins almost every time. At `2.0`, even "gravel" has a real chance. The order of the words never changes, only the gaps between them. (APIs treat temperature `0` as "always take the favourite".)

### Step 3 – Top-p: remove the unlikely options

> **Concept.** Top-p sorts the candidates from most to least likely and keeps adding them until their total reaches `p`. Everything after that is removed. It protects you from strange words like "gravel".

**Create:** `TopP.cs`

```csharp
public static class TopP
{
    public static Task RunAsync()
    {
        foreach (double temperature in new[] { 1.0, 2.0 })
        foreach (double p in new[] { 0.5, 0.9, 1.0 })
        {
            double total = 0;
            List<string> kept = [];
            foreach (var (word, probability) in TemperatureMath.Probabilities(temperature).OrderByDescending(x => x.P))
            {
                kept.Add(word);
                total += probability;
                if (total >= p) break;
            }
            Console.WriteLine($"temperature {temperature:0.0}, top_p {p:0.0} -> may pick from: {string.Join(", ", kept)}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await TopP.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
temperature 1.0, top_p 0.5 -> may pick from: tea
temperature 1.0, top_p 0.9 -> may pick from: tea, coffee
temperature 1.0, top_p 1.0 -> may pick from: tea, coffee, cocoa, gravel
temperature 2.0, top_p 0.5 -> may pick from: tea, coffee
temperature 2.0, top_p 0.9 -> may pick from: tea, coffee, cocoa
temperature 2.0, top_p 1.0 -> may pick from: tea, coffee, cocoa, gravel
```

**Read the output.** A small `top_p` leaves fewer words to choose from. At `1.0` nothing is removed. Providers usually advise changing **either** temperature **or** top-p, not both, because then you cannot tell which one caused the effect.

### Step 4 – Temperature on a real model

Now the same idea with a real model. Each prompt runs three times per setting.

**Create:** `TemperatureLive.cs`

```csharp
public static class TemperatureLive
{
    public static async Task RunAsync()
    {
        (string Kind, string Prompt)[] prompts =
        [
            ("Creative", "Invent a name for a new masala tea. Reply with the name only."),
            ("Factual",  "What is 12 + 7? Reply with the number only.")
        ];

        foreach (var (kind, prompt) in prompts)
        foreach (float temperature in new[] { 0f, 1.5f })
        {
            List<string> replies = [];
            for (int i = 0; i < 3; i++)
                replies.Add(await Ai.AskAsync(prompt, temperature: temperature, maxTokens: 20));
            Console.WriteLine($"{kind}, temperature {temperature:0.0}: {string.Join(" | ", replies)}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await TemperatureLive.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Creative, temperature 0.0: Masala Sunrise | Masala Sunrise | Masala Sunrise
Creative, temperature 1.5: Masala Sunset | Masariqa | Maseliça
Factual, temperature 0.0: 19 | 19 | 19
Factual, temperature 1.5: 19 | 19 | 19
```

**Read the output.**

- **Creative, 0**: the same name each time. Good for repeatable results, bad for brainstorming.
- **Creative, 1.5**: different names. This is what you want when you ask for ideas.
- **Factual**: a good answer to a factual question should not change, so high temperature only adds risk. Here `19` survived because it is overwhelmingly likely. Harder questions are less lucky. Use a low value for facts, classification and data extraction.

> Even at `0`, hosted models can differ slightly between runs. Treat `0` as "as repeatable as possible", not as a guarantee.

### Step 5 – Max tokens and stop: controlling the end

> **Concept.** `max tokens` is a hard limit, not a request to be brief. The model does not plan for it. The text is simply cut, sometimes in the middle of a sentence. The response tells you why it ended in its **finish reason**: `stop` (finished normally) or `length` (cut off).

**Create:** `Endings.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Endings
{
    private static async Task ShowAsync(string label, string prompt, int maxTokens, string? stop = null)
    {
        ChatOptions options = Ai.Options(maxTokens: maxTokens);
        if (Ai.Provider == "Groq") options.MaxOutputTokens = maxTokens;   // no thinking allowance: we want the cut
        if (stop is not null) options.StopSequences = [stop];

        ChatResponse response = await Ai.Chat.GetResponseAsync(prompt, options);
        Console.WriteLine($"[{label}] finish reason: {response.FinishReason}");
        Console.WriteLine(response.Text.Trim() + "\n");
    }

    public static async Task RunAsync()
    {
        const string prompt = "Explain how to make tea.";
        await ShowAsync("limit 15", prompt, 15);
        await ShowAsync("limit 200, asked to be brief", prompt + " Use one short sentence.", 200);

        const string list = "List the numbers 1 to 10, separated by commas.";
        await ShowAsync("no stop", list, 60);
        await ShowAsync("stop at '5'", list, 60, stop: "5");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Endings.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
[limit 15] finish reason: length
Sure, I'd be happy to guide you through the process of making tea

[limit 200, asked to be brief] finish reason: stop
To make tea, boil water, then pour it over tea leaves or tea bags according to your preference, let it steep, and then enjoy.

[no stop] finish reason: stop
1, 2, 3, 4, 5, 6, 7, 8, 9, 10

[stop at '5'] finish reason: stop
1, 2, 3, 4,
```

**Read the output.**

- `limit 15` is cut in the middle, and the finish reason is `length`. **Always check for `length`**: showing a half sentence to a customer, or parsing half a JSON object, is a common bug.
- To get a *short* answer, **ask** for one in the prompt. Use max tokens only as a safety limit on cost.
- The stop sequence ended the list early. The stop text itself is not included, and the finish reason is a normal `stop`.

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

if (only is "all" or "1") await TemperatureMath.RunAsync();
if (only is "all" or "2") await TopP.RunAsync();
if (only is "all" or "3") await TemperatureLive.RunAsync();
if (only is "all" or "4") await Endings.RunAsync();
```

## 6. Expected Output

Parts 1 and 2 are exact. Parts 3 and 4 call a model, so your wording will differ. The *pattern* should match: the same replies at temperature 0, more variety at 1.5, and `length` for the first ending.

Starting points for real work:

| Task | Temperature | Why |
|---|---|---|
| Classification, data extraction, JSON | 0 | You want the same answer every time |
| Customer support answers | 0 – 0.3 | Correct first, natural second |
| Emails and summaries | 0.3 – 0.7 | Some variety in the wording |
| Brainstorming, slogans, stories | 0.8 – 1.2 | Variety is the goal |

## 7. Verification

1. Part 1: every row adds up to about 100%, and "tea" is always the largest.
2. Part 2: "gravel" appears only when `top_p` is 1.0.
3. Part 4: the first reply ends with finish reason `length`.
4. **Try it.** Change the creative prompt in part 3 to "Invent **five** names". Does temperature 0 still give no variety?
5. **Try it.** Set max tokens to 1. What do you get, and what is the finish reason?
6. **Think.** A colleague says: "The model gave a wrong price, so lower the temperature." Will that fix it? (A lower temperature repeats the same wrong price more reliably. The model needs the correct price in its prompt. See Lab 09.)

> **Note.** Some reasoning models reject `temperature` or accept only the default. If an API returns HTTP 400, read the message and remove the unsupported setting.

**Key takeaways**

- Temperature and top-p control variety, not knowledge.
- Max tokens cuts the text. It does not make the model brief.
- Always read the finish reason.

Next: [Lab 05 – Comparing Hosted and Local Language Models](05-Comparing-Hosted-And-Local-Language-Models.md)
