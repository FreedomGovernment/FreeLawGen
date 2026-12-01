---
name: us-contract-law
description: "Use to research U.S. Contract Law precedents and rules."
version: 0.1.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [legal, contracts, us-law, 1L, law-school]
    related_skills: [us-civil-law, us-tort-law]
---

# U.S. Contract Law & Casebooks

This skill provides the workflow for researching U.S. Contract Law using the massive 1L Law School casebook library.

## File Locations
Located in `<freedom-government-root>/LawSchool/1L-Courses/Contracts/`:
- `contracts-coates.md` (~2.58 MB)
- `contracts-happiness-and-heartbreak-kennedy.md` (~2.28 MB)
- `contracts-casebook-bar-gill.md` (~1.92 MB)

## When to Use
- Researching contract formation, breach, remedies, consideration, unconscionability, and the Uniform Commercial Code (UCC) Article 2.
- Finding landmark contracts precedents (e.g., *Hawkins v. McGee*, *Williams v. Walker-Thomas Furniture Co.*).

## Workflow & Strict File Size Warnings
1. **EXTREME SIZE WARNING:** These casebooks are massive. **Do NOT use `read_file` on them without searching first.** You will immediately exhaust your context window.
2. **Search before reading:** Use `search_files` with `target="content"` and precise keywords (e.g., `Hawkins v. McGee`, `promissory estoppel`, `unconscionability`) to locate the exact line numbers in the casebooks.
3. **Bounded Reads:** Once you have the exact line numbers from `search_files`, use `read_file` with the `offset` parameter and a strict `limit` (e.g., 50-150 lines) to extract the specific passages.

## Publication and Confidentiality

This skill is open-source (MIT) and published in `Skills/` in the FreeLawGen repository. Treat every edit as public.

- Never add personally identifiable information: real-party, personnel, or judicial names; email addresses; phone numbers; docket or case numbers; session IDs; or case-specific dates and venues. Use role descriptors and `[REDACTED]` placeholders.
- Never add closed-source IP, trade secrets, or non-public system details. Consult the operator's private denylist; when in doubt, exclude the system.
- Never add API keys, tokens, credentials, or other secrets.
- FreeLawGen and FreedomCourt are source-available; their architecture and workflow references may remain.
- Run `python3 scripts/sync_soul_and_skills.py --check` before publishing.
