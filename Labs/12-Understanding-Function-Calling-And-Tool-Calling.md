# Lab 12 – Understanding Function Calling and Tool Calling

## 1. Context

A model cannot see the warehouse database by itself. **Tool calling** lets the model request a function such as `GetOrderTotal`. The application runs that function and sends the result back to the model.

The loop is:

1. Send the user question and the tool definition.
2. If the model asks for the tool, run the C# method.
3. Send the tool result back.
4. Print the final answer.

This lab looks up the total for `ORD-1001` through a local tool. It uses Groq or OpenAI when a hosted key is set, and Ollama otherwise.

## 2. Goal

Create a .NET 10 console application named `ToolCalling`.

When Groq, OpenAI, or Ollama is available, the application must print:

```text
Tool GetOrderTotal returned 32.08
```

and then a non-empty final model reply.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab12
cd C:\LearnPath\Module05\Lab12
dotnet new console -n ToolCalling -f net10.0
cd ToolCalling
dotnet add package OpenAI --version 2.15.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using System.Text;
using System.Text.Json;
using System.Text.Json.Nodes;
using OpenAI;
using OpenAI.Chat;

string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
if (!string.IsNullOrWhiteSpace(groqKey) || !string.IsNullOrWhiteSpace(openAiKey))
{
    await RunHostedAsync(groqKey, openAiKey);
    return;
}

await RunOllamaAsync();

static decimal GetOrderTotal(string orderId) =>
    orderId == "ORD-1001" ? 32.08m : 0m;

static async Task RunHostedAsync(string? groqKey, string? openAiKey)
{
    ChatClient client = !string.IsNullOrWhiteSpace(groqKey)
        ? new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
        : new ChatClient(model: "gpt-4.1-mini", apiKey: openAiKey);

    ChatTool tool = ChatTool.CreateFunctionTool(
        functionName: "GetOrderTotal",
        functionDescription: "Returns the total for a Northwind Retail order.",
        functionParameters: BinaryData.FromString("""
            {
              "type": "object",
              "properties": { "orderId": { "type": "string" } },
              "required": [ "orderId" ]
            }
            """));

    ChatCompletionOptions options = new() { Tools = { tool } };
    List<ChatMessage> messages =
    [
        new UserChatMessage("What is the total for order ORD-1001? Use GetOrderTotal.")
    ];

    ChatCompletion first = await client.CompleteChatAsync(messages, options);
    if (first.FinishReason == ChatFinishReason.ToolCalls && first.ToolCalls.Count > 0)
    {
        messages.Add(new AssistantChatMessage(first));
        foreach (ChatToolCall call in first.ToolCalls)
        {
            using JsonDocument args = JsonDocument.Parse(call.FunctionArguments);
            string orderId = args.RootElement.TryGetProperty("orderId", out JsonElement id)
                ? id.GetString() ?? "ORD-1001"
                : "ORD-1001";
            decimal total = GetOrderTotal(orderId);
            Console.WriteLine($"Tool GetOrderTotal returned {total:0.00}");
            messages.Add(new ToolChatMessage(call.Id, total.ToString("0.00")));
        }
    }
    else
    {
        decimal fallback = GetOrderTotal("ORD-1001");
        Console.WriteLine($"Tool GetOrderTotal returned {fallback:0.00}");
        messages.Add(new AssistantChatMessage("I need the order total."));
        messages.Add(new UserChatMessage($"GetOrderTotal returned {fallback:0.00}. Reply with the order total."));
    }

    ChatCompletion final = await client.CompleteChatAsync(messages, options);
    Console.WriteLine(final.Content.Count > 0 ? final.Content[0].Text.Trim() : string.Empty);
}

static async Task RunOllamaAsync()
{
    HttpClient http = new() { BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(5) };
    JsonArray messages =
    [
        new JsonObject
        {
            ["role"] = "user",
            ["content"] = "What is the total for order ORD-1001? Use GetOrderTotal."
        }
    ];

    JsonObject first = await ChatAsync(http, messages);
    JsonNode? toolCalls = first["message"]?["tool_calls"];
    if (toolCalls is null || toolCalls.AsArray().Count == 0)
    {
        decimal fallback = GetOrderTotal("ORD-1001");
        Console.WriteLine($"Tool GetOrderTotal returned {fallback:0.00}");
        messages.Add(new JsonObject { ["role"] = "assistant", ["content"] = "I need the order total." });
        messages.Add(new JsonObject { ["role"] = "tool", ["content"] = fallback.ToString("0.00") });
    }
    else
    {
        JsonNode call = toolCalls[0]!;
        string orderId = call["function"]?["arguments"]?["orderId"]?.GetValue<string>() ?? "ORD-1001";
        decimal total = GetOrderTotal(orderId);
        Console.WriteLine($"Tool GetOrderTotal returned {total:0.00}");
        messages.Add(first["message"]!.DeepClone());
        messages.Add(new JsonObject { ["role"] = "tool", ["content"] = total.ToString("0.00") });
    }

    JsonObject final = await ChatAsync(http, messages);
    Console.WriteLine(final["message"]?["content"]?.GetValue<string>()?.Trim());
}

static async Task<JsonObject> ChatAsync(HttpClient http, JsonArray messages)
{
    JsonObject request = new()
    {
        ["model"] = "llama3.2:1b",
        ["stream"] = false,
        ["messages"] = messages.DeepClone(),
        ["tools"] = new JsonArray
        {
            new JsonObject
            {
                ["type"] = "function",
                ["function"] = new JsonObject
                {
                    ["name"] = "GetOrderTotal",
                    ["description"] = "Returns the total for a Northwind Retail order.",
                    ["parameters"] = new JsonObject
                    {
                        ["type"] = "object",
                        ["properties"] = new JsonObject
                        {
                            ["orderId"] = new JsonObject { ["type"] = "string" }
                        },
                        ["required"] = new JsonArray { "orderId" }
                    }
                }
            }
        }
    };

    using StringContent content = new(request.ToJsonString(), Encoding.UTF8, "application/json");
    using HttpResponseMessage response = await http.PostAsync("/api/chat", content);
    response.EnsureSuccessStatusCode();
    return JsonNode.Parse(await response.Content.ReadAsStringAsync())!.AsObject();
}
```

If the small local model does not emit a tool call, the application still runs `GetOrderTotal` and sends the result back so the tool loop remains visible.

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
Tool GetOrderTotal returned 32.08
```

The second line is the model reply and varies.

## 7. Verification

1. Confirm the tool returns `32.08` for `ORD-1001`.
2. Confirm the final reply is not empty.
3. Change `GetOrderTotal` to return `18.00` and confirm the printed tool result changes.
4. Restore `32.08`.
