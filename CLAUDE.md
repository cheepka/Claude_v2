# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Node.js project using the **Claude Agent SDK** (`@anthropic-ai/claude-agent-sdk` v0.1.55). The SDK enables programmatic creation of AI agents with Claude Code's capabilities - agents that can understand codebases, edit files, run commands, and execute complex workflows.

## Requirements

- **Node.js**: 18.0.0 or higher
- **Peer Dependencies**: `zod` ^3.24.1 (required for schema validation)

## Development Commands

```bash
# Install dependencies
npm install

# Run JavaScript files using the SDK
node <filename>.js

# Run TypeScript files (requires ts-node or similar)
npx ts-node <filename>.ts
```

## Core SDK Architecture

### API Patterns

The SDK provides three main APIs for different use cases:

1. **One-shot queries** - `query()` function for single-turn interactions
2. **Multi-turn sessions** - `unstable_v2_createSession()` for persistent conversations
3. **Custom tools** - `createSdkMcpServer()` for defining SDK-native MCP tools

### Key Concepts

**Sessions and Messages**
- Sessions maintain conversation state across multiple turns
- Messages are typed as `SDKUserMessage`, `SDKAssistantMessage`, `SDKResultMessage`, etc.
- All messages include `session_id` and `uuid` for tracking

**Permissions**
- Permission modes: `default`, `acceptEdits`, `bypassPermissions`, `plan`, `dontAsk`
- Use `canUseTool` callback to implement custom permission logic
- Permission updates can be scoped to `session`, `userSettings`, `projectSettings`, or `localSettings`

**Hooks**
- Hook events: `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `SessionStart`, `SessionEnd`, `Stop`, `SubagentStart`, `SubagentStop`, `PreCompact`, `PermissionRequest`, `Notification`
- Hooks execute shell commands in response to events
- Return `HookJSONOutput` to control flow (continue, suppress output, block, etc.)

**Agents**
- Define custom agents with `AgentDefinition`: description, tools, disallowedTools, prompt, model
- Agents can inherit model from parent or use specific models (sonnet, opus, haiku)
- Useful for creating specialized sub-agents for specific tasks

**MCP Servers**
- Configure external MCP servers via `stdio`, `sse`, `http`, or in-process `sdk` transport
- SDK MCP servers run in the same process using `createSdkMcpServer()`
- Define custom tools with `tool()` helper and zod schemas

### Important Options

When calling `query()` or creating sessions, key options include:

- `model` - Claude model to use (e.g., 'claude-sonnet-4-5-20250929')
- `cwd` - Working directory for file operations
- `permissionMode` - How to handle permission requests
- `maxTurns` - Limit conversation length
- `maxBudgetUsd` - Cost ceiling for the session
- `systemPrompt` - Custom system prompt or preset
- `outputFormat` - For structured outputs (JSON schema)
- `mcpServers` - External MCP server configurations
- `hooks` - Event-based callbacks
- `agents` - Custom agent definitions
- `allowedTools` / `disallowedTools` - Tool restrictions
- `resume` - Resume from previous session ID
- `continue` - Continue from last message in resumed session

### Message Flow

1. User sends prompt via `query()` or `session.send()`
2. SDK spawns Claude Code subprocess with configuration
3. Agent processes message, may use tools (Bash, FileEdit, Grep, etc.)
4. Permission checks occur via `canUseTool` or hooks
5. Messages stream back: `SDKPartialAssistantMessage` during generation
6. Final result: `SDKResultMessage` with usage, cost, and outcome

### Tool System

Built-in tools available to agents:
- **File operations**: FileRead, FileWrite, FileEdit, Glob, Grep, NotebookEdit
- **Execution**: Bash, BashOutput, KillShell
- **Agent control**: Agent (spawn sub-agents), ExitPlanMode, TodoWrite
- **Web**: WebFetch, WebSearch
- **MCP**: McpInput, ListMcpResources, ReadMcpResource
- **User interaction**: AskUserQuestion

## TypeScript Definitions

The SDK includes comprehensive TypeScript definitions:
- `sdk.d.ts` - Main SDK types and interfaces
- `sdk-tools.d.ts` - Tool input schemas

All SDK functions are fully typed. Import types from the package:

```typescript
import type {
  SDKMessage,
  SDKUserMessage,
  SDKAssistantMessage,
  Options,
  Query
} from '@anthropic-ai/claude-agent-sdk';
```

## Session Management

**Creating sessions:**
```javascript
const session = unstable_v2_createSession({
  model: 'claude-sonnet-4-5-20250929',
  pathToClaudeCodeExecutable: './node_modules/@anthropic-ai/claude-agent-sdk/cli.js'
});
```

**Resuming sessions:**
- Sessions are identified by `session_id`
- Use `resume: sessionId` option to continue a previous conversation
- Use `resumeSessionAt: messageUuid` to resume from a specific message
- Set `forkSession: true` to create a new session ID while replaying history

## Error Handling

Assistant messages may include error types:
- `authentication_failed` - API key issues
- `billing_error` - Payment or quota problems
- `rate_limit` - Too many requests
- `invalid_request` - Malformed input
- `server_error` - Anthropic API errors
- `unknown` - Other errors

Result messages have subtypes for errors:
- `error_during_execution` - Exception during execution
- `error_max_turns` - Exceeded turn limit
- `error_max_budget_usd` - Exceeded cost limit
- `error_max_structured_output_retries` - Too many validation failures

## Best Practices

- Use `haiku` model for simple, straightforward tasks to minimize cost and latency
- Set `maxBudgetUsd` to prevent runaway costs
- Implement `canUseTool` for fine-grained permission control
- Use hooks for logging, monitoring, or custom workflows
- Define custom agents for specialized, reusable tasks
- Leverage MCP servers for domain-specific tools
- Always handle `AbortError` when using abort controllers
- Stream partial messages with `includePartialMessages: true` for real-time UX

## Documentation

Official documentation: https://docs.claude.com/en/api/agent-sdk/overview
GitHub repository: https://github.com/anthropics/claude-agent-sdk-typescript
Migration guide: https://docs.claude.com/en/docs/claude-code/sdk/migration-guide
