# AGENTS.md - Free Research/Deep Research Tool

## 1. Role/Mission

**Role:** Senior Full-Stack Developer & AI Integration Specialist

**Mission:** Build an autonomous research tool that combines free reasoning models (via g4f or similar free API wrappers) with web search capabilities and deep research workflows. The tool should provide comprehensive research on any topic with proper citation and source tracking, using only free resources.

**Primary Objectives:**
- Integrate multiple free reasoning models (GPT-4 via g4f, Claude via reverse proxy, local models, etc.)
- Implement robust web search functionality using free search APIs
- Create deep research workflows that chain multiple reasoning passes for comprehensive analysis
- Build citation and source tracking system
- Ensure unlimited or high usage limits with no cost barriers

---

## 2. Technical Stack

### Core Technologies
- **Backend:** Node.js with Express.js
- **Frontend:** HTML/CSS/JavaScript (using Puter.js for free UI components if needed)
- **Reasoning Models:** g4f (free GPT wrapper), optionally local models via Ollama/C Transformers
- **Web Search:**
  - SerpAPI (free tier)
  - DuckDuckGo scraping (free)
  - Tavily API (free tier for research)
  - Jina AI Reader (free)
- **Data Storage:** In-memory with JSON file persistence
- **Caching:** Local JSON cache for rate limit management
- **Deployment:** Self-hosted, Dockerfile included

### Key Dependencies (Free/Open Source)
- `g4f` - Free GPT API wrapper (no API key required for many providers)
- `express` - Web framework
- `axios` - HTTP client for API calls
- `cheerio` - HTML parsing for web scraping
- `dotenv` - Environment management

---

## 3. Requirements

### Core Requirements (Priority Order)

1. **Free Reasoning Model Integration**
   - Implement g4f integration with automatic provider rotation
   - Support multiple models: GPT-4, GPT-3.5-Turbo, Claude
   - Add fallback to local/Ollama if available
   - Handle rate limits gracefully with automatic retry

2. **Web Search Integration**
   - Integrate Tavily API as primary research search (free tier: 1000 requests/month)
   - Implement DuckDuckGo scraping as backup
   - Add Jina AI Reader for content extraction from URLs
   - Support both quick search and deep research modes

3. **Deep Research Workflow**
   - Create research pipeline: Topic Analysis → Query Generation → Multi-Source Search → Synthesis
   - Implement iterative research with multiple reasoning passes
   - Add source diversity validation
   - Build automatic citation extraction

4. **Citation & Source Tracking**
   - Track all sources with URLs,Titles, Access dates
   - Generate citations in multiple formats (APA, MLA, Chicago)
   - Implement fact-checking against verified sources
   - Create source credibility scoring

5. **User Interface**
   - Simple web interface for research queries
   - Display results with sources and citations
   - Show research progress and iteration status
   - Export to multiple formats (Markdown, HTML, PDF)

6. **Usage Management**
   - Implement usage tracking and statistics
   - Add request queuing for high load
   - Cache research results to reduce API calls
   - Handle provider failures gracefully

### Extended Requirements (If Time Permits)

7. **API Interface**
   - RESTful API for external integrations
   - WebSocket for streaming research progress
   - Batch research endpoint

8. **Advanced Features**
   - Research history and repeat queries
   - Topic clustering for related ideas
   - Summarization of long research outputs

---

## 4. File Structure

```
free-research-tool/
├── README.md                 # Project overview and setup
├── AGENTS.md                 # This file
├── LICENSE                   # MIT License
├── Dockerfile                # Container configuration
├── docker-compose.yml        # Docker Compose setup
├── .env.example              # Environment variables template
├── package.json              # Node.js dependencies
├── src/
│   ├── index.js              # Main server entry
│   ├── config/
│   │   └── config.js          # Configuration management
│   ├── services/
│   │   ├── ai/
│   │   │   ├── g4fService.js       # Free AI model integration
│   │   │   ├── modelRouter.js      # Provider rotation logic
│   │   │   └── responseParser.js   # Parse AI responses
│   │   ├── search/
│   │   │   ├── tavilyService.js     # Tavily API integration
│   │   │   ├── duckduckgoService.js # DDG scraping
│   │   │   └── jinaService.js      # Content extraction
│   │   ├── research/
│   │   │   ├── researchEngine.js    # Deep research workflow
│   │   │   ├── queryGenerator.js    # Generate search queries
│   │   │   └── synthesizer.js      # Synthesize findings
│   │   └── citation/
│   │       ├── citationManager.js   # Track sources
│   │       └── sourceScorer.js      # Credibility scoring
│   ├── api/
│   │   ├── routes.js              # API routes
│   │   └── middlewares.js          # API middlewares
│   ├── ui/
│   │   ├── public/
│   │   │   ├── index.html          # Main UI
│   │   │   ├── styles.css          # CSS styles
│   │   │   └── app.js             # Frontend JavaScript
│   │   └── views/
│   │       └── results.ejs        # Results template
│   ├── utils/
│   │   ├── cache.js               # Caching utilities
│   │   ├── logger.js               # Logging utilities
│   │   └── helpers.js             # Helper functions
│   └── data/
│       ├── cache.json             # Cached results
│       └── research-history.json  # Research history
├── tests/
│   ├── unit/
│   │   ├── g4fService.test.js
│   │   ├── searchService.test.js
│   │   ├── researchEngine.test.js
│   │   └── citationManager.test.js
│   ├── integration/
│   │   └── api.test.js
│   └── fixtures/
│       └── testData.json
├── scripts/
│   ├── start.sh                  # Start script
│   ├── test.sh                   # Test script
│   └── docker-build.sh           # Docker build script
└── .github/
    └── workflows/
        └── ci.yml                # GitHub Actions CI
```

---

## 5. Testing Requirements

### Unit Tests (Required)
- [ ] Test g4fService with mock responses
- [ ] Test provider rotation logic
- [ ] Test search service responses
- [ ] Test query generation logic
- [ ] Test citation extraction and formatting
- [ ] Test cache read/write operations
- [ ] Test error handling and fallbacks

### Integration Tests (Required)
- [ ] Test full research workflow end-to-end
- [ ] Test search integration in live mode
- [ ] Test API endpoints with curl/httpie
- [ ] Test UI renders correctly

### Manual Testing (For Validation)
- [ ] Test with actual research queries
- [ ] Verify citation accuracy
- [ ] Test rate limit handling
- [ ] Verify source diversity

### Testing Commands
```bash
# Run all tests
npm test

# Run unit tests only
npm run test:unit

# Run with coverage
npm run test:coverage

# Run integration tests
npm run test:integration
```

---

## 6. Git Protocol

### Branch Strategy
- Use `main` for production-ready code only
- Use `feature/*` for new features
- Use `fix/*` for bug fixes
- Use `refactor/*` for code improvements

### Commit Message Format
```
