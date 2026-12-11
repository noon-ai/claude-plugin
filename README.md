# Noon for Claude

Connects Claude to your [Noon](https://www.noon.ai) workspace through one MCP server, `https://noon.fly.dev/mcp/agent`, with two tools:

- `noon_read`: list what Noon can do, look up a tool, and run tools that only read
- `noon_write`: run a tool that changes something

The tools never send messages.
