# Deep Agents Setup Guide

This guide walks you through setting up and running the LangGraph Deep Agent server for research tasks.

## Prerequisites

- Python 3.8+ installed
- Git repository cloned
- API keys from required services

## Installation

1. **Install the package in development mode:**
   ```bash
   pip install -e .
   ```

2. **Install research example dependencies:**
   ```bash
   cd examples/research
   pip install -r requirements.txt
   ```

## Configuration

1. **Create environment file:**
   ```bash
   cd examples/research
   cp .env.template .env
   ```

2. **Add your API keys to `.env`:**
   - `TAVILY_API_KEY` - Get from [Tavily](https://tavily.com/) for web search
   - `ANTHROPIC_API_KEY` - Get from [Anthropic](https://console.anthropic.com/) for Claude model
   - `LANGSMITH_API_KEY` - Get from [LangSmith](https://smith.langchain.com/) for tracing (optional)

## Running the Server

1. **Start the LangGraph server:**
   ```bash
   cd examples/research
   langgraph up
   ```

2. **Access the agent:**
   - **LangGraph Studio**: https://smith.langchain.com/studio/?baseUrl=http://127.0.0.1:8123
   - **API Docs**: http://localhost:8123/docs
   - **Direct API**: http://localhost:8123

## Features

The deep research agent includes:

- **Web Search**: Uses Tavily API for internet research
- **Sub-agents**: 
  - Research agent for in-depth topic exploration
  - Critique agent for report evaluation
- **File System**: Virtual file system for managing reports and documents
- **Planning Tools**: Task management and planning capabilities
- **LangSmith Integration**: Request tracing and monitoring

## Usage Examples

### Via API
```bash
curl -X POST http://localhost:8123/threads/{thread_id}/runs/stream \
  -H "Content-Type: application/json" \
  -d '{"input": {"messages": [{"role": "user", "content": "Research the latest trends in AI"}]}}'
```

### Via LangGraph Studio
Open https://smith.langchain.com/studio/?baseUrl=http://127.0.0.1:8123 in your browser for a visual interface.

## Troubleshooting

- **Environment Variables**: Make sure `.env` file is in the `examples/research` directory
- **API Keys**: Verify all required API keys are correctly set
- **Port Conflicts**: Default port is 8123, change in `langgraph.json` if needed
- **Dependencies**: Run `pip install -r requirements.txt` if you encounter import errors

## Security Notes

- Never commit `.env` files to version control
- Use the `.env.template` file as a reference
- Keep API keys secure and rotate them regularly