# AGENTS.md - Super Fast AI Chatbot with Web Search & Deep Research

---

## 1. Role/Mission

**Project Name:** NexusAI - Intelligent Multi-Provider Chatbot

**Mission:** Build an autonomous, high-performance AI chatbot system that intelligently routes user prompts to the optimal LLM provider based on prompt type detection, while seamlessly integrating web search and deep research capabilities. The system must demonstrate provider rotation with intelligent fallbacks, real-time cost/intelligence/time estimates, and self-healing behavior.

**Core Objectives:**
- Auto-detect whether a prompt is simple conversation, general knowledge, current events, code generation, deep research, or specialized analysis
- Select the most cost-effective and appropriate LLM provider per request
- Integrate web search API for real-time information retrieval
- Provide multi-turn deep research with iterative investigation
- Show transparent metrics: estimated intelligence level, response time, and cost before execution
- Implement robust fallbacks when primary providers fail
- Achieve sub-3-second response times for simple queries

**Target Users:** Developers, researchers, and power users who need fast, intelligent AI responses with transparency

---

## 2. Technical Stack

### Core Technologies
- **Runtime:** Node.js 18+ (ESM modules)
- **Language:** TypeScript
- **Package Manager:** npm

### LLM Providers (Free Tiers)
| Provider | API | Free Tier Limits | Best For |
|----------|-----|------------------|----------|
| OpenAI | `gpt-3.5-turbo` | $5/3 months | General conversation, code |
| Anthropic | `claude-3-haiku-20240307` | 500k tokens/month | Reasoning, analysis |
| Google Gemini | `gemini-1.5-flash` | 15 requests/min | Multi-modal, speed |
| Mistral | `mistral-small-latest` | Free endpoint | European focus |

### Search APIs (Free Tiers)
| Provider | API | Free Tier Limits |
|----------|-----|------------------|
| Brave Search | `https://api.search.brave.com/res/v1/web/search` | 2000 requests/month |
| DuckDuckGo | Instant Answer API | Unlimited (rate-limited) |
| SerpAPI | `https://serpapi.com/search.json` | 100 searches/month (free) |

### Data & Caching
- **In-Memory Cache:** Node.js built-in cache (for session)
- **Rate Limiting:** `express-rate-limit` middleware
- **Request Queue:** Native AsyncQueue with concurrency control

### HTTP & API
- **HTTP Client:** Native `fetch` API with custom retry logic
- **Error Handling:** Custom error classes with provider context
- **Timeout Management:** AbortController with configurable timeouts

### Utilities
- **Environment:** `dotenv` for configuration
- **Logging:** `pino` for structured JSON logging
- **Validation:** `zod` for response schema validation

---

## 3. Requirements

### Phase 1: Core Infrastructure (Items 2.1, 2.2 Prerequisites)

**R1.1** Create project scaffolding with TypeScript, ESM modules, and dotenv configuration

**R1.2** Implement environment variable management with `.env.example` template containing:
```
# LLM Providers
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
GEMINI_API_KEY=
MISTRAL_API_KEY=

# Search APIs
BRAVE_SEARCH_API_KEY=
SERPAPI_API_KEY=

# System
DEFAULT_PROVIDER=openai
fallback_PROVIDER=anthropic
LOG_LEVEL=info
```

**R1.3** Build centralized logging system with pino that tracks:
- Request ID (UUID)
- Timestamp (ISO 8601)
- Provider used
- Response time
- Token usage (estimated)
- Error context

### Phase 2: LLM Integration Core

**R2.1** Create provider abstraction layer (`src/providers/`) with interface:
- `name: string`
- `model: string`
- `maxTokens: number`
- `supportsSystem: boolean`
- `async complete(prompt: Prompt): Promise