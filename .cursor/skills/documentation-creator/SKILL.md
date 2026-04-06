---
name: documentation-creator
description: Creates and improves technical documentation for shell commands, setup guides, and runbooks. Use when writing or rewriting Markdown docs that contain terminal commands, especially when each command and flag must be explained and the instructions should be easy to scan and follow.
---

# Documentation Creator

## Goal

Turn rough notes into documentation that is accurate, readable, and easy to execute without guessing.

## Use This Skill When

- Improving existing command-heavy docs
- Writing new setup guides or runbooks
- Explaining shell commands for readers who may not know the flags
- Reformatting technical instructions so they are easier to scan

## Default Workflow

1. Identify the audience, goal, and where commands should be run.
2. Pull placeholders like `HOST`, `USERNAME`, or file paths into an early "Replace these values" section.
3. Add prerequisites before the main steps when the reader needs tools, access, or context first.
4. Add a short command summary near the top when the doc contains a multi-step workflow or multiple paths.
5. Put conceptual explanations next to the command or flag they help explain instead of separating them into distant background sections.
6. When there is an alternate or faster path, state exactly which later steps it replaces or which path the reader should skip.
7. Rewrite the procedure as short numbered steps with one clear action per step.
8. After every command or command block, explain:
   - what the command does
   - what each flag means
   - what each important argument/path means
   - what the reader should expect to happen
9. Add troubleshooting when common errors are predictable.

## Required Standards

- Never leave a shell command unexplained.
- If a command has flags, explain every flag that appears.
- If a command has no flags, still explain the command itself and important arguments.
- Prefer short paragraphs and short bullets over dense prose.
- Call out whether a command runs on the local machine, remote server, container, or another environment.
- Keep steps in execution order.
- Use Markdown headings that make the document skimmable.
- Keep placeholders consistent across the document.
- If the doc offers multiple paths, make the branching explicit early and keep the steps for each path grouped together.
- If you introduce a "why this option" note, place it next to the relevant command, flag, or decision point.

## Recommended Structure

Use this structure by default:

````markdown
# Title

## What This Does

## Replace These Values

## Prerequisites

## Command Summary

## Steps

### Step 1. ...

Command:
```bash
...
```

What this command does:
- ...

Flag breakdown:
- `-x`: ...
- `--long-option`: ...

What to expect:
- ...
````

Add these sections when useful:

- `## Faster Option` for an alternate path
- `## Command Summary` for a quick overview of the full workflow
- `## Troubleshooting` for common failures
- `## Cleanup` for undo or removal steps

## Writing Rules

- Prefer one command per code block when that makes explanations clearer.
- If multiple commands must stay together, explain each line separately.
- Avoid unexplained jargon.
- Tell the reader what success looks like after important steps.
- Keep command examples copy-pasteable.
- Preserve security-sensitive warnings such as permissions, secrets, and cleanup steps.
- If an alternate path makes earlier or later steps unnecessary, say so in one sentence with explicit step names or commands.

## Review Checklist

- [ ] Every command is explained
- [ ] Every flag is explained
- [ ] Steps are easy to follow in order
- [ ] Local vs remote context is explicit
- [ ] Expected results are described
- [ ] Cleanup or rollback steps are included when relevant
