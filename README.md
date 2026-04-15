# Onflyt AI Agent Template

Single AI agent powered by [OpenAI Agents SDK](https://github.com/openai/openai-agents-python).

## Features

- **Single Agent** - One agent with web search capability
- **OpenAI Agents SDK** - Production-ready agent framework
- **FastAPI Backend** - REST API for agent interactions
- **Multi-Provider** - OpenAI or Ollama (local)
- **Conversation Threads** - Multi-turn conversations with full context
- **Onflyt Ready** - One-command deployment

## Quick Start

### 1. Install Dependencies

```bash
pip install openai-agents fastapi uvicorn pydantic httpx
```

### 2. Choose Your Provider

**OpenAI (Cloud):**

```bash
echo "OPENAI_API_KEY=sk-..." > .env
```

**Ollama (Local, Free):**

```bash
echo "USE_OLLAMA=1" > .env
echo "MODEL=qwen2.5:3b" >> .env
```

### 3. Run

```bash
uvicorn src.main:app --reload --port 8080 --env-file .env
```

## API Endpoints

```bash
# Health check
curl http://localhost:8080/health

# Chat with agent
curl -X POST http://localhost:8080/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "What is AI?"}'

# Get conversation history
curl http://localhost:8080/chat/history/{thread_id}

# Delete conversation
curl -X DELETE http://localhost:8080/chat/history/{thread_id}
```

## Environment Variables

| Variable         | Required | Default                | Description           |
| ---------------- | -------- | ---------------------- | --------------------- |
| `OPENAI_API_KEY` | Yes\*    | -                      | OpenAI API key        |
| `USE_OLLAMA`     | Yes\*    | -                      | Set to `1` for Ollama |
| `MODEL`          | No       | gpt-4o / qwen2.5:3b    | Model name            |
| `OLLAMA_HOST`    | No       | http://localhost:11434 | Ollama server         |
| `AGENT_NAME`     | No       | assistant              | Agent display name    |

\*Required for either OpenAI or Ollama.

## Ollama Setup

```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Pull model (CPU-friendly)
ollama pull qwen2.5:3b

# Start server
ollama serve
```

## Project Structure

```
ai-agent/
├── src/
│   ├── main.py          # FastAPI app
│   ├── agent.py         # Agent configuration
│   ├── schemas.py       # Pydantic models
│   └── tools/
│       └── web_search.py # Web search tool
├── pyproject.toml
├── .env.example
├── onflyt.json
└── README.md
```

## Deploy on Onflyt

```bash
onflyt login
onflyt init --template ai-agent
cd ai-agent
onflyt deploy
```

Then set `OPENAI_API_KEY` in your project settings.

## License

MIT
