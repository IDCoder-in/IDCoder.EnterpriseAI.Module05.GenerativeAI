# Lab 02 – Understanding Large Language Models and Transformers

## 1. Context

A **large language model (LLM)** predicts the next token from the tokens that came before it. Modern LLMs use a **transformer**. The transformer compares each token with the others and gives more weight to the tokens that matter. That comparison is called **attention**.

For the prompt `ORD-1001 total`, the model should pay more attention to `ORD-1001` and `total` than to a filler word.

This lab computes a tiny attention score in C# so you can see the idea without training a real model.

## 2. Goal

Create a .NET 10 console application named `TransformerAttention`.

When the application runs, it must print attention weights for the tokens `Please`, `ORD-1001`, and `total`, and the highest-weight token must be `total` or `ORD-1001`.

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
string[] tokens = ["Please", "ORD-1001", "total"];
double[] query = [0.1, 0.9, 0.8];
double[][] keys =
[
    [0.1, 0.0, 0.1],
    [0.2, 0.9, 0.3],
    [0.1, 0.4, 0.9]
];

double[] scores = keys.Select(key => Dot(query, key)).ToArray();
double[] weights = Softmax(scores);

for (int i = 0; i < tokens.Length; i++)
{
    Console.WriteLine($"{tokens[i]} attention {weights[i]:0.00}");
}

int winner = Array.IndexOf(weights, weights.Max());
Console.WriteLine($"Focus token {tokens[winner]}");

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

The query represents the current prediction. Each key represents one token. Softmax turns the raw scores into weights that add up to 1.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The exact weights can vary slightly by floating-point formatting, but the output must look similar to:

```text
Please attention 0.16
ORD-1001 attention 0.42
total attention 0.43
Focus token total
```

`Please` must receive the lowest weight.

## 7. Verification

1. Confirm three attention lines are printed.
2. Confirm `Please` has the lowest weight.
3. Confirm the printed weights add up to about `1.00`.
4. Change the query so it favors the first token and confirm the focus token changes.
