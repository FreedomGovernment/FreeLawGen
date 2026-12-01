---
name: us-torts-law
description: US torts casebooks for litigation work.
category: legal
---

# US Torts

## Source Files

`<freedom-government-root>/LawSchool/1L-Courses/Torts/`

- `torts-karlan.md` — 3.3 MB, Karlan Torts Materials Fall 2015 (Pam Karlan). Introduction to torts, Scott v. Harris, intentional torts, negligence, strict liability.
- `torts-ziegler.md` — 4.8 MB, Torts (Mary R. Ziegler). Introduction, snapshot of the system, Hammontree v. Jenner, Vosburg v. Putney, intentional torts, Garratt v. Dailey.
- `torts-zittrain-weinstock.md` — 3.2 MB, Torts! (Jonathan Zittrain & Jordi Weinstock). Assault and battery, Vosburg v. Putney, Alcorn v. Mitchell, Picard v. Barry Pontiac-Buick, Garratt v. Dailey, Restatement approach.

## When to Use

- When analyzing intentional torts (assault, battery, false imprisonment)
- When researching negligence, duty, breach, causation, or damages
- When examining strict liability or products liability
- When working with tort remedies or defenses

## Usage

```
# Search for a specific topic
grep -n "negligence" <freedom-government-root>/LawSchool/1L-Courses/Torts/torts-ziegler.md
grep -n "assault" <freedom-government-root>/LawSchool/1L-Courses/Torts/torts-zittrain-weinstock.md
grep -n "Scott v. Harris" <freedom-government-root>/LawSchool/1L-Courses/Torts/torts-karlan.md

# Search across all torts casebooks
grep -rn "battery" <freedom-government-root>/LawSchool/1L-Courses/Torts/
```

## Related Skills

- `us-civil-law` — Procedure for tort actions
- `federal-rules-of-civil-proceedures` — FRCP for procedural rules
- `litigation-filing-workflow` — Filing workflow for court submissions

## Publication and Confidentiality

This skill is open-source (MIT) and published in `Skills/` in the FreeLawGen repository. Treat every edit as public.

- Never add personally identifiable information: real-party, personnel, or judicial names; email addresses; phone numbers; docket or case numbers; session IDs; or case-specific dates and venues. Use role descriptors and `[REDACTED]` placeholders.
- Never add closed-source IP, trade secrets, or non-public system details. Consult the operator's private denylist; when in doubt, exclude the system.
- Never add API keys, tokens, credentials, or other secrets.
- FreeLawGen and FreedomCourt are source-available; their architecture and workflow references may remain.
- Run `python3 scripts/sync_soul_and_skills.py --check` before publishing.
