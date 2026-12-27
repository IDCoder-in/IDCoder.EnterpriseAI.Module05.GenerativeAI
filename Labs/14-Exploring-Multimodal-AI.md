# Lab 14 – Exploring Multimodal AI with Images and Documents

## 1. Context

A **multimodal** model accepts more than text. It can read an image or a document and answer a question about it. A warehouse photo of a packing slip for `ORD-1001` is one example.

This lab writes a text packing slip and a simple bitmap that draws `ORD-1001`. The text path reads the document. The image path sends the bitmap to a vision model. A missing image file is a corner case and must print `Image missing: packing-slip-missing.bmp`.

Vision uses OpenAI `gpt-4.1-mini` when `OPENAI_API_KEY` is set. Otherwise it uses Ollama `moondream`. Groq has no vision model in this LearnPath, so a Groq-only chat key still uses Ollama for the image path.

## 2. Goal

Create a .NET 10 console application named `MultimodalOrders`.

When the application runs, it must write the packing-slip files, print the document text that contains `ORD-1001`, print a non-empty vision reply when a vision provider is available, and reject a missing image.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- Optional OpenAI API key for hosted vision
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull moondream
$env:OPENAI_API_KEY = "<your-openai-key>"
```

If the container does not exist yet:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull moondream
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab14
cd C:\LearnPath\Module05\Lab14
dotnet new console -n MultimodalOrders -f net10.0
cd MultimodalOrders
dotnet add package OpenAI --version 2.15.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using System.Text;
using System.Text.Json;
using OpenAI;
using OpenAI.Chat;

Directory.CreateDirectory("output");
string documentPath = Path.Combine("output", "packing-slip.txt");
string imagePath = Path.Combine("output", "packing-slip.bmp");
string missingPath = Path.Combine("output", "packing-slip-missing.bmp");

await File.WriteAllTextAsync(documentPath, "Packing slip ORD-1001 Northwind Retail total 32.08 SKU-TEA 12.50 SKU-MUG 7.08 WH-NORTH");
await File.WriteAllBytesAsync(imagePath, CreateBitmap());
if (File.Exists(missingPath))
{
    File.Delete(missingPath);
}

string documentText = await File.ReadAllTextAsync(documentPath);
Console.WriteLine($"Document: {documentText}");
await AskTextAsync("Summarize the packing slip ORD-1001 for Northwind Retail. Reply in one sentence.");
await AskTextAsync("   ");
await AskImageAsync(imagePath);
await AskImageAsync(missingPath);

static async Task AskTextAsync(string prompt)
{
    if (string.IsNullOrWhiteSpace(prompt))
    {
        Console.WriteLine("Prompt '': rejected");
        return;
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    ChatClient client;
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        Console.WriteLine("Text provider: openai");
        client = new ChatClient("gpt-4.1-mini", openAiKey);
    }
    else if (!string.IsNullOrWhiteSpace(groqKey))
    {
        Console.WriteLine("Text provider: groq");
        client = new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") });
    }
    else
    {
        Console.WriteLine("Text provider: ollama");
        client = new ChatClient(
            model: "llama3.2:1b",
            credential: new ApiKeyCredential("ollama"),
            options: new OpenAIClientOptions
            {
                Endpoint = new Uri("http://localhost:11434/v1"),
                NetworkTimeout = TimeSpan.FromMinutes(3)
            });
    }

    ChatCompletion completion = await client.CompleteChatAsync(prompt);
    Console.WriteLine($"Text: {completion.Content[0].Text.Trim()}");
}

static async Task AskImageAsync(string imagePath)
{
    if (!File.Exists(imagePath))
    {
        Console.WriteLine($"Image missing: {Path.GetFileName(imagePath)}");
        return;
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        Console.WriteLine("Vision provider: openai");
        byte[] bytes = await File.ReadAllBytesAsync(imagePath);
        ChatClient client = new("gpt-4.1-mini", openAiKey);
        ChatCompletion completion = await client.CompleteChatAsync(
        [
            new UserChatMessage(
                ChatMessageContentPart.CreateTextPart("Read the order ID in this packing slip image."),
                ChatMessageContentPart.CreateImagePart(BinaryData.FromBytes(bytes), "image/bmp"))
        ]);
        Console.WriteLine($"Vision: {completion.Content[0].Text.Trim()}");
        return;
    }

    Console.WriteLine("Vision provider: ollama-moondream");
    Console.WriteLine("Groq note: vision uses OpenAI or Ollama moondream.");
    string imageBase64 = Convert.ToBase64String(await File.ReadAllBytesAsync(imagePath));
    HttpClient http = new() { BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(3) };
    var request = new
    {
        model = "moondream",
        stream = false,
        messages = new[]
        {
            new
            {
                role = "user",
                content = "Read the order ID in this packing slip image.",
                images = new[] { imageBase64 }
            }
        }
    };

    using StringContent content = new(JsonSerializer.Serialize(request), Encoding.UTF8, "application/json");
    using HttpResponseMessage response = await http.PostAsync("/api/chat", content);
    response.EnsureSuccessStatusCode();
    using JsonDocument document = JsonDocument.Parse(await response.Content.ReadAsStringAsync());
    string reply = document.RootElement.GetProperty("message").GetProperty("content").GetString() ?? string.Empty;
    Console.WriteLine($"Vision: {reply.Trim()}");
}

static byte[] CreateBitmap()
{
    const int width = 220;
    const int height = 48;
    int rowSize = ((width * 3 + 3) / 4) * 4;
    int pixelSize = rowSize * height;
    byte[] bmp = new byte[54 + pixelSize];
    bmp[0] = (byte)'B';
    bmp[1] = (byte)'M';
    BitConverter.GetBytes(bmp.Length).CopyTo(bmp, 2);
    BitConverter.GetBytes(54).CopyTo(bmp, 10);
    BitConverter.GetBytes(40).CopyTo(bmp, 14);
    BitConverter.GetBytes(width).CopyTo(bmp, 18);
    BitConverter.GetBytes(height).CopyTo(bmp, 22);
    BitConverter.GetBytes((short)1).CopyTo(bmp, 26);
    BitConverter.GetBytes((short)24).CopyTo(bmp, 28);
    BitConverter.GetBytes(pixelSize).CopyTo(bmp, 34);

    for (int i = 54; i < bmp.Length; i++)
    {
        bmp[i] = 255;
    }

    DrawText(bmp, rowSize, height, 12, 16, "ORD-1001");
    return bmp;
}

static void DrawText(byte[] bmp, int rowSize, int height, int startX, int startY, string text)
{
    Dictionary<char, string[]> glyphs = new()
    {
        ['O'] = ["01110", "10001", "10001", "10001", "01110"],
        ['R'] = ["11110", "10001", "11110", "10100", "10010"],
        ['D'] = ["11110", "10001", "10001", "10001", "11110"],
        ['-'] = ["00000", "00000", "11111", "00000", "00000"],
        ['0'] = ["01110", "10001", "10001", "10001", "01110"],
        ['1'] = ["00100", "01100", "00100", "00100", "01110"]
    };

    int cursor = startX;
    foreach (char ch in text)
    {
        string[] glyph = glyphs[ch];
        for (int row = 0; row < glyph.Length; row++)
        {
            for (int col = 0; col < glyph[row].Length; col++)
            {
                if (glyph[row][col] != '1')
                {
                    continue;
                }

                for (int dy = 0; dy < 3; dy++)
                {
                    for (int dx = 0; dx < 3; dx++)
                    {
                        int x = cursor + col * 3 + dx;
                        int y = startY + row * 3 + dy;
                        int bmpY = height - 1 - y;
                        int offset = 54 + bmpY * rowSize + x * 3;
                        bmp[offset] = 0;
                        bmp[offset + 1] = 0;
                        bmp[offset + 2] = 0;
                    }
                }
            }
        }

        cursor += 18;
    }
}
```

The document path shows how an application can read a text packing slip. The image path shows how a vision model receives image bytes. Groq can still answer the text prompt, but the image path uses OpenAI or Ollama `moondream`.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The first line must be:

```text
Document: Packing slip ORD-1001 Northwind Retail total 32.08 SKU-TEA 12.50 SKU-MUG 7.08 WH-NORTH
```

With no OpenAI key, the remaining lines must look similar to:

```text
Text provider: ollama
Text: ORD-1001 for Northwind Retail totals 32.08.
Prompt '': rejected
Vision provider: ollama-moondream
Groq note: vision uses OpenAI or Ollama moondream.
Vision: ORD-1001
Image missing: packing-slip-missing.bmp
```

The text and vision replies vary and must be non-empty.

## 7. Verification

1. Confirm `output\packing-slip.txt` contains `ORD-1001`.
2. Confirm `output\packing-slip.bmp` exists.
3. Confirm the document line contains `ORD-1001` and `32.08`.
4. Confirm the text reply is not empty.
5. Confirm the empty prompt is rejected.
6. Confirm the vision reply is not empty.
7. Confirm the missing image prints `Image missing: packing-slip-missing.bmp`.
8. Confirm the Groq note appears when vision uses Ollama.
