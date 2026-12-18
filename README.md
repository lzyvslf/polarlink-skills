# Polarlink Skills

Agent Skills for foreign trade / industrial product teams, served over MCP.

- **Remote MCP (Streamable HTTP, read-only, no API key):** `https://polarlinkhub.com/pwb/api/mcp`
- **Skill index:** https://polarlinkhub.com/skills/
- **Provider:** Polarlink 星枢 · https://polarlinkhub.com

## Skills

| Skill | Use it for | Output |
|---|---|---|
| [`export-quote`](skills/export-quote/SKILL.md) | Product specs + customer inquiry → English spec sheet, inquiry reply, quotation draft | Missing-info list, English spec sheet, reply, quote draft, Chinese review points |
| [`product-data-audit`](skills/product-data-audit/SKILL.md) | Product title / attributes / specs / detail copy audit | Issue list with severity, missing fields, fix suggestions, human review checklist |

Both are designed for real B2B workflows: they ask for missing facts, mark assumptions/TBD, never invent price, standard or certification, and keep a human review step.

## Use over MCP

The server implements the MCP Skills extension (`io.modelcontextprotocol/skills`): `skills/list`, `skills/get`, `resources/read` and `resources/list`.

- Claude Code / clients with Skills over MCP: add the HTTP MCP URL above (Streamable HTTP).
- Feishu aily: MCP → create enterprise custom MCP → URL above, endpoint type Streamable HTTP.
- Local debugging: `curl` JSON-RPC POST to the URL.

## Use as a folder skill

Copy `skills/export-quote/` or `skills/product-data-audit/` into your agent's skills directory (Claude Code, Codex, WorkBuddy, etc.). `SKILL.md` uses Agent Skills YAML frontmatter and `metadata.version`.

## Boundaries

- Not an auto-quotation robot; prices, terms, standards, certifications and compliance conclusions must be confirmed by your team.
- Does not replace customs, certification, legal or platform-review advice.
- No customer data or API keys are included. The hosted MCP endpoint is read-only and serves public instructions only.

## License

MIT