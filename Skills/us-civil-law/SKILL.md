---
name: us-civil-law
description: "Use to research U.S. Civil Procedure case law and rules."
version: 0.1.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [legal, civil-procedure, us-law, 1L, law-school]
    related_skills: [federal-rules-of-civil-procedure, civil-complaint-response]
---

# U.S. Civil Procedure & Casebooks

This skill provides the workflow for researching U.S. Civil Procedure precedents and academic commentary. Note that for the strict text of the FRCP, you should also use `federal-rules-of-civil-procedure`.

## File Locations
Located in `<freedom-government-root>/LawSchool/1L-Courses/Civil-Procedure/`:
- `civil-procedure-abramowicz.md` (~5.18 MB)
- `civil-procedure-cohen.md` (~3.09 MB)
- `us-civil-procedure-for-international-students-campbell.md` (~3.50 MB)

## When to Use
- Researching civil procedure doctrine, personal/subject-matter jurisdiction, Erie doctrine, pleadings, discovery, and summary judgment precedents.
- Finding landmark procedural cases (e.g., *International Shoe*, *Twombly*, *Iqbal*, *Erie Railroad*, *Celotex*).

## Workflow & Strict File Size Warnings
1. **EXTREME SIZE WARNING:** These casebooks are massive. **Do NOT use `read_file` on them without searching first.** You will immediately exhaust your context window.
2. **Search before reading:** Use `search_files` with `target="content"` and precise keywords (e.g., `Twombly plausibility`, `summary judgment burden`) to locate the exact line numbers in the casebooks.
3. **Bounded Reads:** Once you have the exact line numbers from `search_files`, use `read_file` with the `offset` parameter and a strict `limit` (e.g., 50-150 lines) to extract the specific passages.

## Publication and Confidentiality

This skill is open-source (MIT) and published in `Skills/` in the FreeLawGen repository. Treat every edit as public.

- Never add personally identifiable information: real-party, personnel, or judicial names; email addresses; phone numbers; docket or case numbers; session IDs; or case-specific dates and venues. Use role descriptors and `[REDACTED]` placeholders.
- Never add closed-source IP, trade secrets, or non-public system details. Consult the operator's private denylist; when in doubt, exclude the system.
- Never add API keys, tokens, credentials, or other secrets.
- FreeLawGen and FreedomCourt are source-available; their architecture and workflow references may remain.
- Run `python3 scripts/sync_soul_and_skills.py --check` before publishing.
