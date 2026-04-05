# AI Web Search/Research Tool (Perplexity Replacement)

## AGENTS.md

---

## 1. Role/Mission

You are an autonomous AI coding agent tasked with building a **Perplexity replacement** - an AI-powered web search and research tool. Your mission is to create a system that:

- **Fetches real-time information** from the web using search APIs
- **Processes and synthesizes** information using a fast LLM
- **Provides accurate, actionable summaries** with verified facts
- **Finds real prices** for products, services, or data
- **Eliminates hallucinations** through iterative verification
- **Delivers concise, user-ready answers** in seconds

You will operate autonomously on GitHub Actions, making independent technical decisions while adhering to the requirements below. When encountering blockers or ambiguous requirements, document them in `QUESTIONS.md` and continue with other work.

---

## 2. Technical Stack

### Core Technologies

| Component | Technology | Free Tier Status |
|-----------|-----------|-------------------|
| **Search API** | Serper API (Google Search) or Brave Search API | Free tier available (2,500/month Serper, 2,000/month Brave) |
| **LLM** | Ollama with Mistral or Llama3.2 (local) | Completely free, self-hosted |
| **Web Framework** | FastAPI (Python) | Open source, free |
| **Async HTTP** | httpx | Open source, free |
| **HTML Parsing** | BeautifulSoup4, lxml | Open source, free |
| **LLM Integration** | Ollama Python client | Open source, free |
| **Deployment** | Docker + GitHub Actions | Free tier |

### Development Tools

- **Python**: 3.11+ 
- **Virtual Environment**: uv or venv
- **Testing**: pytest + pytest-asyncio
- **Type Checking**: mypy
- **Code Formatting**: black, isort

### External Services (Free Tier Only)

- **Serper API** (https://serper.dev) - Free: 2,500 queries/month
- **Brave Search API** (https://brave.com/api) - Free: 2,000 queries/month
- **Ollama** (https://ollama.com) - Completely free, local LLM

---

## 3. Requirements (Numbered)

### 3.1 Search Functionality
1. Implement a search client that queries at least one free search API (Serper or Brave)
2. Return raw search results with title, URL, snippet, and metadata
3. Support both web search and news search modes
4. Implement rate limiting to stay within free tier limits
5. Handle API errors gracefully with fallback options

### 3.2 Web Scraping & Content Extraction
6. Build a content extractor that fetches and parses webpages
7. Extract main content, removing ads, navigation, and clutter
8. Limit content to most relevant 2,000-4,000 characters per source
9. Handle anti-scraping protections (user-agent rotation, timeouts)
10. Support parallel fetching of multiple sources

### 3.3 Fact Verification System
11. Implement iterative verification - cross-reference facts across 2+ sources
12. Flag statements that cannot be verified or conflict
13. Provide source citations with direct links
14. Detect and warn about potential hallucinations
15. Calculate confidence scores for answers

### 3.4 Price Finding
16. Add specialized price search functionality (query "price", "cost", "$" patterns)
17. Parse structured data, reviews, and product pages for pricing
18. Return the most recent/relevant price found with source and date
19. Handle currency conversion display when needed

### 3.5 LLM Summarization
20. Integrate Ollama with Mistral or Llama3.2 for summarization
21. Design prompts that enforce brevity (50-150 words for simple queries)
22. Include verified sources in the prompt context
23. Include instruction to cite sources in responses
24. Handle LLM timeouts gracefully

### 3.6 API Server
25. Build FastAPI server with `/search`, `/research`, and `/price` endpoints
26. Support GET and POST methods
27. Return JSON responses with structured fields
28. Implement request queuing/timeout (30 second max)
29. Add health check endpoint

### 3.7 Performance Requirements
30. Complete search + LLM processing in under 30 seconds
31. Support concurrent requests (up to 3 parallel)
32. Cache recent queries to reduce API calls

### 3.8 Error Handling
33. Return meaningful error messages for all failure modes
34. Implement retry logic with exponential backoff
35. Log all errors with timestamps for debugging

---

## 4. File Structure

```
perplexity-replacement/
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions CI workflow
├── src/
│   ├── __init__.py
│   ├── main.py                       # FastAPI application entry point
│   ├── config.py                     # Configuration and settings
│   ├── search/
│   │   ├── __init__.py
│   │   ├── client.py                 # Search API client
│   │   ├── serper_client.py           # Serper API implementation
│   │   └── brave_client.py            # Brave Search API implementation
│   ├── scraping/
│   │   ├── __init__.py
│   │   ├── fetcher.py                 # Web content fetcher
│   │   └── parser.py                  # HTML parser and cleaner
│   ├── verification/
│   │   ├── __init__.py
│   │   ├── fact_verifier.py          # Fact verification logic
│   │   └── price_finder.py            # Price extraction logic
│   ├── llm/
│   │   ├── __init__.py
│   │   ├── client.py                  # Ollama client wrapper
│   │   └── prompts.py                 # Prompt templates
│   ├── models/
│   │   ├── __init__.py
│   │   ├── schemas.py                # Pydantic request/response models
│   │   └── exceptions.py             # Custom exceptions
│   ├── services/
│   │   ├── __init__.py
│   │   └── research_service.py       # Main research orchestration
│   └── utils/
│       ├── __init__.py
│       ├── rate_limiter.py            # Rate limiting utility
│       └── logger.py                 # Logging configuration
├── tests/
│   ├── __init__.py
│   ├── test_search/
│   │   ├── __init__.py
│   │   └── test_clients.py            # Search client tests
│   ├── test_scraping/
│   │   ├── __init__.py
│   │   └── test_parser.py             # Parser tests
│   ├── test_verification/
│   │   ├── __init__.py
│   │   └── test_fact_verifier.py      # Verification tests
│   ├── test_llm/
│   │   ├── __init__.py
│   │   └── test_client.py             # LLM client tests
│   ├── test_api/
│   │   ├── __init__.py
│   │   └── test_routes.py             # API route tests
│   └── conftest.py                   # Pytest fixtures
├── scripts/
│   ├── setup_ollama.sh               # Ollama setup script
│   └── run_tests.sh                  # Test runner script
├── docker/
│   ├── Dockerfile                    # Main Dockerfile
│   ├── Dockerfile.ollama              # Ollama Dockerfile
│   └── docker-compose.yml            # Compose for full stack
├── .gitignore
├── requirements.txt                  # Python dependencies
├── pyproject.toml                    # Project metadata
├── uv.lock                           # Lock file (if using uv)
├── AGENTS.md                         # This file
├── QUESTIONS.md                     # Questions for human review
└── README.md                        # Project documentation
```

---

## 5. Testing Requirements

### 5.1 Test Coverage Goals

| Category | Minimum Coverage |
|----------|------------------|
| Search Clients | 80% |
| Web Scraping | 75% |
| Fact Verification | 70% |
| LLM Integration | 60% |
| API Routes | 85% |

### 5.2 Test Types Required

1. **Unit Tests** - Test individual functions and classes in isolation
2. **Integration Tests** - Test interactions between search, scraping, and verification
3. **API Tests** - Test FastAPI endpoints with mocked external services
4. **E2E Tests** - Full workflow tests (mark as `@pytest.mark.integration`)

### 5.3 Test Fixtures (conftest.py)

```python
# Key fixtures to implement:
- mock_search_results()     # Sample search API responses
- mock_html_content()       # Sample HTML for parsing
- mock_ollama_response()     # Sample LLM responses
- test_settings()           # Test configuration
- api_client()              # FastAPI TestClient
```

### 5.4 Running Tests

```bash
# All tests
pytest

# With coverage
pytest --cov=src --cov-report=html

# Integration tests only
pytest -m integration

# Single test file
pytest tests/test_search/test_clients.py -v
```

### 5.5 CI Requirements

- All tests must pass for PR merge
- Minimum 70% code coverage required
- Type checking must pass (mypy)
- Code formatting must pass (black, isort)

---

## 6. Git Protocol

### 6.1 Branch Strategy

- **Main branch**: `main` - Production-ready code only
- **Development**: `develop` - Integration branch
- **Feature branches**: `feature