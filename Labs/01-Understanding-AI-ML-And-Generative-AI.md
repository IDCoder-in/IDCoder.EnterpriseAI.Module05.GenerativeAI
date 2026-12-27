# Lab 01 – Understanding AI, Machine Learning and Generative AI

## 1. Context

Northwind Retail uses software in the warehouse, the catalog, and customer service. Those helpers are not the same kind of system.

- **Artificial intelligence (AI)** is the broad goal: software that performs a task that normally needs human judgment. A rules engine that routes a ticket or packs a `WH-NORTH` shipment can still be AI when it follows explicit decisions.
- **Machine learning (ML)** is one way to build AI. The system learns a pattern from examples, such as forecasting demand for `SKU-TEA` or scoring a photo of `SKU-MUG`.
- **Generative AI** is a kind of model that creates new content. Drafting a reply about `ORD-1001` or writing a Contoso Cafe restock email produces text that did not exist as a stored record.

A lookup that prints the stored total `32.08` is automation. A demand forecast trained on past orders is ML. A model that writes a new packing note is Generative AI. Generative AI still learns from examples, and then it creates content.

This lab classifies several Northwind Retail tasks in C#. It also rejects an unknown task and an empty task name so the classifier cannot invent a label.

## 2. Goal

Create a .NET 10 console application named `AiMlGenAi`.

When the application runs, it must print labels for known warehouse, catalog, and customer-service tasks, then reject an unknown task and an empty task.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained. It does not call a model.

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
Classify("Classify ticket");
Classify("Forecast SKU-TEA demand");
Classify("Draft ORD-1001 reply");
Classify("Pack WH-NORTH shipment");
Classify("Write Contoso Cafe restock email");
Classify("Score SKU-MUG photo");
Classify("Predict weather");
Classify("   ");

static void Classify(string task)
{
    if (string.IsNullOrWhiteSpace(task))
    {
        Console.WriteLine("Task '': rejected");
        return;
    }

    string? kind = task switch
    {
        "Classify ticket" => "AI",
        "Pack WH-NORTH shipment" => "AI",
        "Forecast SKU-TEA demand" => "ML",
        "Score SKU-MUG photo" => "ML",
        "Draft ORD-1001 reply" => "GenAI",
        "Write Contoso Cafe restock email" => "GenAI",
        _ => null
    };

    if (kind is null)
    {
        Console.WriteLine($"Task '{task}': unknown");
        return;
    }

    Console.WriteLine($"{task}: {kind}");
}
```

The classifier uses a known-task table. Ticket routing and packing follow rules, so they print `AI`. Demand forecasting and photo scoring learn from examples, so they print `ML`. Reply drafting and restock-email writing create new text, so they print `GenAI`. A task that is not in the table prints `unknown`. An empty name is rejected before classification.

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
Pack WH-NORTH shipment: AI
Write Contoso Cafe restock email: GenAI
Score SKU-MUG photo: ML
Task 'Predict weather': unknown
Task '': rejected
```

## 7. Verification

1. Confirm the ticket and packing tasks print `AI`.
2. Confirm the demand and photo tasks print `ML`.
3. Confirm the reply and restock-email tasks print `GenAI`.
4. Confirm `Predict weather` prints `unknown`.
5. Confirm the empty task is rejected.
6. Confirm the lab does not call an external model.
