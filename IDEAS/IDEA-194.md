# AGENTS.md - Free Deep Research Tool

## 1. Role/Mission

**Mission**: Build an autonomous deep research agent that combines fast free LLM APIs (Cerebras, Groq) with web search capabilities to perform comprehensive research without usage limits or paywalls.

**Role**: You are an autonomous coding agent responsible for designing, implementing, testing, and delivering a complete deep research tool that operates entirely on free resources.

## 2. Technical Stack

- **LLM Providers**: 
  - Cerebras API (fastest free inference)
  - Groq API (free tier with rate limits)
- **Web Search**: 
  - Serper API (free tier available)
  - DuckDuckGo (free, no API key required)
- **Language**: Python 3.10+
- **Framework**: Custom agent framework using asyncio
- **Environment**: GitHub Codespaces / local development

### Key Dependencies
```
cerebras-cloud-sdk
groq
httpx
beautifulsoup4
python-dotenv
asyncio
```

## 3. Requirements (Numbered)

1. **Multi-Provider LLM Abstraction**
   - Implement a unified LLM client that can switch between Cerebras and Groq
   - Handle API failures gracefully with automatic fallback
   - Support streaming responses for real-time output

2. **Web Search Integration**
   - Integrate Serper API for Google search results
   - Implement DuckDuckGo as free fallback
   - Parse and extract relevant content from search results
   - Rate limit handling with exponential backoff

3. **Research Agent Core**
   - Multi-step research pipeline: query understanding → search → content extraction → synthesis
   - Maintain research context across multiple searches
   - Support for deep-dive on specific topics

4. **CLI Interface**
   - Interactive command-line interface for research queries
   - Configurable output formats (text, markdown, JSON)
   - Session management for continuing research threads

5. **Configuration Management**
   - Environment variable-based configuration
   - `.env` file support for API keys
   - Fallback to free tier when keys unavailable

6. **Error Handling & Logging**
   - Comprehensive error handling with user-friendly messages
   - Detailed logging for debugging
   - Retry logic for transient failures

7. **Documentation**
   - README with setup instructions
   - API documentation
   - Usage examples

## 4. File Structure

```
deep-research-tool/
├── .env.example              # Environment template
├── .github/
│   └── workflows/
│       └── test.yml          # GitHub Actions test workflow
├── src/
│   ├── __init__.py
│   ├── main.py               # CLI entry point
│   ├── config.py             # Configuration management
│   ├── llm/
│   │   ├── __init__.py
│   │   ├── base.py           # Abstract LLM interface
│   │   ├── cerebras_client.py
│   │   └── groq_client.py
│   ├── search/
│   │   ├── __init__.py
│   │   ├── base.py           # Abstract search interface
│   │   ├── serper_client.py
│   │   └── duckduckgo_client.py
│   ├── agent/
│   │   ├── __init__.py
│   │   ├── research_agent.py # Core research logic
│   │   └── prompt_templates.py
│   └── utils/
│       ├── __init__.py
│       ├── logger.py
│       └── rate_limiter.py
├── tests/
│   ├── __init__.py
│   ├── test_llm_clients.py
│   ├── test_search_clients.py
│   ├── test_research_agent.py
│   └── test_integration.py
├── README.md
├── LICENSE
├── requirements.txt
├── pyproject.toml
└── QUESTIONS.md              # Store questions for human review
```

## 5. Testing Requirements

### Unit Tests
- Test each LLM client independently with mocked responses
- Test search clients with mocked HTTP responses
- Test configuration loading and validation

### Integration Tests
- Test LLM client fallback logic
- Test search provider switching
- Test complete research pipeline with mocked external calls

### End-to-End Tests (GitHub Actions)
- Full research flow with real API calls (if keys available)
- CLI command validation
- Output format verification

### Test Coverage
- Minimum 70% code coverage required
- All critical paths must have test coverage

## 6. Git Protocol

### Branch Strategy
- `main` - Production-ready code only
- `develop` - Integration branch
- `feature/*` - Feature development branches
- `fix/*` - Bug fix branches

### Commit Messages
Follow conventional commits:
```
feat: add Groq API support
fix: handle rate limit in search
docs: update README with setup
test: add integration tests
refactor: improve LLM abstraction
```

### PR Requirements
- All tests must pass
- Code review required
- Documentation updated if needed

## 7. Completion Criteria

### Phase 1 - Foundation (Complete when:)
- [ ] Project structure created
- [ ] Configuration system working
- [ ] Logging system implemented

### Phase 2 - LLM Integration (Complete when:)
- [ ] Cerebras client implemented and tested
- [ ] Groq client implemented and tested
- [ ] Fallback logic working

### Phase 3 - Search Integration (Complete when:)
- [ ] Serper client implemented
- [ ] DuckDuckGo client implemented
- [ ] Search abstraction layer working

### Phase 4 - Research Agent (Complete when:)
- [ ] Research pipeline operational
- [ ] Multi-step research working
- [ ] Context management implemented

### Phase 5 - CLI & Polish (Complete when:)
- [ ] CLI interface complete
- [ ] All tests passing
- [ ] Documentation complete

### Final Checklist
- [ ] All tests pass in GitHub Actions
- [ ] README is complete and accurate
- [ ] No hardcoded secrets in code
- [ ] QUESTIONS.md contains any unresolved issues
- [ ] Code follows Python best practices (PEP 8)

---

**Note**: Save any questions or blockers to `QUESTIONS.md` for human review. Do not ask questions during execution - make reasonable assumptions and document them.