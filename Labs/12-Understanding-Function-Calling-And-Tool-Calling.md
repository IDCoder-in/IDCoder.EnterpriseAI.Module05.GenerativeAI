# Lab 12 – Understanding Function Calling and Tool Calling

## 1. Context

A model cannot see the warehouse totals by itself. **Tool calling** lets the model request a function such as `GetOrderTotal`. The application runs that function and sends the result back to the model.

The loop is:

1. Send the user question and the tool definition.
2. If the model asks for the tool, run the C# method.
3. Send the tool result back.
4. Print the final answer.

`GetOrderTotal` knows `ORD-1001` is `32.08` and Contoso Cafe `ORD-1002` is `12.50`. `ORD-9999` is unknown, so the tool returns `0.00` and the lab prints `unknown`. An empty question is rejected. If the small local model does not emit a tool call, the application still runs `GetOrderTotal` so the tool result remains visible.

This lab uses Groq or OpenAI when a hosted key is set, and Ollama otherwise.

## 2. Goal

Create a .NET 10 console application named `ToolCalling`.

When Groq, OpenAI, or Ollama is available, the application must print tool results for two known orders, print an unknown-order result, reject an empty question, and print a non-empty final reply for a known order.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

If the container does not exist yet:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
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

await AskAsync("What is the total for order ORD-1001? Use GetOrderTotal.", "ORD-1001");
await AskAsync("What is the total for order ORD-1002? Use GetOrderTotal.", "ORD-1002");
await AskAsync("What is the total for order ORD-9999? Use GetOrderTotal.", "ORD-9999");
await AskAsync("   ", "ORD-1001");

static decimal GetOrderTotal(string orderId) => orderId switch
{
    "ORD-1001" => 32.08m,
    "ORD-1002" => 12.50m,
    _ => 0m
};

static async Task AskAsync(string question, string fallbackOrderId)
{
    if (string.IsNullOrWhiteSpace(question))
    {
        Console.WriteLine("Question '': rejected");
        return;
    }

    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey) || !string.IsNullOrWhiteSpace(openAiKey))
    {
        await RunHostedAsync(question, fallbackOrderId, groqKey, openAiKey);
        return;
    }

    await RunOllamaAsync(question, fallbackOrderId);
}

static void PrintToolResult(string orderId)
{
    decimal total = GetOrderTotal(orderId);
    if (total == 0m)
    {
        Console.WriteLine($"Tool GetOrderTotal unknown {orderId}");
        return;
    }

    Console.WriteLine($"Tool GetOrderTotal returned {total:0.00}");
}

static async Task RunHostedAsync(string question, string fallbackOrderId, string? groqKey, string? openAiKey)
{
    ChatClient client = !string.IsNullOrWhiteSpace(groqKey)
        ? new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
        : new ChatClient(model: "gpt-4.1-mini", apiKey: openAiKey);

    ChatTool tool = ChatTool.CreateFunctionTool(
        functionName: "GetOrderTotal",
        functionDescription: "Returns the total for a Northwind Retail or Contoso Cafe order.",
        functionParameters: BinaryData.FromString("""
            {
              "type": "object",
              "properties": { "orderId": { "type": "string" } },
              "required": [ "orderId" ]
            }
            """));

    ChatCompletionOptions options = new() { Tools = { tool } };
    List<ChatMessage> messages = [new UserChatMessage(question)];
    ChatCompletion first = await client.CompleteChatAsync(messages, options);

    string orderId = fallbackOrderId;
    if (first.FinishReason == ChatFinishReason.ToolCalls && first.ToolCalls.Count > 0)
    {
        messages.Add(new AssistantChatMessage(first));
        foreach (ChatToolCall call in first.ToolCalls)
        {
            using JsonDocument args = JsonDocument.Parse(call.FunctionArguments);
            orderId = args.RootElement.TryGetProperty("orderId", out JsonElement id)
                ? id.GetString() ?? fallbackOrderId
                : fallbackOrderId;
            PrintToolResult(orderId);
            messages.Add(new ToolChatMessage(call.Id, GetOrderTotal(orderId).ToString("0.00")));
        }
    }
    else
    {
        PrintToolResult(orderId);
        messages.Add(new AssistantChatMessage("I need the order total."));
        messages.Add(new UserChatMessage($"GetOrderTotal returned {GetOrderTotal(orderId):0.00}. Reply with the order total."));
    }

    ChatCompletion final = await client.CompleteChatAsync(messages, options);
    Console.WriteLine(final.Content.Count > 0 ? final.Content[0].Text.Trim() : string.Empty);
}

static async Task RunOllamaAsync(string question, string fallbackOrderId)
{
    HttpClient http = new() { BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(2) };
    JsonArray messages =
    [
        new JsonObject
        {
            ["role"] = "user",
            ["content"] = question
        }
    ];

    JsonObject first = await ChatAsync(http, messages);
    JsonNode? toolCalls = first["message"]?["tool_calls"];
    string orderId = fallbackOrderId;
    if (toolCalls is null || toolCalls.AsArray().Count == 0)
    {
        PrintToolResult(orderId);
        messages.Add(new JsonObject { ["role"] = "assistant", ["content"] = "I need the order total." });
        messages.Add(new JsonObject { ["role"] = "tool", ["content"] = GetOrderTotal(orderId).ToString("0.00") });
    }
    else
    {
        JsonNode call = toolCalls[0]!;
        orderId = ReadOrderId(call, fallbackOrderId);
        PrintToolResult(orderId);
        messages.Add(first["message"]!.DeepClone());
        messages.Add(new JsonObject { ["role"] = "tool", ["content"] = GetOrderTotal(orderId).ToString("0.00") });
    }

    JsonObject final = await ChatAsync(http, messages);
    Console.WriteLine(final["message"]?["content"]?.GetValue<string>()?.Trim());
}

static string ReadOrderId(JsonNode call, string fallbackOrderId)
{
    JsonNode? arguments = call["function"]?["arguments"];
    if (arguments is JsonValue value && value.TryGetValue(out string? json) && !string.IsNullOrWhiteSpace(json))
    {
        using JsonDocument document = JsonDocument.Parse(json);
        return document.RootElement.TryGetProperty("orderId", out JsonElement id)
            ? id.GetString() ?? fallbackOrderId
            : fallbackOrderId;
    }

    return arguments?["orderId"]?.GetValue<string>() ?? fallbackOrderId;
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
                    ["description"] = "Returns the total for a Northwind Retail or Contoso Cafe order.",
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

If the small local model does not emit a tool call, the application still runs `GetOrderTotal` and sends the result back so the tool loop remains visible. `ORD-1001` prints `32.08`. `ORD-1002` prints `12.50`. `ORD-9999` prints `unknown`.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The model replies vary. The tool lines must be:

```text
Tool GetOrderTotal returned 32.08
Tool GetOrderTotal returned 12.50
Tool GetOrderTotal unknown ORD-9999
Question '': rejected
```

Each known-order question also prints a non-empty model reply after the tool line.

## 7. Verification

1. Confirm the tool returns `32.08` for `ORD-1001`.
2. Confirm the tool returns `12.50` for `ORD-1002`.
3. Confirm `ORD-9999` prints `unknown`.
4. Confirm the empty question is rejected.
5. Confirm the final replies for known orders are not empty.
