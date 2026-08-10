# 🤖 AI Dev Team — Multi-Agent Software Development System

An autonomous multi-agent system that takes a software requirement, plans it, writes code, debugs it, tests it, and tracks the entire process — built with LangGraph + Gemini.

**Current Status: Full Dev Loop & Web Dashboard (Phase 7 Completed)**

---

## Features

- **Multi-Agent Workflow**: PM, Architect, Blueprint Validator, Planner, Coder, Reviewer, Executor, and Debugger agents working in tandem.
- **Docker Sandbox**: Executes generated code in an isolated Docker environment.
- **Interactive Web Dashboard**: React-based dashboard to visualize agent conversations, project state, and code generation in real-time.
- **State Persistence**: Uses LangGraph checkpoints and Redis/memory to save and resume workflows.
- **Token Tracking**: Built-in tracking of Gemini API token usage and cost estimations.

---

## Quick Start

### 1. Prerequisites

- Node.js 18+ installed
- Docker (for code execution sandbox)
- A Gemini API key ([get one free](https://aistudio.google.com/apikey))
- (Optional) Redis for state persistence: `docker run -d -p 6379:6379 redis:latest`

### 2. Setup

```bash
# Install root dependencies
npm install

# Install dashboard dependencies
cd dashboard && npm install && cd ..

# Create your .env file
cp .env.example .env

# Edit .env and add your GEMINI_API_KEY
```

### 3. Run the Dashboard (Recommended)

Starts the Express WebSocket server and the React Vite dashboard concurrently.

```bash
npm run dev
```
Open `http://localhost:5173` in your browser.

### 4. Run via CLI (Alternative)

You can run the system purely in the terminal:

```bash
# Option 1: Pass requirement directly
node src/index.js "Build a todo app with categories and due dates"

# Option 2: Interactive mode (it will prompt you)
node src/index.js

# Option 3: Resume an existing thread
node src/index.js --resume <thread-id>
```

---

## Project Structure

```text
ai-dev-team/
├── dashboard/             # React (Vite) frontend for real-time tracking (Phase 7)
├── server/                # Express + WebSocket backend server for dashboard
├── src/
│   ├── index.js           # CLI entry point
│   ├── agents/            # All AI agents (PM, Architect, Planner, Coder, etc.)
│   ├── config/            # LangGraph state & graph wiring
│   └── utils/             # Gemini API, Docker sandbox, token tracking
├── tests/                 # Unit & integration tests for various agents
├── .env.example           # Environment template
└── package.json           # Root package (npm run dev)
```

---

## How It Works (First Principles)

### The Graph
LangGraph models the workflow as a **directed graph**. The state moves from PM to Architect, to Planner, and into a Dev Loop (Coder ↔ Executor ↔ Debugger).

### Shared State
All nodes communicate through a **shared state object**. Instead of direct function calls, an agent writes its output to the state, and the next agent reads it.

### WebSockets & Dashboard
The server (`server/index.js`) listens for state changes and streams them via WebSockets to the React dashboard, allowing users to watch the AI team work in real-time.

### Docker Sandbox
When the code is generated, the Executor agent mounts the files into a Docker container and runs them to verify correctness, passing any errors to the Debugger agent.

---

## Testing

```bash
# Test the LangGraph skeleton (no API key needed)
npm run test:graph

# Test individual agents with real Gemini API
npm run test:pm
npm run test:architect
npm run test:planner
npm run test:sandbox
npm run test:devloop

# Run all mock/local tests
npm run test:all:mock
```

