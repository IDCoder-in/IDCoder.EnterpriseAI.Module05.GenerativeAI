# Lab 07 – Connecting to Azure OpenAI

## 1. Context

**Azure OpenAI** offers OpenAI models as a service inside **your own Azure subscription**. The models are similar to the ones in Lab 06. What changes is the *address*, the *name you use* and the *way you sign in*.

> **Concept – public library or company library.** OpenAI's API is a public library: one address for everybody, and you ask for a book by its title. Azure OpenAI is a private library inside your company building: your own address, your own access rules, and **your own labels on the shelves**.

| | OpenAI | Azure OpenAI |
|---|---|---|
| Address | The same for everybody | Your resource: `https://<resource>.openai.azure.com/` |
| You ask for | A model name, `gpt-4.1-mini` | Your **deployment** name, for example `support-chat` |
| Sign in with | API key | API key **or** Microsoft Entra ID (no key) |
| Region and network | The provider decides | You choose the region and can use private networking |
| Bill | OpenAI | Your Azure subscription |

> **Concept – deployment.** In Azure you first *deploy* a model and give that deployment a name. Your code uses the **deployment name**. Using the model name instead is the number one beginner mistake, and results in HTTP 404.

## 2. Goal

- See exactly how the Azure request address is built.
- Check the configuration and get a clear message when something is missing.
- Compare key sign-in with keyless sign-in.
- Send a prompt, if you have an Azure OpenAI resource.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- For part 3 only: an Azure subscription with an Azure OpenAI resource and one chat model deployment

**No Azure subscription?** Parts 1 and 2 run without one and contain the important ideas. Part 3 then explains what is missing and makes no call.

This lab stands alone. You do not need code from any other lab.

## 4. Step-by-Step Practice

### Step 1 – Create the Azure resource (optional)

1. In the [Azure portal](https://portal.azure.com/), create an **Azure OpenAI** resource.
2. Open it in the Azure AI Foundry portal, choose **Deployments**, and deploy a chat model. Give the deployment a name such as `support-chat`.
3. Copy the **endpoint** and one **key** from the resource's *Keys and Endpoint* page.

Portal names change from time to time, but you always need these three values: endpoint, key, deployment name.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab07
cd C:\LearnPath\Module05\Lab07
dotnet new console -n AzureOpenAiChat -f net10.0
cd AzureOpenAiChat
dotnet add package Azure.AI.OpenAI --version 2.1.0
dotnet add package Azure.Identity --version 1.13.2
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

### Step 3 – How the address differs

**Create:** `Addresses.cs`

```csharp
public static class Addresses
{
    private static string OpenAi() => "https://api.openai.com/v1/chat/completions";

    private static string Azure(string resource, string deployment, string apiVersion) =>
        $"https://{resource}.openai.azure.com/openai/deployments/{deployment}/chat/completions?api-version={apiVersion}";

    public static Task RunAsync()
    {
        Console.WriteLine("OpenAI, any model (the model name is in the JSON body):");
        Console.WriteLine("  " + OpenAi());
        Console.WriteLine("Azure, support team:");
        Console.WriteLine("  " + Azure("contoso-ai", "support-chat", "2024-10-21"));
        Console.WriteLine("Azure, same resource, other deployment:");
        Console.WriteLine("  " + Azure("contoso-ai", "cheap-classifier", "2024-10-21"));
        Console.WriteLine("Azure, resource in another region:");
        Console.WriteLine("  " + Azure("contoso-ai-europe", "support-chat", "2024-10-21"));
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Addresses.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
OpenAI, any model (the model name is in the JSON body):
  https://api.openai.com/v1/chat/completions
Azure, support team:
  https://contoso-ai.openai.azure.com/openai/deployments/support-chat/chat/completions?api-version=2024-10-21
Azure, same resource, other deployment:
  https://contoso-ai.openai.azure.com/openai/deployments/cheap-classifier/chat/completions?api-version=2024-10-21
Azure, resource in another region:
  https://contoso-ai-europe.openai.azure.com/openai/deployments/support-chat/chat/completions?api-version=2024-10-21
```

**Read the output.** In Azure the deployment is part of the *address*. This has a practical benefit: an administrator can point `support-chat` at a newer model, and your code does not change.

### Step 4 – Check the configuration first

> **Concept – fail early, fail clearly.** Without a check, a missing setting appears later as a confusing error deep inside a library. With a check, the program tells you exactly what to fix.

**Create:** `AzureSettings.cs`

```csharp
public sealed record AzureSettings(string? Endpoint, string? ApiKey, string? Deployment)
{
    public static AzureSettings FromEnvironment() => new(
        Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT"),
        Environment.GetEnvironmentVariable("AZURE_OPENAI_API_KEY"),
        Environment.GetEnvironmentVariable("AZURE_OPENAI_DEPLOYMENT"));

    // Returns every problem at once, so the user does not fix them one by one.
    public List<string> Problems()
    {
        List<string> problems = [];
        if (string.IsNullOrWhiteSpace(Endpoint)) problems.Add("AZURE_OPENAI_ENDPOINT is missing");
        else if (!Uri.TryCreate(Endpoint, UriKind.Absolute, out Uri? uri) || uri.Scheme != "https")
            problems.Add("AZURE_OPENAI_ENDPOINT must be a full https:// address");
        if (string.IsNullOrWhiteSpace(Deployment)) problems.Add("AZURE_OPENAI_DEPLOYMENT is missing");
        return problems;
    }

    // An empty key is allowed: it means "sign in with Microsoft Entra ID".
    public string SignIn => string.IsNullOrWhiteSpace(ApiKey) ? "Microsoft Entra ID (keyless)" : "API key";

    public static Task RunAsync()
    {
        (string Label, AzureSettings Settings)[] cases =
        [
            ("nothing set", new(null, null, null)),
            ("https:// forgotten", new("contoso-ai.openai.azure.com", "key", "support-chat")),
            ("deployment forgotten", new("https://contoso-ai.openai.azure.com/", "key", "")),
            ("complete, with key", new("https://contoso-ai.openai.azure.com/", "key", "support-chat")),
            ("complete, no key", new("https://contoso-ai.openai.azure.com/", null, "support-chat"))
        ];
        foreach (var (label, settings) in cases)
        {
            List<string> problems = settings.Problems();
            Console.WriteLine($"{label,-21}: " + (problems.Count == 0 ? $"OK, sign in with {settings.SignIn}" : string.Join("; ", problems)));
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await AzureSettings.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
nothing set          : AZURE_OPENAI_ENDPOINT is missing; AZURE_OPENAI_DEPLOYMENT is missing
https:// forgotten   : AZURE_OPENAI_ENDPOINT must be a full https:// address
deployment forgotten : AZURE_OPENAI_DEPLOYMENT is missing
complete, with key   : OK, sign in with API key
complete, no key     : OK, sign in with Microsoft Entra ID (keyless)
```

### Step 5 – Key or keyless, then call

> **Concept – keyless sign-in.** A key is a password that can leak and must be replaced regularly. With **Microsoft Entra ID**, your app proves its identity to Azure and gets a short-lived token. There is no secret to store. `DefaultAzureCredential` uses your `az login` on your laptop and the app's *managed identity* in Azure, with the same code. Your account needs the role **Cognitive Services OpenAI User** on the resource.

**Create:** `AzureChat.cs`

```csharp
using System.ClientModel;
using Azure.AI.OpenAI;
using Azure.Identity;
using OpenAI.Chat;

public static class AzureChat
{
    public static async Task RunAsync()
    {
        AzureSettings settings = AzureSettings.FromEnvironment();
        List<string> problems = settings.Problems();
        if (problems.Count > 0)
        {
            Console.WriteLine("Azure call skipped: " + string.Join("; ", problems));
            return;
        }

        Uri endpoint = new(settings.Endpoint!);
        AzureOpenAIClient azure = string.IsNullOrWhiteSpace(settings.ApiKey)
            ? new(endpoint, new DefaultAzureCredential())            // keyless
            : new(endpoint, new ApiKeyCredential(settings.ApiKey));  // key

        ChatClient chat = azure.GetChatClient(settings.Deployment);  // the DEPLOYMENT name, not the model name
        Console.WriteLine($"Signed in with {settings.SignIn}");

        foreach (string question in new[] { "Name one kind of tea. Reply with the name only.", "What is 12 + 7? Reply with the number only." })
        {
            try
            {
                ChatCompletion reply = await chat.CompleteChatAsync(question);
                Console.WriteLine($"{question} -> {reply.Content[0].Text}");
            }
            catch (ClientResultException ex)
            {
                Console.WriteLine($"HTTP {ex.Status}: " + (ex.Status switch
                {
                    401 => "wrong key, or a key from another resource",
                    403 => "your account has no role on this resource, or the network blocks you",
                    404 => "deployment not found. Did you use the model name by mistake?",
                    429 => "the deployment's token-per-minute quota is used up",
                    _ => ex.Message
                }));
            }
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await AzureChat.RunAsync();
```

```powershell
dotnet run -- 3
```

Output **without** Azure settings:

```text
Azure call skipped: AZURE_OPENAI_ENDPOINT is missing; AZURE_OPENAI_DEPLOYMENT is missing
```

With an Azure resource, set the values and run part 3 again:

```powershell
$env:AZURE_OPENAI_ENDPOINT = "https://<resource>.openai.azure.com/"
$env:AZURE_OPENAI_DEPLOYMENT = "<deployment-name>"
$env:AZURE_OPENAI_API_KEY = "<your-azure-openai-key>"   # leave this out for keyless, and run: az login
dotnet run -- 3
```

You should then see `Signed in with API key` (or `Microsoft Entra ID (keyless)`), followed by two short answers. The outputs printed in this lab were captured without an Azure subscription, so check this last step on your own resource.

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

if (only is "all" or "1") await Addresses.RunAsync();
if (only is "all" or "2") await AzureSettings.RunAsync();
if (only is "all" or "3") await AzureChat.RunAsync();
```

## 6. Expected Output

| Situation | What you see |
|---|---|
| Setting missing | Its exact name |
| Endpoint without `https://` | "must be a full https:// address" |
| Model name used as deployment name | HTTP 404 with a hint |
| Key left empty | Keyless sign-in is used |

## 7. Verification

1. In part 1, find the deployment name inside the Azure address. It does not appear in the OpenAI address.
2. Part 2 reports **both** missing settings for "nothing set", not only the first.
3. **Try it.** Set only `AZURE_OPENAI_ENDPOINT` to `http://test` and run part 3. Is the message helpful?
4. **Try it (with Azure).** Change the deployment name to `wrong` and confirm the 404 hint.
5. **Think.** Your company must keep customer data in the EU and does not allow stored passwords. Which two Azure features from this lab help?

**Key takeaways**

- Azure uses *your* endpoint and *your* deployment name.
- Prefer keyless sign-in: there is nothing to leak.
- Validate the configuration before the first call.

Next: [Lab 08 – Running Local LLMs Using Ollama](08-Running-Local-LLMs-Using-Ollama.md)
