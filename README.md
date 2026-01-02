# core-llm

Provider-agnostic LLM client abstraction with token tracking and prompt templates.

## Features

- **Provider Abstraction**: Clean interface for multiple LLM providers (currently OpenAI)
- **Chat Completions**: Regular and streaming chat with full type safety
- **Embeddings**: Text embedding generation with dimension support
- **Token Tracking**: Automatic usage tracking with cost estimation
- **Prompt Templates**: Type-safe prompt management with variable validation
- **Error Handling**: Specific exception types for different failure scenarios

## Installation

```bash
# Using uv (recommended)
uv add core-llm

# With OpenAI support
uv add core-llm[openai]

# For development
uv add core-llm[dev,openai]
```

## Quick Start

```python
from core_llm import get_ai_client, ChatMessage, ChatRequest

# Get the AI client (singleton pattern)
client = get_ai_client()

# Send a chat request
messages = [
    ChatMessage.system("You are a helpful assistant."),
    ChatMessage.user("What is Python?")
]
request = ChatRequest(messages=messages, temperature=0.7)
response = await client.chat(request)

print(response.content)
print(f"Tokens used: {response.usage.total_tokens}")
```

## Configuration

Set via environment variables (`.env` file):

```bash
# Required for OpenAI
AI_OPENAI_API_KEY=sk-...

# Optional settings
AI_OPENAI_MODEL=gpt-4o-mini
AI_OPENAI_EMBEDDING_MODEL=text-embedding-3-small
AI_OPENAI_EMBEDDING_DIMENSIONS=1536
AI_TIMEOUT=60.0
AI_MAX_RETRIES=3
```

## Usage Examples

### Chat Completions

```python
from core_llm import get_ai_client, ChatMessage, ChatRequest

client = get_ai_client()

# Regular completion
response = await client.chat(ChatRequest(
    messages=[ChatMessage.user("Hello!")],
    temperature=0.7,
    max_tokens=500
))

# Streaming
async for chunk in client.chat_stream(request):
    print(chunk, end="")
```

### Embeddings

```python
from core_llm import get_ai_client, EmbeddingRequest

client = get_ai_client()
response = await client.embed(EmbeddingRequest(texts=["Hello world"]))
vector = response.embeddings[0]  # list[float]
```

### Prompt Templates

```python
from core_llm import PromptTemplate

template = PromptTemplate(
    name="summary",
    template="Summarize this text in {style} style:\n\n{text}",
    variables=["style", "text"]
)

prompt = template.render(style="brief", text="Long document...")
```

### Token Tracking

```python
from core_llm import get_token_tracker

tracker = get_token_tracker()
total = tracker.get_total()

print(f"Total tokens: {total.total_tokens}")
print(f"Estimated cost: ${total.cost_usd:.4f}")
print(f"By model: {tracker.get_by_model()}")
```

### Error Handling

```python
from core_llm.exceptions import (
    RateLimitError,
    AuthenticationError,
    ContextLengthExceededError
)

try:
    response = await client.chat(request)
except RateLimitError as e:
    print(f"Rate limited, retry after: {e.retry_after}s")
except AuthenticationError:
    print("Check your API key")
except ContextLengthExceededError as e:
    print(f"Input too long: {e.requested_tokens} > {e.max_tokens}")
```

## API Reference

### Factory Functions

- `get_ai_client(provider="openai")` - Get AI client singleton
- `close_ai_client()` - Close the global client (call on shutdown)
- `get_ai_settings()` - Get configuration settings
- `get_token_tracker()` - Get global token tracker

### Models

- `ChatMessage` - Chat message with `.system()`, `.user()`, `.assistant()` factory methods
- `ChatRequest` - Chat completion request parameters
- `ChatResponse` - Chat completion response with content and usage
- `EmbeddingRequest` - Embedding generation request
- `EmbeddingResponse` - Embedding response with vectors
- `TokenUsage` - Token counts (prompt, completion, total)

### Exceptions

- `AIClientError` - Base exception
- `RateLimitError` - API rate limit (429)
- `AuthenticationError` - Auth failure (401)
- `InvalidRequestError` - Bad request (400)
- `ModelNotFoundError` - Model not found (404)
- `ContextLengthExceededError` - Input too long

## Development

```bash
# Install dependencies
uv sync --all-extras

# Run tests
uv run pytest

# Run with coverage
uv run pytest --cov=src --cov-report=term-missing

# Lint and format
uv run ruff check src/ tests/
uv run ruff format src/ tests/

# Type check
uv run mypy src/
```

## License

MIT
