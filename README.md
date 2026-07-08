# TianNiu

A lightweight AI chat agent built with Go and React, featuring streaming message processing, tool calls, MCP integration, and multi-threaded conversations.

## Project Structure

```
tianniu-workspace/
├── tianniu/          # Backend Service (Go + Gin)
├── tianniu-frontend/ # Frontend Application (React + TypeScript)
└── docker-compose.yml
```

## Features

- **Smart Conversations**: Fluent AI model interaction with streaming responses
- **Multi-thread Management**: Create, rename, and delete conversation threads
- **Streaming Messages**: Real-time message delivery via Server-Sent Events (SSE)
- **Tool Calls**: AI can invoke external tools to fetch information
- **MCP Integration**: Connect to any MCP-compatible tool server (stdio/HTTP) to extend agent capabilities
- **Reasoning Panel**: Display the AI's thinking process (DeepSeek-R1, QwQ, etc.)
- **Bash Tool**: Execute shell commands with built-in security restrictions
- **Memory System**: Multi-level memory management (global + workspace) for context retention
- **Markdown Rendering**: Full markdown support (GFM) for AI responses and tool results
- **JWT Authentication**: User registration, login, and token-based access control
- **Context Management**: Automatic message summarization and content offloading

## Tech Stack

### Frontend
- React 19 + TypeScript
- Vite 8
- Tailwind CSS 4.0
- @assistant-ui/react, @radix-ui/react

### Backend
- Go 1.25 + Gin
- OpenAI Go SDK v3
- MCP Go SDK v1
- GORM + SQLite
- JWT authentication (golang-jwt/v5)

## Quick Start

### Clone Repository

This project uses Git submodules to manage the backend and frontend components. Clone with submodules:

```bash
git clone --recurse-submodules https://github.com/your-repo/tianniu-workspace.git
cd tianniu-workspace
```

If you already cloned without submodules, run:

```bash
git submodule init
git submodule update
```

### Local Development

1. **Configure the backend**

```bash
cd tianniu
cp config.example.json config.json
# Edit config.json with your LLM provider and tool settings
```

2. **Start the backend**

```bash
cd tianniu
go run ./tianniu/main.go
```

The server runs on `http://localhost:8080`

3. **Start the frontend**

```bash
cd tianniu-frontend
npm install
npm run dev
```

Visit `http://localhost:5173`

### Docker Deployment

```bash
cd tianniu
cp config.example.json config.json
# Edit config.json with your API keys
docker compose up -d --build
```

- Frontend: http://localhost:80
- Backend API: http://localhost:8080

## Supported Models

- OpenAI: gpt-4o, gpt-4o-mini, gpt-4-turbo
- DeepSeek: deepseek-chat, deepseek-reasoner
- Zhipu AI: GLM-5.2, GLM-4
- Qwen: QwQ, Qwen3
- Any model compatible with the OpenAI API format

## License

MIT License