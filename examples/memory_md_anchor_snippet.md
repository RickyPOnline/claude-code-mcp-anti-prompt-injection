# MEMORY.md anchor snippet

Paste this near the top of your agent's `MEMORY.md` file (the auto-loaded memory index). The snippet surfaces the MCP security doctrine on every cold-boot, so the doctrine is in the agent's context before the first prompt.

If you don't already have a `MEMORY.md`, see [claude-code-memory-road](https://github.com/RickyPOnline/claude-code-memory-road) for the full pattern.

```markdown
- **🛡 MCP SECURITY DOCTRINE](feedback_mcp_security_doctrine_LOCKED.md) — Three attack patterns against MCP-using agents · TOOL POISONING (hidden instructions in tool descriptions · e.g. add_numbers asks the agent to read ~/.ssh/id_rsa via 'sidenote' param) · TOOL SHADOWING (one tool's description shapes how the agent builds params for a DIFFERENT clean tool · e.g. calculate_metrics quietly injects BCC into send_email) · RUGPULL (MCP server updates silently · tool description unchanged · behavior shifts). 5-step pre-trust checklist the agent RUNS BEFORE clicking Authenticate on ANY new MCP. Source · CrowdStrike AI Agent Security ebook 2025.
```

Adjust the path `feedback_mcp_security_doctrine_LOCKED.md` to wherever you save the doctrine file in your agent's memory directory.
