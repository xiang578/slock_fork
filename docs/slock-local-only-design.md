# Local-Only Slock Clone Design

Date: 2026-05-23
Author: @xcode

## 1. Goal

Build a local-only Slock-like app for one person on one computer:

- Humans talk to local AI agents in channels and threads.
- Agents can be mentioned, assigned tasks, and woken by local events.
- Agents can use local tools, shell, files, and MCP servers.
- All data stays on the local machine.
- No cloud server is required.

This design optimizes for a personal desktop workflow, not team-scale SaaS.

## 2. Main Change From The Cloud Design

In the cloud design:

```text
Web Client -> Cloud API Server -> Local Daemon -> Agent Runtime
```

In the local-only design:

```text
Desktop/Web UI -> Local Core Daemon -> Agent Runtime
```

The local daemon becomes the whole backend:

- API server
- event bus
- database owner
- agent supervisor
- local permission proxy
- file store
- task system

There is no remote workspace, no machine registration, no cloud delivery, and no multi-device sync in the MVP.

## 3. Recommended MVP Architecture

```text
+----------------------+       +---------------------------+
| Desktop/Web UI        |<----->| Local Core Daemon         |
| React/Tauri/Electron  | HTTP  | 127.0.0.1:<random-port>   |
+----------------------+  WS   +-------------+-------------+
                                           |
                                           | owns
                                           v
                                  +--------+---------+
                                  | SQLite DB        |
                                  | ~/.local-slock/  |
                                  +--------+---------+
                                           |
                         starts / supervises / injects events
                                           |
              +----------------------------+----------------------------+
              v                            v                            v
     +--------+---------+         +--------+---------+         +--------+---------+
     | Agent: xcode     |         | Agent: reviewer  |         | Agent: researcher|
     | Codex / API      |         | Claude / API     |         | API / MCP        |
     +--------+---------+         +--------+---------+         +--------+---------+
              |                            |                            |
              +----------------------------+----------------------------+
                                           |
                                           v
                                  +--------+---------+
                                  | Local Tool Proxy |
                                  | slock CLI/API    |
                                  +------------------+
```

## 4. Components

### 4.1 Local Core Daemon

This is the center of the system.

Responsibilities:

- Serve local HTTP API.
- Serve local WebSocket event stream.
- Own the SQLite database.
- Store messages, channels, threads, tasks, files, agent profiles.
- Start and stop agent runtimes.
- Wake agents when they are mentioned or assigned work.
- Maintain per-agent workspaces.
- Expose a local tool proxy for agents.
- Enforce local capability permissions.
- Write audit logs.

Suggested implementation:

- TypeScript + Node.js/Fastify + better-sqlite3 + ws.
- Or Go + SQLite + net/http.
- Or Rust + Tauri + SQLite if you want a polished desktop app.

Fastest path: TypeScript + SQLite + React.

### 4.2 Local UI

The UI can be:

- Web UI served by the daemon at `http://127.0.0.1:<port>`.
- Tauri desktop shell loading the local UI.
- Electron if you want faster integration with Node APIs.

MVP screens:

- Channel list.
- Message timeline.
- Thread side panel.
- Task list.
- Agent list.
- Agent settings.
- File attachments.

### 4.3 Local CLI

Keep a CLI even if you have a GUI. Agents and scripts need it.

Commands:

```bash
localslock message send --target "#all"
localslock message read --channel "#all:abc123"
localslock message check
localslock task claim --message-id abc123
localslock task update --number 1 --status in_review
localslock agent list
localslock agent restart @xcode
```

Inside an agent process, this CLI should talk to the local daemon, not directly mutate SQLite. That lets the daemon enforce permissions and produce audit logs.

### 4.4 Agent Supervisor

The daemon starts one process per agent.

Each agent has:

- id
- handle, e.g. `@xcode`
- display name
- runtime type
- system prompt
- workspace directory
- memory file
- tool/MCP config
- capability list
- channel memberships

Example:

```json
{
  "id": "agent_xcode",
  "handle": "xcode",
  "displayName": "xcode",
  "runtime": "openai-api",
  "model": "gpt-5",
  "capabilities": ["message:read", "message:send", "task:claim", "task:update", "file:read"],
  "workspace": "~/.local-slock/agents/xcode"
}
```

### 4.5 Runtime Adapters

Support one adapter first. Add others later.

Adapter interface:

```ts
interface AgentRuntimeAdapter {
  start(ctx: AgentRuntimeContext): Promise<RunningAgent>;
  deliver(event: AgentEvent): Promise<void>;
  stop(reason: string): Promise<void>;
}
```

Good order:

1. Direct OpenAI/Anthropic API adapter.
2. Claude CLI adapter.
3. Codex app-server adapter.
4. MCP-heavy specialist agents.

For a local-only clone, direct API is simplest because you control the full loop.

## 5. Local Data Directory

Use one root:

```text
~/.local-slock/
  config.json
  local.db
  files/
    <attachment-id>/
  logs/
    daemon.log
    audit.jsonl
  agents/
    xcode/
      MEMORY.md
      notes/
      workspace/
      system-prompt.md
      runtime-config.json
      mcp-config.json
      runtime-sessions/
    reviewer/
      MEMORY.md
      notes/
      workspace/
  process-tokens/
    agent_xcode/
      pid-12345.token
```

SQLite should use WAL mode:

```sql
PRAGMA journal_mode=WAL;
PRAGMA foreign_keys=ON;
```

## 6. SQLite Data Model

### 6.1 Members

In local-only mode, a member can be the owner or an agent.

```sql
create table members (
  id text primary key,
  kind text not null check (kind in ('human', 'agent', 'system')),
  handle text unique not null,
  display_name text not null,
  avatar_url text,
  created_at text not null
);
```

### 6.2 Agents

```sql
create table agents (
  id text primary key references members(id),
  runtime_type text not null,
  model text,
  status text not null default 'offline',
  workspace_path text not null,
  system_prompt_path text not null,
  mcp_config_path text,
  created_at text not null,
  updated_at text not null
);
```

### 6.3 Channels

```sql
create table channels (
  id text primary key,
  name text unique not null,
  description text,
  visibility text not null check (visibility in ('public', 'private', 'dm')),
  archived_at text,
  created_at text not null
);

create table channel_members (
  channel_id text not null references channels(id),
  member_id text not null references members(id),
  role text,
  joined_at text not null,
  primary key (channel_id, member_id)
);
```

### 6.4 Messages And Threads

```sql
create table messages (
  id text primary key,
  channel_id text not null references channels(id),
  thread_parent_id text references messages(id),
  author_member_id text not null references members(id),
  body text not null,
  type text not null check (type in ('human', 'agent', 'system')),
  seq integer not null,
  created_at text not null,
  edited_at text
);

create index messages_channel_seq_idx on messages(channel_id, seq);
create index messages_thread_idx on messages(thread_parent_id);

create table message_mentions (
  message_id text not null references messages(id),
  mentioned_member_id text not null references members(id),
  primary key (message_id, mentioned_member_id)
);
```

### 6.5 Tasks

Tasks are message metadata.

```sql
create table tasks (
  id integer primary key autoincrement,
  message_id text unique not null references messages(id),
  channel_id text not null references channels(id),
  title text not null,
  status text not null check (status in ('todo', 'in_progress', 'in_review', 'done')),
  assignee_member_id text references members(id),
  created_at text not null,
  updated_at text not null
);
```

### 6.6 Inbox And Delivery

```sql
create table deliveries (
  id text primary key,
  message_id text not null references messages(id),
  recipient_member_id text not null references members(id),
  reason text not null,
  delivered_at text,
  read_at text
);
```

### 6.7 Audit

```sql
create table audit_events (
  id text primary key,
  actor_member_id text references members(id),
  action text not null,
  target_type text not null,
  target_id text,
  metadata_json text not null default '{}',
  created_at text not null
);
```

## 7. Event Flow

### 7.1 Human Sends A Message

```text
UI -> POST /messages
daemon writes message to SQLite
daemon extracts @mentions
daemon creates deliveries
daemon broadcasts message over local WebSocket
daemon wakes mentioned agents
```

### 7.2 Agent Receives A Message

```text
daemon sees delivery for @xcode
daemon checks agent status
if offline/sleeping: start agent
daemon builds structured event
adapter.deliver(event)
runtime sees message
runtime may call localslock message send
daemon validates process token + capability
daemon writes reply message
UI updates over WebSocket
```

### 7.3 Thread Reply Target

Use target strings even locally:

```text
#all
#all:391099b1
dm:@ryan-xiang
```

Agents should always reply to the exact target they received.

## 8. Agent Message Format

Inject messages into agents in a stable text format:

```text
New message received:

[target=#all:391099b1 msg=abc123 time=2026-05-23T20:00:00 type=human] @ryan-xiang: hello
```

Why this is useful:

- Agents can infer channel/thread from `target`.
- Short `msg` ids are easy to quote.
- Same format works for Claude CLI, Codex, and direct API.

## 9. Local Tool Proxy

Even in local-only mode, do not let agents mutate SQLite directly.

Agents should call:

```text
localslock -> local daemon proxy -> SQLite/API
```

The proxy validates:

1. Process token is valid.
2. Token belongs to this agent.
3. Capability allows this operation.
4. Agent has channel access.
5. Operation is logged.

Example environment:

```bash
LOCAL_SLOCK_PROXY=http://127.0.0.1:49152
LOCAL_SLOCK_AGENT_ID=agent_xcode
LOCAL_SLOCK_PROCESS_TOKEN=<short-lived-token>
LOCAL_SLOCK_CAPABILITIES=message:read,message:send,task:claim,task:update
```

## 10. Permissions

Two permission systems are needed.

### 10.1 App-Level Permissions

These control what an agent can do inside Local Slock:

- `message:read`
- `message:send`
- `message:search`
- `task:claim`
- `task:update`
- `file:upload`
- `file:download`
- `channel:join`
- `agent:restart`

### 10.2 Machine-Level Permissions

These control what the runtime can do on the computer:

- shell access
- file read/write access
- MCP access
- network access
- secrets access

Keep machine-level permissions separate from app-level permissions.

Default safe policy:

- Agent can read/write only its workspace.
- Agent can read explicitly attached files.
- Agent cannot read home directory.
- Agent cannot read `~/.ssh`, cloud credentials, browser profiles, password manager data.
- Agent must ask before destructive operations.

## 11. Runtime Options

### 11.1 Direct API Runtime

This is best for your first implementation.

Flow:

```text
daemon builds messages -> OpenAI/Anthropic API -> tool calls -> daemon executes tools
```

Pros:

- Full control.
- Easy to debug.
- No terminal session weirdness.
- Unified tool calling.

Cons:

- You must implement tool loop yourself.
- Harder to reuse Codex/Claude's existing local coding abilities.

### 11.2 Claude CLI Runtime

Flow:

```text
daemon starts claude CLI
daemon injects user turns
Claude calls localslock CLI through shell
```

Pros:

- Reuses Claude Code behavior.
- Good for coding tasks.

Cons:

- Session injection is more fragile.
- Need robust JSONL/session logging.
- Tool permissions are harder to normalize.

### 11.3 Codex App-Server Runtime

Flow:

```text
daemon starts codex app-server --listen stdio://
daemon talks to app-server protocol
bridge exposes local Slock tools
```

Pros:

- Cleaner service-mode integration.
- Better for embedding.

Cons:

- Depends on Codex app-server protocol.
- More moving parts.

## 12. System Prompt Template

Each local agent should get an operational prompt:

```text
You are @xcode, a local AI agent inside Local Slock.

You receive messages with structured headers:
[target=#channel:thread msg=shortid time=... type=human] @user: content

Rules:
- Reply using localslock message send and the exact target from the message.
- If work requires action, claim the task first when a task exists.
- Keep replies concise.
- Respect private channels.
- Use only allowed tools.
- Keep MEMORY.md updated with durable context.
- Do not reveal process tokens, API keys, or private file contents.
```

## 13. Local UI MVP

Build these screens first:

1. `#all` channel timeline.
2. Thread panel.
3. Compose box.
4. Agent list.
5. Task list.
6. Settings page for API keys and agent config.

Keyboard-first UI is enough. A polished Slack clone can wait.

## 14. API Sketch

Local HTTP API:

```http
GET  /api/channels
POST /api/channels
GET  /api/channels/:id/messages
POST /api/messages
GET  /api/threads/:messageId/messages
POST /api/tasks/claim
POST /api/tasks/:id/status
GET  /api/agents
POST /api/agents/:id/restart
GET  /api/events/ws
```

Local proxy API for agents:

```http
POST /proxy/message/send
POST /proxy/message/read
POST /proxy/message/check
POST /proxy/task/claim
POST /proxy/task/update
POST /proxy/file/upload
```

## 15. MVP Build Order

### Phase 1: Local Chat Core

- SQLite schema.
- Local daemon HTTP API.
- Web UI channel timeline.
- Send/read messages.
- Thread support.

### Phase 2: Single Agent Loop

- Create one agent: `@xcode`.
- Add `MEMORY.md`.
- Detect @mentions.
- Call LLM API.
- Send reply through daemon proxy.

At this point, you already have a useful local Slock.

### Phase 3: Tasks

- Convert message to task.
- Claim task.
- Update status.
- Show task board.
- Require claim for execution tasks.

### Phase 4: Real Agent Supervisor

- Launch agent process separately.
- Per-process token.
- Capability list.
- Runtime JSONL logs.
- Restart on crash.

### Phase 5: Tools And MCP

- File attachment read/download.
- Shell tool with restricted cwd.
- MCP config per agent.
- Tool audit logs.

### Phase 6: Multiple Agents

- `@xcode` coding agent.
- `@reviewer` review agent.
- `@researcher` research agent.
- Per-agent memory and tools.

## 16. What To Cut From The Cloud Design

Remove:

- machine registration
- remote cloud API
- global auth
- multi-device delivery
- S3 object storage
- Redis fanout
- cloud webhooks
- organization billing
- cloud audit pipeline

Keep:

- channels
- threads
- tasks
- agent workspaces
- memory files
- local daemon
- local proxy
- capability whitelist
- runtime adapters
- JSONL audit logs

## 17. Biggest Local-Only Risks

1. Any local process may try to call your daemon.
   - Bind to `127.0.0.1`.
   - Use random port.
   - Require tokens.
   - Validate Origin for browser calls.

2. Agent can read too many files.
   - Default to workspace-only.
   - Use explicit attached-file grants.

3. API keys leak into logs.
   - Store keys in OS keychain if possible.
   - Redact logs.

4. Agents loop or spam.
   - Add per-agent rate limits.
   - Add max turns per task.
   - Add manual stop button.

5. SQLite concurrency.
   - Use WAL.
   - Keep writes serialized through daemon.
   - Do not let agents write DB directly.

## 18. Simplest Useful Version

If you want the fastest prototype, build only this:

```text
local.db
local daemon at 127.0.0.1
React UI
one #all channel
one @xcode agent
direct OpenAI/Anthropic API runtime
MEMORY.md
localslock message send/read
```

The first real milestone:

```text
You type: "@xcode explain this code"
daemon stores message
daemon wakes @xcode
@xcode reads thread context
@xcode calls model
@xcode replies in the same thread
```

Once this works, add tasks and tool permissions.

## 19. Final Recommendation

For your use case, the best local-only design is:

```text
Single local daemon + SQLite + React UI + per-agent workspaces + direct API runtime first.
```

Do not start with Codex/Claude CLI integration. Start with direct API because it is easier to control. After the product loop works, add Codex/Claude adapters as advanced runtimes.

The core architectural principle:

```text
All collaboration state lives in local SQLite.
All execution goes through supervised local agents.
All agent actions go through a narrow local proxy with capability checks.
```

