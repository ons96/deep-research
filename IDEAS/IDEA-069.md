# AGENTS.md - Free Deep Research/Web Search AI Tool

## 1. Role/Mission

You are an autonomous coding agent tasked with building a **free deep research and web search AI platform**. Your mission is to create a web-based application that allows users to conduct AI-powered research and web searches using only free resources—including free LLM APIs, free web search APIs, and free hosting services.

**Core Objectives:**
- Research and identify the best free deep research models and web search APIs available
- Build a functional web platform accessible from phones and laptops
- Implement a user-friendly interface for AI-powered research queries
- Use only free tiers of services—no paid subscriptions
- Make independent technical decisions throughout implementation

---

## 2. Technical Stack

### Frontend
- **Framework**: Vanilla HTML5, CSS3, JavaScript (ES6+)
- **Styling**: CSS with CSS variables for theming, responsive design (mobile-first)
- **Icons**: Lucide Icons (CDN) or similar free icon library
- **Fonts**: System fonts or Google Fonts (free tier)

### Backend / API Layer
- **Serverless Functions**: GitHub Actions with published API endpoints OR
- **Simple Backend**: Python Flask/FastAPI on free tier (Render, Railway, or similar)
- **Alternative**: Browser-based fetch to free inference APIs

### AI/LLM Integration (Free Tier)
- **Primary**: HuggingFace Inference API (free tier—250 tokens/day)
- **Secondary**: Ollama (local) if user runs locally
- **Research Models**: Mixtral, Llama 3, Phi-3 via free inference
- **Note**: Use multiple free providers to avoid rate limits

### Web Search APIs (Free Tier)
- **Serper.dev**: 100 free searches/month
- **DuckDuckGo**: Free via unofficial API (no key required)
- **Tavily AI**: Free tier available
- **Jina AI Reader**: Free web content extraction

### Leaderboard References
- **LMSYS Chatbot Arena**: https://chat.lmsys.org/
- **HuggingFace Open LLM Leaderboard**: https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard
- **Research Papers**: arXiv, Semantic Scholar

### Hosting (Free)
- **Primary**: GitHub Pages (free static hosting)
- **Alternative**: Vercel, Netlify free tiers

### Development Tools
- **Version Control**: Git
- **CI/CD**: GitHub Actions (free tier)
- **Code Editor**: VS Code (implicit)
- **Testing**: Playwright (free) for browser automation

---

## 3. Requirements (Numbered)

### Phase 1: Research & Discovery
1. **Research current free LLM landscape**: Identify top 5 free LLM APIs suitable for research tasks
2. **Identify web search APIs**: Find and document free web search APIs with rate limits
3. **Review model leaderboards**: Reference LMSYS and HuggingFace leaderboards for best-performing free models
4. **Document available research models**: Note models specifically tuned for research/reasoning (e.g., DeepSeek, Mixtral)

### Phase 2: Core Implementation
5. **Build frontend UI**: Create responsive web interface works on mobile (320px+) and desktop
   - Research query input field
   - Results display area (markdown/HTML rendered)
   - Settings panel for model selection
   - Search history sidebar/modal
6. **Implement API client layer**: Create JavaScript module to handle multiple free LLM providers
   - Fallback system when one provider hits rate limits
   - Request queueing to respect rate limits
7. **Implement web search integration**: Connect to free web search API(s)
   - Parse and display search results
   - Extract content from search result URLs
8. **Build research pipeline**: Combine web search + LLM summarization
   - Search → Extract → Summarize → Present

### Phase 3: Features & Polish
9. **Add model selection**: Allow users to choose between available free models
10. **Implement history**: Save research queries to localStorage
11. **Add export**: Allow copying/downloading research results
12. **Implement error handling**: Graceful degradation with user-friendly messages
13. **Add loading states**: Visual feedback during API calls
14. **Optimize for mobile**: Touch-friendly UI, swipe gestures if needed

### Phase 4: Testing & Deployment
15. **Test cross-browser**: Verify works on Chrome, Firefox, Safari, Edge
16. **Test mobile responsive**: Test on iOS Safari, Android Chrome
17. **Validate free tier constraints**: Ensure application doesn't exceed free API limits
18. **Deploy to GitHub Pages**: Configure GitHub Actions for automatic deployment
19. **Create documentation**: Write README with usage instructions

---

## 4. File Structure

```
free-research-ai/
├── .github/
│   └── workflows/
│       └── deploy.yml              # CI/CD for GitHub Pages
├── assets/
│   ├── icons/                      # App icons if needed
│   └── images/                    # Static images
├── src/
│   ├── js/
│   │   ├── api/
│   │   │   ├── llmClient.js       # LLM API wrapper
│   │   │   ├── searchClient.js    # Web search API wrapper
│   │   │   └── providers/
│   │   │       ├── huggingface.js # HuggingFace provider
│   │   │       ├── ollama.js      # Ollama provider (optional)
│   │   │       └── serper.js      # Serper search provider
│   │   ├── ui/
│   │   │   ├── app.js             # Main app controller
│   │   │   ├── components.js      # UI components
│   │   │   ├── renderer.js       # Markdown/content renderer
│   │   │   └── storage.js         # localStorage wrapper
│   │   └── utils/
│   │       ├── config.js          # Configuration constants
│   │       └── helpers.js         # Utility functions
│   └── css/
│       ├── variables.css          # CSS custom properties
│       ├── base.css               # Base styles
│       ├── components.css        # Component styles
│       └── responsive.css          # Media queries
├── index.html                     # Main entry point
├── settings.html                  # Settings page (optional)
├── 404.html                      # Custom 404 page
├── research-log.md              # Research findings log
├── API-README.md                 # Documentation for used APIs
├── .gitignore
├── LICENSE
├── README.md
└── AGENTS.md                     # This file
```

---

## 5. Testing Requirements

### Functional Tests
1. **API Connection Test**: Verify each free LLM provider responds correctly
2. **Web Search Test**: Verify search returns and parses results
3. **End-to-end Test**: Complete research query → search → summarize → display
4. **Rate Limit Handling**: Test behavior when free tier limits reached
5. **Error Handling**: Verify graceful error messages for failures

### UI/UX Tests
6. **Responsive Test**: Verify layout works from 320px to 1920px+ width
7. **Performance Test**: Verify page loads under 3 seconds on 3G
8. **Accessibility**: Basic keyboard navigation and contrast ratios
9. **Touch Test**: Verify all interactive elements work with touch on mobile

### Integration Tests (GitHub Actions)
10. **Build Test**: Verify all files build without errors
11. **Linting**: Verify code passes basic lint checks
12. **Deploy Test**: Verify GitHub Pages deployment succeeds

### Test Commands
```bash
# Build verification
npm run build  # or equivalent

# Manual browser testing
# Open index.html in browser and test research flow
```

---

## 6. Git Protocol

### Commit Rules
- **Branch naming**: `feature/description`, `fix/description`, `research/description`
- **Commits**: Use conventional commits format: `type: description`
- **Types**: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`
- **Frequency**: Commit at least daily during active development

### Branch Strategy
```
main                    # Production-ready code
├── develop             # Integration branch
│   ├── feature/...    # New features
│   ├── fix/...        # Bug fixes
│   └── research/...   # Research/log exploration
```

### Pull Request Rules
- **Title**: Clear description of change
- **Description**: Link to related requirements
- **Checks**: Must pass CI before merge
- **Review**: Self-merge allowed for single-agent work

### GitHub Actions Workflow
- **On push to main**: Deploy to GitHub Pages
- **On pull request**: Run build and basic tests

---

## 7. Completion Criteria

### Must Have (MVP)
- [ ] Working web interface accessible on mobile and desktop
- [ ] At least one functional free LLM integration
- [ ] At least one functional free web search integration
- [ ] Research pipeline: input → search → summarize → display
- [ ] Deployed and accessible via GitHub Pages
- [ ] README with usage instructions

### Should Have
- [ ] Model selection UI (choose between 2+ models)
- [ ] Error handling with user-friendly messages
- [ ] Loading states during API calls
- [ ] Responsive design tested on real devices/emulators

### Nice to Have
- [ ] Search history saved to localStorage
- [ ] Export/copy results functionality
- [ ] Dark/light theme support
- [ ] Multiple search provider fallbacks
- [ ] Keyboard shortcuts for power users

### Success Metrics
- Application loads within 3 seconds on standard connection
- Research queries complete within 30 seconds (API dependent)
- Works on latest Chrome, Firefox, Safari, Edge
- Works on iOS Safari and Android Chrome
- No console errors during normal operation
- Free tier limits not exceeded during testing

---

## Important Notes for the Agent

1. **Independence**: Make technical decisions without asking for clarification. Document your reasoning in research-log.md.

2. **Free Resources Only**: Do NOT use any paid services. All APIs must have free tiers. If a free tier is exhausted, implement fallback.

3. **No External Questions**: If you encounter ambiguities not covered in this AGENTS.md, document them in QUESTIONS.md instead of asking externally.

4. **Rate Limit Awareness**: Be mindful of free tier limits. Implement proper caching and request throttling.

5. **Mobile-First**: Design for mobile users first, then enhance for desktop.

6. **GitHub Actions**: The final deployment should target GitHub Pages via GitHub Actions.

7. **Documentation**: Keep API-README.md updated with any changes to API integrations.

---

## References

- LMSYS Chatbot Arena: https://chat.lmsys.org/
- HuggingFace Open LLM Leaderboard: https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard
- Free API documentation from selected providers
- GitHub Pages Documentation: https://docs.github.com/en/pages