# Lab 13 – Generating Embeddings

## 1. Context

An **embedding** is a numeric vector that represents text. Similar texts produce vectors that point in similar directions. Search systems compare embeddings to find related orders or products.

OpenAI can return embeddings from `EmbeddingClient`. Ollama can return embeddings from `POST /api/embeddings`. Groq currently has no embedding model in this LearnPath, so a Groq-only setup uses the local Ollama embedding model. This lab embeds two Northwind Retail phrases and prints the vector length plus a cosine similarity score.

## 2. Goal

Create a .NET 10 console application named `OrderEmbeddings`.

When OpenAI or Ollama is available, the application must print:

- A vector length greater than 0
- A cosine similarity between the two phrases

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

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab13
cd C:\LearnPath\Module05\Lab13
dotnet new console -n OrderEmbeddings -f net10.0
cd OrderEmbeddings
dotnet add package OpenAI --version 2.15.0
```

### Step 2 – Replace Program.cs

```csharp
using System.Text;
using System.Text.Json;
using OpenAI.Embeddings;

float[] tea = await EmbedAsync("Northwind Retail order for masala tea");
float[] mug = await EmbedAsync("Northwind Retail order for ceramic mug");

Console.WriteLine($"Vector length {tea.Length}");
Console.WriteLine($"Cosine similarity {Cosine(tea, mug):0.000}");

static async Task<float[]> EmbedAsync(string text)
{
    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        EmbeddingClient client = new(model: "text-embedding-3-small", apiKey: openAiKey);
        OpenAIEmbedding embedding = await client.GenerateEmbeddingAsync(text);
        return embedding.ToFloats().ToArray();
    }

    HttpClient http = new() { BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(5) };
    var request = new { model = "nomic-embed-text", prompt = text };
    using StringContent content = new(JsonSerializer.Serialize(request), Encoding.UTF8, "application/json");
    using HttpResponseMessage response = await http.PostAsync("/api/embeddings", content);
    response.EnsureSuccessStatusCode();
    using JsonDocument document = JsonDocument.Parse(await response.Content.ReadAsStringAsync());
    return document.RootElement.GetProperty("embedding").EnumerateArray().Select(value => value.GetSingle()).ToArray();
}

static double Cosine(float[] left, float[] right)
{
    double dot = left.Zip(right, (a, b) => a * b).Sum();
    double leftNorm = Math.Sqrt(left.Sum(value => value * value));
    double rightNorm = Math.Sqrt(right.Sum(value => value * value));
    return dot / (leftNorm * rightNorm);
}
```

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The exact numbers vary by model. The output must look similar to:

```text
Vector length 768
Cosine similarity 0.812
```

`Vector length` must be greater than 0.

## 7. Verification

1. Confirm the vector length is greater than 0.
2. Confirm a cosine similarity is printed.
3. Embed the same tea sentence twice and confirm the similarity is about `1.000`.
4. If `OPENAI_API_KEY` is not set, stop Ollama and rerun. The application must fail to connect.
