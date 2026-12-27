# Module 05 – Generative AI Fundamentals

This module introduces Generative AI for enterprise .NET developers. You will classify AI, machine learning, and Generative AI tasks for Northwind Retail, then inspect transformers, tokens, context windows, and inference parameters with local C# programs. Later labs connect to Groq, OpenAI, Azure OpenAI, and a local Ollama model, then cover prompting, structured JSON, tool calling, embeddings, and multimodal inputs.

The shared scenario is Northwind Retail order `ORD-1001` with total `32.08`. The order contains `SKU-TEA` at `12.50` and `SKU-MUG` at `7.08`, packed at warehouse `WH-NORTH`. Contoso Cafe and Fabrikam Foods appear as related customers in later prompts.

Each executable lab runs more than one input in a single `dotnet run`. Concept labs print exact classification, attention, token, and sampling lines. Provider labs print model replies plus corner cases such as an empty prompt, an unknown order, invalid JSON, or a missing Azure setting. When a hosted key is missing, chat labs fall back to Groq, then OpenAI, then Ollama `llama3.2:1b`. Embeddings use OpenAI `text-embedding-3-small` or Ollama `nomic-embed-text`. Groq has no embedding or vision model in this LearnPath.

## Learning objectives

- Distinguish AI, machine learning, and Generative AI with Northwind Retail tasks.
- Explain transformers, attention, tokens, context windows, and inference parameters.
- Compare hosted and local language models on the same prompts.
- Call Groq, OpenAI, Azure OpenAI, and Ollama from C#.
- Write prompts, including zero-shot and few-shot examples.
- Request structured JSON responses and reject invalid JSON.
- Explain function calling and tool calling, including an unknown order.
- Generate embeddings and send images or documents to a multimodal model.
- Handle empty input, unknown tasks, context overflow, invalid temperature, and missing provider settings.

## Prerequisites

- C# fundamentals, including async methods and JSON serialization.
- Ability to store secrets in environment variables.

## Required software and technology

- .NET 10 SDK
- Git
- Docker Desktop
- Ollama container `learnpath-ollama` with `llama3.2:1b`, `nomic-embed-text`, and `moondream`
- A Groq API key for hosted chat, or an OpenAI API key, or local Ollama
- An OpenAI API key for hosted embeddings, or local Ollama `nomic-embed-text`
- An Azure subscription and Azure OpenAI resource for the Azure path in Lab 07. The same lab runs locally when Azure is not configured.

Never commit API keys. Use placeholders such as `<your-groq-key>`. Each lab shows where to place configuration values.

Local chat and embedding setup:

```powershell
docker start learnpath-ollama
```

If the container does not exist yet:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
docker exec learnpath-ollama ollama pull nomic-embed-text
docker exec learnpath-ollama ollama pull moondream
```

## Labs

1. [Understanding AI, Machine Learning and Generative AI](Labs/01-Understanding-AI-ML-And-Generative-AI.md)
2. [Understanding Large Language Models and Transformers](Labs/02-Understanding-LLMs-And-Transformers.md)
3. [Understanding Tokens, Tokenization and Context Windows](Labs/03-Understanding-Tokens-Tokenization-And-Context-Windows.md)
4. [Exploring LLM Parameters and Model Inference](Labs/04-Exploring-LLM-Parameters-And-Model-Inference.md)
5. [Comparing Hosted and Local Language Models](Labs/05-Comparing-Hosted-And-Local-Language-Models.md)
6. [Connecting to OpenAI and Groq Models](Labs/06-Connecting-To-OpenAI-Models.md)
7. [Connecting to Azure OpenAI](Labs/07-Connecting-To-Azure-OpenAI.md)
8. [Running Local LLMs Using Ollama](Labs/08-Running-Local-LLMs-Using-Ollama.md)
9. [Understanding Prompt Engineering](Labs/09-Understanding-Prompt-Engineering.md)
10. [Implementing Zero-Shot and Few-Shot Prompting](Labs/10-Implementing-Zero-Shot-And-Few-Shot-Prompting.md)
11. [Implementing Structured JSON Responses](Labs/11-Implementing-Structured-JSON-Responses.md)
12. [Understanding Function Calling and Tool Calling](Labs/12-Understanding-Function-Calling-And-Tool-Calling.md)
13. [Generating Embeddings](Labs/13-Generating-Embeddings.md)
14. [Exploring Multimodal AI with Images and Documents](Labs/14-Exploring-Multimodal-AI.md)

## Recommended learning sequence

Follow the labs in the order listed above. Complete the concept labs before the provider labs so the API calls have a clear meaning. Run each lab once and confirm the happy-path lines, then confirm the corner cases printed in the same run, such as an empty prompt, an unknown task, or a missing Azure variable.
