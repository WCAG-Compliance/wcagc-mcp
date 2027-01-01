# wcagc-audit-fix

An Agent Skill that audits web pages and PDFs for WCAG 2.2 accessibility
barriers with real scans from [wcagc](https://wcagc.com) (axe-core under the
hood), prioritizes findings by user impact, produces copy-pasteable fixes,
applies them only with your approval, and re-scans to verify.

Works in any agent that supports the Agent Skills format (a folder with
`SKILL.md`): Claude Code, Codex, Cursor, and others. The skill itself contains
no scan logic; scans run through the wcagc MCP server.

> Automated scanning finds roughly 30–57% of accessibility barriers. This
> skill never claims WCAG conformance or legal compliance (EAA, ADA, Section
> 508, EN 301 549). Keyboard and screen reader testing by a human remains
> necessary.

## 1. Connect the wcagc MCP server

### Hosted (recommended for Claude web/desktop/mobile, ChatGPT)

Add a remote MCP connector with this URL and sign in through the wcagc
OAuth flow:

```
https://mcp.wcagc.com/mcp
```

### Local (Claude Code, Cursor, Codex, other stdio clients)

Create an `mcp:scan` API key in wcagc under **Settings → API keys**
(available on every plan; daily quota on Free/Starter, unlimited on
Pro/Agency), then configure the client:

```json
{
  "mcpServers": {
    "wcagc": {
      "command": "npx",
      "args": ["-y", "@wcagc/mcp"],
      "env": {
        "WCAGC_MCP_KEY": "<your mcp:scan API key>"
      }
    }
  }
}
```

Keep the key in the client config or environment, never in chat or in a repo.

Docs: https://wcagc.com/integrations/mcp

## 2. Install the skill

### Claude Code

```bash
# personal (all projects)
cp -r wcagc-skill ~/.claude/skills/wcagc-audit-fix

# or per project
mkdir -p .claude/skills && cp -r wcagc-skill .claude/skills/wcagc-audit-fix
```

### Codex

```bash
mkdir -p ~/.codex/skills && cp -r wcagc-skill ~/.codex/skills/wcagc-audit-fix
```

### Cursor and other Agent Skills clients

Copy the `wcagc-skill` folder into the client's skills directory, keeping
`SKILL.md` and `references/` together. If your client has no skills support,
the same workflow works by pasting `SKILL.md` into the conversation with the
wcagc MCP server connected.

## 3. Use it

- "Audit https://example.com/checkout for accessibility and show the blockers first"
- "Scan my pricing and signup pages, group findings by root cause"
- "Is this PDF accessible? Check it against PDF/UA"
- "Apply the approved fixes, then re-scan and show before/after"

The agent scopes the target with you, scans via wcagc, reports findings in
user-impact order with criterion numbers and ready fixes, changes code only
after you approve the set, and verifies with a re-scan.

## Tools the skill uses

Verified against npm `@wcagc/mcp` 0.9.0: `scan_url`, `check_pdf`, `get_scan`,
`get_findings` (all plans); `list_sites`, `scan_site`, `get_run`,
`get_run_findings`, `get_root_causes`, `run_journey`, `get_trends` (Pro+).
Scans spend your wcagc scan allowance; the skill states the count before bulk
work.

## License and attribution

MIT. The prioritization-by-user-impact approach and copy-pasteable-fix format
were inspired by the open `accessibility-audit` skill from
[ApexYard](https://github.com/me2resh/apexyard) by me2resh (MIT); no text was
copied, and unlike that grep-based skill this one runs on real wcagc scans.
