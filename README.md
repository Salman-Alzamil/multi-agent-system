# Multi-agent system

A set of AI agents I built and run on my own machine. Each agent has its own role, context and memory. They research the topics I follow and send me daily reports over Discord and WhatsApp.

## How it works

- Scheduled agents keep a record of what they've already reported, so the same item doesn't come up twice. If a run fails, I get an alert.
- Nothing goes outside without my approval. Text the agents read on the web or in documents is treated as data, never as instructions.
- A larger task can be split across sub-agents working in parallel, and each task goes to a model that suits it.
- An agent can also work in a real browser window. When it reaches a login, a CAPTCHA or a payment, it hands that step to me.

## Built with

OpenClaw, Claude Code, Python, PowerShell, MCP, Discord, WhatsApp
