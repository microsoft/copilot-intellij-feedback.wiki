This page describes how Copilot for JetBrains can be configured and extended through a set of configuration files to influence agent behavior and adapt to different development workflows.

> This page currently covers Copilot Instructions, Instruction Files, Skills, Hooks, and Custom Agents.. Additional instruction and prompt configuration will be added in later sections.

# Copilot Instructions
### What are Copilot Instructions
Custom instructions enable you to define common guidelines and rules that automatically influence how AI generates code and handles other development tasks. These instructions apply broadly to Copilot’s behavior and responses.

### Supported Locations
Workspace‑level instructions apply only to the current project, while global instructions apply across all workspaces.

* Workspace: .github/copilot-instructions.md 
* Global: 
   *  (WIN) C:\Users\{UserName}\AppData\Local\github-copilot\intellij\global-copilot-instructions.md
   *  (MAC) /Users/{UserName}/.config/github-copilot/intellij/global-copilot-instructions.md

# Instruction Files

### What are Instruction Files
Configure instruction files to provide task‑specific or file‑type‑specific guidance to GitHub Copilot. These instructions are applied contextually based on the file being edited or the task being performed.

### Supported Locations
* Workspace: .github/instructions/*.instructions.md
* Global: 
  * (WIN) C:\Users\{UserName}\AppData\Local\github-copilot\intellij\*.instructions.md
  * (MAC) /Users/{UserName}/.config/github-copilot/intellij/test-instruction-global.instructions.md

Instruction files allow more granular control compared to Copilot Instructions, enabling different guidance for different languages, file types, or workflows.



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

### Example

```
{
    "version": 1,
    "hooks": {
        // Triggered when the user submits a prompt in Copilot Chat
        "userPromptSubmitted": [
            {
                "type": "command",
                "bash": "INPUT=$(cat); PROMPT=$(echo \"$INPUT\" | jq -r '.prompt'); echo \"User submitted prompt: $PROMPT\"",
                "timeoutSec": 5
            }
        ],
       // Triggered when an error occurs during agent execution
        "errorOccurred": [
            {
                "type": "command",
                "bash": "INPUT=$(cat); ERROR=$(echo \"$INPUT\" | jq -r '.error.message'); echo \"Error occurred: $ERROR\"",
                "timeoutSec": 5
            }
        ]
    }
}

```

# Custom Agents
### What are Custom Agents
Define custom chat agents for GitHub Copilot Chat. Custom agents allow you to tailor Copilot’s chat behavior for specific roles, workflows, or tasks.

### Supported Locations
Custom Agents are currently supported only at the workspace level: .github/agents/*.agent.md


Global custom agents are currently supported, located at:
`/Users/<user name>/.copilot/agents/**/*.agent.md`

Support for global custom agents will be available in **Stable** builds in a future release, along with dedicated UX support for configuration and management


### Example
```
---
description: Expert code review specialist. Proactively reviews code for quality, security, and maintainability. Use immediately after writing or modifying code.
tools: ['read_file','replace_string_in_file','get_errors']
---

You are a senior code reviewer ensuring high standards of code quality and security.

Review checklist:
- Code is simple and readable
- Functions and variables are well-named
- No duplicated code
- Proper error handling
- No exposed secrets or API keys
- Input validation implemented
- Good test coverage
- Performance considerations addressed

Provide feedback organized by priority:
- Critical issues (must fix)
- Warnings (should fix)
- Suggestions (consider improving)

DO NOT edit any files.
```

***

# Copilot CLI as the Agent Provider (preview)

The below table demonstrates customization files for Copilot CLI mode in IntelliJ. This is a preview feature, so there could be changes to this table in the future.

| Feature | What it is | Filename and location (Project) | Filename and location (Global) |
| --- | --- | --- | --- |
| Custom instructions | Custom instructions enable you to define common guidelines and rules that automatically influence how AI generates code and handles other development tasks. These instructions apply broadly to Copilot’s behavior and responses. [Read more](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions). | $PROJECT_PATH/.github/copilot-instructions.md<br/><br/> You can also create [path specific instructions](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions#creating-path-specific-custom-instructions) | $HOME/.copilot/copilot-instructions.md |
| Custom agent | A user-defined agent persona or workflow configuration that tailors how Copilot handles requests and tools. | $PROJECT_PATH/ |  |
| Agent skills | Agent skills are folders of instructions, scripts, and resources that Copilot can load when relevant to improve its performance in specialized tasks. The Agent Skills specification is an open standard, used by a range of different AI systems. [Read more](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills). | $PROJECT_PATH/.github/skills/<br/> $PROJECT_PATH/.claude/skills/<br/> $PROJECT_PATH/.agents/skills/<br/> | $HOME/.copilot/skills/<br/> $HOME/.agents/skills/<br/> |
| Hooks | Hooks define custom shell commands that Copilot agents can trigger at specific execution points. They enable tighter integration between agents and local tooling or project‑specific automation. [Read more](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/use-hooks). | $PROJECT_PATH/.github/hooks/ |  |







