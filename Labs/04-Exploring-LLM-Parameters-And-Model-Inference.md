# Lab 04 – Exploring LLM Parameters and Model Inference

## 1. Context

**Inference** is the act of asking a trained model to produce the next tokens. Several parameters change that behavior:

- **Temperature** controls randomness. A low temperature prefers the most likely token. A high temperature samples more freely.
- **Max tokens** caps how long the answer can be.
- **Top-p** keeps only the smallest set of tokens whose probabilities add up to `p`.

This lab samples the next token for `ORD-1001` from a tiny probability table so you can see temperature without calling a hosted model.

## 2. Goal

Create a .NET 10 console application named `InferenceParameters`.

When the application runs, it must print:

```text
Low temperature token Completed
High temperature sample count 20
Distinct high-temperature tokens > 1
```

The exact high-temperature tokens vary. The low-temperature choice must stay `Completed`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab04
cd C:\LearnPath\Module05\Lab04
dotnet new console -n InferenceParameters -f net10.0
cd InferenceParameters
```

### Step 2 – Replace Program.cs

```csharp
Dictionary<string, double> logits = new()
{
    ["Completed"] = 2.4,
    ["Packed"] = 1.1,
    ["Cancelled"] = 0.2
};

Console.WriteLine($"Low temperature token {Sample(logits, temperature: 0.1, seed: 7)}");

HashSet<string> samples = [];
for (int i = 0; i < 20; i++)
{
    samples.Add(Sample(logits, temperature: 1.8, seed: 100 + i));
}

Console.WriteLine("High temperature sample count 20");
Console.WriteLine($"Distinct high-temperature tokens > 1 is {samples.Count > 1}");

static string Sample(Dictionary<string, double> logits, double temperature, int seed)
{
    double[] weights = logits.Values.Select(value => Math.Exp(value / temperature)).ToArray();
    double sum = weights.Sum();
    double pick = new Random(seed).NextDouble() * sum;
    double running = 0;
    int index = 0;
    foreach (string token in logits.Keys)
    {
        running += weights[index];
        if (pick <= running)
        {
            return token;
        }

        index++;
    }

    return logits.Keys.Last();
}
```

Low temperature sharpens the distribution around `Completed`. High temperature makes `Packed` and `Cancelled` more likely to appear.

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
Low temperature token Completed
High temperature sample count 20
Distinct high-temperature tokens > 1 is True
```

## 7. Verification

1. Confirm low temperature always prints `Completed` with seed `7`.
2. Confirm the high-temperature loop produces more than one distinct token.
3. Set high temperature to `0.1` and confirm the distinct-token check becomes `False`.
4. Restore temperature `1.8`.
