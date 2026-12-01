---
name: federal-rules-of-civil-procedure
description: "Use to search and apply the FRCP in court simulations."
version: 0.1.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [legal, rules, procedure, civil, frcp, courts]
    related_skills: [civil-complaint-response, litigation-pleading-workbench, courtroom-simulation-orchestration]
---

# Federal Rules of Civil Procedure (FRCP)

This skill provides the workflow and anchors for using the Federal Rules of Civil Procedure (FRCP) contained within the `<case-workspace>` repository. The FRCP governs civil proceedings in United States district courts and forms the baseline procedural law for the Freedom Court simulator, unless otherwise superseded by specific fictional rules.

## File Location
The official markdown copy for this workspace is located at:
`<freedom-government-root>/<case-workspace>/Rules/federal-rules-of-civil-procedure.md`

## When to Use

- Evaluating the procedural validity of a civil complaint or answer (e.g., Rule 8, Rule 11, Rule 12).
- Determining timelines and requirements for amendments to pleadings (Rule 15).
- Naming or substituting parties (Rule 17, Rule 25).
- Requesting a jury trial (Rule 38).
- Structuring simulated district court or appellate responses and determining admissibility, discovery bounds, and judgment criteria.

## Workflow for Checking Rules

1. **Do not guess or hallucinate rule contents.** Federal rules frequently change. You must verify against the provided markdown copy of the rules (updated through December 1, 2025).
2. **Search before reading.** The FRCP file is massive (~7,800 lines). Do not use `read_file` without searching first. Its rule headings have Markdown prefixes: use a precise regex such as `^(?:#{1,6}\s+)?Rule 12\.` to locate a rule, then inspect the bounded operative text. A bare `^Rule 12\.` can return no matches even when the rule is present; broaden the heading pattern before concluding that text is missing. Subsection references in commentary are locators, not substitutes for the actual rule.
3. **Read with bounded offsets.** Once the line number is identified via `search_files`, use `read_file` with the `offset` and a `limit` of 50-100 lines to extract the specific rule text.
4. **Apply strictly but fairly.** In the Freedom Court simulations, the FRCP acts as the incorporated federal baseline (per `courtroom-simulation-orchestration`). However, always check if the Freedom Court's own `CourtRules.md` or `TrialWorkflow.md` overrides or simplifies the federal rule.

## Common Rule Anchors

- **Rule 8:** General Rules of Pleading (short and plain statement, admitting/denying).
- **Rule 10:** Form of Pleadings (captions, paragraphs, exhibits).
- **Rule 11:** Signing Pleadings, Motions, and Other Papers; Representations to the Court; Sanctions.
- **Rule 12:** Defenses and Objections (motions to dismiss, 12(b)(6)).
- **Rule 15:** Amended and Supplemental Pleadings.
- **Rule 17:** Plaintiff and Defendant; Capacity (official titles vs. individual names).
- **Rule 25:** Substitution of Parties (death, public officers).
- **Rule 41:** Dismissal of Actions.

## Pitfalls

- **Mixing up Local Rules:** The FRCP is not the Local Rules (e.g., D. Or. LR). If a local rule is invoked (like LR 10 or LR 15-1), check the specific court's local rules, not this document.
- **Outdated Memory:** Always verify the text. Do not rely on your pre-trained memory of the FRCP, as rule subsections are frequently amended or re-lettered.
- **Assuming Applicability:** In Freedom Court simulations, check the `AGENTS.md` of the specific court level to ensure the FRCP hasn't been bypassed by a simplified local trial workflow before heavily penalizing a party for strict FRCP non-compliance.

## Publication and Confidentiality

This skill is open-source (MIT) and published in `Skills/` in the FreeLawGen repository. Treat every edit as public.

- Never add personally identifiable information: real-party, personnel, or judicial names; email addresses; phone numbers; docket or case numbers; session IDs; or case-specific dates and venues. Use role descriptors and `[REDACTED]` placeholders.
- Never add closed-source IP, trade secrets, or non-public system details. Consult the operator's private denylist; when in doubt, exclude the system.
- Never add API keys, tokens, credentials, or other secrets.
- FreeLawGen and FreedomCourt are source-available; their architecture and workflow references may remain.
- Run `python3 scripts/sync_soul_and_skills.py --check` before publishing.
