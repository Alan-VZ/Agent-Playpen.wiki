# Agent Playpen Wiki

Welcome to the documentation hub for [Agent Playpen](https://github.com/Alan-VZ/Agent-Playpen), a lightweight, local-first Python framework for experimenting with AI agents, tool calling, memory, planning strategies, and local or cloud LLM backends.

> Agent Playpen favors transparency, editability, and local experimentation over framework ceremony.

## What you can build

- Local AI assistants powered by LM Studio or Ollama
- Cloud-backed agents using OpenAI, OpenRouter, Anthropic, Groq, Together, or Azure OpenAI
- Tool-using research, file, data, and code agents
- ReAct, chain-of-thought, and tree-planning workflows
- Agents with conversation or vector-based memory
- Observable runs with execution traces and estimated token costs

## Architecture

The workbench drives an explicit Think-Act-Observe loop across planners, model backends, tools, memory, and execution traces.

![Agent Playpen architecture](https://raw.githubusercontent.com/Alan-VZ/Agent-Playpen/main/assets/agent-playpen-architecture.svg)

The core runtime is organized around six concepts:

1. **Agent** - orchestrates the reasoning and execution loop.
2. **Planner** - determines how the agent reasons and selects actions.
3. **Backend** - provides a consistent interface to local or hosted language models.
4. **Tool Registry** - describes the tools available to the model.
5. **Tool Executor** - invokes registered tools with timeout protection.
6. **Memory Manager** - maintains conversation or retrieval context.

## Quick start

### Prerequisites

- Python 3.11 or newer
- Git
- A supported local model runtime or cloud provider

### Install

```powershell
git clone https://github.com/Alan-VZ/Agent-Playpen.git
cd Agent-Playpen
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -e ".[web-tools,dev]"
Copy-Item .env.example .env
```

Configure the provider values you need in `.env`. Never commit API keys.

### Start the web UI

```powershell
python -m debugging.dashboard.server --port 8765
```

Open [http://localhost:8765](http://localhost:8765), or launch `Start Agent Playpen.cmd` on Windows.

### Run the CLI agent

```powershell
python core/runner.py `
  --task "Research local AI agent trends and summarize them." `
  --backend lm_studio `
  --planner react `
  --tools web_search fetch calculator
```

## Supported capabilities

### Model backends

- LM Studio
- Ollama
- OpenAI
- OpenRouter
- Anthropic
- Azure OpenAI
- Groq
- Together AI

### Planning strategies

- ReAct
- Chain-of-thought
- Tree planning

### Built-in tool categories

- Web search and page fetching
- Scoped filesystem operations
- Python and shell execution
- HTTP and GraphQL APIs
- CSV, JSON, and SQL data operations
- Calculator, datetime, and summarization utilities

## Documentation

- [README](https://github.com/Alan-VZ/Agent-Playpen#readme)
- [Installation and Quick-Start Guide](https://github.com/Alan-VZ/Agent-Playpen/blob/main/Installation%20and%20Quick-Start%20Guide.md)
- [Extension Guide](https://github.com/Alan-VZ/Agent-Playpen/blob/main/Extension%20Guide.txt)
- [Full Folder Structure](https://github.com/Alan-VZ/Agent-Playpen/blob/main/Full%20Folder%20Structure.md)
- [Changelog](https://github.com/Alan-VZ/Agent-Playpen/blob/main/CHANGELOG.md)
- [License](https://github.com/Alan-VZ/Agent-Playpen/blob/main/LICENSE)

## Project status

Agent Playpen is an experimental framework for learning, prototyping, and local AI experimentation. It is not currently intended for mission-critical production workloads.

## Contributing

Contributions and experiments are welcome. Before opening a change:

1. Review the existing architecture and conventions.
2. Keep new components modular and explicit.
3. Add or update tests for behavior changes.
4. Avoid committing secrets, local environment files, or generated runtime data.

Use [GitHub Issues](https://github.com/Alan-VZ/Agent-Playpen/issues) for bugs, feature ideas, and design discussions.