# Lab 04 – Exploring LLM Parameters and Model Inference

## 1. Context

**Inference** is the act of asking a trained model to produce the next tokens. Several parameters change that behavior:

- **Temperature** controls randomness. A low temperature prefers the most likely token. For `ORD-1001`, that token is `Completed`. A high temperature samples more freely and can emit `Packed` or `Cancelled`.
- **Max tokens** caps how long the answer can be. A warehouse status line might allow only two generated tokens.
- **Top-p** keeps only the smallest set of tokens whose probabilities add up to `p`. A tight top-p of `0.50` can keep only `Completed`.

Temperature must be greater than 0. A value of `0` or a negative value is invalid because the sampler divides by temperature. Top-p must be greater than 0 and at most 1.

This lab samples the next token for `ORD-1001` from a tiny probability table so you can see temperature, max tokens, and top-p without calling a hosted model.

## 2. Goal

Create a .NET 10 console application named `InferenceParameters`.

When the application runs, it must print a low-temperature token, a high-temperature distinct-token check, a max-token sample, top-p token sets, and rejected invalid temperature and top-p values.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained. It does not call a model.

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

SampleOrReject(logits, temperature: 0.1, seed: 7, label: "Temperature 0.1 token");
SampleOrReject(logits, temperature: 0.2, seed: 7, label: "Temperature 0.2 token");

HashSet<string> high = [];
for (int i = 0; i < 20; i++)
{
    high.Add(Sample(logits, temperature: 1.8, seed: 100 + i));
}

Console.WriteLine("High temperature sample count 20");
Console.WriteLine($"Distinct high-temperature tokens > 1 is {high.Count > 1}");

HashSet<string> low = [];
for (int i = 0; i < 20; i++)
{
    low.Add(Sample(logits, temperature: 0.1, seed: 100 + i));
}

Console.WriteLine($"Distinct low-temperature tokens {low.Count}");

List<string> generated = [];
for (int i = 0; i < 2; i++)
{
    generated.Add(Sample(logits, temperature: 0.1, seed: 7 + i));
}

Console.WriteLine($"Max tokens 2: {string.Join(" ", generated)}");
Console.WriteLine($"Top-p 0.50: {string.Join(" ", TopP(logits, 0.50))}");
Console.WriteLine($"Top-p 0.90: {string.Join(" ", TopP(logits, 0.90))}");
Console.WriteLine($"Top-p 1.00: {string.Join(" ", TopP(logits, 1.00))}");

SampleOrReject(logits, temperature: 0, seed: 7, label: "Temperature 0 token");
SampleOrReject(logits, temperature: -1, seed: 7, label: "Temperature -1 token");
PrintTopPOrReject(logits, 0);
PrintTopPOrReject(logits, 1.5);

static void SampleOrReject(Dictionary<string, double> logits, double temperature, int seed, string label)
{
    if (temperature <= 0)
    {
        Console.WriteLine($"Temperature {temperature:0.0}: rejected");
        return;
    }

    Console.WriteLine($"{label} {Sample(logits, temperature, seed)}");
}

static void PrintTopPOrReject(Dictionary<string, double> logits, double p)
{
    if (p <= 0 || p > 1)
    {
        Console.WriteLine($"Top-p {p:0.00}: rejected");
        return;
    }

    Console.WriteLine($"Top-p {p:0.00}: {string.Join(" ", TopP(logits, p))}");
}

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

static string[] TopP(Dictionary<string, double> logits, double p)
{
    Dictionary<string, double> probs = Softmax(logits);
    List<KeyValuePair<string, double>> ordered = probs.OrderByDescending(pair => pair.Value).ToList();
    List<string> kept = [];
    double cumulative = 0;
    foreach (KeyValuePair<string, double> pair in ordered)
    {
        kept.Add(pair.Key);
        cumulative += pair.Value;
        if (cumulative >= p)
        {
            break;
        }
    }

    return kept.ToArray();
}

static Dictionary<string, double> Softmax(Dictionary<string, double> logits)
{
    double max = logits.Values.Max();
    Dictionary<string, double> exps = logits.ToDictionary(pair => pair.Key, pair => Math.Exp(pair.Value - max));
    double sum = exps.Values.Sum();
    return exps.ToDictionary(pair => pair.Key, pair => pair.Value / sum);
}
```

Low temperature sharpens the distribution around `Completed`. High temperature makes `Packed` and `Cancelled` more likely to appear. Max tokens stops generation after two samples. Top-p `0.50` keeps only the most likely status. Invalid temperature and top-p values are rejected in the same run.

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
Temperature 0.1 token Completed
Temperature 0.2 token Completed
High temperature sample count 20
Distinct high-temperature tokens > 1 is True
Distinct low-temperature tokens 1
Max tokens 2: Completed Completed
Top-p 0.50: Completed
Top-p 0.90: Completed Packed
Top-p 1.00: Completed Packed Cancelled
Temperature 0.0: rejected
Temperature -1.0: rejected
Top-p 0.00: rejected
Top-p 1.50: rejected
```

## 7. Verification

1. Confirm low temperature prints `Completed` with seed `7`.
2. Confirm the high-temperature loop produces more than one distinct token.
3. Confirm low temperature produces one distinct token across 20 samples.
4. Confirm max tokens prints two `Completed` samples.
5. Confirm top-p `0.50` keeps only `Completed`.
6. Confirm temperature `0`, temperature `-1`, top-p `0`, and top-p `1.5` are rejected.
