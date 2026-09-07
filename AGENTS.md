# AGENTS.md

This file provides guidance to agents when working with code in this repository.

## Environment Setup (Non-Standard)

- **Virtual environment activation required**: Must run `source venv/bin/activate` before using `orchestrate` CLI
- **Symlink requirement**: Project must be symlinked to `/Users/Shared/orchestrate` (e.g., `ln -s /Users/niklasheidloff/Desktop/orchestrate /Users/Shared/orchestrate`)
- **MCP working directory**: watsonx-orchestrate-adk MCP server uses `/Users/Shared/orchestrate` as WXO_MCP_WORKING_DIRECTORY

## Modes

- **wxo-plan**: Planning mode for watsonx Orchestrate tasks (uses MCP, browser, skills)
- **wxo-code**: Coding mode for watsonx Orchestrate development (uses MCP, browser)
- **Advanced**: Advanced mode for watsonx Orchestrate development. This mode supports the skills to run and debug watsonx Orchestrate agents

## MCP Servers

- **watsonx-orchestrate-adk-docs**: Search/query wxO documentation (always use before authoring agents/tools)
- **watsonx-orchestrate-adk**: Direct platform access (list_tools, list_agents, chat_with_agent, import/export operations)

## Directory Structure

root
|
+-- agents
|   +-- <agent-name-1>
+-- tools
|   +-- <tool-name-1>
+-- flows
|   +-- <flow-name-1>
+-- scripts
|   +-- <script-name-1>
+-- tests
|   +-- <test-name-1>
+-- connections
|   +-- <connection-name-1>
+-- .env
+-- .env-template
+-- .gitignore
+-- bobignore
+-- ReadMe.md
+-- venv