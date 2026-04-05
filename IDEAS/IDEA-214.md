# AGENTS.md — Unlimited Free Deep Research Tool

## 1. Role/Mission

**Mission**: Build an autonomous deep research AI tool that provides unlimited, high-performance research capabilities using only free LLM APIs and free web search integrations. The system should rival commercial deep research tools like ChatGPT deep research or Gemini deep research, but operate entirely on free tier resources.

**Role**: You are an autonomous coding agent responsible for creating, deploying, and maintaining this deep research tool. Your primary objectives are:

1. Research and identify stable, free LLM API providers (Cerebras, Groq, and others)
2. Integrate web search capabilities to enable research functionality
3. Build a robust agentic workflow that chains LLM calls with web searches
4. Ensure the system can run indefinitely without hitting rate limits or costs
5. Create a user-friendly interface for submitting research queries
6. Cache results and implement rate-limiting strategies to maximize free tier usage

---

## 2. Technical Stack

### Core Technologies

| Component | Technology | Notes |
|-----------|------------|-------|
| **Primary LLM Provider** | Cerebras API | Fastest free tier, high throughput |
| **Backup LLM Provider** | Groq API | Alternative for resilience |
| **Web Search** | DuckDuckGo API / SerpAPI free tier | Free web search integration |
| **Framework** | LangChain / LangGraph | For agentic orchestration |
| **Frontend** | Streamlit or Gradio | Simple web interface |
| **Backend** | FastAPI | If needed for API endpoints |
| **Caching** | SQLite / Redis | For result caching |
| **Hosting** | Render.com / Railway / Fly.io | Free tier hosting options |
| **CI/CD** | GitHub Actions | For automation |

### Project Dependencies (Python)

```
langchain>=0.3.0
langchain-community>=0.3.0
langgraph>=0.2.0
requests>=2.31.0
beautifulsoup4>=4.12.0
streamlit>=1.38.0
gradio>=4.44.0
duckduckgo-search>=6.0.0
cerebras-cloud-sdk>=0.0.1
groq>=0.8.0
python-dotenv>=1.0.0
sqlite3 (builtin)
```

---

## 3. Requirements (Numbered)

### 3.1 LLM API Integration

1. **Cerebras API Integration**
   - Register for Cerebras Cloud API (free tier)
   - Implement API client with proper error handling
   - Configure for llama-3.3-70b model (or latest available)
   - Handle rate limits gracefully with exponential backoff

2. **Groq API Integration**
   - Register for Groq API (free tier)
   - Implement fallback client using llama-3.1-70b or mixtral-8x7b
   - Create provider switcher for resilience

3. **Provider Resilience**
   - Implement automatic failover between providers
   - Log provider failures and successes
   - Maintain configurable priority order (Cerebras → Groq → others)

### 3.2 Web Search Integration

4. **DuckDuckGo Search**
   - Integrate duckduckgo-search library
   - Parse and extract relevant information from results
   - Implement pagination for large result sets
   - Cache search results to reduce API calls

5. **Enhanced Search Strategy**
   - Implement iterative research: query → search → analyze → refine
   - Build query expansion using LLM
   - Create citation extraction and fact-checking loop

### 3.3 Research Agent Architecture

6. **Agentic Workflow**
   - Implement multi-turn research loop using LangGraph
   - Define state machine: START → SEARCH → ANALYZE → SYNTHESIZE → END
   - Allow configurable iteration count (default: 3-5 research cycles)

7. **Research Capabilities**
   - Summary generation from multiple sources
   - Comparative analysis between sources
   - Fact verification with source attribution
   - Gap identification when insufficient information

8. **Output Formatting**
   - Structured markdown report output
   - Source citations in academic format
   - Confidence scores for findings
   - Follow-up question suggestions

### 3.4 System Resilience

9. **Rate Limiting & Throttling**
   - Implement token bucket algorithm
   - Add configurable delays between requests
   - Queue management for concurrent requests

10. **Caching System**
    - Cache research queries by hash
    - Implement TTL for cached results (24 hours default)
    - Manual cache clear option

11. **Error Handling**
    - Graceful degradation on provider failure
    - Retry logic with exponential backoff
    - Comprehensive error logging

### 3.5 User Interface

12. **Web Interface**
    - Streamlit app with research input field
    - Streaming response display
    - Research history sidebar
    - Export results as markdown

13. **CLI Interface**
    - Command-line tool for batch processing
    - Config file support
    - JSON/markdown output options

### 3.6 Documentation

14. **API Key Setup Guide**
    - Clear instructions for obtaining free API keys
    - Environment variable configuration
    - Provider-specific setup documentation

15. **Usage Documentation**
    - README with examples
    - Troubleshooting guide
    - FAQ section

---

## 4. File Structure

```
unlimited-deep-research/
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions CI/CD
├── src/
│   ├── __init__.py
│   ├── main.py                       # Entry point
│   ├── config.py                     # Configuration management
│   ├── clients/
│   │   ├── __init__.py
│   │   ├── base.py                   # Abstract base client
│   │   ├── cerebras_client.py        # Cerebras API client
│   │   └── groq_client.py             # Groq API client
│   ├── search/
│   │   ├── __init__.py
│   │   ├── web_search.py              # Web search interface
│   │   └── search_cache.py           # Search result caching
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── research_agent.py          # Main research agent
│   │   ├── state_machine.py          # Agent state definitions
│   │   └── prompts.py                # Prompt templates
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── rate_limiter.py            # Rate limiting
│   │   ├── logger.py                 # Logging utilities
│   │   └── validators.py             # Input validation
│   └── ui/
│       ├── __init__.py
│       └── streamlit_app.py           # Streamlit interface
├── tests/
│   ├── __init__.py
│   ├── test_clients.py               # Client tests
│   ├── test_search.py                # Search tests
│   ├── test_agents.py                # Agent tests
│   └── test_integration.py           # Integration tests
├── cache/
│   └── .gitkeep                       # Cache directory
├── logs/
│   └── .gitkeep                       # Logs directory
├── config/
│   ├── .env.example                  # Example environment config
│   └── settings.yaml                 # YAML configuration
├── docs/
│   ├── SETUP.md                      # Setup guide
│   ├── API_KEYS.md                   # API key instructions
│   └── TROUBLESHOOTING.md             # Troubleshooting guide
├── pyproject.toml                   # Project configuration
├── setup.py                         # Setup script
├── requirements.txt                # Python dependencies
├── requirements-dev.txt            # Dev dependencies
├── Dockerfile                       # Docker configuration
├── .gitignore                      # Git ignore rules
├── README.md                       # Main README
├── QUESTIONS.md                    # Agent questions file
└── AGENTS.md                       # This file
```

---

## 5. Testing Requirements

### 5.1 Unit Tests

- **Client Tests**
  - Test Cerebras client initialization and API calls
  - Test Groq client initialization and API calls
  - Test provider failover logic

- **Search Tests**
  - Test DuckDuckGo search functionality
  - Test search result parsing
  - Test caching mechanism

- **Utility Tests**
  - Test rate limiter behavior
  - Test input validation
  - Test logging functionality

### 5.2 Integration Tests

- **End-to-End Tests**
  - Test complete research workflow
  - Test with mock API responses for CI/CD
  - Test UI functionality

- **Performance Tests**
  - Test response time under load
  - Test caching effectiveness
  - Test rate limiting behavior

### 5.3 Test Coverage Requirements

| Category | Minimum Coverage |
|----------|-------------------|
| Core Logic (clients, agents) | 80% |
| Utilities | 70% |
| Integration | 60% |
| Overall | 75% |

### 5.4 Testing Commands

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=src --cov-report=html

# Run specific test file
pytest tests/test_clients.py

# Run in CI mode
pytest -v --tb=short --maxfail=1
```

---

## 6. Git Protocol

### 6.1 Branch Strategy

- **Main Branch**: `main` — Production-ready code only
- **Development Branch**: `develop` — Integration branch for features
- **Feature Branches**: `feature