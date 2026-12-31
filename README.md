# Module 05 – Generative AI Fundamentals

This module explains how Generative AI works and how to talk to a model from C#. It starts with the basic ideas (tokens, context window, temperature), then connects to hosted and local models, and ends with prompting, JSON, tools, embeddings and images.

## How each lab works

Each lab is an **independent lesson about one topic**. It is not a part of a larger project, and you do not need code from any other lab. You can start with the lab that interests you.

Every lab follows the same path:

1. **Context** explains the idea in simple words, with an everyday comparison.
2. Each step starts with a **Concept** box. You read *what* and *why* before you write code.
3. You add **one small file per idea** and run only this part, for example `dotnet run -- 2`.
4. You compare: **without and with** the concept, or several inputs with the same code.
5. **Read the output** explains what you see, including mistakes that models make.
6. **Verification** has checks, small experiments (**Try it**) and the key takeaways.

> **Your output will look different.** Models do not always write the same words. The printed outputs come from real runs with the local model named below. Compare the *pattern*, not each word. Labs or parts that do not call a model are marked, and there your output should match.

## Learning objectives

- Decide whether a task needs rules, machine learning or Generative AI.
- Explain tokens, attention, the context window and sampling in your own words.
- Compare models with your own tasks.
- Call Groq, OpenAI, Azure OpenAI and Ollama from C#.
- Write clear prompts, with and without examples.
- Get JSON that a program can read, and offer C# methods as tools.
- Compare texts by meaning, and send images to a model.

## Prerequisites

- C# basics: methods, records, `async`/`await`.

## Setup

You need the **.NET 10 SDK** and **one** model provider. The labs choose a provider in this order:

| Provider | Setting | Chat model |
|---|---|---|
| Groq (hosted) | `GROQ_API_KEY` | `openai/gpt-oss-20b` |
| OpenAI (hosted) | `OPENAI_API_KEY` | `gpt-4.1-mini` |
| Ollama (local, free) | nothing | `qwen2.5:3b` |

A few labs are about one provider or use another order. They say so in their prerequisites.

For the local way, install Docker Desktop and run this once:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b   # chat
docker exec learnpath-ollama ollama pull nomic-embed-text   # embeddings
docker exec learnpath-ollama ollama pull llama3.2:1b   # small model for comparisons
docker exec learnpath-ollama ollama pull moondream   # images, Lab 14
```

Later, `docker start learnpath-ollama` is enough. Without a graphics card, a short answer takes some seconds.

> **Why `qwen2.5:3b`?** The smaller `llama3.2:1b` is faster, but it often failed at classification and tool calls when we tested the labs. On a computer with little memory you can still use it: `$env:OLLAMA_MODEL = "llama3.2:1b"`.

Never write a real API key in a source file. Use environment variables or user secrets.

Groq has no embedding and no image model in this LearnPath. For Labs 13 and 14, use OpenAI or Ollama. Only Lab 07 has a part that needs an Azure subscription, and the rest of that lab works without it.

## Labs

| Lab | The question it answers | What you compare |
|---|---|---|
| 1. [Understanding AI, Machine Learning and Generative AI](Labs/01-Understanding-AI-ML-And-Generative-AI.md) | Do I need AI at all? | Rules, learning from examples, generating text |
| 2. [Understanding Large Language Models and Transformers](Labs/02-Understanding-LLMs-And-Transformers.md) | How does a model produce text? | Word order and attention, one token at a time |
| 3. [Understanding Tokens, Tokenization and Context Windows](Labs/03-Understanding-Tokens-Tokenization-And-Context-Windows.md) | What is a token, and when is a prompt too long? | English, other languages and code; fits or does not fit |
| 4. [Exploring LLM Parameters and Model Inference](Labs/04-Exploring-LLM-Parameters-And-Model-Inference.md) | What do temperature and the other settings change? | The same prompt with low and high values |
| 5. [Comparing Hosted and Local Language Models](Labs/05-Comparing-Hosted-And-Local-Language-Models.md) | Which model should I use? | A small and a larger model on the same tasks |
| 6. [Connecting to OpenAI and Groq Models](Labs/06-Connecting-To-OpenAI-Models.md) | What is sent over the network? | Plain HTTP and the SDK; with and without a system message |
| 7. [Connecting to Azure OpenAI](Labs/07-Connecting-To-Azure-OpenAI.md) | How does Azure OpenAI differ? | OpenAI and Azure addresses, key and keyless |
| 8. [Running Local LLMs Using Ollama](Labs/08-Running-Local-LLMs-Using-Ollama.md) | How do I run a model on my own computer? | Cold and warm start, short and long prompts |
| 9. [Understanding Prompt Engineering](Labs/09-Understanding-Prompt-Engineering.md) | How do I write a good prompt? | Seven techniques, each without and with it |
| 10. [Implementing Zero-Shot and Few-Shot Prompting](Labs/10-Implementing-Zero-Shot-And-Few-Shot-Prompting.md) | When do examples help? | No examples, one, several, and bad ones |
| 11. [Implementing Structured JSON Responses](Labs/11-Implementing-Structured-JSON-Responses.md) | How does a program read an answer? | Free text, JSON request, JSON schema |
| 12. [Understanding Function Calling and Tool Calling](Labs/12-Understanding-Function-Calling-And-Tool-Calling.md) | How can a model use my C# methods? | Without and with a tool |
| 13. [Generating Embeddings](Labs/13-Generating-Embeddings.md) | How can a computer compare meaning? | Shared words and similar meaning |
| 14. [Exploring Multimodal AI with Images and Documents](Labs/14-Exploring-Multimodal-AI.md) | Can a model see? | A file name and the real image; text route and image route |

## Recommended learning sequence

New to AI? Follow the order of the table. In a hurry? Do Labs 03, 04, 09 and 11 first. They explain most of what you will see later.
