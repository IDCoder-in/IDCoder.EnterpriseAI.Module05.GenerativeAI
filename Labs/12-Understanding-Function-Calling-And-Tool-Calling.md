# Lab 12 – Understanding Function Calling and Tool Calling

## 1. Context

A model cannot see the warehouse database by itself. **Tool calling** lets the model request a function such as `GetOrderTotal`. The application runs that function and sends the result back to the model.

The loop is:

1. Send the user question and the tool definition.
2. If the model asks for the tool, run the C# method.
3. Send the tool result back.
4. Print the final answer.

This lab looks up the total for `ORD-1001` through a local tool and the Ollama chat API.

## 2. Goal

Create a .NET 10 console application named `ToolCalling`.

When Ollama is running, the application must print:

```text
Tool GetOrderTotal returned 32.08
```

and then a non-empty final model reply.

## 3. Prerequisites

- .NET 10 SDK
- Ollama with `llama3.2:1b` at `localhost:11434`
- PowerShell or another terminal

```powershell
dotnet --version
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
```

### Step 2 – Replace Program.cs

```csharp
using System.Text;
using System.Text.Json;
using System.Text.Json.Nodes;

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
    messages.Add(new JsonObject
    {
        ["role"] = "assistant",
        ["content"] = "I need the order total."
    });
    messages.Add(new JsonObject
    {
        ["role"] = "tool",
        ["content"] = fallback.ToString("0.00")
    });
}
else
{
    JsonNode call = toolCalls[0]!;
    string orderId = call["function"]?["arguments"]?["orderId"]?.GetValue<string>() ?? "ORD-1001";
    decimal total = GetOrderTotal(orderId);
    Console.WriteLine($"Tool GetOrderTotal returned {total:0.00}");
    messages.Add(first["message"]!.DeepClone());
    messages.Add(new JsonObject
    {
        ["role"] = "tool",
        ["content"] = total.ToString("0.00")
    });
}

JsonObject final = await ChatAsync(http, messages);
Console.WriteLine(final["message"]?["content"]?.GetValue<string>()?.Trim());

static decimal GetOrderTotal(string orderId) =>
    orderId == "ORD-1001" ? 32.08m : 0m;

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
