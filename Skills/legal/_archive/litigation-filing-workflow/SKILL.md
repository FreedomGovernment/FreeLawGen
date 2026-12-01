---
name: litigation-filing-workflow
description: "Use for drafting or submitting legal pleadings to the clerk."
version: 1.0.0
author: Hermes Agent
license: MIT
---

## Procedure: Drafting & Submission
1. **Drafting**: Use Markdown to draft pleadings. Always include the banner `# WORKING DRAFT NOT FOR FILING`. 
2. **Evidentiary Burden**: When addressing First Amendment retaliation or due process claims, emphasize the "Clear and Convincing" standard.
    - **Pitfall**: Do not rely on the State's own "thin" records.
    - **Pitfall**: Use the State's failure to maintain adequate records (as evidenced by clerk rejections) as a direct argument that they cannot meet the heightened burden of proof.
3. **Formatting**: Ensure all citations follow the project's established style. Use `path:line` references for specific paragraphs.
4. **Submission**: 
    - Prepare a submission packet including: Title, Case ID, Version, SHA-256 Hash, and Issue Scope.
    - Route the submission to `freedom-local-clerk` via the Kanban board.
    - **Action**: Use `kanban_create` to create a task for `freedom-local-clerk`.
    - **Handoff**: Include the file path, the SHA-256 hash, and a clear summary of the requested action (e.g., "Submission for docketing").

## Pitfalls
- **Inadequate Records**: If a clerk rejects a filing for "inadequate records," treat this as a win for the "Clear and Convincing" argument. Frame the State's record-keeping failure as a failure to meet the constitutional burden of proof.
- **Direct Judge Contact**: NEVER message a judge directly. All communication must go through the clerk.
- **Version Control**: Always use the integer version in the YAML frontmatter. Never overwrite a draft; always create a new versioned file for a revision.
- **Submission Confirmation**: A prepared message is not a filing. Wait for the `freedom-local-clerk` to acknowledge receipt and assign a docket item.

## References
- `references/burden_of_proof.md`
- `references/court_simulation_rules.md`

## Publication and Confidentiality

This skill is open-source (MIT) and published in `Skills/` in the FreeLawGen repository. Treat every edit as public.

- Never add personally identifiable information: real-party, personnel, or judicial names; email addresses; phone numbers; docket or case numbers; session IDs; or case-specific dates and venues. Use role descriptors and `[REDACTED]` placeholders.
- Never add closed-source IP, trade secrets, or non-public system details. Consult the operator's private denylist; when in doubt, exclude the system.
- Never add API keys, tokens, credentials, or other secrets.
- FreeLawGen and FreedomCourt are source-available; their architecture and workflow references may remain.
- Run `python3 scripts/sync_soul_and_skills.py --check` before publishing.
