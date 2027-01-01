# Task: wcagc-audit-fix agent skill, take v1 to production

Status: v1 draft in this PR under `skills/wcagc-audit-fix/`. Owner decision
(2027-01-01): ship our own AI skill for WCAG Compliance; Claude takes this
draft to production.

## Why

The market is moving from violation lists to fixes: coding agents now ship
accessibility-audit skills (for example me2resh/accessibility-audit, MIT,
part of ApexYard). That one is grep-only over source code, no live DOM, and
bound to its framework. We have something better to build on: the wcagc MCP
server with real scans. The skill should make any coding agent (Claude Code,
Codex, Cursor, generic MCP clients) run a real wcagc scan, prioritize
findings by user impact, propose copy-pasteable fixes, apply them only with
user approval, and re-scan to verify.

This is also distribution: a skill in skill catalogues and in this repo
brings users to wcagc MCP accounts.

## What v1 already contains

- `skills/wcagc-audit-fix/SKILL.md`: workflow scope, scan via wcagc MCP,
  prioritize by user impact, fixes with criterion numbers, approval gate
  before edits, re-scan before/after, mandatory limits disclaimer.
- `skills/wcagc-audit-fix/README.md`: MCP connection (hosted OAuth
  `https://mcp.wcagc.com/mcp`, local `npx -y @wcagc/mcp` with
  `WCAGC_MCP_KEY`), install per agent, MIT attribution note for the
  prioritization approach (no text copied).
- `references/severity.md`: blocker/serious/moderate/minor rubric.
- `references/fix-patterns.md`: accessible name, forms, alt, contrast,
  focus, structure, links, target size, motion.

Verified tool list (npm `@wcagc/mcp` 0.9.0 README and
wcagc.com/integrations/mcp, checked 2027-01-01): `scan_url`, `check_pdf`,
`get_scan`, `get_findings` on all plans; `list_sites`, `scan_site`,
`get_run`, `get_run_findings`, `get_root_causes`, `run_journey`,
`get_trends` on Pro+. Note: the OpenAI app review referenced 16 tools, so
the live server exposes more than the public README. The skill must check
the live tool list at runtime and never invent tools.

Unauthenticated `POST https://mcp.wcagc.com/mcp` returns 401
`Missing Authorization header`, scope `mcp:scan`, with OAuth discovery.
No demo scan is possible without a key; v1 was not live-tested.

## Production checklist

1. Live test with a real `mcp:scan` key on 2-3 real pages (one clean, one
   with known violations, one PDF). Adjust the report format to the actual
   findings payload; record example output in the skill references.
2. Confirm the full live tool list against the server; document any tools
   missing from the public README; gate Pro+ steps with a clear fallback to
   free-plan tools.
3. Test install paths end to end: Claude Code, Codex, Cursor. Fix README
   commands to what actually works; add `npx skills add` form if we publish
   to a skills catalogue.
4. Decide public home: this repo (`skills/`), separate repo, and/or skill
   catalogues (skills.sh and similar). Add catalogue metadata if needed.
5. Guardrails review: never claim legal conformance or certification;
   automated scan limits stated every run; manual checks (keyboard, screen
   reader, zoom/reflow) listed as still required; severity vocabulary only
   blocker/serious/moderate/minor; no invented scores; keys never requested
   in chat, only via OAuth or env var.
6. Add a small eval set: fixture pages with seeded violations, expected
   findings order, and a check that fixes + re-scan close them.
7. Versioning and changelog entry; link the skill from the repo README and
   from wcagc.com/integrations/mcp.
8. Announcement draft for Pavel to approve before anything is posted.

## Out of scope

- Changes to the MCP server itself, unless the live test shows a blocking
  gap; file those as separate issues.
- Stripe credits, OpenAI review, connector catalogue submission: untouched
  by this task.

## Acceptance

A user with a wcagc account can install the skill in Claude Code or Codex,
point it at a URL, get a prioritized findings report with concrete fixes,
approve edits, and see a before/after re-scan, with honest limits stated.
