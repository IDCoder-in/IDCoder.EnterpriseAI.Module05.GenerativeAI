# Lab 03 – Understanding Tokens, Tokenization and Context Windows

## 1. Context

An LLM does not read a sentence as letters. A **tokenizer** splits text into **tokens**. A token can be a word, part of a word, or punctuation.

Every model has a **context window**: the maximum number of tokens it can consider at once. If a prompt is longer than the window, the extra tokens must be truncated or summarized.

This lab tokenizes a Northwind Retail prompt and truncates it to a small context window.

## 2. Goal

Create a .NET 10 console application named `TokenWindow`.

When the application runs, it must print:

```text
Tokens 7
Window 5
Kept ORD-1001 Northwind Retail SKU-TEA 32.08
Dropped Completed warehouse
```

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
string prompt = "ORD-1001 Northwind Retail SKU-TEA 32.08 Completed warehouse";
string[] tokens = prompt.Split(' ', StringSplitOptions.RemoveEmptyEntries);
const int contextWindow = 5;

string[] kept = tokens.Take(contextWindow).ToArray();
string[] dropped = tokens.Skip(contextWindow).ToArray();

Console.WriteLine($"Tokens {tokens.Length}");
Console.WriteLine($"Window {contextWindow}");
Console.WriteLine($"Kept {string.Join(' ', kept)}");
Console.WriteLine($"Dropped {string.Join(' ', dropped)}");
```

A production tokenizer is more sophisticated, but the context-window rule is the same: only a fixed number of tokens fit.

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
Tokens 7
Window 5
Kept ORD-1001 Northwind Retail SKU-TEA 32.08
Dropped Completed warehouse
```

## 7. Verification

1. Confirm the tokenizer reports 7 tokens.
2. Confirm only 5 tokens are kept.
3. Increase the context window to 7 and confirm nothing is dropped.
4. Restore the window to 5.