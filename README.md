# MCP Flight Demo - Step 1 (Setup with 'uv)

## 1) Install uv :
### macOS/Linux
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
Windows
```
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
## 2) Create the local env and install dependencies from pyproject/uv.lock :
```bash
uv sync
```
## 3) Sanity check : Verify the CLI is available
```bash
uv run mcp --help
```