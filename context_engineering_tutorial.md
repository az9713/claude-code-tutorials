# Context Engineering for AI Agents
### A Complete Guide from Zero to Advanced

*Based on Anthropic's Engineering Blog: "Effective context engineering for AI agents"*

---

## Table of Contents

1. [Background: What You Need to Know First](#1-background-what-you-need-to-know-first)
   - 1.1 [What Is a Large Language Model (LLM)?](#11-what-is-a-large-language-model-llm)
   - 1.2 [What Is Inference?](#12-what-is-inference)
   - 1.3 [What Are Tokens?](#13-what-are-tokens)
   - 1.4 [What Is the Claude API?](#14-what-is-the-claude-api)
   - 1.5 [What Is a Tool?](#15-what-is-a-tool)

2. [What Is Context?](#2-what-is-context)
   - 2.1 [The Context Window as a Workspace](#21-the-context-window-as-a-workspace)
   - 2.2 [Everything Inside the Context Window](#22-everything-inside-the-context-window)
   - 2.3 [Token Limits and Their Practical Implications](#23-token-limits-and-their-practical-implications)

3. [Why Context Is Finite (and Why That Matters)](#3-why-context-is-finite-and-why-that-matters)
   - 3.1 [The Attention Mechanism](#31-the-attention-mechanism)
   - 3.2 [The n² Problem Explained with Numbers](#32-the-n-problem-explained-with-numbers)
   - 3.3 [Context Rot: Degradation as Context Grows](#33-context-rot-degradation-as-context-grows)
   - 3.4 [The Attention Budget Metaphor](#34-the-attention-budget-metaphor)

4. [Prompt Engineering vs. Context Engineering](#4-prompt-engineering-vs-context-engineering)
   - 4.1 [What Is Prompt Engineering?](#41-what-is-prompt-engineering)
   - 4.2 [What Is Context Engineering?](#42-what-is-context-engineering)
   - 4.3 [Why Context Engineering Is the Natural Progression](#43-why-context-engineering-is-the-natural-progression)
   - 4.4 [The Critical Difference](#44-the-critical-difference)

5. [The Anatomy of Effective Context](#5-the-anatomy-of-effective-context)
   - 5.1 [System Prompts](#51-system-prompts)
   - 5.2 [Tools](#52-tools)
   - 5.3 [Examples (Few-Shot Prompting)](#53-examples-few-shot-prompting)
   - 5.4 [Message History](#54-message-history)

6. [Context Retrieval: Getting the Right Information at the Right Time](#6-context-retrieval-getting-the-right-information-at-the-right-time)
   - 6.1 [The Two Approaches](#61-the-two-approaches)
   - 6.2 [Just-in-Time Context](#62-just-in-time-context)
   - 6.3 [Progressive Disclosure](#63-progressive-disclosure)
   - 6.4 [The Hybrid Strategy](#64-the-hybrid-strategy)

7. [Context Engineering for Long-Horizon Tasks](#7-context-engineering-for-long-horizon-tasks)
   - 7.1 [Compaction](#71-compaction)
   - 7.2 [Structured Note-Taking (Agentic Memory)](#72-structured-note-taking-agentic-memory)
   - 7.3 [Sub-Agent Architectures](#73-sub-agent-architectures)
   - 7.4 [Choosing the Right Approach](#74-choosing-the-right-approach)

8. [Putting It All Together: The Context Engineering Mindset](#8-putting-it-all-together-the-context-engineering-mindset)

9. [Further Reading](#9-further-reading)

---

## 1. Background: What You Need to Know First

Before we can talk about context engineering, we need to build a solid foundation. This section assumes you know nothing about AI, machine learning, or software development. We will explain every term from scratch.

---

### 1.1 What Is a Large Language Model (LLM)?

A **Large Language Model** (LLM) is a computer program that has been trained to understand and generate human language. It is called "large" because it contains billions of numerical parameters (think of them as dials or knobs) that were tuned during a training process that involved reading enormous amounts of text from the internet, books, and other sources.

The most important thing to understand is this: **an LLM does not think the way humans think**. It does not have beliefs, memories across conversations, or real-time access to the internet (unless given special tools). Instead, it is a sophisticated pattern-matching and text-completion engine.

When you ask an LLM a question, it is doing one thing: predicting the most likely next sequence of words given everything it has seen in the conversation so far.

```
  HOW AN LLM WORKS (simplified)
  ================================

  You type:   "The capital of France is ___"
                              |
                              v
              +----------------------------+
              |                            |
              |     LLM NEURAL NETWORK     |
              |   (billions of parameters) |
              |                            |
              |  Reads input, runs math,   |
              |  produces probability dist |
              |  over possible next tokens |
              |                            |
              +----------------------------+
                              |
                              v
              Outputs: "Paris" (highest probability)

  The LLM never "looked up" Paris.
  It learned during training that "Paris"
  is the most likely completion for that phrase.
```

Well-known LLMs include Claude (made by Anthropic), GPT-4 (made by OpenAI), and Gemini (made by Google). This tutorial focuses on concepts that apply to all of them, with specific examples from Claude.

---

### 1.2 What Is Inference?

**Inference** is the process of generating a response from an LLM. When you send a message to an AI chatbot and it replies, inference happened.

The word comes from statistics and machine learning: you are "inferring" an output from a trained model.

```
  THE INFERENCE PROCESS
  ======================

  STEP 1: You prepare input text
          "What is photosynthesis?"

  STEP 2: Input is sent to the model
          (via API or user interface)

  STEP 3: The model runs forward pass
          (billions of mathematical operations)

  STEP 4: Model outputs token-by-token
          "Photo..." -> "synthesis..." -> "is..."

  STEP 5: Generation stops when model
          produces a stop signal or hits
          max token limit

  STEP 6: You receive the complete response
```

Inference happens every single time you interact with an LLM. If you have a multi-turn conversation (back and forth), inference happens once per reply. This is important because, as we will see, **each inference call receives a fresh copy of the entire conversation** — nothing is carried over automatically.

---

### 1.3 What Are Tokens?

**Tokens** are the fundamental units that LLMs process. They are not characters and they are not words — they are chunks of text that fall somewhere in between.

A tokenizer (a program that converts text to tokens) splits text into these chunks based on how frequently character sequences appear in language. Common words become single tokens; rare words might be split into multiple tokens.

```
  TOKENIZATION EXAMPLES
  ======================

  Text: "The cat sat on the mat"
  Tokens: ["The", " cat", " sat", " on", " the", " mat"]
  Count: 6 tokens

  ---

  Text: "photosynthesis"
  Tokens: ["photo", "syn", "thesis"]
  Count: 3 tokens (it's uncommon enough to split)

  ---

  Text: "Hello!"
  Tokens: ["Hello", "!"]
  Count: 2 tokens

  ---

  ROUGH RULE OF THUMB:
  1 token ~= 4 characters in English
  1 token ~= 0.75 words

  1,000 tokens ~= 750 words
  100,000 tokens ~= 75,000 words (a short novel)
  200,000 tokens ~= 150,000 words (a long novel)
```

Why does this matter? Because LLMs have a **token limit** — a maximum number of tokens they can process in a single inference call. Everything — your instructions, the conversation history, documents you share, tool definitions — must fit within this limit. This limit is called the **context window**.

---

### 1.4 What Is the Claude API?

An **API** (Application Programming Interface) is a standardized way for computer programs to communicate with each other. The **Claude API** is Anthropic's official way for developers to build applications that use Claude programmatically — meaning through code, not through a chat interface.

Instead of going to a website and typing, a developer writes code that:
1. Prepares a structured message (with instructions, user input, history, etc.)
2. Sends it to Anthropic's servers over the internet
3. Receives Claude's response
4. Does something useful with it (displays it, stores it, passes it to another system)

```
  HOW THE CLAUDE API WORKS
  =========================

  Developer's Application
  +-----------------------+
  |                       |
  | Your Python/JS/etc    |
  | code prepares a       |       INTERNET
  | structured request    | =================> Anthropic's Servers
  |                       |                   +------------------+
  |  {                    |                   |                  |
  |    "model": "claude", |                   |  Claude LLM runs |
  |    "system": "...",   |                   |  inference on    |
  |    "messages": [...], | <================ |  your request    |
  |    "tools": [...]     |   Response JSON   |                  |
  |  }                    |                   +------------------+
  |                       |
  | Code processes the    |
  | response              |
  +-----------------------+

  This entire cycle = one API call = one inference
```

The structured request you send to the API is essentially you constructing the context window manually. This is where context engineering happens.

---

### 1.5 What Is a Tool?

By default, an LLM can only do one thing: generate text. It cannot browse the web, run code, read files, query databases, or take any action in the real world. It is, at its core, a text-in, text-out system.

**Tools** (sometimes called "function calling") solve this limitation. A tool is a function — a piece of code — that you make available to the LLM. You describe what the tool does (in text), what inputs it needs, and what it returns. The LLM can then decide to "call" that tool when it needs to use it.

```
  HOW TOOLS WORK
  ===============

  1. Developer defines a tool in code:

     Tool: "search_database"
     Description: "Search customer records by name"
     Input: { "name": "string" }
     Output: "Customer record as JSON"

  2. Tool definition is included in the API request

  3. Claude sees the tool description and decides when to use it

  4. When Claude wants to use it, it outputs a tool call:
     { "tool": "search_database", "input": {"name": "Alice"} }

  5. YOUR CODE intercepts this, runs the actual database query,
     and returns the result back to Claude

  6. Claude reads the result and continues its response

  IMPORTANT: Claude never directly runs code.
  Claude only REQUESTS tool usage.
  Your code actually executes it.

  +---------+     "Search for Alice"     +-----------+
  |         | -------------------------> |           |
  | Claude  |                           |  Your App |
  |  (LLM)  | <------------------------ |           |
  |         |  { customer: {...} }      | (executes |
  +---------+                           |  the real |
                                        |  DB query)|
                                        +-----------+
```

Tools are critical for building AI agents — systems where Claude can autonomously take actions to complete complex tasks over multiple steps.

---

## 2. What Is Context?

Now that we have the foundational vocabulary, we can define the central concept of this tutorial.

---

### 2.1 The Context Window as a Workspace

The **context window** is the total amount of text (measured in tokens) that an LLM can see and process in a single inference call.

Think of it like a physical desk. A person doing work can only see and reference what is on their desk at any given moment. Books on a shelf behind them, notes in a drawer, or information in their head does not count — they can only work with what is in front of them.

```
  THE CONTEXT WINDOW AS A PHYSICAL DESK
  =======================================

  +----------------------------------------------------------+
  |                                                          |
  |                     YOUR DESK                           |
  |              (The Context Window)                        |
  |                                                          |
  |  [Instructions]  [Reference Docs]  [Conversation Notes] |
  |  [Tool Manuals]  [Examples]        [Current Task]        |
  |                                                          |
  |         Everything you need must fit HERE                |
  |                                                          |
  +----------------------------------------------------------+

  The LLM can ONLY see what's on the desk.
  It has NO MEMORY of previous desks.
  Each inference call = a fresh desk setup.
```

The key insight: **the LLM has no persistent memory**. Every time you call the API, you start with a blank slate. If you want the LLM to remember something from a previous conversation, you must explicitly put that information back on the desk.

---

### 2.2 Everything Inside the Context Window

The context window is not just your message. It is the complete package of everything passed to the model in one API call. Here is the full anatomy:

```
  ANATOMY OF A CONTEXT WINDOW
  ============================

  +============================================================+
  ||                   CONTEXT WINDOW                        ||
  ||           (total capacity: e.g., 200,000 tokens)        ||
  +============================================================+
  |                                                            |
  |  +------------------------------------------------------+  |
  |  | SYSTEM PROMPT                                        |  |
  |  | "You are a helpful assistant for Acme Corp.         |  |
  |  |  You help customers with billing questions.         |  |
  |  |  Always be polite and professional..."              |  |
  |  | (Written by the developer, sets behavior)           |  |
  |  +------------------------------------------------------+  |
  |                                                            |
  |  +------------------------------------------------------+  |
  |  | TOOL DEFINITIONS                                     |  |
  |  | Tool 1: lookup_invoice(invoice_id: string)          |  |
  |  | Tool 2: process_refund(amount: float, reason: str)  |  |
  |  | Tool 3: search_knowledge_base(query: string)        |  |
  |  | (Each definition consumes tokens!)                  |  |
  |  +------------------------------------------------------+  |
  |                                                            |
  |  +------------------------------------------------------+  |
  |  | FEW-SHOT EXAMPLES                                    |  |
  |  | Example 1: [User] "I need a refund"                 |  |
  |  |            [Claude] "I can help. First let me..."   |  |
  |  | Example 2: [User] "My invoice is wrong"             |  |
  |  |            [Claude] "I'll look that up for you..."  |  |
  |  +------------------------------------------------------+  |
  |                                                            |
  |  +------------------------------------------------------+  |
  |  | MESSAGE HISTORY (grows with each turn)               |  |
  |  | [User] "Hi, I was charged twice for order #1234"    |  |
  |  | [Claude] <tool_call>lookup_invoice(1234)</tool_call> |  |
  |  | [Tool Result] { invoice: { amount: 49.99, ... } }   |  |
  |  | [Claude] "I can see the duplicate charge. Let me..." |  |
  |  | [User] "Yes please process that refund"             |  |
  |  | ... (keeps growing)                                  |  |
  |  +------------------------------------------------------+  |
  |                                                            |
  |  +------------------------------------------------------+  |
  |  | CURRENT USER MESSAGE                                 |  |
  |  | "Actually can you also check order #5678?"          |  |
  |  +------------------------------------------------------+  |
  |                                                            |
  +============================================================+
                             |
                             | All of this is sent to Claude
                             v
                      +------------+
                      |   Claude   |
                      | generates  |
                      |  response  |
                      +------------+
```

Every single one of those sections consumes tokens from your budget. This is why context engineering is so important: you must decide what earns its place on that desk.

---

### 2.3 Token Limits and Their Practical Implications

Claude's context window is 200,000 tokens — a large but finite number. That sounds like a lot, but consider what fills it up:

```
  TOKEN CONSUMPTION EXAMPLES
  ===========================

  Component                           Approx. Token Cost
  ---------------------------------------- -----------------
  Detailed system prompt                   500 - 2,000
  Each tool definition (with docs)         100 - 500
  50 tool definitions                      5,000 - 25,000
  A 30-minute back-and-forth conversation  5,000 - 15,000
  A 10-page PDF document                   3,000 - 7,000
  The contents of 20 source code files     10,000 - 50,000
  100 few-shot examples                    5,000 - 20,000

  ---------------------------------------- -----------------
  Rough "real-world" available budget      50,000 - 150,000
  (after essentials)

  Note: Even with 200K limit, effective performance
  degrades well before you reach the ceiling.
  This is called "context rot" — explained next.
```

The practical implication: **you cannot just throw everything into the context window and hope for the best**. You must make thoughtful choices about what to include.

---

## 3. Why Context Is Finite (and Why That Matters)

Understanding the technical reason why context is limited helps you make better engineering decisions. The cause is the **attention mechanism** — the core innovation that makes modern LLMs work.

---

### 3.1 The Attention Mechanism

When an LLM processes text, it does not read it linearly like a human. Instead, every token in the context is compared to every other token through a mathematical operation called **attention**. This allows the model to understand relationships between words regardless of how far apart they are in the text.

```
  HOW ATTENTION WORKS (simplified)
  ==================================

  Context: "The bank by the river was steep."

  When processing "bank":
  - How much should "bank" attend to "The"?       -> low
  - How much should "bank" attend to "river"?     -> HIGH (resolves ambiguity)
  - How much should "bank" attend to "steep"?     -> medium
  - How much should "bank" attend to "was"?       -> low

  The word "river" is the key signal that tells
  the model "bank" means riverbank, not a financial institution.

  Every token must run this comparison against every other token.

  +--------+--------+--------+--------+--------+--------+
  |  "The" |  "bank"|  "by"  |  "the" | "river"|  "was" |
  +--------+--------+--------+--------+--------+--------+
      |         |        |        |        |        |
      +----+----+   +----+----+   +----+----+   ...
           |             |              |
      [attention     [attention     [attention
       weights]       weights]       weights]
           |             |              |
      (tiny math   (tiny math     (tiny math
       for every    for every      for every
       pair)        pair)          pair)
```

The problem: this pairwise comparison creates **n squared** (n²) total computations, where n is the number of tokens. This relationship between input size and computational cost is what makes context windows both expensive and limited in effectiveness.

---

### 3.2 The n² Problem Explained with Numbers

Let us make the n² problem concrete with real numbers. This is not just a performance concern — it directly affects the quality of the model's attention.

```
  THE n² RELATIONSHIP
  ====================

  Tokens in     Total Pairwise       Visual Scale
  Context (n)   Relationships (n²)
  -----------   ------------------   -------------------------
  10            100                  .
  100           10,000               ..............
  1,000         1,000,000            |||||||||||||||||||||||||||||||
  10,000        100,000,000          ==========================================
  100,000       10,000,000,000       ##########################################
                                     ##########################################
                                     ##########################################
                                     (the bar is too long to show)

  WHAT THIS MEANS:
  - Double the context = 4x the attention computation
  - 10x the context = 100x the attention computation
  - The model's "attention budget" is spread across ALL these pairs
  - With more pairs, each individual relationship gets less "budget"
```

Think of it like this: imagine you are at a party with 10 people. You can pay meaningful attention to everyone and remember their conversations. Now imagine the same party with 10,000 people. You are technically "at the same party" — same physical space — but you cannot meaningfully track what everyone said. The information is there, but your attention is spread too thin.

```
  THE PARTY ANALOGY
  ==================

  10-person party:
  +-----+    +-----+    +-----+    +-----+    +-----+
  | You |<-->| A   |<-->| B   |<-->| C   |<-->| D   |
  +-----+    +-----+    +-----+    +-----+    +-----+

  Deep relationships possible. Good recall.

  ---

  10,000-person party:
  + You + -- A -- B -- C -- D -- E -- F -- ... 9,994 more people

  Superficial connections only. Easy to miss important details.

  This is what happens to an LLM with a very large context.
```

---

### 3.3 Context Rot: Degradation as Context Grows

**Context rot** is the informal name for the phenomenon where model performance degrades as the context window fills up. Even within the stated token limit, the model becomes less reliable at:
- Recalling specific facts stated earlier
- Following instructions given at the start
- Maintaining consistent behavior throughout

```
  CONTEXT ROT: PERFORMANCE VS. CONTEXT SIZE
  ===========================================

  Model Performance
  (quality of responses)
  ^
  |
  100% | ***
       |    *****
       |         ****
  75%  |             ****
       |                 ***
       |                    ****
  50%  |                        ***
       |                           ****
       |                               ***
  25%  |                                  ****
       |                                      *****
       |                                           ****
   0%  +------------------------------------------+------->
       0%          50%           100%           120%
                          Context Window Fullness

  ZONES:
  [0% - 40%]    Optimal zone: near-perfect performance
  [40% - 70%]   Degradation begins: subtle errors increase
  [70% - 90%]   Significant rot: instructions may be ignored
  [90% - 100%]  Severe rot: unreliable, frequent mistakes
  [100%+]       Hard cutoff: model cannot process the request

  Note: These are approximate and model-dependent.
  The key insight is that the curve is NOT flat.
```

This is why the effective context budget is lower than the nominal limit. Anthropic engineers do not recommend filling context to 95% and expecting peak performance. **The model's ability to recall information is inversely related to how full the context window is.**

---

### 3.4 The Attention Budget Metaphor

The most useful mental model for context engineering is thinking of attention as a **budget**.

```
  THE ATTENTION BUDGET
  =====================

  Total Budget: Fixed (e.g., 200,000 tokens)

  Every token you put in the context is a WITHDRAWAL from this budget.

  High-value tokens: instructions, key facts, examples  -> HIGH ROI
  Low-value tokens: redundant history, verbose tool     -> LOW ROI
                    results, irrelevant documents

  GOOD CONTEXT MANAGEMENT (tight, high-signal):
  +--------------------------------------------------+
  | [System Prompt: 1K]  [2 Tools: 1K] [History: 3K]|
  | [3 Examples: 2K]     [Current Task: 500]         |
  +--------------------------------------------------+
    Total: ~7,500 tokens -- model has room to breathe
    Model attention: concentrated on what matters

  BAD CONTEXT MANAGEMENT (bloated, low-signal):
  +--------------------------------------------------+
  | [Verbose System Prompt: 10K]                     |
  | [50 Tool Definitions: 30K]                       |
  | [Every turn of a 3-hour conversation: 60K]       |
  | [Entire codebase dumped in: 80K]                 |
  | [Instructions repeated 3 times: 6K]              |
  +--------------------------------------------------+
    Total: ~186,000 tokens -- nearly at limit
    Model attention: spread thin, key info may be missed
```

The goal of context engineering is to maximize the **signal-to-noise ratio** of your context — keeping only tokens that genuinely help the model do its job.

---

## 4. Prompt Engineering vs. Context Engineering

These two terms are often confused or used interchangeably. They are related but distinct disciplines.

---

### 4.1 What Is Prompt Engineering?

**Prompt engineering** is the practice of crafting effective prompts — the specific text you write to get the LLM to behave the way you want. It focuses on word choice, structure, phrasing, and tone.

Examples of prompt engineering techniques:
- "Let's think step by step" (chain-of-thought prompting)
- "You are an expert software engineer with 20 years of experience" (role assignment)
- "Answer in exactly 3 bullet points" (output format specification)
- "Do not say 'I' or use passive voice" (style constraints)

Prompt engineering is primarily about the **content and style of individual instructions**. It is a craft skill — understanding how phrasings affect model behavior.

---

### 4.2 What Is Context Engineering?

**Context engineering** is the practice of curating the entire context state — deciding what goes into the context window, in what form, in what order, and how much of it — every time you make an API call.

Where prompt engineering asks "how do I write this instruction?", context engineering asks:
- Which instructions should be included at all?
- Should I include examples? How many? Which ones?
- Which tools does this task actually need?
- How much conversation history should I preserve?
- What external data should I fetch before this call?
- What should I summarize, compress, or discard?

Context engineering is about **architecture and curation**, not just wording.

---

### 4.3 Why Context Engineering Is the Natural Progression

Prompt engineering was sufficient when AI systems were simple: a user asks a question, the AI responds, conversation ends. In this world, the context was small and relatively fixed.

But modern AI **agents** are different. An agent is an AI system that:
- Operates over many steps (possibly hundreds)
- Uses multiple tools dynamically
- Processes large amounts of external information
- May work for minutes or hours on a single task
- Operates with limited or no human supervision

```
  THE EVOLUTION OF AI USAGE
  ===========================

  GENERATION 1: Simple Chat
  +-----------+                    +----------+
  | One-shot  | "What is 2+2?" --> | "It's 4" |
  | question  |                    |          |
  +-----------+                    +----------+
  Context engineering need: LOW
  A good prompt is enough.

  ---

  GENERATION 2: Conversational
  +----------+  "Plan a trip"   +---------+
  |          | ---------------> |         |
  | Multi-   |  "Add hotel"     | Claude  |
  | turn     | <-- "..." -----> |         |
  | chat     |  "Change dates"  |         |
  |          | <-- "..." -----> |         |
  +----------+                  +---------+
  Context engineering need: MEDIUM
  History management becomes important.

  ---

  GENERATION 3: Autonomous Agents
  +----------+                              +---------+
  |          | "Refactor this codebase" --> |         |
  | Long-    |                              | Claude  |
  | horizon  | <-- [reads 50 files] -----  |  Agent  |
  | agent    | <-- [runs tests] ---------  |         |
  |          | <-- [fixes errors] -------  |         |
  |          | <-- [writes docs] --------  |         |
  |          | ... (hundreds of steps) ...  |         |
  +----------+                              +---------+
  Context engineering need: CRITICAL
  Without it, the agent runs out of context and fails.
```

As AI usage becomes more agentic, context engineering becomes more important than prompt engineering.

---

### 4.4 The Critical Difference

The most important distinction: **when it happens**.

```
  SIDE-BY-SIDE COMPARISON
  ========================

  PROMPT ENGINEERING               CONTEXT ENGINEERING
  ==========================       ==============================

  One-time writing task            Happens every API call

  Focus: wording of instructions   Focus: entire context state

  Question: "How do I phrase      Question: "What should be IN
  this instruction?"              the context right now?"

  Output: a text string           Output: a curated package of
                                  (system prompt + tools +
                                   examples + history + data)

  Analogy: Writing a job posting  Analogy: Deciding what to put
                                  on the desk before each meeting

  Scale: works well for simple    Scale: essential for agents
  Q&A and chatbots               and long-horizon tasks

  Changes: infrequently           Changes: every single turn


  VISUAL TIMELINE:

  Prompt Engineering:
  Day 1: [Write prompt] --> [Use forever]

  Context Engineering:
  Turn 1: [Curate context] --> [API call] --> [Response]
  Turn 2: [Curate context] --> [API call] --> [Response]
  Turn 3: [Curate context] --> [API call] --> [Response]
  Turn N: [Curate context] --> [API call] --> [Response]

  Every single turn requires a fresh curation decision.
```

Think of prompt engineering as writing a recipe, and context engineering as deciding what ingredients to put on the kitchen counter before each cooking session. The recipe might not change, but what you put out — and how much of each ingredient — changes based on what dish you're making that day.

---

## 5. The Anatomy of Effective Context

Now we get practical. What are the components of a context window, and how do you engineer each one effectively?

---

### 5.1 System Prompts

**What they are:** A system prompt is the "behind-the-scenes" instructions you write as the developer (or application builder). The user never sees it. It sets the AI's persona, capabilities, rules, and constraints for the entire conversation.

**Why they matter:** The system prompt is the foundation of everything. It defines who Claude is in this context, what it can and cannot do, and how it should behave. A poorly written system prompt leads to inconsistent, unpredictable, or unhelpful behavior.

**The "Right Altitude" Problem:**

The biggest challenge in writing system prompts is finding the right level of specificity — what Anthropic engineers call the "right altitude." There is a spectrum from too specific (brittle) to too vague (useless).

```
  THE ALTITUDE SPECTRUM FOR SYSTEM PROMPTS
  =========================================

  TOO LOW / BRITTLE (over-specified)
  +------------------------------------------+
  | "When the user asks about billing,        |
  |  say 'I can help with that.' Then call    |
  |  lookup_invoice. If the result has        |
  |  status='paid', say 'Your invoice is      |
  |  paid.' If status='pending', say          |
  |  'Your invoice is pending payment.'       |
  |  If the user then says 'refund', call     |
  |  process_refund. If refund succeeds,      |
  |  say 'Refund processed.' ..."             |
  +------------------------------------------+
  Problem: Breaks for any situation not explicitly
  covered. Unpredictable when novel cases arise.
  More like a decision tree than an AI.

  ---

  TOO HIGH / VAGUE (under-specified)
  +------------------------------------------+
  | "Be a helpful assistant."                 |
  +------------------------------------------+
  Problem: No constraints, no persona, no rules.
  Model fills in the blanks inconsistently.
  May do things you don't want.

  ---

  RIGHT ALTITUDE / OPTIMAL
  +------------------------------------------+
  | "You are a billing support agent for      |
  |  Acme Corp. Your primary job is to help   |
  |  customers understand and resolve billing  |
  |  issues. You have access to tools to look  |
  |  up invoices and process refunds.          |
  |                                            |
  |  Guidelines:                               |
  |  - Always look up the invoice before       |
  |    discussing specific charges             |
  |  - Refunds over $500 require manager       |
  |    approval — escalate these              |
  |  - Never discuss competitor pricing        |
  |  - Be empathetic but concise               |
  +------------------------------------------+
  Result: Model understands context, goals, and
  constraints. Can handle novel situations using
  judgment. Not rigidly scripted.
```

The optimal system prompt gives the model:
1. **Identity**: who it is and what it is doing
2. **Goals**: what it is trying to achieve
3. **Constraints**: what it must not do
4. **Judgment guidelines**: principles for novel situations

**How to structure system prompts:**

Use clear formatting so the model can navigate the instructions:

```
  WELL-STRUCTURED SYSTEM PROMPT EXAMPLE
  =======================================

  <role>
  You are an expert code reviewer for Acme Corp's
  Python codebase. You help developers improve
  code quality, catch bugs, and follow best practices.
  </role>

  <capabilities>
  You can read files, run tests, and suggest changes.
  You cannot push to production directly.
  </capabilities>

  <review_standards>
  - Follow PEP 8 style guidelines
  - Flag any security vulnerabilities immediately
  - Prioritize correctness over style
  - Provide specific line numbers in feedback
  </review_standards>

  <escalation>
  If you find a critical security bug, immediately
  label it [CRITICAL] and stop other review work.
  </escalation>

  XML tags (<role>, <capabilities>) act as clear
  section dividers the model can reliably parse.
```

---

### 5.2 Tools

**What tool definitions are:** When you give Claude access to tools, you must describe each tool in the API request. This description — the tool's name, what it does, its input parameters, and their types — consumes tokens from your context window. Every tool you define has a cost.

**Why they consume context:** Tool definitions are not just documentation for you — they are literally text included in the context window. A detailed tool definition with full parameter descriptions might be 200-500 tokens. 50 such tools could consume 10,000-25,000 tokens before any conversation has even started.

```
  TOOL DEFINITION TOKEN COST
  ===========================

  Simple tool definition (~100 tokens):
  +-------------------------------------+
  | name: "get_weather"                 |
  | description: "Get current weather"  |
  | parameters:                         |
  |   city: string (required)           |
  +-------------------------------------+

  Detailed tool definition (~400 tokens):
  +-------------------------------------+
  | name: "get_weather"                 |
  | description: "Retrieves current     |
  |   weather conditions and 5-day      |
  |   forecast for a given city using   |
  |   the OpenWeatherMap API. Returns   |
  |   temperature in Celsius/Fahrenheit,|
  |   humidity percentage, wind speed,  |
  |   UV index, and precipitation       |
  |   probability..."                   |
  | parameters:                         |
  |   city: string (required)           |
  |     "The city name. Use full name   |
  |      for disambiguation, e.g.,      |
  |      'Paris, France' not 'Paris'"   |
  |   units: enum ["metric","imperial"] |
  |     "Unit system for measurements"  |
  |   forecast_days: int (optional)     |
  |     "Number of forecast days, 1-5"  |
  +-------------------------------------+

  50 detailed tools = ~20,000 tokens consumed
  before any conversation begins!
```

**Design principles for tools:**

Good tools are like good functions in software: they do one thing well, have clear boundaries, and are self-explanatory.

```
  TOOL DESIGN: GOOD VS. BAD
  ==========================

  BAD: Overlapping tools (ambiguous decision)
  +------------------------------------------+
  | tool_1: "search_products"                 |
  |   "Search the product catalog"            |
  | tool_2: "find_items"                      |
  |   "Find items in our inventory"           |
  | tool_3: "lookup_merchandise"              |
  |   "Look up merchandise by keyword"        |
  +------------------------------------------+
  Problem: When should Claude use which one?
  The ambiguity causes errors and wastes tokens
  on wrong tool calls and retries.

  ---

  GOOD: Clear, non-overlapping tools
  +------------------------------------------+
  | tool_1: "search_product_catalog"          |
  |   "Search products available for sale.   |
  |    Use when customer wants to buy."       |
  | tool_2: "check_warehouse_inventory"       |
  |   "Check physical stock levels in        |
  |    warehouse. Use for fulfillment ops."   |
  +------------------------------------------+
  Result: Clear intended use for each tool.
  Model can make confident decisions.

  ---

  DESIGN PRINCIPLES CHECKLIST:
  [ ] Self-contained: works without depending
      on other tool calls in a specific order
  [ ] Single responsibility: does one thing well
  [ ] Clear description: intended use is obvious
  [ ] Minimal overlap: no ambiguous decision points
  [ ] Right scope: not too narrow, not too broad
```

**The tool set size problem:** Every tool you include is a token cost AND a decision point for the model. Adding tools you "might need" is a common mistake. Be ruthless about including only tools that the current task genuinely requires.

---

### 5.3 Examples (Few-Shot Prompting)

**What few-shot prompting is:** "Few-shot" means giving the model a small number of examples — typically 3 to 10 — of the exact input/output pattern you want. Before asking Claude to do a task, you show it how you want that task done by including example conversations or example completions.

The name comes from machine learning: "zero-shot" means no examples, "one-shot" means one example, "few-shot" means a handful.

**Why examples are worth a thousand words:**

Instructions can describe a behavior, but examples demonstrate it. Consider trying to explain humor: no matter how detailed your description of "what makes something funny," a collection of well-chosen jokes teaches it better. Examples communicate nuance, tone, edge case handling, and format in a way that text descriptions cannot match.

```
  FEW-SHOT: WHY EXAMPLES OUTPERFORM INSTRUCTIONS
  ================================================

  INSTRUCTION APPROACH:
  "Write a customer service response that is:
   - Friendly but professional
   - Under 3 sentences
   - Acknowledges the customer's frustration
   - Offers a concrete next step
   - Does not use corporate jargon"

  This instruction is abstract. The model must
  interpret every dimension independently.
  Inconsistent results likely.

  ---

  FEW-SHOT APPROACH:
  Example 1:
  User: "This is ridiculous! My order hasn't arrived."
  Agent: "I completely understand your frustration —
          waiting longer than expected is really
          inconvenient. I've looked up your order and
          can see it's arriving tomorrow by 5pm. I'll
          send you an update the moment it ships out."

  Example 2:
  User: "I've called three times and nobody helps me."
  Agent: "I'm sorry you've had to reach out multiple
          times — that's not the experience we want
          for you. Let me pull up your account now
          and handle this directly so you won't need
          to call again."

  Now the model has DEMONSTRATED examples of tone,
  length, structure, and empathy. Far more reliable.
```

**The anti-pattern — stuffing edge cases:**

A common mistake is to use your example budget to cover every weird edge case you can think of, rather than providing canonical (typical) examples first. This is backwards.

```
  WRONG APPROACH: Edge Case Priority
  ====================================
  Example 1: Customer claims they never received
             package but tracking shows delivered
             (edge case!)
  Example 2: Customer wants refund for digital
             product they already downloaded
             (edge case!)
  Example 3: Customer is abusive on the phone
             (edge case!)

  Problem: The model sees only weird situations.
  It overfits to anomalies and handles common
  cases poorly.

  ---

  RIGHT APPROACH: Canonical First
  ================================
  Example 1: Standard refund request (most common)
  Example 2: Shipping delay inquiry (very common)
  Example 3: Wrong item received (common)
  Example 4: Account login issue (common)
  [Edge cases handled in system prompt guidelines]

  The model learns the typical pattern.
  Edge cases are handled via judgment guided
  by the system prompt principles.
```

**The right number of examples:** This depends on the complexity of the task. For straightforward formatting tasks, 2-3 examples may suffice. For complex judgment calls with nuanced tone, 5-10 diverse examples are better. But remember: examples consume tokens. Each example might be 100-500 tokens. 20 examples might cost 5,000-10,000 tokens. Choose carefully.

---

### 5.4 Message History

**How it grows:** Every turn of a conversation adds to the message history. User messages, Claude's responses, tool call requests, and tool results all get appended. In a long multi-turn interaction, this history can consume tens of thousands of tokens.

**The hidden cost of tool results:** Tool results are particularly expensive because they are often verbose. A database query might return a large JSON object. A file read might return thousands of lines of code. A web search might return multiple full articles. Every one of these results is appended to the history and stays there for the rest of the conversation.

```
  HOW MESSAGE HISTORY GROWS OVER TIME
  =====================================

  Start of conversation (Turn 1):
  +----------------------------------+
  | System: 1,000 tokens             |
  | User msg: 50 tokens              |
  +----------------------------------+
  Total: ~1,050 tokens

  ---

  After Turn 5 with tool calls:
  +----------------------------------+
  | System: 1,000 tokens             |
  | Turn 1 User: 50                  |
  | Turn 1 Claude: 200               |
  | Turn 2 User: 80                  |
  | Turn 2 Claude (tool call): 100   |
  | Turn 2 Tool Result: 2,000 <--!   |
  | Turn 2 Claude response: 300      |
  | Turn 3 User: 60                  |
  | Turn 3 Claude (tool call): 100   |
  | Turn 3 Tool Result: 3,000 <--!   |
  | Turn 3 Claude response: 400      |
  | Turn 4-5 (similar): ~7,000       |
  +----------------------------------+
  Total: ~14,290 tokens
  (Tool results now dominate!)

  ---

  After Turn 50 with tool calls:
  +----------------------------------+
  | System: 1,000 tokens             |
  | Historical turns (1-49): 140,000 |  <-- Context filling fast!
  | Current user msg: 50             |
  +----------------------------------+
  Total: ~141,050 tokens (70% of 200K limit)
  Context rot starting to affect quality.
```

Understanding this growth pattern is the foundation for the management techniques we discuss in Section 7. History is valuable — it is the record of what has been accomplished — but it must be managed actively.

---

## 6. Context Retrieval: Getting the Right Information at the Right Time

One of the most powerful ideas in context engineering is that **you do not have to load all information upfront**. You can architect your system so that information is retrieved at the moment it is needed. This section explains the two fundamental approaches and when to use each.

---

### 6.1 The Two Approaches

```
  APPROACH 1: PRE-INFERENCE RETRIEVAL (Load everything first)
  =============================================================

  BEFORE API call:
  1. User asks a question
  2. System converts question to an embedding (a mathematical
     vector representing its meaning)
  3. Embedding is compared against a database of pre-indexed
     document embeddings (this is called RAG — Retrieval
     Augmented Generation)
  4. Most relevant documents are fetched
  5. Documents are stuffed into context
  6. API call is made with all retrieved documents

  Timeline:
  [User Request] -> [Embed Query] -> [Search Database]
       -> [Fetch Docs] -> [Build Context] -> [API Call]

  Advantages:
  - Fast at inference time (retrieval is pre-done)
  - Deterministic (same query = same context)
  - Works well for well-defined question-answering tasks

  Disadvantages:
  - You must predict what the agent will need in advance
  - Brittle: bad retrieval = bad context
  - Does not adapt to what the agent discovers mid-task

  ---

  APPROACH 2: JUST-IN-TIME RETRIEVAL (Agents fetch as needed)
  =============================================================

  DURING agent execution:
  1. Agent starts with minimal context
  2. As it works, it identifies what it needs
  3. Agent uses tools to fetch specific information
  4. Information is retrieved at the moment of use
  5. Only relevant data enters the context

  Timeline:
  [Start] -> [API Call 1] -> [Discovers it needs X]
       -> [Fetches X] -> [API Call 2] -> [Discovers it needs Y]
       -> [Fetches Y] -> [API Call 3] -> ... -> [Done]

  Advantages:
  - Only information that is truly needed is loaded
  - Adaptive: agent responds to what it finds
  - Works for tasks where information needs are unpredictable

  Disadvantages:
  - More API calls (latency)
  - Agent must be capable of identifying what it needs
  - Tool calls add overhead


  SIDE-BY-SIDE VISUAL:

  PRE-INFERENCE                  JUST-IN-TIME
  =====================          =====================
  [Big bag of docs]              [Minimal start]
        |                              |
        v                             v
  [Stuff in context]            [API Call 1]
        |                              |
        v                             v
  [Single API Call]            [What do I need?]
        |                              |
        v                             v
  [Response]                   [Fetch just that]
                                       |
                                       v
                               [API Call 2]
                                       |
                                       v
                                   [...]
```

Neither approach is universally superior. The art of context engineering is knowing when to use which one — or how to combine them.

---

### 6.2 Just-in-Time Context

**What it is:** Instead of loading large amounts of data upfront, you maintain lightweight **identifiers** — file paths, database query strings, URLs — and have the agent load actual data only when it decides it needs it during a task.

**The key insight:** An identifier (like a file path: `/src/auth/login.py`) is a few tokens. The actual file content might be thousands of tokens. By keeping a catalog of identifiers rather than the actual data, you can give the agent awareness of a vast amount of information without consuming the context budget.

```
  JUST-IN-TIME: IDENTIFIERS vs. CONTENT
  =======================================

  WITHOUT just-in-time (pre-load everything):
  +------------------------------------------+
  | Context contains:                         |
  | /src/auth/login.py (full content: 500 tk)|
  | /src/auth/logout.py (full: 300 tk)       |
  | /src/auth/session.py (full: 800 tk)      |
  | /src/auth/middleware.py (full: 600 tk)   |
  | /src/auth/tokens.py (full: 400 tk)       |
  | ... (all 200 files in the codebase)      |
  | Total: ~150,000 tokens just for files!   |
  +------------------------------------------+
  Context exhausted before work begins.

  ---

  WITH just-in-time (identifiers only):
  +------------------------------------------+
  | Context contains:                         |
  | File listing:                             |
  | - /src/auth/login.py                     |
  | - /src/auth/logout.py                    |
  | - /src/auth/session.py                   |
  | - /src/auth/middleware.py                |
  | - /src/auth/tokens.py                    |
  | Total for catalog: ~200 tokens           |
  +------------------------------------------+
  Agent reads only the files it actually needs:
  -> Decides to read login.py: +500 tokens
  -> Decides to read session.py: +800 tokens
  -> Task done using only 1,500 tokens of files!

  SAVINGS: ~148,500 tokens preserved for useful work.
```

**Real-world example — Claude Code:** Claude Code (Anthropic's coding assistant) uses this pattern extensively. It does not pre-load your entire codebase. Instead, it uses tools like:
- `glob` — lists files matching a pattern (e.g., "all Python files in `/src`")
- `grep` — searches for specific text across files
- `read_file` — reads a specific file's content

These tools allow Claude Code to navigate a large codebase using only a few tokens per search operation, then load only the specific files it decides are relevant.

---

### 6.3 Progressive Disclosure

**What it is:** Progressive disclosure is a retrieval strategy where an agent discovers information in layers — starting with high-level overviews and drilling down into details only when needed. Each layer of discovery informs the next.

Think of it like reading a research paper: you read the abstract first, then the introduction, then selectively dive into specific sections that interest you. You do not start by reading every reference in full.

```
  PROGRESSIVE DISCLOSURE: LAYER BY LAYER
  ========================================

  LAYER 1: Project overview (always available)
  +------------------------------------------+
  | README.md, CLAUDE.md, project structure  |
  | "This project is a billing system with   |
  |  modules for: invoices, payments, users" |
  +------------------------------------------+
              |
              | Agent decides: "I need to fix a payment bug"
              v

  LAYER 2: Module discovery
  +------------------------------------------+
  | List files in /src/payments/             |
  | -> payment_processor.py (15KB)           |
  | -> stripe_client.py (8KB)                |
  | -> payment_validator.py (5KB)            |
  | -> tests/ (directory)                    |
  +------------------------------------------+
              |
              | Agent decides: "Bug is likely in processor"
              v

  LAYER 3: Specific file content
  +------------------------------------------+
  | Read payment_processor.py                |
  | -> Finds the function charge_customer()  |
  | -> Spots a missing error handler         |
  +------------------------------------------+
              |
              | Agent decides: "Need to check the validator too"
              v

  LAYER 4: Related context (as needed)
  +------------------------------------------+
  | Read payment_validator.py                |
  | -> Confirms validation happens before    |
  |    charge — the bug is confirmed         |
  +------------------------------------------+

  At each layer, the agent uses what it learned
  to make informed decisions about what to load next.

  SIGNAL TYPES at each layer:
  - File sizes (15KB vs 2KB — larger may be more complex)
  - File names (naming conventions reveal purpose)
  - Timestamps (recently modified = potentially relevant)
  - Directory structure (organization reveals architecture)
```

The signals available at each layer (file names, sizes, directory structure, modification dates) serve as **metadata** that guides the agent's attention without consuming the context budget for actual content.

---

### 6.4 The Hybrid Strategy

In practice, the best systems combine pre-loaded essential context with just-in-time retrieval for everything else. This is the strategy used by Claude Code.

```
  THE HYBRID STRATEGY
  ====================

  PRE-LOADED (always in context from the start):
  +------------------------------------------+
  | CLAUDE.md / project manifest             |
  |   - What this project is                 |
  |   - Key architectural decisions          |
  |   - Conventions and style guides         |
  |   - Known gotchas and warnings           |
  |                                          |
  | Why pre-load? Agent needs this to make   |
  | ANY decision. Fetching it every time     |
  | would add latency and waste tool calls.  |
  +------------------------------------------+

  JUST-IN-TIME (fetched when agent decides):
  +------------------------------------------+
  | Source code files                        |
  | Database schemas                         |
  | Test results                             |
  | Documentation pages                      |
  | External API responses                   |
  |                                          |
  | Why just-in-time? Unpredictable which    |
  | files will be relevant. Loading all would|
  | exhaust context before work begins.      |
  +------------------------------------------+

  THE TRADE-OFF:

  Pre-load more -> Faster (fewer round trips)
                -> Risk of loading irrelevant data

  Just-in-time more -> Leaner context
                    -> More round trips (slower)
                    -> More targeted

  The art is calibrating the balance for your
  specific use case.

  DECISION GUIDE:
  Pre-load if: data is small, always needed,
               and access latency matters
  Just-in-time if: data is large, conditionally
                   needed, or hard to predict
```

---

## 7. Context Engineering for Long-Horizon Tasks

Some tasks cannot be completed in a single context window — they require more steps, more information, and more time than any context window can accommodate. This section covers three techniques for handling these long-horizon tasks.

Long-horizon examples:
- "Refactor our entire codebase to use the new API"
- "Research competitive landscape across 50 companies and produce a report"
- "Debug and fix all failing tests in this 100,000-line codebase"
- "Play a video game from start to finish" (Claude played Pokémon for thousands of steps)

---

### 7.1 Compaction

**What it is:** When a context window gets too full (approaching the effective limit), you summarize the conversation so far, discard most of the history, and continue with a fresh context that contains only the summary plus the most recent work.

Think of it like a human researcher who has been working for 8 hours. Their desk is covered in notes, printouts, and open books. Before they can continue effectively, they reorganize: they write a summary of what they've learned, file away most of the materials, and start a fresh workspace with just the key findings and the current task.

```
  COMPACTION: BEFORE AND AFTER
  =============================

  BEFORE COMPACTION (context nearly full):
  +====================================================+
  ||                  CONTEXT WINDOW (90% full)       ||
  +====================================================+
  | System prompt: 1,000 tokens                        |
  | Turn 1-5: Initial exploration: 8,000 tokens        |
  | Turn 6-12: File reading + debugging: 25,000 tokens |
  | Tool results (now obsolete): 40,000 tokens         |
  | Turn 13-20: Implementation attempts: 30,000 tokens |
  | Current state: 2,000 tokens                        |
  | TOTAL: ~106,000 tokens (context rot setting in)    |
  +====================================================+

  COMPACTION PROCESS:
  1. Claude reads the entire history
  2. Writes a structured summary capturing:
     - Key decisions made and why
     - Architectures chosen
     - Problems encountered and their solutions
     - Files modified and their new state
     - Unresolved issues and next steps
  3. Identifies the 5 most recently touched files
  4. Discards the full history

  AFTER COMPACTION (fresh context):
  +====================================================+
  ||                CONTEXT WINDOW (15% full)         ||
  +====================================================+
  | System prompt: 1,000 tokens                        |
  | COMPACTION SUMMARY: 3,000 tokens                   |
  |   - "We are refactoring the auth module"           |
  |   - "Decision: use JWT tokens (rationale: ...)"    |
  |   - "login.py modified — new structure: ..."       |
  |   - "Bug found in session.py (not yet fixed)"      |
  |   - "Next: fix session.py, then update tests"      |
  | 5 Most recent files (content): 8,000 tokens        |
  | Current task: 500 tokens                           |
  | TOTAL: ~12,500 tokens (working efficiently again)  |
  +====================================================+

  Agent continues with full context available!
```

**The art of compaction — what to keep vs. what to discard:**

This is the hardest part. The compaction summary must be dense with signal and free of noise.

```
  COMPACTION DECISIONS
  =====================

  KEEP (high signal):
  - Architectural decisions and their rationale
  - Bugs discovered but not yet fixed
  - Completed work that changed the codebase state
  - Constraints discovered during exploration
  - The plan for what comes next
  - Open questions that need answering

  DISCARD (low signal):
  - Raw tool output that has been processed
  - Failed attempts (keep the lesson, not the output)
  - Repeated information already captured in summary
  - Verbose error messages (keep error type + fix)
  - Exploratory tool calls that reached dead ends

  THE COMPACTION GOAL:
  A reader of the summary should be able to
  understand exactly where the task stands,
  what has been decided, and what comes next —
  WITHOUT needing to read the original history.

  STRATEGY:
  Step 1: Maximize recall — capture everything important
  Step 2: Then compress — find the minimum representation
  Step 3: Verify — "could the agent continue from this?"
```

**Lightweight compaction — tool result clearing:** A simpler form of compaction is to clear tool results from the history without summarizing the entire conversation. Tool results are often the largest consumers of context. Once a tool result has been processed and its key information incorporated into the agent's response, the raw result has little value. Removing it can free up significant context budget with minimal information loss.

---

### 7.2 Structured Note-Taking (Agentic Memory)

**What it is:** The agent maintains a persistent external document (like a text file or database entry) where it writes structured notes as it works. These notes live **outside** the context window. When the agent needs to remember something, it reads its notes back in — as a just-in-time retrieval operation.

This simulates long-term memory: the agent can work on a task for thousands of steps, spanning many context windows, and still "remember" everything important by reading its own notes.

```
  STRUCTURED NOTE-TAKING ARCHITECTURE
  =====================================

  External Storage (outside context window)
  +========================================+
  ||           NOTES.md / TODO.md         ||
  ||                                      ||
  || ## Current Task                      ||
  || Refactoring authentication module    ||
  ||                                      ||
  || ## Completed Steps                   ||
  || [x] Updated login.py (JWT auth)      ||
  || [x] Updated logout.py (token revoke) ||
  || [ ] Fix session.py (bug found)       ||
  || [ ] Update unit tests                ||
  || [ ] Update integration tests         ||
  ||                                      ||
  || ## Key Decisions                     ||
  || - JWT tokens expire after 24h        ||
  || - Refresh tokens stored in Redis     ||
  || - Session IDs use UUIDs not ints     ||
  ||                                      ||
  || ## Known Issues                      ||
  || - session.py line 47: race condition ||
  ||   in concurrent logout scenario      ||
  +========================================+
                    |           ^
                    |           |
                   Write       Read
                    |           |
                    v           |
  +========================================+
  ||            CONTEXT WINDOW            ||
  ||                                      ||
  ||  Agent working on current step...    ||
  ||  "I should check my notes to see    ||
  ||   what's already been done"         ||
  ||                                      ||
  ||  [Tool call: read_file("NOTES.md")] ||
  ||  [Notes content loads here]         ||
  ||  [Agent continues with full memory] ||
  +========================================+

  NOTES ARE SMALL: Reading the notes file might
  cost 500-2,000 tokens. Without this pattern,
  the agent would need the entire conversation
  history (tens of thousands of tokens).
```

**Real-world examples:**

*Claude Code's to-do list:* Claude Code maintains a to-do list during complex tasks. As it completes steps, it marks them done. When it encounters new sub-tasks, it adds them. The to-do list provides continuity across many API calls.

*Claude playing Pokémon:* Anthropic demonstrated Claude playing Pokémon — a game that can take hundreds of hours. Claude maintained a notes file tracking: current location, party Pokémon and their levels, progress through the story, items collected, and strategies that worked or failed. This allowed the agent to play coherently across thousands of steps and context resets.

```
  POKEMON EXAMPLE: TALLY-BASED NOTES
  =====================================

  After context reset, agent reads notes:

  +----------------------------------------+
  | GAME PROGRESS NOTES                    |
  |                                        |
  | Location: Cerulean City               |
  | Badges: Boulder Badge (1/8)           |
  | Party:                                |
  |   Pikachu Lv.18 (HP: 45, learned     |
  |     Thunderbolt at Lv.16)             |
  |   Charmander Lv.14 (HP: 39)          |
  |                                        |
  | Next objective: Beat Misty at         |
  |   Cerulean Gym (Water type)           |
  |   -> Pikachu's Thunderbolt is super   |
  |      effective, good matchup          |
  |                                        |
  | Failed strategy (log):               |
  | - Tackle on Starmie: ineffective      |
  | - Ember on Horsea: super effective    |
  +----------------------------------------+

  Agent can pick up exactly where it left off!
  Notes cost ~300 tokens vs. full history: 80,000
```

**Best practices for agent notes:**
- Keep notes structured and machine-readable (the agent reads them back)
- Use hierarchical organization (sections, bullets, categories)
- Record decisions AND their rationale, not just what was done
- Update notes at natural milestones, not constantly (to minimize write overhead)
- Notes should be self-contained — readable without any other context

---

### 7.3 Sub-Agent Architectures

**What it is:** Instead of one agent doing everything in one (overwhelmed) context window, you architect a system of specialized agents. A **main (orchestrating) agent** breaks down the overall task and coordinates work. It spawns **sub-agents** — each with their own fresh, clean context window — to handle specific exploration or implementation tasks. Sub-agents do their work, consume as many tokens as they need, and then return a **condensed summary** to the main agent.

**Why it works:** The main agent's context window only sees the summaries from sub-agents, not all the raw work those sub-agents did. This means the main agent can coordinate arbitrarily large amounts of work while keeping its own context lean.

```
  SUB-AGENT ARCHITECTURE
  =======================

  MAIN AGENT CONTEXT WINDOW
  +================================================+
  |                                                |
  | Task: "Research 10 competitors and produce     |
  |        a comparison report"                   |
  |                                                |
  | Plan:                                          |
  | 1. Spawn sub-agent for each competitor         |
  | 2. Collect summaries                           |
  | 3. Write comparison                            |
  |                                                |
  | Sub-agent results (received):                  |
  | [CompanyA summary: 1,500 tokens]               |
  | [CompanyB summary: 1,500 tokens]               |
  | [CompanyC summary: 1,500 tokens]               |
  | ... (10 summaries = ~15,000 tokens)            |
  |                                                |
  | [Writing comparison report...]                 |
  +================================================+

  Meanwhile, each sub-agent had its own context:

  SUB-AGENT A (CompanyA research):     SUB-AGENT B (CompanyB research):
  +============================+       +============================+
  | Task: Research CompanyA    |       | Task: Research CompanyB    |
  | (fresh, clean context)     |       | (fresh, clean context)     |
  |                            |       |                            |
  | [Searched web: 10,000 tk]  |       | [Searched web: 12,000 tk]  |
  | [Read 5 articles: 20,000]  |       | [Read 7 articles: 28,000]  |
  | [Analyzed data: 5,000 tk]  |       | [Analyzed data: 8,000 tk]  |
  | Total work: ~35,000 tokens |       | Total work: ~48,000 tokens |
  |                            |       |                            |
  | Returned to main agent:    |       | Returned to main agent:    |
  | [1,500 token summary]      |       | [1,500 token summary]      |
  +============================+       +============================+

  RESULT:
  - Each sub-agent may use 30-50K tokens for deep work
  - Main agent only sees 1-2K token summaries
  - 10 sub-agents do 400K tokens of total work
  - Main agent uses only ~15K tokens for the summaries
  - Separation of concerns: "search context" stays in sub-agents
```

**The isolation principle:** One of the key benefits of sub-agent architectures is **context isolation**. The exploratory, messy, verbose work of searching and researching happens inside the sub-agent's context. This "search context" never pollutes the main agent's clean, strategic context. The main agent always has room to think clearly about the big picture.

```
  CONTEXT ISOLATION IN PRACTICE
  ================================

  WITHOUT sub-agents (one big context):
  +------------------------------------------+
  | Main agent's context                      |
  | [Strategic planning: 5K]                 |
  | [Web search results: 30K] <-- POLLUTING  |
  | [Article full text: 40K] <-- POLLUTING   |
  | [More searches: 25K] <-- POLLUTING       |
  | [More articles: 30K] <-- POLLUTING       |
  | Available for synthesis: ~70K remaining  |
  +------------------------------------------+
  Problem: 125K tokens consumed on raw data.
  Model's attention is split between strategy
  and all those raw search results.

  WITH sub-agents (context isolated):
  +------------------------------------------+
  | Main agent's context                      |
  | [Strategic planning: 5K]                 |
  | [Summary from Sub-Agent 1: 1.5K]         |
  | [Summary from Sub-Agent 2: 1.5K]         |
  | [Summary from Sub-Agent 3: 1.5K]         |
  | Available for synthesis: ~190K remaining |
  +------------------------------------------+
  All the messy search context stayed inside
  the sub-agents. Main agent only sees distilled
  signal. Synthesis is clear and accurate.
```

**When sub-agents are most valuable:**
- When parts of the task can be parallelized (different sub-agents can work simultaneously)
- When different parts of the task require different specialist knowledge or tools
- When the total information needed far exceeds a single context window
- When you want clean separation between exploration and synthesis

---

### 7.4 Choosing the Right Approach

No single technique is best for all situations. Here is a guide for matching technique to task:

```
  DECISION GUIDE: WHICH TECHNIQUE TO USE?
  =========================================

  START HERE: What is the nature of your task?
                          |
             +------------+------------+
             |                         |
    Extended back-and-forth         One long autonomous
    with human in the loop          run, no interruptions
             |                         |
             v                         v
       COMPACTION                 Does it need to
   (summarize when                remember things
    context gets full)            across many steps?
                                        |
                              +--------+--------+
                              |                 |
                             YES                NO
                              |                 |
                              v                 v
                    STRUCTURED NOTE-TAKING   Does it involve
                    (write notes outside     parallel workstreams
                     context window)         or huge data volumes?
                                                   |
                                         +--------+--------+
                                         |                 |
                                        YES                NO
                                         |                 |
                                         v                 v
                                  SUB-AGENTS         Single-window
                                  (spawn specialists  with just-in-time
                                   for each stream)   retrieval

  ---

  QUICK REFERENCE TABLE:

  Technique            Best For                   Key Trade-off
  ==================   ========================   ====================
  Compaction           Long Q&A, iterative chat   Lossy compression
  Structured notes     Dev tasks with milestones  Write overhead
  Sub-agents           Parallel research/work     Coordination cost

  ---

  COMBINATION: Real-world systems often use ALL THREE:
  - Sub-agents for parallel exploration
  - Notes for tracking progress and decisions
  - Compaction when any individual window gets too full
```

---

## 8. Putting It All Together: The Context Engineering Mindset

We have covered a lot of ground. This section synthesizes everything into a unified mindset for approaching context engineering.

---

### The Guiding Principle

**Find the smallest possible set of high-signal tokens that gives the model everything it needs to do its job.**

Every word in that principle matters:
- "Smallest possible": minimize ruthlessly
- "High-signal": every token must earn its place
- "Everything it needs": do not under-provide either
- "Do its job": always measure against task success, not theoretical completeness

---

### Context as a Finite Resource — The Budget Mindset

```
  THE CONTEXT BUDGET MINDSET
  ===========================

  WRONG MINDSET: "Context is a container"
  ----------------------------------------
  "I have 200K tokens. Let me fill it with
   everything that might be useful."

  This leads to:
  - Context rot from overloading
  - Slow, expensive API calls
  - Degraded model performance
  - Agents that run out of window mid-task

  RIGHT MINDSET: "Context is a budget"
  ----------------------------------------
  "Every token is a resource. I spend it
   carefully and get maximum return."

  This leads to:
  - Lean, high-performance context
  - Faster API calls
  - Better model focus and recall
  - Agents that can sustain long tasks

  THE BUDGET ALLOCATION PROCESS:

  1. Reserve: What MUST be in context? (system prompt, essentials)
  2. Invest: What has high ROI? (examples, key tools)
  3. Minimize: Can this be compressed? (history, tool results)
  4. Defer: Can this wait until needed? (most data)
  5. Discard: Has this served its purpose? (processed tool results)
```

---

### The Context Engineering Checklist

Before each API call in a complex system, ask yourself:

```
  CONTEXT ENGINEERING CHECKLIST
  ================================

  SYSTEM PROMPT:
  [ ] Does it set identity, goals, and constraints clearly?
  [ ] Is it at the "right altitude"? (not too brittle, not too vague)
  [ ] Is it structured with clear sections?
  [ ] Are there instructions that no longer apply to this context?

  TOOLS:
  [ ] Does every tool serve this specific task?
  [ ] Are tool descriptions clear and non-overlapping?
  [ ] Can any tools be removed for this particular call?
  [ ] Are tool definitions as concise as possible?

  EXAMPLES:
  [ ] Are examples canonical (typical cases) not just edge cases?
  [ ] Are examples diverse enough to demonstrate range?
  [ ] Do examples match the actual task format?
  [ ] Are there too many examples (diminishing returns)?

  MESSAGE HISTORY:
  [ ] Has tool result clearing been applied where appropriate?
  [ ] Is the history approaching the effective limit?
  [ ] Has compaction been applied if needed?
  [ ] Are old, irrelevant turns included?

  RETRIEVED DATA:
  [ ] Is data retrieved just-in-time rather than pre-loaded?
  [ ] Are identifiers used instead of full content where possible?
  [ ] Is progressive disclosure being applied?
  [ ] Is critical data pre-loaded and everything else deferred?

  LONG-HORIZON MANAGEMENT:
  [ ] Are structured notes being maintained?
  [ ] Are sub-agents used for parallel workstreams?
  [ ] Is compaction scheduled before context fills completely?
```

---

### The Evolution of Context Engineering

As AI models improve, the specific techniques for context engineering will evolve. Better models may require less prescriptive engineering — they may be better at following vague instructions, handling larger contexts without rot, or compressing history themselves.

```
  HOW CONTEXT ENGINEERING EVOLVES WITH BETTER MODELS
  =====================================================

  CURRENT STATE (2025-2026):
  - Manual compaction decisions required
  - Careful tool subset selection needed
  - Explicit structure in system prompts essential
  - Context rot a significant concern at >70% full

  NEAR FUTURE:
  - Models may handle larger contexts with less rot
  - Automatic tool relevance filtering
  - Better internal summarization
  - But: context management remains critical

  LONG-TERM:
  - Models may manage their own context more autonomously
  - But: the fundamental n² constraint still applies
  - Human judgment on what matters stays valuable
  - The principles remain; the manual effort decreases

  WHAT NEVER CHANGES:
  +------------------------------------------+
  | Context is finite.                        |
  | Signal is more valuable than noise.       |
  | The model can only use what you give it.  |
  | Thoughtful curation always wins.          |
  +------------------------------------------+
```

---

### The Complete Decision Tree

```
  CONTEXT ENGINEERING MASTER DECISION TREE
  ==========================================

  NEW AGENT TASK
       |
       v
  How long will this task take?
       |
  +----+----+
  |         |
 Short    Long (multi-turn or multi-step)
  |         |
  v         v
Simple   What type of long task?
context      |
management   +----------+----------+
  |          |          |          |
  |     Iterative   Parallel   Open-ended
  |      dev/QA    research    exploration
  |          |          |          |
  |          v          v          v
  |      Structured  Sub-agent  Progressive
  |      note-taking  parallel   disclosure
  |          +          +          +
  |          |          |          |
  |          +----+-----+----------+
  |               |
  |               v
  |      Add compaction at
  |      ~60-70% window full
  |               |
  |               v
  What info does each step need?
               |
  +------------+------------+
  |                         |
Known in advance        Discovered during execution
  |                         |
  v                         v
Pre-load (small data)   Just-in-time retrieval
or RAG (large data)     with lightweight identifiers
               |
               v
  Are there many tools?
       |
  +----+----+
  |         |
 Few      Many
  |         |
  v         v
Include    Task-specific
all        subsets only
  |
  v
  Is context approaching ~60-70% full?
       |
  +----+----+
  |         |
  No        Yes
  |         |
  v         v
Continue   Apply compaction
            or spawn sub-agent
```

---

### A Final Note on the Craft

Context engineering is not a formula — it is a craft. The techniques in this tutorial give you tools, but judgment comes from practice. You will develop intuition for:
- When a system prompt is too detailed versus too sparse
- Which tool definitions genuinely help versus add noise
- When to compact versus when to soldier on
- How sub-agents should divide their work

The mental model to return to, always: **you are building a workspace for an incredibly capable but limited-memory intelligence**. Everything on that workspace should be there for a reason. Everything missing from the workspace is your responsibility, not the model's.

Build workspaces that are lean, informative, and purpose-built for the task at hand. That is context engineering.

---

## 9. Further Reading

### Anthropic Resources

- **Primary Source:** Anthropic Engineering Blog — "Effective context engineering for AI agents"
  - URL: https://www.anthropic.com/engineering/effective-context-engineering
  - The original blog post by Anthropic engineers that this tutorial synthesizes

- **Claude API Documentation:**
  - URL: https://docs.anthropic.com
  - Reference for system prompts, tool definitions, and API structure

- **Claude Code:**
  - URL: https://claude.ai/code
  - Anthropic's coding assistant, which implements many of the patterns described in this tutorial (CLAUDE.md pre-loading, just-in-time file retrieval, structured note-taking)

### Broader Background

- **Attention Is All You Need (2017)** — The original transformer paper that introduced the attention mechanism described in Section 3
  - The fundamental paper explaining why context windows are n² in complexity

- **Retrieval-Augmented Generation (RAG)** — Background on pre-inference retrieval
  - Search for "RAG overview" or "retrieval augmented generation tutorial" for accessible introductions

- **The Illustrated Transformer** by Jay Alammar
  - URL: http://jalammar.github.io/illustrated-transformer/
  - A visual, accessible explanation of how transformer models and attention mechanisms work

### Key Terms Glossary

```
  QUICK REFERENCE GLOSSARY
  =========================

  Term                  Definition
  ==================    ==========================================
  LLM                   Large Language Model. AI system trained
                        to generate text by predicting next tokens.

  Inference             One call to an LLM. The process of
                        generating a response from a model.

  Token                 The unit LLMs process. ~0.75 words each.
                        A 1,000-word essay is ~1,300 tokens.

  Context Window        The total tokens an LLM can see in one
                        inference call. Claude: 200,000 tokens.

  Context Engineering   The practice of curating the entire context
                        state for each model call. What to include,
                        in what form, and how much.

  Prompt Engineering    Writing effective instructions and prompts.
                        A subset of context engineering.

  Attention Budget      Mental model: treat tokens like a spending
                        budget. Every token "costs" attention.

  Context Rot           Performance degradation as context fills.
                        Model becomes less reliable near the limit.

  Few-Shot              Providing examples to demonstrate desired
                        behavior rather than just describing it.

  Tool / Function Call  A capability the LLM can request to use.
                        Your code executes it; LLM reads the result.

  RAG                   Retrieval-Augmented Generation. Pre-loading
                        relevant documents before API calls.

  Just-in-Time          Loading data only when the agent decides
  Retrieval             it needs it, not upfront.

  Progressive           Discovering context layer by layer —
  Disclosure            overview first, details when needed.

  Compaction            Summarizing a long conversation and
                        continuing with a fresh context.

  Agentic Memory /      Agent writes structured notes to external
  Structured Notes      storage; reads them back when needed.

  Sub-Agent             A specialized agent with its own context
                        window, spawned by a main orchestrating
                        agent for specific tasks.

  Main/Orchestrating    The central agent that coordinates sub-
  Agent                 agents and synthesizes their results.

  Signal-to-Noise       Ratio of useful information to irrelevant
  Ratio                 content in the context window.
```

---

*This tutorial was written in February 2026, based on Anthropic's engineering blog post on context engineering. The field evolves rapidly — core principles remain stable, but specific techniques and tool capabilities will continue to advance.*

*The most important thing you can take from this tutorial is not any specific technique, but the underlying mindset: context is a finite, valuable resource. Engineer it deliberately.*
