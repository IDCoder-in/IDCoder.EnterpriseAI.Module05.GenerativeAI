# Lab 03 – Understanding Tokens, Tokenization and Context Windows

## 1. Context

A model does not read letters or words. It reads **tokens**: small pieces of text, each with a number.

```text
"I love masala tea"  ─▶  [I] [ love] [ mas] [ala] [ tea]  ─▶  numbers  ─▶  model
```

> **Concept – LEGO analogy.** Common words are ready-made blocks (one token). Rare words are built from several smaller blocks. The model has a fixed box of about 200,000 blocks and can build any text from them.

Tokens matter for three practical reasons:

1. **Money**: hosted providers charge per token, not per word.
2. **Limits**: each model has a **context window**, the most tokens it can handle in one call. Your prompt *and* the reply must fit together.
3. **Speed**: more tokens take longer.

You will use a **real** tokenizer (`o200k_base`, used by OpenAI's GPT-4o and GPT-4.1 model families), so these are real counts.

## 2. Goal

- Split real text into tokens and see the pieces.
- Compare the token cost of different kinds of text.
- Check whether a request fits a context window *before* sending it.
- Compare three ways to handle text that is too long.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab03
cd C:\LearnPath\Module05\Lab03
dotnet new console -n TokensAndWindows -f net10.0
cd TokensAndWindows
dotnet add package Microsoft.ML.Tokenizers.Data.O200kBase --version 2.0.0
dotnet add package Microsoft.Bcl.Memory --version 10.0.4
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

The first package contains the token list, so nothing is downloaded when you run the lab. The second one replaces an older dependency that has a known security warning (`NU1903`).

### Step 2 – See the tokens

> **Concept.** **Tokenization** means cutting text into tokens. A useful estimate for English is *1 token ≈ 4 characters ≈ ¾ of a word*. It is only an estimate, as you will see.

**Create:** `SeeTokens.cs`

```csharp
using Microsoft.ML.Tokenizers;

public static class SeeTokens
{
    public static readonly Tokenizer Tokenizer = TiktokenTokenizer.CreateForEncoding("o200k_base");

    public static Task RunAsync()
    {
        foreach (string text in new[] { "I love masala tea", "tea", "SKU-TEA-00417", "unbelievable" })
        {
            var tokens = Tokenizer.EncodeToTokens(text, out _);
            Console.WriteLine($"\"{text}\" = {tokens.Count} token(s)");
            Console.WriteLine("  pieces: " + string.Join(" ", tokens.Select(t => $"[{t.Value.Replace('Ġ', ' ')}]")));
            Console.WriteLine("  ids   : " + string.Join(" ", tokens.Select(t => t.Id)));
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await SeeTokens.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
"I love masala tea" = 5 token(s)
  pieces: [I] [ love] [ mas] [ala] [ tea]
  ids   : 40 3047 2948 2528 17966
"tea" = 1 token(s)
  pieces: [tea]
  ids   : 55857
"SKU-TEA-00417" = 7 token(s)
  pieces: [SKU] [-] [TE] [A] [-] [004] [17]
  ids   : 72089 12 5075 32 12 16680 1422
"unbelievable" = 3 token(s)
  pieces: [un] [bel] [ievable]
  ids   : 373 9880 45794
```

**Read the output.** Common words are one token each, and the space belongs to the token (`[ love]`). The product code is broken into several pieces because it is not a normal word. The model receives only the **ids**.

This explains a famous weakness: models are poor at counting letters in a word, because they never see the letters.

### Step 3 – The same meaning can cost very different amounts

**Create:** `CompareCost.cs`

```csharp
public static class CompareCost
{
    public static Task RunAsync()
    {
        (string Kind, string Text)[] samples =
        [
            ("English", "Your order has been delivered to the front door."),
            ("Hindi",   "आपका ऑर्डर सामने के दरवाज़े पर पहुँचा दिया गया है।"),
            ("Codes",   "ORD-1001,ORD-1002,SKU-TEA-00417,SKU-MUG-00932"),
            ("JSON",    "{\"orderId\":\"ORD-1001\",\"status\":\"delivered\"}"),
            ("Emoji",   "📦✅🚪"),
            ("Empty",   "")
        ];

        Console.WriteLine($"{"kind",-8} {"chars",5} {"words",5} {"tokens",6}  chars/token");
        foreach (var (kind, text) in samples)
        {
            int words = text.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length;
            int tokens = SeeTokens.Tokenizer.CountTokens(text);
            string ratio = tokens == 0 ? "-" : ((double)text.Length / tokens).ToString("0.0");
            Console.WriteLine($"{kind,-8} {text.Length,5} {words,5} {tokens,6}  {ratio}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await CompareCost.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
kind     chars words tokens  chars/token
English     48     9     10  4.8
Hindi       50    10     18  2.8
Codes       45     1     24  1.9
JSON        43     1     14  3.1
Emoji        5     1      5  1.0
Empty        0     0      0  -
```

**Read the output.** Look at the last column. Plain English packs the most characters into each token. Codes, JSON and other languages pack fewer, so they cost more for the same length. Counting *words* would badly underestimate the "Codes" line: it is one "word" but many tokens.

### Step 4 – Check the context window before you call

> **Concept.** The **context window** is the model's desk. The instructions, the history, the documents **and the answer** must all fit on the desk together. If you fill the desk with documents, there is no room to write the answer.

```text
|<------------------ context window ------------------>|
| system | history | document | question | room for reply |
```

**Create:** `FitsWindow.cs`

```csharp
public static class FitsWindow
{
    public static string Check(int promptTokens, int replyTokens, int window)
    {
        int needed = promptTokens + replyTokens;
        return needed <= window
            ? $"FITS     {promptTokens} + {replyTokens} = {needed} of {window}, {window - needed} left"
            : $"TOO BIG  {promptTokens} + {replyTokens} = {needed} of {window}, over by {needed - window}";
    }

    public static Task RunAsync()
    {
        string note = "Order ORD-1001 left the warehouse on Monday. ";
        string manual = string.Concat(Enumerable.Repeat(note, 400));
        int small = SeeTokens.Tokenizer.CountTokens(note);
        int large = SeeTokens.Tokenizer.CountTokens(manual);

        Console.WriteLine("short note, small window : " + Check(small, 500, 4_096));
        Console.WriteLine("long text, small window  : " + Check(large, 500, 4_096));
        Console.WriteLine("long text, large window  : " + Check(large, 500, 128_000));
        Console.WriteLine("prompt alone would fit   : " + Check(3_900, 0, 4_096));
        Console.WriteLine("...but not with a reply  : " + Check(3_900, 500, 4_096));
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await FitsWindow.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
short note, small window : FITS     12 + 500 = 512 of 4096, 3584 left
long text, small window  : TOO BIG  4401 + 500 = 4901 of 4096, over by 805
long text, large window  : FITS     4401 + 500 = 4901 of 128000, 123099 left
prompt alone would fit   : FITS     3900 + 0 = 3900 of 4096, 196 left
...but not with a reply  : TOO BIG  3900 + 500 = 4400 of 4096, over by 304
```

**Read the output.** The last two lines show the most common mistake: the prompt fits, so the developer thinks everything is fine, but no space was reserved for the reply.

### Step 5 – What to do when the text is too long

> **Concept.** Something must be left out. *What* you leave out decides whether the answer is right.

Here the important sentence is in the **last** message. Each strategy has only 25 tokens to work with.

**Create:** `TooLong.cs`

```csharp
public static class TooLong
{
    private static readonly string[] Chat =
    [
        "Customer: Hello, I ordered two boxes of masala tea last week.",
        "Agent: Thank you. Let me look at your order.",
        "Customer: The weather is lovely today, by the way.",
        "Customer: Please CANCEL order ORD-1001."
    ];

    private static int Count(string text) => SeeTokens.Tokenizer.CountTokens(text);

    // Strategy 1: keep the beginning, cut the rest.
    private static string KeepStart(int budget)
    {
        string all = string.Join("\n", Chat);
        return all[..SeeTokens.Tokenizer.GetIndexByTokenCount(all, budget, out _, out _)];
    }

    // Strategy 2: keep whole messages, newest first.
    private static string KeepNewest(int budget)
    {
        List<string> kept = [];
        foreach (string message in Chat.Reverse())
        {
            if (Count(string.Join("\n", kept.Prepend(message))) > budget) break;
            kept.Insert(0, message);
        }
        return string.Join("\n", kept);
    }

    // Strategy 3: replace old messages with a short summary, keep the newest message in full.
    private static string SummaryPlusNewest() => "Summary: customer ordered 2 boxes of tea.\n" + Chat[^1];

    public static Task RunAsync()
    {
        const int budget = 25;
        Console.WriteLine($"Full chat: {Count(string.Join("\n", Chat))} tokens, budget: {budget}\n");
        foreach (var (name, text) in new[]
        {
            ("Keep the start", KeepStart(budget)),
            ("Keep the newest messages", KeepNewest(budget)),
            ("Summary + newest", SummaryPlusNewest())
        })
        {
            Console.WriteLine($"=== {name} ({Count(text)} tokens) ===\n{text}");
            Console.WriteLine($"cancel request kept: {text.Contains("CANCEL")}, tea order kept: {text.Contains("tea")}\n");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await TooLong.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Full chat: 49 tokens, budget: 25

=== Keep the start (25 tokens) ===
Customer: Hello, I ordered two boxes of masala tea last week.
Agent: Thank you. Let me look at your
cancel request kept: False, tea order kept: True

=== Keep the newest messages (22 tokens) ===
Customer: The weather is lovely today, by the way.
Customer: Please CANCEL order ORD-1001.
cancel request kept: True, tea order kept: False

=== Summary + newest (20 tokens) ===
Summary: customer ordered 2 boxes of tea.
Customer: Please CANCEL order ORD-1001.
cancel request kept: True, tea order kept: True
```

**Read the output.**

| Strategy | Keeps the request? | Keeps the background? | Use it for |
|---|---|---|---|
| Keep the start | **No**: the cancel request is lost | Yes | Documents whose key facts come first |
| Keep the newest | Yes | No | Chat |
| Summary + newest | Yes | Yes, shortened | Long chats. It costs an extra model call to write the summary |

A fourth option is to *search* for the relevant pieces and send only those. That is **RAG** (Module 09).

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

if (only is "all" or "1") await SeeTokens.RunAsync();
if (only is "all" or "2") await CompareCost.RunAsync();
if (only is "all" or "3") await FitsWindow.RunAsync();
if (only is "all" or "4") await TooLong.RunAsync();
```

## 6. Expected Output

The outputs above are exact, because no model is called. If your numbers differ, check that you installed the same tokenizer package version.

## 7. Verification

1. Part 1: "tea" is one token, and `SKU-TEA-00417` is several.
2. Part 3: `3900 + 500` does not fit in 4,096, although 3,900 alone does.
3. Part 4: "Keep the start" loses the cancel request.
4. **Try it.** Add your own name and a sentence in your own language to part 2. Which has the lowest chars/token?
5. **Try it.** Change `budget` to 60 in part 4. Which strategies change?
6. **Think.** A 10-page manual is sent with every question, 1,000 times a day. Which two of the three reasons in the Context section does this hurt most?

> **Note.** Every model family has its own tokenizer. Llama or Qwen counts differ from these, so count with the tokenizer of the model you use, or read the usage numbers that the API returns (Module 06, Lab 15).

**Key takeaways**

- Models read tokens, not words. Cost, limits and speed are all measured in tokens.
- The prompt and the reply share one context window. Always reserve room for the reply.
- When text is too long, choose *what* to drop. Do not let it happen by accident.

Next: [Lab 04 – Exploring LLM Parameters and Model Inference](04-Exploring-LLM-Parameters-And-Model-Inference.md)
