# Things 3 MCP Server

This is a Model Context Protocol (MCP) server for Things 3 on macOS. It allows LLMs to interact with your local Things 3 database via AppleScript.

## Features

- **List Todos**: Fetch todos from built-in lists (Inbox, Today, Upcoming, etc.)
- **Create Todo**: Create new todos with notes in specific lists.

## Prerequisites

- macOS
- Things 3 installed and running
- Node.js installed

## Installation

1. Clone this repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Build the server:
   ```bash
   npm run build
   ```

## Configuration

To use this with an MCP client (like Claude Desktop), add the following to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "things3": {
      "command": "node",
      "args": [
        "/absolute/path/to/things3-mcp/build/index.js"
      ]
    }
  }
}
```
