# Agent Template Notes

Local Slock agents have useful local state, but only part of it should be copied into a repository.

## Safe To Copy

- directory layout
- `MEMORY.md` template
- notes templates
- system prompt template
- runtime config schema
- MCP config shape with placeholder values
- capability names and policy examples
- adapter design notes

## Do Not Copy

- process tokens
- auth tokens
- API keys
- real MCP headers
- runtime JSONL sessions
- private channel messages
- shell history
- local secrets
- full user home paths unless necessary

## Why

The local agent workspace is both product state and execution state. Product state can be templated; execution state often contains sensitive runtime material.

The safe replication strategy is:

```text
extract structure -> replace secrets with placeholders -> remove logs -> commit template
```

