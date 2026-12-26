# Lab 09 – Understanding Prompt Engineering

## 1. Context

A **prompt** is the instruction you send to the model. Small wording changes can change the answer. Useful prompts usually include:

- The role, such as warehouse assistant
- The facts, such as `ORD-1001` and total `32.08`
- The output shape, such as one sentence

This lab sends a weak prompt and a stronger prompt to the local Ollama model and prints both replies.

## 2. Goal

Create a .NET 10 console application named `PromptEngineering`.

When Ollama is running, the application must print a non-empty reply for both the weak prompt and the structured prompt.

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
mkdir C:\LearnPath\Module05\Lab09
cd C:\LearnPath\Module05\Lab09
dotnet new console -n PromptEngineering -f net10.0
cd PromptEngineering
```

### Step 2 – Replace Program.cs

```csharp
using System.Text;
using System.Text.Json;

HttpClient http = new() { BaseAddress = new Uri("http://localhost:11434"), Timeout = TimeSpan.FromMinutes(5) };

Console.WriteLine("Weak prompt:");
Console.WriteLine(await AskAsync(http, "ORD-1001?"));
Console.WriteLine("Structured prompt:");
Console.WriteLine(await AskAsync(
    http,
    "You are a Northwind Retail assistant. Order ORD-1001 belongs to Northwind Retail and totals 32.08. Reply with one sentence that includes the order ID and total."));

static async Task<string> AskAsync(HttpClient http, string prompt)
{
    var request = new
    {
        model = "llama3.2:1b",
        stream = false,
        messages = new[] { new { role = "user", content = prompt } }
    };

    using StringContent content = new(JsonSerializer.Serialize(request), Encoding.UTF8, "application/json");
    using HttpResponseMessage response = await http.PostAsync("/api/chat", content);
    response.EnsureSuccessStatusCode();
    using JsonDocument document = JsonDocument.Parse(await response.Content.ReadAsStringAsync());
    return (document.RootElement.GetProperty("message").GetProperty("content").GetString() ?? string.Empty).Trim();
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

The model text varies. The application must print both headings and a non-empty reply under each heading.

## 7. Verification

1. Confirm both replies are non-empty.
2. Confirm the structured prompt includes the order ID, customer, total, and output shape.
3. Remove the total from the structured prompt and compare the replies.
4. Restore the original prompt.
