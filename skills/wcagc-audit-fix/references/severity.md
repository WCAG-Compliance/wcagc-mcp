# Severity rubric: prioritize by user impact

Order by what the barrier does to a person trying to finish a task, not by the
WCAG level of the criterion. A level-A failure on a decorative footer icon
matters less than a level-AA contrast failure on the checkout button.

## Tiers

### Blocker
The task cannot be completed by some users at all.
- Form field with no accessible name on a required step (4.1.2, 3.3.2)
- Keyboard trap, or interactive element unreachable by keyboard (2.1.1, 2.1.2)
- Button/link with no accessible name on a primary action (4.1.2, 2.4.4)
- Dialog that cannot be closed or returns focus nowhere (2.4.3, 2.1.2)
- Content available only as an image with no text alternative, where the
  content is the point (1.1.1)

### Serious
Content or controls are unreachable or unintelligible for a group, but a
workaround may exist.
- Informative images without alt, or alt that repeats the filename (1.1.1)
- Body-text contrast below 4.5:1; large text/UI below 3:1 (1.4.3, 1.4.11)
- Missing or broken heading outline that hides page structure (1.3.1, 2.4.6)
- Focus indicator removed or invisible (2.4.7)
- Errors identified by color alone, or not announced (1.4.1, 3.3.1, 4.1.3)
- Zoom/reflow broken at 320px width (1.4.10)

### Moderate
Usable, but with extra effort, confusion, or lost context.
- Link text like "click here" / "read more" without context (2.4.4)
- Missing landmarks (`main`, `nav`) on content-heavy pages (1.3.1)
- Redundant or verbose alt that adds noise (1.1.1)
- Inconsistent navigation or identification across pages (3.2.3, 3.2.4)
- Autocomplete missing on identity/payment fields (1.3.5)

### Minor
Polish; fix in the same pass when touching the component anyway.
- No skip link on a short page (2.4.1)
- Decorative image announced instead of `alt=""` (1.1.1)
- Title attribute duplicating visible text
- Heading level skip with no structural consequence (1.3.1)

## Sorting inside a tier

1. Blast radius: root-cause element count, then page count (`get_root_causes`).
2. Flow criticality: checkout, payment, signup, login, password reset first.
3. Effort: a one-line template fix that clears a pattern beats a redesign.

## Vocabulary

Use exactly: **blocker, serious, moderate, minor**. No numeric score, no
percentage, no grade. If wcagc returns its own severity counts, report those
as-is and map your tiers onto them transparently rather than replacing them.
