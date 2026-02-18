# Programmatic Tool Calling (PTC): A Comprehensive Tutorial

## Table of Contents

1. [Background: The Pieces You Need to Understand](#1-background-the-pieces-you-need-to-understand)
2. [The Problem: Why Traditional Tool Calling Breaks Down](#2-the-problem-why-traditional-tool-calling-breaks-down)
3. [The Solution: Programmatic Tool Calling](#3-the-solution-programmatic-tool-calling)
4. [Architecture Deep Dive](#4-architecture-deep-dive)
5. [Step-by-Step Flow](#5-step-by-step-flow)
6. [Why Latency Is Reduced](#6-why-latency-is-reduced)
7. [Why Context Isn't Polluted](#7-why-context-isnt-polluted)
8. [The Sandbox: Controlled Isolation, Not Total Isolation](#8-the-sandbox-controlled-isolation-not-total-isolation)
9. [Code Examples](#9-code-examples)
10. [Advanced Patterns](#10-advanced-patterns)
11. [Dynamic Filtering: PTC Applied to Web Search](#11-dynamic-filtering-ptc-applied-to-web-search)
12. [Companion Features](#12-companion-features-tool-search-and-tool-use-examples)
13. [When to Use PTC](#13-when-to-use-ptc)
14. [Performance Numbers](#14-performance-numbers)
15. [Industry Context](#15-industry-context)
16. [Constraints and Limitations](#16-constraints-and-limitations)
17. [Troubleshooting](#17-troubleshooting)

---

## 1. Background: The Pieces You Need to Understand

Before diving into Programmatic Tool Calling, you need to understand how several components work together. This section establishes the foundation.

### 1.1 What Is the Claude API?

The Claude API is a REST API provided by Anthropic. Developers send HTTP requests to `https://api.anthropic.com/v1/messages` with a conversation (a list of messages) and receive Claude's response.

A typical API call looks like this:

```
Developer's Server                    Anthropic API
       │                                    │
       │  POST /v1/messages                 │
       │  {                                 │
       │    model: "claude-opus-4-6",       │
       │    messages: [...],                │
       │    tools: [...]                    │
       │  }                                 │
       │ ──────────────────────────────►    │
       │                                    │  Claude processes
       │                                    │  the request
       │    ◄──────────────────────────────│
       │  {                                 │
       │    content: [...],                 │
       │    stop_reason: "end_turn"         │
       │  }                                 │
       │                                    │
```

Key point: **the developer's server is the one making API calls**. This is not the end user typing in Claude.ai or Claude Code. It is application code — a Python script, a Node.js server, a backend service — that programmatically communicates with Claude.

### 1.2 What Is the Context Window?

The context window is the total set of tokens that Claude can "see" during a single inference pass. It includes:

```
┌──────────────────────────────────────────────┐
│              CONTEXT WINDOW                  │
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │ System Prompt                          │  │
│  │ (instructions, persona, rules)         │  │
│  └────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────┐  │
│  │ Tool Definitions                       │  │
│  │ (JSON schemas for all available tools) │  │
│  └────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────┐  │
│  │ Message History                        │  │
│  │ user: "Query sales data..."            │  │
│  │ assistant: "I'll query the database."  │  │
│  │ tool_use: query_database(...)          │  │
│  │ tool_result: [{...}, {...}, ...]       │  │  ◄── This grows
│  │ assistant: "Here are the results..."   │  │      with every
│  │ tool_use: another_tool(...)            │  │      tool call
│  │ tool_result: [{...}, {...}, ...]       │  │
│  │ ...                                    │  │
│  └────────────────────────────────────────┘  │
│                                              │
└──────────────────────────────────────────────┘
```

Context is a **finite resource**. Even though modern models support 200K+ token windows, research shows that model performance degrades as context grows — a phenomenon called **context rot**. The more tokens stuffed into the window, the harder it is for the model to attend to the important ones.

As Anthropic's engineering team puts it: LLMs have an "attention budget" that gets stretched thin as context grows, because the transformer architecture creates n² pairwise relationships for n tokens.

### 1.3 What Is Traditional Tool Calling?

Traditional tool calling allows Claude to interact with external systems (databases, APIs, file systems) by:

1. Claude decides it needs to call a tool
2. Claude outputs a `tool_use` block with the tool name and parameters
3. The API returns this to the developer's server
4. The developer's server executes the real tool
5. The developer's server sends back a `tool_result`
6. The `tool_result` is appended to the message history
7. Claude reads the result and decides what to do next

Each step 1-7 is one **round trip**, and each round trip requires a full **model inference pass** (Claude has to "think" about what to do next).

### 1.4 What Is the Sandbox (Code Execution Environment)?

The sandbox is an isolated Python runtime environment hosted on Anthropic's infrastructure. It is a container where Claude can write and execute Python code. The sandbox:

- Has a Python interpreter with common libraries pre-installed
- Cannot access the internet
- Cannot access Anthropic's internal systems
- Cannot reach the developer's server directly
- Has a controlled communication channel managed by the API
- Expires after ~4.5 minutes of inactivity

The sandbox was originally introduced as the "Code Execution Tool" — allowing Claude to run Python code for calculations, data analysis, and chart generation. Programmatic Tool Calling extends this sandbox to also serve as a tool orchestration environment.

### 1.5 What Is Inference?

Inference is the process of Claude generating a response. When the API receives a request, it feeds the entire context window into the model, and Claude produces output tokens one at a time. This is computationally expensive and takes ~1-3 seconds per pass (sometimes longer for complex reasoning).

This matters because: **every traditional tool call requires a separate inference pass**. The model must read the entire context, reason about the tool result, and decide what to do next. With 10 tool calls, that's 11 inference passes.

---

## 2. The Problem: Why Traditional Tool Calling Breaks Down

### 2.1 Context Pollution

Every tool result gets appended to the message history, which is part of the context window. Consider an agent that queries sales data for 5 regions:

```
Context Window Growth with Traditional Tool Calling
────────────────────────────────────────────────────

Turn 1: User query + system prompt                    ~2,000 tokens
Turn 2: Claude calls query_database("West")           ~   200 tokens
Turn 3: Result: 500 rows of sales data                ~15,000 tokens
Turn 4: Claude calls query_database("East")           ~   200 tokens
Turn 5: Result: 480 rows of sales data                ~14,400 tokens
Turn 6: Claude calls query_database("Central")        ~   200 tokens
Turn 7: Result: 520 rows of sales data                ~15,600 tokens
Turn 8: Claude calls query_database("North")          ~   200 tokens
Turn 9: Result: 490 rows of sales data                ~14,700 tokens
Turn 10: Claude calls query_database("South")         ~   200 tokens
Turn 11: Result: 510 rows of sales data               ~15,300 tokens
Turn 12: Claude's final answer                        ~   500 tokens
                                                      ─────────────
Total context consumed:                               ~78,500 tokens
Actual useful information in final answer:             ~   500 tokens
```

That's **78,500 tokens** consumed to produce a 500-token summary. And Claude had to read and reason over all 2,500 rows of raw data — most of which was irrelevant to the final answer.

This gets worse with MCP (Model Context Protocol) servers. A typical multi-server setup can consume 55K-134K tokens in tool definitions alone, before the conversation even starts:

```
MCP Token Overhead Example
──────────────────────────
GitHub:    35 tools  ~26K tokens
Slack:     11 tools  ~21K tokens
Sentry:     5 tools   ~3K tokens
Grafana:    5 tools   ~3K tokens
Splunk:     2 tools   ~2K tokens
───────────────────────────────
Total:     58 tools  ~55K tokens  (before any conversation!)
```

### 2.2 Latency from Inference Overhead

Each tool call requires Claude to:
1. Read the entire context window (including all previous tool results)
2. Reason about what it has seen
3. Decide which tool to call next
4. Generate the tool call parameters

This is a full inference pass: ~1-3 seconds each time. For a 5-tool workflow:

```
Traditional: 5 tool calls
─────────────────────────────────────────────────────────────────
Claude inference (~1-3s)  →  tool execution (~100ms)  →  into context
Claude inference (~1-3s)  →  tool execution (~100ms)  →  into context
Claude inference (~1-3s)  →  tool execution (~100ms)  →  into context
Claude inference (~1-3s)  →  tool execution (~100ms)  →  into context
Claude inference (~1-3s)  →  tool execution (~100ms)  →  into context
Claude inference (~1-3s)  →  final answer
─────────────────────────────────────────────────────────────────
Total: 6 inference passes × ~2s each = ~12 seconds of inference
       5 tool executions × ~100ms each = ~0.5 seconds of actual work
```

Over 95% of the time is spent on Claude *thinking*, not on the actual tool operations.

### 2.3 Cost from Token Consumption

Each inference pass processes the full context window. As the context grows with each tool result, every subsequent pass reads *everything that came before*. For a pay-per-token API, this compounds quickly:

```
Pass 1: reads  2,000 tokens (system + query)
Pass 2: reads 17,200 tokens (+ tool call + result)
Pass 3: reads 31,800 tokens (+ tool call + result)
Pass 4: reads 47,600 tokens (+ tool call + result)
Pass 5: reads 63,100 tokens (+ tool call + result)
Pass 6: reads 78,500 tokens (+ tool call + result)
─────────────────────────────────────────────────
Total input tokens billed: ~240,200 tokens
```

You are billed for reading the same data over and over, with each pass more expensive than the last.

### 2.4 Accuracy Degradation

With large context windows full of raw data, Claude is more likely to:
- Lose track of what it was doing
- Misinterpret values buried in thousands of rows
- Make errors aggregating or comparing data via natural language reasoning
- Select the wrong tool when dozens of similar tool definitions are loaded

---

## 3. The Solution: Programmatic Tool Calling

### 3.1 The Core Idea

Instead of Claude requesting tools one at a time via JSON, Claude **writes a Python script** that orchestrates the entire workflow. The script runs in the sandbox. Tool calls within the script are executed by the developer's server, but results go back to the sandbox — not to Claude's context. Only the final `print()` output reaches Claude.

```
Traditional Tool Calling                  Programmatic Tool Calling
════════════════════════                  ═════════════════════════

User Query                                User Query
  ↓                                         ↓
Claude: Pick tool 1                       Claude: Write Python script
  → inference → Tool 1 Result               ↓
  → into context                          Sandbox:
Claude: Pick tool 2                         await tool_1() → Tool Results
  → inference → Tool 2 Result               await tool_2() → Tool Results
  → into context                            await tool_3() → Tool Results
Claude: Pick tool 3                         filter + aggregate
  → inference → Tool 3 Result               print(summary)
  → into context                            ↓ only summary
  ... repeat N times ...                  Claude: Final answer
Claude: Final answer

N+1 inference passes                      2 inference passes
ALL results in context                    Only summary in context
43,588 avg tokens                         27,297 avg tokens (37% less)
```

### 3.2 Why Code Instead of JSON?

LLMs are trained on billions of lines of code. Writing Python to call functions, process data, and control flow is **natural** to them. Traditional JSON tool calling is a synthetic format that LLMs are less natively proficient at.

Code gives Claude:
- **Loops**: iterate over items without N round trips
- **Conditionals**: make decisions based on intermediate results
- **Data processing**: filter, sort, aggregate without natural language reasoning
- **Error handling**: try/except instead of hoping the model notices an error
- **Parallel execution**: `asyncio.gather()` for concurrent tool calls

### 3.3 How It's Enabled

You mark tools as callable from code using the `allowed_callers` field:

```json
{
  "tools": [
    {
      "type": "code_execution_20250825",
      "name": "code_execution"
    },
    {
      "name": "query_database",
      "description": "Execute a SQL query. Returns a list of rows as JSON objects.",
      "input_schema": {
        "type": "object",
        "properties": {
          "sql": {"type": "string", "description": "SQL query to execute"}
        },
        "required": ["sql"]
      },
      "allowed_callers": ["code_execution_20250825"]
    }
  ]
}
```

The `allowed_callers` field has three possible configurations:
- `["direct"]` — Only callable via traditional tool calling (default if omitted)
- `["code_execution_20250825"]` — Only callable from within the sandbox
- `["direct", "code_execution_20250825"]` — Callable both ways

Anthropic recommends choosing one or the other, not both, to give Claude clearer guidance.

---

## 4. Architecture Deep Dive

### 4.1 The Three Actors

Programmatic Tool Calling involves three distinct components:

```
┌──────────────────┐    ┌──────────────────────────┐    ┌──────────────────┐
│   Your Server    │    │    Anthropic API          │    │     Sandbox      │
│  (Developer's    │    │  (Claude + container      │    │  (Python runtime │
│   Application)   │    │   management)             │    │   on Anthropic's │
│                  │    │                            │    │   infrastructure)│
│ - Makes API calls│    │ - Hosts Claude model       │    │                  │
│ - Executes real  │    │ - Manages context window   │    │ - Runs Python    │
│   tools (SQL,    │    │ - Routes data between      │    │   code Claude    │
│   APIs, etc.)    │    │   Claude and sandbox       │    │   writes         │
│ - Has access to  │    │ - Decides what enters      │    │ - No internet    │
│   your data and  │    │   Claude's context         │    │ - No direct      │
│   infrastructure │    │ - Manages container        │    │   access to your │
│                  │    │   lifecycle                 │    │   server         │
└──────────────────┘    └──────────────────────────┘    └──────────────────┘
```

**Your Server** is any code you control — a backend service, a script, a Lambda function. It's the entity that calls the Anthropic API and fulfills tool execution requests.

**Anthropic API** is the central orchestrator. It hosts Claude, manages the sandbox containers, and critically, **routes data** between your server, Claude's context, and the sandbox.

**Sandbox** is an isolated Python runtime. Claude writes code; the sandbox executes it. It cannot reach outside its container except through a controlled channel managed by the API.

### 4.2 The Routing Decision

The key to understanding PTC is understanding that the Anthropic API acts as a **router**. When a `tool_result` arrives from your server, the API checks the `caller` field to decide where to send it:

```
                         Anthropic API (the router)
                        ┌────────────────────────────┐
                        │                            │
Your server ──────►     │   tool_result arrives      │
  tool_result           │                            │
  (2000 rows)           │   Check: Is this for a     │
                        │   programmatic tool call?  │
                        │                            │
                        │        YES                 │
                        │   (caller.type =           │
                        │    code_execution)         │
                        │     │              │       │
                        │     ▼              ▼       │
                        │   Route to       DO NOT    │
                        │   sandbox        append    │
                        │   process        to msg    │
                        │                  history   │
                        │                            │
                        │        NO                  │
                        │   (caller.type =           │
                        │    direct)                 │
                        │     │              │       │
                        │     ▼              ▼       │
                        │   DO NOT         Append    │
                        │   send to        to msg    │
                        │   sandbox        history   │
                        │                  (enters   │
                        │                  context)  │
                        └────────────────────────────┘
```

This routing is how the same data (`tool_result`) can either pollute the context (traditional) or stay invisible to Claude (PTC). It's an architectural decision at the API layer, not magic.

### 4.3 What "Enters Context" Actually Means

"Claude's context" = the message history that gets fed into the model on the next inference pass. When we say a tool result "enters context," it means:

1. The `tool_result` is appended to the `messages` array
2. On the next inference pass, Claude reads the entire `messages` array
3. Claude sees and reasons over the raw tool result data
4. This data contributes to token consumption and attention budget depletion

When a tool result goes to the sandbox instead, none of the above happens. The data exists only as a Python variable inside the sandbox process.

---

## 5. Step-by-Step Flow

Here is the complete flow of a PTC interaction, showing all three actors:

```
Your Server                  Anthropic API                     Sandbox
(Developer's App)            (Claude + container)              (Python runtime)
═════════════════            ═════════════════════             ═════════════════
       │                            │                               │
       │  POST /messages            │                               │
       │  + tool definitions        │                               │
       │    (with allowed_callers)  │                               │
       │  + user query              │                               │
       │ ──────────────────────►    │                               │
       │                      ┌─────┴─────┐                        │
       │                      │INFERENCE #1│                        │
       │                      │  (~1-3s)   │                        │
       │                      │Claude reads│                        │
       │                      │the query & │                        │
       │                      │tools, then │                        │
       │                      │writes a    │                        │
       │                      │Python script                       │
       │                      └─────┬─────┘                        │
       │                            │── script ───────────────────► │
       │                            │                       code starts running
       │                            │                               │
       │                            │                    await query_db("West")
       │                            │ ◄──────────── execution pauses│
       │ ◄── tool_use block ────────│                               │
       │  {name: "query_db",        │                               │
       │   input: {sql: "..."},     │                               │
       │   caller: {                │                               │
       │     type: "code_execution",│                               │
       │     tool_id: "srvtoolu_x"}}│                               │
       │                            │                               │
 ┌─────┴─────┐                      │                               │
 │Execute    │                      │                               │
 │REAL SQL   │ NO INFERENCE         │                               │
 │query on   │ HAPPENING            │                               │
 │your DB    │ HERE                 │                               │
 │(~100ms)   │                      │                               │
 └─────┬─────┘                      │                               │
       │                            │                               │
       │── tool_result ────────►    │                               │
       │   (500 rows, ~15K tokens)  │── into sandbox ──────────►    │
       │                            │   NOT Claude's context   code resumes
       │                            │                               │
       │                            │                    await query_db("East")
       │                            │ ◄──────────── execution pauses│
       │ ◄── tool_use block ────────│                               │
       │                            │                               │
 ┌─────┴─────┐                      │                               │
 │Execute    │ NO INFERENCE         │                               │
 │REAL SQL   │ HAPPENING            │                               │
 │(~100ms)   │ HERE                 │                               │
 └─────┬─────┘                      │                               │
       │── tool_result ────────►    │── into sandbox ──────────►    │
       │                            │   NOT Claude's context   code resumes
       │                            │                               │
       │                            │               ...repeat for each region...
       │                            │                               │
       │                            │                      All queries done.
       │                            │                      Python code now:
       │                            │                        filter + aggregate
       │                            │                        print(summary)
       │                            │                               │
       │                            │ ◄─── only summary ───────────│
       │                            │      (~200 tokens)            │
       │                            │      enters Claude's context  │
       │                      ┌─────┴─────┐                        │
       │                      │INFERENCE #2│                        │
       │                      │  (~1-3s)   │                        │
       │                      │Claude reads│                        │
       │                      │the summary │                        │
       │                      │and writes  │                        │
       │                      │the final   │                        │
       │                      │answer      │                        │
       │                      └─────┬─────┘                        │
       │ ◄── final response ────────│                               │
       │                            │                               │
```

### What the API Response Looks Like at Each Stage

**After Inference #1** — Claude's response includes the code execution block:

```json
{
  "content": [
    {
      "type": "text",
      "text": "I'll query sales data for all regions and compare."
    },
    {
      "type": "server_tool_use",
      "id": "srvtoolu_abc123",
      "name": "code_execution",
      "input": {
        "code": "regions = ['West', 'East', 'Central']\nresults = {}\nfor r in regions:\n    data = await query_database(f\"SELECT ... WHERE region='{r}'\")\n    results[r] = sum(row['revenue'] for row in data)\ntop = max(results.items(), key=lambda x: x[1])\nprint(f'Top region: {top[0]} with ${top[1]:,}')"
      }
    },
    {
      "type": "tool_use",
      "id": "toolu_def456",
      "name": "query_database",
      "input": {"sql": "SELECT ... WHERE region='West'"},
      "caller": {
        "type": "code_execution_20250825",
        "tool_id": "srvtoolu_abc123"
      }
    }
  ],
  "container": {
    "id": "container_xyz789",
    "expires_at": "2025-01-15T14:30:00Z"
  },
  "stop_reason": "tool_use"
}
```

Notice: the response contains BOTH the `server_tool_use` (Claude's code) AND the first `tool_use` (the sandbox has already started executing and hit its first `await`).

**Your server sends back the tool result:**

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_def456",
      "content": "[{\"customer_id\": \"C1\", \"revenue\": 45000}, ...]"
    }
  ]
}
```

**Important restriction**: When responding to programmatic tool calls, your message must contain **only** `tool_result` blocks. No text content allowed. This is because the result is going to the sandbox, not to Claude.

**After all tool calls complete** — the final response:

```json
{
  "content": [
    {
      "type": "code_execution_tool_result",
      "tool_use_id": "srvtoolu_abc123",
      "content": {
        "type": "code_execution_result",
        "stdout": "Top region: West with $145,000 in revenue",
        "stderr": "",
        "return_code": 0
      }
    },
    {
      "type": "text",
      "text": "Based on the analysis, the West region had the highest revenue at $145,000."
    }
  ],
  "stop_reason": "end_turn"
}
```

Claude only saw the `stdout` from the code — "Top region: West with $145,000" — and wrote a final answer based on that. The thousands of rows of raw data were processed in the sandbox and never entered the conversation.

---

## 6. Why Latency Is Reduced

A common misconception: "Each `await` in the sandbox still triggers a round trip to my server, so how is latency reduced?"

The answer: **the expensive part is model inference, not tool execution.**

```
Cost of operations:
─────────────────────────────────────────────────────────────
Model inference pass:    ~1,000-3,000ms  (read full context, reason, generate)
Tool execution round trip:   ~50-200ms   (your server runs SQL, returns result)
─────────────────────────────────────────────────────────────
```

In traditional calling, every tool call requires BOTH an inference pass AND a tool execution. In PTC, tool calls only require the tool execution — the sandbox continues running code without needing Claude to "think."

```
Traditional: 5 tool calls
══════════════════════════════════════════════════════════════════
Claude inference (~2s)  → tool execution (~100ms)  → into context
Claude inference (~2s)  → tool execution (~100ms)  → into context
Claude inference (~2s)  → tool execution (~100ms)  → into context
Claude inference (~2s)  → tool execution (~100ms)  → into context
Claude inference (~2s)  → tool execution (~100ms)  → into context
Claude inference (~2s)  → final answer
──────────────────────────────────────────────────────────────────
Inference time: 6 × ~2s = ~12s
Tool exec time: 5 × ~100ms = ~0.5s
Total: ~12.5s

PTC: 5 tool calls
══════════════════════════════════════════════════════════════════
Claude inference (~2s)  → writes the entire Python script
                          sandbox runs code:
                            tool execution (~100ms)  ← NO inference
                            tool execution (~100ms)  ← NO inference
                            tool execution (~100ms)  ← NO inference
                            tool execution (~100ms)  ← NO inference
                            tool execution (~100ms)  ← NO inference
                          sandbox: filter → print(summary)
Claude inference (~2s)  → final answer
──────────────────────────────────────────────────────────────────
Inference time: 2 × ~2s = ~4s
Tool exec time: 5 × ~100ms = ~0.5s
Total: ~4.5s
```

**Speedup: ~12.5s → ~4.5s (64% faster)**

The more tool calls involved, the bigger the win. For 20 tool calls:
- Traditional: 21 inference passes (~42s) + 20 tool execs (~2s) = ~44s
- PTC: 2 inference passes (~4s) + 20 tool execs (~2s) = ~6s

### Parallel Execution: An Additional Win

With `asyncio.gather()`, the sandbox can dispatch multiple tool calls simultaneously:

```python
# Sequential: 5 round trips one after another = 500ms
for region in regions:
    data = await query_database(f"SELECT ... WHERE region='{region}'")

# Parallel: 5 round trips at the same time = ~100ms
results = await asyncio.gather(*[
    query_database(f"SELECT ... WHERE region='{r}'")
    for r in regions
])
```

The API handles parallel tool calls by returning multiple `tool_use` blocks at once. Your server fulfills them all and sends back all results. The sandbox resumes with all five results available.

---

## 7. Why Context Isn't Polluted

### 7.1 The Routing Mechanism

The Anthropic API is the gatekeeper. It decides where incoming `tool_result` data goes based on how the tool was invoked:

```
Scenario A: Traditional Tool Call
─────────────────────────────────
tool_result arrives → API checks caller → caller.type = "direct"
                    → API appends to message history
                    → Next inference: Claude sees the raw data
                    → Tokens consumed: all of them

Scenario B: Programmatic Tool Call
──────────────────────────────────
tool_result arrives → API checks caller → caller.type = "code_execution"
                    → API injects into sandbox as Python variable
                    → Next inference: Claude sees only print() output
                    → Tokens consumed: only the summary
```

### 7.2 What Claude Sees vs. What the Sandbox Sees

```
                    Traditional                    PTC
                    ═══════════                    ═══
Claude sees:        2,500 rows of raw data         "Top region: West, $145K"
                    (~75,000 tokens)               (~20 tokens)

Sandbox sees:       (no sandbox involved)          2,500 rows of raw data
                                                   (as Python variables,
                                                    not tokens)
```

The raw data exists — it has to, because real computation happens on it. But it exists **as Python variables in RAM**, not as tokens in Claude's context window. Python processing (filtering, aggregation, sorting) is virtually free in terms of tokens.

### 7.3 Token Accounting

Anthropic explicitly states:

> "Token counting for programmatic tool calls: Tool results from programmatic invocations do not count toward your input/output token usage. Only the final code execution result and Claude's response count."

This means you're billed for:
- The initial request (user query + tool definitions)
- Claude's code generation (the Python script)
- The final summary entering context
- Claude's final answer

You're NOT billed for:
- The raw tool results (they never enter the token-counted context)
- Intermediate processing (happens in the sandbox)

---

## 8. The Sandbox: Controlled Isolation, Not Total Isolation

### 8.1 Common Misconception

"If results go INTO the sandbox, doesn't that mean the sandbox is breached? A sandbox isn't supposed to accept outside input."

This is a misunderstanding of what "sandbox" means in this context.

### 8.2 What "Sandboxed" Actually Means

The sandbox is **isolated from unauthorized access**, not from all I/O. Think of it like a Docker container with a single, well-defined API port:

```
┌──────────────────────────────────────────────┐
│                  SANDBOX                     │
│                                              │
│  ┌────────────────────────────────────┐      │
│  │ Python Runtime                     │      │
│  │                                    │      │
│  │  result = await query_database()   │      │
│  │            ▲              │        │      │
│  │            │              ▼        │      │
│  │      (receives)     (sends out)    │      │
│  │      tool results   tool requests  │      │
│  └────────────┼──────────────┼────────┘      │
│               │              │               │
│   ┌───────────┴──────────────┴────────┐      │
│   │    Controlled I/O Channel         │      │
│   │    (managed by Anthropic API)     │      │
│   └───────────────────────────────────┘      │
│                                              │
│   BLOCKED:                                   │
│   ✗ No internet access                       │
│   ✗ No filesystem escape                     │
│   ✗ No access to host system                 │
│   ✗ No direct connection to your server      │
│   ✗ No access to other users' containers     │
│   ✗ No access to Anthropic internals         │
│                                              │
│   ALLOWED:                                   │
│   ✓ Receive tool results via API channel     │
│   ✓ Send tool requests via API channel       │
│   ✓ Return final output (stdout) to API      │
│   ✓ Run pre-installed Python packages        │
│   ✓ Read/write files within the container    │
│                                              │
└──────────────────────────────────────────────┘
```

### 8.3 The Analogy

Think of the sandbox as a **sealed lab with a document slot in the door**.

- The scientist (Python code) works inside the lab
- They can't leave, make phone calls, or access the building's other rooms
- But a courier (the API) can slide documents (tool results) through the slot
- The scientist processes the documents and slides a summary back out
- The courier decides who sees the summary (Claude's context)

The lab is secure. The scientist can't escape or access unauthorized resources. But the lab is **designed to receive inputs and produce outputs** through a controlled interface. That's not a breach — it's the intended architecture.

### 8.4 Container Lifecycle

- **Creation**: A new container is created per session (or reused via `container` ID)
- **Expiration**: Containers expire after ~4.5 minutes of inactivity
- **Reuse**: You can pass the `container` ID to maintain state across requests
- **Important**: When a tool call is pending, you must respond before the container expires, or the code gets a `TimeoutError`

---

## 9. Code Examples

### 9.1 Basic Example: Query and Summarize

**Python SDK:**

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=4096,
    messages=[
        {
            "role": "user",
            "content": "Query sales for West, East, and Central regions. "
                       "Which had the highest revenue?",
        }
    ],
    tools=[
        {"type": "code_execution_20250825", "name": "code_execution"},
        {
            "name": "query_database",
            "description": (
                "Execute a SQL query against the sales database. "
                "Returns a list of rows as JSON objects with fields: "
                "region (str), revenue (float), quarter (str)."
            ),
            "input_schema": {
                "type": "object",
                "properties": {
                    "sql": {
                        "type": "string",
                        "description": "SQL query to execute",
                    }
                },
                "required": ["sql"],
            },
            "allowed_callers": ["code_execution_20250825"],
        },
    ],
)
```

### 9.2 Handling the Tool Call Loop

When the API returns a `tool_use` with a `caller` field, you need to:
1. Execute the real tool
2. Send back the result
3. Repeat until `stop_reason` is `"end_turn"`

```python
import anthropic
import json

client = anthropic.Anthropic()

def execute_tool(name, input_data):
    """Execute the actual tool on your infrastructure."""
    if name == "query_database":
        # Run the real SQL query against your database
        rows = your_database.execute(input_data["sql"])
        return json.dumps(rows)
    raise ValueError(f"Unknown tool: {name}")

def run_conversation(user_message, tools):
    messages = [{"role": "user", "content": user_message}]
    container_id = None

    while True:
        # Make API call
        kwargs = {
            "model": "claude-opus-4-6",
            "max_tokens": 4096,
            "messages": messages,
            "tools": tools,
        }
        if container_id:
            kwargs["container"] = container_id

        response = client.messages.create(**kwargs)

        # Save container ID for reuse
        if response.container:
            container_id = response.container.id

        # If no more tool calls, we're done
        if response.stop_reason == "end_turn":
            return response

        # Collect tool results
        tool_results = []
        assistant_content = []

        for block in response.content:
            assistant_content.append(block)

            if block.type == "tool_use":
                # Execute the real tool
                result = execute_tool(block.name, block.input)
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": result,
                })

        # Add assistant message and tool results to history
        messages.append({"role": "assistant", "content": assistant_content})
        messages.append({"role": "user", "content": tool_results})
```

### 9.3 TypeScript SDK Example

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-opus-4-6",
  max_tokens: 4096,
  messages: [
    {
      role: "user",
      content: "Query sales for all regions and find the top performer",
    },
  ],
  tools: [
    {
      type: "code_execution_20250825",
      name: "code_execution",
    },
    {
      name: "query_database",
      description:
        "Execute a SQL query. Returns JSON array of row objects.",
      input_schema: {
        type: "object",
        properties: {
          sql: { type: "string", description: "SQL query" },
        },
        required: ["sql"],
      },
      allowed_callers: ["code_execution_20250825"],
    },
  ],
});
```

### 9.4 cURL Example

```bash
curl https://api.anthropic.com/v1/messages \
    --header "x-api-key: $ANTHROPIC_API_KEY" \
    --header "anthropic-version: 2023-06-01" \
    --header "content-type: application/json" \
    --data '{
        "model": "claude-opus-4-6",
        "max_tokens": 4096,
        "messages": [
            {
                "role": "user",
                "content": "Query sales data for West, East, and Central"
            }
        ],
        "tools": [
            {
                "type": "code_execution_20250825",
                "name": "code_execution"
            },
            {
                "name": "query_database",
                "description": "Execute SQL. Returns JSON rows.",
                "input_schema": {
                    "type": "object",
                    "properties": {
                        "sql": {"type": "string"}
                    },
                    "required": ["sql"]
                },
                "allowed_callers": ["code_execution_20250825"]
            }
        ]
    }'
```

---

## 10. Advanced Patterns

### 10.1 Batch Processing with Loops

Claude writes code that processes multiple items without N inference passes:

```python
# What Claude writes in the sandbox:
regions = ["West", "East", "Central", "North", "South"]
results = {}
for region in regions:
    data = await query_database(
        f"SELECT SUM(revenue) as total FROM sales WHERE region='{region}'"
    )
    results[region] = data[0]["total"]

top_region = max(results.items(), key=lambda x: x[1])
print(f"Top region: {top_region[0]} with ${top_region[1]:,} in revenue")
```

Without PTC: 5 inference passes + 5 tool calls.
With PTC: 1 inference pass + 5 tool calls (in a loop, no inference between them).

### 10.2 Early Termination

Stop processing as soon as a condition is met:

```python
# Find the first healthy endpoint — don't check all of them
endpoints = ["us-east", "eu-west", "ap-south", "us-west"]
for endpoint in endpoints:
    status = await check_health(endpoint)
    if status["healthy"]:
        print(f"Found healthy endpoint: {endpoint}")
        break
else:
    print("No healthy endpoints found")
```

Without PTC: Claude would check all 4, then reason about which was healthy.
With PTC: Stops at the first healthy one (potentially 1 tool call instead of 4).

### 10.3 Conditional Tool Selection

Choose different tools based on intermediate results:

```python
file_info = await get_file_metadata(path)
if file_info["size_bytes"] < 10_000:
    content = await read_full_file(path)
else:
    content = await read_file_summary(path)
print(content)
```

### 10.4 Data Filtering

Process large datasets and return only what matters:

```python
# Fetch 10,000 log entries, return only the 10 most recent errors
logs = await fetch_logs(server_id="prod-01", limit=10000)
errors = [log for log in logs if log["level"] == "ERROR"]
errors.sort(key=lambda x: x["timestamp"], reverse=True)

print(f"Found {len(errors)} errors out of {len(logs)} total entries")
print("Most recent 10 errors:")
for e in errors[:10]:
    print(f"  [{e['timestamp']}] {e['message']}")
```

Without PTC: 10,000 log entries (~300K tokens) enter Claude's context.
With PTC: Only the 10-line summary enters context (~200 tokens).

### 10.5 Parallel Tool Calls with asyncio.gather

```python
import asyncio

# Fetch data from 5 sources simultaneously
team, budgets, expenses, projects, reviews = await asyncio.gather(
    get_team_members("engineering"),
    get_budget_limits(),
    get_quarterly_expenses("Q3"),
    get_active_projects(),
    get_performance_reviews("Q3"),
)

# Process everything in code
over_budget = [
    m for m in team
    if expenses.get(m["id"], 0) > budgets.get(m["level"], float("inf"))
]
print(f"{len(over_budget)} team members over budget")
```

### 10.6 Budget Compliance Check (Full Example)

A realistic business workflow:

```python
import asyncio
import json

# Step 1: Get team members
team = await get_team_members("engineering")

# Step 2: Get budget limits for each unique employee level (in parallel)
levels = list(set(m["level"] for m in team))
budget_results = await asyncio.gather(*[
    get_budget_by_level(level) for level in levels
])
budgets = {level: budget for level, budget in zip(levels, budget_results)}

# Step 3: Fetch all expenses in parallel
expenses = await asyncio.gather(*[
    get_expenses(m["id"], "Q3") for m in team
])

# Step 4: Find employees who exceeded their travel budget
exceeded = []
for member, exp in zip(team, expenses):
    budget = budgets[member["level"]]
    total = sum(e["amount"] for e in exp)
    if total > budget["travel_limit"]:
        exceeded.append({
            "name": member["name"],
            "spent": total,
            "limit": budget["travel_limit"],
            "over_by": total - budget["travel_limit"],
        })

# Step 5: Only this reaches Claude
print(json.dumps(exceeded, indent=2))
```

Traditional approach: 20+ tool calls, 2,000+ expense line items in context (~200KB).
PTC: Same 20+ tool calls, but only the 2-3 people who exceeded budget enter context (~1KB).

---

## 11. Dynamic Filtering: PTC Applied to Web Search

### 11.1 The Web Search Problem

Web search is extremely token-intensive. An agent needs to:
1. Make a search query
2. Pull search result snippets into context
3. Fetch full HTML from multiple websites
4. Reason over all the content to find an answer

Most of the fetched content is irrelevant — navigation menus, ads, footers, unrelated paragraphs. All of it pollutes the context window.

### 11.2 How Dynamic Filtering Works

With the new `web_search_20260209` and `web_fetch_20260209` tools (released Feb 17, 2026), Claude automatically uses PTC under the hood:

1. Claude makes a web search query
2. Results come back to the sandbox
3. Claude writes Python code to filter the results — extracting only relevant sections
4. Only the filtered content enters Claude's context

This is **automatic** — you don't need to configure `allowed_callers`. Just use the new tool types:

```json
{
  "model": "claude-opus-4-6",
  "max_tokens": 4096,
  "tools": [
    {"type": "web_search_20260209", "name": "web_search"},
    {"type": "web_fetch_20260209",  "name": "web_fetch"}
  ],
  "messages": [
    {
      "role": "user",
      "content": "What is the current P/E ratio of AAPL vs GOOGL?"
    }
  ]
}
```

### 11.3 Benchmark Results

```
BrowseComp (finding hard-to-find information):
──────────────────────────────────────────────
                    Without filtering    With filtering    Improvement
Sonnet 4.6          33.3%               46.6%            +13.3%
Opus 4.6            45.3%               61.6%            +16.3%

DeepSearchQA (finding all correct answers via search):
──────────────────────────────────────────────────────
                    Without filtering    With filtering    Improvement
Sonnet 4.6 (F1)    52.6%               59.4%            +6.8%
Opus 4.6 (F1)      69.8%               77.3%            +7.5%

Average: 11% accuracy improvement, 24% fewer input tokens
```

### 11.4 The Opus Cost Paradox

Opus 4.6 writes more sophisticated filtering code than Sonnet 4.6. While this produces better accuracy, the code generation itself costs output tokens. For Opus, the price-weighted token count *increased* on some benchmarks, even though the input tokens decreased.

Sonnet 4.6 saw decreases on both benchmarks.

The takeaway: PTC almost always reduces input tokens and improves accuracy, but the total cost depends on how much code the model writes. More capable models may write more elaborate filtering logic.

---

## 12. Companion Features: Tool Search and Tool Use Examples

PTC is part of a trio of advanced tool use features released together. Each solves a different bottleneck:

### 12.1 Tool Search Tool

**Problem**: Loading all tool definitions upfront wastes tokens.
**Solution**: Claude searches for tools on-demand.

```
Without Tool Search:                  With Tool Search:
─────────────────────                 ──────────────────
All 58 tools loaded upfront           Only Tool Search loaded (~500 tokens)
~55K tokens consumed                  Tools discovered as needed (~3K tokens)
before conversation starts            95% context savings
```

Implementation: Mark tools with `defer_loading: true`. Claude uses a search tool to find what it needs.

```json
{
  "tools": [
    {"type": "tool_search_tool_regex_20251119", "name": "tool_search_tool_regex"},
    {
      "name": "github.createPullRequest",
      "description": "Create a pull request",
      "input_schema": { ... },
      "defer_loading": true
    }
  ]
}
```

### 12.2 Tool Use Examples

**Problem**: JSON schemas define structure but not usage patterns.
**Solution**: Provide example tool calls directly in definitions.

```json
{
  "name": "create_ticket",
  "input_schema": { ... },
  "input_examples": [
    {
      "title": "Login page returns 500 error",
      "priority": "critical",
      "labels": ["bug", "authentication", "production"],
      "due_date": "2024-11-06"
    },
    {
      "title": "Add dark mode support",
      "labels": ["feature-request", "ui"]
    }
  ]
}
```

From examples, Claude learns format conventions (date format, ID patterns), when to include optional parameters, and correlations between parameter values.

Internal testing: accuracy improved from 72% to 90% on complex parameter handling.

### 12.3 How They Work Together

```
Bottleneck                          Feature
───────────────────────────         ──────────────────────────
Too many tool definitions           → Tool Search Tool
  in context                           (discover on-demand)

Large intermediate results          → Programmatic Tool Calling
  polluting context                    (process in sandbox)

Wrong parameters / malformed        → Tool Use Examples
  tool calls                           (learn from examples)
```

---

## 13. When to Use PTC

### Good Use Cases

| Scenario | Why PTC Helps |
|----------|---------------|
| Processing large datasets where you only need aggregates | Raw data stays in sandbox, only summary enters context |
| Multi-step workflows with 3+ dependent tool calls | Eliminates N-1 inference passes |
| Filtering/sorting/transforming tool results | Code is more precise than natural language reasoning |
| Tasks where intermediate data shouldn't influence reasoning | Claude focuses on conclusions, not raw data |
| Parallel operations across many items (50 endpoints, 100 records) | `asyncio.gather()` + no inference overhead |
| Web search tasks | Dynamic filtering removes irrelevant HTML |

### Less Ideal Use Cases

| Scenario | Why PTC May Not Help |
|----------|---------------------|
| Single tool call with small response | Sandbox overhead outweighs savings |
| Claude needs to reason about intermediate results | If reasoning over raw data is the point, don't hide it |
| Very fast lookups with tiny responses | Code execution adds latency for no benefit |
| Tasks requiring immediate user feedback between steps | Sandbox executes non-interactively |

### Decision Framework

```
                          ┌─────────────────────────┐
                          │ How many tool calls?    │
                          └────────┬────────────────┘
                                   │
                          ┌────────┴────────┐
                          │                 │
                        1-2              3+
                          │                 │
                          ▼                 ▼
                 ┌────────────────┐  ┌─────────────────┐
                 │ Are results    │  │ Use PTC          │
                 │ large (>1KB)?  │  │ (almost always   │
                 └───────┬────────┘  │  beneficial)     │
                         │           └─────────────────┘
                    ┌────┴────┐
                    │         │
                   No        Yes
                    │         │
                    ▼         ▼
             Use traditional   Consider PTC
             tool calling      (filter results
                               in sandbox)
```

---

## 14. Performance Numbers

### Token Usage

| Metric | Traditional | PTC | Improvement |
|--------|-------------|-----|-------------|
| Average tokens (complex research) | 43,588 | 27,297 | **37% reduction** |
| Token range (Cloudflare findings) | Baseline | 30-80% less | **30-80% reduction** |
| Extreme cases | Baseline | Up to 98% less | (per specific workflows) |

### Accuracy

| Benchmark | Traditional | PTC | Improvement |
|-----------|-------------|-----|-------------|
| Internal knowledge retrieval | 25.6% | 28.5% | +2.9% |
| GIA benchmarks | 46.5% | 51.2% | +4.7% |
| BrowseComp (Opus 4.6 w/ filtering) | 45.3% | 61.6% | +16.3% |
| DeepSearchQA (Opus 4.6 w/ filtering) | 69.8% | 77.3% | +7.5% |

### Tool Discovery (with Tool Search Tool)

| Metric | Traditional | With Tool Search | Improvement |
|--------|-------------|------------------|-------------|
| MCP eval accuracy (Opus 4) | 49% | 74% | +25% |
| MCP eval accuracy (Opus 4.5) | 79.5% | 88.1% | +8.6% |
| Token overhead (50+ tools) | ~72K tokens | ~3.5K tokens | **95% reduction** |

---

## 15. Industry Context

Programmatic Tool Calling is not an isolated Anthropic invention. Multiple companies arrived at the same conclusion independently: **code is a better orchestration layer than JSON**.

```
Industry Convergence: Code > Tool Calling
═════════════════════════════════════════

Timeline:
─────────────────────────────────────────────────────────────────────────────

Sep 26, 2025     Cloudflare publishes "Code Mode: The Better Way to Use MCP"
                 TypeScript in V8 isolates, 81% fewer tokens (batch)

Nov 4, 2025      Anthropic publishes "Code Execution with MCP"
                 Python in sandbox, references Cloudflare findings

Nov 24, 2025     Anthropic releases Advanced Tool Use (beta)
                 PTC + Tool Search Tool + Tool Use Examples
                 37% token reduction, improved accuracy

Dec 2025+        Open source explosion
                 Goose agent adds Code Mode MCP support
                 LiteLLM adds native PTC support across providers
                 Multiple GitHub implementations appear

Feb 17, 2026     Anthropic graduates all tools to GA
(Today)          New web search/fetch with Dynamic Filtering
                 11% accuracy improvement, 24% fewer input tokens

Parallel developments:
──────────────────────
Google Gemini     Code Execution since Gemini 2.0
                  Python sandbox for data processing + computation

OpenAI GPT-5.2   Mega-Agent: 20+ tools behind single API
                  "Collapsed multi-agent" architecture
```

The pattern mirrors previous Anthropic-led standards:
- **MCP** (Model Context Protocol) → now adopted across the industry
- **Agent Skills** → adopted by most coding agents
- **PTC** → likely the next industry standard

The underlying insight: LLMs are trained on billions of lines of code but barely any synthetic JSON tool-calling formats. Letting them write code to call functions plays to their strengths.

---

## 16. Constraints and Limitations

### 16.1 Feature Incompatibilities

| Feature | Compatible with PTC? |
|---------|---------------------|
| Structured outputs (`strict: true`) | No |
| `tool_choice` (forcing a specific tool) | No |
| `disable_parallel_tool_use: true` | No |

### 16.2 Tools That Cannot Be Called Programmatically

Currently, these tools cannot be invoked from within the sandbox:
- Web search (use `web_search_20260209` instead, which has built-in PTC)
- Web fetch (use `web_fetch_20260209` instead)
- MCP connector tools

### 16.3 Message Formatting Restrictions

When responding to programmatic tool calls, your message must contain **only** `tool_result` blocks. You cannot include text:

```json
// INVALID — no text allowed with programmatic tool results
{
  "role": "user",
  "content": [
    {"type": "tool_result", "tool_use_id": "toolu_01", "content": "[...]"},
    {"type": "text", "text": "What should I do next?"}   // ← ERROR
  ]
}

// VALID
{
  "role": "user",
  "content": [
    {"type": "tool_result", "tool_use_id": "toolu_01", "content": "[...]"}
  ]
}
```

This restriction only applies to programmatic tool calls. Traditional tool calls can include text alongside results.

### 16.4 Container Expiration

Containers expire after ~4.5 minutes of inactivity. If your tool execution takes longer, the sandbox will timeout:

```json
{
  "type": "code_execution_tool_result",
  "content": {
    "stderr": "TimeoutError: Calling tool ['query_database'] timed out.",
    "return_code": 0
  }
}
```

Monitor the `expires_at` field in responses and ensure your tools respond quickly.

### 16.5 Security Considerations

Tool results are returned as strings and can contain arbitrary content. If your tool returns data from external sources, be aware of code injection risks — the sandbox will attempt to process the result as part of the running Python code.

### 16.6 Rate Limits

Each programmatic tool call counts as a separate invocation against your rate limits. A loop with 20 tool calls counts as 20 invocations.

---

## 17. Troubleshooting

### "Tool not allowed" error

Your tool definition is missing `allowed_callers`:

```json
// Fix: Add this to your tool definition
"allowed_callers": ["code_execution_20250825"]
```

### Container expiration mid-execution

Your tool is taking too long to respond:
- Monitor the `expires_at` field
- Add timeouts to your tool execution
- Break long operations into smaller chunks

### Tool results not parsed correctly

Claude's code can't parse your tool's output:
- Ensure tools return string data (JSON recommended)
- Add detailed output format documentation to your tool description:

```json
{
  "description": "Execute SQL. Returns JSON array of objects with fields: id (int), name (str), revenue (float), region (str)"
}
```

### Debugging Tips

1. **Log all tool calls and results** to trace the flow
2. **Check the `caller` field** to confirm programmatic invocation
3. **Monitor container IDs** to ensure proper reuse
4. **Test tools independently** before enabling PTC
5. **Check `stderr`** in the code execution result for Python errors

---

## Summary: The Complete Mental Model

```
══════════════════════════════════════════════════════════════════════
                    PROGRAMMATIC TOOL CALLING
══════════════════════════════════════════════════════════════════════

WHAT:   Claude writes Python code to call your tools, instead of
        making one-at-a-time JSON tool requests.

WHERE:  The code runs in a sandboxed container on Anthropic's
        infrastructure. Tool results go into the sandbox, NOT
        into Claude's context window.

WHY:    1. Fewer inference passes (2 instead of N+1)
        2. Less context pollution (summary instead of raw data)
        3. Lower cost (37% avg token reduction)
        4. Better accuracy (code logic > natural language reasoning)
        5. Lower latency (tool calls don't need Claude to "think")

WHO:    "You" = the developer's server that calls the Anthropic API
        and executes real tools. Not the end user.

HOW:    Set allowed_callers: ["code_execution_20250825"] on your
        tool definitions. Include the code_execution tool. Handle
        tool_use blocks in a loop until stop_reason = "end_turn".

WHEN:   3+ tool calls, large intermediate data, parallel operations,
        data filtering/aggregation tasks.

WHEN NOT: Single simple tool calls, tasks where Claude needs to
          reason about all intermediate data, trivial lookups.

══════════════════════════════════════════════════════════════════════
```

---

## Model Compatibility

| Model | Tool Version |
|-------|-------------|
| Claude Opus 4.6 (`claude-opus-4-6`) | `code_execution_20250825` |
| Claude Sonnet 4.6 (`claude-sonnet-4-6`) | `code_execution_20250825` |
| Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929`) | `code_execution_20250825` |
| Claude Opus 4.5 (`claude-opus-4-5-20251101`) | `code_execution_20250825` |

## Pricing

PTC uses the same pricing as code execution. Tool results from programmatic invocations do **not** count toward input/output token usage. Only the final code execution result and Claude's response count.

---

## Further Reading

- [Programmatic Tool Calling — API Documentation](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling)
- [Effective Context Engineering for AI Agents — Anthropic Engineering Blog](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Introducing Advanced Tool Use — Anthropic Engineering Blog](https://www.anthropic.com/engineering/advanced-tool-use)
- [Dynamic Filtering for Web Search — Claude Blog](https://claude.com/blog/improved-web-search-with-dynamic-filtering)
- [Agent Skills Overview — API Documentation](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [Equipping Agents for the Real World — Claude Blog](https://claude.com/blog/equipping-agents-for-the-real-world-with-agent-skills)
