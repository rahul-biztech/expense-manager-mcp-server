# Expense Tracker MCP Server

## Basic Steps

### Install uv (if not already)
Follow the installation instructions at [uv's official documentation](https://github.com/astral-sh/uv)

### Initialize and Setup
```bash
uv init
uv add fastmcp
```

### Test the server
```bash
uv run fastmcp dev main.py
```

### Run the server
```bash
uv run fastmcp run main.py
```

### Add the server to Claude Desktop
```bash
uv run fastmcp install claude-desktop main.py
```
