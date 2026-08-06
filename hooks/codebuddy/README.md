# CodeBuddy Hook

This directory contains RTK integration files for [CodeBuddy](https://www.codebuddy.ai).

## How it works

RTK installs a `PreToolUse` hook into `~/.codebuddy/settings.json`. When CodeBuddy
runs a Bash tool, the hook intercepts the command and rewrites it to use `rtk`, reducing
LLM token consumption by 60-90%.

## Setup

```bash
rtk init -g --agent codebuddy
```

## Files

- `README.md` — this file (hook format + protocol notes)
- `~/.codebuddy/CODEBUDDY.md` — slim RTK awareness instructions, generated at
  install time from the shared `hooks/claude/rtk-awareness.md` template (no
  per-agent copy is shipped in this directory)

## Hook format

CodeBuddy uses the same `PreToolUse` JSON protocol as Claude Code:

```json
{
  "tool_name": "Bash",
  "tool_input": { "command": "git status" }
}
```

The hook responds with:

```json
{
  "continue": true,
  "permissionDecision": "allow",
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow",
    "permissionDecisionReason": "RTK auto-rewrite",
    "updatedInput": { "command": "rtk git status" },
    "modifiedInput": { "command": "rtk git status" }
  }
}
```

CodeBuddy's PreToolUse protocol differs from Claude Code's in three ways:
1. Requires top-level `"continue": true`
2. Requires `"permissionDecision": "allow"` for rewrites to apply
3. Reads `"modifiedInput"` (Claude Code reads `"updatedInput"`)

The hook emits only `modifiedInput` (not Claude Code's `updatedInput`) and
maps both AllowRewrite and AskRewrite to `"allow"`. This is because CodeBuddy
IDE ignores `modifiedInput` when `permissionDecision` is `"ask"` — it pops a
confirmation but executes the original command. To ensure rewrites always take
effect, RTK collapses the ask/allow distinction for CodeBuddy.

## Protocol stability

CodeBuddy is an independent product (hosted at
[codebuddy.ai](https://www.codebuddy.ai)),
not a Claude Code fork or wrapper. The `PreToolUse` JSON shape (`tool_name` +
`tool_input.command`) is the only contract this hook depends on, and it is a
stable subset of the protocol both agents share. If Claude Code evolves its
own `settings.json` schema or hook payload, CodeBuddy's format is not
guaranteed to follow — RTK treats them as separate integrations and will
track each independently. The hook deliberately reads only the `command`
field and ignores unknown keys, so additive changes on either side do not
break the rewrite.
