# 🔧 OpenAI Toolkit

> Comprehensive OpenAI API toolkit — GPT-4, DALL-E, Whisper, Embeddings

## Features

- 💬 **Chat Completions** — GPT-4, GPT-4o with streaming and function calling
- 🎨 **Image Generation** — DALL-E 3 with style control
- 🎤 **Speech-to-Text** — Whisper transcription and translation
- 📊 **Embeddings** — text-embedding-3 for semantic search
- 🔧 **Function Calling** — structured tool-use with validation
- 📦 **Batch API** — cost-efficient batch processing
- 🔄 **Assistants API** — stateful agent workflows

## Quick Start

```python
from openai_toolkit import OpenAIClient, EmbeddingStore

client = OpenAIClient()

# Chat with streaming
async for chunk in client.chat_stream("Explain quantum computing"):
    print(chunk, end="")

# Semantic search with embeddings
store = EmbeddingStore(backend="qdrant")
await store.index(documents)
results = await store.search("machine learning optimization")

# Function calling
result = await client.chat_with_tools(
    "What's the weather in London?",
    tools=[weather_tool, search_tool]
)
```

## Integration with Other Providers

```python
from openai_toolkit import MultiProvider

# Fallback chain: OpenAI → Groq → Ollama
provider = MultiProvider(
    primary="openai:gpt-4",
    fallbacks=["groq:llama3", "ollama:mistral"]
)
```

## Tech Stack

- **Language**: Python, TypeScript
- **AI**: OpenAI API, Embeddings, DALL-E, Whisper
- **Vector DB**: Qdrant, Pinecone
- **Infra**: Redis, Docker

## Author

[@redoh](https://github.com/redoh) — Senior Full-Stack Engineer | AI & Machine Learning
