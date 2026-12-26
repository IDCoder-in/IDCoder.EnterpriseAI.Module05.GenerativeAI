# Lab 01 – Understanding AI, Machine Learning and Generative AI

## 1. Context

Northwind Retail uses software to help the warehouse. Not every helper is the same kind of system.

- **Artificial intelligence (AI)** is the broad goal: software that performs a task that normally needs human judgment.
- **Machine learning (ML)** is one way to build AI. The system learns a pattern from examples, such as predicting demand for `SKU-TEA`.
- **Generative AI** is a kind of model that creates new content, such as a customer reply about `ORD-1001`.

A rules engine that prints `ORD-1001` is automation. A demand forecast trained on past orders is ML. A model that writes a new packing note is Generative AI.

This lab classifies three Northwind Retail tasks in C#.

## 2. Goal

Create a .NET 10 console application named `AiMlGenAi`.

When the application runs, it must print:

```text
Classify ticket: AI
Forecast SKU-TEA demand: ML
Draft ORD-1001 reply: GenAI
```

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module05\Lab01
cd C:\LearnPath\Module05\Lab01
dotnet new console -n AiMlGenAi -f net10.0
cd AiMlGenAi
```

### Step 2 – Replace Program.cs

```csharp
Classify("Classify ticket", learnsFromExamples: false, createsNewContent: false);
Classify("Forecast SKU-TEA demand", learnsFromExamples: true, createsNewContent: false);
Classify("Draft ORD-1001 reply", learnsFromExamples: true, createsNewContent: true);

static void Classify(string task, bool learnsFromExamples, bool createsNewContent)
{
    string kind = createsNewContent ? "GenAI" : learnsFromExamples ? "ML" : "AI";
    Console.WriteLine($"{task}: {kind}");
}
```

The classifier uses two questions: does the task learn from examples, and does it create new content? Generative AI does both. Traditional ML learns a prediction. A rule-based classifier can still be AI without training a model.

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
Classify ticket: AI
Forecast SKU-TEA demand: ML
Draft ORD-1001 reply: GenAI
```

## 7. Verification

1. Confirm the three tasks print `AI`, `ML`, and `GenAI`.
2. Change the reply task so `createsNewContent` is `false`. It must print `ML`. Restore the original value.
3. Confirm the lab does not call an external model.
4. Write one sentence that explains why drafting a reply is Generative AI.
