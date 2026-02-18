# Advanced Tool Use: Tool Search Tool & Tool Use Examples

## A Complete Tutorial for Beginners

---

## Table of Contents

1. [Background: What You Need to Know First](#1-background-what-you-need-to-know-first)
   - 1.1 [What Is Claude?](#11-what-is-claude)
   - 1.2 [What Is the Claude API?](#12-what-is-the-claude-api)
   - 1.3 [What Are Tools?](#13-what-are-tools)
   - 1.4 [What Are Tool Definitions?](#14-what-are-tool-definitions)
   - 1.5 [What Is the Context Window?](#15-what-is-the-context-window)
   - 1.6 [What Is MCP?](#16-what-is-mcp)
   - 1.7 [What Is Inference?](#17-what-is-inference)

2. [The Tool Overload Problem](#2-the-tool-overload-problem)
   - 2.1 [Modern Agents Need Many Tools](#21-modern-agents-need-many-tools)
   - 2.2 [The Token Math](#22-the-token-math)
   - 2.3 [The Two Failure Modes](#23-the-two-failure-modes)
   - 2.4 [The Squeezed Context Window](#24-the-squeezed-context-window)

3. [Tool Search Tool: What It Is](#3-tool-search-tool-what-it-is)
   - 3.1 [The Core Idea](#31-the-core-idea)
   - 3.2 [The Toolbox Analogy](#32-the-toolbox-analogy)
   - 3.3 [Traditional vs. Tool Search: Side by Side](#33-traditional-vs-tool-search-side-by-side)

4. [Tool Search Tool: Why It Matters](#4-tool-search-tool-why-it-matters)
   - 4.1 [The Token Savings](#41-the-token-savings)
   - 4.2 [The Accuracy Improvement](#42-the-accuracy-improvement)
   - 4.3 [Prompt Caching Preserved](#43-prompt-caching-preserved)

5. [Tool Search Tool: How It Works](#5-tool-search-tool-how-it-works)
   - 5.1 [Step-by-Step Flow](#51-step-by-step-flow)
   - 5.2 [The JSON Implementation](#52-the-json-implementation)
   - 5.3 [Configuring MCP Servers](#53-configuring-mcp-servers)
   - 5.4 [Search Algorithm Choices](#54-search-algorithm-choices)

6. [Tool Search Tool: When to Use (and When Not)](#6-tool-search-tool-when-to-use-and-when-not)
   - 6.1 [Use It When](#61-use-it-when)
   - 6.2 [Skip It When](#62-skip-it-when)
   - 6.3 [Decision Tree](#63-decision-tree)

7. [The Parameter Accuracy Problem](#7-the-parameter-accuracy-problem)
   - 7.1 [What JSON Schema Can and Cannot Express](#71-what-json-schema-can-and-cannot-express)
   - 7.2 [Walking Through the Ambiguity](#72-walking-through-the-ambiguity)
   - 7.3 [What Claude Is Left to Guess](#73-what-claude-is-left-to-guess)

8. [Tool Use Examples: What They Are](#8-tool-use-examples-what-they-are)
   - 8.1 [The Core Idea](#81-the-core-idea)
   - 8.2 [The Form-Filling Analogy](#82-the-form-filling-analogy)
   - 8.3 [Schema Alone vs. Schema Plus Examples](#83-schema-alone-vs-schema-plus-examples)

9. [Tool Use Examples: Why They Matter](#9-tool-use-examples-why-they-matter)
   - 9.1 [The Accuracy Numbers](#91-the-accuracy-numbers)
   - 9.2 [What Claude Learns That Schema Cannot Teach](#92-what-claude-learns-that-schema-cannot-teach)
   - 9.3 [The Anti-Pattern: Wordwall Descriptions](#93-the-anti-pattern-wordwall-descriptions)

10. [Tool Use Examples: How They Work](#10-tool-use-examples-how-they-work)
    - 10.1 [The Three Examples Unpacked](#101-the-three-examples-unpacked)
    - 10.2 [What Claude Infers From Each Example](#102-what-claude-infers-from-each-example)
    - 10.3 [The Complete JSON Implementation](#103-the-complete-json-implementation)
    - 10.4 [The Pattern Claude Discovers](#104-the-pattern-claude-discovers)

11. [Tool Use Examples: When to Use (and When Not)](#11-tool-use-examples-when-to-use-and-when-not)
    - 11.1 [Use Them When](#111-use-them-when)
    - 11.2 [Skip Them When](#112-skip-them-when)
    - 11.3 [Decision Tree](#113-decision-tree)

12. [Best Practices for Tool Use Examples](#12-best-practices-for-tool-use-examples)
    - 12.1 [Use Realistic Data](#121-use-realistic-data)
    - 12.2 [Show Variety](#122-show-variety)
    - 12.3 [Keep It Concise](#123-keep-it-concise)
    - 12.4 [Focus on Ambiguity](#124-focus-on-ambiguity)
    - 12.5 [Document Return Formats](#125-document-return-formats)

13. [How Everything Works Together](#13-how-everything-works-together)
    - 13.1 [The Three Features and Their Problems](#131-the-three-features-and-their-problems)
    - 13.2 [A Single Workflow Using All Three](#132-a-single-workflow-using-all-three)
    - 13.3 [The Combined API Call](#133-the-combined-api-call)

14. [Summary and Quick Reference](#14-summary-and-quick-reference)
    - 14.1 [Complete Mental Model](#141-complete-mental-model)
    - 14.2 [Quick Reference Table](#142-quick-reference-table)

15. [Further Reading](#15-further-reading)

---

## 1. Background: What You Need to Know First

This section builds every concept from zero. If you already know what Claude is, what the Claude API is, and what tools are, you can skim this section and jump to Section 2. But if any of those terms are unfamiliar, read carefully — each concept in this tutorial depends on the ones before it.

---

### 1.1 What Is Claude?

Claude is an AI model made by a company called Anthropic. You can think of Claude the same way you think of a very capable assistant who can read text, understand instructions, answer questions, write code, summarize documents, and reason through problems.

When you use Claude.ai in your browser, you are having a conversation with Claude. You type a message, Claude reads it, and Claude writes back a response.

```
  YOU                            CLAUDE
   │                               │
   │  "Summarize this report."     │
   │ ─────────────────────────►    │
   │                               │  reads your message,
   │                               │  generates a response
   │    ◄─────────────────────── ─ │
   │  "The report covers three     │
   │   main topics..."             │
   │                               │
```

Claude does not browse the internet on its own. It does not automatically run code. It does not look up your company's database. By default, it can only do one thing: read what you send it and write a response.

Everything in this tutorial is about how to make Claude more capable by giving it access to the outside world — through tools.

---

### 1.2 What Is the Claude API?

The Claude API (Application Programming Interface) is a way for software programs to talk to Claude — not just humans.

Instead of a person typing in a chat window, a developer's program sends an HTTP request (a structured message over the internet) to Anthropic's servers. Anthropic's servers run Claude, Claude processes the input, and the program receives Claude's response.

```
  DEVELOPER'S PROGRAM                  ANTHROPIC'S SERVERS
  (Python script, Node.js app,              (Claude)
   backend service, etc.)
          │                                     │
          │  POST /v1/messages                  │
          │  {                                  │
          │    "model": "claude-opus-4-6",      │
          │    "messages": [                    │
          │      {"role": "user",               │
          │       "content": "Hello!"}          │
          │    ]                                │
          │  }                                  │
          │ ──────────────────────────────►     │
          │                                     │  Claude reads the
          │                                     │  message and writes
          │                                     │  a response
          │  {                                  │
          │    "content": [                     │
          │      {"type": "text",               │
          │       "text": "Hello! How can       │
          │                I help you?"}        │
          │    ]                                │
          │  }                                  │
          │ ◄──────────────────────────────     │
          │                                     │
```

This is important to understand: when developers talk about "using Claude," they often mean their program calling the API — not a human typing in a chat window. The programs that do this are called "agents" when they take multi-step actions automatically.

---

### 1.3 What Are Tools?

By default, Claude can only read what you send it and write text back. But the real world requires doing things: looking up records in a database, posting messages to Slack, creating tickets in Jira, reading files from Google Drive, or pushing code to GitHub.

Tools are functions that Claude can call to interact with the outside world.

Here are some examples of tools:

```
  Tool Name           What It Does
  ─────────────────── ─────────────────────────────────────────────
  query_database      Run a SQL query and return rows
  send_slack_message  Post a message to a Slack channel
  create_github_pr    Open a pull request on GitHub
  search_jira         Search for Jira tickets by keyword
  read_file           Read the contents of a file
  send_email          Send an email to an address
  get_weather         Look up weather for a city
```

When Claude has access to tools, the conversation changes. Claude can now say "I need to look something up" and actually do it.

```
  YOU                         CLAUDE                   DATABASE
   │                            │                          │
   │  "How many orders did      │                          │
   │   we get last week?"       │                          │
   │ ─────────────────────►     │                          │
   │                            │  I'll query the          │
   │                            │  database...             │
   │                            │  ──────────────────────► │
   │                            │                          │  runs SQL
   │                            │                          │  query
   │                            │  ◄────────────────────── │
   │                            │  result: 247 orders      │
   │  "We received 247          │                          │
   │   orders last week."       │                          │
   │ ◄─────────────────────     │                          │
```

---

### 1.4 What Are Tool Definitions?

Tools do not magically appear in Claude's mind. For Claude to use a tool, the developer must describe the tool to Claude using a specific format called a **JSON schema**.

A tool definition tells Claude three things:

1. **What the tool is called** (the name)
2. **What it does** (the description)
3. **What inputs it needs** (the parameters, defined by a JSON schema)

Here is what a tool definition looks like:

```json
{
  "name": "send_slack_message",
  "description": "Send a message to a Slack channel or user",
  "input_schema": {
    "type": "object",
    "properties": {
      "channel": {
        "type": "string",
        "description": "The Slack channel ID or user ID to send to"
      },
      "message": {
        "type": "string",
        "description": "The message text to send"
      },
      "thread_ts": {
        "type": "string",
        "description": "Optional: timestamp of a message to reply to"
      }
    },
    "required": ["channel", "message"]
  }
}
```

This definition tells Claude:
- The tool is called `send_slack_message`
- It sends a message to Slack
- It requires `channel` and `message`, and optionally accepts `thread_ts`

The developer sends these tool definitions to the Claude API along with every conversation. Claude reads them and knows what tools are available.

---

### 1.5 What Is the Context Window?

The context window is the total set of text that Claude can "see" at any one moment. It is Claude's working memory.

Everything goes into the context window:
- The system prompt (instructions for how Claude should behave)
- The tool definitions (descriptions of every available tool)
- The conversation history (all the messages sent so far)
- Tool results (the output of any tools that have been called)

```
  ┌──────────────────────────────────────────────────────────────┐
  │                     CONTEXT WINDOW                           │
  │                  (Claude's working memory)                   │
  │                                                              │
  │  ┌──────────────────────────────────────────────────────┐   │
  │  │ SYSTEM PROMPT                                        │   │
  │  │ "You are a helpful assistant for Acme Corp..."       │   │
  │  │ (~2,000 tokens)                                      │   │
  │  └──────────────────────────────────────────────────────┘   │
  │                                                              │
  │  ┌──────────────────────────────────────────────────────┐   │
  │  │ TOOL DEFINITIONS                                     │   │
  │  │ { name: "send_slack_message", description: "...",   │   │
  │  │   input_schema: {...} }                              │   │
  │  │ { name: "create_jira_ticket", description: "...",   │   │
  │  │   input_schema: {...} }                              │   │
  │  │ ... (many more)                                      │   │
  │  │ (~55,000 tokens for a typical MCP setup)             │   │
  │  └──────────────────────────────────────────────────────┘   │
  │                                                              │
  │  ┌──────────────────────────────────────────────────────┐   │
  │  │ CONVERSATION HISTORY                                 │   │
  │  │ user: "Check if Alice's PR is ready to merge"       │   │
  │  │ assistant: <calls github.listPullRequests>           │   │
  │  │ tool_result: [{pr_id: 47, status: "approved", ...}] │   │
  │  │ assistant: "Yes, PR #47 is approved and ready."     │   │
  │  └──────────────────────────────────────────────────────┘   │
  │                                                              │
  └──────────────────────────────────────────────────────────────┘
```

The context window has a **finite size**. Modern Claude models support up to 200,000 tokens, but that sounds like a lot until you start filling it with tool definitions and tool results. A token is roughly 3/4 of a word, so 200,000 tokens is about 150,000 words — roughly the length of a long novel.

The critical insight is this: **context is a shared resource**. Every token used by tool definitions is a token not available for conversation history, tool results, or the actual work. And research shows that as context gets more crowded, Claude's performance degrades — a phenomenon sometimes called "context rot."

---

### 1.6 What Is MCP?

MCP stands for **Model Context Protocol**. It is a standard (a set of rules) for connecting AI models like Claude to external tools and data sources.

Before MCP, every developer who wanted to give Claude access to, say, GitHub had to write their own custom code for that integration. With MCP, tool providers can publish "MCP servers" — standardized packages that expose tools in a way any MCP-compatible AI can use.

Think of MCP like USB. Before USB, every device needed its own connector. USB standardized it so any USB device works with any USB port. MCP does the same for AI tools.

```
  WITHOUT MCP                         WITH MCP
  ─────────────                       ──────────
  Claude ──custom code──► GitHub      Claude ──MCP──► GitHub MCP Server
  Claude ──custom code──► Slack       Claude ──MCP──► Slack MCP Server
  Claude ──custom code──► Jira        Claude ──MCP──► Jira MCP Server
  Claude ──custom code──► Sentry      Claude ──MCP──► Sentry MCP Server

  Each integration is unique.         One protocol for all integrations.
  Hard to maintain.                   Easy to swap in new tools.
```

Each MCP server exposes a set of tools. The problem is that each server also comes with tool definitions — and those definitions consume tokens, as we will see in Section 2.

---

### 1.7 What Is Inference?

Inference is the process of Claude "thinking": reading all the tokens in the context window and generating a response.

Every time the Claude API is called, inference happens. Claude reads everything in the context window (system prompt, tool definitions, conversation history) and then writes its response, one token at a time.

```
  INFERENCE PASS
  ─────────────────────────────────────────────────────────────

  INPUT (everything Claude reads):
  ┌──────────────────────────────────────────────┐
  │ System prompt + Tool definitions             │
  │ + All conversation history so far            │
  │ + Any tool results returned                  │
  └──────────────────────────────────────────────┘
                      │
                      ▼
           ┌──────────────────┐
           │  Claude "thinks" │  ← This costs time and money
           │  (inference)     │     proportional to input size
           └──────────────────┘
                      │
                      ▼
  OUTPUT (what Claude writes):
  ┌──────────────────────────────────────────────┐
  │ A text response, OR a tool call request,    │
  │ OR both                                      │
  └──────────────────────────────────────────────┘
```

Inference has two costs:
1. **Time** — reading a large context takes longer
2. **Money** — the API charges based on input tokens (what Claude reads) and output tokens (what Claude writes)

This is why stuffing the context with unnecessary content is expensive and slow.

---

## 2. The Tool Overload Problem

Now that you understand the building blocks, let us look at the problem these features solve.

---

### 2.1 Modern Agents Need Many Tools

A modern AI agent for software development might need to:
- Read and write files on disk
- Query a database for application data
- Post updates to Slack channels
- Create and update GitHub pull requests
- File bug reports in Jira
- Check error logs in Sentry
- Monitor dashboards in Grafana
- Search log data in Splunk

That is eight different systems. Real enterprise agents connect to even more. And each system comes with multiple tools.

```
  TYPICAL ENTERPRISE AGENT TOOL LIBRARY
  ═══════════════════════════════════════════════════════════

  GitHub (35 tools):
    create_pull_request, merge_pull_request, list_issues,
    create_issue, close_issue, list_commits, get_file_content,
    create_branch, delete_branch, list_repositories,
    get_repository, fork_repository, star_repository,
    create_release, get_release, list_releases,
    add_comment, edit_comment, delete_comment,
    list_collaborators, add_collaborator, remove_collaborator,
    create_webhook, delete_webhook, get_workflow_runs,
    trigger_workflow, get_workflow_status, list_actions,
    ... (35 total)

  Slack (11 tools):
    send_message, send_dm, create_channel, archive_channel,
    invite_to_channel, list_channels, get_channel_history,
    search_messages, pin_message, set_topic, get_user_info

  Sentry (5 tools):
    list_issues, get_issue, resolve_issue, assign_issue,
    get_event_details

  Grafana (5 tools):
    get_dashboard, list_dashboards, query_datasource,
    create_annotation, get_alert_rules

  Splunk (2 tools):
    search_logs, get_saved_searches

  TOTAL: 58 tools
  ═══════════════════════════════════════════════════════════
```

---

### 2.2 The Token Math

Here is the painful reality. Every one of those 58 tools has a definition. Definitions include the name, description, and a JSON schema for every parameter. Some tools have many parameters with detailed descriptions. The token costs add up fast.

```
  TOKEN COST BY MCP SERVER
  ══════════════════════════════════════════════════════

  Server         Tools    Tokens      Visual
  ─────────────  ──────   ──────────  ────────────────
  GitHub           35     ~26,000     ██████████████
  Slack            11     ~21,000     ████████████
  Sentry            5      ~3,000     ██
  Grafana           5      ~3,000     ██
  Splunk            2      ~2,000     █
  ─────────────  ──────   ──────────  ────────────────
  SUBTOTAL         58     ~55,000     ████████████████████████████████

  Add Jira:
  Jira             30     ~17,000     ██████████
  ─────────────  ──────   ──────────  ────────────────
  TOTAL            88     ~72,000     ████████████████████████████████
                                      ████████████████████████████████
                                      ████████████████████████

  In real deployments, Anthropic has seen 134,000 tokens consumed
  by tool definitions alone before any conversation begins.

  That is 134,000 tokens of Claude's working memory used up
  before the user even says "Hello."
  ══════════════════════════════════════════════════════
```

And remember: this cost is paid on **every single inference pass**. Every time Claude needs to respond to anything — even a short clarifying question — it first has to read all 72,000 tokens of tool definitions.

---

### 2.3 The Two Failure Modes

Token bloat is not the only problem. Cramming 58 tools into the context causes two distinct accuracy failures.

**Failure Mode 1: Wrong Tool Selection**

When Claude sees 58 tool definitions at once, it must search through all of them mentally to decide which to use. This is harder than it sounds. Consider tools with similar names:

```
  SIMILAR TOOL NAMES — EASY TO CONFUSE
  ─────────────────────────────────────────────────
  notification-send-user
  notification-send-channel
  notification-send-broadcast

  message-send-direct
  message-send-group
  message-send-announcement

  create-ticket
  create-incident
  create-problem
  ─────────────────────────────────────────────────

  If Claude picks the wrong one, the tool call fails or
  produces unintended side effects (e.g., sending a
  notification to an entire channel instead of one user).
```

**Failure Mode 2: Incorrect Parameters**

Even when Claude picks the right tool, it may fill in parameters incorrectly. JSON schemas define what types are valid but cannot express what values mean, what format is expected, or what combinations make sense. (This is the problem that Tool Use Examples solve — covered in depth in Sections 7–11.)

---

### 2.4 The Squeezed Context Window

Let us visualize what happens to Claude's context window when it is loaded with 58 tool definitions.

```
  CONTEXT WINDOW: 200,000 TOKENS TOTAL
  ══════════════════════════════════════════════════════════════════

  WITH 88 TOOLS (72,000 tokens of definitions):

  ┌────────────────────────────────────────────────────────────┐
  │████████████████████████████████████████████████████████████│ System
  │████████████████████████████████████████████████████████████│ Prompt
  │████ (~2,000 tokens)                                        │
  ├────────────────────────────────────────────────────────────┤
  │████████████████████████████████████████████████████████████│
  │████████████████████████████████████████████████████████████│
  │████████████████████████████████████████████████████████████│
  │████████████████████████████████████████████████████████████│
  │████████████████████████████████████████████████████████████│
  │████████████████████████████████████████████████████████████│
  │████████████████████████████████████████████████████████████│
  │████████████████████████████████████████████████████████████│ Tool
  │████████████████████████████████████████████████████████████│ Definitions
  │████████████████████████████████████████████████████████████│ (~72,000
  │████████████████████████████████████████████████████████████│  tokens)
  │████████████████████████████████████████████████████████████│
  │████████████████████████████████████████████████████████████│
  │████████████████████████████████████████████████████████████│
  │████████████████████████████████████████████████████████████│
  │████████████████████████████████████████████████████████████│
  │████████████████████████████████████████████████████████████│
  │████████████████████████████████████████████████████████████│
  │████████████████████████████████████████████████████████████│
  ├────────────────────────────────────────────────────────────┤
  │                                                            │ Actual
  │  (remaining ~126,000 tokens for all actual work)           │ Work
  │                                                            │ Space
  └────────────────────────────────────────────────────────────┘

  37% of context gone before anything useful happens.
  And the 37% that's gone is filled with tools Claude
  probably won't use in this particular conversation.

  ══════════════════════════════════════════════════════════════════
```

This is the problem. And it gets worse: as Claude works through a complex task, tool results accumulate in the conversation history, further crowding the window. Eventually, either the context window fills up entirely (crashing the session) or early information gets "forgotten" because it is too far back in context.

---

## 3. Tool Search Tool: What It Is

---

### 3.1 The Core Idea

The Tool Search Tool is a tool that lets Claude search for other tools.

Instead of loading all tool definitions into context upfront, the developer marks most tools as "deferred" — meaning they are not loaded automatically. When Claude needs a tool during a conversation, it uses the Tool Search Tool to search for relevant tools by keyword. The matching tool definitions are then loaded into context, and Claude can use them.

```
  TRADITIONAL APPROACH              TOOL SEARCH APPROACH
  ──────────────────────            ──────────────────────

  At conversation start:            At conversation start:
  ┌────────────────────┐            ┌──────────────────────────────┐
  │ ALL 88 TOOLS       │            │ Tool Search Tool (~500 tokens)│
  │ loaded into        │            │ + 3-5 always-on tools         │
  │ context (~72K tok) │            │ Total: ~3,000 tokens          │
  └────────────────────┘            └──────────────────────────────┘
                                             │
  Then: user asks question.                  │ user asks question
                                             │
  Claude looks through all                   ▼
  88 tool definitions                  Claude searches:
  simultaneously.                      "github pull request"
                                             │
                                             ▼
                                    ┌──────────────────┐
                                    │ 3 GitHub tools   │
                                    │ loaded into      │
                                    │ context (~2K tok)│
                                    └──────────────────┘
                                             │
                                             ▼
                                    Claude uses the right tool.
```

The key insight: most conversations only need a small fraction of all available tools. A user asking about a Slack message does not need the 35 GitHub tools in context. A user asking about a GitHub PR does not need the 11 Slack tools.

---

### 3.2 The Toolbox Analogy

Imagine you are a carpenter. You own hundreds of tools: hammers, screwdrivers, chisels, saws, drills, levels, measuring tapes, clamps, planes, and more.

There are two ways you could work:

**Option A: Carry everything**
Before you start any job, you load every single tool into a giant bag and carry it to the worksite. You now have instant access to everything, but:
- The bag is enormously heavy
- Finding the right tool requires digging through everything
- Most tools go untouched

**Option B: Use a catalog**
You carry a small catalog of all your tools and a few essential tools (your hammer, tape measure, pencil). When you need something specific, you look it up in the catalog, note where it is in your storage van, and go fetch it.

The Tool Search Tool is the catalog. The "fetch" step takes a small amount of extra time, but the benefit of not carrying everything far outweighs the cost.

```
  TOOLBOX ANALOGY
  ══════════════════════════════════════════════════════════════

  Option A (Traditional):

  [carpenter] ──────────────────────────────────────► [worksite]
              carrying: ALL tools, ALL at once

              heavy bag, slow to search, most tools unused

  ──────────────────────────────────────────────────────────────

  Option B (Tool Search Tool):

  [carpenter] ──────────────────────────────────────► [worksite]
              carrying: catalog + 3 essential tools

              light load, fast to use essentials

  [carpenter] ──search catalog──► "I need a 3/8 chisel"
  [carpenter] ──go fetch──────────────────────────────► [van]
  [carpenter] ──return with chisel──► [worksite]

              small delay to fetch, but overall much faster
              because you're not constantly digging through
              hundreds of tools to find the one you need

  ══════════════════════════════════════════════════════════════
```

---

### 3.3 Traditional vs. Tool Search: Side by Side

Here is a side-by-side comparison of what happens at each step of a conversation.

```
  ╔═══════════════════════════════════╦═══════════════════════════════════╗
  ║  TRADITIONAL APPROACH             ║  TOOL SEARCH APPROACH             ║
  ╠═══════════════════════════════════╬═══════════════════════════════════╣
  ║  SETUP                            ║  SETUP                            ║
  ║  Developer sends API call with    ║  Developer sends API call with    ║
  ║  ALL 88 tool definitions.         ║  Tool Search Tool + 3 always-on   ║
  ║                                   ║  tools. Other 85 marked deferred. ║
  ╠═══════════════════════════════════╬═══════════════════════════════════╣
  ║  INITIAL CONTEXT                  ║  INITIAL CONTEXT                  ║
  ║  System prompt: ~2K tokens        ║  System prompt: ~2K tokens        ║
  ║  Tool definitions: ~72K tokens    ║  Tool Search Tool: ~500 tokens    ║
  ║  ─────────────────────────────    ║  Always-on tools: ~2K tokens      ║
  ║  Total overhead: ~74K tokens      ║  ─────────────────────────────    ║
  ║                                   ║  Total overhead: ~4.5K tokens     ║
  ╠═══════════════════════════════════╬═══════════════════════════════════╣
  ║  USER SAYS:                       ║  USER SAYS:                       ║
  ║  "Review PR #142 for me."         ║  "Review PR #142 for me."         ║
  ╠═══════════════════════════════════╬═══════════════════════════════════╣
  ║  CLAUDE'S FIRST STEP:             ║  CLAUDE'S FIRST STEP:             ║
  ║  Mentally scans all 88 tools,     ║  Calls tool_search_tool_regex     ║
  ║  selects github.getPullRequest.   ║  with query: "github pull request"║
  ║                                   ║  Gets back: 3 matching tools      ║
  ║                                   ║  Those 3 tools loaded into context║
  ╠═══════════════════════════════════╬═══════════════════════════════════╣
  ║  ACCURACY                         ║  ACCURACY                         ║
  ║  Confused by 85 irrelevant tools  ║  Context has only the 3 GitHub    ║
  ║  with similar names.              ║  tools needed. Clear choice.      ║
  ║  Opus 4: 49% accuracy             ║  Opus 4: 74% accuracy             ║
  ╚═══════════════════════════════════╩═══════════════════════════════════╝
```

---

## 4. Tool Search Tool: Why It Matters

---

### 4.1 The Token Savings

The numbers are striking. Here is the detailed math from Anthropic's internal data.

```
  TOKEN COMPARISON
  ══════════════════════════════════════════════════════════════════

  TRADITIONAL APPROACH:
  ┌─────────────────────────────────────────────────────────────┐
  │ System prompt                             ~2,000 tokens     │
  │ All tool definitions (88 tools)          ~72,000 tokens     │
  │ Conversation history (initial)            ~3,000 tokens     │
  │                                          ──────────────     │
  │ Total at start of conversation           ~77,000 tokens     │
  └─────────────────────────────────────────────────────────────┘

  TOOL SEARCH APPROACH:
  ┌─────────────────────────────────────────────────────────────┐
  │ System prompt                             ~2,000 tokens     │
  │ Tool Search Tool itself                     ~500 tokens     │
  │ Always-on tools (3-5 essentials)          ~2,000 tokens     │
  │ Conversation history (initial)            ~3,000 tokens     │
  │ Discovered tools (3-5 per search)         ~1,200 tokens     │
  │                                          ──────────────     │
  │ Total at start of conversation            ~8,700 tokens     │
  └─────────────────────────────────────────────────────────────┘

  SAVINGS:
  77,000 - 8,700 = 68,300 tokens saved
  68,300 / 77,000 = 88.7% reduction

  Anthropic reports ~85% token reduction in practice.

  VISUAL COMPARISON:

  Traditional:  ████████████████████████████████████████ 77K
  Tool Search:  █████ 8.7K

  ══════════════════════════════════════════════════════════════════
```

This 85% reduction has three concrete benefits:

1. **Lower cost** — the API charges per token, so 85% fewer tokens in the initial context means 85% lower cost on that portion of the bill.

2. **More room for actual work** — with 68,000 tokens freed up, there is much more space for conversation history, tool results, and complex reasoning.

3. **Better performance** — a less crowded context window means Claude's "attention" is more focused. It is not wading through 85 irrelevant tool descriptions to find the relevant ones.

---

### 4.2 The Accuracy Improvement

Less context clutter translates directly to better tool selection. Here are the results from Anthropic's internal MCP evaluations:

```
  ACCURACY IMPROVEMENT WITH TOOL SEARCH TOOL
  ══════════════════════════════════════════════════════════

  Claude Opus 4:

  Traditional:  ████████████████████████ 49%
  Tool Search:  █████████████████████████████████████ 74%
  Improvement:  +25 percentage points (+51% relative improvement)

  Claude Opus 4.5:

  Traditional:  ████████████████████████████████████████ 79.5%
  Tool Search:  ████████████████████████████████████████████ 88.1%
  Improvement:  +8.6 percentage points (+11% relative improvement)

  ══════════════════════════════════════════════════════════

  Why does accuracy improve?

  ┌─────────────────────────────────────────────────────────┐
  │ TRADITIONAL                                             │
  │                                                         │
  │ Claude sees: notification-send-user                     │
  │              notification-send-channel   ← which one?   │
  │              notification-send-broadcast                │
  │              message-send-direct                        │
  │              message-send-group          ← and these?   │
  │              ... (83 more tools)                        │
  │                                                         │
  │ Confusion is high. Wrong selection is common.           │
  └─────────────────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────────────────┐
  │ TOOL SEARCH TOOL                                        │
  │                                                         │
  │ Claude searches: "send notification user"               │
  │ Claude sees: notification-send-user   ← clearly the one │
  │              (2 other close matches)                    │
  │                                                         │
  │ Context is focused. Right selection is obvious.         │
  └─────────────────────────────────────────────────────────┘
```

---

### 4.3 Prompt Caching Preserved

There is an additional technical benefit worth understanding: **prompt caching**.

When developers make many API calls with the same system prompt, Anthropic can cache (store) the processed version of that prompt so it does not need to be re-processed on every call. This saves cost and time. But caching only works if the prompt does not change between calls.

With traditional tool loading, tool definitions are part of the prompt. Every time tool results are added to the conversation, the full prompt (including all 72,000 tokens of tool definitions) would need to change — breaking the cache.

With the Tool Search Tool, deferred tools are not in the initial prompt at all. The system prompt and always-on tools stay constant and remain cacheable. Tool definitions only get added to context after a search, and that addition does not break the cache for the core prompt.

```
  PROMPT CACHING BEHAVIOR
  ══════════════════════════════════════════════════════════

  TRADITIONAL APPROACH:

  Call 1:  [System Prompt + 72K tool defs + msg 1]
  Call 2:  [System Prompt + 72K tool defs + msg 1 + result + msg 2]
           ↑ Prompt has changed → cache MISS → re-process 72K tokens
  Call 3:  [System Prompt + 72K tool defs + msg 1 + ... + msg 3]
           ↑ Prompt has changed → cache MISS → re-process 72K tokens

  Cache is broken on every turn.

  ──────────────────────────────────────────────────────────

  TOOL SEARCH APPROACH:

  Call 1:  [System Prompt + ~500 tok Tool Search + msg 1]
            ↑ This part stays the same every call → CACHEABLE
  Call 2:  [System Prompt + ~500 tok Tool Search + msg 1 + result + msg 2]
            ↑ Core prompt unchanged → cache HIT → fast + cheap
  Call 3:  Same core → cache HIT every time

  Cache works perfectly. Every call benefits from caching.

  ══════════════════════════════════════════════════════════
```

---

## 5. Tool Search Tool: How It Works

Let us walk through the mechanics step by step, including the exact JSON you would send to the API.

---

### 5.1 Step-by-Step Flow

Here is the complete sequence of events when Tool Search Tool is active.

```
  TOOL SEARCH TOOL: COMPLETE FLOW
  ══════════════════════════════════════════════════════════════════════

  DEVELOPER                    ANTHROPIC API                    YOUR TOOLS
  (your code)                  (Claude)                         (databases,
                                                                 GitHub, Slack)
       │                            │                                │
  ─────┼────────────────────────────┼────────────────────────────────┼─────
  [1]  │                            │                                │
       │ Send API call with:         │                                │
       │  - Tool Search Tool         │                                │
       │  - 3 always-on tools        │                                │
       │  - 85 deferred tools        │                                │
       │  - User message             │                                │
       │ ──────────────────────────► │                                │
       │                            │                                │
  ─────┼────────────────────────────┼────────────────────────────────┼─────
  [2]  │                            │                                │
       │                            │ Claude's context contains:     │
       │                            │  - System prompt               │
       │                            │  - Tool Search Tool (~500 tok) │
       │                            │  - 3 always-on tools (~2K tok) │
       │                            │  - User message                │
       │                            │ (85 deferred tools NOT visible)│
       │                            │                                │
  ─────┼────────────────────────────┼────────────────────────────────┼─────
  [3]  │                            │                                │
       │                            │ Claude decides it needs to     │
       │                            │ find GitHub tools.             │
       │                            │ Claude calls:                  │
       │                            │   tool_search_tool_regex(      │
       │                            │     query: "github pull request"│
       │                            │   )                            │
       │                            │                                │
  ─────┼────────────────────────────┼────────────────────────────────┼─────
  [4]  │                            │                                │
       │                            │ API searches all deferred      │
       │                            │ tools using regex pattern.     │
       │                            │ Matches found:                 │
       │                            │   - github.createPullRequest   │
       │                            │   - github.getPullRequest      │
       │                            │   - github.mergePullRequest    │
       │                            │                                │
       │                            │ These 3 definitions ADDED      │
       │                            │ to Claude's context (~2K tok)  │
       │                            │                                │
  ─────┼────────────────────────────┼────────────────────────────────┼─────
  [5]  │                            │                                │
       │                            │ Claude now sees the 3 GitHub   │
       │                            │ PR tools clearly and selects   │
       │                            │ github.getPullRequest.         │
       │                            │                                │
       │ ◄────────────────────────── │                                │
       │ Response: tool_use {        │                                │
       │   name: "github.getPR",     │                                │
       │   input: {pr_number: 142}   │                                │
       │ }                           │                                │
       │                            │                                │
  ─────┼────────────────────────────┼────────────────────────────────┼─────
  [6]  │                            │                                │
       │ Call GitHub API... ─────────────────────────────────────── ► │
       │ ◄────────────────────────────────────────────────────────── │
       │ Return result to API:       │                                │
       │   tool_result: {pr data}    │                                │
       │ ──────────────────────────► │                                │
       │                            │                                │
  ─────┼────────────────────────────┼────────────────────────────────┼─────
  [7]  │                            │                                │
       │                            │ Claude reads the PR data and   │
       │                            │ generates a response for user. │
       │ ◄────────────────────────── │                                │
       │ "PR #142 is from Alice..."  │                                │
       │                            │                                │
  ══════════════════════════════════════════════════════════════════════
```

The key difference from traditional tool calling: Step [4] is new. The search step adds a small amount of latency but saves thousands of tokens and dramatically improves accuracy.

---

### 5.2 The JSON Implementation

Here is the exact JSON you would include in your API call to enable the Tool Search Tool.

```json
{
  "model": "claude-opus-4-6",
  "max_tokens": 4096,
  "tools": [

    // Step 1: Include the Tool Search Tool itself
    // This is a built-in tool provided by Anthropic
    {
      "type": "tool_search_tool_regex_20251119",
      "name": "tool_search_tool_regex"
    },

    // Step 2: Always-on tools (loaded immediately, not deferred)
    // These are your 3-5 most commonly used tools
    {
      "name": "get_current_user",
      "description": "Get information about the currently authenticated user",
      "input_schema": {
        "type": "object",
        "properties": {},
        "required": []
      }
      // No "defer_loading" field = loaded immediately
    },

    // Step 3: Deferred tools (NOT loaded upfront, discovered on-demand)
    {
      "name": "github.createPullRequest",
      "description": "Create a new pull request in a GitHub repository",
      "input_schema": {
        "type": "object",
        "properties": {
          "repo": { "type": "string" },
          "title": { "type": "string" },
          "body": { "type": "string" },
          "head": { "type": "string" },
          "base": { "type": "string" }
        },
        "required": ["repo", "title", "head", "base"]
      },
      "defer_loading": true    // <-- This is the key flag
    },

    {
      "name": "github.getPullRequest",
      "description": "Get details of an existing pull request",
      "input_schema": {
        "type": "object",
        "properties": {
          "repo": { "type": "string" },
          "pr_number": { "type": "integer" }
        },
        "required": ["repo", "pr_number"]
      },
      "defer_loading": true    // <-- Also deferred
    },

    // ... 83 more deferred tools ...

    {
      "name": "slack.sendMessage",
      "description": "Send a message to a Slack channel",
      "input_schema": { "...": "..." },
      "defer_loading": true
    }
  ],
  "messages": [
    { "role": "user", "content": "Review PR #142 for me." }
  ]
}
```

Notice: `defer_loading: true` is the only change required to make a tool deferred. It is a single field addition. All existing tool definitions work as-is; you just add this one flag.

---

### 5.3 Configuring MCP Servers

If you are using MCP servers instead of manually defined tools, the configuration looks slightly different. Here you can defer an entire server's worth of tools while keeping specific high-use tools always loaded.

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "google-drive",

  // Default: defer everything in this server
  "default_config": {
    "defer_loading": true
  },

  // Exceptions: specific tools to keep always loaded
  "configs": {
    "search_files": {
      "defer_loading": false    // This one tool stays always-on
    }
  }
}
```

This configuration defers all Google Drive tools EXCEPT `search_files`, which stays loaded. This makes sense if `search_files` is used in nearly every session (perhaps to find the document to work on), while other Drive operations (sharing, converting, organizing) are rarely needed.

```
  MCP TOOLSET CONFIGURATION LOGIC
  ══════════════════════════════════════════════════════════

  google-drive MCP server has 12 tools:

  search_files           → defer_loading: false  (always loaded)
  create_file            → defer_loading: true   (from default)
  delete_file            → defer_loading: true   (from default)
  rename_file            → defer_loading: true   (from default)
  share_file             → defer_loading: true   (from default)
  get_file_content       → defer_loading: true   (from default)
  update_file_content    → defer_loading: true   (from default)
  move_file              → defer_loading: true   (from default)
  copy_file              → defer_loading: true   (from default)
  create_folder          → defer_loading: true   (from default)
  list_folder_contents   → defer_loading: true   (from default)
  get_file_metadata      → defer_loading: true   (from default)

  Result at session start:
    search_files loaded:           ~800 tokens
    Other 11 tools NOT loaded:        0 tokens
    Saving ~8,000 tokens on this
    one server alone.

  ══════════════════════════════════════════════════════════
```

---

### 5.4 Search Algorithm Choices

The Tool Search Tool is not limited to one search algorithm. Anthropic provides two built-in options, and you can also implement your own.

```
  SEARCH ALGORITHM OPTIONS
  ══════════════════════════════════════════════════════════════════

  OPTION 1: Regex (built-in)
  ──────────────────────────
  Type: "tool_search_tool_regex_20251119"

  How it works: Pattern matching against tool names and descriptions.
  Good for: Simple, predictable search terms. Fast.
  Example: Query "github pull" matches any tool with "github" AND "pull"
           in its name or description.

  Best when: Tools have clear, descriptive names. Most use cases.

  ──────────────────────────────────────────────────────────────────

  OPTION 2: BM25 (built-in)
  ──────────────────────────
  Type: "tool_search_tool_bm25_20251119"

  How it works: BM25 is a ranking algorithm (the same family used by
  search engines like Elasticsearch). It considers how often a term
  appears in a document versus how common it is across all documents.
  Good for: More nuanced relevance ranking when tools have long
  descriptions with overlapping vocabulary.

  Best when: Large tool libraries with semantically similar descriptions.

  ──────────────────────────────────────────────────────────────────

  OPTION 3: Custom (you implement it)
  ────────────────────────────────────
  You can implement your own search tool using any strategy:
  - Embedding-based semantic search (finds tools by meaning, not just words)
  - Database lookup
  - Graph-based relationship search

  Best when: You need very high accuracy, have specialized tool naming
  conventions, or want to leverage existing search infrastructure.

  ══════════════════════════════════════════════════════════════════
```

For most developers, the regex option is a fine starting point. It is simple, fast, and works well when tools have descriptive names. If you find Claude is missing tools because it searches with different vocabulary than your tool descriptions use, upgrade to BM25 or embedding-based search.

---

## 6. Tool Search Tool: When to Use (and When Not)

The Tool Search Tool adds a search step before tool invocation. This adds a small amount of latency. The question is whether the benefits outweigh that cost.

---

### 6.1 Use It When

```
  STRONG INDICATORS TO USE TOOL SEARCH TOOL
  ══════════════════════════════════════════════════════════

  1. MANY TOOLS (10 or more)
     ─────────────────────────
     If you have 10+ tools, the search step's latency is more
     than offset by better accuracy and fewer failed tool calls
     that require retries.

  2. HEAVY TOKEN COST (>10K tokens in definitions)
     ─────────────────────────────────────────────
     10,000 tokens is roughly the point where context savings
     outweigh search overhead. Check your tool definitions'
     total token count.

  3. ACCURACY PROBLEMS
     ──────────────────
     If Claude is already selecting wrong tools or calling
     tools with wrong parameters frequently, Tool Search Tool
     can help because it narrows the choice set.

  4. MCP MULTI-SERVER SETUPS
     ─────────────────────────
     Any setup with 2+ MCP servers is almost certainly above
     the 10K token threshold and benefits from deferral.

  5. INFREQUENT TOOL USE
     ─────────────────────
     If most tools are used rarely (only in specific scenarios),
     deferring them saves tokens on all the sessions that do
     not need them.

  ══════════════════════════════════════════════════════════
```

---

### 6.2 Skip It When

```
  INDICATORS TO SKIP TOOL SEARCH TOOL
  ══════════════════════════════════════════════════════════

  1. SMALL TOOL LIBRARY (<10 tools)
     ─────────────────────────────────
     With fewer than 10 tools, the overhead of a search step
     is not worth it. The context cost is small and Claude
     can easily track all tools.

  2. ALL TOOLS USED FREQUENTLY
     ─────────────────────────────
     If Claude needs tool X in 80%+ of sessions, defer_loading
     adds a search step every time for no benefit. Keep X always
     loaded.

  3. COMPACT DEFINITIONS
     ─────────────────────
     If each tool definition is very short (minimal parameters,
     brief descriptions), the total token cost may be low enough
     that search overhead is not justified.

  ══════════════════════════════════════════════════════════
```

---

### 6.3 Decision Tree

Use this tree to decide whether to use the Tool Search Tool.

```
  TOOL SEARCH TOOL DECISION TREE
  ══════════════════════════════════════════════════════════════════

  START
    │
    ▼
  How many tools do you have?
    │
    ├─── Less than 10 ──────────────────────────────────► SKIP IT
    │                                                     Small library,
    │                                                     search overhead
    │                                                     not worth it.
    │
    └─── 10 or more ────────────────────────────────────►
                                                          │
                                                          ▼
                                             What is the total token cost
                                             of all tool definitions?
                                                          │
                                             ┌────────────┴───────────┐
                                             │                        │
                                          < 10K tokens            > 10K tokens
                                             │                        │
                                             ▼                        ▼
                                    Are you experiencing        USE IT
                                    accuracy problems?          Clear benefit.
                                             │
                                    ┌────────┴────────┐
                                    │                 │
                                   No               Yes
                                    │                 │
                                    ▼                 ▼
                             Are all tools        USE IT
                             used frequently?     Accuracy alone
                                    │             justifies it.
                               ┌────┴────┐
                               │         │
                              Yes        No
                               │         │
                               ▼         ▼
                           SKIP IT    USE IT
                           No benefit, Deferred tools
                           search adds save tokens on
                           overhead   sessions where
                           only.      they're unused.

  ══════════════════════════════════════════════════════════════════
```

---

## 7. The Parameter Accuracy Problem

The Tool Search Tool solves the problem of finding the right tool. But even after Claude selects the correct tool, it still needs to fill in the parameters correctly. This is a separate, equally important problem.

---

### 7.1 What JSON Schema Can and Cannot Express

JSON Schema is the language used to define tool parameters. It is excellent at defining **structure**: what fields exist, what types they are, which ones are required, and what values are allowed.

But JSON Schema is poor at expressing **usage patterns**: how to format values, what combinations of fields make sense together, and what conventions the API expects.

```
  JSON SCHEMA: WHAT IT TELLS CLAUDE
  ══════════════════════════════════════════════════════════════════

  WHAT SCHEMA CAN EXPRESS:
  ┌─────────────────────────────────────────────────────────────┐
  │ "due_date" is a string                                      │
  │ "priority" must be one of: low, medium, high, critical      │
  │ "reporter" is an object                                     │
  │ "reporter.id" is a string                                   │
  │ "reporter.contact.email" is a string                        │
  │ "title" is required                                         │
  │ "escalation.level" is an integer                            │
  └─────────────────────────────────────────────────────────────┘

  WHAT SCHEMA CANNOT EXPRESS:
  ┌─────────────────────────────────────────────────────────────┐
  │ "due_date" should use format: "2024-11-06" (YYYY-MM-DD)     │
  │   NOT "Nov 6, 2024"                                         │
  │   NOT "11/06/2024"                                          │
  │   NOT "2024-11-06T00:00:00Z"                                │
  │                                                             │
  │ "reporter.id" should follow pattern: "USR-XXXXX"            │
  │   NOT a UUID                                                │
  │   NOT just a number                                         │
  │                                                             │
  │ "reporter.contact" should only be populated for critical    │
  │   issues, not for routine feature requests                  │
  │                                                             │
  │ "escalation.level" of 2 + "priority" of "critical" go      │
  │   together; routine tasks have no escalation at all         │
  │                                                             │
  │ "labels" should use kebab-case: "feature-request"           │
  │   NOT "Feature Request" or "featureRequest"                 │
  └─────────────────────────────────────────────────────────────┘

  ══════════════════════════════════════════════════════════════════
```

These are the gaps that cause Claude to generate malformed tool calls: calls that are technically valid JSON but produce errors or incorrect behavior when they hit your API.

---

### 7.2 Walking Through the Ambiguity

Let us look at a realistic tool definition for a support ticket system and identify every point of ambiguity.

```json
{
  "name": "create_ticket",
  "description": "Create a support ticket",
  "input_schema": {
    "type": "object",
    "properties": {
      "title": {
        "type": "string",
        "description": "Title of the ticket"
      },
      "priority": {
        "type": "string",
        "enum": ["low", "medium", "high", "critical"]
      },
      "labels": {
        "type": "array",
        "items": { "type": "string" }
      },
      "reporter": {
        "type": "object",
        "properties": {
          "id": { "type": "string" },
          "name": { "type": "string" },
          "contact": {
            "type": "object",
            "properties": {
              "email": { "type": "string" },
              "phone": { "type": "string" }
            }
          }
        }
      },
      "due_date": { "type": "string" },
      "escalation": {
        "type": "object",
        "properties": {
          "level": { "type": "integer" },
          "notify_manager": { "type": "boolean" },
          "sla_hours": { "type": "integer" }
        }
      }
    },
    "required": ["title"]
  }
}
```

Now let us map out every question a reasonable developer would have when filling this in:

```
  AMBIGUITIES IN THE CREATE_TICKET SCHEMA
  ══════════════════════════════════════════════════════════════════

  FIELD: due_date (type: "string")
  ┌─────────────────────────────────────────────────────────────┐
  │ QUESTION: What format?                                      │
  │                                                             │
  │ "2024-11-06"          ← ISO date                           │
  │ "Nov 6, 2024"         ← Human readable                     │
  │ "11/06/2024"          ← US format                          │
  │ "2024-11-06T00:00:00Z"← ISO datetime                       │
  │ "in 3 days"           ← Relative                           │
  │                                                             │
  │ All are valid strings. Schema gives no clue.                │
  └─────────────────────────────────────────────────────────────┘

  FIELD: reporter.id (type: "string")
  ┌─────────────────────────────────────────────────────────────┐
  │ QUESTION: What pattern?                                     │
  │                                                             │
  │ "USR-12345"           ← Prefixed ID                        │
  │ "12345"               ← Numeric                            │
  │ "user_12345"          ← Underscore                         │
  │ "a1b2c3d4-e5f6-..."   ← UUID                               │
  │ "jane.smith"          ← Username                           │
  │                                                             │
  │ All are valid strings. Schema gives no clue.                │
  └─────────────────────────────────────────────────────────────┘

  FIELD: reporter.contact (type: object, optional)
  ┌─────────────────────────────────────────────────────────────┐
  │ QUESTION: When should this be populated?                    │
  │                                                             │
  │ Always?                                                     │
  │ Only for critical issues?                                   │
  │ Only for external reporters?                                │
  │ Only when escalation is active?                             │
  │ Never unless explicitly requested?                          │
  │                                                             │
  │ Schema says it's optional. Gives no guidance on when.       │
  └─────────────────────────────────────────────────────────────┘

  FIELD: labels (type: array of strings)
  ┌─────────────────────────────────────────────────────────────┐
  │ QUESTION: What format are label strings?                    │
  │                                                             │
  │ "feature-request"     ← kebab-case                         │
  │ "Feature Request"     ← Title Case                         │
  │ "feature_request"     ← snake_case                         │
  │ "featureRequest"      ← camelCase                          │
  │                                                             │
  │ Schema says array of strings. Format undefined.             │
  └─────────────────────────────────────────────────────────────┘

  FIELD: escalation (type: object, optional)
  ┌─────────────────────────────────────────────────────────────┐
  │ QUESTION: How does this relate to priority?                 │
  │                                                             │
  │ Should all critical tickets have escalation?                │
  │ Does escalation.level 1 vs. 2 mean different things?        │
  │ What is a reasonable sla_hours value?                       │
  │ Should notify_manager always be true when level >= 2?       │
  │                                                             │
  │ Schema defines structure. Semantics are completely unclear.  │
  └─────────────────────────────────────────────────────────────┘

  ══════════════════════════════════════════════════════════════════
```

---

### 7.3 What Claude Is Left to Guess

Without examples, Claude must make educated guesses for every one of these ambiguities. Each guess introduces a probability of being wrong. In a complex tool with 6+ parameters, those probabilities compound.

```
  COMPOUNDING PARAMETER ERRORS
  ══════════════════════════════════════════════════════════════════

  Assume Claude guesses correctly on each parameter with 90% accuracy.

  For a tool with 6 parameters:

  P(all correct) = 0.90 × 0.90 × 0.90 × 0.90 × 0.90 × 0.90
                 = 0.90^6
                 = 0.531 = 53.1% chance of a perfect call

  That means nearly HALF of complex tool calls have at least one
  parameter error — even when each individual parameter is usually
  correct.

  This matches Anthropic's internal data:
  Without examples: 72% accuracy on complex parameter handling
  With examples:    90% accuracy on complex parameter handling

  Each example reduces the ambiguity at each parameter,
  pushing individual accuracy up and compound accuracy up
  significantly.

  ══════════════════════════════════════════════════════════════════
```

---

## 8. Tool Use Examples: What They Are

---

### 8.1 The Core Idea

Tool Use Examples are sample tool calls embedded directly in tool definitions. Instead of only describing parameters in abstract JSON Schema terms, you show Claude concrete, complete examples of what a valid tool call looks like.

The field is called `input_examples`, and it contains an array of example input objects — one for each usage pattern you want to demonstrate.

```
  JSON SCHEMA ALONE                  JSON SCHEMA + INPUT EXAMPLES
  ─────────────────────              ──────────────────────────────

  "due_date": {                      "due_date": {
    "type": "string",                  "type": "string",
    "description": "Due date"          "description": "Due date"
  }                                  }

  Claude knows:                      Claude knows:
  - It's a string                    - It's a string
  - It's for a date                  - It's for a date
                                     - Format is YYYY-MM-DD
  Claude guesses:                      (from "2024-11-06" in example)
  "November 6" ← wrong
                                     Claude generates:
                                     "2024-11-06" ← correct
```

---

### 8.2 The Form-Filling Analogy

Imagine you are new to a company and you need to fill out an expense report form for the first time. You receive the form with blank fields:

```
  BLANK FORM (JSON Schema equivalent):
  ┌─────────────────────────────────────────────────────┐
  │ EXPENSE REPORT                                      │
  │                                                     │
  │ Date: _______________  (required, string)            │
  │ Amount: _____________  (required, number)            │
  │ Category: ___________  (optional, string)           │
  │ Vendor ID: __________  (optional, string)           │
  │ Project code: _______  (optional, string)           │
  │ Receipt attached: ___  (optional, boolean)          │
  │ Manager approval: ___  (optional, boolean)          │
  └─────────────────────────────────────────────────────┘
```

You have questions:
- What format is the date? MM/DD/YYYY? YYYY-MM-DD? Month name?
- Is the amount in dollars or the local currency?
- What are the valid category values?
- Is "Vendor ID" an internal code or the vendor's tax ID?
- When is manager approval required?

Now imagine your colleague shows you three completed forms:

```
  COMPLETED EXAMPLES (Tool Use Examples equivalent):
  ┌─────────────────────────────────────────────────────┐
  │ Example 1 (large purchase with travel):             │
  │ Date: 2024-11-06          ← YYYY-MM-DD format       │
  │ Amount: 847.50            ← USD, decimal okay        │
  │ Category: travel-airfare  ← kebab-case              │
  │ Vendor ID: VND-AA-0042    ← VND-XX-XXXX pattern     │
  │ Project code: PROJ-2024-Q4                          │
  │ Receipt attached: true    ← always true >$100       │
  │ Manager approval: true    ← true for >$500          │
  └─────────────────────────────────────────────────────┘
  ┌─────────────────────────────────────────────────────┐
  │ Example 2 (small office supply):                    │
  │ Date: 2024-10-15                                    │
  │ Amount: 24.99                                       │
  │ Category: office-supplies                           │
  │ Vendor ID: VND-AM-0001                              │
  │ Receipt attached: true                              │
  │ (manager approval omitted — not needed under $100)  │
  └─────────────────────────────────────────────────────┘
  ┌─────────────────────────────────────────────────────┐
  │ Example 3 (tiny purchase, no receipt):              │
  │ Date: 2024-09-30                                    │
  │ Amount: 4.50                                        │
  │ Category: meals                                     │
  │ (receipt and manager approval omitted — minimal)    │
  └─────────────────────────────────────────────────────┘
```

With these examples, you immediately understand every convention: date format, amount format, ID patterns, category naming, and when to include optional fields. The examples taught you what the blank form could never express.

That is exactly what `input_examples` does for Claude.

---

### 8.3 Schema Alone vs. Schema Plus Examples

```
  SCHEMA ALONE                    SCHEMA + EXAMPLES
  ════════════════════════════    ═══════════════════════════════════

  What Claude knows:              What Claude knows:

  title:    string (required)     title:    string (required)
  priority: enum [low, medium,    priority: enum [low, medium,
            high, critical]                 high, critical]
  labels:   array of strings      labels:   array of strings,
                                            format: "kebab-case"
                                            e.g., ["bug", "auth"]
  reporter: object                reporter: object,
    id:     string                  id:     follows "USR-XXXXX" pattern
    name:   string                  name:   full name
    contact: object (optional)      contact: only for critical issues
  due_date: string                due_date: YYYY-MM-DD format
  escalation: object (optional)   escalation: only for critical,
                                              level 2, sla_hours 4

  Ambiguities: 7                  Ambiguities: 0
  Correct call rate: ~72%         Correct call rate: ~90%

  ════════════════════════════    ═══════════════════════════════════
```

---

## 9. Tool Use Examples: Why They Matter

---

### 9.1 The Accuracy Numbers

The impact of Tool Use Examples on parameter accuracy is substantial.

```
  ACCURACY IMPROVEMENT WITH TOOL USE EXAMPLES
  ══════════════════════════════════════════════════════════

  Complex parameter handling accuracy:

  Without examples:  ████████████████████████████████████ 72%
  With examples:     ████████████████████████████████████████████ 90%

  Improvement: +18 percentage points (+25% relative improvement)

  This was measured on internal Anthropic testing with
  tools that have complex nested structures, optional
  parameters, and domain-specific conventions.

  ══════════════════════════════════════════════════════════
```

An 18-point improvement is large. For context: the difference between a tool that works correctly 72% of the time and one that works 90% of the time is the difference between a tool that fails roughly once every 4 calls and one that fails roughly once every 10 calls.

For production agentic systems that run 24/7, this difference is significant. Every failed tool call either:
- Requires a retry (wasting time and tokens)
- Requires Claude to diagnose and fix the error (consuming more context)
- Produces incorrect results silently (the worst case)

---

### 9.2 What Claude Learns That Schema Cannot Teach

Here is a precise list of what Tool Use Examples teach Claude that JSON Schema cannot:

```
  WHAT EXAMPLES TEACH
  ══════════════════════════════════════════════════════════════════

  1. FORMAT CONVENTIONS
     ──────────────────
     Schema: "due_date" is a string
     Example teaches: "2024-11-06" is a string → use YYYY-MM-DD

     Schema: "reporter.id" is a string
     Example teaches: "USR-12345" → use USR-XXXXX pattern

     Schema: "labels" is an array of strings
     Example teaches: ["bug", "authentication", "production"]
                      → use lowercase, hyphenated, no spaces

  2. OPTIONAL PARAMETER INCLUSION PATTERNS
     ────────────────────────────────────────
     Schema: "reporter.contact" is optional
     Example 1 (critical bug): reporter.contact IS populated
     Example 2 (feature request): reporter.contact is OMITTED
     Example 3 (internal task): reporter.contact is OMITTED

     Inference: Include contact only for critical/external issues.

  3. NESTED STRUCTURE USAGE
     ────────────────────────
     Schema: "escalation" is an optional object with 3 fields
     Example 1 (critical): escalation: {level: 2, notify_manager: true,
                                         sla_hours: 4}
     Example 2 (feature): escalation OMITTED
     Example 3 (internal): escalation OMITTED

     Inference: Escalation is for high-urgency issues only.
     Sub-inference: level 2 + sla_hours 4 go together.

  4. PARAMETER CORRELATIONS
     ───────────────────────
     Schema: priority and escalation are independent fields
     Examples reveal: critical priority → full contact + escalation
                      feature requests → reporter but no contact
                      internal tasks  → title only

     Inference: Severity determines how much detail to include.

  5. API CONVENTIONS
     ──────────────────
     Things that are just how YOUR API works, not expressible
     as schema constraints:
     - Label taxonomy
     - ID prefixing scheme
     - Reporter format
     - Date format
     These vary by company and can only be shown, not described.

  ══════════════════════════════════════════════════════════════════
```

---

### 9.3 The Anti-Pattern: Wordwall Descriptions

Before Tool Use Examples existed, developers tried to solve this problem by writing very long descriptions in the `description` field. This is an anti-pattern because:

1. Long descriptions consume tokens just like examples do, but are less effective
2. Natural language descriptions are ambiguous — different Claude calls may interpret them differently
3. Descriptions must be parsed alongside all other context; examples are structured and parsable

```
  ANTI-PATTERN: WORDWALL DESCRIPTION
  ══════════════════════════════════════════════════════════════════

  "description": "Create a support ticket in our tracking system.
  The due_date field should be in YYYY-MM-DD format, not MM/DD/YYYY
  or any other format. The reporter.id field should follow our internal
  user ID format which is 'USR-' followed by a 5-digit number, so for
  example USR-12345 or USR-67890. Labels should be in kebab-case with
  no capital letters and hyphens instead of spaces, so 'feature-request'
  not 'Feature Request' or 'featureRequest'. When the priority is
  critical, you should always include the reporter's contact information
  including email and phone, and you should also include escalation
  information with level set to 2, notify_manager set to true, and
  sla_hours set to 4. For feature requests and routine issues, you
  only need the reporter's ID and name. For completely internal tasks
  with no external stakeholder, you only need the title field. The
  escalation field is only for critical and high-priority items..."

  Problems:
  ✗ Very long description (uses just as many tokens as examples)
  ✗ Hard to parse correctly from natural language
  ✗ Easy to partially miss in a crowded context
  ✗ Does not show the actual structure of a complete call

  ──────────────────────────────────────────────────────────────────

  CORRECT APPROACH: INPUT EXAMPLES (see next section for full code)

  Advantages:
  ✓ Structured data is more reliably processed than natural language
  ✓ Shows complete, concrete examples that Claude can pattern-match
  ✓ Three examples teach patterns no description paragraph could
  ✓ Shorter and more token-efficient than equivalent prose

  ══════════════════════════════════════════════════════════════════
```

---

## 10. Tool Use Examples: How They Work

Let us walk through the complete implementation using the `create_ticket` example from Anthropic's engineering blog.

---

### 10.1 The Three Examples Unpacked

The `create_ticket` tool uses three examples to teach Claude three different usage patterns:

```
  EXAMPLE 1: FULL SPECIFICATION (Critical Production Bug)
  ══════════════════════════════════════════════════════════════════

  {
    "title": "Login page returns 500 error",      ← Clear, specific title
    "priority": "critical",                        ← Highest priority
    "labels": ["bug", "authentication",            ← kebab-case, relevant tags
               "production"],
    "reporter": {
      "id": "USR-12345",                           ← USR-XXXXX pattern
      "name": "Jane Smith",                        ← Full name
      "contact": {                                 ← contact IS included
        "email": "jane@acme.com",                     (critical = include contact)
        "phone": "+1-555-0123"                     ← phone in international format
      }
    },
    "due_date": "2024-11-06",                      ← YYYY-MM-DD format
    "escalation": {                                ← escalation IS included
      "level": 2,                                  ← level 2 = manager + above
      "notify_manager": true,                      ← true for critical
      "sla_hours": 4                               ← 4-hour SLA for critical
    }
  }

  PATTERN TAUGHT: Critical bugs get EVERYTHING populated.

  ══════════════════════════════════════════════════════════════════

  EXAMPLE 2: PARTIAL SPECIFICATION (Feature Request)
  ══════════════════════════════════════════════════════════════════

  {
    "title": "Add dark mode support",              ← Descriptive feature title
    "labels": ["feature-request", "ui"],           ← No priority (non-urgent)
    "reporter": {
      "id": "USR-67890",                           ← Same ID pattern confirmed
      "name": "Alex Chen"                          ← No contact info (omitted)
    }
                                                   ← No due_date (no deadline)
                                                   ← No escalation (non-critical)
  }

  PATTERN TAUGHT: Feature requests get reporter info but no contact,
  no escalation, and often no priority or deadline.

  ══════════════════════════════════════════════════════════════════

  EXAMPLE 3: MINIMAL SPECIFICATION (Internal Task)
  ══════════════════════════════════════════════════════════════════

  {
    "title": "Update API documentation"            ← Only the required field
                                                   ← EVERYTHING else omitted
  }

  PATTERN TAUGHT: Internal/routine tasks need only a title.
  The schema said title is the only REQUIRED field.
  This confirms that all other fields can safely be omitted.

  ══════════════════════════════════════════════════════════════════
```

---

### 10.2 What Claude Infers From Each Example

Three examples teach a remarkable amount through inference:

```
  WHAT CLAUDE LEARNS FROM THE THREE EXAMPLES
  ══════════════════════════════════════════════════════════════════

  FROM EXAMPLE 1 ALONE:
  ┌─────────────────────────────────────────────────────────────┐
  │ - due_date format is YYYY-MM-DD                             │
  │ - reporter.id follows "USR-XXXXX" pattern (5 digits)        │
  │ - labels are lowercase and hyphenated (kebab-case)          │
  │ - phone numbers use international format (+1-XXX-XXXX)      │
  │ - escalation level 2 + sla_hours 4 + notify_manager: true  │
  │   is the standard configuration for critical bugs           │
  └─────────────────────────────────────────────────────────────┘

  FROM EXAMPLE 2 ALONE:
  ┌─────────────────────────────────────────────────────────────┐
  │ - USR-XXXXX pattern confirmed (second distinct user ID)     │
  │ - Feature requests can omit priority, due_date, escalation  │
  │ - Reporter info (id + name) is enough for non-critical      │
  │ - "feature-request" is a valid label (hyphenated enum)      │
  └─────────────────────────────────────────────────────────────┘

  FROM EXAMPLE 3 ALONE:
  ┌─────────────────────────────────────────────────────────────┐
  │ - All optional fields can truly be omitted                  │
  │ - Internal tasks need minimal information                   │
  └─────────────────────────────────────────────────────────────┘

  FROM COMPARING EXAMPLES 1, 2, AND 3 TOGETHER:
  ┌─────────────────────────────────────────────────────────────┐
  │ - Severity determines completeness:                         │
  │   critical → full contact + escalation                      │
  │   feature  → reporter only                                  │
  │   internal → title only                                     │
  │                                                             │
  │ - reporter.contact correlates with critical priority        │
  │                                                             │
  │ - escalation correlates with critical priority              │
  │                                                             │
  │ - A graduated "fill in more for more urgent" pattern exists │
  └─────────────────────────────────────────────────────────────┘

  TOTAL LEARNED: date format, ID pattern, label format,
  phone format, 3 escalation sub-field relationships,
  2 optional field inclusion rules, and 1 meta-pattern
  (severity scales with completeness).

  ALL FROM 3 EXAMPLES. ZERO FROM THE SCHEMA.

  ══════════════════════════════════════════════════════════════════
```

---

### 10.3 The Complete JSON Implementation

Here is the complete tool definition with `input_examples` included:

```json
{
  "name": "create_ticket",
  "description": "Create a support ticket in the tracking system",
  "input_schema": {
    "type": "object",
    "properties": {
      "title": {
        "type": "string",
        "description": "Short descriptive title of the issue"
      },
      "priority": {
        "type": "string",
        "enum": ["low", "medium", "high", "critical"]
      },
      "labels": {
        "type": "array",
        "items": { "type": "string" },
        "description": "Tags to categorize the ticket"
      },
      "reporter": {
        "type": "object",
        "properties": {
          "id": {
            "type": "string",
            "description": "Reporter's user ID"
          },
          "name": {
            "type": "string",
            "description": "Reporter's full name"
          },
          "contact": {
            "type": "object",
            "properties": {
              "email": { "type": "string" },
              "phone": { "type": "string" }
            }
          }
        }
      },
      "due_date": {
        "type": "string",
        "description": "When the ticket should be resolved"
      },
      "escalation": {
        "type": "object",
        "properties": {
          "level": { "type": "integer" },
          "notify_manager": { "type": "boolean" },
          "sla_hours": { "type": "integer" }
        }
      }
    },
    "required": ["title"]
  },

  "input_examples": [
    {
      "title": "Login page returns 500 error",
      "priority": "critical",
      "labels": ["bug", "authentication", "production"],
      "reporter": {
        "id": "USR-12345",
        "name": "Jane Smith",
        "contact": {
          "email": "jane@acme.com",
          "phone": "+1-555-0123"
        }
      },
      "due_date": "2024-11-06",
      "escalation": {
        "level": 2,
        "notify_manager": true,
        "sla_hours": 4
      }
    },
    {
      "title": "Add dark mode support",
      "labels": ["feature-request", "ui"],
      "reporter": {
        "id": "USR-67890",
        "name": "Alex Chen"
      }
    },
    {
      "title": "Update API documentation"
    }
  ]
}
```

The `input_examples` field is added at the same level as `name`, `description`, and `input_schema`. It is an array of objects. Each object is an example of valid input for this tool.

---

### 10.4 The Pattern Claude Discovers

With these three examples, Claude can generate tool calls that match your API's conventions, even for scenarios not shown in the examples.

```
  GENERALIZATION FROM EXAMPLES
  ══════════════════════════════════════════════════════════════════

  TRAINING EXAMPLES COVERED:
  - critical bug (production)
  - feature request
  - internal task

  NEW SCENARIOS CLAUDE HANDLES CORRECTLY:

  Scenario: "High-severity data export error affecting one client"
  Claude infers:
    priority: "high"            (not critical, but still high)
    labels: ["bug", "data-export", "client-impact"]
    reporter: { id: "USR-XXXXX", name: "...", contact: {email: ...} }
    due_date: "YYYY-MM-DD"     (uses correct format)
    escalation: {level: 1, notify_manager: true, sla_hours: 8}
    (critical was level 2, sla 4 — high gets level 1, sla 8)

  Scenario: "Security vulnerability"
  Claude infers:
    priority: "critical"
    labels: ["bug", "security", "urgent"]
    reporter: full contact info
    escalation: full escalation with sla_hours: 2 (security = tighter)

  Scenario: "Update employee onboarding docs"
  Claude infers:
    title: "Update employee onboarding docs"
    (no other fields — internal task, matches example 3 pattern)

  Claude generalizes the PATTERN, not just memorizes the examples.
  This is the power of few-shot learning.

  ══════════════════════════════════════════════════════════════════
```

---

## 11. Tool Use Examples: When to Use (and When Not)

Tool Use Examples add tokens to your tool definitions. (Each example object adds tokens proportional to its size.) They are most valuable when accuracy improvements outweigh the additional token cost.

---

### 11.1 Use Them When

```
  STRONG INDICATORS TO USE TOOL USE EXAMPLES
  ══════════════════════════════════════════════════════════════════

  1. COMPLEX NESTED STRUCTURES
     ──────────────────────────
     If a tool has objects within objects (like reporter.contact
     within reporter), examples clarify when and how to populate
     the nested levels.

  2. MANY OPTIONAL PARAMETERS
     ──────────────────────────
     If a tool has 4+ optional parameters and their inclusion
     depends on conditions not captured in the schema, examples
     make the conditions clear.

  3. DOMAIN-SPECIFIC CONVENTIONS
     ───────────────────────────────
     If parameters follow conventions specific to your system
     (ID formats, date formats, naming schemes, category taxonomies),
     examples are the best way to communicate these.

  4. SIMILAR TOOLS THAT NEED DIFFERENTIATION
     ──────────────────────────────────────────
     If you have create_ticket vs. create_incident vs. create_problem,
     examples for each tool clarify which scenarios belong where.
     (Example: create_incident uses escalation always; create_ticket
      uses it conditionally.)

  5. HIGH COST OF ERRORS
     ─────────────────────
     If a wrong parameter causes irreversible side effects
     (sending a notification to the wrong channel, creating a
     record with wrong data), the cost of errors is high enough
     to justify the token overhead of examples.

  ══════════════════════════════════════════════════════════════════
```

---

### 11.2 Skip Them When

```
  INDICATORS TO SKIP TOOL USE EXAMPLES
  ══════════════════════════════════════════════════════════════════

  1. SIMPLE SINGLE-PARAMETER TOOLS
     ────────────────────────────────
     get_weather(city: string) does not need examples.
     The usage is obvious.

  2. STANDARD FORMATS CLAUDE ALREADY KNOWS
     ─────────────────────────────────────────
     URLs, email addresses, ISO 8601 dates, and standard
     data types are universally understood. No examples needed.

  3. SCHEMA CONSTRAINTS ARE SUFFICIENT
     ────────────────────────────────────
     If all the information Claude needs is expressible as
     enum values, minimum/maximum values, or regex patterns
     in the schema, use those instead. Schema constraints are
     more enforceable than examples.

  4. CONTEXT BUDGET IS TIGHT
     ─────────────────────────
     If you are already near your context limit and accuracy
     is acceptable, adding examples (which add tokens) may
     not be worth the trade-off.

  ══════════════════════════════════════════════════════════════════
```

---

### 11.3 Decision Tree

```
  TOOL USE EXAMPLES DECISION TREE
  ══════════════════════════════════════════════════════════════════

  START: Should I add input_examples to this tool?
    │
    ▼
  Does the tool have complex nested structures?
    │
    ├─── Yes ──────────────────────────────────────────► ADD EXAMPLES
    │                                                    Almost certainly
    │                                                    valuable.
    │
    └─── No ────────────────────────────────────────────►
                                                          │
                                                          ▼
                                          Does the tool have 4+ optional
                                          parameters with conditional
                                          inclusion logic?
                                                          │
                                          ┌──────────────┴──────────────┐
                                          │                             │
                                         Yes                            No
                                          │                             │
                                          ▼                             ▼
                                    ADD EXAMPLES          Does the tool use
                                    Show minimal,         domain-specific
                                    partial, full         conventions (ID
                                    patterns.             formats, naming,
                                                          etc.)?
                                                                        │
                                                          ┌─────────────┴─────────────┐
                                                          │                           │
                                                         Yes                          No
                                                          │                           │
                                                          ▼                           ▼
                                                    ADD EXAMPLES              Are similar tools
                                                    1-2 examples to           easily confused?
                                                    show conventions.                 │
                                                                          ┌───────────┴───────────┐
                                                                          │                       │
                                                                         Yes                      No
                                                                          │                       │
                                                                          ▼                       ▼
                                                                    ADD EXAMPLES            SKIP EXAMPLES
                                                                    1 example per           Schema is
                                                                    tool showing            sufficient.
                                                                    its intended
                                                                    use case.

  ══════════════════════════════════════════════════════════════════
```

---

## 12. Best Practices for Tool Use Examples

---

### 12.1 Use Realistic Data

The data in your examples should look like real data from your system, not placeholder text.

```
  REALISTIC DATA vs. PLACEHOLDER DATA
  ══════════════════════════════════════════════════════════════════

  POOR EXAMPLE (placeholder data):
  {
    "title": "string",
    "reporter": {
      "id": "string",
      "name": "string"
    },
    "due_date": "string"
  }

  Problems:
  ✗ Does not teach format conventions (what string format?)
  ✗ Does not look like real data (suspicious to the model)
  ✗ Provides no signal about what plausible values look like

  ──────────────────────────────────────────────────────────────────

  GOOD EXAMPLE (realistic data):
  {
    "title": "Login page returns 500 error",
    "reporter": {
      "id": "USR-12345",
      "name": "Jane Smith"
    },
    "due_date": "2024-11-06"
  }

  Benefits:
  ✓ "USR-12345" teaches the ID format immediately
  ✓ "Jane Smith" looks like a real person's name
  ✓ "2024-11-06" shows the exact date format
  ✓ The title looks like a real ticket title

  Use real city names, plausible prices, realistic names.
  Make examples look like something from your actual data.

  ══════════════════════════════════════════════════════════════════
```

---

### 12.2 Show Variety

Include examples that show different patterns: minimal, partial, and full specification.

```
  SHOWING VARIETY: THE THREE PATTERN APPROACH
  ══════════════════════════════════════════════════════════════════

  Pattern 1 - MINIMAL:
  Show only required fields.
  This teaches: these are the ONLY fields truly needed for simple cases.

  {
    "title": "Update API documentation"
  }

  ─────────────────────────────────────────────────────────────────

  Pattern 2 - PARTIAL:
  Show required + some optional fields for a common use case.
  This teaches: here is when to include certain optional fields.

  {
    "title": "Add dark mode support",
    "labels": ["feature-request", "ui"],
    "reporter": { "id": "USR-67890", "name": "Alex Chen" }
  }

  ─────────────────────────────────────────────────────────────────

  Pattern 3 - FULL:
  Show all fields for the most complex case.
  This teaches: here is when everything is populated and how.

  {
    "title": "Login page returns 500 error",
    "priority": "critical",
    "labels": ["bug", "authentication", "production"],
    "reporter": {
      "id": "USR-12345",
      "name": "Jane Smith",
      "contact": { "email": "jane@acme.com", "phone": "+1-555-0123" }
    },
    "due_date": "2024-11-06",
    "escalation": { "level": 2, "notify_manager": true, "sla_hours": 4 }
  }

  ─────────────────────────────────────────────────────────────────

  Together, these three examples teach the full spectrum of usage.
  Claude can interpolate between them for cases in between.

  ══════════════════════════════════════════════════════════════════
```

---

### 12.3 Keep It Concise

Aim for 1 to 5 examples per tool. More examples mean more tokens, and the marginal benefit decreases quickly.

```
  EXAMPLE COUNT vs. BENEFIT
  ══════════════════════════════════════════════════════════════════

  Examples    Benefit                 Token Cost
  ─────────   ──────────────────────  ────────────────────────
  0           None                    0 (baseline)
  1           High (basic patterns)   Low
  2           High (contrast learned) Moderate
  3           Very high (spectrum)    Moderate-High
  4           Moderate (edge cases)   High
  5           Low (diminishing)       Very High
  6+          Marginal               Not worth it for most tools

  RECOMMENDATION: 1-5 examples, with 3 being the sweet spot for
  complex tools (minimal, partial, full pattern coverage).

  ══════════════════════════════════════════════════════════════════
```

---

### 12.4 Focus on Ambiguity

Only add examples where the correct usage is not obvious from the schema alone.

```
  WHERE TO ADD EXAMPLES: PRIORITIZATION
  ══════════════════════════════════════════════════════════════════

  HIGH PRIORITY (almost always add examples):
  - Fields with ambiguous formats (dates, IDs, phone numbers)
  - Optional objects where inclusion condition is unclear
  - Parameter groups that correlate with each other
  - Domain-specific naming/taxonomy conventions

  MEDIUM PRIORITY (add if budget allows):
  - Showing that minimal calls are valid (often reassuring)
  - Differentiating similar tools from each other
  - Complex enum usage patterns

  LOW PRIORITY (usually skip):
  - Fields with a clear, universal format (email, URL)
  - Fields where the enum values are self-explanatory
  - Required-only tools with 1-2 parameters

  ══════════════════════════════════════════════════════════════════
```

---

### 12.5 Document Return Formats

This best practice applies when you are using Tool Use Examples alongside Programmatic Tool Calling (another advanced feature). Claude writes code to process tool results, so it needs to know exactly what format the result comes back in.

Even if you are not using PTC, documenting return formats in the tool description helps Claude interpret results correctly.

```json
{
  "name": "get_orders",
  "description": "Retrieve orders for a customer.\n\nReturns a list of order objects, each containing:\n- id (string): Order identifier in format 'ORD-XXXXX'\n- total (float): Order total in USD with 2 decimal places\n- status (string): One of 'pending', 'shipped', 'delivered', 'cancelled'\n- items (array): Array of objects with fields {sku, quantity, price}\n- created_at (string): ISO 8601 timestamp",
  "input_schema": { "...": "..." },
  "input_examples": [
    { "customer_id": "CUST-00123", "date_from": "2024-01-01", "date_to": "2024-03-31" }
  ]
}
```

---

## 13. How Everything Works Together

Anthropic released three advanced tool use features together. Each solves a different bottleneck in building AI agents with many tools.

---

### 13.1 The Three Features and Their Problems

```
  THE ADVANCED TOOL USE TRIO
  ══════════════════════════════════════════════════════════════════

  PROBLEM 1: Too many tool definitions → context overflow
  ─────────────────────────────────────────────────────────────────
  Symptom: Token usage is very high at the start of every session.
           Context fills up before meaningful work can happen.
           Wrong tools get selected due to context noise.

  Solution: TOOL SEARCH TOOL
  Mechanism: Defer most tools. Only load them when searched for.
  Result: 85% token reduction. 25-49% accuracy improvement.

  ─────────────────────────────────────────────────────────────────

  PROBLEM 2: Intermediate results are large → context overflow mid-task
  ─────────────────────────────────────────────────────────────────
  Symptom: Tool results (large datasets, API responses) consume context.
           Every tool call result stays in context forever.
           Long tasks eventually run out of context.

  Solution: PROGRAMMATIC TOOL CALLING (PTC)
  Mechanism: Claude writes code. Tool results are processed in a
             sandbox. Only the final summary enters Claude's context.
  Result: 37% average token reduction on complex tasks.
          (Covered in depth in the companion PTC tutorial.)

  ─────────────────────────────────────────────────────────────────

  PROBLEM 3: Parameter errors → failed tool calls
  ─────────────────────────────────────────────────────────────────
  Symptom: Claude selects the right tool but fills in parameters wrong.
           Dates in wrong format, IDs in wrong pattern, wrong fields
           included/omitted. API returns errors or bad data.

  Solution: TOOL USE EXAMPLES
  Mechanism: Embed example calls in tool definitions. Claude learns
             format conventions, optional field patterns, correlations.
  Result: 72% → 90% accuracy on complex parameter handling.

  ══════════════════════════════════════════════════════════════════
```

---

### 13.2 A Single Workflow Using All Three

Here is a concrete example showing all three features working together in one realistic scenario.

**Scenario**: An agent is asked to "Find all critical bugs from last month in Jira, notify the relevant engineers on Slack, and create a summary PR comment on GitHub."

```
  COMPLETE WORKFLOW: THREE FEATURES IN ACTION
  ══════════════════════════════════════════════════════════════════

  USER: "Find all critical bugs from last month in Jira, notify the
        engineers on Slack, and add a summary to the GitHub PR."

  ─────────────────────────────────────────────────────────────────
  STEP 1: Tool Discovery (TOOL SEARCH TOOL)
  ─────────────────────────────────────────────────────────────────

  Claude has 88 tools available. At session start, only ~500 tokens
  of Tool Search Tool + 3 always-on tools are loaded.

  Claude searches: "jira search tickets"
  → jira.searchIssues (loaded, ~1K tokens)
  → jira.getIssue (loaded, ~1K tokens)

  Claude searches: "slack send notification"
  → slack.sendMessage (loaded, ~800 tokens)
  → slack.sendDirectMessage (loaded, ~800 tokens)

  Claude searches: "github pull request comment"
  → github.addPullRequestComment (loaded, ~1K tokens)

  CONTEXT NOW: ~7K tokens (vs. ~77K with traditional approach)
  SAVINGS: ~70K tokens

  ─────────────────────────────────────────────────────────────────
  STEP 2: Parallel Data Collection (PROGRAMMATIC TOOL CALLING)
  ─────────────────────────────────────────────────────────────────

  Claude writes a Python script to:
  1. Search Jira for critical bugs from last month
  2. For each bug, look up the assignee's Slack ID
  3. Process results in code (filter, format, aggregate)
  4. Print only the summary

  The 47 raw Jira tickets, the 15 user lookups, the intermediate
  processing — NONE of this enters Claude's context.

  Claude's context receives only:
  {
    "critical_bugs": 12,
    "engineers": ["alice@co.com", "bob@co.com", "carol@co.com"],
    "top_bug": "AUTH-FAIL-500: Login page crash (4 days old)"
  }

  CONTEXT SAVINGS: Hundreds of raw Jira records stay out of context.

  ─────────────────────────────────────────────────────────────────
  STEP 3: Correct Tool Usage (TOOL USE EXAMPLES)
  ─────────────────────────────────────────────────────────────────

  Claude now calls slack.sendMessage and github.addPullRequestComment.
  Both tools have input_examples that taught Claude:
  - Slack message format (channel ID format, markdown usage)
  - GitHub comment format (markdown, @mention syntax)
  - When to DM vs. channel post

  Claude generates correct, well-formatted tool calls on first try.

  No retries. No malformed parameters. No format errors.

  ─────────────────────────────────────────────────────────────────
  RESULT: Task completed efficiently

  Token savings: ~70K from Tool Search + hundreds from PTC
  Accuracy: Near-perfect tool calls from Tool Use Examples
  Latency: Lower because fewer retry loops

  ══════════════════════════════════════════════════════════════════
```

---

### 13.3 The Combined API Call

Here is what the full API call looks like when using all three features together. (This is Python using Anthropic's SDK.)

```python
import anthropic

client = anthropic.Anthropic(api_key="your-api-key")

response = client.beta.messages.create(
    # Enable the beta features
    betas=["advanced-tool-use-2025-11-20"],

    model="claude-opus-4-6",
    max_tokens=4096,

    tools=[

        # ─── TOOL SEARCH TOOL ─────────────────────────────────────
        # Lets Claude discover deferred tools on-demand
        {
            "type": "tool_search_tool_regex_20251119",
            "name": "tool_search_tool_regex"
        },

        # ─── PROGRAMMATIC TOOL CALLING ────────────────────────────
        # Lets Claude write code to orchestrate tool calls
        {
            "type": "code_execution_20250825",
            "name": "code_execution"
        },

        # ─── ALWAYS-ON TOOLS (not deferred) ───────────────────────
        # Keep your 3-5 most frequently used tools loaded at all times
        {
            "name": "get_current_user",
            "description": "Get the currently authenticated user's info",
            "input_schema": {
                "type": "object",
                "properties": {},
                "required": []
            }
            # No defer_loading = always loaded
        },

        # ─── DEFERRED TOOL WITH EXAMPLES (all three features) ─────
        {
            "name": "jira.searchIssues",
            "description": "Search for Jira issues using JQL. Returns list of matching issues.",
            "input_schema": {
                "type": "object",
                "properties": {
                    "jql": {
                        "type": "string",
                        "description": "Jira Query Language filter string"
                    },
                    "max_results": {
                        "type": "integer",
                        "description": "Maximum number of results to return"
                    },
                    "fields": {
                        "type": "array",
                        "items": {"type": "string"},
                        "description": "Fields to include in results"
                    }
                },
                "required": ["jql"]
            },
            # Tool Search Tool: this tool is deferred
            "defer_loading": True,

            # Programmatic Tool Calling: callable from code
            "allowed_callers": ["code_execution_20250825"],

            # Tool Use Examples: teaches Claude correct usage
            "input_examples": [
                {
                    "jql": "project = ACME AND priority = Critical AND created >= -30d",
                    "max_results": 50,
                    "fields": ["summary", "assignee", "status", "created"]
                },
                {
                    "jql": "assignee = currentUser() AND status = 'In Progress'",
                    "max_results": 10
                }
            ]
        },

        {
            "name": "slack.sendMessage",
            "description": "Send a message to a Slack channel or user.",
            "input_schema": {
                "type": "object",
                "properties": {
                    "channel": {"type": "string"},
                    "text": {"type": "string"},
                    "blocks": {"type": "array"}
                },
                "required": ["channel", "text"]
            },
            "defer_loading": True,
            "allowed_callers": ["code_execution_20250825"],
            "input_examples": [
                {
                    "channel": "C01234ABCDE",
                    "text": "Critical bug alert: 12 P0 issues found in last 30 days."
                },
                {
                    "channel": "U98765FGHIJ",
                    "text": "Hi, you have 3 critical bugs assigned to you. Please review."
                }
            ]
        }

        # ... more deferred tools with defer_loading: True ...
    ],

    messages=[
        {
            "role": "user",
            "content": "Find all critical bugs from last month in Jira, notify the engineers on Slack, and create a summary comment on GitHub PR #142."
        }
    ]
)
```

Notice how each tool definition combines:
1. `defer_loading: True` — for Tool Search Tool
2. `allowed_callers: ["code_execution_20250825"]` — for Programmatic Tool Calling
3. `input_examples: [...]` — for Tool Use Examples

Each feature is enabled independently at the tool level, so you can mix and match as needed.

---

## 14. Summary and Quick Reference

---

### 14.1 Complete Mental Model

```
  ADVANCED TOOL USE: COMPLETE MENTAL MODEL
  ══════════════════════════════════════════════════════════════════

  THE CHALLENGE: Building agents with many tools is hard because:
  ┌─────────────────────────────────────────────────────────────┐
  │ 1. Too many tool definitions → context bloat                │
  │ 2. Tool results are large → context bloat mid-task          │
  │ 3. Tool calls are wrong → malformed parameters              │
  └─────────────────────────────────────────────────────────────┘

  THE SOLUTIONS:
  ┌─────────────────────────────────────────────────────────────┐
  │                                                             │
  │  Context bloat (definitions)                                │
  │  ──────────────────────────                                 │
  │          │                                                  │
  │          ▼                                                  │
  │  TOOL SEARCH TOOL                                           │
  │  Defer most tools. Load only on-demand via search.          │
  │  Result: 85% token reduction at session start.              │
  │          Opus 4: 49%→74% accuracy.                          │
  │                                                             │
  │  Context bloat (results)                                    │
  │  ────────────────────────                                   │
  │          │                                                  │
  │          ▼                                                  │
  │  PROGRAMMATIC TOOL CALLING                                  │
  │  Claude writes code. Results processed in sandbox.          │
  │  Only final output enters context.                          │
  │  Result: 37% token reduction on complex tasks.              │
  │                                                             │
  │  Malformed tool calls                                       │
  │  ─────────────────────                                      │
  │          │                                                  │
  │          ▼                                                  │
  │  TOOL USE EXAMPLES                                          │
  │  Show Claude concrete example calls in input_examples.      │
  │  Claude learns format conventions and inclusion patterns.   │
  │  Result: 72%→90% parameter accuracy.                        │
  │                                                             │
  └─────────────────────────────────────────────────────────────┘

  HOW THEY WORK TOGETHER:
  ┌─────────────────────────────────────────────────────────────┐
  │                                                             │
  │  [User Request]                                             │
  │       │                                                     │
  │       ▼                                                     │
  │  [TOOL SEARCH TOOL] ──── finds the right tools ────────────►│
  │                                                             │
  │  [TOOL USE EXAMPLES] ─── teaches correct parameters ───────►│
  │                                                             │
  │  [PROGRAMMATIC TOOL CALLING] ─ executes efficiently ───────►│
  │                                                             │
  │       │                                                     │
  │       ▼                                                     │
  │  [Final Answer: correct, efficient, within budget]          │
  │                                                             │
  └─────────────────────────────────────────────────────────────┘

  ══════════════════════════════════════════════════════════════════
```

---

### 14.2 Quick Reference Table

```
  QUICK REFERENCE: ADVANCED TOOL USE FEATURES
  ══════════════════════════════════════════════════════════════════════════

  Feature           Problem Solved      How to Enable         Improvement
  ─────────────     ─────────────────   ──────────────────    ───────────
  Tool Search       Context bloat from  Add tool_search_tool  85% token
  Tool              definitions         to tools array.       reduction.
                    (>10K tokens).      Set defer_loading:    Opus 4:
                                        true on most tools.   49%→74%.

  Tool Use          Wrong parameters,   Add input_examples    72%→90%
  Examples          format errors,      array to tool         parameter
                    convention          definitions.          accuracy.
                    ambiguity.          Include 1-5
                                        realistic examples.

  Programmatic      Context bloat from  Add code_execution    37% token
  Tool Calling      intermediate        to tools. Add         reduction on
  (PTC)             results.            allowed_callers to    complex tasks.
                    Latency from        each tool.            Fewer
                    serial inference.                         inference
                                                              passes.

  ──────────────────────────────────────────────────────────────────────────

  WHEN TO USE EACH:

  Feature           Use When                        Skip When
  ─────────────     ──────────────────────────────  ──────────────────────
  Tool Search       10+ tools                       < 10 tools
  Tool              > 10K tokens in definitions     All tools used often
                    Multi-server MCP setup          Compact definitions
                    Accuracy issues

  Tool Use          Complex nested structures       Simple 1-2 param tools
  Examples          Many optional params            Standard formats (email)
                    Domain conventions              Schema constraints OK
                    Similar tools to diff.

  PTC               Large datasets to process       Simple lookups
                    3+ dependent tool calls         Small responses
                    Parallel operations             All results needed

  ══════════════════════════════════════════════════════════════════════════

  IMPLEMENTATION SUMMARY (all three together):

  {
    tools: [
      // 1. Tool Search Tool (built-in)
      { type: "tool_search_tool_regex_20251119", name: "tool_search_tool_regex" },

      // 2. Code Execution for PTC (built-in)
      { type: "code_execution_20250825", name: "code_execution" },

      // 3. Your tools with all features:
      {
        name: "your_tool",
        description: "...",
        input_schema: { ... },
        defer_loading: true,               // For Tool Search Tool
        allowed_callers: ["code_execution_20250825"],  // For PTC
        input_examples: [{ ... }, { ... }] // For Tool Use Examples
      }
    ]
  }

  ══════════════════════════════════════════════════════════════════════════
```

---

## 15. Further Reading

The following resources provide deeper information on the topics covered in this tutorial.

**Anthropic's Official Sources**

- Anthropic Engineering Blog: "Introducing advanced tool use on the Claude Developer Platform" (Nov 24, 2025) — The primary source for this tutorial. Available at anthropic.com/engineering/advanced-tool-use.

- Anthropic Documentation: Tool Search Tool — Detailed API documentation and cookbook for implementing the Tool Search Tool, including BM25 configuration and custom search tool patterns.

- Anthropic Documentation: Programmatic Tool Calling — Detailed API documentation and cookbook for PTC, including the full sandbox environment description, allowed_callers configuration, and parallel execution patterns. (Also covered in the companion tutorial in this directory: `programmatic_tool_calling_tutorial.md`.)

- Anthropic Documentation: Tool Use Examples — API reference documentation for the `input_examples` field.

**Background Concepts**

- JSON Schema Specification (json-schema.org) — The full reference for JSON Schema, which is used to define tool parameter schemas. Covers all validation keywords including types, formats, enums, required fields, and nested objects.

- Model Context Protocol (modelcontextprotocol.io) — The official specification for MCP, which is the standard for connecting AI models to external tool providers. Relevant for understanding MCP server configuration and the `mcp_toolset` type.

- "Attention Is All You Need" (Vaswani et al., 2017) — The foundational paper describing the transformer architecture that underlies Claude. Relevant for understanding why context size affects performance: the quadratic attention mechanism means n² pairwise relationships for n tokens.

**Related Topics in This Tutorial Series**

- `programmatic_tool_calling_tutorial.md` (in this directory) — The companion tutorial covering Programmatic Tool Calling in depth, including the code execution sandbox, parallel tool orchestration, and the budget compliance example.

- `context_engineering_tutorial.md` (in this directory) — A broader tutorial on managing and optimizing the context window, covering prompt caching, context rot, and general strategies for building token-efficient agents.

**Testing and Evaluation**

- Anthropic Evals documentation — Information on how Anthropic evaluates model performance on tool use benchmarks, including the MCP evaluation suite used to measure the accuracy improvements reported in this tutorial.

- GIA (General Interactive Agents) benchmark — A standard benchmark for measuring AI agent performance on multi-step tasks. The accuracy improvements from Programmatic Tool Calling were measured partly on GIA.

---

*This tutorial was written based on the Anthropic Engineering Blog post published November 24, 2025, "Introducing advanced tool use on the Claude Developer Platform." The accuracy numbers, token counts, and feature descriptions reflect the information available at that publication date.*

*Tutorial prepared February 2026.*
