---
name: us-constitutional-law
description: "Use to evaluate U.S. constitutional law, structural boundaries, and enumerated rights."
version: 0.3.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [legal, constitutional-law, us-law, civil-rights, scotus]
    related_skills: [civil-complaint-response, federal-rules-of-civil-procedure]
---

# U.S. Constitutional Law, Government, & SCOTUS Precedents

This skill provides the workflow for researching the official U.S. Constitution primary text and the extensive 1L Law School Constitutional Law casebook library.

## File Locations

**1. Primary Constitutional Text:**
`<freedom-government-root>/<case-workspace>/Law/us-consitution.md` (Note spelling: `us-consitution.md`)
Use this for quoting the exact constitutional text, verifying enumerated powers, or arguing textualist hypocrisy.

**2. SCOTUS Precedents and Law School Casebooks:**
Located in `<freedom-government-root>/LawSchool/1L-Courses/Constitutional-Law/`:
- `constitutional-law-lessig.md` (~9.5MB): Lawrence Lessig's comprehensive Constitutional Law casebook (Fidelity & Constraint).
- `constitutional-structures-gomez-velez.md` (~4.6MB): Constitutional Structures casebook (Fall 2022).
- `constitutional-law-precedents-coble.md` (~1.5MB): Annotated and Abridged Supreme Court Cases (1793-2019).

## When to Use

- **Textual arguments:** Validating whether a specific right is explicitly enumerated in the constitutional text (e.g., arguing that the text lacks "beyond a reasonable doubt" to support 14th Amendment structural due process arguments).
- **SCOTUS Precedents:** Researching landmark cases on strict scrutiny, First Amendment retaliation, procedural due process, and equal protection (e.g., finding the factual background or exact holding of *Troxel*, *Santosky*, *Tinker*, *Cohen*).
- **Structural arguments:** Understanding federal vs. state power boundaries, the Eleventh Amendment, and Ex parte Young frameworks.

## Workflow & Strict File Size Warnings

1. **EXTREME SIZE WARNING:** The casebooks in the `LawSchool` directory are massive (up to 9.5MB / tens of thousands of lines). **Do NOT use `read_file` on them without searching first.** You will immediately exhaust your context window.
2. **Search before reading:** Use `search_files` with `target="content"` and precise keywords (e.g., `Santosky v. Kramer`, `Troxel`, `strict scrutiny`) to locate the exact line numbers in the casebooks.
3. **Bounded Reads:** Once you have the exact line numbers from `search_files`, use `read_file` with the `offset` parameter and a strict `limit` (e.g., 50-150 lines) to extract the specific passages.
4. **Primary Text Notes:** When using `us-consitution.md`, preserve original capitalization. Watch out for bracketed annotations `[]*` which indicate sections modified or superseded by later amendments (e.g., the 3/5ths compromise superseded by the 13th/14th Amendments).

## Publication and Confidentiality

This skill is open-source (MIT) and published in `Skills/` in the FreeLawGen repository. Treat every edit as public.

- Never add personally identifiable information: real-party, personnel, or judicial names; email addresses; phone numbers; docket or case numbers; session IDs; or case-specific dates and venues. Use role descriptors and `[REDACTED]` placeholders.
- Never add closed-source IP, trade secrets, or non-public system details. Consult the operator's private denylist; when in doubt, exclude the system.
- Never add API keys, tokens, credentials, or other secrets.
- FreeLawGen and FreedomCourt are source-available; their architecture and workflow references may remain.
- Run `python3 scripts/sync_soul_and_skills.py --check` before publishing.
