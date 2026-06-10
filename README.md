# IIIT-Hyderabad CV Labs: Building Agentic Systems into Your Startup

A 3-day hands-on tutorial series for startup founders and developers to build agentic systems using local LLMs with Ollama. Each day focuses on a specific layer of agentic system development, from semantic retrieval to tool-calling agents to production multi-agent frameworks.

---

## Prerequisites

- Python 3.10+
- [Ollama](https://ollama.com) installed and running locally
- Basic Python knowledge

Pull the required local model before starting:

```bash
ollama pull gemma4:e2b
```

---

## Schedule

### Day 1 — Retrieval and Generation
**Notebook:** `[D1] Retrieval and Generation.ipynb`

Introduces local LLMs via Ollama and builds up to a full RAG pipeline. Starts with naive exact-match retrieval, exposes its limitations, then replaces it with semantic search using text embeddings and a FAISS vector store. The running use case is a VC Portfolio Intelligence Assistant.

**Topics:** Ollama API · Exact-match retrieval · Text embeddings · SentenceTransformers · FAISS vector store · LangChain text splitting · RAG pipeline

**Task:** Internal Policy Q&A Bot — build an assistant grounded in a company policy document that refuses to hallucinate when the answer is not in the source.

**Requires:** Ollama running with `gemma4:e2b`

---

### Day 2 — Memory and Tool Calling
**Notebook:** `[D2] Memory and Tool Calling.ipynb`

Transforms a single-shot LLM into a stateful, tool-using agent. Covers the ReAct (Reasoning + Acting) loop, JSON tool schemas, a scalable tool registry, and the Model Context Protocol (MCP) as the standard that formalises all of the above. Adds short-term conversational memory and long-term JSON-persisted memory exposed as agent tools.

**Topics:** ReAct loop · Tool calling · JSON tool schemas · Tool registry · Dynamic dispatch · FastMCP · MCP client/server · Short-term memory (conversation history) · Long-term memory (JSON persistence) · `remember` / `recall` tools

**Task:** Founder's Competitive Radar — wire up real tools (HN Algolia API, GitHub REST API, file-based memory) and build an agent that tracks competitors, summarises signals, and remembers its findings across sessions.

**Requires:** Ollama running with `gemma4:e2b`; writable filesystem for `agent_memory.json`

---

### Day 3 — Google ADK & CrewAI
**Notebook:** `[D3] GoogleADK & CrewAI.ipynb`

Introduces two production-grade agentic frameworks. Google ADK handles sequential orchestration through explicit Python pipelines; CrewAI handles hierarchical multi-agent delegation through a manager/worker pattern — both backed by local Ollama models. The shared use case is a travel planning pipeline (parser → flight → hotel → planner).

**Topics:** Google ADK · Sequential orchestration · LlmAgent · CrewAI · Agent / Task / Crew abstractions · Hierarchical delegation · `Process.hierarchical` · DuckDuckGo web search · BeautifulSoup web scraping

**Task:** Product Launch Autopilot — build a crew of at least 4 agents (Market Researcher, Competitive Analyst, Copywriter, Launch Strategist) that takes a feature description and produces a full launch brief, then wrap it in a chatbot UI with per-agent status visibility.

**Requires:** Ollama running with `gemma4:e2b`

---

## Dependencies

| Day | Key Packages |
|-----|-------------|
| D1  | requests, sentence-transformers, faiss-cpu, langchain-text-splitters, langchain-community |
| D2  | requests, mcp |
| D3  | google-adk, crewai, ddgs, requests, beautifulsoup4, nest_asyncio, pydantic |
