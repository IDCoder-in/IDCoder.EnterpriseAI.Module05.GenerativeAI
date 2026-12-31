# Lab 08 – Running Local LLMs Using Ollama

## 1. Context

**Ollama** is a program that downloads open models and runs them on your own computer. Your data stays with you, there is no bill per call, and it works offline.

> **Concept – Docker for models.** If you know Docker, you already understand Ollama. `ollama pull` downloads a model, `ollama list` shows what you have, and a small server answers requests on port `11434`.

```text
Your C# app ──HTTP──▶ Ollama server (localhost:11434) ──▶ model file loaded in memory
```

| Command | Meaning |
|---|---|
| `ollama pull qwen2.5:3b` | Download a model |
| `ollama list` | Show downloaded models |
| `ollama ps` | Show models **in memory** right now |
| `ollama rm <model>` | Delete a model from disk |

> **Concept – reading a model name.** `qwen2.5:3b` = family `qwen2.5`, size **3b** (3 billion learned numbers). Most downloads are **quantized**: the numbers are stored with fewer digits, so the model is much smaller and only slightly less accurate. It is like a compressed JPEG photo.

## 2. Goal

- Check from C# whether Ollama is running and which models it has.
- Call Ollama through its own API and read its timing data.
- Call it through the OpenAI-compatible API.
- See the effect of keeping a model in memory.
- Turn the three most common failures into helpful messages.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b
docker exec learnpath-ollama ollama list
```

You can also install Ollama directly from <https://ollama.com/download>. Then leave out `docker exec learnpath-ollama` from the commands.

This lab stands alone and needs no API key.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab08
cd C:\LearnPath\Module05\Lab08
dotnet new console -n OllamaBasics -f net10.0
cd OllamaBasics
dotnet add package OpenAI --version 2.15.0
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

### Step 2 – Is it running? What can it do?

**Create:** `Inspect.cs`

```csharp
using System.Text.Json;

public static class Inspect
{
    public static async Task RunAsync()
    {
        using HttpClient http = new() { Timeout = TimeSpan.FromSeconds(5) };
        using JsonDocument json = JsonDocument.Parse(await http.GetStringAsync("http://localhost:11434/api/tags"));

        Console.WriteLine($"{"model",-26} {"size",8}  {"numbers",-8} compression");
        foreach (JsonElement m in json.RootElement.GetProperty("models").EnumerateArray())
        {
            JsonElement details = m.GetProperty("details");
            Console.WriteLine($"{m.GetProperty("name").GetString(),-26} {m.GetProperty("size").GetInt64() / 1e9,5:0.0} GB  " +
                $"{details.GetProperty("parameter_size").GetString(),-8} {details.GetProperty("quantization_level").GetString()}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Inspect.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
model                          size  numbers  compression
qwen2.5:3b                   1.9 GB  3.1B     Q4_K_M
llama3.2:3b                  2.0 GB  3.2B     Q4_K_M
bge-m3:latest                1.2 GB  566.70M  F16
nomic-embed-text:latest      0.3 GB  137M     F16
moondream:latest             1.7 GB  1B       Q4_0
llama3.2:1b                  1.3 GB  1.2B     Q8_0
```

Your list shows the models **you** downloaded. Compare the "numbers" and "size" columns. A plain, uncompressed model needs 2 GB for each billion numbers. `Q4` means about 4 bits per number instead of 16.

### Step 3 – Ollama's own API: with timing

> **Concept.** Ollama's native endpoint `/api/chat` returns extra information: how long the model took to **load**, to **read** your prompt and to **write** the answer.

**Create:** `NativeApi.cs`

```csharp
using System.Net.Http.Json;
using System.Text.Json;

public static class NativeApi
{
    private static readonly HttpClient Http = new()
    {
        BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(3)
    };

    public static async Task<JsonElement> ChatAsync(string prompt, string keepAlive = "5m")
    {
        var request = new
        {
            model = "qwen2.5:3b",
            stream = false,                                   // one complete answer
            keep_alive = keepAlive,                           // how long the model stays in memory
            options = new { temperature = 0, num_predict = 60 },
            messages = new[] { new { role = "user", content = prompt } }
        };
        using HttpResponseMessage response = await Http.PostAsJsonAsync("/api/chat", request);
        response.EnsureSuccessStatusCode();
        return await response.Content.ReadFromJsonAsync<JsonElement>();
    }

    public static double Seconds(JsonElement r, string name) =>
        r.TryGetProperty(name, out JsonElement value) ? value.GetInt64() / 1e9 : 0;   // nanoseconds

    public static async Task RunAsync()
    {
        string longText = string.Concat(Enumerable.Repeat("The parcel left the warehouse on Monday. ", 20));
        foreach (var (label, prompt) in new[]
        {
            ("short prompt", "Name one kind of tea. Reply with the name only."),
            ("long prompt", longText + "\nOn which day did the parcel leave? Reply with one word."),
            ("long answer", "Describe how tea is grown.")
        })
        {
            JsonElement r = await ChatAsync(prompt);
            Console.WriteLine($"[{label}] {r.GetProperty("message").GetProperty("content").GetString()!.Trim().ReplaceLineEndings(" ")}");
            Console.WriteLine($"  read {r.GetProperty("prompt_eval_count")} tokens in {Seconds(r, "prompt_eval_duration"):0.0} s, " +
                $"wrote {r.GetProperty("eval_count")} tokens in {Seconds(r, "eval_duration"):0.0} s");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await NativeApi.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
[short prompt] Green Tea
  read 41 tokens in 1.0 s, wrote 3 tokens in 0.2 s
[long prompt] Monday
  read 203 tokens in 8.1 s, wrote 2 tokens in 0.1 s
[long answer] Tea is grown in a variety of climates and conditions around the world, but the basic process of growing tea involves several key steps. Here's a general overview of how tea is typically grown:  1. **Selection of Tea Plants**: Tea is grown from the Camellia sinensis plant, which
  read 35 tokens in 0.6 s, wrote 60 tokens in 6.6 s
```

**Read the output.** Reading and writing are two separate costs. A long prompt costs reading time, even when the answer is one word. A long answer costs writing time. Writing one token is much slower than reading one. The last answer is cut because of `num_predict = 60`, Ollama's name for max tokens.

### Step 4 – Cold start or warm start

> **Concept.** Before the first answer, Ollama must load several gigabytes from disk into memory (**cold start**). The model then stays there for 5 minutes by default (**warm**). `keep_alive` changes this time. `"0"` unloads the model immediately.

**Create:** `ColdAndWarm.cs`

```csharp
using System.Text.Json;

public static class ColdAndWarm
{
    public static async Task RunAsync()
    {
        const string prompt = "Say OK.";
        await NativeApi.ChatAsync(prompt, keepAlive: "0");      // unload, so the next call starts cold
        await Task.Delay(2000);

        foreach (string label in new[] { "cold", "warm", "warm" })
        {
            JsonElement r = await NativeApi.ChatAsync(prompt);
            Console.WriteLine($"{label}: load {NativeApi.Seconds(r, "load_duration"),5:0.00} s, total {NativeApi.Seconds(r, "total_duration"),5:0.00} s");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await ColdAndWarm.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
cold: load 20.87 s, total 27.94 s
warm: load  0.01 s, total  0.86 s
warm: load  0.00 s, total  0.51 s
```

Keep a model warm for a chat application. Unload it when memory is short, for example before you load a second model.

### Step 5 – The OpenAI-compatible API

> **Concept.** Ollama also understands OpenAI's request format at `/v1`. Use it when you want the same code to work with a hosted provider later. The key is required by the SDK but ignored by Ollama.

**Create:** `CompatibleApi.cs`

```csharp
using System.ClientModel;
using OpenAI;
using OpenAI.Chat;

public static class CompatibleApi
{
    public static ChatClient Client(string model, string address = "http://localhost:11434/v1") => new(
        model, new ApiKeyCredential("ollama"),
        new OpenAIClientOptions { Endpoint = new Uri(address), NetworkTimeout = TimeSpan.FromMinutes(3) });

    public static async Task RunAsync()
    {
        ChatCompletion reply = await Client("qwen2.5:3b").CompleteChatAsync(
            [new UserChatMessage("Name one kind of tea. Reply with the name only.")],
            new ChatCompletionOptions { Temperature = 0 });
        Console.WriteLine($"Answer: {reply.Content[0].Text.Trim()}, {reply.Usage.TotalTokenCount} tokens");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await CompatibleApi.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Answer: Green Tea, 44 tokens
```

| | Native `/api/chat` | Compatible `/v1` |
|---|---|---|
| Load and timing data | Yes | No |
| `keep_alive` and other Ollama options | Yes | Not all |
| Same code for OpenAI or Groq | No | **Yes** |

### Step 6 – Helpful messages when it fails

**Create:** `Failures.cs`

```csharp
using System.ClientModel;
using OpenAI.Chat;

public static class Failures
{
    private static async Task<string> AskSafelyAsync(string model, string address)
    {
        try
        {
            using CancellationTokenSource timeout = new(TimeSpan.FromSeconds(60));
            ChatCompletion reply = await CompatibleApi.Client(model, address)
                .CompleteChatAsync([new UserChatMessage("Say OK.")], cancellationToken: timeout.Token);
            return "OK: " + reply.Content[0].Text.Trim();
        }
        catch (ClientResultException ex) when (ex.Status == 404)
        {
            return $"Model not downloaded. Run: ollama pull {model}";
        }
        catch (OperationCanceledException)
        {
            return "Too slow. Use a smaller model or a shorter prompt.";
        }
        catch (Exception)
        {
            return "Ollama is not running. Run: docker start learnpath-ollama";
        }
    }

    public static async Task RunAsync()
    {
        Console.WriteLine("Everything fine  : " + await AskSafelyAsync("qwen2.5:3b", "http://localhost:11434/v1"));
        Console.WriteLine("Model not pulled : " + await AskSafelyAsync("not-downloaded:1b", "http://localhost:11434/v1"));
        Console.WriteLine("Server stopped   : " + await AskSafelyAsync("qwen2.5:3b", "http://localhost:9/v1"));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await Failures.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
Everything fine  : OK: OK.
Model not pulled : Model not downloaded. Run: ollama pull not-downloaded:1b
Server stopped   : Ollama is not running. Run: docker start learnpath-ollama
```

The same failure without this code is a long stack trace. Now the user knows which command to run.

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

if (only is "all" or "1") await Inspect.RunAsync();
if (only is "all" or "2") await NativeApi.RunAsync();
if (only is "all" or "3") await ColdAndWarm.RunAsync();
if (only is "all" or "4") await CompatibleApi.RunAsync();
if (only is "all" or "5") await Failures.RunAsync();
```

## 6. Expected Output

Times depend on your machine. The outputs above come from a laptop without a GPU. These patterns should hold:

- The cold call has a load time of seconds. Warm calls load in a fraction of a second.
- The long prompt spends more time reading. The long answer spends more time writing.
- Each failure prints the command that fixes it.

## 7. Verification

1. Run `docker exec learnpath-ollama ollama list` and compare it with part 1.
2. Run part 2, then `docker exec learnpath-ollama ollama ps`. The model is still in memory.
3. **Try it.** Turn off your network and run part 4. It still works, because nothing leaves your computer.
4. **Try it.** Pull `llama3.2:1b`, change the model name in part 2, and compare speed and quality.
5. **Think.** Why is a cold start a problem for a website but not for a nightly batch job?

**Key takeaways**

- Ollama runs open models on your machine behind a simple HTTP API.
- Memory is the main limit. Choose a model size that fits it.
- Use the compatible API for portable code, and the native API for timing and memory control.

Next: [Lab 09 – Understanding Prompt Engineering](09-Understanding-Prompt-Engineering.md)
