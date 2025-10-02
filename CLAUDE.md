# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**agentbookfactory** is a meta-agent system for generating Claude Code sub-agent configuration files. The project's core purpose is to help users create new, specialized sub-agents by describing their requirements in natural language.

## Key Architecture

### Meta-Agent System

The repository contains a `meta-agent.md` file which defines a specialized agent that acts as an "agent architect". When invoked, it:

1. Scrapes the latest Claude Code documentation for sub-agents and available tools
2. Analyzes the user's description of a desired agent
3. Generates a complete sub-agent configuration file in Markdown format with frontmatter
4. Writes the new agent to `.claude/agents/<agent-name>.md`

### Sub-Agent Configuration Structure

All sub-agents follow this standard Markdown format:

```md
---
name: <kebab-case-name>
description: <action-oriented-description-for-delegation>
tools: <comma-separated-tool-list>
model: haiku | sonnet | opus
color: <red|blue|green|yellow|purple|orange|pink|cyan>
---

# Purpose
[Role definition]

## Instructions
[Numbered step-by-step instructions]

**Best Practices:**
[Domain-specific best practices]

## Report / Response
[Output structure guidance]
```

## Development Workflow

This is a configuration-driven project with no build, test, or compilation steps. Development consists of:

1. **Creating new agents**: Use the meta-agent by invoking it with a description of the desired sub-agent
2. **Editing agent definitions**: Directly modify `.md` files in `.claude/agents/`
3. **Testing agents**: Invoke agents through Claude Code to validate behavior

## Important Guidelines

### Agent Design Principles

- **Delegation descriptions** must be action-oriented and specify *when* to use the agent (e.g., "Use proactively for...", "Specialist for...")
- **Tool selection** should be minimal - only include tools the agent actually needs
- **Model selection** defaults to `sonnet` unless specific requirements dictate otherwise
- **System prompts** should include numbered instructions and domain-specific best practices

### Documentation References

The meta-agent always fetches the latest documentation from:
- `https://docs.anthropic.com/en/docs/claude-code/sub-agents` - Sub-agent feature documentation
- `https://docs.anthropic.com/en/docs/claude-code/settings#tools-available-to-claude` - Available tools list
