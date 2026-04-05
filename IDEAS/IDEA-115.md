# LLM Recursive Reflection/Proofreading System

## AGENTS.md

---

## 1. Role/Mission

**Role:** Senior Software Architect / Autonomous Coding Agent

**Mission:** Implement an LLM Recursive Reflection/Proofreading System that enables large language models to iteratively review, reflect upon, and self-correct their own responses before producing final output. The system shall function as an autonomous agent running on GitHub Actions, utilizing multi-pass prompting techniques to detect and correct errors, oversights, and inconsistencies in LLM-generated content.

**Core Objectives:**
- Build a framework for iterative LLM self-review and proofreading
- Implement automatic error detection and correction mechanisms
- Create configurable reflection loops that improve output quality
- Enable the system to identify logical flaws, factual inconsistencies, and stylistic issues
- Provide a seamless integration pathway for AI-assisted development workflows

---

## 2. Technical Stack

**Core Technologies:**
- **Language Model Interface:** OpenAI API (GPT-4/GPT-3.5 Turbo) or Anthropic Claude API
- **Runtime Environment:** Node.js 18+ (for GitHub Actions runner compatibility)
- **Framework:** Custom recursive reflection framework (no external dependencies beyond API clients)
- **API Client:** OpenAI Node.js SDK or Anthropic SDK (via npm)

**Free Resources (No Cost):**
- GitHub Actions (free tier for open-source repos)
- OpenAI API: Free tier credits available for new accounts
- Anthropic API: Free tier credits available for new accounts
- VS Code: Free development environment

**Alternative Free Options:**
- Ollama (local LLM inference - optional, for cost-free local testing)
- LM Studio (local LLM inference - optional)

**Development Tools:**
- Git (version control)
- Node.js 18+ with npm
- TypeScript (optional, for type safety)
- Jest (testing framework)

---

## 3. Requirements (numbered)

### 3.1 Core System Requirements

1. **Multi-Pass Prompting Engine**
   - Implement a system that generates initial response, then enters reflection phase
   - Configurable number of reflection iterations (default: 2-3 passes)
   - Each iteration must compare current output against previous version

2. **Error Detection Module**
   - Detect logical inconsistencies in generated responses
   - Identify factual errors or unverified claims
   - Flag stylistic inconsistencies (tone, formatting, structure)
   - Identify missing context or incomplete answers

3. **Self-Correction Loop**
   - Automatic generation of correction prompts based on detected issues
   - Track changes between iterations for audit trail
   - Allow early termination if no significant improvements detected

4. **Configuration System**
   - Support configurable reflection depth (1-5 passes)
   - Allow custom error detection rules per use case
   - Support different reflection strategies (thorough, quick, balanced)

5. **Response Formatting**
   - Maintain original output structure where valid
   - Format final response with reflection summary
   - Include optional diff view of changes made

### 3.2 Integration Requirements

6. **GitHub Actions Integration**
   - Create reusable action for recursive reflection
   - Support both synchronous and asynchronous modes
   - Include proper error handling and logging

7. **CLI Interface**
   - Command-line tool for direct invocation
   - Support file input/output for batch processing
   - Include JSON output option for programmatic use

8. **API Abstraction Layer**
   - Support multiple LLM providers (OpenAI, Anthropic)
   - Easy provider switching via configuration
   - Token usage tracking and reporting

### 3.3 Quality Assurance

9. **Testing Framework**
   - Unit tests for core reflection logic
   - Integration tests for API interactions
   - Mock responses for deterministic testing

10. **Logging and Monitoring**
    - Detailed iteration logs for debugging
    - Token usage per reflection pass
    - Error reporting with context

11. **Documentation**
    - Usage examples for common scenarios
    - API reference documentation
    - Configuration guide

---

## 4. File Structure

```
llm-recursive-reflection/
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions CI workflow
├── src/
│   ├── index.ts                      # Main entry point
│   ├── core/
│   │   ├── ReflectionEngine.ts       # Core reflection logic
│   │   ├── ErrorDetector.ts          # Error detection module
│   │   ├── CorrectionLoop.ts         # Self-correction implementation
│   │   └── ReflectionConfig.ts       # Configuration management
│   ├── providers/
│   │   ├── LLMProvider.ts            # Provider interface
│   │   ├── OpenAIProvider.ts         # OpenAI implementation
│   │   └── AnthropicProvider.ts      # Anthropic implementation
│   ├── cli/
│   │   └── main.ts                   # CLI interface
│   └── utils/
│       ├── logger.ts                 # Logging utility
│       └── tokenTracker.ts           # Token usage tracking
├── tests/
│   ├── unit/
│   │   ├── ReflectionEngine.test.ts
│   │   ├── ErrorDetector.test.ts
│   │   └── CorrectionLoop.test.ts
│   ├── integration/
│   │   └── fullIntegration.test.ts
│   └── mocks/
│       └── mockResponses.ts          # Mock LLM responses
├── config/
│   └── defaultConfig.json            # Default configuration
├── .gitignore
├── package.json
├── tsconfig.json
├── README.md
└── AGENTS.md
```

---

## 5. Testing Requirements

### 5.1 Unit Tests (Minimum: 15 tests)

1. **ReflectionEngine Tests**
   - Test initialization with valid config
   - Test single-pass reflection
   - Test multi-pass iteration count
   - Test early termination condition

2. **ErrorDetector Tests**
   - Test logical inconsistency detection
   - Test factual error flagging
   - Test stylistic issue detection
   - Test empty response handling

3. **CorrectionLoop Tests**
   - Test correction prompt generation
   - Test diff generation between iterations
   - Test convergence detection

### 5.2 Integration Tests (Minimum: 5 tests)

4. **Full Pipeline Tests**
   - Test end-to-end with mock API
   - Test with real API (if credits available)
   - Test CLI integration
   - Test GitHub Actions workflow

### 5.3 Test Coverage

5. **Coverage Requirements**
   - Minimum 80% code coverage
   - All critical paths must be tested
   - No untested critical functionality

### 5.4 Test Execution

6. **CI Testing**
   - Tests must run on every push
   - Tests must run on every PR
   - Failed tests block merge

---

## 6. Git Protocol

### 6.1 Branch Strategy

- **Main Branch:** `main` - Production-ready code only
- **Development Branch:** `develop` - Integration branch
- **Feature Branches:** `feature/description` - New features
- **Bugfix Branches:** `bugfix/description` - Bug fixes
- **Hotfix Branches:** `hotfix/description` - Urgent production fixes

### 6.2 Commit Convention

Format: