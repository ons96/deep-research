# AGENTS.md - Free Deep Research LLM Setup

## 1. Role/Mission

**Role:** Autonomous Research LLM Setup Agent

**Mission:** Identify, configure, and deploy the best free research-focused LLM models and platforms for AI-assisted deep research and web search capabilities. The agent must independently evaluate model leaderboards, test free model providers, and create a working setup that is accessible across devices (laptops and mobile).

---

## 2. Technical Stack

### Model Discovery & Evaluation
- **Leaderboard Sources:** LMSYS Chatbot Arena, Hugging Face Open LLM Leaderboard, Vercel AI SDK benchmarks
- **Research Model Categories:** Deep research models, web search-augmented models, reasoning models
- **Key Terms to Search:** "open source research LLM", "deep research model", "web search integrated LLM", "free LLM leaderboard"

### Free Model Infrastructure
- **Ollama** (https://ollama.ai) - Local model execution, free and open-source
- **LM Studio** (https://lmstudio.ai) - Free model discovery and local execution
- **llama.cpp** - Local LLM inference, free and open-source
- **Hugging Face Transformers** - Model loading and inference
- **GPT4All** - Free local model runner

### Web Search Integration
- **Brave Search API** (free tier available)
- **DuckDuckGo** (free, no API key required)
- **Serper API** (free tier available)
- **Tavily** (research-focused search, free tier)

### Research Platforms
- **Perplexity API** (free tier for research)
- **OpenAI Research Assistant** (free tier)
- **AnythingLLM** (free, local-first)
- **MemGPT** (free, for research)

### Device Compatibility
- **Laptop:** Ollama, LM Studio, llama.cpp (macOS/Linux/Windows)
- **Mobile:** MLC Chat (iOS/Android), llama.cpp mobile builds

---

## 3. Requirements (Numbered)

1. **Research Leaderboard Analysis**
   - Search and document the top 10 free/open-source models on LMSYS Chatbot Arena for "research" and "reasoning" categories
   - Search Hugging Face Open LLM Leaderboard for top-performing instruction-following models
   - Document model names, context lengths, and performance metrics

2. **Free Model Provider Evaluation**
   - Test Ollama: List available models (`ollama list`), identify research-focused models (e.g., Mistral, Phi, Command-R)
   - Test LM Studio: Document available free models and their benchmark scores
   - Verify which models can run on consumer hardware (8GB+ RAM, modern CPU/GPU)

3. **Web Search Integration Testing**
   - Research and document at least 3 free web search APIs/services suitable for LLM integration
   - Test Brave Search API free tier availability and rate limits
   - Test DuckDuckGo HTML scraping as free alternative

4. **Platform Configuration**
   - Install and configure Ollama on the target laptop environment
   - Document installation commands for macOS, Linux, and Windows (WSL)
   - Configure at least 2 different research models (one general, one reasoning-focused)

5. **Mobile Accessibility**
   - Research mobile-compatible options (MLC Chat, Ollama mobile builds)
   - Document setup instructions for iOS and Android
   - Verify remote connection capability (Ollama local network)

6. **Research Workflow Implementation**
   - Create a simple research prompt template for deep research tasks
   - Document the workflow: web search → information synthesis → model analysis
   - Test the full workflow with a sample research query

7. **Documentation & README**
   - Create a comprehensive README.md with setup instructions
   - Document all tested free resources and their limitations
   - Create a quick-start guide for running research queries

8. **QUESTIONS.md Creation**
   - Save any decision points or clarifications needed to QUESTIONS.md
   - Include specific questions about hardware capabilities, preferred research domains, or mobile constraints

---

## 4. File Structure

```
free-deep-research-llm/
├── README.md                          # Project overview and quick start
├── AGENTS.md                          # This file
├── QUESTIONS.md                       # Questions for human clarification
├── docs/
│   ├── leaderboard-analysis.md       # Research findings from leaderboards
│   ├── model-comparison.md           # Comparison of tested models
│   └── web-search-integration.md     # Web search integration documentation
├── config/
│   ├── ollama-config.yml             # Ollama configuration
│   └── research-prompts.md           # Prompt templates
├── scripts/
│   ├── setup-ollama.sh               # Installation script for Ollama
│   ├── list-models.sh                # Script to list available models
│   └── research-workflow.py          # Research workflow automation
├── mobile/
│   └── README.md                     # Mobile setup instructions
└── .github/
    └── workflows/
        └── research-agent.yml        # GitHub Actions workflow
```

---

## 5. Testing Requirements

### Leaderboard Research Testing
- [ ] Successfully retrieve and document top 5 models from at least 2 leaderboard sources
- [ ] Verify the models are freely available (no paid API required for basic use)

### Model Provider Testing
- [ ] Successfully run `ollama list` command
- [ ] Successfully pull at least 1 research model (e.g., `ollama pull mistral` or `ollama pull phi3`)
- [ ] Successfully run inference with a test prompt

### Web Search Testing
- [ ] Successfully make at least 1 web search request using free API
- [ ] Document rate limits and any API key requirements

### Platform Testing
- [ ] Verify Ollama installation completes without errors
- [ ] Verify model can be invoked via command line
- [ ] Test basic inference response generation

### Research Workflow Testing
- [ ] Run a sample research query through the complete workflow
- [ ] Document response time and quality assessment

---

## 6. Git Protocol

### Commit Messages
Use conventional commits format:
- `feat:` for new features (e.g., `feat: add web search integration`)
- `docs:` for documentation updates
- `test:` for testing-related changes
- `chore:` for maintenance tasks

### Branch Strategy
- `main` - Production-ready configuration
- `develop` - In-development features and testing
- `docs/*` - Documentation updates

### Workflow
1. Create branch for each requirement: `feature/leaderboard-analysis`, `feature/model-config`
2. Make changes and commit with descriptive messages
3. Pull from main before committing
4. Create pull request for review

---

## 7. Completion Criteria

### Must Complete (MVP)
- [ ] Document top 5 free research models from leaderboard analysis (saved to docs/leaderboard-analysis.md)
- [ ] Successfully install and configure Ollama with at least 1 working model
- [ ] Create working README.md with setup instructions
- [ ] Document at least 2 free web search options
- [ ] Create QUESTIONS.md with any outstanding questions

### Should Complete
- [ ] Test at least 2 different models (compare performance)
- [ ] Create research prompt templates in config/research-prompts.md
- [ ] Document mobile setup options in mobile/README.md

### Nice to Complete
- [ ] Create automation scripts for research workflow
- [ ] Implement full web search → LLM synthesis workflow
- [ ] Test on multiple devices (laptop + mobile)

### Final Verification
- Agent must use only free resources throughout
- All configurations must be reproducible without paid services
- Documentation must be clear enough for someone else to follow
- Save any questions that block progress to QUESTIONS.md for human review

---

**Note for Agent:** You have full autonomy to make decisions about which models and platforms to recommend. Focus on finding genuinely free options that work well for deep research tasks. If you encounter any ambiguity or need clarification on hardware capabilities, device preferences, or research focus areas, save those questions to QUESTIONS.md rather than asking in real-time. Your goal is to produce a working, documented setup that could theoretically be used by anyone following your README.