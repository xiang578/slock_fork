# xcode Agent Example

This directory is a safe, sanitized template for a Local Slock coding agent.

It intentionally does not include:

- auth tokens
- API keys
- runtime session logs
- private channel history
- real MCP credentials
- real local absolute paths

Use it as a seed when creating a local agent workspace:

```text
~/.local-slock/agents/xcode/
  MEMORY.md
  notes/
  .slock/
    system-prompt.md
    runtime-config.json
    mcp-config.json
```

Recommended first runtime: `direct-api`. Add Codex or Claude adapters after the local message loop works.

