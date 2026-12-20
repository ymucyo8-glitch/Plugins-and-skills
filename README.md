# Plugins and skills

Install in Claude Code:

    /plugin marketplace add ymucyo8-glitch/Plugins-and-skills
    /plugin install <name>@plugins-and-skills

Plugins: agent-browser, claude-mem, find-skills, 21st, taste-skill, strix, gstack

Notes:
- agent-browser: its skill drives the `agent-browser` CLI, installed separately (`npm i -g agent-browser`).
- strix: this packages the skills only; the Strix CLI is installed separately (see https://docs.strix.ai). Use only on systems you are authorized to test.
- gstack: installer plugin. After installing, run `/gstack:gstack-setup` to clone and build gstack (needs Git and Bun).
- 21st: adds the 21st.dev MCP server (https://21st.dev/api/mcp).
