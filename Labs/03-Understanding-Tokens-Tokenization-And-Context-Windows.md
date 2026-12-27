# Lab 03 – Understanding Tokens, Tokenization and Context Windows

## 1. Context

An LLM does not read a sentence as letters. A **tokenizer** splits text into **tokens**. A token can be a word, part of a word, or punctuation.

Every model has a **context window**: the maximum number of tokens it can consider at once. If a Northwind packing prompt is longer than the window, the extra tokens must be truncated or summarized. A short `SKU-MUG` prompt can fit entirely. An empty prompt has nothing to tokenize. A window of `0` cannot keep any tokens.

This lab tokenizes several Northwind Retail prompts with a space splitter so the counts stay visible, then applies a small context window.

## 2. Goal

Create a .NET 10 console application named `TokenWindow`.

When the application runs, it must print token counts for a long prompt, a short prompt, and a Contoso Cafe prompt. It must also reject empty text and an invalid window.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained. The tokenizer splits on spaces so the counts stay visible.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab03
cd C:\LearnPath\Module05\Lab03
dotnet new console -n TokenWindow -f net10.0
cd TokenWindow
```

### Step 2 – Replace Program.cs

```csharp
Tokenize("long", "ORD-1001 Northwind Retail SKU-TEA 32.08 Completed warehouse", window: 5);
Tokenize("short", "SKU-MUG 7.08 WH-NORTH", window: 5);
Tokenize("cafe", "Contoso Cafe restock SKU-TEA 12.50", window: 3);
Tokenize("empty", "   ", window: 5);
Tokenize("bad-window", "ORD-1001 Northwind Retail", window: 0);

static void Tokenize(string name, string prompt, int window)
{
    if (string.IsNullOrWhiteSpace(prompt))
    {
        Console.WriteLine("Text '': rejected");
        return;
    }

    if (window <= 0)
    {
        Console.WriteLine("Window 0: rejected");
        return;
    }

    string[] tokens = prompt.Split(' ', StringSplitOptions.RemoveEmptyEntries);
    string[] kept = tokens.Take(window).ToArray();
    string[] dropped = tokens.Skip(window).ToArray();

    Console.WriteLine($"Prompt {name}");
    Console.WriteLine($"Tokens {tokens.Length}");
    Console.WriteLine($"Window {window}");
    Console.WriteLine($"Kept {string.Join(' ', kept)}");
    Console.WriteLine(dropped.Length == 0 ? "Dropped none" : $"Dropped {string.Join(' ', dropped)}");
    Console.WriteLine(tokens.Length > window ? "Overflow True" : "Overflow False");
}
```

A production tokenizer is more sophisticated, but the context-window rule is the same: only a fixed number of tokens fit. The long `ORD-1001` prompt overflows a window of 5. The short mug prompt fits. The Contoso Cafe prompt overflows a window of 3. Empty text and a zero window are rejected before tokenization.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Prompt long
Tokens 7
Window 5
Kept ORD-1001 Northwind Retail SKU-TEA 32.08
Dropped Completed warehouse
Overflow True
Prompt short
Tokens 3
Window 5
Kept SKU-MUG 7.08 WH-NORTH
Dropped none
Overflow False
Prompt cafe
Tokens 5
Window 3
Kept Contoso Cafe restock
Dropped SKU-TEA 12.50
Overflow True
Text '': rejected
Window 0: rejected
```

## 7. Verification

1. Confirm the long prompt reports 7 tokens and drops `Completed warehouse`.
2. Confirm the short prompt keeps every token and prints `Dropped none`.
3. Confirm the Contoso Cafe prompt overflows a window of 3.
4. Confirm empty text is rejected.
5. Confirm window `0` is rejected.
