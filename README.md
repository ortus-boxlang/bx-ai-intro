# ⚡︎ BoxLang AI Intro Examples

<img src="examples/assets/boxlang-ai.png" alt="bx-ai logo" width="500">

**Comprehensive Examples for the [bx-ai Module](https://github.com/ortus-boxlang/bx-ai)** – A progressive tutorial workspace showcasing everything from basic chat to advanced streaming, multimodal content, tool integration, and structured outputs.

<blockquote>
	<a href="https://ai.boxlang.io">ai.boxlang.io</a> |
	<a href="https://www.boxlang.io">www.boxlang.io</a> |
	<a href="https://boxlang.ortusbooks.com">Docs</a>
	<br>
	Copyright Since 2023 by <a href="https://www.ortussolutions.com">Ortus Solutions, Corp</a>
</blockquote>

---

## 📚 What is This?

This repository provides **progressive, hands-on examples** for learning the [bx-ai](https://github.com/ortus-boxlang/bx-ai) module — an enterprise-grade AI integration framework for BoxLang. Each example builds on previous concepts, from basic chat requests to advanced features like streaming, tool usage, and structured outputs.

**Perfect for:**

- Learning BoxLang AI capabilities incrementally
- Teaching AI integration patterns
- Prototyping AI features quickly
- Exploring different providers and models

---

## 🚀 Quick Start

### Prerequisites

- BoxLang CLI installed
  - We recommend using our BoxLang Version Manager (BVM) for easy setup: https://boxlang.ortusbooks.com/getting-started/installation/boxlang-version-manager-bvm
  - Alternatively, you can install BoxLang globally: https://boxlang.ortusbooks.com/getting-started/installation/boxlang-quick-installer
  - Or if you need a Windows installer: https://boxlang.io/download
- At least one AI provider API key (OpenAI, Claude, OpenRouter, Gemini, etc.), in the `.env` file (Make to create it from `.env.example`)

### Setup

```bash
# 1. Clone and enter the repo
git clone https://github.com/ortus-boxlang/bx-ai-intro.git
cd bx-ai-intro

#2a. Install BoxLang AI locally
install-bx-module bx-ai --local
#2b. Install BoxLang OS globally
install-bx-modules bx-ai

# 3. Create .env file with your API keys
cp .env.example .env
# Edit .env and add your API keys (e.g., OPENROUTER_API_KEY=sk-or-...)

# 4. Run any example
boxlang examples/01-basic-chat.bxs
```

---

## 📖 Progressive Examples

Each example demonstrates specific features. Run them in order to build understanding:

### Basic Chat Examples

| # | Example | Topics |
|---|---------|--------|
| 01 | [Basic Chat](examples/01-basic-chat.bxs) | Simple text prompts to AI |
| 02 | [Custom Provider](examples/02-basic-chat-custom-provider.bxs) | Override default provider/model |
| 03 | [Options & Formats](examples/03-basic-chat-options.bxs) | Logging, return formats, debugging |
| 04 | [Structured Output](examples/04-basic-chat-structured-output.bxs) | Typed responses with classes |

### Message & Conversation Examples

| # | Example | Topics |
|---|---------|--------|
| 05 | [Message Objects](examples/05-chat-with-messages.bxs) | Messages with metadata & roles |
| 06 | [Multimodal Content](examples/06-multimodal-messages.bxs) | Images, audio, and mixed content |
| 07 | [Multi-Turn Conversations](examples/07-chat-multi-turn.bxs) | Context-aware conversation loops |
| 08 | [Tool Usage](examples/08-chat-tools.bxs) | Function calling and tools |

### Streaming Examples

| # | Example | Topics |
|---|---------|--------|
| 09 | [Basic Streaming](examples/09-chat-stream.bxs) | Real-time response streaming |
| 10 | [Stream with UX](examples/10-chat-stream-ux.bxs) | Streaming with formatted output |
| 11 | [Reasoning Models](examples/11-chat-stream-with-reasoning.bxs) | Advanced reasoning with streaming |
| 12 | [Message Context](examples/12-message-context.bxs) | Managing complex conversation history |

### Pipeline Examples

| # | Example | Topics |
|---|---------|--------|
| 13 | [Basic Pipeline](examples/13-basic-pipeline.bxs) | Sequential AI operations ([Intro](examples/13-basic-pipeline.md)) |
| 14 | [Pipeline Streaming](examples/14-basic-pipeline-stream.bxs) | Pipelines with real-time output |
| 15 | [Pipeline Transformers](examples/15-pipeline-transform.bxs) | Custom and built-in transformers |
| 16 | [Pipeline Structured Output](examples/16-pipeline-structured-output.bxs) | Typed responses in pipelines |
| 17 | [Pipeline Tools](examples/17-pipeline-tools.bxs) | Function calling in pipelines |
| 18 | [Multi-Model Pipeline](examples/18-pipeline-multi-model.bxs) | Chain multiple AI models together |

### Agent Examples

| # | Example | Topics |
|---|---------|--------|
| 19 | [Basic Agent](examples/19-basic-agent.bxs) | Creating autonomous AI agents |
| 20 | [Agent Memories](examples/20-agent-memories.bxs) | Persistent memory and context recall |
| 21 | [Agent Tools](examples/21-agent-tools.bxs) | Tool-enabled agents and function execution |
| 22 | [Agent Subagents](examples/22-agent-subagents.bxs) | Delegation and multi-agent collaboration |
| 23 | [Agent Skills](examples/23-agent-skills.bxs) | Reusable domain knowledge injection |
| 24 | [Agent Middleware](examples/24-agent-middleware.bxs) | Logging, auditing, and guardrail hooks |
| 25 | [Agent Middleware (Human-in-the-Loop)](examples/25-agent-middleware-human.bxs) | Human approval middleware |
| 26 | [Agent MCP Servers](examples/26-agent-mcpservers.bxs) | Auto-discover tools from MCP servers |
| 27 | [Agent Scheduler](examples/27-agent-scheduler.bx) | Scheduled and recurring agent tasks |
| 43 | [Memory per User](examples/43-memory-per-user.bxs) | One memory for every user: `userId` and `conversationId` per call, `maxConversations` (3.8.0, no API key) |

### Speech & Audio Examples

| # | Example | Topics |
|---|---------|--------|
| 28 | [Text-to-Speech](examples/28-speech-tts.bxs) | Synthesize speech with `aiSpeak()`, voices, HD models, fluent builder API |
| 29 | [Speech-to-Text](examples/29-speech-transcribe.bxs) | Transcribe audio with `aiTranscribe()`, language hints, TTS→STT round-trip, fluent builder API |
| 30 | [Audio Translation](examples/30-speech-translate.bxs) | Translate spoken audio to English with `aiTranslate()`, fluent builder API |
| 41 | [Streaming Speech](examples/41-speech-stream.bxs) | Stream audio as it is generated with `aiSpeakStream()`: time to first audio, stopping early (barge-in), word timestamps, mp3 vs pcm vs mulaw |
| 42 | [Cartesia Voices](examples/42-speech-cartesia.bxs) | `provider: "cartesia"` for TTS and STT: voices, emotion and speed, output formats, TTS→STT round-trip |
| Web demo | [Streaming Speech over HTTP](examples/speech-stream-http) | A runnable browser demo: raw mp3 into an `<audio>` tag, plus a voice-agent view with PCM, Web Audio and word highlighting |

### Advanced Feature Examples

| # | Example | Topics |
|---|---------|--------|
| 31 | [Image Generation](examples/31-image-generation.bxs) | Generate images with `aiImage()`, `AiImageResponse`, the `generateImage@bxai` tool |
| 32 | [Web Search](examples/32-web-search.bxs) | `aiWebSearch()` / `aiWebSearchAsync()`, the `webSearch@bxai` tool |
| 33 | [Agent Registry](examples/33-agent-registry.bxs) | `aiAgentRegistry()` — register, list, resolve, and discover agents |
| 34 | [Security Guardrails](examples/34-security-guardrails.bxs) | `InputSanitizerMiddleware`, `aiFence()`/`addUntrusted()`, `OutputGuardMiddleware`, `LLMGuardMiddleware` |
| 35 | [Gateways](examples/35-gateways.bxs) | `aiGateway()`, scripted approvals with the mock gateway, `register:`/`module:` auto-registration |
| 36 | [HITL Batching & Durable Grants](examples/36-hitl-batching-and-grants.bxs) | Batched tool-call approvals, `approve_always` durable grants, `aiDecisionStore()` |
| 37 | [Gateway Sessions](examples/37-gateway-sessions.bxs) | `aiGatewaySession()` — reject/queue/steer/interrupt policies, `maxQueueDepth`, lifecycle |
| 38 | [Agent Run Control](examples/38-agent-run-control.bxs) | `agent.cancelRun()` / `agent.steerRun()`, `onAIAgentRunCancel`/`onAIAgentRunSteer` |
| 39 | [Reasoning](examples/39-reasoning.bxs) | Enabling reasoning (Claude `thinking`, OpenAI `reasoning_effort`), reading `message.reasoning` sync & streaming |
| 40 | [AWS Bedrock](examples/40-bedrock.bxs) | `provider: "bedrock"`, bearer-token auth, default AWS credential chain, Claude tool-use on Bedrock |
| 44 | [Provider Ids](examples/44-provider-id.bxs) | `getConfig().providerId` round trips into `aiService()` (3.8.0, no API key) |
| 45 | [MCP over STDIO](examples/45-mcp-stdio.bxs) | An MCP server in `mcp-stdio/server.bxs` launched as a child process with `MCP( { command: [ ... ] } )` (no API key) |

### Decision Examples (3.9.0)

Start with the [decisions lesson](examples/46-decisions.md). All run without an API key.

| # | Example | Topics |
|---|---------|--------|
| 46 | [Decisions](examples/46-decisions.bxs) | `aiDecide()`: yes/no, choice and score questions, thresholds with `match()` |
| 47 | [Decision Routing](examples/47-decision-routing.bxs) | `filter()`, `rank()`, `branch()`, `evals()` |
| 48 | [Decision Guard](examples/48-decision-guard.bxs) | `DecisionGuardMiddleware`: human review of risky tool calls |

---

### Advanced Agent Mini-Apps (`agents/`)

Each subfolder under [`agents/`](agents/) is a small, self-contained application built with bx-ai — deeper and more realistic than the numbered `examples/`.

| Folder | Topics |
|---|--------|
| [01-web-search](agents/01-web-search) | Search-native provider (Perplexity sonar) — no custom tools needed |
| [02-research](agents/02-research) | Explicit HTTP search/fetch/summarize tools, provider-agnostic |
| [03-tools](agents/03-tools) | Production-style agent with calculator, unit conversion, timezone, currency, weather tools |
| [04-memory](agents/04-memory) | Persistent memory across runs with FileMemory + SummaryMemory |
| [05-subagents](agents/05-subagents) | Multi-agent orchestration — sub-agents as callable tools |
| [06-skills](agents/06-skills) | Domain skills injection — always-on vs. lazy-loaded |
| [07-rag-basic](agents/07-rag-basic) | Retrieval-augmented generation with pure-BoxLang TF-IDF, no external services |
| [08-rag-vector](agents/08-rag-vector) | Production RAG with OpenAI embeddings + ChromaDB vector search |
| [09-local-llm](agents/09-local-llm) | Fully local agents via Ollama — no API keys, no internet |
| [10-enterprise](agents/10-enterprise) | Capstone: combines every capability from 01-09 into one workflow system |
| [11-mcp-server](agents/11-mcp-server) | Building an MCP server: tools, resources, prompts, pause/resume, IP allowlisting, observability |

---

## ⚙️ Configuration

### Default Configuration (`config/boxlang.json`)

```json
{
    "modules": {
        "bxai": {
            "settings": {
                "provider": "openrouter",
                "defaultParams": {
                    "model": "openrouter/free"
                },
                // Omitted on purpose — inherits the module's own 90s default.
                // "timeout": 90,
                "logRequestToConsole": false,
                "returnFormat": "single"
                // ...plus providers (openai/claude/bedrock), security, gateways, and hitl —
                // see the full, commented config/boxlang.json for all of it.
            }
        }
    }
}
```

### API Keys (`.env`)

All providers use the pattern `<PROVIDER>_API_KEY`:

```bash
OPENAI_API_KEY=sk-...
CLAUDE_API_KEY=sk-ant-...
OPENROUTER_API_KEY=sk-or-...
GEMINI_API_KEY=...
```

See `.env.example` for all supported providers.

## 🐛 Debugging Tips

1. **Enable request logging** in `config/boxlang.json`:

   ```json
   "logRequestToConsole": true
   ```

2. **See the raw provider response**:

   ```javascript
   aiChat( "prompt", {}, { returnFormat: "raw" } )
   ```

3. **Check your API keys** - verify `.env` file has correct provider:

   ```bash
   # Common mistake: wrong provider name
   OPENROUTER_API_KEY=sk-or-...  # Exact case and spelling matters
   ```

4. **Use different return formats** for debugging:

   ```javascript
   { returnFormat: "all" }    // All messages
   { returnFormat: "json" }   // Parse as JSON
   ```

---

## 📚 Learn More

- **[bx-ai GitHub](https://github.com/ortus-boxlang/bx-ai)** – Main module repository
- **[BoxLang Docs](https://boxlang.ortusbooks.com)** – Language reference
- **[AI Module Docs](https://ai.ortusbooks.com)** – Detailed API documentation
- **[BoxLang MCP Server](https://boxlang.ortusbooks.com/~gitbook/mcp)** – Model Context Protocol integration

---

## 📝 License

Copyright Since 2023 by [Ortus Solutions, Corp](https://www.ortussolutions.com)
