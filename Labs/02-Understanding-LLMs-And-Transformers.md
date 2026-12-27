# Lab 02 – Understanding Large Language Models and Transformers

## 1. Context

A **large language model (LLM)** predicts the next token from the tokens that came before it. Modern LLMs use a **transformer**. The transformer compares each token with the others and gives more weight to the tokens that matter. That comparison is called **attention**.

For the prompt `Please ORD-1001 total`, the model should pay more attention to `ORD-1001` and `total` than to the filler word `Please`. For `Please SKU-TEA price`, attention should move to `SKU-TEA` and `price`. For `Please SKU-MUG warehouse`, the warehouse token should win because the question asks where `SKU-MUG` was packed at `WH-NORTH`.

This lab computes a tiny attention score in C# so you can see the idea without training a real model. Each token has a key vector. The current prediction has a query vector. A dot product scores how well the query matches each key. Softmax turns those scores into weights that add up to 1.

## 2. Goal

Create a .NET 10 console application named `TransformerAttention`.

When the application runs, it must print attention weights for three Northwind prompts, name the focus token for each prompt, and reject an empty token list.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained. The scores are a teaching model, not a trained LLM.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab02
cd C:\LearnPath\Module05\Lab02
dotnet new console -n TransformerAttention -f net10.0
cd TransformerAttention
```

### Step 2 – Replace Program.cs

```csharp
Attend(
    "total",
    ["Please", "ORD-1001", "total"],
    [0.1, 0.9, 0.8],
    [
        [0.1, 0.0, 0.1],
        [0.2, 0.9, 0.3],
        [0.1, 0.4, 0.9]
    ]);

Attend(
    "tea",
    ["Please", "SKU-TEA", "price"],
    [0.1, 0.85, 0.7],
    [
        [0.1, 0.0, 0.1],
        [0.2, 0.9, 0.2],
        [0.1, 0.3, 0.9]
    ]);

Attend(
    "mug",
    ["Please", "SKU-MUG", "warehouse"],
    [0.1, 0.6, 0.9],
    [
        [0.1, 0.0, 0.1],
        [0.2, 0.8, 0.2],
        [0.1, 0.2, 0.95]
    ]);

Attend("empty", [], [0.1, 0.9, 0.8], []);

static void Attend(string name, string[] tokens, double[] query, double[][] keys)
{
    if (tokens.Length == 0)
    {
        Console.WriteLine("Tokens '': rejected");
        return;
    }

    if (tokens.Length != keys.Length)
    {
        Console.WriteLine($"Prompt {name}: rejected mismatched keys");
        return;
    }

    double[] scores = keys.Select(key => Dot(query, key)).ToArray();
    double[] weights = Softmax(scores);

    Console.WriteLine($"Prompt {name}");
    for (int i = 0; i < tokens.Length; i++)
    {
        Console.WriteLine($"{tokens[i]} attention {weights[i]:0.00}");
    }

    int winner = Array.IndexOf(weights, weights.Max());
    Console.WriteLine($"Focus token {tokens[winner]}");
    Console.WriteLine($"Weight sum {weights.Sum():0.00}");
    Console.WriteLine($"Please weight lowest {weights[0] == weights.Min()}");
}

static double Dot(double[] left, double[] right) =>
    left.Zip(right, (a, b) => a * b).Sum();

static double[] Softmax(double[] scores)
{
    double max = scores.Max();
    double[] exps = scores.Select(score => Math.Exp(score - max)).ToArray();
    double sum = exps.Sum();
    return exps.Select(value => value / sum).ToArray();
}
```

The query represents the current prediction. Each key represents one token. Softmax turns the raw scores into weights that add up to 1. `Please` is a filler token, so it should receive the lowest weight on every prompt. An empty token list cannot produce attention, so the lab rejects it.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Prompt total
Please attention 0.16
ORD-1001 attention 0.42
total attention 0.43
Focus token total
Weight sum 1.00
Please weight lowest True
Prompt tea
Please attention 0.18
SKU-TEA attention 0.42
price attention 0.40
Focus token SKU-TEA
Weight sum 1.00
Please weight lowest True
Prompt mug
Please attention 0.19
SKU-MUG attention 0.34
warehouse attention 0.47
Focus token warehouse
Weight sum 1.00
Please weight lowest True
Tokens '': rejected
```

## 7. Verification

1. Confirm the total prompt focuses on `total`.
2. Confirm the tea prompt focuses on `SKU-TEA`.
3. Confirm the mug prompt focuses on `warehouse`.
4. Confirm `Please` has the lowest weight on every prompt.
5. Confirm each printed weight sum is `1.00`.
6. Confirm the empty token list is rejected.
