---
name: run-wxo-agent
description: Use this skill to run watsonx Orchestrate agents (wxo) via the Orchestrate ADK (Agent Developer Kit) which contains the 'orchestrate' CLI (Command Line Interface).
---

When asked to run watsonx Orchestrate agents, use a three steps process:

1. Identify the agent that needs to be run. Get a list of agents in the 'agents' folder. Pick the agent which file has been modified last.

2. Read the agent definition yaml file. Read a starter prompt from it, 
starter_prompts:
  is_default_prompts: false
  prompts:
  - id: some-id
    title: some-title
    subtitle: ''
    prompt: 'READ THIS PROMPT'

3. Trigger the agent via the MCP server 'watsonx-orchestrate-adk' and its tool 'chat_with_agent'. Pass in the agent name and prompt as input.
Do not ask the user to do any of this. Just do it directly.

Running agents in Orchestrate does not require a local Python environment and dependencies from requirements.txt do not have to be installed locally.