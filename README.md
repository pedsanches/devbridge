# DevBridge

> **Making Technical Work Visible to Non-Technical Stakeholders via AI Translation**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Docs](https://img.shields.io/badge/docs-available-brightgreen.svg)](docs/index.md)

---

## The Problem

Engineering teams perform critical invisible work (refactoring, architecture improvements, technical debt reduction) that non-technical stakeholders often struggle to understand or value.

**DevBridge translates technical activity into business value** using generative AI with strict guardrails, with native support for **DORA** and **SPACE** engineering metrics.

## Quick Start

```bash
# Clone the repository
git clone https://github.com/pedsanches/devbridge.git
cd devbridge

# Copy environment variables
cp .env.example .env

# Start infrastructure (including the AI stack)
docker-compose --profile ai up -d

# Register a repository to monitor
curl -X POST http://localhost:8001/api/v1/repos \
  -H "Content-Type: application/json" \
  -d '{"url": "https://github.com/pedsanches/devbridge"}'
```

**[Full Documentation →](docs/index.md)**

## Architecture

```text
GitHub Webhook → FastAPI → Redis Queue → Celery Worker
                                              ↓
                                    Tree-sitter (AST)
                                              ↓
                                    Presidio (Privacy)
                                              ↓
                                    LangGraph Agent → LLM
                                              ↓
                              PostgreSQL + Qdrant → Chat/Slack
```

## Design Principles

| Principle | Implementation |
|---|---|
| **Zero Financial Hallucination** | The model never invents cost or revenue figures without an explicit `.devbridge.yaml` configuration |
| **Privacy by Design** | Microsoft Presidio sanitizes PII before any payload reaches the LLM |
| **Structured Output** | Pydantic validates every model response |
| **Push over Pull** | Proactive stakeholder updates delivered via Slack |

## Documentation

| Section | Description |
|---|---|
| [Quick Start](docs/getting-started/quick-start.md) | 5-minute setup guide |
| [Architecture](docs/architecture/overview.md) | Technical system overview |
| [Business Rules](docs/business/rules-catalog.md) | Rules catalog |
| [Contributing](docs/development/contributing.md) | Contribution guide |
| [ADRs](docs/architecture/decisions/) | Architecture Decision Records |
| [System Context](docs/system-context.md) | System context map |
| [Agent Guide](docs/agent-guide.md) | Agent instructions |

## Stack

- **Backend:** Python 3.11+, FastAPI, Celery
- **AI:** LangGraph, Instructor, LLM APIs
- **Data:** PostgreSQL, Qdrant, Redis
- **Privacy:** Microsoft Presidio
- **Frontend:** Next.js 15, Vercel AI SDK

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to get started.

## License

MIT — see [LICENSE](LICENSE) for details.
