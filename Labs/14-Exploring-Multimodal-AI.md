# Lab 14 – Exploring Multimodal AI with Images and Documents

## 1. Context

A **multimodal** model accepts more than text. It can read an image or a document and answer a question about it. A warehouse photo of a packing slip is one example.

This lab creates a simple packing-slip image for `ORD-1001`, sends it to a local vision model, and also extracts text from a small document file.

## 2. Goal

Create a .NET 10 console application named `MultimodalOrders`.

When the application runs, it must:

- Write `packing-slip.bmp` and `packing-slip.txt`
- Print the document text that contains `ORD-1001`
- Print a non-empty vision-model reply when Ollama vision model `moondream` is available

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-ollama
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
```

### Step 2 – Replace Program.cs

```csharp
using System.Text;
using System.Text.Json;

Directory.CreateDirectory("output");
string documentPath = Path.Combine("output", "packing-slip.txt");
string imagePath = Path.Combine("output", "packing-slip.bmp");

await File.WriteAllTextAsync(documentPath, "Packing slip ORD-1001 Northwind Retail total 32.08");
await File.WriteAllBytesAsync(imagePath, CreateBitmap());

string documentText = await File.ReadAllTextAsync(documentPath);
Console.WriteLine($"Document: {documentText}");

string imageBase64 = Convert.ToBase64String(await File.ReadAllBytesAsync(imagePath));
HttpClient http = new() { BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(5) };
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

The document path shows how an application can read a text packing slip. The image path shows how a vision model receives Base64 image bytes.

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
Document: Packing slip ORD-1001 Northwind Retail total 32.08
```

The vision reply varies and must be non-empty.

## 7. Verification

1. Confirm `output\packing-slip.txt` contains `ORD-1001`.
2. Confirm `output\packing-slip.bmp` exists.
3. Confirm the vision reply is not empty.
4. Delete the output folder and rerun. The application must recreate both files.
