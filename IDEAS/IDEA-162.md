# AI-Powered Web Search & Crawling Tool

## AGENTS.md

---

## 1. Role/Mission

**Role:** Senior Software Architect & Autonomous Coding Agent

**Mission:** Build an AI-powered web search and crawling system that gathers real-time information from the internet to augment Large Language Model (LLM) responses with current, accurate data. The system should function as an autonomous tool capable of:

1. Executing web searches via free APIs
2. Crawling and extracting relevant content from web pages
3. Cleaning and structuring scraped data into usable formats
4. Implementing rate limiting and politeness protocols to respect target websites
5. Seamlessly integrating with LLM pipelines to provide fresh context for AI responses

This tool aims to replicate functionality similar to ByteFlow's deer-flow while remaining lightweight, cost-free, and self-hostable.

---

## 2. Technical Stack

### Core Technologies

| Component | Technology | Rationale |
|-----------|------------|-----------|
| **Search Backend** | DuckDuckGo API / SerpAPI (free tier) / Tavily | Free tier availability, no API key requirement for DuckDuckGo |
| **Crawling Framework** | deer-flow (https://github.com/byteflowai/deer-flow) | Reference implementation; may need adaptation |
| **HTML Parsing** | BeautifulSoup4, lxml | Robust HTML/XML parsing |
| **HTTP Client** | httpx / aiohttp | Async-capable HTTP requests |
| **Rate Limiting** | slowapi /tenacity | Request throttling and retry logic |
| **Data Cleaning** | readability-lxml, trafilatura | Extract main content, remove noise |
| **LLM Integration** | LangChain (open-source) | Framework for LLM pipeline integration |
| **Storage** | SQLite / JSON files | Local lightweight storage for cache |
| **CLI Interface** | Click / Typer | Python CLI framework |

### Development Environment

- **Python Version:** 3.10+
- **Virtual Environment:** uv or pipenv
- **Package Manager:** pip
- **Testing:** pytest, pytest-asyncio, hypothesis
- **CI/CD:** GitHub Actions (free tier)

---

## 3. Requirements (Numbered)

### Phase 1: Core Infrastructure

1. **Search API Integration**
   - Implement wrapper for at least 2 free search APIs (DuckDuckGo, Tavily)
   - Create unified `SearchClient` abstract class for easy extension
   - Handle API response parsing and error management

2. **Web Crawling Engine**
   - Build async crawlers for fetching HTML content
   - Implement concurrent crawling with configurable concurrency limits (default: 3 concurrent requests)
   - Support both GET and POST HTTP methods

3. **Content Extraction & Cleaning**
   - Implement `ContentExtractor` to parse and clean HTML
   - Remove ads, navigation, scripts, and boilerplate content
   - Extract main article text, metadata (title, author, date, URL)
   - Output structured data (JSON/dict format)

4. **Rate Limiting & Politeness**
   - Implement exponential backoff retry logic (max 3 retries)
   - Add per-domain rate limiting (max 1 request per 2 seconds per domain)
   - Respect robots.txt where possible
   - Include proper User-Agent rotation

### Phase 2: Data Pipeline

5. **Structured Data Output**
   - Convert scraped content to clean JSON schema
   - Include fields: url, title, content, publish_date, author, domain, scraped_at
   - Support markdown or plain text output formats

6. **Caching System**
   - Implement URL-based caching to avoid re-crawling within 24-hour window
   - Use SQLite for persistent cache storage
   - Provide cache invalidation commands

7. **CLI Interface**
   - Create command-line tool with flags:
     - `--query`: Search query string
     - `--urls`: Specific URLs to crawl
     - `--format`: Output format (json, markdown, text)
     - `--limit`: Max results to return
     - `--cache`: Enable/disable caching

### Phase 3: LLM Integration

8. **LLM Pipeline Integration**
   - Create LangChain-compatible tool/agent
   - Implement `WebSearchTool` and `WebCrawlTool` classes
   - Support both tool use (via tool calling) and agent use (autonomous)

9. **Context Augmentation**
   - Build function to format search/crawl results as context for LLM prompts
   - Include source citations and URLs in output

### Phase 4: Utilities & Polish

10. **Configuration Management**
    - Use Pydantic settings for configuration
    - Support YAML config files
    - Environment variable override support

11. **Logging & Observability**
    - Implement structured logging with configurable levels
    - Log request timing, success/failure rates, errors

12. **Error Handling**
    - Graceful degradation on failures
    - Comprehensive error messages for debugging
    - Retries for transient failures

---

## 4. File Structure

```
ai-web-search/
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions CI
├── src/
│   └── ai_web_search/
│       ├── __init__.py
│       ├── main.py                   # CLI entrypoint
│       ├── config.py                 # Settings/configuration
│       ├── search/
│       │   ├── __init__.py
│       │   ├── base.py               # Abstract search client
│       │   ├── duckduckgo.py         # DuckDuckGo implementation
│       │   └── tavily.py             # Tavily implementation
│       ├── crawl/
│       │   ├── __init__.py
│       │   ├── fetcher.py            # HTML fetcher
│       │   └── extractor.py          # Content extraction/cleaning
│       ├── pipeline/
│       │   ├── __init__.py
│       │   ├── orchestrator.py       # Main orchestration logic
│       │   └── cache.py              # Caching layer
│       ├── llm/
│       │   ├── __init__.py
│       │   ├── tools.py              # LangChain tools
│       │   └── context.py           # Context formatting
│       └── utils/
│           ├── __init__.py
│           ├── rate_limiter.py       # Rate limiting
│           └── logger.py            # Logging setup
├── tests/
│   ├── __init__.py
│   ├── unit/
│   │   ├── __init__.py
│   │   ├── test_search/
│   │   │   ├── __init__.py
│   │   │   └── test_duckduckgo.py
│   │   ├── test_crawl/
│   │   │   ├── __init__.py
│   │   │   └── test_extractor.py
│   │   └── test_pipeline/
│   │       ├── __init__.py
│   │       └── test_orchestrator.py
│   ├── integration/
│   │   ├── __init__.py
│   │   └── test_search_crawl.py     # Live API tests
│   └── fixtures/
│       ├── sample_html.py
│       └── sample_search_response.json
├── config/
│   └── default.yaml
├── pyproject.toml
├── uv.lock                           # or pipenv lock
├── README.md
├── LICENSE
├── AGENTS.md                          # This file
└── QUESTIONS.md                       # Questions for human review
```

---

## 5. Testing Requirements

### Test Coverage Goals

- **Minimum:** 80% code coverage
- **Critical paths:** 100% coverage on search, crawl, and pipeline modules

### Testing Strategy

1. **Unit Tests** (mandatory)
   - Test each search provider client independently (mock HTTP responses)
   - Test content extraction with known HTML samples
   - Test rate limiter logic with mocked time
   - Test cache CRUD operations

2. **Integration Tests** (required for core functionality)
   - Test actual search API calls (use free tier, handle rate limits)
   - Test crawling real URLs (select 3 stable test URLs)
   - Test end-to-end search → crawl → extract pipeline

3. **Property-Based Testing** (recommended)
   - Use Hypothesis to test extraction robustness on varied HTML
   - Test rate limiter under various timing scenarios

### Test Fixtures

- Create static HTML samples in `tests/fixtures/` for repeatable extraction testing
- Mock search API responses for offline unit testing
- Use recorded responses (VCR.py) for deterministic integration tests

### CI Requirements

- All tests must pass on GitHub Actions (Ubuntu latest)
- Run linter (ruff or flake8) before tests
- Run type checker (mypy) before tests
- Upload coverage report to codecov.io (free tier) or as artifact

---

## 6. Git Protocol

### Branch Strategy

- **Main branch:** `main` (protected, requires PR to merge)
- **Working branches:** `feature/*`, `fix/*`, `refactor/*`
- **Naming:** `{type}/{short-description}` (e.g., `feature/add-tavily-search`)

### Commit Convention

Follow Conventional Commits:

```
