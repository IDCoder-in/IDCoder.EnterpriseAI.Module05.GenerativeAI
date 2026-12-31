# Lab 14 – Exploring Multimodal AI with Images and Documents

## 1. Context

**Modality** means "type of information": text, image, sound, video. A **multimodal** model accepts more than one type. In this lab you send **text and an image** together. Such a model is also called a **vision model**.

> **Concept – phone call or video call.** With a text model you are on the phone: it knows only what you describe. With a vision model you are on a video call: you can hold something in front of the camera.

> **Concept – how an image becomes tokens.** The model cuts the image into small squares (patches) and turns each into numbers, like tokens for text. Two consequences: images **cost tokens**, and very small details can get lost.

| You have | Use |
|---|---|
| A text file | A normal text model. Read the file in C# |
| A PDF with selectable text | Extract the text first, then a text model |
| A photo, a scan or a screenshot | A vision model, or OCR (text recognition) software |

## 2. Goal

- See that a text model cannot see an image, even if it sometimes pretends.
- Send an image to a vision model.
- Get different information from different images.
- See how the question changes the answer.
- Choose between the text route and the image route for a document.
- Check files before you pay for a call.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- **One** vision provider: local Ollama with `moondream` (free, used for the outputs in this lab), or an OpenAI API key

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama   # first time only
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull moondream
docker exec learnpath-ollama ollama pull qwen2.5:3b
```

`moondream` is tiny. It is good enough to learn with, and it makes mistakes that you will see. Without a GPU, one image takes about half a minute. With `OPENAI_API_KEY` set, the lab uses `gpt-4.1-mini` for images, which is much stronger.

This lab stands alone. You do not need code from any other lab.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab14
cd C:\LearnPath\Module05\Lab14
dotnet new console -n ImagesAndText -f net10.0
cd ImagesAndText
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package SkiaSharp --version 3.119.1
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

**Create:** `Ai.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Ai
{
    public static string Provider { get; private set; } = "";
    public static IChatClient Chat { get; } = CreateChatClient();

    // Sends one prompt (plus an optional system message) and returns the reply text.
    public static async Task<string> AskAsync(
        string prompt, string? system = null, float temperature = 0f, int maxTokens = 200)
    {
        List<ChatMessage> messages = [];
        if (system is not null) messages.Add(new ChatMessage(ChatRole.System, system));
        messages.Add(new ChatMessage(ChatRole.User, prompt));

        ChatResponse response = await Chat.GetResponseAsync(messages, Options(temperature, maxTokens));
        return response.Text.Trim();
    }

    // The Groq model "thinks" before it answers, and thinking uses output tokens too.
    public static ChatOptions Options(float temperature = 0f, int maxTokens = 200) => new()
    {
        Temperature = temperature,
        MaxOutputTokens = Provider == "Groq" ? maxTokens + 1000 : maxTokens
    };

    private static IChatClient CreateChatClient()
    {
        string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        if (!string.IsNullOrWhiteSpace(groqKey))
            return Connect("Groq", "openai/gpt-oss-20b", groqKey, "https://api.groq.com/openai/v1");

        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
            return Connect("OpenAI", "gpt-4.1-mini", openAiKey, "https://api.openai.com/v1");

        string localModel = Environment.GetEnvironmentVariable("OLLAMA_MODEL") ?? "qwen2.5:3b";
        return Connect("Ollama", localModel, "ollama", "http://localhost:11434/v1");
    }

    private static IChatClient Connect(string provider, string model, string key, string endpoint)
    {
        Provider = provider;
        OpenAIClientOptions options = new()
        {
            Endpoint = new Uri(endpoint),
            NetworkTimeout = TimeSpan.FromMinutes(3)
        };
        return new OpenAIClient(new ApiKeyCredential(key), options).GetChatClient(model).AsIChatClient();
    }
}
```

`Ai.cs` is plumbing, not the lesson. It picks a provider (Groq, then OpenAI, then local Ollama) and gives you `Ai.AskAsync(prompt)`, which sends one prompt and returns the text. Temperature is `0` by default, so that two runs differ because of **your change**, not because of chance.

**Create:** `Vision.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Vision
{
    private static readonly IChatClient Client = Create();

    // One user message with TWO parts: a text part and an image part.
    public static async Task<string> AskAsync(string question, byte[] image, string mediaType = "image/png")
    {
        ChatMessage message = new(ChatRole.User,
        [
            new TextContent(question),
            new DataContent(image, mediaType)
        ]);
        ChatResponse r = await Client.GetResponseAsync([message], new ChatOptions { MaxOutputTokens = 60, Temperature = 0.1f });
        string text = r.Text.Trim().ReplaceLineEndings(" ");
        return text.Length == 0 ? "(the model returned no text)" : text;
    }

    private static IChatClient Create()
    {
        string? key = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(key))
            return new OpenAIClient(key).GetChatClient("gpt-4.1-mini").AsIChatClient();

        OpenAIClientOptions local = new() { Endpoint = new Uri("http://localhost:11434/v1"), NetworkTimeout = TimeSpan.FromMinutes(4) };
        return new OpenAIClient(new ApiKeyCredential("ollama"), local).GetChatClient("moondream").AsIChatClient();
    }
}
```

The interesting lines are `TextContent` and `DataContent`. One message can hold several parts of different types.

**Create:** `TestImages.cs`

```csharp
using SkiaSharp;

// Draws small test pictures, so that we know exactly what is in them.
public static class TestImages
{
    private static byte[] Draw(Action<SKCanvas> paint)
    {
        using SKBitmap bitmap = new(320, 240);
        using SKCanvas canvas = new(bitmap);
        canvas.Clear(SKColors.White);
        paint(canvas);
        using SKData png = bitmap.Encode(SKEncodedImageFormat.Png, 100);
        return png.ToArray();
    }

    private static SKPaint Color(SKColor color) => new() { Color = color, IsAntialias = true };

    public static byte[] RedSquare() => Draw(c => c.DrawRect(90, 50, 140, 140, Color(SKColors.Red)));

    public static byte[] BarChart() => Draw(c =>
    {
        c.DrawRect(40, 140, 60, 80, Color(SKColors.Blue));
        c.DrawRect(130, 40, 60, 180, Color(SKColors.Red));
        c.DrawRect(220, 100, 60, 120, Color(SKColors.Green));
    });

    public static byte[] Sign() => Draw(c =>
    {
        using SKFont font = new(SKTypeface.Default, 80);
        c.DrawText("TEA", 80, 145, font, Color(SKColors.Black));
    });
}
```

### Step 2 – A text model cannot see

**Create:** `BlindModel.cs`

```csharp
public static class BlindModel
{
    public static async Task RunAsync()
    {
        Directory.CreateDirectory("output");
        await File.WriteAllBytesAsync("output/red-square.png", TestImages.RedSquare());
        Console.WriteLine(await Ai.AskAsync("What is shown in the picture output/red-square.png? Answer in one sentence."));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await BlindModel.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
I'm unable to see or access images directly, so I cannot determine what is shown in the output/red-square.png file. Please describe the image or provide more details.
```

Open `output\red-square.png` and compare. The model received only the **file name** as text. In our run it honestly said that it cannot see images. Other models, or the same model with another question, may "describe" the picture from the words "red-square", without ever looking. A file path in a prompt is not an image.

### Step 3 – Send the image itself

**Create:** `SeeImages.cs`

```csharp
public static class SeeImages
{
    public static async Task RunAsync()
    {
        foreach (var (name, image) in new[]
        {
            ("red square", TestImages.RedSquare()),
            ("bar chart", TestImages.BarChart()),
            ("sign with the word TEA", TestImages.Sign())
        })
            Console.WriteLine($"Real content: {name} ({image.Length} bytes)\nModel sees  : {await Vision.AskAsync("Describe this image.", image)}\n");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await SeeImages.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Real content: red square (903 bytes)
Model sees  : The image features a square red square that is the main focus. It is surrounded by a white border, which contrasts with the red color of the square. The square is placed in the center of the image, drawing attention to its bold color and shape. The white border adds a sense of balance

Real content: bar chart (927 bytes)
Model sees  : The image features a white background with three vertical bars of different colors - red, blue, and green. The red bar is the tallest, followed by the blue bar, and the green bar is the shortest. The bars are arranged in a row, creating a visually appealing and balanced composition.

Real content: sign with the word TEA (2129 bytes)
Model sees  : The image features a white square with the word "TEA" written in black letters. The word "TEA" is positioned in the center of the square, making it the focal point of the image. The square is set against a gray background, which contrasts with the white of the square
```

**Read the output.** Now the answers come from the pixels. Compare each answer with the real content. The main objects, the colours and the word TEA are right. Now look closely at the bar chart: the model says that the **green** bar is the shortest. In reality it is the **blue** one (80 high, green is 120). Vision models **hallucinate** too, and a wrong detail sounds as confident as a correct one. (The text is cut at 60 tokens.)

### Step 4 – The question matters

> **Concept.** Everything you learned about prompts is also true for images. "Describe this image" gives a general description. A specific request *should* direct the model's attention. How well this works depends on the model.

**Create:** `AskBetter.cs`

```csharp
public static class AskBetter
{
    public static async Task RunAsync()
    {
        byte[] chart = TestImages.BarChart();
        foreach (string question in new[]
        {
            "Describe this image.",
            "Describe the colors in this image.",
            "Which bar is the tallest? Describe it."
        })
            Console.WriteLine($"Q: {question}\nA: {await Vision.AskAsync(question, chart)}\n");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await AskBetter.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Q: Describe this image.
A: The image features a white background with three vertical bars of different colors - red, blue, and green. The red bar is the tallest, followed by the blue bar, and the green bar is the shortest. The bars are arranged in a straight line, creating a visually appealing and balanced design.

Q: Describe the colors in this image.
A: The image features a white background with three vertical bars of different colors - red, blue, and green. The red bar is the tallest, followed by the blue bar, and the green bar is the shortest. The bars are arranged in a straight line, creating a visually appealing and balanced design.

Q: Which bar is the tallest? Describe it.
A: The image features a white background with three vertical bars of different colors: blue, red, and green. The blue bar is located at the top left corner, the red bar is at the top right corner, and the green bar is at the bottom right corner. The bars are arranged in a
```

**Read the output.** In our run the tiny model gave almost the same description each time, and never answered the third question directly. It was trained to *describe*. Stronger models such as `gpt-4.1-mini` follow the question much better. If you need a certain skill, test your model for exactly that skill.

> **Use images for understanding, not for measuring.** For exact values, use the data behind the chart.

### Step 5 – A document: text route or image route?

> **Concept.** A packing slip can reach you as text or as a photo. If you can get the **text**, use it. It is cheaper, faster and more exact.

**Create:** `DocumentRoutes.cs`

```csharp
using System.Diagnostics;

public static class DocumentRoutes
{
    public static async Task RunAsync()
    {
        const string slip = "Packing slip. Order ORD-1001. Customer: Contoso Cafe. Items: 2 tea, 1 mug. Total: 32.08.";
        await Ai.AskAsync("Hi", maxTokens: 1);                   // load the model first, so that only reading is measured
        Stopwatch watch = Stopwatch.StartNew();
        string fromText = await Ai.AskAsync($"Which customer is on this packing slip? Reply with the name only.\n{slip}");
        Console.WriteLine($"Text route : {fromText} ({watch.Elapsed.TotalSeconds:0} s)");

        watch.Restart();
        string fromImage = await Vision.AskAsync("Describe the text in this image.", TestImages.Sign());
        Console.WriteLine($"Image route: {fromImage} ({watch.Elapsed.TotalSeconds:0} s)");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await DocumentRoutes.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Text route : Contoso Cafe (5 s)
Image route: The image features a white square with the word "TEA" written in black letters. The word "TEA" is positioned in the center of the square, surrounded by a gray border. The square is set against a gray background, which further emphasizes the word "TEA" and its (61 s)
```

The text route read a whole slip and returned exactly the value we wanted. The image route needed more time for three large letters, and returned a description that a program must still search. (Its time includes loading the vision model.) Use images only when the information is not available as text.

### Step 6 – Check the file first

> **Concept.** Many upload problems can be found without a model. The first bytes of a file (its **signature**) show the real type. The file name can lie.

**Create:** `CheckFile.cs`

```csharp
public static class CheckFile
{
    private static string Check(byte[]? file)
    {
        if (file is null) return "REJECTED: file not found";
        if (file.Length == 0) return "REJECTED: file is empty";
        if (file.Length > 5_000_000) return "REJECTED: larger than 5 MB, please resize";
        if (file.AsSpan().StartsWith(new byte[] { 0x89, 0x50, 0x4E, 0x47 })) return "OK: image/png";
        if (file.AsSpan().StartsWith(new byte[] { 0xFF, 0xD8, 0xFF })) return "OK: image/jpeg";
        return "REJECTED: not a PNG or JPEG image";
    }

    public static Task RunAsync()
    {
        Console.WriteLine("real picture         : " + Check(TestImages.RedSquare()));
        Console.WriteLine("text named photo.png : " + Check("I am not a picture"u8.ToArray()));
        Console.WriteLine("empty file           : " + Check([]));
        Console.WriteLine("huge file            : " + Check(new byte[6_000_000]));
        Console.WriteLine("missing file         : " + Check(null));
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await CheckFile.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
real picture         : OK: image/png
text named photo.png : REJECTED: not a PNG or JPEG image
empty file           : REJECTED: file is empty
huge file            : REJECTED: larger than 5 MB, please resize
missing file         : REJECTED: file not found
```

> **Tip from testing this lab.** With `moondream`, the same picture saved as **BMP** gave an empty answer, while **PNG** worked. Convert unusual formats to PNG or JPEG before you send them.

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

if (only is "all" or "1") await BlindModel.RunAsync();
if (only is "all" or "2") await SeeImages.RunAsync();
if (only is "all" or "3") await AskBetter.RunAsync();
if (only is "all" or "4") await DocumentRoutes.RunAsync();
if (only is "all" or "5") await CheckFile.RunAsync();
```

## 6. Expected Output

Part 5 is exact. The other parts depend on the model.

| | Text model + file name | Vision model + image |
|---|---|---|
| Information used | Only the words in the prompt | The pixels |
| Cost and time | Low | Higher |
| Typical error | Cannot answer, or pretends to see | Invents small details |

## 7. Verification

1. The file `output\red-square.png` exists and shows a red square.
2. Part 2 mentions the colour red for the first image.
3. Part 5 rejects four of the five files.
4. **Try it.** In part 1, rename the file to `picture1.png` (in both places). What does the text model say now?
5. **Try it.** Load your own photo with `File.ReadAllBytesAsync` and describe it. Use the media type `image/jpeg` for a JPEG.
6. **Try it.** Add a sixth bar in yellow to the chart. Does the model notice it?
7. **Think.** Employees want to photograph customer ID cards and send them to a hosted model. What must you clarify first? (Privacy: which data leaves the company, and whether you are allowed to send it.)

**Key takeaways**

- A multimodal message contains several parts, for example text and image.
- A path or a file name is not an image. Send the bytes and the correct media type.
- Prefer text when you have it, and check important results from images.

You have finished Module 05. Continue with Module 06, where you use these ideas in .NET applications.
