# TianNiu

[English](README.md) | [中文](README.zh-CN.md)

A lightweight AI chat agent built with Go and React, featuring streaming message processing, tool calls, MCP integration, and multi-threaded conversations.

## Project Structure

```
tianniu-workspace/
├── tianniu/          # Backend Service (Go + Gin)
├── tianniu-frontend/ # Frontend Application (React + TypeScript)
└── docker-compose.yml
```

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

### Docker Deployment

```bash
cd tianniu
cp config.example.yaml config.yaml
# Edit config.json with your API keys
docker compose up -d --build
```

- Frontend: http://localhost:3006
- Backend API: http://localhost:8006

## License

MIT License