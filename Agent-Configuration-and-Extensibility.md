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

### Types of hooks

The following types of hooks are available:

* **userPromptSubmitted**: Executed when the user submits a prompt to the agent. Can be used to log user requests for auditing and usage analysis.
* **preToolUse**: Executed before the agent uses any tool (such as bash, edit, view). This is the most powerful hook as it can approve or deny tool executions. Use this hook to block dangerous commands, enforce security policies and coding standards, require approval for sensitive operations, or log tool usage for compliance.
* **postToolUse**: Executed after a tool completes execution (whether successful or failed). Can be used to log execution results, track usage statistics, generate audit trails, monitor performance metrics, and send failure alerts.
* **errorOccurred**: Executed when an error occurs during agent execution. Can be used to log errors for debugging, send notifications, track error patterns, and generate reports.

