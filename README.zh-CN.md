# TianNiu

[English](README.md) | [中文](README.zh-CN.md)

一个使用 Go 和 React 构建的轻量级 AI 聊天智能体，支持流式消息处理、工具调用、MCP 集成和多线程对话。

## 项目结构

```
tianniu-workspace/
├── tianniu/          # 后端服务（Go + Gin）
├── tianniu-frontend/ # 前端应用（React + TypeScript）
└── docker-compose.yml
```

## 快速开始

### 克隆仓库

本项目使用 Git 子模块管理后端和前端组件。使用子模块方式克隆：

```bash
git clone --recurse-submodules https://github.com/your-repo/tianniu-workspace.git
cd tianniu-workspace
```

如果已经克隆但没有包含子模块，运行：

```bash
git submodule init
git submodule update
```

### Docker 部署

```bash
cd tianniu
cp config.example.yaml config.yaml
# 编辑 config.yaml 填写你的 API 密钥
docker compose up -d --build
```

- 前端：http://localhost:3006
- 后端 API：http://localhost:8006

## 许可证

MIT License