# Lab 13 – Generating Embeddings

## 1. Context

How can a computer know that *"cheap flights"* and *"low-cost air tickets"* mean the same? The two texts have no word in common.

An **embedding** is a list of numbers that describes the **meaning** of a text. Texts with a similar meaning get similar numbers.

> **Concept – a map of meaning.** On a city map, two numbers (latitude and longitude) give a position, and nearby places have similar numbers. An embedding is a position on a *map of meaning*. It needs hundreds of numbers instead of two, but the idea is the same: **close together = similar meaning**.

```text
"hot masala tea"  ─▶ embedding model ─▶ [0.021, -0.113, 0.084, ... 768 numbers]
```

> **Concept – embedding model or chat model.** A chat model produces **text**. An embedding model produces **numbers** and cannot chat. It is much smaller, faster and cheaper.

To compare two embeddings we use **cosine similarity**: the angle between two arrows. `1.0` means the same direction. The lower the value, the less related the texts are.

## 2. Goal

- Look at a real embedding.
- Find texts by meaning where a word search fails.
- Build a small semantic search.
- Learn what embeddings are bad at.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal
- **One** AI provider: local Ollama (free, used for the outputs in this lab), or an OpenAI API key. Groq has no embedding model in this LearnPath

Local setup with Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull nomic-embed-text
```

To use a hosted provider instead, set its key in the terminal. Never write a key in a source file.

```powershell
$env:OPENAI_API_KEY = "<your-openai-key>"
```

This lab stands alone. You do not need code from any other lab.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab13
cd C:\LearnPath\Module05\Lab13
dotnet new console -n Embeddings -f net10.0
cd Embeddings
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

**Create:** `Embed.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Embed
{
    public static IEmbeddingGenerator<string, Embedding<float>> Generator { get; } = Create();

    public static async Task<float[]> TextAsync(string text) =>
        (await Generator.GenerateAsync(text)).Vector.ToArray();

    // 1.0 = same direction (same meaning), near 0 = unrelated.
    public static double Cosine(float[] a, float[] b)
    {
        double dot = 0, lengthA = 0, lengthB = 0;
        for (int i = 0; i < a.Length; i++)
        {
            dot += a[i] * b[i];
            lengthA += a[i] * a[i];
            lengthB += b[i] * b[i];
        }
        return dot / (Math.Sqrt(lengthA) * Math.Sqrt(lengthB));
    }

    private static IEmbeddingGenerator<string, Embedding<float>> Create()
    {
        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
            return new OpenAIClient(openAiKey)
                .GetEmbeddingClient("text-embedding-3-small").AsIEmbeddingGenerator();

        OpenAIClientOptions local = new() { Endpoint = new Uri("http://localhost:11434/v1") };
        return new OpenAIClient(new ApiKeyCredential("ollama"), local)
            .GetEmbeddingClient("nomic-embed-text").AsIEmbeddingGenerator();
    }
}
```

`Embed.cs` is plumbing. It picks an embedding provider (OpenAI, otherwise local Ollama) and offers `Embed.TextAsync(text)` and `Embed.Cosine(a, b)`.

### Step 2 – What does an embedding look like?

**Create:** `LookInside.cs`

```csharp
public static class LookInside
{
    public static async Task RunAsync()
    {
        foreach (string text in new[] { "tea", "Hot masala tea, served with milk, ginger and cardamom." })
        {
            float[] numbers = await Embed.TextAsync(text);
            Console.WriteLine($"\"{text}\"\n  {numbers.Length} numbers: [{string.Join(", ", numbers.Take(5).Select(n => n.ToString("0.000")))}, ...]");
        }

        float[] first = await Embed.TextAsync("tea");
        float[] again = await Embed.TextAsync("tea");
        Console.WriteLine($"Same text twice: similarity {Embed.Cosine(first, again):0.000}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await LookInside.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
"tea"
  768 numbers: [-0.007, 0.081, -0.181, 0.000, 0.006, ...]
"Hot masala tea, served with milk, ginger and cardamom."
  768 numbers: [0.035, 0.071, -0.166, 0.023, -0.004, ...]
Same text twice: similarity 1.000
```

**Read the output.** One word and a full sentence both produce the same *number* of values. A single value has no readable meaning. Only the comparison between two embeddings is useful. The same text always lands at the same place.

### Step 3 – Word search or meaning search

> **Concept.** A **keyword search** looks for the same letters. A **semantic search** compares meaning.

**Create:** `WordsOrMeaning.cs`

```csharp
public static class WordsOrMeaning
{
    private static int SharedWords(string a, string b) =>
        a.ToLowerInvariant().Split(' ').Intersect(b.ToLowerInvariant().Split(' ')).Count();

    public static async Task RunAsync()
    {
        (string A, string B)[] pairs =
        [
            ("cheap flights", "low-cost air tickets"),            // same meaning, no shared word
            ("my parcel is late", "the delivery has not arrived"),// same meaning, no shared word
            ("river bank", "savings bank"),                       // shared word, other meaning
            ("cheap flights", "ceramic coffee mug")               // unrelated
        ];
        Console.WriteLine("shared words  similarity");
        foreach (var (a, b) in pairs)
            Console.WriteLine($"{SharedWords(a, b),12}  {Embed.Cosine(await Embed.TextAsync(a), await Embed.TextAsync(b)),10:0.000}  {a} / {b}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await WordsOrMeaning.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
shared words  similarity
           0       0.751  cheap flights / low-cost air tickets
           0       0.695  my parcel is late / the delivery has not arrived
           1       0.552  river bank / savings bank
           0       0.250  cheap flights / ceramic coffee mug
```

**Read the output.** The first two pairs share **no** word, so a keyword search finds nothing, yet they have the highest scores. The third pair shares the word *bank*, but a river bank and a savings bank are different things, and the score is lower.

> **Do not read the score as a percentage.** Many models give even unrelated texts a score of 0.4 or 0.5. A score is useful only **compared with other scores from the same model**.

### Step 4 – Semantic search in a few lines

> **Concept.** Semantic search has two phases. **Once**: create and store an embedding for every document. **For each question**: embed the question, compare it with all stored embeddings, and return the closest.

**Create:** `SemanticSearch.cs`

```csharp
public static class SemanticSearch
{
    private static readonly string[] HelpPages =
    [
        "You can send products back within 14 days and get your money back.",
        "Parcels usually arrive in 3 to 5 working days.",
        "Store tea in a dry, dark place.",
        "Pay by card, bank transfer or invoice."
    ];

    public static async Task RunAsync()
    {
        // Phase 1: once.
        List<(string Text, float[] Vector)> index = [];
        foreach (string page in HelpPages) index.Add((page, await Embed.TextAsync(page)));

        // Phase 2: for every question.
        foreach (string question in new[]
        {
            "I want a refund",
            "How long does shipping take?",
            "Where should I keep my tea leaves?",
            "Who won the football match?"
        })
        {
            float[] q = await Embed.TextAsync(question);
            var ranked = index.Select(p => (p.Text, Score: Embed.Cosine(q, p.Vector))).OrderByDescending(p => p.Score).ToList();
            Console.WriteLine($"Q: {question}");
            Console.WriteLine($"   1. {ranked[0].Score:0.000} {ranked[0].Text}");
            Console.WriteLine($"   2. {ranked[1].Score:0.000} {ranked[1].Text}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await SemanticSearch.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Q: I want a refund
   1. 0.599 You can send products back within 14 days and get your money back.
   2. 0.452 Pay by card, bank transfer or invoice.
Q: How long does shipping take?
   1. 0.712 Parcels usually arrive in 3 to 5 working days.
   2. 0.547 You can send products back within 14 days and get your money back.
Q: Where should I keep my tea leaves?
   1. 0.750 Store tea in a dry, dark place.
   2. 0.356 Pay by card, bank transfer or invoice.
Q: Who won the football match?
   1. 0.410 Pay by card, bank transfer or invoice.
   2. 0.328 Store tea in a dry, dark place.
```

**Read the output.** "I want a refund" finds the returns page, although the page does not contain the word *refund*. Now look at the football question: the search **still returns a page**, because something is always the closest. Its score (0.410 in our run) is lower than the best score of each real question. Real systems need a minimum score, or another check, to say "nothing found". This search is the "R" in RAG (Module 09).

### Step 5 – What embeddings are bad at

**Create:** `Limits.cs`

```csharp
public static class Limits
{
    public static async Task RunAsync()
    {
        (string Label, string A, string B)[] pairs =
        [
            ("opposite", "The tea is hot.", "The tea is not hot."),
            ("different number", "Order ORD-1001 costs 10.", "Order ORD-1002 costs 90."),
            ("unrelated", "The tea is hot.", "Our office is closed on Sunday.")
        ];
        foreach (var (label, a, b) in pairs)
            Console.WriteLine($"{label,-17} {Embed.Cosine(await Embed.TextAsync(a), await Embed.TextAsync(b)):0.000}  {a} / {b}");

        // Embeddings from two different models live on two different maps.
        float[] ours = await Embed.TextAsync("tea");
        float[] fromAnotherModel = new float[1024];
        Console.WriteLine(ours.Length == fromAnotherModel.Length
            ? "Same length, but still not comparable if the models differ"
            : $"Cannot compare {ours.Length} numbers with {fromAnotherModel.Length} numbers");

        string empty = "   ";
        Console.WriteLine(string.IsNullOrWhiteSpace(empty) ? "Empty text: skipped, it has no meaning to describe" : "");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Limits.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
opposite          0.928  The tea is hot. / The tea is not hot.
different number  0.881  Order ORD-1001 costs 10. / Order ORD-1002 costs 90.
unrelated         0.349  The tea is hot. / Our office is closed on Sunday.
Cannot compare 768 numbers with 1024 numbers
Empty text: skipped, it has no meaning to describe
```

**Read the output.**

- **Opposites score high.** Both sentences are *about* hot tea. Embeddings measure the **topic**, not whether a statement is true.
- **Numbers and codes score high.** Two different orders look almost the same. To find `ORD-1001`, use a normal database query.
- **Never mix models.** If you change the embedding model, you must create all stored embeddings again.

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

if (only is "all" or "1") await LookInside.RunAsync();
if (only is "all" or "2") await WordsOrMeaning.RunAsync();
if (only is "all" or "3") await SemanticSearch.RunAsync();
if (only is "all" or "4") await Limits.RunAsync();
```

## 6. Expected Output

Scores depend on the embedding model. `nomic-embed-text` returns 768 numbers, and OpenAI `text-embedding-3-small` returns 1,536. Compare the *order* of the scores with the outputs above, not the exact values.

| Use embeddings for | Use something else for |
|---|---|
| Search by meaning | Exact codes and numbers: database query |
| Finding similar or duplicate tickets | Checking whether a statement is true |
| Grouping texts by topic | Generating text: chat model |

## 7. Verification

1. Part 1: both texts give the same number of values, and the same text twice scores `1.000`.
2. Part 2: "cheap flights" is closer to "low-cost air tickets" than to "ceramic coffee mug".
3. Part 4: the opposite sentences score higher than the unrelated ones.
4. **Try it.** Add a help page about gift cards and ask "Can I buy a present?".
5. **Try it.** Ask a part 3 question in another language. Does the search still work with your model?
6. **Think.** You have 10,000 documents and one new question. How many embeddings must be created now? (One.)

**Key takeaways**

- An embedding is a position on a map of meaning.
- Compare embeddings with cosine similarity, and only within one model.
- They find similar topics. They do not understand "not", exact numbers or truth.

Next: [Lab 14 – Exploring Multimodal AI](14-Exploring-Multimodal-AI.md)
