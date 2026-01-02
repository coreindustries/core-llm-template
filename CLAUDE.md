# Claude Code Instructions

## Project Overview

This is a **Python LLM client library** providing a provider-agnostic abstraction layer for interacting with large language models.

## Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3.12+ |
| Package Manager | uv (ALWAYS use uv, never pip) |
| Validation | Pydantic |
| Settings | pydantic-settings |
| Testing | pytest, pytest-asyncio, pytest-cov |
| Linting | ruff |
| Type Checking | mypy (strict mode) |

## Critical Rules

### Package Management

```bash
# ALWAYS use uv
uv sync                    # Install dependencies
uv add package-name        # Add dependency
uv run python script.py    # Run Python
uv run pytest              # Run tests

# NEVER do this
pip install x              # NO!
python script.py           # NO - use uv run
```

### Code Standards

1. **Type hints required** on ALL functions and class attributes
2. **Docstrings required** on all public functions/classes (Google style)
3. **100% test coverage** required
4. **ruff** for linting and formatting
5. **mypy strict mode** for type checking

### File Organization

```
src/core_llm/           # Source code
├── __init__.py         # Public API exports
├── base.py             # BaseLLMClient abstract class
├── config.py           # AISettings configuration
├── models.py           # Pydantic models
├── exceptions.py       # Custom exceptions
├── tracking.py         # Token usage tracking
├── clients/
│   └── openai.py       # OpenAI implementation
└── prompts/
    └── base.py         # Prompt templates
tests/                  # Test files
└── unit/               # Unit tests
```

### Environment Variables

- Use `pydantic-settings` for configuration
- Store in `.env` file (never commit)
- All settings use `AI_` prefix
- Load via `get_ai_settings()`

## Testing

```bash
# Run all tests
uv run pytest

# With coverage
uv run pytest --cov=src --cov-report=term-missing

# Specific test
uv run pytest tests/unit/test_config.py -v
```

## Common Patterns

### Adding a New Provider

1. Create `src/core_llm/clients/provider_name.py`
2. Implement `BaseLLMClient` abstract class
3. Add to `__init__.py` exports
4. Update `get_ai_client()` factory function
5. Add tests in `tests/unit/test_provider_name.py`

### Provider Implementation

```python
from core_llm.base import BaseLLMClient
from core_llm.models import ChatRequest, ChatResponse

class NewProviderClient(BaseLLMClient):
    @property
    def provider(self) -> str:
        return "new_provider"

    async def chat(self, request: ChatRequest) -> ChatResponse:
        # Implementation
        pass

    async def chat_stream(self, request: ChatRequest) -> AsyncIterator[str]:
        # Implementation
        pass

    async def embed(self, request: EmbeddingRequest) -> EmbeddingResponse:
        # Implementation
        pass

    async def close(self) -> None:
        # Cleanup
        pass
```

### Adding Configuration

```python
# In config.py
class AISettings(BaseSettings):
    new_setting: str = "default"
```

## When Making Changes

1. **Read existing code first** - Understand patterns before modifying
2. **Follow existing conventions** - Match the codebase style
3. **Write tests** - 100% coverage required
4. **Run checks** before committing:
   ```bash
   uv run ruff check src/ tests/
   uv run ruff format src/ tests/
   uv run mypy src/
   uv run pytest
   ```

## Useful Commands

```bash
# Development
uv sync --all-extras             # Install all deps

# Quality
uv run ruff check --fix src/     # Lint and fix
uv run ruff format src/          # Format
uv run mypy src/                 # Type check

# Testing
uv run pytest                    # Run tests
uv run pytest -x                 # Stop on first failure
uv run pytest --cov=src          # With coverage
```
