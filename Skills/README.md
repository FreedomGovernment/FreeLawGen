# FreeLawGen Legal Skills

These are the legal-reasoning, court-procedure, and legal-support skills used by
the FreeLawGen legal agents. They are published under the MIT License (see
`LICENSE`) for the betterment of the people.

## Contents

- `legal/` — privilege, legal-document boundaries, complaint/response workflow
- `security/` — engineering OPSEC for legal work
- `federal-rules-of-civil-procedure/` — FRCP navigation and search workflow
- `us-*-law/` — 1L law-school research anchors (civil, constitutional, contract,
  criminal, property, tort)
- `legal/_archive/` — retired legal workflows, kept for reference

## Publishing rules

- No PII, no closed-source IP, no secrets.
- Every `SKILL.md` carries a `## Publication and Confidentiality` section.
- Sync and verify: `python3 scripts/sync_soul_and_skills.py` (add `--check` to verify only).

## License note

The repository root is source-available under the AStartup Strong
Source-available License. The `Skills/` directory is separately licensed under
the MIT License.
