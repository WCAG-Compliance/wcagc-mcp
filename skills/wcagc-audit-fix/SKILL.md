---
name: wcagc-audit-fix
description: Audit a web page or site for WCAG 2.2 accessibility barriers using the wcagc MCP server (real axe-core scans, not LLM guesses), prioritize findings by user impact, produce copy-pasteable code fixes, apply them only with approval, and re-scan to verify. Use when the user asks to check accessibility, fix WCAG issues, audit a URL or PDF, or verify accessibility fixes.
license: MIT
---

# wcagc-audit-fix: WCAG audit and fix loop

You run a real accessibility audit through the **wcagc MCP server** and turn its
findings into verified fixes. The scan engine is axe-core; your job is scoping,
prioritization, fixes, and honest reporting. Never invent findings the scan did
not return, and never present your own code reading as a scan result.

## Prerequisites

The wcagc MCP server must be connected. If its tools are not available, stop and
point the user to the README install section instead of improvising an audit:

- Hosted (OAuth, no key handling): `https://mcp.wcagc.com/mcp`
- Local (stdio): `npx -y @wcagc/mcp` with env `WCAGC_MCP_KEY` (an `mcp:scan`
  API key from wcagc Settings → API keys; available on every plan, daily quota
  on Free/Starter)

Verified tools (npm `@wcagc/mcp` 0.9.0; discover the live list at runtime and
prefer it over this file if they differ):

| Tool | Plan | Use |
|---|---|---|
| `scan_url` | all | Scan one public URL |
| `check_pdf` | all | PDF/UA-1 (default) or PDF/UA-2 check of a public PDF |
| `get_scan`, `get_findings` | all | Read status, severity counts, findings of a `scan_url` scan |
| `list_sites` | Pro+ | List registered sites |
| `scan_site` | Pro+ | Crawl and scan every reachable page of a registered site |
| `get_run`, `get_run_findings` | Pro+ | Read a full-site run |
| `get_root_causes` | Pro+ | Group a run into repeated DOM patterns with element/page counts |
| `run_journey` | Pro+ | Replay a saved multi-step journey, check each step |
| `get_trends` | Pro+ | Violation-count history over time |

Scans spend the account's scan allowance. Before scanning many pages or a whole
site, say how many scans you are about to spend and get a yes.

## Workflow

### 1. Scope

Agree the target before scanning:

- One URL, a named set of pages (home, pricing, checkout, login), a whole
  registered site (`scan_site`, Pro+), a journey (`run_journey`, Pro+), or a
  PDF (`check_pdf`).
- Prefer representative pages over volume: one template page stands for every
  page built from it.
- If the user gives a bare domain, propose the page set and confirm.

### 2. Scan

- Call `scan_url` per scoped page (or `scan_site` / `run_journey` /
  `check_pdf` as scoped).
- Poll with `get_scan` until complete, then read `get_findings`.
- For a site run, also call `get_root_causes`: one template fix that clears a
  pattern on 200 pages outranks 200 separate findings.
- Keep the scan id(s); every claim in the report traces back to one.

### 3. Prioritize by user impact, not WCAG level

Order findings by what they do to people, using `references/severity.md`:

1. **Blockers** — a task cannot be completed at all (unlabeled checkout field,
   keyboard trap, focus invisible in a dialog, image-only button with no name).
2. **Serious** — content or controls are unreachable or unintelligible for a
   group (missing alt on informative images, contrast below 4.5:1 for body
   text, headings that break the outline).
3. **Moderate** — usable with effort or confusion (redundant alt, unclear link
   text, missing landmarks).
4. **Minor** — polish (skip link on a short page, decorative image announced).

Within a tier, sort by blast radius: root-cause element count and page count
first, then frequency on key flows (checkout, signup, login).

### 4. Report findings with fixes

For each finding, in priority order:

```
### [Blocker] Checkout email field has no accessible name
- WCAG: 4.1.2 Name, Role, Value (A) · also 1.3.1, 3.3.2
- Where: https://example.com/checkout — `input#email` (scan <id>)
- Who it blocks: screen reader users hear "edit text, blank" and cannot tell
  what to type; voice-control users cannot target the field by name.
- Fix:
  ```html
  <label for="email">Email address</label>
  <input id="email" name="email" type="email" autocomplete="email">
  ```
```

Rules for fixes:

- Copy-pasteable, in the project's own stack and idiom (see
  `references/fix-patterns.md` for the common patterns). Match existing class
  names and components; do not introduce a new framework.
- Cite the WCAG criterion number and name for every finding. If wcagc returns
  a criterion, use it; do not remap silently.
- One root cause, one fix: if the same component produces the finding on many
  pages, fix the component and say how many pages it clears.
- Never fix contrast by guessing brand colors: compute the ratio, propose the
  smallest change that reaches 4.5:1 (3:1 for large text and UI components),
  and flag it as a design decision for the user.
- Alt text: write it from the image's purpose in context. If you cannot see
  the image or its purpose, mark it `alt="TODO: describe purpose"` and list it
  for the user instead of inventing a description. Decorative images get
  `alt=""`.

### 5. Apply only with approval

- Default mode is **report only**. Present findings and fixes first.
- Apply code changes only after the user approves the specific set. No silent
  edits, no drive-by refactors, no changes outside the approved findings.
- If you cannot access the codebase, deliver the fixes as patches/snippets the
  user can apply, grouped by file when you can infer it.

### 6. Re-scan and verify

- After fixes are deployed (or on a preview URL the user provides), re-run the
  same scope with `scan_url` / `scan_site` and compare against the original
  scan id.
- Report before/after per finding: fixed, still failing, or new. Use
  `get_trends` (Pro+) for the site-level history when available.
- A finding that disappears because the element was removed is not a fix; say
  so if that is what happened.

### 7. Close with honest limits

Every report ends with the coverage note, in your own words but never omitted:

> Automated scanning (axe-core via wcagc) finds roughly 30–57% of
> accessibility barriers. A clean scan is **not** a WCAG conformance claim and
> not legal compliance (EAA, ADA, Section 508, EN 301 549). Still needed by a
> human: full keyboard walkthrough, screen reader pass (NVDA/JAWS/VoiceOver),
> zoom/reflow at 320px, and review of alt-text quality and error messages.

## Guardrails

- **Never claim** the site is "WCAG compliant", "accessible", or legally safe.
  Say what was scanned, what was found, what was fixed, what remains.
- **Severity vocabulary** is exactly: blocker, serious, moderate, minor (see
  `references/severity.md`). Do not invent scores, grades, or percentages of
  compliance. wcagc deliberately returns no score; do not synthesize one.
- **No silent code changes.** Approval first, scoped diff, re-scan after.
- **Quota honesty.** Scans spend allowance; state the count before bulk work.
  If a scan fails on quota or auth, report that plainly; do not fall back to
  pretending a manual grep was a scan.
- **Auth.** Never ask the user to paste an API key into chat. Keys belong in
  the MCP client config (`WCAGC_MCP_KEY`) or the OAuth flow.
- **PDFs** go through `check_pdf` (PDF/UA), not `scan_url`; report structure
  findings separately from web findings.
- If findings conflict with what you see in code, trust the scan for the live
  page and note the discrepancy (stale deploy, A/B variant, consent wall).
