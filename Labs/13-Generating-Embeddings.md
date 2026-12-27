# Lab 13 – Generating Embeddings

## 1. Context

An **embedding** is a numeric vector that represents text. Similar texts produce vectors that point in similar directions. Search systems compare embeddings to find related orders or products.

`masala tea hot drink SKU-TEA` should sit close to `Northwind masala tea beverage`. `ceramic mug cup SKU-MUG` should sit farther from the tea phrases. Embedding the same tea sentence twice should score near `1.000`. Empty text cannot be embedded.

OpenAI can return embeddings from `text-embedding-3-small`. Ollama can return embeddings from `nomic-embed-text`. Groq currently has no embedding model in this LearnPath, so a Groq-only setup uses the local Ollama embedding model.

## 2. Goal

Create a .NET 10 console application named `OrderEmbeddings`.

When OpenAI or Ollama is available, the application must print a vector length greater than 0, tea-to-tea and tea-to-mug similarity scores, and reject empty text.

## 3. Prerequisites

- .NET 10 SDK
- An OpenAI API key, or Ollama with `nomic-embed-text` at `localhost:11434`
- PowerShell or another terminal

```powershell
dotnet --version
$env:OPENAI_API_KEY = "<your-openai-key>"
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull nomic-embed-text
```

If the container does not exist yet:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull nomic-embed-text
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab13
cd C:\LearnPath\Module05\Lab13
dotnet new console -n OrderEmbeddings -f net10.0
cd OrderEmbeddings
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Embeddings;

string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
Console.WriteLine(string.IsNullOrWhiteSpace(openAiKey) ? "Provider: ollama" : "Provider: openai");

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
await CompareAsync(generator, "tea-tea", "masala tea hot drink SKU-TEA", "Northwind masala tea beverage");
await CompareAsync(generator, "tea-mug", "masala tea hot drink SKU-TEA", "ceramic mug cup SKU-MUG");
await CompareAsync(generator, "mug-mug", "ceramic mug cup SKU-MUG", "Fabrikam Foods ceramic mug");
await CompareAsync(generator, "empty", "masala tea hot drink SKU-TEA", "   ");

static async Task CompareAsync(
    IEmbeddingGenerator<string, Embedding<float>> generator,
    string name,
    string left,
    string right)
{
    if (string.IsNullOrWhiteSpace(left) || string.IsNullOrWhiteSpace(right))
    {
        Console.WriteLine("Empty text: rejected");
        return;
    }

    Embedding<float> leftEmbedding = await generator.GenerateAsync(left);
    Embedding<float> rightEmbedding = await generator.GenerateAsync(right);
    Console.WriteLine($"{name} vector length {leftEmbedding.Vector.Length}");
    Console.WriteLine($"{name} cosine {Cosine(leftEmbedding.Vector.Span, rightEmbedding.Vector.Span):0.000}");
}

static IEmbeddingGenerator<string, Embedding<float>> CreateGenerator()
{
    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return new EmbeddingClient("text-embedding-3-small", openAiKey).AsIEmbeddingGenerator();
    }

    return new EmbeddingClient(
        model: "nomic-embed-text",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIEmbeddingGenerator();
}

static double Cosine(ReadOnlySpan<float> left, ReadOnlySpan<float> right)
{
    double dot = 0;
    double leftNorm = 0;
    double rightNorm = 0;
    for (int i = 0; i < left.Length; i++)
    {
        dot += left[i] * right[i];
        leftNorm += left[i] * left[i];
        rightNorm += right[i] * right[i];
    }

    return dot / (Math.Sqrt(leftNorm) * Math.Sqrt(rightNorm));
}
```

The tea-tea pair should score higher than the tea-mug pair. The mug-mug pair is a second similar-product check. Empty text is rejected before the embedding call. Groq is not used.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The exact scores vary by model. Ollama `nomic-embed-text` prints vector length `768`. The output must look similar to:

```text
Provider: ollama
tea-tea vector length 768
tea-tea cosine 0.810
tea-mug vector length 768
tea-mug cosine 0.663
mug-mug vector length 768
mug-mug cosine 0.791
Empty text: rejected
```

`tea-tea cosine` must be higher than `tea-mug cosine`. Every vector length must be greater than 0.

## 7. Verification

1. Confirm the provider is `openai` or `ollama`.
2. Confirm every vector length is greater than 0.
3. Confirm tea-tea similarity is higher than tea-mug similarity.
4. Confirm mug-mug similarity is printed.
5. Confirm empty text is rejected.
6. Confirm Groq is not used for embeddings.
