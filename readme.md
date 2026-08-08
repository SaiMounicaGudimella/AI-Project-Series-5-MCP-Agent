# MCP-Integrated Agent (Project 5)

An AI agent connected to a real MCP (Model Context Protocol) server instead of hand-written tool functions.
Demonstrates the standardized way tools are exposed to agents in production systems today.

## What it does

The agent connects to the official filesystem MCP server, which exposes tools for reading, writing, and listing files within a scoped sandbox directory. Unlike Projects 1–4, the agent's code never defines what tools exist or how to execute them — it asks the MCP server at runtime (`session.list_tools()`) and dispatches generically (`session.call_tool()`), regardless of what the server actually offers.

## How it's different from hand-written tools (Projects 1-4)

| | Hand-written tools | MCP |
|---|---|---|
| Tool schema | Defined manually in code | Discovered from the server at runtime |
| Dispatch | `if block.name == "x": ...` per tool | Generic `session.call_tool(name, input)` |
| Adding a new tool | Requires code changes | Just connect to a server that has it |

## Setup

Requires Node.js (for `npx`) in addition to Python:
\`\`\`bash
pip install -r requirements.txt
\`\`\`

Create a `.env` file in the project root:
\`\`\`
ANTHROPIC_API_KEY=your-key-here
\`\`\`

Create a sandbox directory (scopes what the MCP server can access):
\`\`\`bash
mkdir sandbox
\`\`\`

## Run

\`\`\`bash
python agent.py
\`\`\`

Example task: *"Create a file called notes.txt with the text 'Project 5 MCP test' in it, then read it back to confirm."*

## What's new vs. Projects 1–4

- **Standardized tool protocol (MCP)** — tools are exposed by an external server, not defined in the agent's own code
- **Dynamic tool discovery** — the agent's available tools are decided at runtime by whatever server it connects to
- **Async programming** — MCP communication is client-server based, requiring `async`/`await` rather than synchronous function calls

## Why this project

Project 5 of a series exploring agent-building from first principles, progressing from a single-tool agent to multi-tool, memory,
self-correction, MCP integration, frameworks, and multi-agent systems.