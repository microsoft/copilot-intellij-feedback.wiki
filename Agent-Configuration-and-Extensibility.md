This page describes how Copilot for JetBrains can be configured and extended through a set of configuration files to influence agent behavior and adapt to different development workflows.

> This page currently covers Skills and Hooks. Additional instruction and prompt configuration will be added in later sections.

# Skills

### What are Skills
Agent skills are folders of instructions, scripts, and resources that Copilot can load when relevant to improve its performance in specialized tasks. The Agent Skills specification is an [open standard](https://github.com/agentskills/agentskills), used by a range of different AI systems.

### Supported Locations

* Project skills, stored in your repository (.github/skills, .claude/skills, or .agents/skills)
* Personal skills, stored in your home directory and shared across projects(~/.copilot/skills, ~/.claude/skills, or ~/.agents/skills)

# Hooks

### What are Hooks

Hooks define custom shell commands that Copilot agents can trigger at specific execution points.
They enable tighter integration between agents and local tooling or project‑specific automation.

### Supported Locations
Hooks are currently supported only at the workspace level: .github/hooks/*.hooks.json

