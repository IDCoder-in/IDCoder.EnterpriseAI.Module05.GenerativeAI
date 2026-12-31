# Lab 02 – Understanding Large Language Models and Transformers

## 1. Context

A **large language model (LLM)** does one small thing extremely well: *given some text, predict the next piece of text*. It adds that piece and predicts again. A whole answer is built this way, one piece at a time.

```text
"The capital of France is" ─▶ LLM ─▶ " Paris"
"The capital of France is Paris" ─▶ LLM ─▶ "."
```

> **Concept – phone keyboard analogy.** Your phone suggests the next word while you type. An LLM is the same idea, trained on a huge amount of text, and looking at **everything** you wrote instead of only the last word.

Looking at everything is the job of the **transformer**, the design behind modern LLMs. Its key idea is **attention**: for each word, decide which *other* words matter.

This lab uses small, hand-made numbers so that you can follow every calculation. A real model learns billions of such numbers.

## 2. Goal

- Generate text by predicting one word at a time.
- See why looking at only the last word gives wrong answers.
- Calculate attention by hand and watch the meaning of "bank" change with its sentence.
- See why word order must be added to a transformer.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab02
cd C:\LearnPath\Module05\Lab02
dotnet new console -n HowLlmsWork -f net10.0
cd HowLlmsWork
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

### Step 2 – Predict the next word, again and again

> **Concept.** Training means reading text and learning what usually comes next. **Generation** is a loop: predict a word, append it, repeat.

**Create:** `NextWord.cs`

```csharp
public static class NextWord
{
    private const string TrainingText =
        "the tea is hot . the mug is new . the tea is hot . the river is cold . the tea is green .";

    // Learn: for each word, count the words that follow it.
    public static Dictionary<string, Dictionary<string, int>> Learn()
    {
        string[] words = TrainingText.Split(' ');
        Dictionary<string, Dictionary<string, int>> next = [];
        for (int i = 0; i < words.Length - 1; i++)
        {
            next.TryAdd(words[i], []);
            next[words[i]][words[i + 1]] = next[words[i]].GetValueOrDefault(words[i + 1]) + 1;
        }
        return next;
    }

    public static Task RunAsync()
    {
        var next = Learn();
        Console.WriteLine("--- After 'the', the model expects ---");
        int total = next["the"].Values.Sum();
        foreach (var (word, count) in next["the"].OrderByDescending(p => p.Value))
            Console.WriteLine($"{word,-6} {(double)count / total:P0}");

        Console.WriteLine("--- Generate one word at a time ---");
        foreach (string start in new[] { "tea", "river", "coffee" })
        {
            List<string> text = ["the", start];
            while (text.Count < 6 && text[^1] != ".")
            {
                if (!next.TryGetValue(text[^1], out var options)) { text.Add("(never seen)"); break; }
                text.Add(options.MaxBy(p => p.Value).Key);   // take the most likely next word
            }
            Console.WriteLine(string.Join(' ', text));
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await NextWord.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
--- After 'the', the model expects ---
tea    60%
mug    20%
river  20%
--- Generate one word at a time ---
the tea is hot .
the river is hot .
the coffee (never seen)
```

**Read the output.**

- "the tea is hot ." is correct. The program learned it by counting.
- "the river is **hot**" is wrong. The training text says the river is *cold*. When the program predicts the word after "is", it looks only at "is" and has forgotten "river".
- "coffee" was never seen, so there is nothing to predict.

The second problem is the reason transformers exist: the model needs to look **further back than one word**.

### Step 3 – Attention: decide which words matter

> **Concept – attention in three steps.** The word we are working on holds a **query** ("what am I looking for?"). Every word offers a **key** ("this is what I am about").
>
> 1. **Score**: compare the query with each key (multiply matching numbers and add: a *dot product*). A higher score means a better match.
> 2. **Softmax**: turn the scores into percentages that add up to 100%.
> 3. **Mix**: build a new meaning for the word from all words, weighted by those percentages.

"bank" can be a river bank or a money bank. On its own, it is half of each. We describe each word with two numbers: `[water, money]`.

**Create:** `Attention.cs`

```csharp
public static class Attention
{
    // Hand-made meanings: [water, money]
    private static readonly Dictionary<string, double[]> Meaning = new()
    {
        ["the"] = [0.0, 0.0], ["bank"] = [0.5, 0.5], ["river"] = [2.0, 0.0],
        ["loan"] = [0.0, 2.0], ["flooded"] = [1.5, 0.0], ["approved"] = [0.0, 1.0], ["my"] = [0.0, 0.0]
    };

    public static double[] Softmax(double[] scores)
    {
        double[] powers = scores.Select(Math.Exp).ToArray();
        return powers.Select(p => p / powers.Sum()).ToArray();
    }

    public static void Explain(string sentence, bool useAttention)
    {
        string[] words = sentence.Split(' ');
        double[] query = Meaning["bank"];
        double[] scores = words.Select(w => query[0] * Meaning[w][0] + query[1] * Meaning[w][1]).ToArray();

        // Without attention, "bank" sees only itself.
        double[] weights = useAttention
            ? Softmax(scores)
            : words.Select(w => w == "bank" ? 1.0 : 0.0).ToArray();

        double water = words.Select((w, i) => weights[i] * Meaning[w][0]).Sum();
        double money = words.Select((w, i) => weights[i] * Meaning[w][1]).Sum();

        Console.WriteLine($"\"{sentence}\"");
        Console.WriteLine("  weights: " + string.Join("  ", words.Select((w, i) => $"{w} {weights[i]:P0}")));
        string verdict = Math.Abs(water - money) < 0.01 ? "cannot tell" : water > money ? "river bank" : "money bank";
        Console.WriteLine($"  bank -> water {water:0.00}, money {money:0.00} => {verdict}");
    }

    public static Task RunAsync()
    {
        Console.WriteLine("=== WITHOUT attention ===");
        Explain("the river bank flooded", useAttention: false);
        Explain("the bank approved my loan", useAttention: false);
        Console.WriteLine("=== WITH attention ===");
        Explain("the river bank flooded", useAttention: true);
        Explain("the bank approved my loan", useAttention: true);
        Explain("the bank", useAttention: true);
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Attention.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
=== WITHOUT attention ===
"the river bank flooded"
  weights: the 0%  river 0%  bank 100%  flooded 0%
  bank -> water 0.50, money 0.50 => cannot tell
"the bank approved my loan"
  weights: the 0%  bank 100%  approved 0%  my 0%  loan 0%
  bank -> water 0.50, money 0.50 => cannot tell
=== WITH attention ===
"the river bank flooded"
  weights: the 13%  river 36%  bank 22%  flooded 28%
  bank -> water 1.26, money 0.11 => river bank
"the bank approved my loan"
  weights: the 12%  bank 21%  approved 21%  my 12%  loan 34%
  bank -> water 0.10, money 0.99 => money bank
"the bank"
  weights: the 38%  bank 62%
  bank -> water 0.31, money 0.31 => cannot tell
```

**Read the output.**

- **Without** attention, both sentences give the same answer: `cannot tell`. The word "bank" has one fixed meaning.
- **With** attention, "river" and "flooded" pull it towards water, while "loan" and "approved" pull it towards money. Same word, different meaning, because of its neighbours.
- Filler words such as "the" get the lowest weights.
- "the bank" alone is still unclear. Attention can only use context that is **there**. Remember this when you write prompts: the model cannot use information you did not give it.

### Step 4 – Word order: why position matters

> **Concept.** Attention compares every word with every other word *at the same time*. That is fast, but it has a side effect: by itself, attention does not know which word came first. Transformers fix this by adding a **position** number to every word.

**Create:** `WordOrder.cs`

```csharp
public static class WordOrder
{
    private static readonly Dictionary<string, double> Value = new() { ["dog"] = 1, ["bites"] = 5, ["man"] = 3 };

    // A tiny "fingerprint" of a sentence.
    private static double Fingerprint(string sentence, bool withPosition) =>
        sentence.Split(' ').Select((word, i) => Value[word] * (withPosition ? i + 1 : 1)).Sum();

    public static Task RunAsync()
    {
        foreach (bool withPosition in new[] { false, true })
        {
            Console.WriteLine(withPosition ? "=== WITH position ===" : "=== WITHOUT position ===");
            double a = Fingerprint("dog bites man", withPosition);
            double b = Fingerprint("man bites dog", withPosition);
            Console.WriteLine($"dog bites man = {a}");
            Console.WriteLine($"man bites dog = {b}");
            Console.WriteLine(a == b ? "The model sees the SAME sentence" : "The model sees DIFFERENT sentences");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await WordOrder.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
=== WITHOUT position ===
dog bites man = 9
man bites dog = 9
The model sees the SAME sentence
=== WITH position ===
dog bites man = 20
man bites dog = 16
The model sees DIFFERENT sentences
```

**Read the output.** Without position, two opposite sentences look identical. With position, they are different.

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

if (only is "all" or "1") await NextWord.RunAsync();
if (only is "all" or "2") await Attention.RunAsync();
if (only is "all" or "3") await WordOrder.RunAsync();
```

## 6. Expected Output

| Idea | Without it | With it |
|---|---|---|
| Looking further back | "the river is hot" | The model can still see "river" |
| Attention | "bank" always means the same thing | "bank" depends on its sentence |
| Position | "dog bites man" = "man bites dog" | The two sentences differ |

These pieces explain how a real LLM behaves:

| What you will notice in later labs | The reason |
|---|---|
| Replies can appear word by word (streaming) | Text is generated one piece at a time |
| Better context gives better answers | Attention can use only what is in the prompt |
| The model can sound sure and still be wrong | It predicts *likely* text. It does not look up facts |

## 7. Verification

1. Part 1 prints `the river is hot .` Explain why the program made this mistake.
2. In part 2, the weights in each line add up to about 100% (rounding can shift it by 1).
3. **Try it.** Add `["fish"] = [1.8, 0.0]` to `Meaning` and call `Explain("the bank fish", true)`. Predict the verdict first.
4. **Try it.** Explain "the river bank approved my loan". Which side wins, and why is this sentence hard for people too?
5. **Try it.** In `NextWord`, add `the coffee is strong .` to the training text. Does "the coffee" work now?

**Key takeaways**

- An LLM predicts the next piece of text in a loop.
- Attention lets every word use the words around it, so meaning depends on context.
- An LLM predicts likely text. It is not a database of facts.

Next: [Lab 03 – Understanding Tokens, Tokenization and Context Windows](03-Understanding-Tokens-Tokenization-And-Context-Windows.md)
