# AgentFactory + AgentSupervisor Skill

A reusable skill that teaches an AI agent to design, validate, and coordinate specialized AI agents.

- **AgentFactory** turns a request into a focused agent or agent team with a clear role, model choice, tools, permissions, and limits.
- **AgentSupervisor** breaks a task into subtasks, runs them in the right order, checks the results, handles failures, and writes one final report.

It is written for a hybrid setup: local models (for example LM Studio) for sensitive or simple work, and cloud models for approved, complex work.

## Files

```text
skills/
└── agent-factory-supervisor/
    └── SKILL.md   # The full skill instructions
```

## How to use it

The skill is a set of instructions. It does not run by itself.

1. Give the skill file to your AI agent. You can:
   - add it as a skill in your agent tool, or
   - paste `SKILL.md` into the chat, or
   - tell the agent: `Read skills/agent-factory-supervisor/SKILL.md and follow it.`
2. Write your request in normal language. For example:
   - "Create an agent that reads PDF files and makes a short summary."
   - "Build a team of agents that reviews my Python project."
3. The agent asks for missing details, proposes the agent design, and shows the configuration. It asks for your approval before any action that changes something.

## What is inside

`SKILL.md` covers:

- AgentFactory steps: understand the need, pick an architecture, make the configuration, validate it, register it.
- AgentSupervisor steps: plan subtasks, build the dependency graph, dispatch, monitor, validate outputs, handle failures, aggregate results.
- Model routing rules for local and cloud models.
- Tool management and security rules: least privilege, prompt injection protection, human approval, audit logging, agent isolation.
- Input and output contracts, workflows, examples, quality standards, and operational rules.

## Important note

The skill describes a full platform (orchestrator code, model gateways, storage, and so on). This repository contains only the skill file. Without that platform, an AI agent follows the rules by hand. No code runs from this repository.

## License

No license is set yet. Add one if you want others to reuse this skill.
