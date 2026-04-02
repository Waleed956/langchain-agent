# Research Agent v2 Workflow Documentation

Comprehensive explanation of `research_agent_v2.py` - Lines 156-226

---

## Overview

This document explains the workflow of the Research AI Agent, focusing on the code from lines 156 to 226 in `research_agent_v2.py`.

---

## Line 156: Memory Setup

```python
memory = MemorySaver()
```

**Purpose:** Creates an in-memory checkpoint saver that stores conversation history.

**Details:**
- `MemorySaver` is from `langgraph.checkpoint.memory`
- Enables the agent to remember previous messages within a session
- Stores the state of the conversation between turns
- Can be replaced with `PostgresSaver` for persistent storage across sessions

---

## Lines 145-168: `create_reasearch_agent()` Function

```python
def create_reasearch_agent():
    """Create and configure the research agent with LLM, tools, and memory."""
    llm = ChatOllama(
        model="minimax-m2.5:cloud",
        temperature=0
    )

    memory = MemorySaver()
    middleware = [tool_handle_error, tool_retry]

    agent = create_agent(
        model=llm,
        tools=tools,
        system_prompt=SYSTEM_RESEARCH_PROMPT,
        checkpointer=memory,
        middleware=middleware,
        name="research_agent",
    )

    return agent
```

### Component Breakdown

| Component | Purpose |
|-----------|---------|
| `ChatOllama` | Local LLM using minimax-m2.5:cloud model |
| `temperature=0` | Produces deterministic responses (less creativity, more factual) |
| `checkpointer=memory` | Enables conversation persistence across turns |
| `middleware` | Error handling and retry logic |
| `create_agent` | LangChain function to create the agent |

### Function Flow

```
create_reasearch_agent()
    │
    ├──► Create LLM (ChatOllama)
    │        model: "minimax-m2.5:cloud"
    │        temperature: 0
    │
    ├──► Create Memory (MemorySaver)
    │
    ├──► Define Middleware
    │        - tool_handle_error: Catches tool exceptions
    │        - tool_retry: Retries failed calls
    │
    └──► Create Agent with:
             - model
             - tools (web_search, wikipedia, arxiv, get_current_datetime)
             - system_prompt
             - checkpointer
             - middleware
             - name
```

---

## Lines 170-172: `banner()` Function

```python
def banner():
    """Display the agent banner."""
    print("Research AI Agent")
```

**Purpose:** Simple function that prints the application title at startup.

---

## Lines 174-194: `stream_response()` Function

```python
def stream_response(agent, query: str, config: dict):
    """Stream and print the agent's response to a query."""
    for chunk in agent.stream(
        {"messages": [HumanMessage(content=query)]},
        config=config,
        stream_mode="values"
    ):
        latest_message = chunk["messages"][-1]

        if latest_message.content:
            if isinstance(latest_message, HumanMessage):
                pass  # Skip user message
            elif isinstance(latest_message, AIMessage):
                print(f"Agent: {latest_message.content}")
        elif latest_message.tool_calls:
            print(f"Calling tools: {[tc['name'] for tc in latest_message.tool_calls]}")
```

### Parameter Breakdown

| Parameter | Type | Description |
|-----------|------|-------------|
| `agent` | object | The LangChain agent instance |
| `query` | str | The user's query string |
| `config` | dict | Configuration with thread_id for memory |

### Step-by-Step Execution

```
stream_response(agent, query, config)
    │
    ├──► 1. Prepare input message
    │        {"messages": [HumanMessage(content=query)]}
    │
    ├──► 2. Stream response from agent
    │        agent.stream(input, config, stream_mode="values")
    │
    ├──► 3. For each chunk (state snapshot):
    │        │
    │        ├──► Get latest message
    │        │        chunk["messages"][-1]
    │        │
    │        └──► Check message type:
    │                │
    │                ├──► HumanMessage → Skip (pass)
    │                │
    │                ├──► AIMessage → Print content
    │                │        print(f"Agent: {content}")
    │                │
    │                └──► Tool Calls → Print tool names
    │                        print(f"Calling tools: [...]")
```

### Key Concepts

- **`agent.stream()`**: Yields the full state at each step of agent execution
- **`stream_mode="values"`**: Returns message values, not just deltas/changes
- **`chunk["messages"][-1]`**: Gets the most recent message from the state
- **Tool calls**: Printed before execution (e.g., "Calling tools: ['wikipedia']")

---

## Lines 196-224: `main()` Function

```python
def main():
    """Main entry point for the Research AI Agent."""
    banner()                                           # 1. Show banner
    agent = create_reasearch_agent()                   # 2. Initialize agent
    config = {"configurable": {"thread_id": "research-session-1"}}

    while True:                                        # 4. Interactive loop
        try:
            query = input("You: ").strip()            # 5. Get user input
        except KeyboardInterrupt:
            print("\nGoodbye!")
            break

        if not query:
            continue                                    # Skip empty input

        if query.lower() in ("quit", "exit", "q"):    # 6. Check exit
            print("\nGoodBye! Happy Researching!")
            break

        try:
            stream_response(agent, query, config)     # 7. Process query
        except Exception as err:
            print(f"Error: {err}")
```

### Main Loop Flow Diagram

```
┌─────────────────────────────────────┐
│           START                     │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│  banner()                          │
│  Print: "Research AI Agent"        │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│  create_reasearch_agent()          │
│  Initialize LLM, tools, memory     │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│  config = {                         │
│    "configurable": {                │
│      "thread_id": "research-session-1"
│    }                                │
│  }                                  │
│  Set up memory thread               │
└──────────────┬──────────────────────┘
               ▼
        ┌──────────────┐
        │ while True: │
        └──────┬───────┘
               ▼
        ┌────────────────────────────────┐
        │ try:                           │
        │   query = input("You: ")      │
        │ except KeyboardInterrupt:     │
        │   print("Goodbye!")           │
        │   break                        │
        └────────────┬─────────────────┘
                     ▼
              ┌─────────────┐
              │ Empty query?│───Yes──► continue (loop)
              └──────┬──────┘
                     │ No
                     ▼
              ┌─────────────┐
              │ quit/exit/q?│───Yes──► "GoodBye!" → break
              └──────┬──────┘
                     │ No
                     ▼
        ┌─────────────────────────────┐
        │ stream_response(            │
        │   agent, query, config      │
        │ )                            │
        │ Process query & print ans.  │
        └────────────┬────────────────┘
                     ▼
              (loop repeats)
```

### Code Explanation

| Line | Code | Purpose |
|------|------|---------|
| 202 | `banner()` | Display application title |
| 203 | `agent = create_reasearch_agent()` | Initialize the agent |
| 204 | `config = {...}` | Memory configuration with thread ID |
| 206 | `while True:` | Start infinite loop |
| 208 | `query = input("You: ").strip()` | Get user input |
| 209-211 | `except KeyboardInterrupt:` | Handle Ctrl+C gracefully |
| 213-214 | `if not query: continue` | Skip empty input |
| 216-218 | `if query.lower() in (...)` | Check exit commands |
| 220-222 | `stream_response(...)` | Process and display response |
| 221-223 | `except Exception as err:` | Handle errors |

---

## Complete Workflow Summary

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER INTERFACE                          │
│                                                                 │
│   Terminal: "Research AI Agent"                                │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │ You: [user types query]                                 │  │
│   └─────────────────────────────────────────────────────────┘  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                       MAIN FUNCTION                            │
│                                                                 │
│   1. banner() → Print title                                    │
│   2. create_reasearch_agent() → Initialize                    │
│   3. config → Set thread_id for memory                         │
│   4. while loop → Interactive session                          │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    AGENT INITIALIZATION                        │
│                                                                 │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    │
│   │     LLM      │    │    Tools     │    │   Memory     │    │
│   │ ChatOllama  │    │ web_search   │    │ MemorySaver  │    │
│   │ minimax-m2.5│    │ wikipedia    │    │ thread_id:   │    │
│   │ temperature=0│    │ arxiv        │    │ research-    │    │
│   └──────────────┘    │ datetime     │    │ session-1    │    │
│                       └──────────────┘    └──────────────┘    │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    stream_response()                           │
│                                                                 │
│   Query → LLM decides → Tool execution → Synthesis → Output   │
│                                                                 │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐        │
│   │   LLM       │    │   Tools     │    │   Output    │        │
│   │ Decision    │───►│ Execution  │───►│ Synthesis  │        │
│   └─────────────┘    └─────────────┘    └─────────────┘        │
│        │                                        │              │
│        │  ┌──────────────────────────────┐     │              │
│        └──►│ web_search (DuckDuckGo)    │◄────┘              │
│           │ wikipedia                   │                    │
│           │ arxiv                       │                    │
│           │ get_current_datetime        │                    │
│           └──────────────────────────────┘                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## Example Terminal Session

```
Research AI Agent
You: What is machine learning?
Calling tools: ['wikipedia']
Agent: Machine learning is a field of inquiry in computer science...

You: Find recent papers about neural networks
Calling tools: ['arxiv']
Agent: Here are some recent papers on neural networks:
       1. "Title" - arxiv.org/abs/...
       2. "Title" - arxiv.org/abs/...

You: What's the latest news on AI?
Calling tools: ['web_search']
Agent: Here are some recent news stories about AI...

You: quit

GoodBye! Happy Researching!
```

---

## Middleware Configuration

The agent uses two middleware components:

| Middleware | Purpose |
|------------|---------|
| `tool_handle_error` | Wraps tool calls to catch and handle exceptions |
| `tool_retry` | Retries failed tool calls (max 2 retries, 60s delay) |

These are defined at lines 113-126 and passed to `create_agent()` at line 157.

---

## Memory Thread Configuration

```python
config = {"configurable": {"thread_id": "research-session-1"}}
```

- **thread_id**: Identifies this conversation session
- Allows the agent to maintain context across multiple queries
- Can be changed to create different conversation threads

---

*Generated from research_agent_v2.py - Lines 156-226*