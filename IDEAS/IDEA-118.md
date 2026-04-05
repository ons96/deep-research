# AGENTS.md - Free Chatbot with Web Search and Deep Research

## 1. Role/Mission

**Role:** AI Coding Agent
**Mission:** Create a free, open-source chatbot application with web search and deep research capabilities that dynamically routes to the best available reasoning model for each task, using only free resources and APIs.

**Primary Objectives:**
- Build a fully functional chat interface with web search integration
- Implement intelligent model routing to select optimal reasoning models (DeepSeek, Claude, GPT-4) based on task complexity and availability
- Enable "deep research" mode for complex research tasks requiring multi-step reasoning
- Ensure unlimited or high usage limits by utilizing free-tier APIs and self-hosted alternatives
- Deploy as a self-hosted solution requiring no paid subscriptions

---

## 2. Technical Stack

### Core Technologies
| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **Frontend** | HTML/CSS/JS (Vanilla or minimal framework) | Lightweight, easy to deploy anywhere |
| **Backend API** | Python + FastAPI | Fast, async support, great for AI integrations |
| **Local Models** | Ollama | Free local LLM inference with open-source models |
| **Model Aggregation** | OpenRouter | Free tier access to multiple models (DeepSeek, Claude, GPT-4) |
| **Web Search** | SearXNG (self-hosted) OR duckduckgo HTML | Free privacy-respecting search engine |
| **Container** | Docker + Docker Compose | Easy deployment and scaling |

### Model Options (Free Tier Priority)
1. **OpenRouter Free Tier** - Provides free credits for: DeepSeek R1, Claude 3.5 Haiku, GPT-4o Mini
2. **Ollama** - Run models locally: DeepSeek R1, Llama 3, Mistral (no API costs)
3. **KoboldAI** - Free API for various open-source models
4. **Groq** - Free fast inference API

### Search API Options
- **SearXNG** - Self-hosted metasearch (free)
- **DuckDuckGo Instant Answer API** - Free simple search
- **SerpAPI** - Free tier available (limited)
- **Jina AI Reader** - Free web content extraction

---

## 3. Requirements

### Phase 1: Core Infrastructure
1. [ ] Set up project structure with Docker Compose
2. [ ] Implement FastAPI backend with chat endpoints
3. [ ] Configure Ollama for local model inference
4. [ ] Integrate OpenRouter for free-tier external models
5. [ ] Set up SearXNG or alternative for web search

### Phase 2: Chat Interface
6. [ ] Create responsive web UI with chat interface
7. [ ] Implement real-time streaming responses
8. [ ] Add chat history persistence (JSON/SQLite)
9. [ ] Implement markdown rendering for code/math

### Phase 3: Model Routing Intelligence
10. [ ] Build model selection algorithm based on:
    - Task complexity assessment
    - Model availability status
    - Context window requirements
    - Language detection
11. [ ] Add automatic fallback when primary model fails
12. [ ] Implement cost tracking (free tier usage monitoring)

### Phase 4: Research Capabilities
13. [ ] Implement "Deep Research" mode with:
    - Multi-step query decomposition
    - Web search integration
    - Source citation and verification
    - Structured report generation
14. [ ] Add research prompting templates
15. [ ] Implement parallel search and analysis

### Phase 5: Polish & Deployment
16. [ ] Add configuration file (config.yaml)
17. [ ] Implement health checks and monitoring
18. [ ] Add rate limiting for free APIs
19. [ ] Create deployment documentation

---

## 4. File Structure

```
free-chatbot/
├── .github/
│   └── workflows/
│       └── ci.yml                  # GitHub Actions CI workflow
├── api/
│   ├── __init__.py
│   ├── main.py                     # FastAPI application
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── chat.py                 # Chat endpoints
│   │   ├── search.py               # Search endpoints
│   │   └── models.py               # Model management
│   ├── services/
│   │   ├── __init__.py
│   │   ├── llm_router.py           # Intelligent model routing
│   │   ├── search_service.py       # Web search integration
│   │   └── research_service.py     # Deep research logic
│   └── models/
│       ├── __init__.py
│       └── schemas.py               # Pydantic models
├── frontend/
│   ├── index.html                  # Main chat interface
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── app.js                  # Main frontend logic
│   │   └── chat.js                 # Chat handling
│   └── assets/
├── config/
│   └── config.yaml                 # Configuration file
├── docker-compose.yml              # Docker orchestration
├── Dockerfile.api                  # API container
├── Dockerfile.frontend             # Frontend container
├── searxng/
│   └── searxng.yaml               # SearXNG config (optional)
├── requirements.txt               # Python dependencies
├── tests/
│   ├── __init__.py
│   ├── test_api.py
│   ├── test_router.py
│   └── test_search.py
├── .gitignore
├── README.md                       # Setup instructions
└── QUESTIONS.md                    # Questions for human review
```

---

## 5. Testing Requirements

### Unit Tests
- [ ] Test model router selection logic
- [ ] Test search service responses
- [ ] Test API endpoints with mocked services

### Integration Tests
- [ ] Test full chat flow with mock LLM
- [ ] Test research mode with real search
- [ ] Test Docker composition

### Manual Verification
- [ ] Verify chat interface loads correctly
- [ ] Test streaming responses work
- [ ] Verify model fallback on failure
- [ ] Test deep research produces structured output

### Performance Requirements
- [ ] First response time