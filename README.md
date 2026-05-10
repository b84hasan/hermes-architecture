# Hermes Architecture - Interactive Diagrams

This HTML page provides interactive React-based diagrams explaining the Hermes architecture, focusing on three key areas:

1. **Sessions** - How Hermes manages conversation state, persistence, and lifecycle
2. **Multi-Agent** - How `delegate_task` spawns isolated sub-agents for parallel work
3. **Directory & Applications** - How the `~/.hermes/` directory structure is used to create focused applications

## Features

- Interactive state machine diagrams for session lifecycle
- Clickable agent cards showing multi-agent roles
- Expandable directory tree visualization
- Code examples and CLI commands
- Responsive grid layout with dark theme

## Usage

Simply open `index.html` in any modern web browser. No server or build step required.

## Architecture Highlights

### Sessions
- Unique session IDs with timestamps
- SQLite + JSONL persistence
- Automatic context compression at 50% threshold
- Rich commands: `/new`, `/resume`, `/branch`, `/undo`

### Multi-Agent
- `delegate_task` API for spawning sub-agents
- Up to 3 concurrent children (configurable)
- Isolated context but shared filesystem
- Orchestrator → Worker → Result consolidation flow

### Directory Structure
```
~/.hermes/
├── config.yaml      # Main configuration
├── .env             # API keys and secrets
├── skills/          # Installed skills
├── sessions/        # Conversation history
├── logs/            # Application logs
├── profiles/        # Named configurations
└── hermes-agent/    # Source code
```

## Model
This page was architected using **Kimi 2.6**.
