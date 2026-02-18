# Dynamic Filtering for Web Search: A Complete Tutorial

**A guide for complete beginners — no prior knowledge of AI, APIs, or programming required.**

---

## Table of Contents

1. [Background: What You Need to Know First](#1-background-what-you-need-to-know-first)
   - 1.1 [What Is a Large Language Model (LLM)?](#11-what-is-a-large-language-model-llm)
   - 1.2 [What Is Claude?](#12-what-is-claude)
   - 1.3 [What Is a Context Window?](#13-what-is-a-context-window)
   - 1.4 [What Are Tokens?](#14-what-are-tokens)
   - 1.5 [What Is Web Search in AI?](#15-what-is-web-search-in-ai)
   - 1.6 [What Is a Tool?](#16-what-is-a-tool)
   - 1.7 [What Is Code Execution / a Sandbox?](#17-what-is-code-execution--a-sandbox)
   - 1.8 [What Is Programmatic Tool Calling (PTC)?](#18-what-is-programmatic-tool-calling-ptc)

2. [The Web Search Problem](#2-the-web-search-problem)
   - 2.1 [The Basic Web Search Flow](#21-the-basic-web-search-flow)
   - 2.2 [Why This Is Wasteful](#22-why-this-is-wasteful)
   - 2.3 [The Impact on Accuracy](#23-the-impact-on-accuracy)

3. [What Is Dynamic Filtering?](#3-what-is-dynamic-filtering)
   - 3.1 [The Core Idea](#31-the-core-idea)
   - 3.2 [The Library Analogy](#32-the-library-analogy)
   - 3.3 [Without vs. With Dynamic Filtering](#33-without-vs-with-dynamic-filtering)

4. [How Dynamic Filtering Works Under the Hood](#4-how-dynamic-filtering-works-under-the-hood)
   - 4.1 [The Architecture](#41-the-architecture)
   - 4.2 [Step-by-Step Flow](#42-step-by-step-flow)
   - 4.3 [What the Filtering Code Does](#43-what-the-filtering-code-does)
   - 4.4 [The Automatic Nature](#44-the-automatic-nature)

5. [Benchmark Results](#5-benchmark-results)
   - 5.1 [BrowseComp](#51-browsecomp)
   - 5.2 [DeepsearchQA](#52-deepsearchqa)
   - 5.3 [Summary](#53-summary)

6. [The Opus Cost Paradox](#6-the-opus-cost-paradox)

7. [How to Enable Dynamic Filtering](#7-how-to-enable-dynamic-filtering)
   - 7.1 [API Request Format](#71-api-request-format)
   - 7.2 [The New Tool Types](#72-the-new-tool-types)
   - 7.3 [Complete Python Example](#73-complete-python-example)

8. [Dynamic Filtering vs. Regular Web Search](#8-dynamic-filtering-vs-regular-web-search)

9. [Relationship to Other Features](#9-relationship-to-other-features)

10. [Real-World Use Cases](#10-real-world-use-cases)

11. [Summary and Quick Reference](#11-summary-and-quick-reference)

12. [Further Reading](#12-further-reading)

---

## 1. Background: What You Need to Know First

This section starts from absolute zero. If you already know what LLMs, tokens, and tools are, you can skip ahead to Section 2. If any of these terms are unfamiliar, read on — understanding them will make the rest of the tutorial much clearer.

---

### 1.1 What Is a Large Language Model (LLM)?

**What it is:**

A Large Language Model is a type of artificial intelligence that has been trained on massive amounts of text — books, websites, articles, code, and more. Through this training, it learned patterns in language: which words tend to follow which other words, how sentences are structured, how ideas connect.

The result is a system that can read text and generate a useful, coherent continuation of that text. When you ask it a question, it generates an answer. When you give it a document, it can summarize it. When you give it a task, it can reason through it step by step.

**Why it matters:**

Unlike a simple search engine that looks up keywords, an LLM can understand meaning, follow multi-step instructions, and synthesize information from multiple sources into a single coherent response.

**How it works (simplified):**

```
+-----------------------------------------------------------+
|                   HOW AN LLM WORKS                        |
+-----------------------------------------------------------+
|                                                           |
|   You type:  "What is the capital of France?"             |
|                         |                                 |
|                         v                                 |
|   +-----------------------------------------------------+ |
|   |              TEXT PROCESSING ENGINE                 | |
|   |  (trained on billions of words of human writing)    | |
|   +-----------------------------------------------------+ |
|                         |                                 |
|                         v                                 |
|   System outputs: "The capital of France is Paris."       |
|                                                           |
|   Key insight: The LLM predicts what text would           |
|   naturally come next given all the input text.           |
|                                                           |
+-----------------------------------------------------------+
```

---

### 1.2 What Is Claude?

**What it is:**

Claude is Anthropic's family of AI assistants built on LLM technology. Anthropic is an AI safety company founded in 2021. Claude is designed to be helpful, harmless, and honest.

Claude comes in several versions, each with different capabilities and costs:

```
+-----------------------------------------------------------+
|                   CLAUDE MODEL FAMILY                     |
+-----------------------------------------------------------+
|                                                           |
|   Claude Haiku    ---- Fastest, cheapest, simpler tasks   |
|                                                           |
|   Claude Sonnet   ---- Balanced: speed + capability       |
|       (e.g., Sonnet 4.6)                                  |
|                                                           |
|   Claude Opus     ---- Most capable, slower, more costly  |
|       (e.g., Opus 4.6)                                    |
|                                                           |
|   Think of it like car models:                            |
|   Haiku = economy car   Sonnet = midrange   Opus = luxury |
|                                                           |
+-----------------------------------------------------------+
```

**Why it matters for this tutorial:**

Dynamic filtering was released alongside Claude Opus 4.6 and Sonnet 4.6 in February 2026, and the performance differences between these two models in filtering quality are central to understanding cost trade-offs.

---

### 1.3 What Is a Context Window?

**What it is:**

The context window is the AI model's working memory — the total amount of text it can hold in "mind" at one time while generating a response.

Everything that influences a response must fit inside the context window:
- Your question or instruction
- Any conversation history
- Any documents you provided
- Any search results the AI fetched
- The AI's own reasoning

When the context window fills up, older content gets "pushed out" and the model can no longer reference it.

**Why it matters:**

The context window is measured in tokens (see next section), and it is a finite, shared resource. Every piece of content that enters the context window competes for that space with every other piece.

```
+-----------------------------------------------------------+
|                   CONTEXT WINDOW ANALOGY                  |
+-----------------------------------------------------------+
|                                                           |
|   Think of the context window like a whiteboard           |
|   in a meeting room.                                      |
|                                                           |
|   +-----------------------------------------------+       |
|   |               THE WHITEBOARD                  |       |
|   |                                               |       |
|   |  [Your question]   [Background info]          |       |
|   |  [Search result 1] [Search result 2]          |       |
|   |  [Webpage HTML...] [More webpage HTML...]     |       |
|   |  [Claude's notes]  ...                        |       |
|   |                                               |       |
|   |  <<< When it fills up, old items get erased>>>|       |
|   +-----------------------------------------------+       |
|                                                           |
|   If the whiteboard is full of irrelevant content,        |
|   there's less room for what actually matters.            |
|                                                           |
+-----------------------------------------------------------+
```

**How it matters for web search:**

When Claude fetches a webpage during a search, the ENTIRE webpage gets written onto this whiteboard — including all the parts that have nothing to do with your question. This is the core problem that dynamic filtering solves.

---

### 1.4 What Are Tokens?

**What they are:**

Tokens are the basic units of text that an LLM processes. They are not exactly words — they are pieces of words, punctuation, spaces, and other characters that the model has learned to recognize as meaningful chunks.

**Rule of thumb:**
- 1 token ≈ 4 characters of English text
- 1 token ≈ 0.75 words
- 100 tokens ≈ 75 words ≈ a short paragraph

```
+-----------------------------------------------------------+
|                   WHAT ARE TOKENS?                        |
+-----------------------------------------------------------+
|                                                           |
|   The sentence "Hello, how are you today?" broken         |
|   into tokens:                                            |
|                                                           |
|   [Hello] [,] [ how] [ are] [ you] [ today] [?]          |
|                                                           |
|   = 7 tokens                                              |
|                                                           |
|   A short webpage might have 5,000 tokens.                |
|   A long HTML page might have 30,000+ tokens.             |
|                                                           |
|   Why tokens matter:                                      |
|   +--------------------------------------------------+    |
|   | Token usage affects TWO things:                  |    |
|   |                                                  |    |
|   | 1. COST: You pay for tokens (input + output)     |    |
|   |    - Input tokens = content fed TO the model     |    |
|   |    - Output tokens = content generated BY model  |    |
|   |                                                  |    |
|   | 2. QUALITY: More irrelevant tokens = more noise  |    |
|   |    = harder for model to find the signal         |    |
|   +--------------------------------------------------+    |
|                                                           |
+-----------------------------------------------------------+
```

---

### 1.5 What Is Web Search in AI?

**What it is:**

By default, an LLM's knowledge is frozen at whatever date its training data ended (its "knowledge cutoff"). It cannot look up current events, today's stock prices, or information published after training.

Web search gives the AI the ability to query a search engine (like a programmer calling Google's API) and retrieve current information from the internet. The AI can then incorporate that fresh information into its answer.

**Why it matters:**

Without web search, Claude cannot answer questions like:
- "What is Apple's stock price right now?"
- "What happened in the news today?"
- "What are the latest features of this software?"

With web search, Claude can find and use up-to-date information.

```
+-----------------------------------------------------------+
|               WEB SEARCH IN AI: OVERVIEW                  |
+-----------------------------------------------------------+
|                                                           |
|   WITHOUT web search:                                     |
|   User: "What's AAPL stock price today?"                  |
|   Claude: "I don't have real-time data. My training       |
|            cutoff is August 2025."                        |
|                                                           |
|   WITH web search:                                        |
|   User: "What's AAPL stock price today?"                  |
|   Claude: [searches web] [reads results] "As of today,   |
|            AAPL is trading at $XXX per share."            |
|                                                           |
|   The web search capability bridges the gap between       |
|   the model's training cutoff and the present day.        |
|                                                           |
+-----------------------------------------------------------+
```

---

### 1.6 What Is a Tool?

**What it is:**

In AI terminology, a "tool" is a function or capability that the AI can call to interact with the outside world. Think of tools as the AI's hands — without them, it can only read and write text. With them, it can take actions.

Common AI tools include:
- **Web search**: Query a search engine
- **Web fetch**: Retrieve the full content of a URL
- **Code execution**: Run computer code
- **Database queries**: Look up structured data
- **File operations**: Read or write files

**How tools work (simplified):**

```
+-----------------------------------------------------------+
|                   HOW TOOLS WORK                          |
+-----------------------------------------------------------+
|                                                           |
|   1. User sends a message to Claude via API               |
|      "Find AAPL's current P/E ratio"                      |
|                         |                                 |
|                         v                                 |
|   2. Claude decides to use a tool                         |
|      "I'll call the web_search tool"                      |
|                         |                                 |
|                         v                                 |
|   3. Tool call is made                                    |
|      web_search(query="AAPL P/E ratio site:finance")      |
|                         |                                 |
|                         v                                 |
|   4. Tool returns a result                                |
|      [search snippets, URLs, descriptions]                |
|                         |                                 |
|                         v                                 |
|   5. Result enters Claude's context window                |
|                         |                                 |
|                         v                                 |
|   6. Claude reads the result and generates an answer      |
|                                                           |
+-----------------------------------------------------------+
```

**Why it matters for this tutorial:**

Dynamic filtering changes step 4 and 5 — instead of raw tool results going directly into the context window, they are intercepted, processed, and filtered first.

---

### 1.7 What Is Code Execution / a Sandbox?

**What it is:**

Code execution means the AI can write and run computer code (typically Python), not just generate text about code.

A "sandbox" is the isolated environment where that code runs. Think of it as a quarantined computer that:
- Has no access to the internet on its own
- Cannot affect your machine or Claude's main infrastructure
- Can run Python code and return results
- Exists only for the duration of that task

**Why the sandbox matters:**

The sandbox allows code to be executed safely. If the code crashes, loops forever, or does something unexpected, it only affects the sandbox — not Claude, not your system, not anything else.

```
+-----------------------------------------------------------+
|               THE CODE EXECUTION SANDBOX                  |
+-----------------------------------------------------------+
|                                                           |
|   +------------------+       +-----------------------+   |
|   |    CLAUDE (AI)   |       |       SANDBOX         |   |
|   |                  | ----> | (isolated Python env) |   |
|   | "Here is code    |       |                       |   |
|   |  to run:"        | <---- | [code runs here]      |   |
|   |                  |       | [result returned]     |   |
|   +------------------+       +-----------------------+   |
|                                                           |
|   The sandbox is:                                         |
|   - Isolated from the outside world                       |
|   - Safe (crashes don't matter)                           |
|   - Ephemeral (exists only for this task)                 |
|   - Powerful (can run real Python code)                   |
|                                                           |
|   What the sandbox can do:                                |
|   - Parse HTML                                            |
|   - Filter text                                           |
|   - Calculate numbers                                     |
|   - Sort and organize data                                |
|   - Extract specific information                          |
|                                                           |
+-----------------------------------------------------------+
```

**Why it matters for dynamic filtering:**

The sandbox is where web search results get filtered. Raw HTML from websites goes INTO the sandbox. Clean, relevant text comes OUT of the sandbox. This keeps Claude's context window clean.

---

### 1.8 What Is Programmatic Tool Calling (PTC)?

**What it is:**

Programmatic Tool Calling (PTC) is a technique where Claude calls tools by writing and executing Python code, rather than making individual tool calls one at a time.

Normally, when Claude needs to use a tool, it makes a structured request like: "Call web_search with query X." The result comes back, Claude reads it, then decides to call the next tool, and so on. Each tool call = one round trip.

With PTC, Claude instead writes a Python script that calls multiple tools in sequence, processes the results, and returns only a final clean summary. The intermediate results never enter Claude's context.

**Why it matters:**

PTC is the underlying mechanism that makes dynamic filtering possible. Dynamic filtering is essentially PTC applied specifically to web search.

```
+-----------------------------------------------------------+
|              PTC vs. REGULAR TOOL CALLING                 |
+-----------------------------------------------------------+
|                                                           |
|   REGULAR TOOL CALLING:                                   |
|                                                           |
|   Claude --> [call tool A] --> result A --> context       |
|   Claude reads result A                                   |
|   Claude --> [call tool B] --> result B --> context       |
|   Claude reads results A + B                              |
|   Claude --> [call tool C] --> result C --> context       |
|   Claude reads results A + B + C                          |
|   Claude generates final answer                           |
|                                                           |
|   All intermediate results accumulate in context.         |
|                                                           |
|   --------------------------------------------------------|
|                                                           |
|   PROGRAMMATIC TOOL CALLING (PTC):                        |
|                                                           |
|   Claude --> writes Python code --> sandbox               |
|                                         |                 |
|                   +---------------------+                 |
|                   |  code calls tool A  |                 |
|                   |  code processes A   |                 |
|                   |  code calls tool B  |                 |
|                   |  code processes B   |                 |
|                   |  code calls tool C  |                 |
|                   |  code combines all  |                 |
|                   +---------------------+                 |
|                           |                               |
|   Sandbox --> [clean summary] --> context                 |
|   Claude reads ONLY the final clean summary               |
|   Claude generates final answer                           |
|                                                           |
|   Only ONE thing enters context: the clean summary.       |
|                                                           |
+-----------------------------------------------------------+
```

Now that we have all the foundational concepts in place, let's look at the specific problem that dynamic filtering solves.

---

## 2. The Web Search Problem

### 2.1 The Basic Web Search Flow

Let's walk through exactly what happens when an AI agent performs a web search under the old approach — without dynamic filtering.

Suppose a user asks: **"What is the P/E ratio of AAPL compared to GOOGL?"**

Here is the step-by-step flow:

```
+-------------------------------------------------------------------+
|                BASIC WEB SEARCH FLOW (OLD APPROACH)               |
+-------------------------------------------------------------------+
|                                                                   |
|   STEP 1: User sends query                                        |
|   +----------------------------------------------------------------|
|   | User: "What is the P/E ratio of AAPL vs GOOGL?"              |
|   +----------------------------------------------------------------|
|                              |                                    |
|                              v                                    |
|   STEP 2: Claude calls web_search tool                            |
|   +----------------------------------------------------------------|
|   | web_search("AAPL P/E ratio 2026")                            |
|   +----------------------------------------------------------------|
|                              |                                    |
|                              v                                    |
|   STEP 3: Search engine returns 10 result snippets               |
|   +----------------------------------------------------------------|
|   | Result 1: "Apple Inc. (AAPL) stock - Yahoo Finance..."       |
|   | Result 2: "AAPL P/E Ratio - Macrotrends..."                  |
|   | Result 3: "Apple stock analysis - Motley Fool..."             |
|   | ... (10 results total)                                        |
|   | ALL OF THIS ENTERS CONTEXT WINDOW                            |
|   +----------------------------------------------------------------|
|                              |                                    |
|                              v                                    |
|   STEP 4: Claude fetches full HTML from 3-5 pages               |
|   +----------------------------------------------------------------|
|   | web_fetch("https://finance.yahoo.com/quote/AAPL")            |
|   |   --> Returns 80,000 characters of HTML                      |
|   |   --> Includes: nav menu, ads, sidebar, cookie banners,      |
|   |                footer links, related articles, scripts,      |
|   |                CSS styles, AND (buried somewhere) the P/E    |
|   |   --> ALL enters context window                              |
|   |                                                              |
|   | web_fetch("https://www.macrotrends.net/stocks/charts/AAPL")  |
|   |   --> Another 60,000 characters of HTML                      |
|   |   --> ALL enters context window                              |
|   |                                                              |
|   | web_fetch("https://finance.yahoo.com/quote/GOOGL")           |
|   |   --> Another 80,000 characters of HTML                      |
|   |   --> ALL enters context window                              |
|   +----------------------------------------------------------------|
|                              |                                    |
|                              v                                    |
|   STEP 5: Claude reasons over everything in context              |
|   +----------------------------------------------------------------|
|   | Context now contains ~220,000 characters of mostly           |
|   | irrelevant content. Claude must find the P/E ratios          |
|   | buried inside all of this noise.                             |
|   +----------------------------------------------------------------|
|                              |                                    |
|                              v                                    |
|   STEP 6: Claude generates answer                                |
|                                                                   |
+-------------------------------------------------------------------+
```

That process works, but it is enormously wasteful. Let's look at exactly why.

---

### 2.2 Why This Is Wasteful

Let's put real numbers on the problem. When Claude fetches a webpage, here is what it typically receives:

```
+-------------------------------------------------------------------+
|              ANATOMY OF A TYPICAL WEBPAGE'S CONTENT              |
+-------------------------------------------------------------------+
|                                                                   |
|   Total HTML from one financial webpage: ~80,000 characters      |
|   ≈ 20,000 tokens                                                 |
|                                                                   |
|   What's actually in there:                                       |
|                                                                   |
|   +----------------------------------------------------------------|
|   |  NAVIGATION MENU          |  2,000 tokens   |   10%          |
|   |  (Home, Markets, News...) |                 |                |
|   +----------------------------------------------------------------|
|   |  HEADER & SITE BRANDING   |    500 tokens   |    2%          |
|   |  (Logo, taglines...)      |                 |                |
|   +----------------------------------------------------------------|
|   |  ADVERTISEMENTS           |  3,000 tokens   |   15%          |
|   |  (Banner ads, sponsored)  |                 |                |
|   +----------------------------------------------------------------|
|   |  SIDEBAR WIDGETS          |  2,500 tokens   |   12%          |
|   |  (Related stocks, trends) |                 |                |
|   +----------------------------------------------------------------|
|   |  COOKIE BANNERS / LEGAL   |    500 tokens   |    2%          |
|   +----------------------------------------------------------------|
|   |  JAVASCRIPT / SCRIPTS     |  4,000 tokens   |   20%          |
|   +----------------------------------------------------------------|
|   |  CSS STYLES               |  2,000 tokens   |   10%          |
|   +----------------------------------------------------------------|
|   |  FOOTER LINKS             |  1,500 tokens   |    7%          |
|   +----------------------------------------------------------------|
|   |  RELATED ARTICLES         |  1,500 tokens   |    7%          |
|   +----------------------------------------------------------------|
|   |  *** ACTUAL CONTENT ***   |  2,500 tokens   |   12%          |
|   |  (The P/E ratio we need)  |  <-- THIS IS   |                |
|   |                           |      ALL WE     |                |
|   |                           |      WANTED     |                |
|   +----------------------------------------------------------------|
|                                                                   |
|   RESULT: We needed 2,500 tokens of signal.                      |
|           We consumed 20,000 tokens total.                        |
|           That's 88% WASTE.                                       |
|                                                                   |
|   Fetching 3 pages: ~60,000 tokens consumed                      |
|   Actual useful content: ~7,500 tokens                           |
|   Waste: ~87.5%                                                   |
|                                                                   |
+-------------------------------------------------------------------+
```

This waste is not just a cost problem — it is a quality problem too.

```
+-------------------------------------------------------------------+
|              VISUAL: USEFUL CONTENT VS. TOTAL FETCHED            |
+-------------------------------------------------------------------+
|                                                                   |
|   One webpage fetch (20,000 tokens):                             |
|                                                                   |
|   [###################################################] NOISE    |
|   [###################################################] NOISE    |
|   [###################################################] NOISE    |
|   [###################################################] NOISE    |
|   [###################################################] NOISE    |
|   [###################################################] NOISE    |
|   [###################################################] NOISE    |
|   [###################################################] NOISE    |
|   [###################################################] NOISE    |
|   [##########################**CONTENT**############## ] 12%     |
|                                                                   |
|   Legend: # = irrelevant content   * = actual answer             |
|                                                                   |
|   The answer you need is buried in a sea of irrelevance.         |
|                                                                   |
+-------------------------------------------------------------------+
```

---

### 2.3 The Impact on Accuracy

Context pollution doesn't just waste money — it actively degrades the quality of Claude's responses. Here is why:

**The Signal-to-Noise Problem:**

When you fill Claude's context with mostly irrelevant content, you are asking it to find a needle in a haystack. The model's attention mechanism must spread across all tokens in the context. When most tokens are noise, attention is diluted.

```
+-------------------------------------------------------------------+
|              HOW CONTEXT POLLUTION HURTS ACCURACY                |
+-------------------------------------------------------------------+
|                                                                   |
|   CLEAN CONTEXT (after filtering):                               |
|                                                                   |
|   +--------------------------+                                    |
|   | User question            |  <-- Clear instructions           |
|   | Key facts from page 1    |  <-- Relevant data                |
|   | Key facts from page 2    |  <-- Relevant data                |
|   | Key facts from page 3    |  <-- Relevant data                |
|   +--------------------------+                                    |
|   Claude's attention: fully focused on relevant content          |
|   Result: HIGH ACCURACY                                           |
|                                                                   |
|   ----------------------------------------------------------------|
|                                                                   |
|   POLLUTED CONTEXT (no filtering):                               |
|                                                                   |
|   +--------------------------+                                    |
|   | User question            |  <-- Clear (but small)            |
|   | Nav menu from page 1     |  NOISE                            |
|   | Ads from page 1          |  NOISE                            |
|   | CSS from page 1          |  NOISE                            |
|   | Scripts from page 1      |  NOISE                            |
|   | Key fact from page 1     |  <-- Relevant (buried)            |
|   | Nav menu from page 2     |  NOISE                            |
|   | Ads from page 2          |  NOISE                            |
|   | CSS from page 2          |  NOISE                            |
|   | [context window filling] |  NOISE NOISE NOISE                |
|   | Key fact from page 2     |  <-- Relevant (buried even deeper)|
|   | [more noise...]          |  NOISE                            |
|   | [some content truncated] |  <-- May fall off the edge!       |
|   +--------------------------+                                    |
|   Claude's attention: spread thin across noise                   |
|   Result: LOWER ACCURACY                                          |
|                                                                   |
+-------------------------------------------------------------------+
```

**Three specific failure modes:**

1. **Missed information**: The relevant data is buried so deep in noise that the model's attention does not prioritize it correctly, and it generates an incomplete answer.

2. **Hallucination**: When the model cannot find a clear signal in noisy context, it may fill in gaps with plausible-sounding but incorrect information.

3. **Truncation**: If the context window fills up completely, some content gets cut off. The relevant paragraph you needed might be in the portion that was dropped.

---

## 3. What Is Dynamic Filtering?

### 3.1 The Core Idea

Dynamic filtering is a technique where Claude automatically writes and executes Python code to process web search results BEFORE they enter the context window.

Instead of:
- Fetch webpage → dump all HTML into context → reason over noise

It does:
- Fetch webpage → send to sandbox → run filtering code → extract only relevant parts → put clean data in context → reason over clean data

**Key word: DYNAMIC**

The filtering is "dynamic" because Claude writes new, custom filtering code for each search query. It is not a fixed template. Claude looks at what you asked, looks at what it got back, and writes code specifically designed to extract the parts that answer your question.

If you ask about P/E ratios, the code will extract financial metrics.
If you ask about a historical date, the code will extract dates and events.
If you ask for a person's biography, the code will extract biographical details.

The code is generated fresh each time, tailored to the specific query.

---

### 3.2 The Library Analogy

Imagine you asked a question that required research in a large library. There are two ways to answer you:

```
+-------------------------------------------------------------------+
|                      THE LIBRARY ANALOGY                         |
+-------------------------------------------------------------------+
|                                                                   |
|   METHOD 1: WITHOUT FILTERING (old approach)                     |
|                                                                   |
|   Librarian: "Let me get the relevant books for you."            |
|   [Goes to shelves, returns with 5 complete books]               |
|                                                                   |
|   You: [sits down and reads all 5 books cover to cover]          |
|   You: [most pages are irrelevant to your question]              |
|   You: [still searching for the answer 3 hours later]            |
|                                                                   |
|   ----------------------------------------------------------------|
|                                                                   |
|   METHOD 2: WITH DYNAMIC FILTERING                               |
|                                                                   |
|   Librarian: "Let me get the relevant books for you."            |
|   [Goes to shelves, returns with 5 complete books]               |
|                                                                   |
|   Research Assistant: [reads all 5 books]                        |
|   Research Assistant: [marks only the relevant paragraphs]       |
|   Research Assistant: [hands you a 2-page summary]               |
|                                                                   |
|   You: [reads the 2-page summary in 5 minutes]                   |
|   You: "Here is the answer to your question."                    |
|                                                                   |
|   The research assistant = the code execution sandbox            |
|   The 2-page summary = the filtered content that enters context  |
|                                                                   |
+-------------------------------------------------------------------+
```

The library does not change. The books do not change. But instead of making YOU read every book, a research assistant pre-processes them and hands you exactly what you need.

---

### 3.3 Without vs. With Dynamic Filtering

Here is the high-level comparison:

```
+-------------------------------------------------------------------+
|           WITHOUT FILTERING          |   WITH DYNAMIC FILTERING  |
+-------------------------------------------------------------------+
|                                      |                           |
|  User Query                          |  User Query               |
|       |                              |       |                   |
|       v                              |       v                   |
|  Claude calls web_search             |  Claude calls web_search  |
|       |                              |       |                   |
|       v                              |       v                   |
|  Raw search results                  |  Raw search results       |
|       |                              |       |                   |
|       v                              |  [go to SANDBOX]          |
|  +------------------+               |       |                   |
|  |  CONTEXT WINDOW  |               |       v                   |
|  |                  |               |  Claude writes Python code|
|  | [raw results]    |               |  to filter results        |
|  | [full HTML 1]    |               |       |                   |
|  | [full HTML 2]    |               |       v                   |
|  | [full HTML 3]    |               |  Code runs in sandbox     |
|  | lots of noise    |               |  - parse HTML             |
|  |                  |               |  - extract relevant parts |
|  +------------------+               |  - discard rest           |
|       |                              |       |                   |
|       v                              |       v                   |
|  Claude reasons over                 |  +------------------+    |
|  90% noise, 10% signal              |  |  CONTEXT WINDOW  |    |
|       |                              |  |                  |    |
|       v                              |  | [clean summary]  |    |
|  Answer (degraded quality)           |  | just the signal  |    |
|                                      |  |                  |    |
|                                      |  +------------------+    |
|                                      |       |                   |
|                                      |       v                   |
|                                      |  Claude reasons over      |
|                                      |  100% relevant content   |
|                                      |       |                   |
|                                      |       v                   |
|                                      |  Answer (higher quality) |
+-------------------------------------------------------------------+
```

---

## 4. How Dynamic Filtering Works Under the Hood

### 4.1 The Architecture

Dynamic filtering requires three components working together:

```
+-------------------------------------------------------------------+
|              DYNAMIC FILTERING ARCHITECTURE                       |
+-------------------------------------------------------------------+
|                                                                   |
|   +----------------+   +------------------+   +--------------+   |
|   |                |   |                  |   |              |   |
|   |   THE WEB      |   |   CODE EXECUTION |   |    CLAUDE    |   |
|   |                |   |    SANDBOX       |   |   (Context   |   |
|   | - Search APIs  |   |                  |   |    Window)   |   |
|   | - Web pages    |   | - Runs Python    |   |              |   |
|   | - Raw HTML     |   | - Parses HTML    |   | - Reasons    |   |
|   | - Full content |   | - Filters data   |   |   over clean |   |
|   |                |   | - Extracts key   |   |   content    |   |
|   |                |   |   information    |   | - Generates  |   |
|   |                |   | - Returns clean  |   |   answers    |   |
|   |                |   |   summaries      |   |              |   |
|   +-------+--------+   +--------+---------+   +------+-------+   |
|           |                     |                    |           |
|           |   Raw, noisy data   |   Clean, filtered  |           |
|           +-------------------> |   data             |           |
|                                 +-------------------->           |
|                                                                   |
|   FLOW: Web --> Sandbox --> Claude                                |
|         (raw)   (filtered)  (clean)                              |
|                                                                   |
|   The sandbox acts as a filter between the raw web               |
|   and Claude's precious context window.                          |
|                                                                   |
+-------------------------------------------------------------------+
```

The web search tool (`web_search_20260209`) and web fetch tool (`web_fetch_20260209`) are the new versions that know how to route content through the sandbox rather than directly into context.

---

### 4.2 Step-by-Step Flow

Let's walk through the complete flow in detail, using the same example: "Search for current prices of AAPL and GOOGL, then calculate which has a better P/E ratio."

```
+-------------------------------------------------------------------+
|          COMPLETE DYNAMIC FILTERING SEQUENCE DIAGRAM              |
+-------------------------------------------------------------------+
|                                                                   |
|   USER        CLAUDE (AI)      SANDBOX          WEB              |
|     |              |               |              |               |
|     |--- query --->|               |              |               |
|     |              |               |              |               |
|  "Find AAPL and    |               |              |               |
|   GOOGL P/E        |               |              |               |
|   ratios"          |               |              |               |
|                    |               |              |               |
|              [Claude decides       |              |               |
|               to use web          |              |               |
|               search]             |              |               |
|                    |               |              |               |
|                    |-- web_search("AAPL P/E") --->|               |
|                    |               |              |               |
|                    |               |<- 10 results-|               |
|                    |               |              |               |
|              [Results route to     |              |               |
|               sandbox, NOT        |              |               |
|               context]            |              |               |
|                    |               |              |               |
|                    |-- write code: |              |               |
|                    |   "parse these|              |               |
|                    |    results,   |              |               |
|                    |    find URLs" |              |               |
|                    |               |              |               |
|                    |--- run code ->|              |               |
|                    |               |-- fetch URL->|               |
|                    |               |              |               |
|                    |               |<- HTML page -|               |
|                    |               |              |               |
|                    |               |[parse HTML]  |               |
|                    |               |[find P/E]    |               |
|                    |               |[discard rest]|               |
|                    |               |              |               |
|                    |               |-- fetch URL->|  (GOOGL)      |
|                    |               |              |               |
|                    |               |<- HTML page -|               |
|                    |               |              |               |
|                    |               |[parse HTML]  |               |
|                    |               |[find P/E]    |               |
|                    |               |[discard rest]|               |
|                    |               |              |               |
|                    |               |[calculate    |               |
|                    |               | which is     |               |
|                    |               | better P/E]  |               |
|                    |               |              |               |
|                    |<-- clean summary              |               |
|                    |    "AAPL P/E: 28.5           |               |
|                    |     GOOGL P/E: 22.1          |               |
|                    |     GOOGL has better P/E"    |               |
|                    |               |              |               |
|              [Only this clean     |              |               |
|               summary enters      |              |               |
|               context window]     |              |               |
|                    |               |              |               |
|     |<-- answer ---|               |              |               |
|     |              |               |              |               |
|  "GOOGL has a      |               |              |               |
|   better P/E       |               |              |               |
|   ratio of 22.1    |               |              |               |
|   vs AAPL's 28.5"  |               |              |               |
|                                                                   |
+-------------------------------------------------------------------+
```

Notice what happened:
- The full HTML of multiple pages was fetched
- All the processing happened inside the sandbox
- Only a small, clean summary entered Claude's context window
- Claude's answer is based on clean, relevant data

---

### 4.3 What the Filtering Code Does

When Claude writes Python code to filter web search results, that code can do many things. Here are examples of what Claude might generate:

**Example 1: Extracting a specific data point from HTML**

```python
# Claude might write code like this to extract P/E ratio from Yahoo Finance HTML
from bs4 import BeautifulSoup

html_content = fetch_page("https://finance.yahoo.com/quote/AAPL")
soup = BeautifulSoup(html_content, 'html.parser')

# Find only the table rows containing financial metrics
financial_table = soup.find('table', {'class': 'W(100%)'})
pe_ratio = None

for row in financial_table.find_all('tr'):
    label = row.find('td', {'class': 'C($primaryColor)'})
    if label and 'P/E Ratio' in label.text:
        value = row.find('td', {'class': 'Ta(end)'})
        pe_ratio = value.text
        break

# Return ONLY the P/E ratio — not the entire page
return f"AAPL P/E Ratio: {pe_ratio}"
```

Instead of 20,000 tokens of HTML entering Claude's context, the sandbox runs this code and returns: `"AAPL P/E Ratio: 28.5"` — about 6 tokens.

**Example 2: Cross-referencing multiple sources**

```python
# Claude might write code that checks multiple sources and compares
results = []

for url in ["https://source1.com/aapl", "https://source2.com/aapl"]:
    html = fetch_page(url)
    soup = BeautifulSoup(html, 'html.parser')

    # Extract only paragraphs containing the relevant keyword
    relevant_paragraphs = [
        p.text for p in soup.find_all('p')
        if 'P/E ratio' in p.text or 'price-to-earnings' in p.text
    ]
    results.extend(relevant_paragraphs)

# Return a consolidated summary
return "\n".join(results[:5])  # Only the first 5 relevant paragraphs
```

**Example 3: Filtering search result snippets**

```python
# Claude might filter search results to find the most relevant URLs
search_results = [
    {"title": "...", "url": "...", "snippet": "..."},
    # ... 10 results total
]

# Score each result by relevance to the specific query
relevant_results = [
    r for r in search_results
    if any(keyword in r['snippet'].lower()
           for keyword in ['p/e ratio', 'price-to-earnings', 'pe ratio'])
]

# Only fetch and process the top 2 most relevant results
return relevant_results[:2]
```

These are illustrative examples of what the generated code might look like. The actual code Claude writes is tailored to each specific query and what it finds in the search results.

**Summary of what filtering code can accomplish:**

```
+-------------------------------------------------------------------+
|              WHAT THE FILTERING CODE CAN DO                      |
+-------------------------------------------------------------------+
|                                                                   |
|   PARSING                                                         |
|   - Convert raw HTML into structured text                        |
|   - Remove HTML tags, scripts, styles                            |
|   - Extract specific HTML elements by class or ID                |
|                                                                   |
|   FILTERING                                                       |
|   - Keep only paragraphs containing relevant keywords            |
|   - Discard navigation, headers, footers, ads                    |
|   - Remove duplicate content across pages                        |
|                                                                   |
|   EXTRACTION                                                      |
|   - Pull out specific data points (prices, dates, names)         |
|   - Identify and extract tables                                   |
|   - Find and isolate specific sections of a page                 |
|                                                                   |
|   AGGREGATION                                                     |
|   - Combine relevant information from multiple pages             |
|   - Cross-reference facts across sources                         |
|   - Consolidate redundant information                            |
|                                                                   |
|   COMPUTATION                                                     |
|   - Calculate derived values (ratios, averages, changes)         |
|   - Sort or rank results by relevance                            |
|   - Format data into clean, readable summaries                   |
|                                                                   |
+-------------------------------------------------------------------+
```

---

### 4.4 The Automatic Nature

One of the most important aspects of dynamic filtering is that you do not need to configure it. You do not write the filtering code. You do not tell Claude what to filter. You do not set up rules.

You simply use the new tool types and Claude does the rest.

```
+-------------------------------------------------------------------+
|              WHAT IS AUTOMATIC VS. WHAT YOU CONFIGURE            |
+-------------------------------------------------------------------+
|                                                                   |
|   YOU CONFIGURE (set once in your API request):                  |
|   +----------------------------------------------------------+   |
|   | - Which model to use (e.g., claude-opus-4-6)            |   |
|   | - Which tool types to include                           |   |
|   |     web_search_20260209                                 |   |
|   |     web_fetch_20260209                                  |   |
|   | - The beta header                                       |   |
|   |     anthropic-beta: code-execution-web-tools-2026-02-09 |   |
|   | - Your user's query (same as always)                    |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   CLAUDE HANDLES AUTOMATICALLY:                                  |
|   +----------------------------------------------------------+   |
|   | - Deciding when to filter vs. not filter                |   |
|   | - Writing custom Python filtering code for each query   |   |
|   | - Executing that code in the sandbox                    |   |
|   | - Determining which parts of results are relevant       |   |
|   | - Deciding how many sources to consult                  |   |
|   | - Cross-referencing and aggregating information         |   |
|   | - Returning only clean, relevant content to context     |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   CONTRAST WITH REGULAR PTC:                                     |
|   Regular PTC requires you to configure allowed_callers and      |
|   routing rules. Dynamic filtering requires NO extra config.     |
|   The new tool types handle routing automatically.               |
|                                                                   |
+-------------------------------------------------------------------+
```

---

## 5. Benchmark Results

Benchmarks are standardized tests used to measure how well an AI system performs on specific types of tasks. They let us compare performance before and after a change, and between different models.

Anthropic measured dynamic filtering's impact using two benchmarks: BrowseComp and DeepsearchQA.

---

### 5.1 BrowseComp

**What it tests:**

BrowseComp tests the ability to find specific, hard-to-find pieces of information scattered across many websites. Think of questions like:
- "What was the exact date of the third time this legislation was amended?"
- "Which company first held the patent for this specific technology?"
- "What was the exact wording of this announcement in 2019?"

These are questions where:
- The answer exists somewhere on the internet
- It requires looking at many different pages
- It requires finding a specific needle in a very large haystack
- Getting close is not good enough — accuracy means the exact correct answer

**Why this benchmark is relevant:**

BrowseComp is a perfect stress test for dynamic filtering because it requires efficient, deep searching across many sources. Without filtering, the context fills up with noise before the model can look at enough sources. With filtering, each source consumes far less context, allowing broader and more thorough searching.

**Results:**

```
+-------------------------------------------------------------------+
|                    BROWSECOMP RESULTS                             |
|              (Higher % = better accuracy)                        |
+-------------------------------------------------------------------+
|                                                                   |
|   MODEL            WITHOUT FILTERING    WITH FILTERING    GAIN   |
|   ----------------------------------------------------------------|
|   Sonnet 4.6            33.3%               46.6%        +13.3%  |
|   Opus 4.6              45.3%               61.6%        +16.3%  |
|                                                                   |
|   Visual comparison:                                             |
|                                                                   |
|   Sonnet 4.6 (before):  [###############################       ] |
|   Sonnet 4.6 (after):   [############################################] |
|                                          ^                        |
|                                       +13.3% more answers correct|
|                                                                   |
|   Opus 4.6 (before):    [###########################################] |
|   Opus 4.6 (after):     [##################################################] |
|                                             ^                     |
|                                          +16.3% more correct     |
|                                                                   |
+-------------------------------------------------------------------+
```

**What this means in practice:**

If you built an AI research assistant that needed to find specific facts across many websites, and 10,000 queries were run per day:
- Without filtering: ~3,330 correct answers per day (Sonnet 4.6)
- With filtering: ~4,660 correct answers per day

That is 1,330 additional correct answers per day from the same model, just by enabling dynamic filtering.

---

### 5.2 DeepsearchQA

**What it tests:**

DeepsearchQA tests systematic multi-step research. Instead of finding one specific fact, the model must:
1. Identify what information is needed
2. Search across multiple sources
3. Synthesize findings into a comprehensive answer
4. Get both precision (only including what's true) and recall (finding all relevant information) right

It uses an **F1 score**, which is a standard metric in information retrieval. F1 is the harmonic mean of precision and recall:

```
+-------------------------------------------------------------------+
|                    WHAT IS AN F1 SCORE?                          |
+-------------------------------------------------------------------+
|                                                                   |
|   PRECISION: Of the answers you gave, how many were correct?     |
|   RECALL: Of all the correct answers that exist, how many        |
|            did you find?                                          |
|                                                                   |
|   Example:                                                        |
|   Question: "Name all US presidents from Ohio."                  |
|   Correct answers: Grant, Hayes, Garfield, Harrison, McKinley,   |
|                    Harding                                        |
|                                                                   |
|   Model answers: Grant, Hayes, Garfield, Lincoln, McKinley       |
|                                                                   |
|   Precision = 4 correct / 5 given = 80%  (Lincoln was wrong)    |
|   Recall    = 4 correct / 6 total = 67%  (Harrison, Harding)    |
|                                                                   |
|   F1 = 2 * (Precision * Recall) / (Precision + Recall)          |
|      = 2 * (0.80 * 0.67) / (0.80 + 0.67)                        |
|      = 2 * 0.536 / 1.47                                          |
|      = 0.73 = 73%                                                |
|                                                                   |
|   F1 penalizes BOTH wrong answers AND missed answers.            |
|   You need to be precise AND thorough to score well.            |
|                                                                   |
+-------------------------------------------------------------------+
```

**Results:**

```
+-------------------------------------------------------------------+
|                    DEEPSEARCHQA RESULTS (F1 SCORE)               |
|              (Higher % = better F1 score)                        |
+-------------------------------------------------------------------+
|                                                                   |
|   MODEL            WITHOUT FILTERING    WITH FILTERING    GAIN   |
|   ----------------------------------------------------------------|
|   Sonnet 4.6            52.6%               59.4%        +6.8%   |
|   Opus 4.6              69.8%               77.3%        +7.5%   |
|                                                                   |
|   Visual comparison:                                             |
|                                                                   |
|   Sonnet 4.6 (before):  [#####################################################] |
|   Sonnet 4.6 (after):   [##########################################################] |
|                                                 ^                 |
|                                              +6.8 points F1      |
|                                                                   |
|   Opus 4.6 (before):    [####################################################################] |
|   Opus 4.6 (after):     [##########################################################################] |
|                                                      ^           |
|                                                   +7.5 points F1 |
|                                                                   |
+-------------------------------------------------------------------+
```

**What this means in practice:**

DeepsearchQA is more representative of real research tasks. A +7.5 point improvement in F1 score means the model is simultaneously finding more correct answers AND including fewer wrong ones. This is a meaningful improvement for tasks like:
- Competitive research reports
- Due diligence
- Academic literature synthesis
- Multi-source fact-checking

---

### 5.3 Summary

```
+-------------------------------------------------------------------+
|              COMBINED BENCHMARK SUMMARY                          |
+-------------------------------------------------------------------+
|                                                                   |
|                    ACCURACY IMPROVEMENTS                         |
|   +----------------------------------------------------------+   |
|   |  BrowseComp                                             |   |
|   |  Sonnet 4.6:  +13.3 percentage points                  |   |
|   |  Opus 4.6:    +16.3 percentage points                  |   |
|   |                                                         |   |
|   |  DeepsearchQA                                           |   |
|   |  Sonnet 4.6:  +6.8 F1 points                           |   |
|   |  Opus 4.6:    +7.5 F1 points                           |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   ACROSS BOTH BENCHMARKS, BOTH MODELS:                          |
|   Average accuracy improvement: ~11%                             |
|                                                                   |
|                    TOKEN EFFICIENCY                              |
|   +----------------------------------------------------------+   |
|   |  Average reduction in input tokens: ~24%               |   |
|   |                                                         |   |
|   |  Input tokens BEFORE filtering:  [################]    |   |
|   |  Input tokens AFTER  filtering:  [############    ]    |   |
|   |                                   ^           ^         |   |
|   |                                   |           24% less  |   |
|   |                                   same start           |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   SUMMARY: Better answers, using less of the context window.    |
|                                                                   |
+-------------------------------------------------------------------+
```

---

## 6. The Opus Cost Paradox

Here is something counterintuitive that requires careful understanding.

You might expect dynamic filtering to reduce costs across the board: fewer input tokens consumed = lower cost. And for Sonnet 4.6, that is exactly what happens. But for Opus 4.6, the cost picture is more complicated.

**The paradox:**

Opus 4.6 achieves the best accuracy improvements, but at the same time, it may INCREASE total cost on some tasks.

**Why?**

```
+-------------------------------------------------------------------+
|              THE OPUS COST PARADOX EXPLAINED                     |
+-------------------------------------------------------------------+
|                                                                   |
|   COST = (Input tokens x input price) + (Output tokens x output price) |
|                                                                   |
|   With dynamic filtering:                                         |
|                                                                   |
|   INPUT TOKENS:  [------- DECREASE -------]                      |
|   Less raw HTML enters context window.                           |
|   This saves money on input.                                     |
|                                                                   |
|   OUTPUT TOKENS: [--- INCREASE ---]                              |
|   Claude writes more sophisticated Python code.                  |
|   That code is output tokens.                                    |
|   Opus writes MORE complex code than Sonnet.                     |
|   This costs more on output.                                     |
|                                                                   |
|   +----------------------------------------------------------+   |
|   |              SONNET 4.6 COST BALANCE                    |   |
|   |                                                         |   |
|   |   Input savings:    [$$$$$$$$$$$$$$$]  (large)         |   |
|   |   Output increase:  [$$$          ]  (small)           |   |
|   |                     ---------------                    |   |
|   |   Net result:       Cost DECREASES                     |   |
|   |                                                         |   |
|   |   Sonnet writes simpler filtering code.                 |   |
|   |   Input savings outweigh output costs.                  |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   +----------------------------------------------------------+   |
|   |              OPUS 4.6 COST BALANCE                      |   |
|   |                                                         |   |
|   |   Input savings:    [$$$$$$$$$$$$$$$]  (large)         |   |
|   |   Output increase:  [$$$$$$$$$$$$$$$$$] (even larger)  |   |
|   |                     ---------------                    |   |
|   |   Net result:       Cost may INCREASE                  |   |
|   |                                                         |   |
|   |   Opus writes highly sophisticated filtering code.      |   |
|   |   Multi-step parsing, cross-referencing, aggregation.  |   |
|   |   This output token cost can exceed the input savings. |   |
|   +----------------------------------------------------------+   |
|                                                                   |
+-------------------------------------------------------------------+
```

**Why does Opus write more complex code?**

Opus 4.6 is a more capable model. When given the freedom to write code to filter results, it writes more sophisticated code that:
- Checks more sources
- Does more thorough cross-referencing
- Handles more edge cases
- Produces more accurate results

This sophistication is WHY Opus achieves the highest accuracy gains. But sophistication has a cost: more lines of code = more output tokens.

**What this means for you:**

```
+-------------------------------------------------------------------+
|              COST DECISION FRAMEWORK                             |
+-------------------------------------------------------------------+
|                                                                   |
|   If your PRIMARY goal is:                                        |
|                                                                   |
|   MINIMIZE COST                                                   |
|   --> Use Sonnet 4.6 with dynamic filtering                       |
|   --> Lower cost + significant accuracy improvement               |
|                                                                   |
|   MAXIMIZE ACCURACY                                               |
|   --> Use Opus 4.6 with dynamic filtering                         |
|   --> Higher cost, but highest accuracy                           |
|                                                                   |
|   BALANCE COST AND ACCURACY                                       |
|   --> Test both on your specific queries                          |
|   --> Calculate price-weighted tokens for YOUR use case           |
|                                                                   |
|   IMPORTANT: Anthropic recommends evaluating against your         |
|   OWN representative queries because cost impact depends         |
|   heavily on the type of queries you are running.                |
|                                                                   |
+-------------------------------------------------------------------+
```

**Real-world validation:**

Quora's Poe platform tested Opus 4.6 with dynamic filtering and found it achieved the highest accuracy, worth the additional cost for their use case. Their assessment:

> "The model behaves like an actual researcher, writing Python to parse, filter, and cross-reference results rather than reasoning over raw HTML in context."

This captures the key insight: Opus with dynamic filtering behaves like a skilled human researcher rather than a system that dumps raw data into memory and hopes to find the answer.

---

## 7. How to Enable Dynamic Filtering

### 7.1 API Request Format

Enabling dynamic filtering requires:
1. Using a supported model (Opus 4.6 or Sonnet 4.6)
2. Including the beta header
3. Using the new tool type identifiers

Here is the complete API request structure:

```json
{
  "model": "claude-opus-4-6",
  "max_tokens": 4096,
  "tools": [
    {
      "type": "web_search_20260209",
      "name": "web_search"
    },
    {
      "type": "web_fetch_20260209",
      "name": "web_fetch"
    }
  ],
  "messages": [
    {
      "role": "user",
      "content": "Search for the current prices of AAPL and GOOGL, then calculate which has a better P/E ratio."
    }
  ]
}
```

This request must be sent with a special HTTP header:

```
anthropic-beta: code-execution-web-tools-2026-02-09
```

Let's break down each component:

```
+-------------------------------------------------------------------+
|              API REQUEST COMPONENT BREAKDOWN                     |
+-------------------------------------------------------------------+
|                                                                   |
|   HEADER:                                                         |
|   anthropic-beta: code-execution-web-tools-2026-02-09            |
|                                                                   |
|   This tells the Anthropic API to activate the beta feature      |
|   that enables code execution integration with web tools.        |
|   Without this header, the new tool types will not work.         |
|                                                                   |
|   ----------------------------------------------------------------|
|                                                                   |
|   "model": "claude-opus-4-6"                                     |
|                                                                   |
|   Specifies which Claude model to use. Opus 4.6 gives the        |
|   highest accuracy. Sonnet 4.6 gives lower cost.                 |
|   Both support dynamic filtering.                                 |
|                                                                   |
|   ----------------------------------------------------------------|
|                                                                   |
|   "max_tokens": 4096                                             |
|                                                                   |
|   The maximum number of tokens Claude can generate in its        |
|   response. 4096 is sufficient for most research queries.        |
|   Increase this for very long research tasks.                    |
|                                                                   |
|   ----------------------------------------------------------------|
|                                                                   |
|   "tools": [...]                                                  |
|                                                                   |
|   The list of tools Claude can use. For dynamic filtering,       |
|   you need BOTH:                                                  |
|   - web_search_20260209: performs web searches                   |
|   - web_fetch_20260209: fetches specific URLs                    |
|                                                                   |
|   The "20260209" in the tool type names is the version date.     |
|   These specific versions automatically integrate with the       |
|   code execution sandbox for filtering.                          |
|                                                                   |
|   ----------------------------------------------------------------|
|                                                                   |
|   "messages": [...]                                              |
|                                                                   |
|   Your user's query. This is identical to any other Claude       |
|   API call. No special formatting required.                      |
|                                                                   |
+-------------------------------------------------------------------+
```

---

### 7.2 The New Tool Types

The key to enabling dynamic filtering is using the new versioned tool types:

```
+-------------------------------------------------------------------+
|              OLD vs. NEW TOOL TYPES                              |
+-------------------------------------------------------------------+
|                                                                   |
|   OLD (basic web search, no filtering):                          |
|   {                                                               |
|     "type": "web_search",    <-- unversioned                     |
|     "name": "web_search"                                         |
|   }                                                               |
|                                                                   |
|   NEW (with dynamic filtering):                                  |
|   {                                                               |
|     "type": "web_search_20260209",    <-- versioned 2026-02-09   |
|     "name": "web_search"                                         |
|   }                                                               |
|                                                                   |
|   OLD (basic web fetch, no filtering):                           |
|   {                                                               |
|     "type": "web_fetch",    <-- unversioned                      |
|     "name": "web_fetch"                                          |
|   }                                                               |
|                                                                   |
|   NEW (with dynamic filtering):                                  |
|   {                                                               |
|     "type": "web_fetch_20260209",    <-- versioned 2026-02-09    |
|     "name": "web_fetch"                                          |
|   }                                                               |
|                                                                   |
|   The date "20260209" means February 9, 2026.                   |
|   This is when this version of the tools was released.           |
|   Versioned tool names allow Anthropic to release                |
|   improvements without breaking existing integrations.           |
|                                                                   |
+-------------------------------------------------------------------+
```

**What changes when you use the new tools:**

- Results from `web_search_20260209` are automatically routed through the sandbox
- Results from `web_fetch_20260209` are processed in the sandbox before entering context
- Claude receives a prompt from the infrastructure to write filtering code
- No other changes to your application logic are required

---

### 7.3 Complete Python Example

Here is a complete working example using the Anthropic Python SDK. This is production-ready code that you can adapt for your own projects.

```python
import anthropic

# Initialize the Anthropic client
# The API key is read from the ANTHROPIC_API_KEY environment variable
client = anthropic.Anthropic()

def search_with_dynamic_filtering(query: str, model: str = "claude-opus-4-6") -> str:
    """
    Perform a web search using Claude with dynamic filtering enabled.

    Args:
        query: The research question or search query
        model: The Claude model to use (opus-4-6 for accuracy, sonnet-4-6 for cost)

    Returns:
        Claude's final answer after filtered web research
    """

    # Make the API call with dynamic filtering enabled
    response = client.messages.create(
        model=model,
        max_tokens=4096,

        # The beta header activates code-execution-integrated web tools
        extra_headers={
            "anthropic-beta": "code-execution-web-tools-2026-02-09"
        },

        # Define the tools available to Claude
        tools=[
            {
                # New versioned web search tool (enables dynamic filtering)
                "type": "web_search_20260209",
                "name": "web_search"
            },
            {
                # New versioned web fetch tool (enables dynamic filtering)
                "type": "web_fetch_20260209",
                "name": "web_fetch"
            }
        ],

        # The user's query — no special formatting needed
        messages=[
            {
                "role": "user",
                "content": query
            }
        ]
    )

    # Extract the text response from Claude
    for block in response.content:
        if block.type == "text":
            return block.text

    return "No text response found."


# Example usage
if __name__ == "__main__":

    # Example 1: Financial comparison (the demo query from the blog post)
    print("Example 1: Financial Comparison")
    print("-" * 50)
    result = search_with_dynamic_filtering(
        "Search for the current prices of AAPL and GOOGL, "
        "then calculate which has a better P/E ratio."
    )
    print(result)
    print()

    # Example 2: Technical research
    print("Example 2: Technical Research")
    print("-" * 50)
    result = search_with_dynamic_filtering(
        "Find the three most recent security vulnerabilities "
        "disclosed in the Linux kernel and summarize their severity.",
        model="claude-sonnet-4-6"  # Use Sonnet for lower cost
    )
    print(result)
    print()

    # Example 3: Multi-source fact checking
    print("Example 3: Multi-Source Fact Checking")
    print("-" * 50)
    result = search_with_dynamic_filtering(
        "Verify the following claim from multiple sources: "
        "'Electric vehicles now account for more than 20% of "
        "new car sales globally.' Cite your sources."
    )
    print(result)
```

**Key implementation notes:**

```
+-------------------------------------------------------------------+
|              IMPLEMENTATION NOTES                                |
+-------------------------------------------------------------------+
|                                                                   |
|   1. BETA HEADER PLACEMENT                                       |
|      Use extra_headers parameter in the Python SDK.              |
|      If using HTTP directly, add it as a request header.         |
|                                                                   |
|   2. BOTH TOOLS ARE RECOMMENDED                                  |
|      Include BOTH web_search_20260209 AND web_fetch_20260209.    |
|      web_search finds relevant URLs.                             |
|      web_fetch retrieves and filters the full content.           |
|      Together they form the complete filtering pipeline.         |
|                                                                   |
|   3. MAX_TOKENS CONSIDERATION                                    |
|      With Opus 4.6, the model writes more code (output tokens).  |
|      Consider setting max_tokens higher for Opus (8192+)        |
|      to ensure it has room to write thorough filtering code      |
|      AND provide a complete final answer.                        |
|                                                                   |
|   4. QUERY FORMULATION                                           |
|      Be specific about what you need.                            |
|      "Find current AAPL P/E ratio and compare to GOOGL" works   |
|      better than "stock information".                            |
|      The more specific your query, the more targeted the         |
|      filtering code Claude generates.                            |
|                                                                   |
|   5. NO SPECIAL RESPONSE PARSING                                 |
|      The response format is identical to regular Claude calls.  |
|      Parse it the same way you always do.                        |
|                                                                   |
+-------------------------------------------------------------------+
```

---

## 8. Dynamic Filtering vs. Regular Web Search

Here is a detailed side-by-side comparison to help you understand the differences and choose the right approach.

```
+-------------------------------------------------------------------+
|         DYNAMIC FILTERING vs. REGULAR WEB SEARCH                 |
+-------------------------------------------------------------------+
|                                                                   |
|   CHARACTERISTIC      REGULAR SEARCH    DYNAMIC FILTERING        |
|   ----------------------------------------------------------------|
|   Tool type           web_search         web_search_20260209      |
|                       web_fetch          web_fetch_20260209       |
|   ----------------------------------------------------------------|
|   Beta header         Not needed         Required                 |
|   ----------------------------------------------------------------|
|   Raw HTML enters     Yes                No                       |
|   context window?                        (goes to sandbox first)  |
|   ----------------------------------------------------------------|
|   Filtering code      None               Auto-generated per query |
|   ----------------------------------------------------------------|
|   Input tokens        High               ~24% lower on average    |
|   (cost)                                                          |
|   ----------------------------------------------------------------|
|   Output tokens       Normal             Higher (code generation) |
|   (cost)                                                          |
|   ----------------------------------------------------------------|
|   Total cost          Baseline           Lower for Sonnet         |
|                                          Potentially higher Opus  |
|   ----------------------------------------------------------------|
|   Accuracy            Baseline           ~11% higher on average   |
|   ----------------------------------------------------------------|
|   Setup complexity    Simple             Simple                   |
|                       (no header)        (one extra header)       |
|   ----------------------------------------------------------------|
|   Works with all      Yes                No (requires supported   |
|   models?                                models: Opus 4.6,       |
|                                          Sonnet 4.6)              |
|   ----------------------------------------------------------------|
|   Best for            Simple, quick      Deep research,           |
|                       lookups where      multi-source tasks,      |
|                       context usage      tasks where accuracy     |
|                       is not critical    is paramount             |
|                                                                   |
+-------------------------------------------------------------------+
```

**Flow comparison:**

```
+-------------------------------------------------------------------+
|                    FLOW COMPARISON DIAGRAM                       |
+-------------------------------------------------------------------+
|                                                                   |
|   REGULAR WEB SEARCH FLOW:                                       |
|                                                                   |
|   User Query                                                      |
|       |                                                           |
|       v                                                           |
|   [web_search] -----> Raw results -----> [CONTEXT WINDOW]        |
|                                               |                   |
|   [web_fetch]  -----> Full HTML  -----> [CONTEXT WINDOW]        |
|                                               |                   |
|   [web_fetch]  -----> Full HTML  -----> [CONTEXT WINDOW]        |
|                                               |                   |
|                                          Claude reasons           |
|                                          over everything          |
|                                               |                   |
|                                           Answer                  |
|                                                                   |
|   ----------------------------------------------------------------|
|                                                                   |
|   DYNAMIC FILTERING FLOW:                                        |
|                                                                   |
|   User Query                                                      |
|       |                                                           |
|       v                                                           |
|   [web_search_20260209] --> Raw results --> [SANDBOX]            |
|                                               |                   |
|                             [Claude writes filtering code]       |
|                                               |                   |
|   [web_fetch_20260209]  --> Full HTML ------> [SANDBOX]          |
|                                               |                   |
|                                        [code parses HTML]        |
|                                        [code extracts signal]    |
|                                        [code discards noise]     |
|                                               |                   |
|                                          Clean summary            |
|                                               |                   |
|                                       [CONTEXT WINDOW]           |
|                                               |                   |
|                                          Claude reasons           |
|                                          over clean data          |
|                                               |                   |
|                                           Answer                  |
|                                                                   |
+-------------------------------------------------------------------+
```

**When to choose each:**

```
+-------------------------------------------------------------------+
|              DECISION GUIDE: WHICH APPROACH TO USE               |
+-------------------------------------------------------------------+
|                                                                   |
|   USE REGULAR WEB SEARCH when:                                   |
|   - You have a very simple lookup (one specific fact)            |
|   - Budget is extremely tight and accuracy is less critical      |
|   - You are using older Claude models that don't support          |
|     dynamic filtering                                            |
|   - The query requires only one or two pages to answer           |
|                                                                   |
|   USE DYNAMIC FILTERING when:                                    |
|   - Accuracy is important                                        |
|   - The query requires researching multiple sources              |
|   - You are dealing with complex, multi-part questions           |
|   - You want to minimize noise in the model's context            |
|   - You are using Sonnet 4.6 (cost decreases too)               |
|   - You are building a production-grade research assistant       |
|   - The stakes of an incorrect answer are significant            |
|                                                                   |
|   IN MOST CASES:                                                 |
|   Dynamic filtering is the better default choice.                |
|   The setup is trivially simple (one extra header),              |
|   and the accuracy gains are substantial.                        |
|                                                                   |
+-------------------------------------------------------------------+
```

---

## 9. Relationship to Other Features

Dynamic filtering does not exist in isolation. It is part of a broader ecosystem of features released by Anthropic. Understanding where it fits helps you build more powerful applications.

```
+-------------------------------------------------------------------+
|              THE BROADER FEATURE ECOSYSTEM (GA: Feb 2026)        |
+-------------------------------------------------------------------+
|                                                                   |
|   +-------------------------------------------------------------+ |
|   |               CODE EXECUTION (SANDBOX)                     | |
|   |                                                             | |
|   |  The foundational infrastructure. An isolated Python        | |
|   |  environment where Claude can write and run code safely.   | |
|   |  All other features below depend on this.                  | |
|   +---------------------+---------------------------------------+ |
|                         |                                         |
|          +--------------+------------------+                      |
|          |              |                  |                      |
|          v              v                  v                      |
|   +------------+  +----------+  +--------------------+           |
|   | PROGRAMMA- |  | DYNAMIC  |  | TOOL SEARCH &      |           |
|   | TIC TOOL   |  | FILTER-  |  | TOOL USE EXAMPLES  |           |
|   | CALLING    |  | ING      |  |                    |           |
|   |            |  |          |  | Finding and using  |           |
|   | Claude     |  | PTC      |  | the right tools    |           |
|   | calls      |  | applied  |  | from a large       |           |
|   | tools via  |  | to web   |  | catalog            |           |
|   | code       |  | search   |  |                    |           |
|   +------------+  +----------+  +--------------------+           |
|                                                                   |
|   +-------------------------------------------------------------+ |
|   |                       MEMORY                               | |
|   |                                                             | |
|   |  Persistent storage across conversations. Claude can        | |
|   |  remember information from past sessions.                   | |
|   +-------------------------------------------------------------+ |
|                                                                   |
|   RELATIONSHIP:                                                   |
|   Dynamic filtering = Code Execution + Web Tools                 |
|   It uses the same sandbox, the same Python execution,           |
|   and the same "process-before-context" philosophy as PTC.      |
|                                                                   |
+-------------------------------------------------------------------+
```

**Dynamic filtering IS Programmatic Tool Calling:**

The key insight is that dynamic filtering is not a completely separate technology — it is PTC applied to web search. When you enable dynamic filtering:

1. Claude writes Python code (same as PTC)
2. That code calls the web search/fetch tools (same sandbox infrastructure)
3. Results stay in the sandbox until explicitly returned (same routing mechanism)
4. Only the final clean output enters context (same PTC principle)

The difference is that with regular PTC, YOU configure the routing rules. With dynamic filtering, the routing is automatic — built into the new tool type identifiers.

```
+-------------------------------------------------------------------+
|              PTC vs. DYNAMIC FILTERING: RELATIONSHIP             |
+-------------------------------------------------------------------+
|                                                                   |
|   PROGRAMMATIC TOOL CALLING (general):                           |
|   - You choose which tools run via code                          |
|   - You configure allowed_callers and routing                    |
|   - You design the data flow                                     |
|   - Great for custom tool orchestration workflows                |
|                                                                   |
|   DYNAMIC FILTERING (PTC for web search):                        |
|   - Claude automatically routes web results through sandbox      |
|   - No manual routing configuration needed                       |
|   - Just use new tool type identifiers                           |
|   - Great for web research tasks out of the box                  |
|                                                                   |
|   Think of it this way:                                          |
|   PTC is the FRAMEWORK                                           |
|   Dynamic filtering is a pre-built PATTERN within that framework |
|                                                                   |
+-------------------------------------------------------------------+
```

---

## 10. Real-World Use Cases

Dynamic filtering is particularly valuable in scenarios where:
- Multiple web sources need to be consulted
- Accuracy matters more than minimum cost
- The information sought is specific and may be buried in noisy pages

Here are concrete use cases:

---

### Use Case 1: Technical Documentation Research

**Scenario:** A developer needs to find the correct API parameters for a specific library version they are using.

**The challenge without filtering:**
- Search for "library_name API version 3.2 parameters"
- Get back documentation pages with full HTML
- Full pages include navigation trees, version switchers, search bars, advertisements, community links, footer
- The specific parameter table is one small section

**How dynamic filtering helps:**
- The code extracts only the API reference tables
- Navigation and footers are discarded
- Multiple docs pages can be checked without filling the context
- Claude gets a clean summary of the exact parameters needed

**Result:** More accurate answers about specific API behavior, ability to check multiple versions simultaneously.

---

### Use Case 2: Financial Data Analysis

**Scenario:** A financial analyst wants to compare multiple companies' earnings metrics across several sources to verify consistency.

**The challenge without filtering:**
- Each financial page has market tickers, ads, related stocks, news sidebars
- Earnings data is one table among many
- Three companies × three sources = nine full HTML pages

**How dynamic filtering helps:**
- The filtering code extracts only the earnings data tables
- Cross-references values across sources to flag discrepancies
- Performs calculations (e.g., year-over-year growth) in the sandbox
- Delivers a clean comparison table to context

**Result:** More thorough analysis, ability to compare more companies, faster research with higher confidence.

```
+-------------------------------------------------------------------+
|   FINANCIAL ANALYSIS: TOKEN SAVINGS EXAMPLE                      |
+-------------------------------------------------------------------+
|                                                                   |
|   Without filtering:                                             |
|   9 pages × 20,000 tokens each = 180,000 input tokens           |
|   Relevant content: ~9,000 tokens (5%)                           |
|                                                                   |
|   With filtering:                                                |
|   Clean summaries from 9 pages = ~9,000 input tokens            |
|   All content is relevant (100%)                                 |
|                                                                   |
|   Input token reduction: ~95% for this type of query            |
|                                                                   |
+-------------------------------------------------------------------+
```

---

### Use Case 3: Citation Verification

**Scenario:** A researcher needs to verify that a cited statistic appears in the original source and is quoted accurately.

**The challenge without filtering:**
- Academic and news pages are long
- The specific quoted statistic may appear once in a long article
- Reading full articles for 10 citations uses enormous context

**How dynamic filtering helps:**
- Code searches for the specific string or close variants within the fetched page
- Returns only the paragraph containing the statistic plus surrounding context
- Can check 10 citations in the time it would take to read 2-3 articles without filtering

**Result:** Verification at scale that would be impractical without filtering.

---

### Use Case 4: Multi-Source Fact-Checking

**Scenario:** A journalist needs to verify a claim by checking it against five different authoritative sources.

**The challenge without filtering:**
- Five full pages × 20,000 tokens = 100,000 tokens consumed
- With a 200,000-token context window, this is a significant portion
- The journalist may need to do many such fact-checks in a session

**How dynamic filtering helps:**
- Each page is filtered to only the relevant passages
- Five sources might produce only 5,000 tokens of clean, relevant text
- Supports checking many more claims per session
- Context window is not exhausted prematurely

---

### Use Case 5: Competitive Analysis

**Scenario:** A product manager needs to compile a comparison of competitor features from their websites and public documentation.

**The challenge without filtering:**
- Competitor websites are marketing-heavy (lots of noise)
- Feature tables and specifications are buried in product pages
- Need to check 8 competitors × multiple pages each

**How dynamic filtering helps:**
- Extracts feature lists and specification tables
- Discards marketing copy, testimonials, CTAs
- Aggregates feature information into a structured comparison
- The PM receives a clean feature matrix without reading 40+ pages

```
+-------------------------------------------------------------------+
|              USE CASE SUMMARY                                    |
+-------------------------------------------------------------------+
|                                                                   |
|   USE CASE                  FILTERING BENEFIT                    |
|   ----------------------------------------------------------------|
|   Technical docs research   Extract API tables, discard nav      |
|   Financial data analysis   Extract metrics, compute ratios      |
|   Citation verification     Find specific quotes in long docs    |
|   Multi-source fact-check   Check many sources efficiently       |
|   Competitive analysis      Extract features from noisy sites    |
|                                                                   |
|   COMMON THEME:                                                   |
|   All these use cases involve:                                   |
|   1. Multiple web sources                                        |
|   2. Specific information buried in noisy pages                  |
|   3. A need for accuracy and thoroughness                        |
|   Dynamic filtering excels in exactly these conditions.          |
|                                                                   |
+-------------------------------------------------------------------+
```

---

## 11. Summary and Quick Reference

### The Complete Mental Model

Here is the full picture of dynamic filtering in one diagram:

```
+-------------------------------------------------------------------+
|                 DYNAMIC FILTERING: COMPLETE MENTAL MODEL         |
+-------------------------------------------------------------------+
|                                                                   |
|  THE PROBLEM:                                                     |
|  Web pages are 90%+ noise. Putting full HTML in context          |
|  wastes tokens and degrades accuracy.                            |
|                                                                   |
|  THE SOLUTION:                                                    |
|  Filter web content BEFORE it enters context, using              |
|  automatically generated Python code in an isolated sandbox.     |
|                                                                   |
|  THE PIPELINE:                                                    |
|                                                                   |
|  [USER QUERY]                                                     |
|       |                                                           |
|       v                                                           |
|  [CLAUDE PLANS RESEARCH]                                         |
|  "I need to search for X and Y"                                  |
|       |                                                           |
|       v                                                           |
|  [WEB SEARCH] ──────────────────────────────────>  [INTERNET]   |
|  web_search_20260209                               returns raw   |
|                                                    results       |
|       |                                               |           |
|       v                                               v           |
|  [SANDBOX] <──────────────────────────────── [raw results]      |
|       |                                                           |
|       |  Claude writes Python:                                   |
|       |  "Parse HTML, find relevant sections,                   |
|       |   extract key data, discard everything else"            |
|       |                                                           |
|       v                                                           |
|  [SANDBOX EXECUTES CODE]                                         |
|  Fetches pages, parses HTML, filters content                     |
|       |                                                           |
|       v                                                           |
|  [CLEAN SUMMARY] ──────────────────────────> [CONTEXT WINDOW]   |
|  "AAPL P/E: 28.5, GOOGL P/E: 22.1"          (stays small)      |
|                                                    |              |
|                                                    v              |
|                                              [CLAUDE REASONS]    |
|                                              over clean data     |
|                                                    |              |
|                                                    v              |
|                                              [FINAL ANSWER]      |
|                                              High quality,       |
|                                              efficiently         |
|                                              produced            |
|                                                                   |
+-------------------------------------------------------------------+
```

---

### Quick Reference

**What is dynamic filtering?**
Claude automatically writes and executes Python code to filter web search results before they enter the context window, keeping only the content relevant to the query.

**Why does it matter?**
- ~11% average accuracy improvement across benchmarks
- ~24% fewer input tokens on average
- Enables more thorough research with the same context budget

**How do I enable it?**

Three steps:
1. Add the beta header: `anthropic-beta: code-execution-web-tools-2026-02-09`
2. Use the new tool type: `web_search_20260209`
3. Use the new tool type: `web_fetch_20260209`

**Which model should I use?**
- Sonnet 4.6: Good accuracy gains + reduced total cost
- Opus 4.6: Best accuracy gains, potentially higher total cost

**Do I need to write any filtering code?**
No. Claude writes the filtering code automatically, tailored to each query.

**Is this the same as PTC?**
Yes — dynamic filtering is Programmatic Tool Calling applied specifically to web search, with automatic routing built into the new tool type identifiers.

---

### Key Insight

The single most important idea in this tutorial:

```
+-------------------------------------------------------------------+
|                        THE KEY INSIGHT                           |
+-------------------------------------------------------------------+
|                                                                   |
|   Traditional approach:                                          |
|   Fetch everything --> Dump into context --> Reason over noise   |
|                                                                   |
|   Dynamic filtering:                                             |
|   Fetch everything --> Filter in sandbox --> Reason over signal  |
|                                                                   |
|   The web does not change. The information does not change.      |
|   What changes is WHERE the processing happens.                  |
|                                                                   |
|   Move the work from "inside the context window"                 |
|   to "inside the sandbox."                                       |
|                                                                   |
|   Result: A smaller, cleaner, more focused context window        |
|   leads to better answers.                                       |
|                                                                   |
+-------------------------------------------------------------------+
```

---

## 12. Further Reading

The following resources provide additional depth on the topics covered in this tutorial:

**Primary Source:**
- Anthropic Blog: "Increase web search accuracy and efficiency with dynamic filtering" (February 17, 2026) — The official announcement of dynamic filtering, including benchmark methodology and implementation details.

**Related Topics:**
- Anthropic API Documentation: Web Search Tools — Official documentation for `web_search_20260209` and `web_fetch_20260209`, including complete parameter references and usage examples.

- Anthropic Blog: Programmatic Tool Calling announcement — The foundational technique on which dynamic filtering is built. Understanding PTC deeply will help you use dynamic filtering more effectively and customize related workflows.

- Anthropic API Documentation: Code Execution — Documentation for the code execution sandbox that powers dynamic filtering under the hood.

- BrowseComp Benchmark — The benchmark used to measure hard web search accuracy. Reading the methodology helps understand what "finding hard-to-find information" means in quantitative terms.

- DeepsearchQA Benchmark — The benchmark used to measure multi-step research quality with F1 scoring. The methodology section explains precision, recall, and F1 in the context of research tasks.

**Background Reading (for deeper understanding):**
- "Attention Is All You Need" (Vaswani et al., 2017) — The foundational paper describing the transformer architecture underlying modern LLMs. Understanding attention mechanisms helps explain why context pollution degrades model accuracy.

- Anthropic Documentation: Context Windows and Tokens — Anthropic's own explanation of context windows, token counting, and how they affect both cost and model behavior.

---

*This tutorial covers the dynamic filtering feature released February 17, 2026, alongside Claude Opus 4.6 and Sonnet 4.6. Feature availability and benchmarks reflect the state of the API as of that date.*

*Tutorial last updated: February 18, 2026.*
