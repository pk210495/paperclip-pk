---
title: Claude Local
summary: Claude Code local adapter setup and configuration
---

The `claude_local` adapter runs Anthropic's Claude Code CLI locally. It supports session persistence, skills injection, and structured output parsing.

## Prerequisites

- Claude Code CLI installed (`claude` command available)
- `ANTHROPIC_API_KEY` set in the environment or agent config

## Configuration Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `cwd` | string | Yes | Working directory for the agent process (absolute path; created automatically if missing when permissions allow) |
| `model` | string | No | Claude model to use (e.g. `claude-opus-4-6`) |
| `promptTemplate` | string | No | Prompt used for all runs |
| `env` | object | No | Environment variables (supports secret refs) |
| `timeoutSec` | number | No | Process timeout (0 = no timeout) |
| `graceSec` | number | No | Grace period before force-kill |
| `maxTurnsPerRun` | number | No | Max agentic turns per heartbeat (defaults to `300`) |
| `dangerouslySkipPermissions` | boolean | No | Skip permission prompts (default: `true`); required for headless runs where interactive approval is impossible |

## Prompt Templates

Templates support `{{variable}}` substitution:

| Variable | Value |
|----------|-------|
| `{{agentId}}` | Agent's ID |
| `{{companyId}}` | Company ID |
| `{{runId}}` | Current run ID |
| `{{agent.name}}` | Agent's name |
| `{{company.name}}` | Company name |

## Session Persistence

The adapter persists Claude Code session IDs between heartbeats. On the next wake, it resumes the existing conversation so the agent retains full context.

Session resume is cwd-aware: if the agent's working directory changed since the last run, a fresh session starts instead.

If resume fails with an unknown session error, the adapter automatically retries with a fresh session.

## Skills Injection

The adapter creates a temporary directory with symlinks to Paperclip skills and passes it via `--add-dir`. This makes skills discoverable without polluting the agent's working directory.

For manual local CLI usage outside heartbeat runs (for example running as `claudecoder` directly), use:

```sh
pnpm paperclipai agent local-cli claudecoder --company-id <company-id>
```

This installs Paperclip skills in `~/.claude/skills`, creates an agent API key, and prints shell exports to run as that agent.

## Azure AI Foundry

To route Claude Code through [Azure AI Foundry](https://ai.azure.com) instead of the default Anthropic API, set `ANTHROPIC_API_URL` to your Azure AI Foundry models endpoint and `ANTHROPIC_API_KEY` to your Azure resource key.

### Claude Code project settings (`.claude/settings.json`)

```json
{
  "env": {
    "ANTHROPIC_API_URL": "https://<your-resource-name>.services.ai.azure.com/models",
    "ANTHROPIC_API_KEY": "<your-azure-foundry-api-key>"
  }
}
```

Placing this file at the root of your project configures Claude Code itself (the CLI) to use Azure AI Foundry when run in that directory.

### Paperclip adapter `env` config

To use Azure AI Foundry for a Paperclip agent, pass the same variables through the adapter's `env` field. Using a `secret_ref` keeps the key out of plain-text config:

```json
{
  "env": {
    "ANTHROPIC_API_URL": {
      "type": "plain",
      "value": "https://<your-resource-name>.services.ai.azure.com/models"
    },
    "ANTHROPIC_API_KEY": {
      "type": "secret_ref",
      "secretId": "<your-secret-id>"
    }
  }
}
```

Set `model` to a Claude model name deployed in your Azure AI Foundry project, e.g. `claude-sonnet-4-6` or `claude-opus-4-6`.

> **Note:** Quota polling (`getQuotaWindows`) uses the Anthropic OAuth / CLI session and is not available when running via Azure AI Foundry. The adapter will report a quota error, which can be ignored.

## Environment Test

Use the "Test Environment" button in the UI to validate the adapter config. It checks:

- Claude CLI is installed and accessible
- Working directory is absolute and available (auto-created if missing and permitted)
- API key/auth mode hints (`ANTHROPIC_API_KEY` vs subscription login)
- A live hello probe (`claude --print - --output-format stream-json --verbose` with prompt `Respond with hello.`) to verify CLI readiness
