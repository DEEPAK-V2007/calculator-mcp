# Calculator MCP Server 🧮

A beginner-friendly Model Context Protocol (MCP) server built using Python. It provides six calculator tools that AI applications such as OpenAI Codex can discover and use.

## 🚀 Features

This server provides six tools:

| Tool | Description |
|---|---|
| `add` | Adds two numbers |
| `subtract` | Subtracts two numbers |
| `multiply` | Multiplies two numbers |
| `divide` | Divides two numbers |
| `power` | Calculates exponentiation |
| `square_root` | Calculates square root |

## 🛠️ Technologies

- Python
- Model Context Protocol (MCP)
- OpenAI Codex
- STDIO transport

## 📋 Prerequisites

- Python 3.10 or newer
- VS Code (recommended)
- OpenAI Codex with MCP support

## 📥 Installation

### 1. Clone the repository

```bash
git clone https://github.com/DEEPAK-V2007/calculator-mcp.git 
```

### 2. Open the project

```bash
cd calculator-mcp
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Verify installation

```bash
python -c "from mcp.server.fastmcp import FastMCP; print('MCP installed successfully')"
```

## 🔌 Connect to OpenAI Codex

Open the Codex configuration file.

On Windows:

```powershell
notepad "$HOME\.codex\config.toml"
```

Add the following configuration. Replace the path with the actual location of your cloned `server.py` file.

```toml
[mcp_servers.calculator]
command = "python"
args = ["C:/YOUR-PATH/calculator-mcp/server.py"]
```

Save the file and restart Codex.

Open Codex MCP settings and verify that the calculator server is connected.

## 🔌 Connect to Google Antigravity

Antigravity IDE also supports custom MCP servers. We can connect the same Calculator MCP server without creating a new server.

### 1. Create the MCP configuration directory

Open PowerShell and execute:

```powershell
New-Item -ItemType Directory -Force "$HOME\.gemini\config"
```

### 2. Open the MCP configuration file

```powershell
notepad "$HOME\.gemini\config\mcp_config.json"
```

### 3. Add the Calculator MCP configuration

Paste the following JSON. Replace the path with the actual location of your cloned `server.py` file.

```json
{
  "mcpServers": {
    "calculator": {
      "command": "python",
      "args": [
        "C:/YOUR-PATH/calculator-mcp/server.py"
      ]
    }
  }
}
```

Save the file using `Ctrl + S`.

### 4. Restart Antigravity

Close and reopen Antigravity IDE, or reload its window to apply the configuration.

### 5. Verify the connection

Open the Antigravity Agent panel and ask:

```text
Show all available tools from my calculator MCP server.
```

Antigravity should discover the six calculator tools:

- `add`
- `subtract`
- `multiply`
- `divide`
- `power`
- `square_root`

### 6. Test the tools

Try these prompts in Antigravity:

- Add 125 and 375 using the calculator tool.
- Subtract 45 from 100.
- Multiply 24 by 16.
- Divide 144 by 12.
- Calculate 2 raised to the power of 10.
- Calculate the square root of 256.

**Note:** The same Python MCP server implementation can be connected to both OpenAI Codex and Google Antigravity. Each application maintains its own MCP configuration.



## 🧪 Test the tools

Try these prompts in Codex:

- Add 150 and 250 using the calculator tool.
- Multiply 25 by 8.
- Divide 100 by 5.
- Calculate the square root of 144.
- Calculate 2 raised to the power of 10.

## 🏗️ Architecture

```text
User
  |
  v
OpenAI Codex (MCP Host)
  |
  v
MCP Client
  |
  v
Calculator MCP Server
  |
  +-- add
  +-- subtract
  +-- multiply
  +-- divide
  +-- power
  +-- square_root
  |
  v
Result returned to Codex
```

## 📚 Learning Objectives

This project demonstrates:

- What Model Context Protocol is.
- How to create an MCP server using Python.
- How to expose functions as MCP tools.
- How an AI application discovers and invokes external tools.
- How to connect a local MCP server to Codex.

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository, improve the tools, and submit a pull request.

## 📄 License

MIT License.
