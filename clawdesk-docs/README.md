# Clawdesk Documentation

**Clawdesk** is an open-source mobile app for chatting with Openclaw agents.

## Overview

Clawdesk provides a dedicated mobile interface for Openclaw, allowing users to connect to their Openclaw gateway and chat with their AI agent from anywhere.

## Quick Links

- [Openclaw Gateway Protocol](./openclaw/protocol.md)
- [Openclaw Configuration](./openclaw/configuration.md)
- [App Architecture](./architecture/overview.md)
- [Tech Stack](./tech-stack.md)
- [Implementation Plan](./plan/implementation.md)
- [WebRTC Integration](./webrtc/integration.md)
- [Security Considerations](./security/considerations.md)

## What is Openclaw?

Openclaw is an open-source AI agent framework that creates personalized AI assistants. It features:

- **Gateway**: WebSocket server that manages sessions and connections
- **Agent Runtime**: Executes agent turns with LLM inference
- **Memory System**: Stores conversation history in Markdown files
- **Skills System**: Modular capabilities via SKILL.md files
- **Multi-channel**: Supports Telegram, Discord, Slack, etc.

Clawdesk adds a **dedicated mobile app** to this ecosystem.

## Architecture Summary

```
┌─────────────────┐         ┌──────────────────┐
│   Clawdesk App  │◄───────►│  Openclaw Gateway│
│   (React Native)│ WebSocket│  (User's Machine)│
└─────────────────┘         └──────────────────┘
         │                            │
         │                            │
    Local Cache                  Memory Files
    (SQLite)                     (Markdown)
```

## Key Features

- ✅ WebSocket connection to Openclaw gateway
- ✅ QR code pairing for easy setup
- ✅ Real-time chat with streaming responses
- ✅ Markdown rendering for agent messages
- ✅ Local message cache for offline viewing
- ✅ Connection status monitoring

## Getting Started

See the [Implementation Plan](./plan/implementation.md) for detailed development steps.

## License

MIT License (same as Openclaw)
