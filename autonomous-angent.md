# AI Engineer Agentic Track — Consolidated Learning & Interview Notes

> Consolidated, **deduplicated** study notes for *AI Engineer Agentic Track: The Complete Agent &
> MCP Course* (6 weeks, 8 projects, 133 lectures), built for **learning** and **technical
> interviews**.

[![Weeks](https://img.shields.io/badge/weeks-6-blue)]()
[![Projects](https://img.shields.io/badge/projects-8-green)]()
[![Lectures](https://img.shields.io/badge/lectures%20analysed-133-orange)]()
[![Interview Q&A](https://img.shields.io/badge/interview%20Q%26A-150%2B-red)]()

---

## 📦 What's in this repository

| File | Purpose |
|---|---|
| **`README.md`** | This file — roadmap, topic index, priority guide, quick reference |
| **`Agentic_AI_Interview_Notes.docx`** | The complete notes: deep coverage of Weeks 1, 2, 6 with code and interview Q&A; concise theory for Weeks 3–5 |

---

## 🎯 Coverage model

This is **not** a lecture-by-lecture transcript summary. All 133 transcripts were read, topics were
extracted and **merged across weeks**, so each concept is explained **once**, in the place where it is
most useful — with cross-references where it recurs.

### Priority weeks — DEEP coverage

**Weeks 1, 2 and 6** receive full treatment for every topic:

- **WHWB** — *What · How · Where · Benefits*
- Simple language with technical accuracy
- **Real-world industry scenarios** (problem → solution)
- **Practical implementation and code examples**
- **Exactly 3 interview questions per topic**: 1 practical/coding/scenario + 2 theoretical

### Remaining weeks — THEORY-ONLY coverage

**Weeks 3, 4 and 5** cover all important topics and subtopics with **WHWB only** — short, clear and
technically accurate. No code examples, scenarios or interview questions.

> **Why these three are the priority weeks:** Week 1 builds the mental model (an agent is an LLM with
> tools in a loop — hand-rolled, no framework). Week 2 is the framework the rest of the course builds
> on. Week 6 (MCP) is the capstone, and it explicitly assumes fluency with Weeks 1–2.

---

## 🗺️ Learning roadmap

```
Week 1  FOUNDATIONS          ★ DEEP   no framework — hand-roll the agent loop
   │                                  ▸ Project 1: Personal Digital Twin (deployed)
   ▼
Week 2  OPENAI AGENTS SDK     ★ DEEP   the first framework; both orchestration styles
   │                                  ▸ Project 2: Automated SDR
   │                                  ▸ Project 3: Deep Research (deployed)
   ▼
Week 3  CREWAI                  theory  opinionated, batteries-included, YAML-driven
   │                                  ▸ Project 4: Stock Picker Crew
   │                                  ▸ Project 5: Engineering Team
   ▼
Week 4  LANGCHAIN / LANGGRAPH   theory  four abstraction layers; enterprise-grade
   │                                  ▸ Project 6: The Sidekick
   ▼
Week 5  FRAMEWORK TOUR          theory  ADK · A2A · Strands · Pydantic AI · MAF · Agno · Mastra
   │                                  ▸ Project 7: The Agent Loop
   ▼
Week 6  MODEL CONTEXT PROTOCOL ★ DEEP   MCP end to end + the capstone
                                      ▸ Project 8: Autonomous AI Trading Floor
```

**Suggested study order**

1. **Weeks 1 → 2 → 6** if you are preparing for interviews under time pressure. These three are
   self-sufficient and carry most of the transferable depth.
2. **Weeks 3 → 4 → 5** afterwards, for framework breadth (useful when a job description names a
   specific framework).
3. Revisit the **Week 6 §6.19 "10 things that matter"** list last — it is the course's thesis and the
   single most interview-relevant section.

---

## 📚 Topic index

### ★ Week 1 — Foundations of Agentic AI *(DEEP)*

| § | Topic | Highlights |
|---|---|---|
| 1.1 | Orchestrating LLM calls — prompt chaining | messages format, chaining, generate→critique→revise |
| 1.2 | Environment, tooling and cost discipline | `uv`, `.env`, API costs, the two-hats mindset |
| 1.3 | What is an AI agent? Three definitions | "LLM + tools + loop + goal"; tokens-in/tokens-out |
| 1.4 | Workflows vs agents (Anthropic taxonomy) | predefined paths vs open-ended; why production prefers workflows |
| 1.5 | Agentic design patterns | chaining · routing · parallelization · orchestrator–worker · evaluator–optimizer · agent |
| 1.6 | Risks, observability, evals and guardrails | unpredictable path/output/cost; business evals first |
| 1.7 | The two agentic traps | solution-first thinking; anthropomorphising |
| 1.8 | The LLM provider landscape | model tiers, inference providers, OpenRouter, Ollama |
| 1.9 | OpenAI-compatible API + local models | the `base_url` swap; Ollama operations |
| 1.10 | LLM as a judge | anonymise · different model · structured output · explicit criteria |
| 1.11 | The agent landscape | builders · products · runtimes · frameworks; what frameworks abstract |
| 1.12 | Tool calling — how it really works | prompts + JSON + if-statements; intent → structured action |
| 1.13 | System prompts, history, illusion of memory | statelessness; prompt structure; conflicting context |
| 1.14 | Gradio for agent UIs | `ChatInterface`, the callback contract |
| 1.15 | **The agent loop from scratch** | `if` → `while`; multi-tool dispatch; the `globals()` security trap |
| 1.16 | **Context engineering** | instructions · tools · structured outputs · memory · RAG / agentic RAG |
| 1.17 | **PROJECT 1 — Digital Twin** | PDF context, Pushover tools, modules, Hugging Face Spaces |
| 1.18 | The visible agent loop | checklist tools, TUI, why to-do tools improve planning |

### ★ Week 2 — OpenAI Agents SDK *(DEEP)*

| § | Topic | Highlights |
|---|---|---|
| 2.1 | The SDK and its design philosophy | open-source, any model, "no framework voodoo" |
| 2.2 | Async Python (asyncio) for agents | coroutines · `await` · event loop · `gather`; cooperative multitasking |
| 2.3 | `Agent`, `Runner.run`, traces | application-level turn; `final_output`; `to_input_list`; streaming |
| 2.4 | Observability and tracing | free, framework-side, any model; Langfuse/MLflow; custom tracers |
| 2.5 | Tools with `@function_tool` | docstring + type hints → `FunctionTool`; `tool_choice="required"` |
| 2.6 | Sessions and memory | `SQLiteSession`; memory = a list of dicts in a store; compaction |
| 2.7 | **Orchestration: code vs LLM** | the central production decision |
| 2.8 | Parallel orchestration | `asyncio.gather`; one trace, overlapping spans |
| 2.9 | Agents as tools (`as_tool`) | A→B→A; portable; the preferred mechanism |
| 2.10 | Handoffs | A→B→C; implemented as tools + injected prompts; why to avoid |
| 2.11 | Using any LLM provider | `AsyncOpenAI` + `OpenAIChatCompletionsModel`; mixing models |
| 2.12 | **Structured outputs with Pydantic** | constrained decoding; shallow schemas; rationale-before-value |
| 2.13 | Guardrails | input/output/tool; tripwires; first/last-agent trap; the simpler DIY route |
| 2.14 | Hosted tools | `WebSearchTool` and friends; cost and lock-in |
| 2.15 | Sandbox agents | manifest · capabilities · run config; isolation |
| 2.16 | MCP with the Agents SDK | `mcp_servers=[...]`; Context7 and the cutoff problem |
| 2.17 | **PROJECT 2 — Automated SDR** | three orchestration styles on one problem |
| 2.18 | **PROJECT 3 — Deep Research** | 4 agents, hosted search, generators + Gradio, deployed |
| 2.19 | Working with coding agents | stay the boss; demand current APIs and conciseness |

### Week 3 — CrewAI *(theory)*

`3.1` product landscape · `3.2` crews vs flows · `3.3` **agent / task / crew** · `3.4` sequential vs
hierarchical · `3.5` YAML separation · `3.6` install and environment gotchas · `3.7` **the five
steps** · `3.8` tools (`SerperDevTool`, `@tool`) · `3.9` task context · `3.10` structured outputs
(`output_pydantic`) · `3.11` memory · `3.12` code execution and Docker/UV sandboxing ·
`3.13` **Project 4 — Stock Picker** · `3.14` **Project 5 — Engineering Team**

### Week 4 — LangChain & LangGraph *(theory)*

`4.1` what "LangChain" means · `4.2` **the four layers** · `4.3` LangChain Core · `4.4` **LangGraph:
graphs, state, nodes, edges, reducers** · `4.5` the tool loop · `4.6` supersteps ·
`4.7` checkpointers, memory and **time travel** · `4.8` LangSmith · `4.9` **`create_agent`** ·
`4.10` **middleware** · `4.11` human in the loop · `4.12` Playwright via MCP ·
`4.13` **Deep Agents** · `4.14` sub-agents · `4.15` **skills and progressive disclosure** ·
`4.16` **Project 6 — The Sidekick**

### Week 5 — Framework Tour *(theory)*

`5.1` the five steps repeated · `5.2` **Google ADK** · `5.3` **A2A protocol** · `5.4` AWS Strands ·
`5.5` Pydantic AI · `5.6` Microsoft Agent Framework · `5.7` Agno · `5.8` Mastra ·
`5.9` **cross-framework comparison** · `5.10` **Project 7 — The Agent Loop**

### ★ Week 6 — Model Context Protocol *(DEEP)*

| § | Topic | Highlights |
|---|---|---|
| 6.1 | The framework continuum & agent harness | raw calls → LangGraph → SDKs → CrewAI → Deep Agents |
| 6.2 | **What MCP is — and is not** | a standard, not a framework; USB-C analogy; hype vs reality |
| 6.3 | **Host · client · server** | the application · one client per server · a separate process |
| 6.4 | **How MCP works** | `list_tools` / `call_tool`; **a natural-language wrapper around an API** |
| 6.5 | Transports | **STDIO** local · **streamable HTTP** remote (SSE legacy) |
| 6.6 | Server parameters | `uvx` · `npx` · Docker · URL; secrets via `env` |
| 6.7 | MCP in the OpenAI Agents SDK | `mcp_servers`; timeouts; `max_turns`; the Windows fix |
| 6.8 | The key MCP servers | fetch · Playwright · filesystem · memory · Tavily · Qdrant · Massive · Context7 |
| 6.9 | Tool filtering | `create_static_tool_filter`; least privilege |
| 6.10 | MCP marketplaces | Glama · Smithery; how to choose; supply-chain risk |
| 6.11 | **Building your own with FastMCP** | and the strong argument for **not** doing it |
| 6.12 | Hosted / managed MCP | the fourth configuration — and why to avoid it |
| 6.13 | **Context engineering with MCP** | long-term memory · web search · **agentic RAG** |
| 6.14 | **Progressive disclosure of tools** | meta-tools; the Massive case study; 40 tools → 17 |
| 6.15 | **PROJECT 8 — Autonomous Trading Floor** | 6 servers / 17 tools; both orchestration styles |
| 6.16 | Custom observability | `TracingProcessor` → database → UI |
| 6.17 | **Evaluation and the feedback loop** | `change_strategy`; measure, then attribute |
| 6.18 | Shipping it | FastAPI + Vite/TypeScript over a UI-agnostic backend |
| 6.19 | **Choosing a framework + the 10 things that matter** | the course's thesis |

---

## 🧰 The 8 projects

| # | Week | Project | What it demonstrates |
|---|---|---|---|
| 1 | 1 | **Personal Digital Twin** | Hand-rolled agent loop, tool calling, context engineering, deployment |
| 2 | 2 | **Automated SDR** | Multi-agent orchestration — by code, by tools, by handoffs |
| 3 | 2 | **Deep Research** | Structured outputs, parallel search, generators + Gradio, deployment |
| 4 | 3 | **Stock Picker Crew** | CrewAI tools, structured outputs, memory, hierarchical process |
| 5 | 3 | **Engineering Team** | Four coding agents, Docker/UV sandbox, Context7 MCP, multi-model |
| 6 | 4 | **The Sidekick** | `create_agent`, middleware stack, human-in-the-loop, evaluator |
| 7 | 5 | **The Agent Loop** | Six frameworks, nested loops, a shared to-do board |
| 8 | 6 | **Autonomous Trading Floor** | 6 MCP servers, observability, feedback loop, full-stack |

---

## ⚡ Quick reference — the ideas that recur every week

**The definition**
> An AI agent is **an LLM with tools, in a loop, to achieve a goal.**
> Equivalently: **LLM + harness = agent.**

**The mental model**
> An LLM only predicts tokens. **Your code** interprets them, calls the tools and runs the loop.
> Tool calling is **prompts + JSON + if-statements**. "Autonomy" is prompting plus interpretation.

**The one-word change**
> `if finish_reason == "tool_calls"` → `while finish_reason == "tool_calls"`

**Framework equivalences**

| Concept | No framework | OpenAI Agents SDK | CrewAI | LangGraph / LangChain |
|---|---|---|---|---|
| Agent | prompt + tool JSON | `Agent` | `Agent` (role/goal/backstory) | `create_agent` |
| Run one turn | your `while` loop | `Runner.run` | `crewai run` / `kickoff` | `graph.invoke` |
| Tool | hand-written JSON | `@function_tool` | `@tool` | `@tool` + `bind_tools` |
| Memory | list of dicts | `SQLiteSession` | `memory=True` | checkpointer + `thread_id` |
| Structured output | parse JSON | `output_type=` | `output_pydantic=` | `response_format=` |
| Orchestration | your code | `as_tool` / handoffs | sequential / hierarchical | nodes + edges |
| Observability | your logs | OpenAI traces | CrewAI traces | LangSmith |

**MCP in one table**

| | Host | Client | Server |
|---|---|---|---|
| **Is** | the application wanting tools | the connector inside it | a separate process with the tools |
| **Example** | Claude Code, your agent, a notebook kernel | created by your framework | `uvx mcp-server-fetch` |
| **Count** | one | **one per server** | as many as you attach |

**The 10 things that matter** *(Week 6 §6.19)*

1. Problem first, not solution · 2. Make it **measurable** · 3. Orchestrate with **code** first ·
4. Bottom-up, not top-down · 5. **Start simple** (one LLM call) · 6. Big model first, then shrink ·
7. Think **context engineering** broadly · 8. **Iterate on prompts** · 9. **Look at the traces** ·
10. Be an engineer **and** a scientist. *(11. Enjoy the process.)*

---

## 🎤 Interview preparation guide

**150+ Q&A** across the priority weeks, each topic having one practical/scenario question and two
theoretical ones. The highest-yield sections:

| If asked about… | Go to |
|---|---|
| "What is an AI agent?" | §1.3, §1.4, §6.1 |
| Design patterns / architecture choices | §1.5, §2.7, §6.15 |
| How tool calling actually works | §1.12, §2.5, §6.4 |
| Building an agent loop from scratch | §1.15 |
| Memory and context management | §1.13, §1.16, §2.6, §6.13 |
| Structured outputs / constrained decoding | §2.12 |
| Guardrails, evals, hallucination | §1.6, §1.7, §2.13, §6.17 |
| Async Python in agent systems | §2.2, §2.8 |
| MCP (architecture, transports, when to build one) | §6.2–§6.7, §6.11 |
| RAG and agentic RAG | §1.16, §6.13 |
| Production readiness and observability | §2.4, §6.16, §6.18 |
| "Which framework should we use?" | §6.19, §5.9 |

**Sanity-check questions to be able to answer cold**

- Why is `globals()`-based tool dispatch a security problem? *(§1.15)*
- Why does field order matter in a Pydantic output schema? *(§2.12)*
- Why do input guardrails only run on the first agent? *(§2.13)*
- An MCP server runs locally — so how does it fetch live stock prices? *(§6.4)*
- When should you **not** build an MCP server? *(§6.11)*
- Why does progressive disclosure improve accuracy, not just token cost? *(§6.14)*

---

## 🔑 Environment reference

**Keys used across the course** (in `.env`):

```bash
OPENAI_API_KEY=sk-proj-...
ANTHROPIC_API_KEY=...
GOOGLE_API_KEY=...          # CrewAI also needs GEMINI_API_KEY with the same value
DEEPSEEK_API_KEY=...
GROQ_API_KEY=gsk_...
OPENROUTER_API_KEY=sk-or-...
PUSHOVER_USER=u...          # starts with U
PUSHOVER_TOKEN=a...         # starts with A
HF_TOKEN=hf_...             # needs WRITE permission for Spaces
SERPER_API_KEY=...          # web search (CrewAI, Sidekick)
TAVILY_API_KEY=tvly-...     # web search MCP (free, no card)
MASSIVE_API_KEY=...         # market data (optional; simulator fallback)
LANGSMITH_API_KEY=...       # LangSmith observability (+ 3 companion vars)
```

**Commands worth memorising**

```bash
uv run app.py                      # run in the project environment
uv run jupyter lab                 # notebooks in the project environment
uv tool install crewai==1.14.4     # global CLI, pinned
uvx <python-tool>                  # uv tool run: isolated one-shot
npx -y <node-package>              # npm equivalent
uv run gradio deploy               # deploy to Hugging Face Spaces
ollama serve | ls | pull | rm      # local models (port 11434)
crewai create crew <name> && crewai run
uv run -m backend.trading_floor    # the Week 6 capstone loop
```

**Known gotchas**

- Package is `openai-agents`, import is `agents`. Never `pip install agents`.
- CrewAI: delete the inner `.env`; set **both** `GOOGLE_API_KEY` and `GEMINI_API_KEY`; a global
  `OPENAI_API_KEY` overrides your `.env`.
- MCP: set `client_session_timeout_seconds` generously (first run installs the package) and raise
  `max_turns` above the default 10.
- All deployed file names in **lowercase** — Linux hosts are case-sensitive.
- Hugging Face Spaces: add keys as **secrets**, not variables, then **restart** the Space. Never
  upload `.env` (Space repos are public).

---

## 📝 Notes on sourcing and accuracy

- Every topic is drawn from the course transcripts. Model version strings (GPT-5.4/5.5, Claude
  Sonnet 4.6, Gemini 3.1, Kimi K2.6, Grok 4.3, DeepSeek V4 …) are **as used in the course** and will
  date quickly — learn the **tiers**, not the numbers, as the course itself advises.
- Where a section adds structure the course did not state explicitly — comparison tables, hardened
  production code in interview answers, or extended industry scenarios — it is **derived from the
  course's own principles** and clearly framed as such. No external framework claims are introduced.
- Interview answers are written to be *spoken*: a direct answer, the reasoning, then the trade-off.

---

## ⚠️ Disclaimer

The Week 6 capstone builds an autonomous trading system for **educational purposes only**. As the
course states plainly: do not use it for real trading decisions unless you are a qualified financial
professional.

---

*Notes generated from a complete recursive analysis of 133 course transcripts across 6 weeks.
Topics deduplicated and merged; priority depth given to Weeks 1, 2 and 6.*
